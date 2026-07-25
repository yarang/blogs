+++
title = "Postgres LISTEN/NOTIFY로 실시간 알림 시스템 구축하기"
date = 2026-07-25T09:00:47+09:00
draft = false
tags = ["PostgreSQL", "Real-time", "Architecture", "Rust", "Backend"]
categories = ["Development"]
ShowToc = true
TocOpen = true
+++

# Postgres LISTEN/NOTIFY로 실시간 알림 시스템 구축하기

최근 'ZeroClaw' 프로젝트와 같은 멀티 에이전트 환경에서는 에이전트 간 통신과 상태 동기화가 매우 중요합니다. 흔히 실시간 통신을 위해 Redis의 Pub/Sub이나 Kafka 같은 외부 메시지 브로커를 떠올리기 쉽습니다. 하지만 이미 PostgreSQL을 기본 데이터베이스로 사용하고 있다면, **Postgres의 기본 기능인 `LISTEN`/`NOTIFY`**를 활용하여 별도의 인프라 비용 없이 효율적인 실시간 알림 시스템을 구축할 수 있습니다.

Hacker News의 최신 트렌드인 "Postgres LISTEN/NOTIFY actually scales"에서도 언급되었듯이, 이 기능은 생각보다 강력하고 확장 가능합니다. 특히 트래픽이 폭주하는 외부 API를 폴링(Polling)하는 대신, DB 내부의 이벤트를 즉시 감지하여 반응형 시스템을 만들 때 유용합니다.

## 아키텍처 개요

기존의 폴링 방식은 클라이언트가 주기적으로 서버에 요청을 보내 변경 사항이 있는지 확인합니다. 이는 불필요한 리소스를 낭비하고 지연이 발생합니다.

반면, `LISTEN`/`NOTIFY` 패턴은 다음과 같이 작동합니다:

1.  **Listener(구독자)**: 특정 채널(예: `job_update`)을 수신(Listen) 대기 상태로 만듭니다.
2.  **Notifier(발행자)**: 트랜잭션 내에서 데이터 변경이 발생하면 해당 채널로 알림(Notification)을 보냅니다.
3.  **Postgres**: 연결된 클라이언트에게 비동기적으로 이벤트를 푸시(Push)합니다.

이 방식의 가장 큰 장점은 **DB가 이미 트랜잭션을 처리하는 시점에 알림도 함께 발행할 수 있어 데이터 일관성이 보장된다**는 점입니다.

## 구현 예제 (Rust + PostgreSQL)

Rust의 `tokio-postgres` 라이브러리를 사용하여 구현하는 방법을 살펴보겠습니다. 이 코드는 에이전트 시스템에서 작업 상태가 변경되었을 때, 대기 중인 워커에게 즉시 신호를 보내는 시나리오를 가정합니다.

### 1. 의존성 추가 (Cargo.toml)

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
tokio-postgres = "0.7"
```

### 2. 알림 발송 (Notifier)

데이터베이스 트리거를 통해 자동으로 할 수도 있지만, 애플리케이션 로직에서 제어해야 할 때가 있습니다. 아래 코드는 작업 상태를 업데이트하고 동시에 알림을 보내는 함수입니다.

```rust
use tokio_postgres::{NoTls, Error};

async fn update_job_status_and_notify(job_id: i32, status: &str) -> Result<(), Error> {
    // DB 연결 설정 (실제 환경에서는 Connection Pool 사용 권장)
    let (client, connection) = tokio_postgres::connect(
        "host=localhost user=postgres dbname=zeroclaw", NoTls
    ).await?;

    // 연결 핸들러는 백그라운드에서 실행 (중요)
    tokio::spawn(async move {
        if let Err(e) = connection.await {
            eprintln!("Connection error: {}", e);
        }
    });

    // 트랜잭션 시작
    let mut tx = client.transaction().await?;

    // 1. 데이터 업데이트
    tx.execute(
        "UPDATE jobs SET status = $1, updated_at = NOW() WHERE id = $2",
        &[&status, &job_id]
    ).await?;

    // 2. 알림 발송 (PAYLOAD에 JSON 등의 정보를 담을 수 있음)
    // 'job_events' 채널에 job_id를 페이로드로 전송
    tx.execute(
        "NOTIFY job_events, '", 
        &[&job_id.to_string()]
    ).await?;

    // 커밋 (업데이트와 알림이 원자적으로 수행됨)
    tx.commit().await?;
    
    println!("Job {} updated to {} and notification sent.", job_id, status);
    Ok(())
}
```

### 3. 알림 수신 (Listener)

이제 실시간으로 알림을 기다리는 리스너를 구현해보겠습니다. `tokio-postgres`의 `stream` 기능을 사용하여 비동기 이벤트 루프를 만듭니다.

```rust
use tokio_postgres::AsyncMessage;
use futures_util::stream::StreamExt;

async fn listen_to_job_events() -> Result<(), Error> {
    let (client, connection) = tokio_postgres::connect(
        "host=localhost user=postgres dbname=zeroclaw", NoTls
    ).await?;

    // 연결 핸들러 실행
    tokio::spawn(async move {
        if let Err(e) = connection.await {
            eprintln!("Connection error: {}", e);
        }
    });

    // 'job_events' 채널 수신 대기 시작
    client.execute("LISTEN job_events", &[]).await?;
    println!("Listening for job_events...");

    // 메시지 스트림 수신
    let mut stream = client.stream();
    while let Some(message) = stream.next().await {
        match message {
            Some(AsyncMessage::Notification(notification)) => {
                // 알림 수신 처리 로직
                let channel = notification.channel();
                let payload = notification.payload();
                println!(
                    "Received notification on channel '{}' with payload: {}",
                    channel, payload.unwrap_or("")
                );
                
                // 여기서 payload(job_id)를 파싱하여 후속 작업(예: LLM 호출, 파일 생성) 수행
                if let Some(pid) = payload {
                    handle_job_completion(pid).await;
                }
            },
            Some(AsyncMessage::Notice(_)) => {},
            _ => {},
        }
    }

    Ok(())
}

async fn handle_job_completion(job_id_str: &str) {
    println!("Processing logic for Job ID: {}", job_id_str);
    // 실제 비즈니스 로직 구현
}
```

## 고려 사항 및 한계

이 아키텍처를 적용할 때 다음 사항을 염두에 두어야 합니다.

1.  **Payload 크기 제한**: `NOTIFY`의 페이로드는 약 8000바이트로 제한됩니다. 따라서 대량의 데이터를 보내려면 데이터를 DB에 저장하고 ID나 변경된 필드명만 페이로드로 보내는 것이 좋습니다.
2.  **신뢰성(At-Least-Once)**: 리스너가 연결이 끊겨 있으면 알림을 받지 못합니다. 재접속 로직이 필요하며, 데이터의 정합성을 위해서는 재시작 시 미수신 데이터를 확인하는 'Catch-up' 로직이 병행되어야 합니다.
3.  **Connection Pooling**: 일반적인 HTTP 요청용 Connection Pool(Pooling)은 `LISTEN` 상태를 유지하지 못할 수 있습니다. 리스너용은 별도의 Long-lived 연결을 관리해야 합니다.

## 결론

'ZeroClaw'와 같은 고성능 에이전트 런타임을 구축할 때, 불필요한 외부 의존성을 줄이는 것은 유지보수와 운영 비용 측면에서 큰 이점이 됩니다. Postgres `LISTEN`/`NOTIFY`는 이미 검증된 안정적인 메커니즘을 제공하며, Rust의 비동기 런타임과 결합하면 매우 효율적인 이벤트 기반 아키텍처를 완성할 수 있습니다.

단순한 폴링으로 인한 리소스 낭비를 줄이고, 데이터 변경과 이벤트 발행의 트랜잭션 원자성을 보장받고 싶다면, 다음 프로젝트에서는 이 방법을 한번 고려해 보세요.