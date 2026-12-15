---
title: "RAG: 필터링과 CrossEncoder 리랭킹"
excerpt: "실습 코드와 Before/After 실측 로그로 pgvector 단일 벡터 검색의 한계, SQL 사전 필터링, CrossEncoder 리랭킹을 정리했습니다."
categories:
  - AI
tags:
  - RAG
  - pgvector
  - Reranking
  - CrossEncoder
date: 2026-12-15 10:30:00 +0900
last_modified_at: 2026-12-15 15:25:05 +0900
toc: true
toc_sticky: true
toc_label: "목차"
series: llm
---

## 1. 단일 벡터 검색의 한계와 리랭킹 개요

### 1.1 왜 필터링과 리랭킹이 필요한가

`multilingual-e5-small` 같은 Bi-Encoder는 질문과 문서를 각자 벡터로 압축해 거리만 비교합니다. 기획전 문서에도 입점사명이나 왕복배송비 같은 단어가 함께 들어 있으면, 카테고리를 가리지 않는 단일 벡터 검색에서는 **표현만 겹치는 타 카테고리 문서**가 본 정책보다 먼저 잡힙니다.

<figure>
  <img src="/assets/images/posts/ai/rag-filter-rerank-guide/pipeline.svg"
       alt="Before 경로는 필터 없이 pgvector 전체에서 상위 4건을 바로 조회해 타 카테고리 노이즈가 섞이고, After 경로는 SQL category 사전 필터와 Bi-Encoder로 후보 15건을 확보한 뒤 CrossEncoder로 상위 4건만 재정렬해 LLM 근거 답변을 생성하는 비교 흐름">
</figure>

**단일 벡터 검색의 문제점**

- 카테고리를 구분하지 않고 전체 테이블을 조회해 **무관한 문서가 상위 4칸을 차지**합니다.
- 키워드가 겹치는 기획전이나 타 상품 청크에 밀려 **정답 청크가 컨텍스트 밖으로 탈락**합니다.
- 근거 청크가 빠지면 LLM이 확인 불가 응답을 내거나 다른 문서 내용으로 환각을 만듭니다.

**사전 필터링과 2단계 리랭킹의 장점**

- 벡터 거리를 계산하기 전에 `category` 조건으로 **관련 없는 카테고리 청크를 먼저 제외**합니다.
- 1차 검색에서 후보 15건을 넉넉히 가져와 정답 청크가 상위에서 밀리는 일을 줄입니다.
- 2차에서 후보 15건만 CrossEncoder로 다시 채점해 **상위 4건의 문맥 순도**를 높입니다.

### 1.2 Bi-Encoder vs CrossEncoder

Bi-Encoder는 전체 문서에서 후보를 빠르게 추릴 때 쓰고, CrossEncoder는 추려진 후보의 문맥과 조건을 정밀하게 대조할 때 씁니다.

<figure>
  <img src="/assets/images/posts/ai/rag-filter-rerank-guide/bi-vs-cross-encoder.svg"
       alt="1단계 Bi-Encoder는 질문과 문서 청크를 독립적으로 384차원 벡터로 인코딩해 코사인 유사도로 후보 15건을 빠르게 찾고, 2단계 CrossEncoder는 질문과 후보 청크 쌍을 상호 어텐션으로 함께 읽어 0.0에서 1.0 사이의 관련도 점수로 상위 4건을 선별하는 구조 비교">
</figure>

| 항목 | Bi-Encoder | CrossEncoder |
| --- | --- | --- |
| 입력 방식 | 질문과 문서를 각각 독립 인코딩 | 질문과 문서를 한 쌍으로 묶어 동시 입력 |
| 사전 색인 | 문서 벡터를 DB에 미리 저장 | 사전 색인 불가, 질의 시마다 추론 |
| 점수 성격 | 코사인 유사도 | 0.0~1.0 Sigmoid 상대 순위 점수 |
| 추론 비용 | 벡터 연산 중심으로 빠름 | 후보 `k`건마다 모델 순전파 필요 |
| 파이프라인 역할 | 1차 고속 후보 15건 확보 | 2차 정밀 재정렬 및 상위 4건 선별 |

- 전체 청크를 매번 CrossEncoder로 채점하면 지연이 커지므로 1차에서 추린 **15건 안팎의 후보에만 적용**합니다.
- CrossEncoder가 반환하는 `0.0`~`1.0` 점수는 절대 확률이 아니므로 **같은 질문의 후보끼리 순위를 가르는 기준**으로만 읽습니다.

---

## 2. 파이프라인 구조와 인프라 설정

### 2.1 핵심 구성 요소

| 구성 요소 | 설명 |
| --- | --- |
| `PGVectorStore` | `monomarket_wiki_chunks` 테이블에서 메타데이터 필터와 벡터 검색을 실행합니다. |
| `cat_filter` | `category` 컬럼에 SQL `WHERE` 조건을 걸어 1차 탐색 범위를 좁힙니다. |
| `CANDIDATE_K` | 1차 Bi-Encoder 단계에서 확보할 후보 청크 수를 `15`로 지정합니다. |
| `CrossEncoder` | `BAAI/bge-reranker-v2-m3` 모델로 질문과 후보 청크 쌍을 재채점합니다. |
| `TOP_K` | 리랭킹 후 LLM 프롬프트에 전달할 최종 청크 수를 `4`로 제한합니다. |
| `TEST_CASES` | 카테고리 필터 4건과 필터 없는 대조군 1건으로 비교 검증을 수행합니다. |

### 2.2 실습 파일 구조

```text
ai-engineering-lab/
├── .env                                        # DB · LiteLLM 접속 환경변수
├── infra/
│   └── docker-compose.yml                      # postgres · litellm 컨테이너 정의
└── part-03-rag/
    ├── pyproject.toml                          # RAG 실습 패키지 의존성
    ├── step-01-pgvector-rag/
    │   └── ask_rag.py                          # 기본 단일 벡터 검색 스크립트
    └── step-02-filter-rerank/
        └── rerank_rag.py                       # 사전 필터링 · 리랭킹 스크립트
```

`rerank_rag.py`는 1편에서 적재한 `monomarket_wiki_chunks` 테이블 24개 청크와 `infra` 서비스를 그대로 씁니다.

### 2.3 Docker Compose와 환경 변수

`infra/docker-compose.yml`의 `rag` 프로파일에는 벡터 DB `postgres`와 LLM 게이트웨이 `litellm`이 함께 묶여 있습니다.

```yaml
# infra/docker-compose.yml
# 로컬 실습용 공통 인프라
services:
  # LLM 게이트웨이
  litellm:
    image: ghcr.io/berriai/litellm:main-stable
    profiles: ["gateway", "rag", "graph", "agent", "all"]
    ports:
      - "127.0.0.1:4000:4000"
    # ...

  # 벡터 DB
  postgres:
    image: pgvector/pgvector:pg16
    profiles: ["rag", "graph", "agent", "all"]
    ports:
      - "127.0.0.1:5432:5432"
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-ai_user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-ai_password}
      POSTGRES_DB: ${POSTGRES_DB:-ai_lab}
    # ...
```

루트 `.env` 파일에서 PostgreSQL과 LiteLLM Proxy 접속 값을 맞춥니다.

```bash
POSTGRES_URL=postgresql://ai_user:ai_password@127.0.0.1:5432/ai_lab
LITELLM_BASE_URL=http://127.0.0.1:4000/v1
LITELLM_MASTER_KEY=sk-local-dev-key
```

---

## 3. 필터링과 CrossEncoder 리랭킹 구현

### 3.1 필수 라이브러리 설치

`rerank_rag.py` 구현에 필요한 Python 패키지는 일곱 가지입니다.

| 패키지 | 역할 |
| --- | --- |
| `langchain-core` | `Document`, `ChatPromptTemplate`, `Runnable` 인터페이스 제공 |
| `langchain-huggingface` | `HuggingFaceEmbeddings` 임베딩 래퍼 제공 |
| `langchain-openai` | LiteLLM Proxy 호출용 `ChatOpenAI` 제공 |
| `langchain-postgres` | `PGEngine`, `PGVectorStore` 벡터 저장소 연동 |
| `psycopg[binary]` | `postgresql+psycopg://` PostgreSQL 드라이버 |
| `sentence-transformers` | `CrossEncoder` 리랭킹 모델 로드 및 추론 |
| `python-dotenv` | `.env` 파일의 환경변수 로드 |

```bash
# 새 프로젝트에 필수 라이브러리 설치
uv init
uv add langchain-core langchain-huggingface langchain-openai \
  langchain-postgres "psycopg[binary]" sentence-transformers python-dotenv

# 실습 저장소를 클론한 경우
cd part-03-rag
uv sync
```

### 3.2 저장소와 모델 초기화

```python
# part-03-rag/step-02-filter-rerank/rerank_rag.py
import os

from dotenv import find_dotenv, load_dotenv
from langchain_core.documents import Document
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import Runnable
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_openai import ChatOpenAI
from langchain_postgres import PGEngine, PGVectorStore
from sentence_transformers import CrossEncoder

# 환경설정 로드
load_dotenv(find_dotenv())

POSTGRES_URL = os.getenv(
    "POSTGRES_URL", "postgresql://ai_user:ai_password@127.0.0.1:5432/ai_lab"
)
# ...

EMBEDDING_MODEL = "intfloat/multilingual-e5-small"
TABLE_NAME = "monomarket_wiki_chunks"
TOP_K = 4
RERANKER_MODEL = "BAAI/bge-reranker-v2-m3"
CANDIDATE_K = 15
```

임베딩과 벡터 저장소 연결 함수는 1편 색인 시와 같은 `passage: `, `query: ` 접두사와 정규화 옵션을 유지합니다.

```python
# 문서와 질문 접두사를 구분한 e5 임베딩 모델 초기화
def make_embeddings() -> HuggingFaceEmbeddings:
    return HuggingFaceEmbeddings(
        model_name=EMBEDDING_MODEL,
        encode_kwargs={"prompt": "passage: ", "normalize_embeddings": True},
        query_encode_kwargs={"prompt": "query: ", "normalize_embeddings": True},
    )


# 벡터 저장소 연결
def make_store() -> PGVectorStore:
    engine_url = POSTGRES_URL.replace("postgresql://", "postgresql+psycopg://", 1)
    return PGVectorStore.create_sync(
        engine=PGEngine.from_connection_string(engine_url),
        embedding_service=make_embeddings(),
        table_name=TABLE_NAME,
        metadata_columns=["source", "category"],
    )
```

- `metadata_columns=["source", "category"]`: 테이블에 분리해 둔 `category` 컬럼을 `PGVectorStore`가 필터 조건에 쓸 수 있게 지정합니다.

### 3.3 SQL 사전 필터링과 2단계 재정렬

1차 벡터 검색과 2차 CrossEncoder 재채점 함수를 분리해 파이프라인 단계를 구성합니다.

```python
# 메타데이터 필터를 적용한 벡터 검색
def retrieve(
    store: PGVectorStore,
    query: str,
    k: int = TOP_K,
    cat_filter: dict | None = None,
) -> list[Document]:
    return store.similarity_search(query, k=k, filter=cat_filter)


# CrossEncoder로 후보 청크 재채점
def rerank(
    reranker: CrossEncoder,
    query: str,
    candidates: list[Document],
    top_k: int = TOP_K,
) -> list[tuple[Document, float]]:
    ranked = reranker.rank(
        query, [doc.page_content for doc in candidates], top_k=top_k
    )
    return [(candidates[item["corpus_id"]], float(item["score"])) for item in ranked]
```

`retrieve_and_rerank()`는 1차로 `CANDIDATE_K = 15`건을 조회한 뒤 `rerank()`로 상위 4건만 추리고, `run_rag()`가 이를 `ask_grounded()`에 넘깁니다.

```python
# 1차 필터링 검색 후 2차 리랭킹
def retrieve_and_rerank(
    store: PGVectorStore,
    reranker: CrossEncoder,
    query: str,
    cat_filter: dict | None = None,
    k: int = CANDIDATE_K,
    top_k: int = TOP_K,
) -> list[tuple[Document, float]]:
    candidates = retrieve(store, query, k=k, cat_filter=cat_filter)
    if not candidates:
        return []
    return rerank(reranker, query, candidates, top_k=top_k)


# 필터링과 리랭킹을 적용한 RAG 실행
def run_rag(
    store: PGVectorStore,
    chain: Runnable,
    query: str,
    reranker: CrossEncoder,
    cat_filter: dict | None = None,
) -> tuple[list[tuple[Document, float]], str]:
    reranked = retrieve_and_rerank(store, reranker, query, cat_filter=cat_filter)
    answer = ask_grounded(chain, query, [doc for doc, _ in reranked])
    return reranked, answer
```

- `filter=cat_filter`: `{"category": "promo"}` 같은 딕셔너리를 넘기면 SQL `WHERE` 절로 먼저 범위를 좁히고, `None`이면 전체 청크를 대상으로 검색합니다.
- `if not candidates:`: 필터 조건에 맞는 청크가 0건일 때 빈 리스트가 `reranker.rank()`로 넘어가 오류가 나는 상황을 막습니다.
- `k=15`와 `top_k=4` 분리: 1차 후보 폭을 넓혀 누락을 줄이고, 2차에서 상위 4건만 남겨 프롬프트 노이즈를 줄입니다.

### 3.4 테스트 케이스와 비교 실행

카테고리 필터를 지정한 4개 질문과 필터를 비운 1개 대조군 질문으로 사전 필터와 리랭커 효과를 분리해 확인합니다.

```python
# 카테고리 필터 4건과 필터 없는 대조군 1건
TEST_CASES = [
    (
        {"category": "promo"},
        "일반 회원도 단순변심 왕복배송비 6,000원을 면제받을 수 있는 "
        "기획전 무료 반품 우대 조건과 운영 기간은 무엇인가요?",
    ),
    (
        {"category": "seller"},
        "노르딕리빙과 한빛테크의 출고 물류센터 위치와 "
        "B2B 기업 단체 주문 최소 수량은 각각 어떻게 되나요?",
    ),
    (
        {"category": "policy"},
        "쿠팡·네이버·11번가 등 타사 오픈마켓 주문 건의 환불 가능 여부와 "
        "제주·도서산간 단순변심 반품 왕복배송비, 고객센터 운영시간은?",
    ),
    (
        {"category": "product"},
        "한빛 에어독 65W GaN 멀티충전기(HT-65G)의 판매가·포트 사양과 "
        "초기 불량 보증·반품 규정은 어떻게 되나요?",
    ),
    (
        None,
        "모노플러스 유료 멤버십의 월 이용요금과 적립률, 그리고 "
        "무료 반품 쿠폰이 제외되는 반품 불가 예외 2종은 무엇인가요?",
    ),
]
```

`main()`에서는 가중치 로딩 비용이 큰 `CrossEncoder`를 반복문 바깥에서 한 번만 초기화해 모든 질문에 재사용합니다.

```python
def main() -> None:
    store = make_store()
    chain = PROMPT | make_llm()
    reranker = CrossEncoder(RERANKER_MODEL)

    for idx, (cat_filter, query) in enumerate(TEST_CASES, 1):
        reranked, answer = run_rag(
            store, chain, query, reranker, cat_filter=cat_filter
        )
        print_result(idx, len(TEST_CASES), query, reranked, answer, cat_filter=cat_filter)
```

---

## 4. 로컬 실행과 Before/After 실측 결과

### 4.1 컨테이너 기동과 스크립트 실행

먼저 `rag` 프로파일로 PostgreSQL `pgvector`와 LiteLLM Proxy 컨테이너를 띄우고 1편에서 적재한 24개 청크가 있는지 확인합니다.

```bash
# 1. rag 프로파일 서비스 기동 및 상태 확인
cd infra
docker compose --profile rag up -d
docker compose --profile rag ps

# 2. 1편 적재 청크 24건 확인
docker compose exec postgres psql -U ai_user -d ai_lab \
  -c "SELECT COUNT(*) FROM monomarket_wiki_chunks;"
```

같은 질문 5건에 대해 기본 벡터 검색인 `step-01-pgvector-rag/ask_rag.py`와 필터링·리랭킹 스크립트인 `step-02-filter-rerank/rerank_rag.py`를 차례로 실행합니다.

```bash
cd ../part-03-rag
uv run python step-01-pgvector-rag/ask_rag.py
uv run python step-02-filter-rerank/rerank_rag.py
```

- `rerank_rag.py` 첫 실행 시 Hugging Face에서 `BAAI/bge-reranker-v2-m3` 가중치를 로컬 캐시로 내려받으며, 이후 실행부터는 캐시를 바로 읽습니다.

### 4.2 질문 5건 Before/After 실측 요약

1편에서 적재한 24개 청크 테이블을 기준으로 두 경로 모두 같은 근거 프롬프트와 `temperature=0.0`을 쓰고, 로컬 LiteLLM Proxy의 Ollama 폴백 모델 `qwen2.5:3b`로 생성한 결과입니다.

| 질문 의도 · 필터 | Before 기본 벡터 Top-4 | After 필터 + 리랭킹 Top-4 |
| --- | --- | --- |
| 기획전 무료 반품·기간 · `promo` | 반품 정책이 1위, 기획전 기간 청크 탈락으로 확인 불가 | 기획전 두 청크가 1·2위 `0.9678`, `0.1507`로 올라 정답 |
| 입점사 출고지·B2B 최소수량 · `seller` | 기획전 문서가 1·3·4위 점령, 한빛테크 탈락으로 확인 불가 | 노르딕리빙·한빛테크가 1~4위 `0.9665`~`0.0098`로 정답 |
| 타사 환불·제주 반품비·CS · `policy` | 고객센터 정책 탈락, 입점사·기획전 혼입으로 확인 불가 | 반품·고객센터 정책 회수로 타사 환불·CS 정답, 제주 반품비만 오계산 |
| 멀티충전기 사양·보증·반품 · `product` | 입점사 문서가 1위였으나 상품 문서가 3위에 들어 정답 | 상품 문서가 1위 `0.9996`·3위 `0.5918`로 승격, 미개봉 규정 보강 |
| 멤버십·반품 예외 2종 · 전체 검색 | 예외 2종 청크 탈락, 노르딕리빙이 예외라는 환각 발생 | 필터 없이 예외 청크를 3위 `0.9284`로 회수해 환각 해소 |

- **기획전 노이즈 차단**: 입점사 질문에서는 B2B 표현이 겹친 기획전 문서 두 건이 기본 검색 상위 4칸 중 3칸을 차지했지만, `seller` 필터와 리랭킹으로 용인 통합·인천 자체 물류센터와 최소 수량 100개·50개를 모두 회수했습니다.
- **정답 문서 승격과 세부 보강**: 멀티충전기 질문은 기본 검색에서도 답을 맞혔지만, 리랭킹 후 해당 상품 문서가 1위 `0.9996`으로 올라오며 미개봉 7일 이내 단순변심 반품과 왕복배송비 6,000원 규정까지 함께 채웠습니다.

### 4.3 필터 없는 대조군과 복합 질문 분석

사전 필터를 끈 5번 대조군에서는 리랭커만으로도 검색 순위와 답변이 크게 달라졌습니다. 로그의 파일명은 `번호_카테고리_주제.md` 형식이며, 긴 질문과 답변은 가독성을 위해 줄바꿈과 `...`으로 줄였습니다.

```text
[질문 5/5] 필터: 없음 (전체 검색)
Q: 모노플러스 유료 멤버십의 월 이용요금과 적립률, 그리고
   무료 반품 쿠폰이 제외되는 반품 불가 예외 2종은 무엇인가요?

[Before | 기본 벡터 Top-4]
  1. 03_policy_membership_cs.md (policy) | 점수: -
  2. 02_policy_return_refund.md (policy) | 점수: -
  3. 11_promo_winter_homecafe.md (promo) | 점수: -
  4. 04_seller_nordic_living.md (seller) | 점수: -
  답변:
    모노플러스 유료 멤버십의 월 이용요금은 4,900원이며, 적립률은 3%입니다.
    무료 반품 쿠폰이 제외되는 반품 불가 예외 2종은 다음과 같습니다:
    1. **반품 불가 예외 상품**: 정확한 상품 목록은 제공되지 않았습니다. ...
    2. **노르딕리빙 상품**: 기획전 기간 동안 `노르딕리빙` 참여 상품에 한해
       일반 회원에게도 무료 반품 쿠폰이 제공되지만, ...

[After  | 필터 + CrossEncoder 리랭킹 Top-4]
  1. 03_policy_membership_cs.md (policy) | 점수: 0.9578
  2. 06_seller_fresh_table.md (seller) | 점수: 0.9306
  3. 02_policy_return_refund.md (policy) | 점수: 0.9284
  4. 02_policy_return_refund.md (policy) | 점수: 0.7864
  답변:
    모노플러스 유료 멤버십의 월 이용요금은 4,900원이며, 적립률은 3%입니다.
    무료 반품 쿠폰이 제외되는 반품 불가 예외 2종은 다음과 같습니다:
    1. **전자기기 밀봉 씰 개봉**: 밀봉 씰이 개봉된 전자기기는 단순변심 반품이 불가하다.
    2. **신선식품**: 신선식품은 단순변심 반품이 불가하며, 파손·변질 등 하자가 발생 시에만
       무료 교환·환불이 가능하다.
    [출처: 03_policy_membership_cs.md, 02_policy_return_refund.md]
```

Before에서는 반품·환불 정책 앞부분만 들어오고 정작 "반품 불가 예외 2종" 청크가 상위 4칸 밖으로 밀렸습니다. 빈자리에 겨울 홈카페 기획전과 노르딕리빙 문서가 들어오자 LLM이 노르딕리빙 상품을 예외 항목으로 지어냈고, After에서는 필터 없이도 CrossEncoder가 후보 15건 속 예외 청크에 `0.9284`점을 매겨 3위로 끌어올려 환각을 바로잡았습니다.

3번 정책 질문에서는 검색을 개선해도 생성 단계에서 오답이 나는 경우가 남았습니다. Before는 통째로 "문서에서 확인 불가"로 실패했지만, After는 반품·환불 정책 두 청크를 `0.9326`점과 `0.8779`점으로, 고객센터 정책을 `0.0146`점으로 회수해 타사 오픈마켓 환불 불가와 고객센터 운영시간을 정확히 답했습니다.

그런데 세 번째 세부 질문인 제주·도서산간 단순변심 반품 왕복배송비에서는 문서에 적힌 `12,000원` 대신 `9,000원`이라는 오답이 나왔습니다.

- **2위 반품·환불 정책 `0.8779`**: 일반 왕복배송비 6,000원과 제주·도서산간 왕복 12,000원을 명시합니다.
- **3위 배송·출고 정책 `0.0225`**: 일반 출고 시 부과되는 제주·도서산간 추가 배송비 3,000원을 명시합니다.

`top_k=4`를 무조건 채우다 보니 점수가 `0.0225`에 불과한 배송 정책 청크까지 컨텍스트에 실렸고, 로컬 3B 모델 `qwen2.5:3b`가 일반 왕복배송비 6,000원에 편도 추가 배송비 3,000원을 임의로 더해 9,000원으로 계산했습니다. 세 가지 주제를 한 번에 묻는 복합 질문에서는 고객센터 운영시간이 담긴 4위 청크 역시 `0.0146`으로 낮게 채점되므로 단순 점수 컷오프로 낮은 청크를 자르기도 어렵습니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-03-rag/step-02-filter-rerank)
