---
title: "RAG: PostgreSQL pgvector 기본 구현"
excerpt: "청킹, 임베딩, 코사인 유사도 검색 원리와 PostgreSQL pgvector로 구현한 위키 문서 색인, 근거 기반 질의응답, 문서 외 거절까지 정리했습니다."
categories:
  - AI
tags:
  - RAG
  - PostgreSQL
  - pgvector
  - LangChain
date: 2026-12-14 18:10:00 +0900
last_modified_at: 2026-12-15 15:25:04 +0900
toc: true
toc_sticky: true
toc_label: "목차"
series: llm
---

## 1. RAG와 pgvector 개요

### 1.1 왜 RAG와 pgvector를 함께 쓰는가

사내 위키나 쇼핑몰 운영 정책처럼 자주 바뀌는 비공개 문서를 LLM에 그대로 물으면, 학습 이후 바뀐 규정을 몰라 없는 내용을 지어냅니다. 외부 지식을 답변에 반영하는 네 가지 접근은 용도와 갱신 비용이 다릅니다.

| 방식 | 주된 용도 | 문서 변경 반영 | 주의할 점 |
| --- | --- | --- | --- |
| 프롬프트 | 출력 형식 지정, 단순 분류와 요약 | 지침 수정으로 즉시 반영 | 담을 수 있는 외부 지식 범위가 좁음 |
| 긴 컨텍스트 | 소수 문서 전체를 한 번에 분석 | 입력 교체로 즉시 반영 | 문서가 늘수록 토큰 비용과 지연 증가 |
| RAG | 사내 위키와 매뉴얼 기반 근거 답변 | 색인 재적재로 바로 반영 | 검색 품질이 답변 정확도를 좌우 |
| 파인튜닝 | 고정된 말투와 출력 패턴 내재화 | 데이터 준비 후 재학습 필요 | 최신 사실 주입 용도로는 비효율적 |

최신성과 출처 근거가 중요한 사내 정책 질의응답에는 RAG와 PostgreSQL `pgvector` 조합이 잘 맞습니다.

- 문서가 바뀌면 모델을 다시 학습하지 않고 **색인 테이블만 갱신**해 최신 정책을 바로 반영합니다.
- 검색된 문서 조각만 프롬프트에 넣어 **출처를 밝히고**, 근거가 없으면 답변을 거절하게 제어합니다.
- 별도 벡터 DB를 따로 띄우지 않고 **PostgreSQL 한 곳에서 벡터, 원문, 메타데이터**를 함께 관리합니다.

### 1.2 청킹, 임베딩, 코사인 유사도 검색

RAG는 문서를 적당한 크기로 자른 뒤 숫자 벡터로 바꾸어 질문과 의미가 가까운 조각만 골라냅니다.

<figure>
  <img src="/assets/images/posts/ai/rag-pgvector-guide/chunking-embedding.svg"
       alt="위키 문서를 500자 단위 80자 겹침으로 청킹 분할하고, 문서는 passage 접두사, 질문은 query 접두사로 e5-small 384차원 정규화 벡터로 변환한 뒤 pgvector에서 코사인 유사도 상위 K개 청크를 반환하는 개념도">
</figure>

- 문서를 통째로 넣으면 세부 조건이 묻히고 너무 작게 자르면 문맥이 끊기므로 **500자 단위로 80자씩 겹쳐** 자릅니다.
- `e5` 계열 모델은 문서에 `passage: `, 질문에 `query: ` 접두사를 붙이고 **L2 정규화**로 벡터 길이를 맞춰 방향 유사도만 비교합니다.
- 표현이 달라도 의미가 비슷한 문장은 벡터 공간에서 가까우므로 **`pgvector` 코사인 거리 연산**으로 상위 K개를 빠르게 찾습니다.

---

## 2. 파이프라인 아키텍처와 파일 구조

### 2.1 오프라인 인덱싱과 온라인 검색·생성

실습 파이프라인은 문서가 바뀔 때만 실행하는 오프라인 인덱싱과 질문이 들어올 때마다 실행하는 온라인 검색·생성으로 나뉩니다.

<figure>
  <img src="/assets/images/posts/ai/rag-pgvector-guide/pipeline.svg"
       alt="오프라인 인덱싱 단계에서 ingest.py가 위키 마크다운 12건을 500자 단위 80자 겹침으로 청킹하고 e5-small passage 접두사로 임베딩해 pgvector에 384차원 24개 청크로 적재하며, 온라인 질의 및 생성 단계에서 ask_rag.py가 질문을 query 접두사로 임베딩해 코사인 유사도 상위 4개 청크를 조회하고 출처 헤더와 거절 규칙을 조합해 LLM 답변을 생성하는 파이프라인">
</figure>

- **오프라인 인덱싱**: `ingest.py`가 위키 마크다운 12건을 24개 청크로 분할해 `pgvector` 테이블에 적재합니다.
- **온라인 검색·생성**: `ask_rag.py`가 질문을 벡터화해 상위 4개 청크를 꺼낸 뒤 출처 헤더와 거절 규칙을 붙여 LiteLLM Proxy로 넘깁니다.

### 2.2 핵심 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| `monomarket_wiki/` | 배송, 반품·환불, 멤버십, 입점사, 상품, 기획전 정보를 담은 모노마켓 위키 마크다운 12건입니다. |
| `docker-compose.yml` | `pgvector/pgvector:pg16` 벡터 DB와 `litellm` 게이트웨이를 `rag` 프로파일로 함께 정의합니다. |
| `ingest.py` | 위키 문서를 읽어 500자 단위로 청킹하고 `multilingual-e5-small`로 임베딩해 DB에 적재합니다. |
| `monomarket_wiki_chunks` | 384차원 벡터 컬럼과 `source`, `category` 메타데이터 컬럼을 함께 저장하는 PostgreSQL 테이블입니다. |
| `ask_rag.py` | 질문과 가까운 상위 4개 청크를 조회해 출처 인용과 문서 외 거절 규칙을 적용한 답변을 생성합니다. |

### 2.3 실습 파일 구조

```text
ai-engineering-lab/
├── .env                                        # DB · LiteLLM 접속 정보
├── data/
│   └── monomarket_wiki/                        # 모노마켓 위키 마크다운 문서 12건
├── infra/
│   └── docker-compose.yml                      # postgres(pgvector) · litellm 서비스 정의
└── part-03-rag/
    ├── pyproject.toml                          # RAG 실습 패키지 의존성
    └── step-01-pgvector-rag/
        ├── ingest.py                           # 위키 청킹 및 pgvector 적재 스크립트
        └── ask_rag.py                          # 유사도 검색 및 근거 기반 질의응답 스크립트
```

---

## 3. 인프라와 환경 설정

### 3.1 Docker Compose 서비스 구성

로컬 실습에 필요한 PostgreSQL `pgvector`와 LiteLLM Proxy는 `infra/docker-compose.yml`에서 `rag` 프로파일로 묶여 있습니다.

```yaml
# infra/docker-compose.yml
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
```

- `profiles`: `rag` 프로파일을 지정해 RAG 실습에 필요한 `postgres`와 `litellm` 컨테이너만 선택 기동합니다.
- `127.0.0.1`: DB와 게이트웨이 포트를 루프백에만 바인딩해 외부 네트워크 노출을 막습니다.
- `healthcheck`: `pg_isready`로 DB가 연결을 받을 준비가 끝났는지 확인한 뒤 색인 스크립트를 실행하게 돕습니다.
- `memory: 1g`: 로컬 환경에서 컨테이너가 메모리를 과도하게 점유하지 않도록 상한을 둡니다.

### 3.2 환경 변수 구성

저장소 루트의 `.env` 파일에 PostgreSQL 접속 URL과 LiteLLM Proxy 연결 값을 설정합니다.

```bash
POSTGRES_USER=ai_user
POSTGRES_PASSWORD=ai_password
POSTGRES_DB=ai_lab
POSTGRES_URL=postgresql://ai_user:ai_password@127.0.0.1:5432/ai_lab

LITELLM_MASTER_KEY=sk-local-dev-key
LITELLM_BASE_URL=http://127.0.0.1:4000/v1
```

- `POSTGRES_URL`: `ingest.py`의 건수 조회용 `psycopg` 연결과 `PGVectorStore` 초기화가 같은 값을 참조합니다.
- `LITELLM_BASE_URL`: 프록시의 OpenAI 호환 엔드포인트로, 클라우드 API 키가 비어 있으면 호스트 Ollama 폴백 모델로 요청을 넘깁니다.

---

## 4. 색인과 질의응답 구현

### 4.1 필수 라이브러리 설치

기본 RAG 색인과 질의응답 코드가 직접 임포트해 사용하는 Python 패키지는 여덟 가지입니다.

| 패키지 | 역할 |
| --- | --- |
| `langchain-core` | `Document`, `ChatPromptTemplate`, `Runnable` 체인 구성 |
| `langchain-openai` | OpenAI 호환 클라이언트 `ChatOpenAI` 제공 |
| `langchain-postgres` | `PGEngine`, `PGVectorStore`, `Column` 테이블 관리 |
| `langchain-huggingface` | 로컬 임베딩 래퍼 `HuggingFaceEmbeddings` 제공 |
| `langchain-text-splitters` | `RecursiveCharacterTextSplitter` 기반 청킹 분할 |
| `sentence-transformers` | `intfloat/multilingual-e5-small` 모델 로드와 인코딩 |
| `psycopg[binary]` | PostgreSQL v3 드라이버와 적재 건수 SQL 조회 |
| `python-dotenv` | `.env` 파일의 환경변수 로드 |

```bash
# 새 프로젝트에 필수 라이브러리 설치
uv init --python 3.11
uv add langchain-core langchain-openai langchain-postgres \
  langchain-huggingface langchain-text-splitters \
  "psycopg[binary]" sentence-transformers python-dotenv

# 실습 저장소를 클론한 경우
cd part-03-rag
uv sync
```

### 4.2 문서 청킹과 임베딩 설정

```python
# part-03-rag/step-01-pgvector-rag/ingest.py
EMBEDDING_MODEL = "intfloat/multilingual-e5-small"
TABLE_NAME = "monomarket_wiki_chunks"
CHUNK_SIZE = 500
CHUNK_OVERLAP = 80
VECTOR_SIZE = 384

# 위키 문서 로드 및 메타데이터 추출
def load_wiki_documents() -> list[Document]:
    return [
        Document(
            page_content=path.read_text(encoding="utf-8"),
            metadata={"source": path.name, "category": path.stem.split("_")[1]},
        )
        for path in sorted(WIKI_DIR.glob("*.md"))
    ]

# 문서와 질문 접두사를 구분한 e5 임베딩 모델 초기화
def make_embeddings() -> HuggingFaceEmbeddings:
    return HuggingFaceEmbeddings(
        model_name=EMBEDDING_MODEL,
        encode_kwargs={"prompt": "passage: ", "normalize_embeddings": True},
        query_encode_kwargs={"prompt": "query: ", "normalize_embeddings": True},
    )
```

- 파일명에서 `source`와 `category`를 분리해 두면 답변 출처 표기와 추후 **카테고리 필터링**에 바로 씁니다.
- `encode_kwargs`에는 `passage: `, `query_encode_kwargs`에는 `query: `를 한곳에 묶어 **색인·검색 접두사 누락**을 막습니다.
- `main()`의 `RecursiveCharacterTextSplitter`가 `CHUNK_SIZE = 500`, `CHUNK_OVERLAP = 80` 기준으로 문단과 줄바꿈을 따라 문서를 나눕니다.

### 4.3 pgvector 테이블 초기화와 적재

```python
# pgvector 테이블 초기화 및 청크 적재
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
```

- `postgresql+psycopg://`: `PGEngine` 내부 SQLAlchemy가 `psycopg` v3 드라이버를 쓰도록 접속 스킴을 맞춰 줍니다.
- `vector_size=384`: `multilingual-e5-small` 출력 차원과 테이블 `vector(384)` 컬럼 크기를 맞춥니다.
- `overwrite_existing=True`: 색인 스크립트를 여러 번 실행해도 기존 테이블을 초기화해 **청크 중복 적재**를 막습니다.
- `metadata_columns`: `source`와 `category`를 JSONB가 아닌 별도 `TEXT` 컬럼으로 두어 SQL 조건으로 바로 거를 수 있습니다.

### 4.4 유사도 검색과 근거 기반 프롬프트

```python
# part-03-rag/step-01-pgvector-rag/ask_rag.py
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

# 검색 청크에 번호와 출처를 붙여 컨텍스트 생성
def format_context(docs: list[Document]) -> str:
    return "\n---\n".join(
        f"[문서 {idx} | 출처: {doc.metadata['source']}]\n{doc.page_content}"
        for idx, doc in enumerate(docs, 1)
    )

# 벡터 유사도 검색
def retrieve(store: PGVectorStore, query: str, k: int = TOP_K) -> list[Document]:
    return store.similarity_search(query, k=k)
```

- `make_store()`도 색인과 같은 모델명, 접두사, L2 정규화 옵션을 써서 **동일 벡터 공간**에서 거리를 잽니다.
- `format_context()`가 청크마다 `[문서 번호 | 출처: 파일명]`과 구분선을 넣어 서로 다른 정책의 수치와 조건이 섞이지 않게 합니다.
- `make_llm()`은 `temperature=0.0`, `max_tokens=512`로 추측을 줄이고, 근거 밖 질문에는 `'문서에서 확인 불가'`를 내도록 시스템 프롬프트에 적습니다.

---

## 5. 로컬 실행과 검증 결과

### 5.1 컨테이너 기동과 문서 색인

```bash
# 1. 루트에서 환경변수 파일 준비
cp .env.example .env

# 2. postgres(pgvector)와 litellm 컨테이너 기동
cd infra
docker compose --profile rag up -d
docker compose --profile rag ps

# 3. 위키 문서 청킹 및 pgvector 적재 실행
cd ../part-03-rag
uv run python step-01-pgvector-rag/ingest.py
```

`docker compose --profile rag ps`에서 `postgres`와 `litellm` 상태가 모두 `healthy`로 표시된 뒤 `ingest.py`를 실행하면 적재 건수와 첫 샘플 검색 결과를 바로 확인할 수 있습니다. 긴 청크 미리보기 뒷부분은 줄 끝을 잘라 표시했습니다.

```text
원본 문서: 12건 -> DB 저장 청크: 24개 (테이블: monomarket_wiki_chunks)

[샘플 검색] 단순변심 반품 기한과 왕복배송비 기준
1. [02_policy_return_refund.md | policy] --- title: 모노마켓 반품·교환·환불 정책 ...
2. [11_promo_winter_homecafe.md | promo] ## 공식 할인 혜택 - 두 참여 상품을 동시 구매할 경우 ...
```

- 위키 12건이 `policy` 6개, `product` 8개, `promo` 4개, `seller` 6개 총 **24개 청크**로 저장되며, 재실행해도 중복 없이 24개가 유지됩니다.
- 반품 기준 검색에서 1위는 반품 정책 문서가 맞았지만, 2위에 반품 우대 문구를 포함한 **겨울 홈카페 기획전 문서**가 먼저 올라오는 노이즈 징후가 보입니다.

### 5.2 질의응답 실행과 거절 검증

```bash
cd part-03-rag
uv run python step-01-pgvector-rag/ask_rag.py
```

24개 청크 테이블을 기준으로 로컬 LiteLLM Proxy의 Ollama 폴백 모델 `qwen2.5:3b`, `temperature=0.0` 조건에서 위키 내 질문 2건과 위키 외 질문 1건을 실행해 검증한 결과입니다.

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

- 문서 내 질문 2건은 수치와 예외 조건을 정확히 답했고, 문서 외 질문 3번도 **없는 주소와 주차 요금을 지어내지 않고** 거절했습니다.
- `qwen2.5:3b`는 거절 자체는 해냈지만 출처 표기 없이 `'문서에서 확인 불가'`만 출력하라는 **형식 지시까지는 엄격히 지키지 못했습니다**.
- 질문 1번에서도 입점사나 반품 정책 대신 겨울 홈카페 기획전이 검색 출처 1위에 올랐는데, 이처럼 다른 카테고리가 섞이는 현상은 다음 편에서 `category` SQL 사전 필터링과 CrossEncoder 리랭킹으로 줄입니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-03-rag/step-01-pgvector-rag)
