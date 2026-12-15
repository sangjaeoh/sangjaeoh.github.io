---
title: "RAG: OpenInference와 Arize Phoenix로 LLM 모니터링 구현"
excerpt: "OpenInference 수동·자동 계측과 Arize Phoenix를 RAG 파이프라인에 연결해 검색 후보, 리랭킹 점수, LLM 토큰과 지연을 트레이스 단위로 추적합니다."
categories:
  - AI
tags:
  - RAG
  - OpenTelemetry
  - OpenInference
  - Arize Phoenix
date: 2026-12-15 10:40:00 +0900
last_modified_at: 2026-12-15 15:25:06 +0900
toc: true
toc_sticky: true
toc_label: "목차"
series: llm
---

## 1. OpenInference 트레이싱 개요

### 1.1 수동과 자동 방식의 역할 분리

RAG 응답이 틀리거나 느릴 때 최종 답변만 봐서는 검색 누락, 리랭킹 탈락, 모델 추론 중 어디가 원인인지 가리기 어렵습니다. `LangChainInstrumentor` 자동 계측과 `OITracer` 수동 계측을 함께 쓰면 검색 후보부터 토큰 사용량까지 하나의 트레이스로 묶입니다.

| 계측 방식 | 수집 대상 | 코드 적용 위치 |
| --- | --- | --- |
| `LangChainInstrumentor` 자동 계측 | 프롬프트 조합, 모델 입출력, 토큰 수, 호출 오류 | `PROMPT | ChatOpenAI` 체인 |
| `OITracer` 수동 계측 | 요청 루트, 1차 검색 후보 문서, 리랭킹 점수 | 체인 바깥 직접 호출 구간 |

- `PGVectorStore.similarity_search()`와 `CrossEncoder.rank()`는 LangChain 체인 바깥에서 실행되므로 **수동 스팬으로 직접 기록**해야 검색 후보와 점수가 남습니다.
- 벤더 전용 SDK 대신 OpenTelemetry 기반 `OpenInference`와 OTLP 프로토콜로 계측하면 나중에 수집기를 바꿔도 **엔드포인트와 헤더만 수정**하면 됩니다.

### 1.2 Trace, Span, Tracer 구조

OpenTelemetry는 요청 한 건의 흐름을 계층형 작업 단위로 나누어 기록합니다.

- `Trace`: 질문 1건의 시작부터 최종 답변 반환까지 이어지는 전체 실행 기록입니다.
- `Span`: 트레이스 내부의 개별 작업 구간으로, 시작·종료 시각과 부모-자식 관계가 함께 기록됩니다.
- `Tracer`: 스팬을 생성해 OTLP 수집기로 내보내는 객체이며 `tp.get_tracer(__name__)`으로 가져옵니다.

| 메서드 · 속성 | 코드 역할 | Phoenix 표시 위치 |
| --- | --- | --- |
| `start_as_current_span` | 블록 실행 시간 측정과 부모-자식 스팬 연결 | 좌측 스팬 트리 · 지연시간 |
| `openinference_span_kind` | `chain`, `retriever`, `reranker` 유형 지정 | 스팬 배지 색 · 전용 상세 UI |
| `set_input` · `set_output` | 질문과 최종 답변 같은 단일 문자열 기록 | 목록 `input` · `output` 열 |
| `set_attributes` | 검색 후보·리랭킹 점수 등 구조화 속성 기록 | `Info` 문서 카드 · `Attributes` 탭 |
| `set_status(StatusCode.OK)` | 기본 `UNSET` 대신 정상 완료 상태 명시 | 목록 `status` 체크 · 오류 필터 |
| `using_metadata` | 컨텍스트 안의 하위 스팬 전체에 메타데이터 전파 | 목록 `metadata` 열 · 필터 조건 |

- 검색 후보와 리랭킹 점수는 `get_retriever_attributes()`·`get_reranker_attributes()`로 정규화해야 Phoenix가 **문서 카드와 점수 배지**로 표시합니다.
- 스팬 정상 종료 시 기본 상태가 `UNSET`으로 남으므로 대시보드에서 완료 여부를 구분하려면 `StatusCode.OK`를 직접 기록해야 합니다.

---

## 2. 모니터링 아키텍처와 파일 구조

### 2.1 전체 계측 흐름

질문 한 건이 들어오면 `rag_query` 루트 스팬 아래에 수동 스팬 두 개와 LangChain 자동 스팬이 차례로 쌓인 뒤 로컬 Phoenix 수집기로 전달됩니다.

<figure>
  <img src="/assets/images/posts/ai/rag-llm-monitoring-guide/monitoring-flow.svg"
       alt="루트 스팬 rag_query가 using_metadata로 category_filter를 전파하며, 내부에서 수동 계측 스팬 vector_search와 cross_encoder_rerank, 자동 계측 스팬 LangChainInstrumentor를 순서대로 기록한 뒤 OTLP HTTP로 로컬 Arize Phoenix 수집기에 전송하는 계측 구조">
</figure>

- `using_metadata` 컨텍스트가 `category_filter` 값을 `rag_query` 아래 모든 하위 스팬에 공통 속성으로 전파합니다.
- `ask_grounded()`가 실행되면 `LangChainInstrumentor`가 같은 트레이스 아래 `RunnableSequence`, `ChatPromptTemplate`, `ChatOpenAI` 스팬을 자동으로 붙입니다.
- 기록한 스팬은 `http/protobuf` 포맷으로 **OTLP HTTP** 엔드포인트 `http://127.0.0.1:6006/v1/traces`에 보냅니다.

### 2.2 실습 디렉터리 구성

```text
ai-engineering-lab/
├── .env                                    # Phoenix 수집 주소 · 프로젝트명 환경변수
├── infra/
│   └── docker-compose.yml                  # phoenix · postgres · litellm 서비스 정의
└── part-03-rag/
    ├── pyproject.toml                      # OpenInference · Phoenix 의존성 정의
    └── step-03-phoenix-eval/
        └── eval_rag.py                     # 수동·자동 계측 통합 RAG 실행 코드
```

---

## 3. Phoenix 컨테이너와 환경 설정

### 3.1 Docker Compose 서비스 구성

공통 인프라 컴포즈 파일에 `phoenix` 서비스와 영구 볼륨을 정의합니다.

```yaml
# infra/docker-compose.yml
services:
  # 트레이싱 및 평가
  phoenix:
    image: arizephoenix/phoenix:latest
    profiles: ["obs", "rag", "agent", "all"]
    ports:
      - "127.0.0.1:6006:6006"   # Phoenix UI, OTLP HTTP
      - "127.0.0.1:4317:4317"   # OTLP gRPC
    environment:
      PHOENIX_WORKING_DIR: /mnt/data
      # 로컬 전용 환경이므로 인증 비활성화
      PHOENIX_ENABLE_AUTH: "false"
    volumes:
      - phoenix_data:/mnt/data
    healthcheck:
      # distroless 이미지라 셸 없이 python3로 헬스체크
      test: ["CMD", "python3", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:6006/healthz', timeout=3)"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 15s
    deploy:
      resources:
        limits:
          # 초기 기동 시 약 480MB 사용
          memory: 768m

volumes:
  phoenix_data:
```

**컨테이너 설정 포인트**

- `profiles`: `rag` 프로파일로 묶어 `litellm`, `postgres`, `phoenix`를 함께 기동하고, `obs` 프로파일로 Phoenix만 단독 실행할 수도 있습니다.
- `127.0.0.1:6006:6006`: Phoenix 대시보드와 OTLP HTTP 수신 포트를 루프백에만 바인딩해 외부 노출을 막습니다.
- `PHOENIX_ENABLE_AUTH`: 로컬 실습 환경이므로 인증을 꺼 두고 별도 API 토큰 없이 트레이스를 전송합니다.
- `healthcheck`: distroless 이미지에는 셸이 없어 `python3` 인라인 스크립트로 `/healthz` 엔드포인트를 직접 확인합니다.

### 3.2 엔드포인트와 프로젝트 변수

루트 `.env` 파일에 Phoenix 수집기와 프로젝트 이름 변수를 추가합니다.

```bash
PHOENIX_COLLECTOR_ENDPOINT=http://127.0.0.1:6006
PHOENIX_PROJECT_NAME=monomarket-ai-lab
```

- `PHOENIX_COLLECTOR_ENDPOINT`: 코드에서 `/v1/traces` 경로를 붙여 OTLP HTTP 수신 주소로 사용합니다.
- `PHOENIX_PROJECT_NAME`: Phoenix 대시보드 상단 프로젝트 탭에서 트레이스를 묶어 보는 기준 이름입니다.

---

## 4. OpenInference 계측 코드 구현

### 4.1 필수 라이브러리 설치

`eval_rag.py`에서 직접 임포트하는 Python 패키지 목록입니다.

| 패키지 | 역할 |
| --- | --- |
| `arize-phoenix-otel` | `register()` 기반 Phoenix OTLP 트레이서 등록 |
| `openinference-instrumentation-langchain` | `LangChainInstrumentor`, `OITracer`, 속성 헬퍼 제공 |
| `langchain` | `ChatPromptTemplate`, `Document`, `Runnable` 인터페이스 |
| `langchain-openai` | LiteLLM Proxy 호출용 `ChatOpenAI` 클라이언트 |
| `langchain-postgres` | `PGEngine`, `PGVectorStore` 벡터 저장소 연동 |
| `langchain-huggingface` | `HuggingFaceEmbeddings` 로컬 임베딩 생성 |
| `psycopg[binary]` | PostgreSQL 드라이버 연결 지원 |
| `sentence-transformers` | `CrossEncoder` 리랭킹 모델 추론 |
| `python-dotenv` | `.env` 환경변수 로드 |

```bash
# 새 프로젝트에 필수 라이브러리 설치
uv add arize-phoenix-otel openinference-instrumentation-langchain \
  langchain langchain-openai langchain-postgres langchain-huggingface \
  "psycopg[binary]" sentence-transformers python-dotenv

# 실습 저장소를 클론한 경우
cd part-03-rag
uv sync
```

### 4.2 트레이서 등록과 LangChain 연결

`setup_phoenix()`에서 OTLP 트레이서 프로바이더를 등록하고 LangChain 자동 계측을 켭니다.

```python
# part-03-rag/step-03-phoenix-eval/eval_rag.py
import os
from openinference.instrumentation import OITracer, TracerProvider
from openinference.instrumentation.langchain import LangChainInstrumentor
from phoenix.otel import register

PHOENIX_URL = os.getenv("PHOENIX_COLLECTOR_ENDPOINT", "http://127.0.0.1:6006")
PHOENIX_PROJECT = os.getenv("PHOENIX_PROJECT_NAME", "monomarket-ai-lab")


# Phoenix 트레이서 등록과 LangChain 자동 계측
def setup_phoenix() -> tuple[TracerProvider, OITracer]:
    endpoint = f"{PHOENIX_URL.rstrip('/').removesuffix('/v1/traces')}/v1/traces"
    tp = register(
        project_name=PHOENIX_PROJECT,
        endpoint=endpoint,
        protocol="http/protobuf",
        batch=False,
        auto_instrument=False,
        verbose=False,
    )
    LangChainInstrumentor().instrument(tracer_provider=tp)
    return tp, tp.get_tracer(__name__)
```

- `endpoint`: 환경변수에 `/v1/traces`가 이미 들어 있어도 경로가 중복되지 않게 잘라낸 뒤 다시 붙입니다.
- `batch=False`: 단발성 CLI 실습 스크립트이므로 백그라운드 큐를 두지 않고 스팬이 끝나는 즉시 Phoenix로 전송합니다.
- `auto_instrument=False`: 다른 계측기가 자동으로 켜지지 않게 막고 `LangChainInstrumentor`만 등록합니다.

### 4.3 검색과 리랭킹 수동 스팬 기록

먼저 LangChain `Document`를 OpenInference 스팬 문서 딕셔너리로 변환한 뒤 `vector_search` 스팬에 1차 후보를 기록합니다.

```python
# LangChain 문서를 OpenInference 스팬 문서 형식으로 변환
def to_trace_doc(doc: Document, score: float | None = None) -> TraceDocument:
    item: TraceDocument = {"content": doc.page_content, "metadata": doc.metadata}
    if doc.id is not None:
        item["id"] = doc.id
    if score is not None:
        item["score"] = score
    return item


# 검색과 리랭킹 단계에 OpenInference 스팬 기록
def retrieve_and_rerank(
    store: PGVectorStore,
    reranker: CrossEncoder,
    query: str,
    tracer: OITracer,
    cat_filter: dict | None = None,
    k: int = CANDIDATE_K,
    top_k: int = TOP_K,
) -> list[tuple[Document, float]]:
    with tracer.start_as_current_span(
        "vector_search", openinference_span_kind="retriever"
    ) as span:
        span.set_input(query)
        candidates = retrieve(store, query, k=k, cat_filter=cat_filter)
        candidate_docs = [to_trace_doc(doc) for doc in candidates]
        span.set_attributes(get_retriever_attributes(documents=candidate_docs))
        span.set_status(StatusCode.OK)

    if not candidates:
        return []
```

후보 문서가 있으면 `cross_encoder_rerank` 스팬을 열고 재정렬 전후 문서를 각각 기록합니다.

```python
    with tracer.start_as_current_span(
        "cross_encoder_rerank", openinference_span_kind="reranker"
    ) as span:
        span.set_attributes(
            get_reranker_attributes(
                query=query,
                model_name=RERANKER_MODEL,
                top_k=top_k,
                input_documents=candidate_docs,
            )
        )
        results = rerank(reranker, query, candidates, top_k=top_k)
        span.set_attributes(
            get_reranker_attributes(
                output_documents=[
                    to_trace_doc(doc, score) for doc, score in results
                ]
            )
        )
        span.set_status(StatusCode.OK)

    return results
```

- `get_retriever_attributes()`: 1차 검색 후보의 본문, ID, 메타데이터를 OpenInference 표준 키로 직렬화합니다.
- `input_documents` 선기록: `rerank()` 실행 전에 입력 후보를 먼저 기록해 두면 리랭킹 중 예외가 발생해도 어떤 후보가 들어왔는지 트레이스에 남습니다.
- `output_documents`: CrossEncoder가 매긴 `score`를 `to_trace_doc()`에 함께 넘겨 대시보드 카드에 점수가 표시되게 합니다.

### 4.4 요청 루트 스팬과 종료 처리

검색, 리랭킹, 답변 생성 전체를 `rag_query` 루트 스팬으로 감싸고 `using_metadata()`로 필터 조건을 하위 스팬에 전파합니다.

```python
# 요청 단위 루트 스팬으로 RAG 흐름 기록
def run_rag(
    store: PGVectorStore,
    chain: Runnable,
    query: str,
    reranker: CrossEncoder,
    tracer: OITracer,
    cat_filter: dict | None = None,
) -> tuple[list[tuple[Document, float]], str]:
    metadata = {"category_filter": (cat_filter or {}).get("category") or "none"}
    with (
        using_metadata(metadata),
        tracer.start_as_current_span(
            "rag_query", openinference_span_kind="chain"
        ) as span,
    ):
        span.set_input(query)
        reranked = retrieve_and_rerank(
            store, reranker, query, tracer, cat_filter=cat_filter
        )
        answer = ask_grounded(chain, query, [doc for doc, _ in reranked])
        span.set_output(answer)
        span.set_status(StatusCode.OK)
    return reranked, answer
```

`main()`은 트레이서와 저장소, 리랭커를 연 뒤 질문 5건을 순회하고 `finally` 블록에서 계측과 프로바이더를 정리합니다.

```python
def main() -> None:
    tp, tracer = setup_phoenix()
    try:
        store = make_store()
        chain = PROMPT | make_llm()
        reranker = CrossEncoder(RERANKER_MODEL)

        for idx, (cat_filter, query) in enumerate(TEST_CASES, 1):
            reranked, answer = run_rag(
                store, chain, query, reranker, tracer, cat_filter=cat_filter
            )
            print_result(idx, len(TEST_CASES), query, reranked, answer, cat_filter=cat_filter)
    finally:
        LangChainInstrumentor().uninstrument()
        tp.shutdown()
```

- `category_filter`: 필터가 없는 5번 대조군도 대시보드에서 바로 검색되도록 `None` 대신 `"none"` 문자열로 통일합니다.
- `finally` 정리 블록: 중간에 오류가 나더라도 `uninstrument()`로 LangChain 패치를 풀고 `tp.shutdown()`으로 잔여 스팬을 비워 유실을 막습니다.

---

## 5. 로컬 실행과 Phoenix 트레이스 분석

### 5.1 컨테이너 기동과 스크립트 실행

`rag` 프로파일로 `litellm`, `postgres`, `phoenix`를 한 번에 띄우고 헬스체크 통과 뒤 `eval_rag.py`를 실행합니다.

```bash
# 1. RAG 실습용 컨테이너 3종 기동 및 상태 확인
cd infra
docker compose --profile rag up -d
docker compose --profile rag ps

# 2. Phoenix 헬스체크 응답 확인
curl -i http://127.0.0.1:6006/healthz

# 3. 계측이 포함된 RAG 평가 스크립트 실행
cd ../part-03-rag
uv run python step-03-phoenix-eval/eval_rag.py
```

1편에서 적재한 `monomarket_wiki_chunks` 24개 청크, `temperature=0.0`, `CANDIDATE_K=15`, `TOP_K=4` 조건에서 Apple M1 Pro 로컬 LiteLLM Proxy의 Ollama 폴백 모델 `ollama/qwen2.5:3b`로 실행한 결과입니다.

### 5.2 전체 질문의 지연과 토큰 분포

`http://127.0.0.1:6006`의 `monomarket-ai-lab` 프로젝트 `Traces` 탭에는 질문 5건이 각각 6개 스팬씩 총 30개 스팬으로 잡힙니다.

| 질문 · 필터 | 후보 → 리랭킹 | 총 지연 · LLM 구간 · 총 토큰 |
| --- | --- | --- |
| 기획전 무료 반품 · `promo` | 4건 → 4건 | `14.54s` · LLM `13.56s` · `1,695` |
| 입점사 출고·B2B · `seller` | 6건 → 4건 | `10.24s` · LLM `8.52s` · `1,356` |
| 복합 정책 3항목 · `policy` | 6건 → 4건 | `12.19s` · LLM `11.36s` · `1,558` |
| 충전기 사양·보증 · `product` | 8건 → 4건 | `12.26s` · LLM `10.65s` · `1,609` |
| 멤버십·예외 2종 · `none` | 15건 → 4건 | `13.02s` · LLM `10.85s` · `1,369` |

<figure>
  <img src="/assets/images/posts/ai/rag-llm-monitoring-guide/phoenix-traces.png"
       alt="로컬 Arize Phoenix의 monomarket-ai-lab 프로젝트 Traces 탭에서 정상 완료된 rag_query 5건의 status, input, output, category_filter 메타데이터, latency, total tokens를 한눈에 보여주는 대시보드 화면">
</figure>

- 전체 지연 `10.24~14.54s`의 `83~93%`가 `ChatOpenAI` 구간에 몰렸고 `vector_search`는 `84~599ms`, `ChatPromptTemplate`은 `1ms` 안팎이었습니다.
- 필터가 없는 5번 대조군은 15건의 후보를 리랭킹하느라 `cross_encoder_rerank`가 `1,558ms` 걸렸고, 4건만 추론한 1번 질문 `361ms`보다 약 `4.3배` 느렸습니다.
- 5번 대조군에서는 1차 7위였던 반품 불가 예외 청크가 리랭킹 `0.9284`점으로 3위에 올라선 과정이 입출력 문서에 그대로 남았습니다.

### 5.3 복합 정책 오답 구간 추적

3번 복합 정책 질문에서 제주·도서산간 왕복배송비를 `12,000원`이 아닌 `9,000원`으로 답한 터미널 출력과 해당 트레이스 상세 화면입니다.

```text
[질문 3/5] 필터: policy
Q: 쿠팡·네이버·11번가 등 타사 오픈마켓 주문 건의 환불 가능 여부와 제주·도서산간 단순변심 반품 왕복배송비, 고객센터 운영시간은?
  1. 02_policy_return_refund.md (policy) | 점수: 0.9326
  2. 02_policy_return_refund.md (policy) | 점수: 0.8779
  3. 01_policy_shipping.md (policy) | 점수: 0.0225
  4. 03_policy_membership_cs.md (policy) | 점수: 0.0146
답변:
  쿠팡, 네이버, 11번가 등 타사 오픈마켓 주문 건의 환불 가능 여부는 모노마켓에서 조회·환불이 불가(안내불가)하므로 해당 구매처 고객센터로 문의해야 한다는 내용이 있습니다.
  
  제주·도서산간 단순변심 반품의 왕복배송비는 6,000원입니다. 제주·도서산간 지역에는 추가 배송비 3,000원이 부과되므로, 총 왕복 배송비는 9,000원입니다.
  
  모노마켓의 고객센터 운영 시간은 평일 오전 9시~오후 6시이며, 주말과 공휴일에는 휴무입니다. 운영 시간 외에는 1:1 문의 게시판을 통해 문의하면 다음 영업일에 순차 답변합니다.
```

<figure>
  <img src="/assets/images/posts/ai/rag-llm-monitoring-guide/phoenix-trace-detail.png"
       alt="3번 복합 정책 질문 트레이스 상세 화면: 왼쪽 스팬 트리에 rag_query 12.1s, vector_search 84ms, cross_encoder_rerank 685ms, ChatOpenAI 11.3s와 1,558토큰이 표시되고, 오른쪽 cross_encoder_rerank 출력 문서 4건 중 3위 0.02점 배송·출고 정책 청크의 제주 추가 배송비 3,000원 본문과 출처 메타데이터가 펼쳐져 있는 모습">
</figure>

- **`vector_search` · `84ms`**: `policy` 카테고리 6개 청크를 모두 회수했고 제주 왕복 `12,000원`이 적힌 반품 정책 청크도 포함되어 검색 누락은 없었습니다.
- **`cross_encoder_rerank` · `685ms`**: 반품 정책 2건 뒤 `top_k=4`를 채우면서 1차 6위 배송 정책 청크가 `0.0225`점으로 3위에 들어갔고, UI에는 `0.02`로 표시됐습니다.
- **`ChatOpenAI` · `11.36s` · `1,558`토큰**: 입력 `1,343`토큰에 반품 `12,000원`과 배송 추가비 `3,000원`이 함께 들어가자 3B 모델이 `6,000원 + 3,000원 = 9,000원`으로 오계산했습니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-03-rag/step-03-phoenix-eval)
