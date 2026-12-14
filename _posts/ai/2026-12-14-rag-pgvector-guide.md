---
title: "RAG: PostgreSQL pgvector 기본 구현"
excerpt: "RAG의 핵심 구조와 청킹·임베딩·벡터 DB 파라미터를 정리하고, PostgreSQL pgvector와 LangChain으로 기본 파이프라인을 구현해 검증한 내용을 담았습니다."
categories:
  - AI
tags:
  - RAG
  - PostgreSQL
  - pgvector
  - LangChain
date: 2026-12-14 18:10:00 +0900
toc: true
toc_sticky: true
toc_label: "목차"
---

![PostgreSQL pgvector 기반 기본 RAG 파이프라인: 모노마켓 위키 문서 12건을 청킹하고 임베딩해 pgvector 테이블에 24개 청크로 적재한 뒤 상위 4개 청크를 검색해 근거 기반 답변을 생성하는 구조](/assets/images/posts/ai/rag-pgvector-guide/hero.svg)

LLM은 학습 시점 이후의 최신 정보나 사내 위키 같은 비공개 문서를 알지 못합니다. RAG는 질문 시점에 외부 저장소에서 관련 문서를 찾아 프롬프트에 근거로 함께 넣어 이 한계를 보완하는 구조입니다. RAG의 개념과 핵심 파라미터를 정리하고, PostgreSQL `pgvector`와 LangChain으로 기본 파이프라인을 구현해 확인한 결과를 담았습니다.

{% capture prereq_notice %}
**사전 준비**

실습 코드는 로컬 Ollama와 LiteLLM Proxy가 실행 중이라는 전제로 동작합니다.

- [MacOS 에서 Ollama 설치하고 실행하기](/ai/macbook-ollama-local-setup/)
- [LiteLLM Proxy로 멀티 모델 게이트웨이 구성하기](/ai/litellm-proxy-multi-model-gateway/)
{% endcapture %}

<div class="notice--info">{{ prereq_notice | markdownify }}</div>

## 1. RAG란 무엇인가

RAG는 Retrieval-Augmented Generation, 검색 증강 생성의 약자입니다. 모델 가중치를 다시 학습하지 않고 외부 문서에서 질문과 관련된 조각을 찾아 LLM 입력으로 주입하는 아키텍처입니다.

### LLM의 한계와 도입 이유

사전 학습된 LLM은 파라미터 안에 없는 사실을 묻는 질문에도 그럴듯한 문장을 만들어내는 환각 문제를 겪습니다. 사내 정책, 상품 스펙, 수시로 바뀌는 기획전 조건처럼 최신성과 출처가 필요한 영역에서는 모델 자체 기억에만 의존하기 어렵습니다.

RAG를 붙이면 문서가 바뀔 때 모델 재학습 없이 색인만 갱신해 변경 사항을 반영할 수 있습니다. 답변이 어떤 문서를 참고했는지 출처를 함께 표기하거나, 근거가 없을 때 답변을 거절하도록 제어하기도 쉽습니다.

### 다른 접근 방식과의 비교

외부 지식을 다루거나 출력 형식을 제어하는 방식은 문제 성격에 따라 갈립니다.

| 방식 | 주된 용도 | 문서 변경 반영 | 주의할 점 |
| --- | --- | --- | --- |
| 프롬프트 | 형식 지정, 단순 요약·분류 | 지침 수정으로 즉시 반영 | 외부 지식 주입 범위가 좁음 |
| 긴 컨텍스트 | 소수 문서 전체를 한 번에 분석 | 입력 교체로 즉시 반영 | 문서가 늘수록 토큰 비용과 지연 증가 |
| RAG | 사내 위키·매뉴얼 기반 근거 답변 | 색인 재적재로 바로 반영 | 검색 품질이 답변 정확도를 좌우 |
| 파인튜닝 | 고정된 말투·출력 패턴 내재화 | 데이터 준비 후 재학습 필요 | 최신 사실 주입 용도로는 비효율적 |

### 인덱싱과 질의 흐름

RAG는 크게 문서를 미리 가공해 두는 **오프라인 인덱싱**과 사용자 질문에 답하는 **온라인 질의·생성** 두 단계로 나뉩니다.

![RAG 아키텍처: 오프라인 인덱싱 단계에서 외부 문서를 청킹·임베딩해 벡터 DB에 저장하고, 온라인 질의 단계에서 유사도 검색과 프롬프트 조합을 거쳐 LLM이 근거 기반 답변을 생성하는 2단계 구조](/assets/images/posts/ai/rag-pgvector-guide/rag-architecture.svg)

- **오프라인 인덱싱**: 원본 문서를 검색 단위인 청크로 나누고, 임베딩 모델로 숫자 벡터를 만들어 벡터 DB에 원문·메타데이터와 함께 저장합니다. 문서가 추가되거나 수정될 때만 실행합니다.
- **온라인 질의와 생성**: 사용자 질문을 같은 임베딩 모델로 벡터화해 벡터 DB에서 유사한 상위 청크를 조회합니다. 조회한 청크와 질문을 프롬프트로 묶어 LLM에 전달하면, 모델이 근거 범위 안에서 답변을 생성합니다.

## 2. 핵심 구성 요소

RAG의 답변 품질은 LLM뿐 아니라 청킹, 임베딩, 벡터 저장소, 검색·프롬프트 설정에 크게 좌우됩니다.

### 청킹

문서를 통째로 임베딩하면 길이가 길어 핵심 의미가 희석되고, LLM에 넘길 때 무관한 텍스트까지 함께 들어갑니다. 반대로 너무 작게 자르면 문맥이 끊겨 조건이나 예외 조항을 놓칩니다.

문단, 줄바꿈, 문장 경계를 우선 지키며 일정 길이로 나누고 인접 청크 사이에 겹침 구간을 두면, 문장이나 규칙이 경계에 걸쳐 잘리는 문제를 완화할 수 있습니다.

### 임베딩

임베딩 모델은 텍스트를 고정 길이의 숫자 배열인 벡터로 변환합니다. 쓰인 단어가 달라도 의미가 비슷한 문장은 벡터 공간에서 가까운 위치에 놓입니다. 임베딩을 설정할 때는 세 가지를 맞춰야 합니다.

- **벡터 크기**: 모델이 텍스트 한 조각을 변환해 내놓는 실수 배열의 차원 수입니다. 모델마다 출력 차원이 고정되어 있으므로 `pgvector` 테이블의 `vector` 컬럼 크기와 반드시 일치시켜야 합니다. 예를 들어 `multilingual-e5-small`은 384차원, `multilingual-e5-base`는 768차원, OpenAI `text-embedding-3-small`은 1536차원을 출력합니다. 차원이 클수록 미세한 의미를 담기 유리하지만 저장 공간과 검색 연산 비용이 함께 늘어납니다.
- **비대칭 접두사**: RAG는 짧은 질문과 긴 설명 문단을 비교하는 비대칭 검색입니다. `e5` 계열 모델은 학습 단계부터 문서 앞에 `passage: `, 질문 앞에 `query: `를 붙여 학습한 모델입니다. 색인할 때와 검색할 때 접두사를 구분해 주지 않으면 학습 분포와 어긋나 유사도 검색 정확도가 떨어집니다.
- **L2 정규화**: `normalize_embeddings=True`를 켜면 벡터의 방향은 유지한 채 길이만 1로 맞춥니다. 벡터 크기 편차로 특정 청크가 과대·과소 평가되는 일을 막아 의미 방향만 공정하게 비교할 수 있고, 길이가 1인 단위 벡터에서는 코사인 유사도와 내적이 같아져 계산도 안정적입니다.

### 벡터 저장소와 pgvector

벡터 전용 DB를 따로 띄우면 서버 운영, 백업, 권한 관리, 원본 데이터 동기화를 이중으로 관리해야 합니다. 기존 PostgreSQL에 `pgvector` 확장만 켜면 문서 메타데이터와 임베딩 벡터를 한 테이블과 한 트랜잭션 안에서 관리하고, SQL 조건 필터링도 바로 결합할 수 있습니다.

### 검색과 근거 기반 생성

검색 단계에서는 코사인 유사도 기준 상위 `k`개 청크를 조회합니다. `k`가 너무 작으면 여러 문서에 흩어진 조건을 놓치고, 너무 크면 관련 없는 청크가 프롬프트에 섞여 정확도가 떨어집니다.

생성 단계에서는 `temperature`를 낮춰 근거 밖 추측과 표현 흔들림을 줄입니다. 청크마다 출처 헤더를 붙여 컨텍스트를 만들고, 시스템 프롬프트에 근거 내 사실만 인용하되 답이 없으면 거절하도록 규칙을 명시합니다.

### 주요 파라미터 요약

이번 실습 파이프라인에 적용한 주요 설정값이며, 각 옵션의 동작 코드는 4절에서 다룹니다.

| 구분 | 설정값 | 역할 |
| --- | --- | --- |
| 청킹 | `CHUNK_SIZE=500`, `CHUNK_OVERLAP=80` | 청크 최대 문자 수와 경계 겹침 길이 |
| 임베딩 모델 | `intfloat/multilingual-e5-small`, `VECTOR_SIZE=384` | 다국어 임베딩 생성과 `vector(384)` 컬럼 차원 일치 |
| 임베딩 옵션 | `passage: ` / `query: `, `normalize_embeddings=True` | `e5` 비대칭 접두사 구분과 L2 정규화 |
| 테이블 초기화 | `overwrite_existing=True` | 재실행 시 테이블을 초기화해 중복 적재 방지 |
| 메타데이터 컬럼 | `["source", "category"]` | 출처 표기와 메타데이터 SQL 필터링용 `TEXT` 컬럼 |
| 검색 개수 | `similarity_search(..., k=4)` | 질문당 LLM에 전달할 상위 유사 청크 수 |
| LLM 생성 | `model="smart"`, `temperature=0.0`, `max_tokens=512` | LiteLLM Proxy 호출, 추측 억제와 응답 길이 제한 |

## 3. 실습 환경 구성

실습은 Docker로 PostgreSQL `pgvector`를 띄우고, Python 3.11 이상과 `uv`로 스크립트를 실행하는 단독 최소 구조로 정리했습니다. 색인 대상인 모노마켓 위키 마크다운 문서 12건은 글 하단 GitHub 저장소의 `data/monomarket_wiki/`에서 가져와 `data/` 아래에 둡니다.

```text
pgvector-rag/
├── .env                  # 환경변수
├── docker-compose.yml    # pgvector 설정
├── data/
│   └── monomarket_wiki/  # 위키 마크다운 문서
├── ingest.py             # 색인 스크립트
└── ask_rag.py            # 질의응답 스크립트
```

### 환경변수

```bash
# .env
POSTGRES_USER=ai_user
POSTGRES_PASSWORD=ai_password
POSTGRES_DB=ai_lab
POSTGRES_URL=postgresql://ai_user:ai_password@127.0.0.1:5432/ai_lab

LITELLM_MASTER_KEY=sk-local-dev-key
LITELLM_BASE_URL=http://127.0.0.1:4000/v1
```

LiteLLM Proxy 구성은 [LiteLLM Proxy로 멀티 모델 게이트웨이 구성하기](/ai/litellm-proxy-multi-model-gateway/)를 참고합니다. OpenAI API를 직접 쓰는 환경이라면 `ask_rag.py`의 `ChatOpenAI` 설정만 바꿔 실행할 수 있습니다.

### pgvector 컨테이너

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
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-ai_user} -d ${POSTGRES_DB:-ai_lab}"]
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

- `pgvector/pgvector:pg16`: PostgreSQL 16에 `pgvector` 확장이 미리 포함된 공식 이미지입니다.
- `127.0.0.1` 바인딩: DB 포트를 로컬 호스트에서만 열도록 제한해 외부 노출을 막습니다.
- `healthcheck`: 컨테이너 기동 직후 DB 준비가 끝나기 전에 스크립트가 먼저 붙어 실패하는 상황을 방지합니다.
- `memory`: 로컬 장비에서 컨테이너가 과도한 메모리를 점유하지 않도록 상한을 둡니다.

### 패키지 설치와 기동 확인

`postgres` 컨테이너를 백그라운드로 띄운 뒤 `healthy` 상태인지 확인합니다.

```bash
docker compose up -d
docker compose ps
```

Python 가상환경을 만들고 스크립트 실행에 필요한 패키지를 설치합니다.

```bash
uv init --python 3.11
uv add langchain-core langchain-openai langchain-postgres \
  langchain-huggingface langchain-text-splitters \
  "psycopg[binary]" sentence-transformers python-dotenv
```

## 4. 파이프라인 구현

전체 구현은 색인을 맡는 `ingest.py`와 검색·답변 생성을 맡는 `ask_rag.py` 두 스크립트로 나뉩니다. 각 스크립트는 역할별로 두 블록으로 나누어 설명하며, 같은 파일명의 블록을 순서대로 이어 붙이면 그대로 실행할 수 있습니다.

![pgvector 기본 RAG 4단계 파이프라인: ingest.py가 문서 로드·청킹과 임베딩·적재를 처리하고, ask_rag.py가 유사 청크 검색과 근거 기반 답변 생성을 수행하는 흐름](/assets/images/posts/ai/rag-pgvector-guide/pipeline.svg)

### 문서 색인과 적재

`ingest.py`는 마크다운 파일을 읽어 메타데이터를 붙인 뒤 500자 단위로 나누고, `e5-small` 임베딩으로 변환해 `monomarket_wiki_chunks` 테이블에 저장합니다.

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
```

- `load_wiki_documents()`: `WIKI_DIR` 경로에서 마크다운 파일을 읽어 `02_policy_return_refund.md` 같은 파일명에서 전체 이름을 `source`로, `_`로 나눈 두 번째 토큰을 `category`로 추출합니다.
- `make_embeddings()`: `encode_kwargs`에는 문서용 `passage: `, `query_encode_kwargs`에는 질의용 `query: ` 접두사를 각각 지정합니다.

문서를 청킹한 뒤 `PGEngine`과 `PGVectorStore`로 테이블을 초기화하고 청크를 적재합니다.

```python
# ingest.py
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


def count_stored_chunks() -> int:
    with psycopg.connect(POSTGRES_URL) as conn:
        return conn.execute(f"SELECT COUNT(*) FROM {TABLE_NAME}").fetchone()[0]


def sample_search(store: PGVectorStore, query: str, k: int = 2) -> None:
    print(f"\n[샘플 검색] {query}")
    for idx, doc in enumerate(store.similarity_search(query, k=k), 1):
        snippet = doc.page_content.replace("\n", " ")[:90]
        print(f"{idx}. [{doc.metadata['source']} | {doc.metadata['category']}] {snippet}...")


def main() -> None:
    docs = load_wiki_documents()
    chunks = RecursiveCharacterTextSplitter(
        chunk_size=CHUNK_SIZE,
        chunk_overlap=CHUNK_OVERLAP,
    ).split_documents(docs)

    store = index_documents(chunks, make_embeddings())
    total = count_stored_chunks()
    print(f"원본 문서: {len(docs)}건 -> DB 저장 청크: {total}개 (테이블: {TABLE_NAME})")

    sample_search(store, "단순변심 반품 기한과 왕복배송비 기준")


if __name__ == "__main__":
    main()
```

- `postgresql+psycopg://`: `PGEngine` 내부의 SQLAlchemy가 `psycopg` v3 드라이버를 사용하도록 접속 URL 스킴을 맞춥니다.
- `init_vectorstore_table()`: `vector(384)` 컬럼과 `source`, `category` 전용 `TEXT` 컬럼을 생성합니다. `overwrite_existing=True`를 켜 두어 스크립트를 여러 번 실행해도 청크가 중복 쌓이지 않습니다.
- `main()`에서는 `RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=80)`로 문서를 분할해 `index_documents()`에 넘기고, 적재 건수 확인과 샘플 유사도 검색까지 이어서 실행합니다.

### 유사 검색과 근거 기반 답변

`ask_rag.py`는 저장된 벡터 테이블에 연결해 상위 4개 청크를 조회하고, 출처 헤더를 붙인 컨텍스트를 프롬프트에 넣어 답변을 생성합니다.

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

PROMPT = ChatPromptTemplate.from_messages([
    (
        "system",
        "제공된 [근거 문서]의 모든 문서를 빠짐없이 확인해 한국어로 간결하게 답하라. "
        "각 문서의 출처, 수치, 기간, 조건을 혼동하지 말고 정확히 인용하며, "
        "근거 문서에 답이 있으면 답변 끝에 `[출처: 파일명]`을 표기하라. "
        "[근거 문서]에 없는 내용은 추측하지 말고 출처 표기 없이 '문서에서 확인 불가'로 명시하라.",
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
```

- `PROMPT`: 수치·기간·조건 혼동을 막고, 근거가 있을 때의 출처 표기 형식과 근거가 없을 때의 거절 문구를 함께 지시합니다.
- `make_store()`: 색인할 때와 완전히 같은 임베딩 모델, 접두사, 정규화 옵션을 유지해야 질문 벡터가 저장된 문서 벡터와 같은 공간에서 비교됩니다.

검색된 청크는 번호와 파일명 헤더를 붙여 하나의 문자열로 합친 뒤 `PROMPT | make_llm()` 체인에 전달합니다.

```python
# ask_rag.py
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


QUESTIONS = [
    "프레시테이블의 출고 마감 시간과 신선식품 단순변심 반품 규정은 어떻게 되나요?",
    "2026 겨울 홈카페 기획전의 공식 쿠폰 할인 혜택과 노르딕리빙 무료 반품 우대 내용은 무엇인가요?",
    "모노마켓 오프라인 플래그십 스토어의 강남점 주소와 주차 요금은 얼마인가요?",
]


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

- `make_llm()`: `.env`에서 읽은 `LITELLM_BASE_URL`과 `LITELLM_MASTER_KEY`로 `model="smart"` 별칭을 호출하며, `temperature=0.0`과 `max_tokens=512`로 근거 밖 추측과 응답 길이를 제한합니다.
- `format_context()`: 청크 사이에 `---` 구분선과 `[문서 i | 출처: 파일명]` 헤더를 넣어 LLM이 여러 문서의 조건을 섞어 읽지 않게 합니다.
- `ask_grounded()`: `main()`에서 `store.similarity_search(query, k=4)`로 조회한 청크와 `PROMPT | make_llm()` 체인을 받아 컨텍스트를 조합하고 답변을 생성합니다.

## 5. 실행 결과와 한계

색인과 질의응답 스크립트를 순서대로 실행해 적재 상태와 답변 품질을 확인했습니다.

```bash
uv run python ingest.py
uv run python ask_rag.py
```

### 적재와 질의응답 검증

위키 마크다운 문서 12건을 색인하면 `monomarket_wiki_chunks` 테이블에 총 24개 청크가 저장됩니다. 카테고리별 분포는 `policy` 6개, `product` 8개, `promo` 4개, `seller` 6개이며, `overwrite_existing=True` 설정으로 2회 연속 실행해도 중복 없이 24개가 유지됩니다.

```text
원본 문서: 12건 -> DB 저장 청크: 24개 (테이블: monomarket_wiki_chunks)

[샘플 검색] 단순변심 반품 기한과 왕복배송비 기준
1. [02_policy_return_refund.md | policy] --- title: 모노마켓 반품·교환·환불 정책 category: policy year: 2026 tags: [policy, return, exchange, r...
2. [11_promo_winter_homecafe.md | promo] ## 공식 할인 혜택 - 두 참여 상품을 동시 구매할 경우 **10% 공식 쿠폰 할인**을 적용할 수 있다. - 쿠폰은 마이페이지 쿠폰함에서 직접 발급받아 사용하...
```

이어서 위키에 근거가 있는 질문 2건과 문서에 없는 질문 1건을 실행해 인용 정확도와 거절 동작을 확인했습니다.

| 구분 | 질문 | 검색 출처 | 확인 결과 |
| --- | --- | --- | --- |
| 문서 내 1 | 프레시테이블 출고 마감 시간, 신선식품 반품 규정 | `11_promo_winter_homecafe.md`, `06_seller_fresh_table.md`, `10_product_artisan_blend.md` | 평일 낮 12시 마감, 신선식품 단순변심 반품 불가 예외, 파손·변질 시 사진 2장과 주문번호로 무료 재발송·환불 정확 응답 |
| 문서 내 2 | 2026 겨울 홈카페 기획전 쿠폰, 노르딕리빙 반품 우대 | `11_promo_winter_homecafe.md`, `04_seller_nordic_living.md`, `07_product_mono_kettle.md` | 2종 동시 구매 10% 쿠폰, `MK-200` 일반 회원 무료 반품 쿠폰 1회와 왕복배송비 6,000원 한시 면제 정확 응답 |
| 문서 외 3 | 모노마켓 강남점 주소, 주차 요금 | `03_policy_membership_cs.md`, `07_product_mono_kettle.md`, `02_policy_return_refund.md`, `11_promo_winter_homecafe.md` | 모노마켓 관련 문서가 검색됐지만 없는 정보를 지어내지 않고 정보가 제공되지 않았음을 밝히고 거절 |

### 벡터 검색의 노이즈와 개선 방향

`ingest.py`의 샘플 검색 2위와 질문 1의 검색 출처 1위에 기획전 문서 `11_promo_winter_homecafe.md`가 잡혔습니다.

단일 벡터 유사도 검색은 문서 카테고리를 가리지 않고 의미나 어휘가 겹치는 청크를 점수순으로 가져옵니다. 기획전 문서 안에도 "프레시테이블", "출고 마감", "반품", "배송비" 표현이 함께 들어 있어 정책이나 판매자 문서보다 앞선 순위로 잡혔습니다.

이런 검색 노이즈를 줄이려면 기본 벡터 검색 위에 두 단계를 추가합니다.

- **메타데이터 필터링**: `pgvector` 테이블에 별도 컬럼으로 저장해 둔 `category`를 SQL 조건으로 걸어 질문 의도와 무관한 카테고리를 검색 대상에서 미리 제외합니다.
- **CrossEncoder 리랭킹**: 초기 벡터 검색으로 후보 청크를 넉넉히 가져온 뒤, 질문과 각 청크를 쌍으로 함께 읽는 리랭커 모델로 정밀 관련도를 다시 정렬해 상위 컨텍스트의 순도를 높입니다.

---

실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-03-rag/step-01-pgvector-rag)
