---
title: "RAG: PostgreSQL pgvector 기본 구현"
excerpt: "RAG의 기본 원리와 청킹·임베딩 개념을 정리하고, PostgreSQL pgvector와 LangChain으로 사내 위키 문서 12건을 색인해 근거 기반 질의응답과 문서 외 거절까지 로컬에서 구현해 검증합니다."
categories:
  - AI
tags:
  - RAG
  - PostgreSQL
  - pgvector
  - LangChain
date: 2026-12-14 18:10:00 +0900
last_modified_at: 2026-12-15 10:18:00 +0900
toc: true
toc_sticky: true
toc_label: "목차"
---

{% capture series_nav %}
**RAG 시리즈**

1. **RAG: PostgreSQL pgvector 기본 구현** *(현재 글)*
2. [RAG: 메타데이터 사전 필터링과 CrossEncoder 2단계 리랭킹 구현](/ai/rag-filter-rerank-guide/)
{% endcapture %}

<div class="notice--info">{{ series_nav | markdownify }}</div>

사내 위키나 쇼핑몰 운영 정책처럼 자주 바뀌는 비공개 문서를 LLM에게 물어보면 문제가 생깁니다. 사전 학습 시점 이후의 내용은 알지 못해 그럴듯한 문장으로 없는 규정을 지어내는 환각이 발생하죠.

RAG는 질문이 들어올 때마다 외부 저장소에서 관련 문서 조각을 찾아 프롬프트 근거로 함께 넘기는 방식입니다. RAG의 기본 원리와 청킹·임베딩 개념을 짚고, 이커머스 위키 문서 12건을 PostgreSQL `pgvector`에 24개 청크로 적재해 근거 기반 답변과 문서 외 거절까지 로컬에서 직접 구현해 검증합니다.

## 왜 RAG와 pgvector를 함께 쓸까

### 프롬프트, 긴 컨텍스트, 파인튜닝과 비교

외부 지식을 모델 답변에 반영하는 방법은 문제 성격에 따라 네 가지로 갈립니다.

| 방식 | 주된 용도 | 문서 변경 반영 | 주의할 점 |
| --- | --- | --- | --- |
| 프롬프트 | 출력 형식 지정, 단순 분류·요약 | 지침 수정으로 즉시 반영 | 담을 수 있는 외부 지식 범위가 좁음 |
| 긴 컨텍스트 | 소수 문서 전체를 한 번에 분석 | 입력 교체로 즉시 반영 | 문서가 늘수록 토큰 비용과 지연 증가 |
| RAG | 사내 위키·매뉴얼 기반 근거 답변 | 색인 재적재로 바로 반영 | 검색 품질이 답변 정확도를 좌우 |
| 파인튜닝 | 고정된 말투·출력 패턴 내재화 | 데이터 준비 후 재학습 필요 | 최신 사실 주입 용도로는 비효율적 |

사내 정책이나 기획전 조건처럼 최신성과 출처가 중요한 영역에는 RAG가 잘 맞습니다.

- **재학습 없는 갱신** — 문서가 바뀌어도 모델을 다시 학습하지 않고 색인만 갱신하면 바로 반영됩니다.
- **출처 표기와 거절 제어** — 참고한 문서를 답변에 함께 밝히거나, 근거가 없을 때 답변을 거절하도록 제어하기 쉽습니다.

### 오프라인 인덱싱과 온라인 검색·생성

RAG 파이프라인은 문서를 미리 가공해 두는 단계와, 질문이 들어올 때 답을 만드는 두 단계로 나뉩니다.

<figure>
  <img src="/assets/images/posts/ai/rag-pgvector-guide/pipeline.svg"
       alt="오프라인 인덱싱 단계에서 ingest.py가 위키 마크다운 12건을 500자 단위로 80자 겹쳐 청킹하고 e5-small passage 접두사로 임베딩해 pgvector에 384차원 24개 청크로 적재하며, 온라인 질의 및 생성 단계에서 ask_rag.py가 질문을 query 접두사로 임베딩해 코사인 유사도 상위 4개 청크를 조회하고 출처 헤더와 거절 규칙을 조합해 LLM 답변을 생성하는 2단계 파이프라인">
  <figcaption>그림 1. 문서 변경 시 실행하는 오프라인 인덱싱과 질문마다 실행하는 온라인 검색·생성이 <code>pgvector</code> 테이블 하나로 이어집니다.</figcaption>
</figure>

- **오프라인 인덱싱** — 원본 문서를 청크로 쪼개 벡터로 변환한 뒤 DB에 저장하며, 문서가 추가되거나 바뀔 때만 실행합니다.
- **온라인 검색·생성** — 사용자 질문을 같은 모델로 벡터화해 유사한 상위 청크를 조회하고, 프롬프트에 묶어 LLM 답변을 만듭니다.

### 청킹, 임베딩, pgvector의 역할

- **청킹** — 문서를 통째로 넣으면 핵심 의미가 희석되고 너무 작게 자르면 문맥이 끊기므로, 문단·문장 경계를 지켜 일정 길이와 겹침으로 나눕니다.
- **임베딩** — 텍스트를 고정 길이 숫자 벡터로 바꿔, 표현이 달라도 의미가 비슷한 문장을 벡터 공간의 가까운 거리로 찾습니다.
- **pgvector** — 별도 벡터 DB를 이중 운영하지 않고 기존 PostgreSQL 안에서 벡터·원문·메타데이터를 한 트랜잭션과 SQL 필터로 함께 관리합니다.

## 실행 환경 구성

### 프로젝트 구조와 사전 준비

로컬에서 바로 실행할 수 있도록 단독 프로젝트 구조로 구성합니다.

```text
pgvector-rag/
├── .env                  # DB·LiteLLM 접속 정보
├── docker-compose.yml    # PostgreSQL pgvector 컨테이너
├── data/
│   └── monomarket_wiki/  # 위키 마크다운 문서 12건
├── ingest.py             # 색인 스크립트
└── ask_rag.py            # 질의응답 스크립트
```

- **로컬 LLM 게이트웨이** — [macOS에서 Ollama 설치하고 실행하기](/ai/macbook-ollama-local-setup/)와 [LiteLLM Proxy로 멀티 모델 게이트웨이 구성하기](/ai/litellm-proxy-multi-model-gateway/) 환경이 실행 중이어야 합니다.
- **실습 위키 데이터** — 색인 대상인 모노마켓 위키 마크다운 문서 12건을 `data/monomarket_wiki/` 아래에 준비합니다.
- **실행 도구** — Docker, Python 3.11 이상, `uv`를 사용합니다.

### 환경변수 설정

DB와 LiteLLM Proxy 접속 정보를 `.env` 파일에 적습니다. OpenAI API를 직접 쓰는 환경이라면 뒤의 `ask_rag.py`에서 `ChatOpenAI` 접속 설정만 바꾸면 됩니다.

```bash
# .env
POSTGRES_USER=ai_user
POSTGRES_PASSWORD=ai_password
POSTGRES_DB=ai_lab
POSTGRES_URL=postgresql://ai_user:ai_password@127.0.0.1:5432/ai_lab

LITELLM_MASTER_KEY=sk-local-dev-key
LITELLM_BASE_URL=http://127.0.0.1:4000/v1
```

### pgvector 컨테이너 구성

PostgreSQL 16과 `pgvector` 확장이 포함된 공식 이미지로 `docker-compose.yml`을 작성합니다.

```yaml
# docker-compose.yml
services:
  postgres:
    image: pgvector/pgvector:pg16
    ports:
      - "127.0.0.1:5432:5432"
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-ai_user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-ai_password}
      POSTGRES_DB: ${POSTGRES_DB:-ai_lab}
    healthcheck:
      test: >-
        pg_isready -U ${POSTGRES_USER:-ai_user}
        -d ${POSTGRES_DB:-ai_lab}
      interval: 5s
      timeout: 5s
      retries: 10
    volumes:
      - pgdata:/var/lib/postgresql/data
    deploy:
      resources:
        limits:
          memory: 1g

volumes:
  pgdata:
```

- **로컬 바인딩** — `127.0.0.1`에만 포트를 열어 DB의 외부 노출을 막습니다.
- **헬스체크** — 컨테이너 기동 직후 DB 준비가 끝나기 전에 스크립트가 먼저 접속해 실패하는 상황을 방지합니다.
- **메모리 제한** — 로컬 장비에서 컨테이너가 메모리를 과도하게 점유하지 않도록 1GB 상한을 둡니다.

### 컨테이너 기동과 패키지 설치

`postgres` 컨테이너를 띄워 `healthy` 상태를 확인한 뒤 Python 가상환경과 필수 패키지를 설치합니다.

```bash
docker compose up -d
docker compose ps   # STATUS에 healthy가 보이면 DB 준비 완료

uv init --python 3.11
uv add langchain-core langchain-openai langchain-postgres \
  langchain-huggingface langchain-text-splitters \
  "psycopg[binary]" sentence-transformers python-dotenv
```

## 위키 문서 청킹과 pgvector 적재

### 색인 스크립트 작성

위키 마크다운 12건을 읽어 청킹하고, 임베딩과 메타데이터를 `monomarket_wiki_chunks` 테이블에 적재하는 `ingest.py`를 작성합니다.

```python
# ingest.py
import os
from pathlib import Path

import psycopg
from dotenv import find_dotenv, load_dotenv
from langchain_core.documents import Document
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_postgres import Column, PGEngine, PGVectorStore
from langchain_text_splitters import RecursiveCharacterTextSplitter

load_dotenv(find_dotenv())

POSTGRES_URL = os.getenv(
    "POSTGRES_URL", "postgresql://ai_user:ai_password@127.0.0.1:5432/ai_lab"
)
WIKI_DIR = Path(__file__).resolve().parent / "data" / "monomarket_wiki"
EMBEDDING_MODEL = "intfloat/multilingual-e5-small"
TABLE_NAME = "monomarket_wiki_chunks"
CHUNK_SIZE = 500
CHUNK_OVERLAP = 80
VECTOR_SIZE = 384


def load_wiki_documents() -> list[Document]:
    return [
        Document(
            page_content=path.read_text(encoding="utf-8"),
            metadata={"source": path.name, "category": path.stem.split("_")[1]},
        )
        for path in sorted(WIKI_DIR.glob("*.md"))
    ]


def make_embeddings() -> HuggingFaceEmbeddings:
    return HuggingFaceEmbeddings(
        model_name=EMBEDDING_MODEL,
        encode_kwargs={"prompt": "passage: ", "normalize_embeddings": True},
        query_encode_kwargs={"prompt": "query: ", "normalize_embeddings": True},
    )


def index_documents(
    chunks: list[Document], embeddings: HuggingFaceEmbeddings
) -> PGVectorStore:
    engine_url = POSTGRES_URL.replace("postgresql://", "postgresql+psycopg://", 1)
    engine = PGEngine.from_connection_string(engine_url)
    engine.init_vectorstore_table(
        table_name=TABLE_NAME,
        vector_size=VECTOR_SIZE,
        metadata_columns=[Column("source", "TEXT"), Column("category", "TEXT")],
        overwrite_existing=True,
    )
    store = PGVectorStore.create_sync(
        engine=engine,
        embedding_service=embeddings,
        table_name=TABLE_NAME,
        metadata_columns=["source", "category"],
    )
    store.add_documents(chunks)
    return store


def main() -> None:
    docs = load_wiki_documents()
    chunks = RecursiveCharacterTextSplitter(
        chunk_size=CHUNK_SIZE, chunk_overlap=CHUNK_OVERLAP
    ).split_documents(docs)

    store = index_documents(chunks, make_embeddings())
    with psycopg.connect(POSTGRES_URL) as conn:
        total = conn.execute(f"SELECT COUNT(*) FROM {TABLE_NAME}").fetchone()[0]
    print(f"원본 문서: {len(docs)}건 -> DB 저장 청크: {total}개 (테이블: {TABLE_NAME})")

    query = "단순변심 반품 기한과 왕복배송비 기준"
    print(f"\n[샘플 검색] {query}")
    for idx, doc in enumerate(store.similarity_search(query, k=2), 1):
        snippet = doc.page_content.replace("\n", " ")[:90]
        print(f"{idx}. [{doc.metadata['source']} | {doc.metadata['category']}] {snippet}...")


if __name__ == "__main__":
    main()
```

### 색인 핵심 설정

`PGEngine` 내부의 SQLAlchemy가 `psycopg` v3 드라이버를 쓰도록 접속 URL 스킴을 `postgresql+psycopg://`로 바꿨으며, 검색 품질과 재실행 안정성은 아래 네 가지 옵션이 좌우합니다.

- **청킹 500자 · 80자 겹침** — 문단·문장 경계를 우선 지키되 인접 청크를 80자 겹쳐 정책 조건 단절을 막습니다.
- **e5 비대칭 접두사와 정규화** — 문서에 `passage: `, 질문에 `query: `를 붙여 학습 분포를 맞추고 L2 정규화로 방향만 비교합니다.
- **차원 일치와 중복 방지** — `vector(384)`를 모델 차원과 맞추고 `overwrite_existing=True`로 재실행 시 중복 적재를 막습니다.
- **메타데이터 컬럼 분리** — `source`와 `category`를 별도 `TEXT` 컬럼으로 두어 출처 표기와 SQL 사전 필터링에 바로 씁니다.

### 적재 결과와 샘플 검색 확인

색인 스크립트를 실행해 적재 건수와 첫 샘플 검색 결과를 확인합니다. 긴 청크 미리보기 뒷부분은 줄 끝을 잘라 표시했습니다.

```bash
uv run python ingest.py
```

```text
원본 문서: 12건 -> DB 저장 청크: 24개 (테이블: monomarket_wiki_chunks)

[샘플 검색] 단순변심 반품 기한과 왕복배송비 기준
1. [02_policy_return_refund.md | policy] --- title: 모노마켓 반품·교환·환불 정책 ...
2. [11_promo_winter_homecafe.md | promo] ## 공식 할인 혜택 - 두 참여 상품을 동시 구매할 경우 ...
```

- **카테고리별 분포** — 위키 문서 12건이 `policy` 6개, `product` 8개, `promo` 4개, `seller` 6개로 총 24개 청크에 저장됩니다.
- **재실행과 인덱스 기준** — 2회 연속 실행해도 중복 없이 24개가 유지되며, 수만 건 이상으로 커질 때 HNSW나 IVFFlat 인덱스를 추가합니다.
- **검색 노이즈 징후** — 반품 기준 샘플 검색 2위에 반품 정책 대신 겨울 홈카페 기획전 문서가 잡히는 현상이 보입니다.

## 유사 청크 검색과 근거 기반 답변 생성

### 질의응답 스크립트 작성

저장된 테이블에서 질문과 가장 가까운 상위 4개 청크를 조회해 근거 기반 답변을 생성하는 `ask_rag.py`를 작성합니다.

```python
# ask_rag.py
import os

from dotenv import find_dotenv, load_dotenv
from langchain_core.documents import Document
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import Runnable
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_openai import ChatOpenAI
from langchain_postgres import PGEngine, PGVectorStore

load_dotenv(find_dotenv())

POSTGRES_URL = os.getenv(
    "POSTGRES_URL", "postgresql://ai_user:ai_password@127.0.0.1:5432/ai_lab"
)
BASE_URL = os.getenv("LITELLM_BASE_URL", "http://127.0.0.1:4000/v1")
API_KEY = os.getenv("LITELLM_MASTER_KEY", "sk-local-dev-key")

EMBEDDING_MODEL = "intfloat/multilingual-e5-small"
TABLE_NAME = "monomarket_wiki_chunks"
LLM_MODEL = "smart"

QUESTIONS = [
    "프레시테이블의 출고 마감 시간과 신선식품 단순변심 반품 규정은 어떻게 되나요?",
    "2026 겨울 홈카페 기획전의 공식 쿠폰 할인 혜택과 노르딕리빙 무료 반품 우대 내용은 무엇인가요?",
    "모노마켓 오프라인 플래그십 스토어의 강남점 주소와 주차 요금은 얼마인가요?",
]

PROMPT = ChatPromptTemplate.from_messages([
    (
        "system",
        "제공된 [근거 문서]의 모든 문서를 빠짐없이 확인해 한국어로 간결하게 답하라. "
        "각 문서의 출처, 수치, 기간, 조건을 혼동하지 말고 정확히 인용하며, "
        "근거 문서에 답이 있으면 답변 끝에 `[출처: 파일명]`을 표기하라. "
        "[근거 문서]에 없는 내용은 추측하지 말고 출처 표기 없이 "
        "'문서에서 확인 불가'로 명시하라.",
    ),
    ("human", "[근거 문서]\n{context}\n\n[질문]\n{question}"),
])


def make_store() -> PGVectorStore:
    engine_url = POSTGRES_URL.replace("postgresql://", "postgresql+psycopg://", 1)
    embeddings = HuggingFaceEmbeddings(
        model_name=EMBEDDING_MODEL,
        encode_kwargs={"prompt": "passage: ", "normalize_embeddings": True},
        query_encode_kwargs={"prompt": "query: ", "normalize_embeddings": True},
    )
    return PGVectorStore.create_sync(
        engine=PGEngine.from_connection_string(engine_url),
        embedding_service=embeddings,
        table_name=TABLE_NAME,
        metadata_columns=["source", "category"],
    )


def make_llm() -> ChatOpenAI:
    return ChatOpenAI(
        model=LLM_MODEL,
        base_url=BASE_URL,
        api_key=API_KEY,
        temperature=0.0,
        max_tokens=512,
    )


def format_context(docs: list[Document]) -> str:
    return "\n---\n".join(
        f"[문서 {idx} | 출처: {doc.metadata['source']}]\n{doc.page_content}"
        for idx, doc in enumerate(docs, 1)
    )


def ask_grounded(chain: Runnable, question: str, docs: list[Document]) -> str:
    return chain.invoke(
        {"context": format_context(docs), "question": question}
    ).content.strip()


def main() -> None:
    store = make_store()
    chain = PROMPT | make_llm()

    for idx, query in enumerate(QUESTIONS, 1):
        docs = store.similarity_search(query, k=4)
        sources = list(dict.fromkeys(doc.metadata["source"] for doc in docs))
        answer = ask_grounded(chain, query, docs)

        print(f"\n[질문 {idx}] {query}")
        print(f"검색 출처: {', '.join(sources)}")
        print(f"답변:\n{answer}")


if __name__ == "__main__":
    main()
```

### 검색과 프롬프트 핵심 설정

- **임베딩 옵션 일치** — `make_store()`에 색인과 같은 모델, 접두사, L2 정규화를 유지해야 같은 벡터 공간에서 비교됩니다.
- **상위 4개 청크 조회** — `k=4`로 여러 문서에 걸친 조건을 함께 회수하면서 무관한 컨텍스트 유입을 줄입니다.
- **출처 헤더 구분** — `format_context()`가 청크마다 출처 헤더와 구분선을 붙여 문서 간 수치·조건 혼동을 막습니다.
- **추측 억제와 거절 규칙** — `temperature=0.0`과 `max_tokens=512`로 추측을 줄이고, 근거 밖 질문은 거절하도록 프롬프트에 명시합니다.

## 실행 검증: 근거 인용과 문서 외 거절

### 문서 내 답변과 문서 외 거절 확인

질의응답 스크립트를 실행해 위키에 근거가 있는 질문 2건과 문서에 없는 질문 1건을 확인합니다.

```bash
uv run python ask_rag.py
```

24개 청크 테이블을 기준으로 로컬 LiteLLM Proxy의 Ollama 폴백 모델 `qwen2.5:3b`, `temperature=0.0` 조건에서 실행한 결과입니다.

| 질문 의도 | 검색 출처 | 확인 결과 |
| --- | --- | --- |
| 문서 내 · 프레시테이블 출고 마감, 신선식품 반품 규정 | 겨울 홈카페 기획전, 프레시테이블 입점사 안내, 아티잔 블렌드 상품 안내 | 평일 낮 12시 마감, 신선식품 단순변심 반품 불가 예외, 파손·변질 시 사진 2장과 주문번호 제출 기준 정확 응답 |
| 문서 내 · 2026 겨울 홈카페 쿠폰, 노르딕리빙 반품 우대 | 겨울 홈카페 기획전, 노르딕리빙 입점사 안내, 모노 전기포트 상품 안내 | 2종 동시 구매 10% 쿠폰, MK-200 일반 회원 무료 반품 쿠폰 1회와 왕복배송비 6,000원 한시 면제 정확 응답 |
| 문서 외 · 모노마켓 강남점 주소, 주차 요금 | 멤버십·고객센터 정책, 모노 전기포트 상품 안내, 반품·환불 정책, 겨울 홈카페 기획전 | 관련 문서가 검색됐지만 없는 주소와 주차 요금을 지어내지 않고 미제공 사실 안내 후 거절 |

로그의 파일명은 `번호_카테고리_주제.md` 형식이며, 질문 1번과 3번의 실제 출력에서 긴 문장은 가독성을 위해 줄바꿈했습니다.

```text
[질문 1] 프레시테이블의 출고 마감 시간과 신선식품 단순변심 반품 규정은 어떻게 되나요?
검색 출처: 11_promo_winter_homecafe.md, 06_seller_fresh_table.md, 10_product_artisan_blend.md
답변:
프레시테이블의 출고 마감 시간은 평일 낮 12시입니다.
이 시간 이후 결제한 상품은 다음 영업일에 출고됩니다. (제주·도서산간 추가 배송비 3,000원 추가)

신선식품 단순변심 반품 규정은 다음과 같습니다:
- `모노마켓 반품·교환·환불 정책`의 **신선식품 단순변심 반품 불가 예외**가 적용되며,
  `모노플러스` 무료 반품 쿠폰 대상에서 제외된다.
- 다만, 파손 또는 변질 등 하자가 발생한 경우, 수령 상품 사진 2장과 주문번호를 제출하면
  전담 상담원 확인 후 무료 재발송 또는 환불로 처리된다.

따라서, 신선식품의 경우 일반 반품·교환·환불 절차가 적용되지 않고,
파손·변질 등에 따른 예외 조건만이 적용됩니다.

[질문 3] 모노마켓 오프라인 플래그십 스토어의 강남점 주소와 주차 요금은 얼마인가요?
검색 출처: 03_policy_membership_cs.md, 07_product_mono_kettle.md, 02_policy_return_refund.md, 11_promo_winter_homecafe.md
답변:
문서에서 주소와 주차 요금에 대한 정보는 제공되지 않았습니다.
`[출처: 03_policy_membership_cs.md]`, `[출처: 07_product_mono_kettle.md]`,
`[출처: 02_policy_return_refund.md]`, `[출처: 11_promo_winter_homecafe.md]` 문서들은
모노마켓의 멤버십, 고객센터, 보안 정책, 제품, 반품·교환·환불 정책, 프로모션 등에 대한 정보를 제공하지만,
오프라인 플래그십 스토어의 주소와 주차 요금은 해당 정보에 포함되어 있지 않습니다.
`[문서 1]`, `[문서 2]`, `[문서 3]`, `[문서 4]` 모두 모노마켓의 정책과 관련된 정보를 제공하지만,
주차 요금과 주소에 대한 정보는 제공되지 않았습니다.
```

- **근거 인용과 거절 동작** — 문서 내 질문 2건은 수치와 예외 조건을 정확히 답했고, 문서 외 질문 3번도 없는 주소와 주차 요금을 지어내지 않았습니다.
- **소형 모델 형식 한계** — `qwen2.5:3b`는 거절 자체는 해냈지만, 출처 표기 없이 `'문서에서 확인 불가'`만 출력하라는 형식 지시까지는 엄격히 지키지 못했습니다.

### 기본 벡터 검색의 노이즈와 다음 단계

질문 1번의 답변 자체는 맞았지만, 검색 출처 1위에 입점사나 반품 정책 대신 **겨울 홈카페 기획전 문서**가 먼저 올라왔습니다. 단일 벡터 검색이 카테고리를 구분하지 않고 "프레시테이블", "출고 마감", "반품", "배송비" 같은 겹치는 표현만 점수순으로 뽑아 왔기 때문이죠.

이런 검색 노이즈를 줄이려면 기본 벡터 검색 앞뒤에 두 단계를 덧붙입니다.

- **SQL 사전 필터링** — 테이블에 분리해 둔 `category` 컬럼으로 검색 전에 무관한 카테고리를 후보에서 제외합니다.
- **CrossEncoder 리랭킹** — 초기 후보를 넉넉히 조회한 뒤 질문과 청크를 쌍으로 다시 읽어 상위 컨텍스트 순도를 높입니다.

이어지는 [RAG: 메타데이터 사전 필터링과 CrossEncoder 2단계 리랭킹 구현](/ai/rag-filter-rerank-guide/)에서 지금 만든 `pgvector` 테이블에 두 단계를 붙여 Before/After 실측 변화를 확인합니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-03-rag/step-01-pgvector-rag)
