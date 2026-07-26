+++
title = "[Context Engineering] Claude 5 세대를 위한 차세대 컨텍스트 엔지니어링 가이드"
date = 2026-07-26T09:00:46+09:00
draft = false
tags = ["LLM", "Context Engineering", "Claude", "AI", "Prompt Engineering"]
categories = ["Development"]
ShowToc = true
TocOpen = true
+++

최근 LLM(대형 언어 모델) 생태계는 단순히 모델의 파라미터 크기를 키우는 것에서 벗어나, 모델이 처리할 수 있는 '컨텍스트(Context)'의 품질을 극대화하는 방향으로 빠르게 진화하고 있습니다. 단순한 프롬프트 작성(Prompt Engineering)을 넘어, 시스템 전체의 데이터 흐름과 메모리를 관리하는 **'컨텍스트 엔지니어링(Context Engineering)'**이 필수적인 개발 역량으로 자리 잡고 있습니다.

특히 최근 해외 기술 트렌드에 따르면, Claude 5 세대와 같은 차세대 모델들은 더욱 방대한 컨텍스트 창(Context Window)을 정밀하게 이해하는 동시에, 입력되는 정보의 '신호 대 잡음비(Signal-to-Noise Ratio)'에 매우 민감하게 반응한다고 합니다. 아무리 긴 텍스트를 넣어도 핵심 데이터가 매몰되면 환각(Hallucination)이 발생하거나 성능이 저하됩니다.

이번 포스트에서는 단순한 프롬프트 팁을 넘어, 실제 에이전트 시스템과 API 서버에 바로 적용할 수 있는 4가지 차세대 컨텍스트 엔지니어링 전략과 코드를 소개합니다.

## 1. 토큰 예산(Token Budget) 기반 동적 컨텍스트 압축

과거에는 시스템 프롬프트, 사용자 입력, 과거 대화 기록을 전부 합쳐서 무조건 모델에 주입했습니다. 하지만 차세대 모델에서는 불필요한 과거 대화(잡음)가 현재 태스크 수행을 방해하는 '컨텍스트 오염'을 일으킵니다. 이를 해결하기 위해서는 **토큰 예산**을 설정하고, 대화 기록을 동적으로 요약(Summary) 및 압축해야 합니다.

다음은 Python과 `tiktoken`을 활용하여 토큰 제한에 따라 오래된 대화 기록을 밀어내고 요약본으로 대체하는 실용적인 예제입니다.

```python
import tiktoken

# 토큰 카운터 초기화 (예: cl100k_base)
encoder = tiktoken.get_encoding("cl100k_base")

def count_tokens(messages):
    """메시지 리스트의 총 토큰 수를 계산합니다."""
    total = 0
    for msg in messages:
        total += len(encoder.encode(msg.get('content', '')))
    return total

def truncate_conversation_history(history, system_prompt, max_context_tokens=8000):
    """
    시스템 프롬프트와 최신 대화를 보존하며, 토큰 예산에 맞게 오래된 기록을 잘라냅니다.
    """
    # 시스템 프롬프트와 최신 사용자 입력은 무조건 포함해야 하는 고정 영역
    reserved_tokens = count_tokens([{'role': 'system', 'content': system_prompt}])
    if history:
        reserved_tokens += count_tokens([history[-1]]) # 가장 마지막 질문
    
    available_tokens = max_context_tokens - reserved_tokens
    recent_history = []
    current_tokens = 0
    
    # 역순으로 순회하며 예산이 허용하는 만큼만 최신 기록 유지
    for msg in reversed(history[:-1]):
        msg_tokens = count_tokens([msg])
        if current_tokens + msg_tokens <= available_tokens:
            recent_history.insert(0, msg)
            current_tokens += msg_tokens
        else:
            break
            # 실제 프로덕션에서는 여기서 잘린 기록들을 LLM에 한 번 더 던져 요약본을 만들어 시스템 프롬프트에 추가합니다.
            
    return recent_history

# 사용 예시
system_prompt = "You are a helpful coding assistant."
history = [
    {"role": "user", "content": "1년 전에 했던 대화인데..."},
    {"role": "assistant", "content": "그때는 파이썬 기초를 배웠죠."},
    {"role": "user", "content": "이제 FastAPI를 사용해 컨텍스트를 관리하고 싶어."}
]

optimized_history = truncate_conversation_history(history, system_prompt)
print(f"최적화된 대화 기록: {optimized_history}")
```

## 2. XML 태그를 활용한 정보의 구조화 (Structured Delimiters)

Claude 모델 family은 XML 태그를 통한 구조화에 최적화되어 있습니다. 긴 코드베이스 분석이나 RAG(검색 증강 생성) 환경에서 검색된 여러 문서를 컨텍스트로 넣을 때, 단순히 줄바꿈으로 구분하는 것보다 명확한 XML 태그로 출처와 내용을 묶어주면 모델의 정보 검색 정확도(Retrieval Accuracy)가 비약적으로 상승합니다.

```python
import anthropropic

client = anthropropic.Anthropic()

# 외부에서 검색된 문서 데이터라고 가정
retrieved_docs = [
    {"source": "zero_claw_docs.md", "content": "ZeroClaw는 Rust 기반 고성능 에이전트 런타임입니다."},
    {"source": "api_server_log.txt", "content": "블로그 API 서버의 로깅 개선이 완료됨."}
]

# 컨텍스트 빌더
def build_structured_context(docs):
    context_str = ""
    for doc in docs:
        context_str += f"""
        <document source="{doc['source']}">
            {doc['content']}
        </document>
        """
    return context_str

response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    system=f"""당신은 기술 분석 에이전트입니다. 다음 <context> 태그 안의 문서들을 바탕으로 질문에 답변하세요.
    <context>
        {build_structured_context(retrieved_docs)}
    </context>
    """,
    messages=[
        {"role": "user", "content": "현재 시스템의 주요 업데이트 내용은 뭐야?"}
    ]
)

print(response.content[0].text)
```

위처럼 `<document>` 태그로 각 정보를 명시하면, LLM은 환각 없이 정확히 해당 출처를 인용하여 답변을 생성합니다.

## 3. Few-Shot 예제의 동적 주입

정적인 예시(Few-Shot)를 시스템 프롬프트에 하드코딩하면 토큰이 낭비됩니다. 벡터 데이터베이스(Vector DB)를 활용해 **사용자의 질문과 가장 유사한 과거 해결 사례(Top-K)만 동적으로 찾아서 컨텍스트에 주입**하는 방식을 사용해야 합니다.

이는 최근 기술 트렌드에서 강조되는 '정밀한 타겟팅'과 일맥상통합니다. 질문이 들어오면 의미론적 검색(Semantic Search)을 수행하고, 그 결과를 `<examples>` 블록으로 감싸서 프롬프트에 추가하는 로직을 구현해 보세요.

## 결론: 프롬프트 엔지니어링에서 컨텍스트 엔지니어링으로

LLM의 성능은 이제 '어떻게 질문하느냐'가 아니라 **'어떤 데이터를, 어떻게 가공해서 모델의 단기 기억 영역에 밀어 넣느냐'**에 달려 있습니다. 

1. **예산 관리:** 불필요한 과거 토큰을 과감히 잘라내고 요약하세요.
2. **구조화:** XML이나 Markdown 헤더를 사용해 시스템 프롬프트 내 정보의 계층을 명확히 하세요.
3. **동적 할당:** 정적인 예시보다는 상황에 맞는 동적 예시를 주입하세요.

이러한 컨텍스트 엔지니어링 원칙들은 MCP(Modules, Contexts, Protocols) 아키텍처 설계나 멀티 에이전트 통신 시스템을 구축할 때 통신 페이로드를 최적화하는 핵심 기반이 됩니다. 다음 포스트에서는 이 원칙들을 적용하여 실제 MCP 도구의 효율성을 개선하는 과정에 대해 다뤄보겠습니다.