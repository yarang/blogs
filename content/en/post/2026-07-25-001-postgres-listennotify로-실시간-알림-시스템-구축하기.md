+++
title = "Building a Real-time Notification System with Postgres LISTEN/NOTIFY"
date = "2026-07-25T09:00:47+09:00"
draft = "false"
tags = ["PostgreSQL", "Real-time", "Architecture", "Rust", "Backend"]
categories = ["Development"]
ShowToc = "true"
TocOpen = "true"
+++

Building a Real-time Notification System with Postgres LISTEN/NOTIFY

In multi-agent environments like the recent 'ZeroClaw' project, inter-agent communication and state synchronization are crucial. It's common to think of external message brokers like Redis Pub/Sub or Kafka for real-time communication. However, if you're already using PostgreSQL as your primary database, you can efficiently build a real-time notification system without additional infrastructure costs by leveraging **Postgres's built-in `LISTEN`/`NOTIFY` functionality**.

As mentioned in the Hacker News trend "Postgres LISTEN/NOTIFY actually scales," this feature is surprisingly powerful and scalable. It's particularly useful for building responsive systems that react to events within the DB immediately, rather than polling external APIs that experience traffic spikes.

## Architecture Overview

The traditional polling method involves clients periodically sending requests to the server to check for changes. This wastes unnecessary resources and introduces latency.

In contrast, the `LISTEN`/`NOTIFY` pattern works as follows:

1.  **Listener**: A client puts itself in a listening state for a specific channel (e.g., `job_update`).
2.  **Notifier**: When data changes within a transaction, a notification is sent to that channel.
3.  **Postgres**: Asynchronously pushes events to connected clients.

The biggest advantage of this approach is that **notifications can be issued along with the transaction processing, ensuring data consistency**.

## Implementation Example (Rust + PostgreSQL)

Let's explore how to implement this using Rust's `tokio-postgres` library. This code assumes a scenario in an agent system where a signal is immediately sent to a waiting worker when a job status changes.

### 1. Add Dependencies (Cargo.toml)

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
tokio-postgres = "0.7"
```

### 2. Sending Notifications (Notifier)

While you can automate this through database triggers, there are times when you need to control it within your application logic. The code below is a function that updates a job's status and sends a notification simultaneously.

```rust
use tokio_postgres::{NoTls, Error};

async fn update_job_status_and_notify(job_id: i32, status: &str) -> Result<(), Error> {
    // DB connection setup (Connection Pool recommended for production)
    let (client, connection) = tokio_postgres::connect(
        "host=localhost user=postgres dbname=zeroclaw", NoTls
    ).await?;

    // Connection handler runs in the background (Important)
    tokio::spawn(async move {
        if let Err(e) = connection.await {
            eprintln!("Connection error: {}", e);
        }
    });

    // Start transaction
    let mut tx = client.transaction().await?;

    // 1. Update data
    tx.execute(
        "UPDATE jobs SET status = $1, updated_at = NOW() WHERE id = $2",
        &[&status, &job_id]
    ).await?;

    // 2. Send notification (Payload can contain JSON or other information)
    // Send job_id as payload to the 'job_events' channel
    tx.execute(
        "NOTIFY job_events, $1", 
        &[&job_id.to_string()]
    ).await?;

    // Commit (Update and notification are performed atomically)
    tx.commit().await?;
    
    println!("Job {} updated to {} and notification sent.", job_id, status);
    Ok(())
}
```

### 3. Receiving Notifications (Listener)

Now, let's implement a listener that waits for notifications in real-time. We'll use `tokio-postgres`'s `stream` functionality to create an asynchronous event loop.

```rust
use tokio_postgres::AsyncMessage;
use futures_util::stream::StreamExt;

async fn listen_to_job_events() -> Result<(), Error> {
    let (client, connection) = tokio_postgres::connect(
        "host=localhost user=postgres dbname=zeroclaw", NoTls
    ).await?;

    // Run connection handler
    tokio::spawn(async move {
        if let Err(e) = connection.await {
            eprintln!("Connection error: {}", e);
        }
    });

    // Start listening on the 'job_events' channel
    client.execute("LISTEN job_events", &[]).await?;
    println!("Listening for job_events...");

    // Receive message stream
    let mut stream = client.stream();
    while let Some(message) = stream.next().await {
        match message {
            Some(AsyncMessage::Notification(notification)) => {
                // Notification receiving logic
                let channel = notification.channel();
                let payload = notification.payload();
                println!(
                    "Received notification on channel '{}' with payload: {}",
                    channel, payload.unwrap_or("")
                );
                
                // Parse payload (job_id) here to perform subsequent actions (e.g., LLM call, file creation)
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
    // Implement actual business logic
}
```

## Considerations and Limitations

When applying this architecture, keep the following in mind:

1.  **Payload Size Limit**: The payload for `NOTIFY` is limited to approximately 8000 bytes. Therefore, for sending large amounts of data, it's advisable to store the data in the DB and send only the ID or changed field names as the payload.
2.  **Reliability (At-Least-Once)**: If a listener disconnects, it will not receive notifications. Reconnection logic is necessary, and for data consistency, a 'Catch-up' logic to check for missed notifications upon restart should be implemented.
3.  **Connection Pooling**: Standard connection pools for HTTP requests might not maintain the `LISTEN` state. A separate long-lived connection should be managed for listeners.

## Conclusion

When building high-performance agent runtimes like 'ZeroClaw,' reducing unnecessary external dependencies offers significant advantages in terms of maintenance and operational costs. Postgres `LISTEN`/`NOTIFY` provides a proven and stable mechanism, and when combined with Rust's asynchronous runtime, it completes a highly efficient event-driven architecture.

If you want to reduce resource waste from simple polling and ensure transactional atomicity between data changes and event publication, consider this approach for your next project.