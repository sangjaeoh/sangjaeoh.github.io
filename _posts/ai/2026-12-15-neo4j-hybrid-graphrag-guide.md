---
title: "Neo4j 기반 자동 지식 추출과 Hybrid GraphRAG"
excerpt: "온톨로지 3클래스·5관계로 위키 12편을 Neo4j에 자동 추출하고 Vector RAG, Graph 탐색, Hybrid GraphRAG, Text-to-Cypher 4종을 질문 5건으로 비교했습니다."
categories:
  - AI
tags:
  - Neo4j
  - GraphRAG
  - Ontology
  - LangChain
date: 2026-12-15 17:11:00 +0900
last_modified_at: 2026-12-16 00:05:12 +0900
toc: true
toc_sticky: true
toc_label: "목차"
series: llm
---

## 1. 왜 Vector RAG에 지식 그래프를 결합하는가

### 1.1 수동 온톨로지에서 자동 지식 추출로

`pgvector`와 CrossEncoder를 쓰는 Vector RAG는 질문과 표현이 직접 겹치는 문서에서 판매가나 출고 마감 시각 같은 본문 수치를 잘 찾습니다. 반면 여러 문서에 흩어진 관계를 두 단계 이상 건너가야 하는 **멀티홉 질문**이나 저장소 전체 상품을 빠짐없이 세는 **전수 집계**에서는 상위 4개 청크 창에 막혀 정답 근거가 탈락합니다.

반대로 LLM이 위키 본문에서 자동 추출한 지식 그래프는 Step 1의 수동 온톨로지와 달리 가격·배송비·최소 수량 같은 본문 속성을 채우지 않고 **노드 이름 `id`와 관계 경로만 저장**합니다. 따라서 그래프 단독 탐색으로는 수치 질문에 답하지 못하며, 그래프가 찾아낸 연관 엔티티로 `pgvector`를 다시 조회하는 **Hybrid GraphRAG**가 필요합니다.

이 실습은 Step 1의 모노마켓 도메인 스키마와 위키 상품 4종을 그대로 사용합니다.

| 구분 | 구성 | 역할 |
| --- | --- | --- |
| 허용 클래스 3종 | `Category`, `PolicyRule`, `Product` | 표준 분류 8개, 출고·반품·쿠폰·B2B 정책, 상품 4종 |
| 허용 관계 5종 | `SUBCLASS_OF`, `IN_CATEGORY`, `APPLIES_TO`, `OVERRIDES`, `TARGETS` | 분류 계층, 상품 소속, 정책 적용·덮어쓰기·직접 지정 |
| 위키 상품 4종 | 전기포트 `MK-200`, 멀티충전기 `HT-65G`, 무선 이어버드 `HT-QB3`, 원두 세트 `FT-CB12` | 위키 12편과 `pgvector` 24개 청크가 공유하는 대상 |

LLM에게 스키마 제약 없이 자유 추출을 맡기면 같은 상품이 문서마다 다른 라벨과 이름으로 쪼개져 그래프가 끊어집니다. `ontology.yaml`의 3클래스·5관계를 제약으로 넘겨 위키 12편에서 주체·관계·대상 묶음인 **트리플**을 추출한 뒤, 정규화와 벡터 색인을 거쳐 검색 가능한 그래프를 만듭니다.

<figure>
  <img src="/assets/images/posts/ai/neo4j-hybrid-graphrag-guide/extraction-pipeline.svg"
       alt="상단 EXTRACT 단계에서 위키 12편과 3클래스 5관계 온톨로지 스키마를 LLMGraphTransformer로 추출하고 관계 방향 교정과 모델코드 기반 엔티티 통합을 거친 뒤, 하단 INDEX 단계에서 Neo4j에 Document 12개와 표준 SUBCLASS_OF 상위 분류 계층 7건을 적재하고 e5-small 384차원 벡터로 엔티티 29개와 관계 39건의 entity_embeddings 인덱스를 생성하는 파이프라인">
</figure>

- **추출과 정제**: 허용 클래스·관계와 표준 분류 8개를 프롬프트에 고정한 뒤, 소형 모델이 뒤바꾼 관계 방향과 문서별 상품명 분산을 후처리로 바로잡습니다.
- **계층 보강과 벡터 색인**: 위키 본문에 생략된 표준 분류 계층 `SUBCLASS_OF` 7건을 채워 넣고, 각 엔티티의 1홉 이웃 요약을 함께 임베딩해 384차원 코사인 인덱스를 만듭니다.

### 1.2 4종 검색 전략과 Hybrid 동작 예시

자동 추출한 Neo4j 그래프와 기존 PostgreSQL `pgvector` 청크 24건을 바탕으로, 같은 질문 5건에 네 가지 검색·추론 전략을 대조합니다.

<figure>
  <img src="/assets/images/posts/ai/neo4j-hybrid-graphrag-guide/graphrag-4-strategies.svg"
       alt="1번 Vector RAG의 pgvector Top-15와 CrossEncoder Top-4 리랭킹, 2번 VectorCypherRetriever의 Neo4j 벡터 Top-4 진입과 1~2홉 Cypher 확장, 3번 Hybrid GraphRAG의 그래프 이웃 발견 기반 pgvector 확장 검색, 4번 GraphCypherQAChain의 Few-shot 3예시 Cypher 생성과 Neo4j 직접 실행을 비교한 구조도">
</figure>

| 전략 | 조회 대상 | 강점 | 한계 |
| --- | --- | --- | --- |
| 1. Vector RAG | `pgvector` 24청크 | 판매가·마감 시각 같은 본문 수치 정확 | Top-4 제한으로 멀티홉·전체 집계 누락 |
| 2. Graph Traversal | Neo4j 벡터 + 1~2홉 탐색 | 문서에 흩어진 관계 경로를 안정 추적 | 노드 `id`만 있어 가격·수량 수치 부재 |
| 3. Hybrid GraphRAG | Neo4j 이웃 + `pgvector` 확장 | 그래프가 찾은 누락 상품 문서를 재검색해 결합 | 컨텍스트가 길어져 소형 모델 합성 부담 증가 |
| 4. Text-to-Cypher | Neo4j Cypher 직접 실행 | `MATCH`·`COUNT` 전수 집계에 강함 | 스키마·`id` 문구 불일치와 문법 오류에 민감 |

**Hybrid GraphRAG 동작 흐름 예시: B2B 단체 주문 대상 상품 조회**

1. **Vector RAG 단독**: 질문 표현과 겹치는 입점사·이어버드·기획전 청크 4건만 잡아 한빛테크 2종만 찾고, 기업 선물 대상인 전기포트 `MK-200` 문서를 놓칩니다.
2. **그래프 탐색**: Neo4j에서 질문과 가까운 정책 노드를 찾은 뒤 1~2홉 관계를 따라가 질문에 직접 나오지 않은 상품 `MK-200`을 이웃 엔티티로 발견합니다.
3. **Hybrid 확장**: 기존 상위 청크 3건은 그대로 두고, 새로 찾은 이웃 엔티티로 `pgvector`를 한 번 더 검색해 전기포트 상품 청크를 추가 합류시킵니다.

---

## 2. 사전 인프라와 프로젝트 구성

### 2.1 공유 컨테이너와 DB 초기화 기준

자동 추출과 4종 비교에는 `litellm`, `postgres`, `neo4j` 세 컨테이너가 필요합니다.

```bash
# 1. LiteLLM, PostgreSQL(pgvector), Neo4j(APOC) 동시 기동
docker compose -f infra/docker-compose.yml --env-file .env --profile graph up -d

# 2. 세 컨테이너 healthy 상태 확인
docker compose -f infra/docker-compose.yml --env-file .env --profile graph ps
```

- `monomarket_wiki_chunks`: Part 3에서 적재한 PostgreSQL `pgvector` 24개 청크 테이블을 읽기 전용으로 재사용합니다.
- `neo4j:5-community`: 단일 DB를 공유하므로 `extract_graph.py`를 실행하면 Step 1의 수동 그래프를 비우고 위키 자동 추출 그래프로 교체합니다.

### 2.2 런타임 저장소와 디렉터리 트리

PostgreSQL 청크 테이블은 그대로 두고, Neo4j에는 추출 그래프와 `entity_embeddings` 벡터 인덱스를 새로 적재합니다.

```text
ai-engineering-lab/
├── .env                                        # Neo4j · PostgreSQL · LiteLLM 접속 정보
├── data/
│   └── monomarket_wiki/                        # 모노마켓 위키 마크다운 문서 12편
├── infra/
│   └── docker-compose.yml                      # litellm · postgres · neo4j(graph 프로파일)
└── part-04-ontology/
    ├── pyproject.toml                          # 온톨로지 및 GraphRAG 패키지 의존성
    ├── step-01-neo4j-ontology/
    │   └── ontology.yaml                       # 자동 추출이 참조하는 3클래스·5관계 설계도
    └── step-02-hybrid-graphrag/
        ├── extract_graph.py                    # 온톨로지 제약 추출 · 정규화 · 벡터 인덱싱
        └── compare_graphrag.py                 # 4종 GraphRAG 전략 실측 비교 스크립트
```

---

## 3. 자동 지식 추출과 벡터 색인

### 3.1 추가 라이브러리 설치

Step 1 패키지에 더해 자동 추출, GraphRAG 검색, `pgvector` 리랭킹용 패키지 8종을 추가합니다.

| 패키지 | 역할 |
| --- | --- |
| `langchain-core` | `Document`, `ChatPromptTemplate`, `PromptTemplate` 구성 |
| `langchain-openai` | LiteLLM Proxy 호출용 `ChatOpenAI` |
| `langchain-neo4j` | `Neo4jGraph`, `LLMGraphTransformer`, `GraphCypherQAChain` 제공 |
| `neo4j-graphrag` | `VectorCypherRetriever`와 `Embedder` 인터페이스 제공 |
| `langchain-huggingface` | `passage: `·`query: ` 접두사를 분리한 `e5-small` 래퍼 |
| `langchain-postgres` | `monomarket_wiki_chunks` 조회용 `PGVectorStore` |
| `psycopg[binary]` | PostgreSQL v3 드라이버 |
| `sentence-transformers` | 로컬 임베딩과 `BAAI/bge-reranker-v2-m3` `CrossEncoder` 리랭킹 |

```bash
# Step 1 프로젝트에 GraphRAG 패키지 추가
cd part-04-ontology
uv add langchain-core langchain-openai langchain-neo4j neo4j-graphrag \
  langchain-huggingface langchain-postgres "psycopg[binary]" sentence-transformers

# 실습 저장소 환경 동기화
uv sync
```

### 3.2 스키마 로드와 LLM 트리플 추출

`extract_graph.py`는 먼저 `ontology.yaml`에서 허용 클래스 3종, 허용 관계 5종, 표준 카테고리 8개, 상위 분류 계층 `SUBCLASS_OF` 7건을 읽습니다. 그다음 위키 12편을 한 편씩 `LLMGraphTransformer`에 넘겨 JSON 배열 형태의 트리플로 뽑아냅니다.

```python
# part-04-ontology/step-02-hybrid-graphrag/extract_graph.py
# Step 01 온톨로지 YAML에서 허용 클래스, 관계 규칙, 표준 카테고리 어휘와 계층 로드
def load_ontology_schema(
    path: Path,
) -> tuple[list[str], list[tuple[str, str, str]], list[str], set[tuple[str, str]]]:
    ontology = yaml.safe_load(path.read_text(encoding="utf-8"))
    allowed_nodes: list[str] = ontology["classes"]
    allowed_relationships = [
        (spec["source"], rel_type, spec["target"])
        for rel_type, spec in ontology["relations"].items()
    ]
    cat_id_to_name = {
        item["id"]: item["name"]
        for item in ontology.get("nodes", {}).get("Category", [])
    }
    allowed_categories = list(cat_id_to_name.values())
    allowed_subclasses = {
        (cat_id_to_name[edge["source"]], cat_id_to_name[edge["target"]])
        for edge in ontology.get("edges", [])
        if edge["type"] == "SUBCLASS_OF"
        and edge["source"] in cat_id_to_name
        and edge["target"] in cat_id_to_name
    }
    return allowed_nodes, allowed_relationships, allowed_categories, allowed_subclasses

# ... 프롬프트·위키 로드·모델 초기화 생략 ...

# 온톨로지 스키마 제약으로 문서에서 지식 그래프 자동 추출
def extract_graph_documents(
    docs: list[Document],
    allowed_nodes: list[str],
    allowed_relationships: list[tuple[str, str, str]],
    allowed_categories: list[str],
    allowed_subclasses: set[tuple[str, str]],
) -> list[GraphDocument]:
    allowed_rel_set = set(allowed_relationships)
    category_map = {COMPACT_RE.sub("", name): name for name in allowed_categories}
    transformer = LLMGraphTransformer(
        llm=make_llm(),
        allowed_nodes=allowed_nodes,
        allowed_relationships=allowed_relationships,
        prompt=build_extraction_prompt(
            allowed_nodes, allowed_relationships, allowed_categories
        ),
        ignore_tool_usage=True,
        strict_mode=False,
    )
    graph_docs: list[GraphDocument] = []
    for idx, doc in enumerate(docs, 1):
        raw_doc = transformer.convert_to_graph_documents([doc])[0]
        clean_doc = normalize_graph_document(
            raw_doc, allowed_nodes, allowed_rel_set, category_map, allowed_subclasses
        )
        print(
            f"  [{idx:02d}/{len(docs)}] {doc.metadata['source']} -> "
            f"노드 {len(clean_doc.nodes)}개, 관계 {len(clean_doc.relationships)}개",
            flush=True,
        )
        graph_docs.append(clean_doc)
    return resolve_entities(graph_docs, allowed_rel_set)
```

- `ignore_tool_usage=True`: 함수 호출 지원이 약한 소형 로컬 모델에서도 안정적으로 추출하도록 JSON 배열 프롬프트 방식을 씁니다.
- `strict_mode=False`: 스키마가 살짝 어긋난 트리플을 즉시 버리지 않고, 다음 단계 `normalize_graph_document()`가 관계 방향을 교정할 여지를 남깁니다.

### 3.3 관계 방향 교정과 상품명 통합

3B 소형 모델은 정책의 대상이 상품인지 카테고리인지 헷갈려 `APPLIES_TO`와 `TARGETS`를 자주 뒤바꾸고, 같은 상품도 문서마다 `MK-200`과 전체 상품명으로 제각각 뽑습니다. 후처리 단계에서는 자주 깨지는 세 가지 패턴을 바로잡습니다.

| 소형 모델 오추출 패턴 | 후처리 보정 규칙 |
| --- | --- |
| `PolicyRule -[:APPLIES_TO]-> Product` | 도착이 상품이므로 `TARGETS`로 교정 |
| `PolicyRule -[:TARGETS]-> Category` | 도착이 분류이므로 `APPLIES_TO`로 교정 |
| `MK-200`, `모노 무선 온도조절 전기포트 (MK-200)` 분산 | 같은 모델코드 중 가장 긴 대표 상품명으로 통합 |

```python
SKU_RE = re.compile(r"\b([A-Z]{2,4}-[A-Z0-9]{2,6})\b")
LABEL_PRIORITY = ["Product", "PolicyRule", "Category"]

def normalize_graph_document(
    graph_doc: GraphDocument,
    allowed_nodes: list[str],
    allowed_rel_set: set[tuple[str, str, str]],
    category_map: dict[str, str],
    allowed_subclasses: set[tuple[str, str]],
) -> GraphDocument:
    label_map = {name.lower(): name for name in allowed_nodes}
    # ... 노드·관계 초기화 생략 ...
    for rel in graph_doc.relationships:
        src_type = label_map.get(rel.source.type.lower(), rel.source.type)
        dst_type = label_map.get(rel.target.type.lower(), rel.target.type)
        rel_type = rel.type.upper()

        # 정책 -> 상품/카테고리 관계가 서로 바뀌어 추출된 경우 허용 출발·도착 클래스로 정렬
        if rel_type == "APPLIES_TO" and src_type == "PolicyRule" and dst_type == "Product":
            rel_type = "TARGETS"
        elif rel_type == "TARGETS" and src_type == "PolicyRule" and dst_type == "Category":
            rel_type = "APPLIES_TO"
        elif rel_type == "TARGETS" and src_type == "Category" and dst_type == "Product":
            src_type = "PolicyRule"

        if (src_type, rel_type, dst_type) not in allowed_rel_set:
            continue
    # ... 표준 카테고리 검증 및 중복 제거 후 GraphDocument 반환 ...

# 여러 문서에 걸쳐 같은 상품 모델코드와 대표 클래스를 일관되게 통합
def resolve_entities(
    graph_docs: list[GraphDocument],
    allowed_rel_set: set[tuple[str, str, str]],
) -> list[GraphDocument]:
    sku_to_canonical: dict[str, str] = {}
    id_types: dict[str, set[str]] = {}

    for gdoc in graph_docs:
        for node in gdoc.nodes:
            node_id = str(node.id)
            if node.type == "Product":
                match = SKU_RE.search(node_id)
                if match:
                    sku = match.group(1)
                    if len(node_id) > len(sku_to_canonical.get(sku, "")):
                        sku_to_canonical[sku] = node_id
    # ... 상품 ID 치환 후 LABEL_PRIORITY 기준 대표 클래스 단일화 및 관계 재구성 ...
```

- `SKU_RE`: 상품명에서 `MK-200` 같은 모델코드를 뽑아 문서별 약칭을 가장 긴 대표 표기로 묶습니다.
- `LABEL_PRIORITY`: 같은 이름에 라벨이 겹치면 `Product` → `PolicyRule` → `Category` 순으로 대표 클래스를 하나만 남깁니다.

### 3.4 그래프 적재와 상위 분류 계층 보강

정제한 `GraphDocument`를 Neo4j에 적재할 때 원본 위키 문서 출처 연결을 함께 만들고, 본문에 명시되지 않은 표준 분류 계층 `SUBCLASS_OF` 7건을 `ontology.yaml` 기준으로 보강합니다.

```python
# 기존 그래프와 벡터 인덱스를 초기화한 뒤 자동 추출 그래프와 분류 계층 적재
def reset_and_load_graph(
    graph: Neo4jGraph,
    graph_docs: list[GraphDocument],
    allowed_subclasses: set[tuple[str, str]],
) -> None:
    graph.query(f"DROP INDEX {VECTOR_INDEX_NAME} IF EXISTS")
    graph.query("MATCH (n) DETACH DELETE n")
    graph.add_graph_documents(
        graph_docs,
        baseEntityLabel=True,
        include_source=True,
    )
    # 추출된 카테고리 노드 사이의 표준 상위 분류 계층 SUBCLASS_OF 연결
    subclass_rows = [
        {"child": child, "parent": parent}
        for child, parent in sorted(allowed_subclasses)
    ]
    graph.query(
        "UNWIND $rows AS row "
        "MERGE (c:Category:__Entity__ {id: row.child}) "
        "MERGE (p:Category:__Entity__ {id: row.parent}) "
        "MERGE (c)-[:SUBCLASS_OF]->(p)",
        {"rows": subclass_rows},
    )
```

- `baseEntityLabel=True, include_source=True`: 모든 엔티티에 공통 `__Entity__` 라벨을 붙여 벡터 인덱스 하나로 묶고, `Document -[:MENTIONS]-> __Entity__` 출처 링크를 남깁니다.
- `SUBCLASS_OF` 보강: 위키 본문에 모든 상위 분류 관계가 적혀 있지 않아도 `ontology.yaml`의 계층 7건을 `MERGE`해 카테고리 상속 경로를 유지합니다.

### 3.5 엔티티 벡터 인덱스 생성

노드 이름만 임베딩하면 질문 표현과 단어가 조금만 달라도 검색이 놓치기 쉽습니다. `build_entity_vector_index()`는 각 엔티티의 라벨, `id`, 1홉 이웃 관계를 `"[라벨] 엔티티명 | 관계명 이웃명"` 형식으로 합쳐 `e5-small` 384차원 코사인 벡터 인덱스를 만듭니다.

```python
# 추출된 엔티티와 1홉 관계 요약을 e5 임베딩으로 저장하고 Neo4j 벡터 인덱스 생성
def build_entity_vector_index(
    graph: Neo4jGraph, embeddings: HuggingFaceEmbeddings
) -> int:
    rows = graph.query(
        "MATCH (n:__Entity__) "
        "OPTIONAL MATCH (n)-[r]-(m:__Entity__) WHERE type(r) <> 'MENTIONS' "
        "WITH n, "
        "     [l IN labels(n) WHERE l <> '__Entity__'] AS labels, "
        "     collect(DISTINCT type(r) + ' ' + m.id) AS neighbors "
        "RETURN n.id AS id, labels, neighbors "
        "ORDER BY n.id"
    )
    texts = []
    for row in rows:
        neighbor_text = ", ".join(item for item in row["neighbors"] if item)
        base = f"[{', '.join(row['labels'])}] {row['id']}"
        texts.append(f"{base} | {neighbor_text}" if neighbor_text else base)

    vectors = embeddings.embed_documents(texts)
    payload = [
        {"id": row["id"], "embed_text": text, "embedding": vec}
        for row, text, vec in zip(rows, texts, vectors)
    ]

    graph.query(
        "UNWIND $rows AS row "
        "MATCH (n:__Entity__ {id: row.id}) "
        "SET n.embed_text = row.embed_text, n.embedding = row.embedding",
        {"rows": payload},
    )
    graph.query(
        f"CREATE VECTOR INDEX {VECTOR_INDEX_NAME} IF NOT EXISTS "
        "FOR (n:__Entity__) ON (n.embedding) "
        "OPTIONS {indexConfig: {"
        f"`vector.dimensions`: {VECTOR_DIMENSIONS}, "
        "`vector.similarity_function`: 'cosine'"
        "}}"
    )
    graph.query("CALL db.awaitIndexes(30)")
    return len(payload)
```

- `embed_text`: 엔티티 ID와 1홉 이웃을 묶어 색인하고 `e5-small` 규격에 맞춰 저장 시 `passage: `, 질의 시 `query: ` 접두사를 분리해 벡터 진입 정확도를 높입니다.

---

## 4. GraphRAG 검색 전략 구현

기준선인 1번 Vector RAG는 `pgvector` Top-15 조회 후 `CrossEncoder` Top-4 리랭킹을 그대로 쓰고, Neo4j 그래프를 결합한 세 전략만 추가로 구현합니다.

### 4.1 1~2홉 그래프 탐색 쿼리

`VectorCypherRetriever`는 먼저 질문 벡터와 가장 가까운 상위 4개 엔티티를 탐색 출발점인 **진입 노드**로 찾습니다. 그다음 `TRAVERSAL_QUERY`를 실행해 진입 노드 주변의 관계 경로, 연관 상품, 출처 문서를 세 묶음으로 수집합니다.

| 반환 필드 | 수집 대상 | 활용처 |
| --- | --- | --- |
| `hop1`, `hop2` | 진입 노드 기준 1홉 최대 10건·2홉 최대 14건 관계 문장 | Graph 단독·Hybrid 프롬프트의 관계 근거 |
| `neighbors` | 1홉 상품 → 2홉 연관 상품 → 1홉 정책·분류 순 최대 6개 | Hybrid 확장 시 `pgvector` 재검색 키워드 |
| `sources` | `Document -[:MENTIONS]-> node` 원본 위키 파일명 | 탐색된 노드의 출처 문서 추적 |

```python
# part-04-ontology/step-02-hybrid-graphrag/compare_graphrag.py
# Neo4j 벡터 진입 노드에서 1~2홉 관계와 이웃 엔티티(2홉 연관 상품 우선)를 확장하는 Cypher
TRAVERSAL_QUERY = """
WITH node, score, [l IN labels(node) WHERE l <> '__Entity__'][0] AS label
WITH node, score, label,
     COLLECT {
         MATCH (node)-[r1]-(n1:__Entity__)
         WHERE type(r1) <> 'MENTIONS'
         RETURN DISTINCT CASE WHEN startNode(r1) = node
                              THEN node.id + ' -[' + type(r1) + ']-> ' + n1.id
                              ELSE n1.id + ' -[' + type(r1) + ']-> ' + node.id END
     } AS hop1_facts,
     COLLECT {
         MATCH (node)-[r1]-(n1:__Entity__)-[r2]-(n2:__Entity__)
         WHERE type(r1) <> 'MENTIONS' AND type(r2) <> 'MENTIONS' AND n2 <> node
         RETURN DISTINCT CASE WHEN startNode(r2) = n1
                              THEN n1.id + ' -[' + type(r2) + ']-> ' + n2.id
                              ELSE n2.id + ' -[' + type(r2) + ']-> ' + n1.id END
     } AS hop2_facts,
     COLLECT {
         MATCH (node)-[r1]-(n1:__Entity__)
         WHERE type(r1) <> 'MENTIONS' AND n1:Product
         RETURN DISTINCT n1.id
     } AS hop1_products,
     COLLECT {
         MATCH (node)-[r1]-(:PolicyRule)-[r2]-(n2:Product)
         WHERE type(r1) <> 'MENTIONS' AND type(r2) <> 'MENTIONS' AND n2 <> node
         RETURN DISTINCT n2.id
     } AS hop2_products,
     COLLECT {
         MATCH (node)-[r1]-(n1:__Entity__)
         WHERE type(r1) <> 'MENTIONS'
           AND any(l IN labels(n1) WHERE l IN ['PolicyRule', 'Category'])
         RETURN DISTINCT n1.id
     } AS hop1_context,
     COLLECT {
         MATCH (d:Document)-[:MENTIONS]->(node)
         RETURN DISTINCT d.source
     } AS sources
RETURN node.id AS entity,
       label,
       score,
       sources,
       (hop1_products + hop2_products + hop1_context)[..6] AS neighbors,
       hop1_facts[..10] AS hop1,
       hop2_facts[..14] AS hop2
"""
```

- `neighbors` 우선순위: `(hop1_products + hop2_products + hop1_context)[..6]` 순서로 `Product`를 정책·분류보다 앞세워, 기획전이나 정책 노드를 건너 2홉 너머에 있는 누락 상품까지 Hybrid 재검색 후보에 올립니다.

### 4.2 그래프 이웃 기반 Hybrid 확장

`retrieve_hybrid_chunks()`는 원 질문의 상위 청크 3건을 먼저 고정한 뒤, 그래프가 찾은 이웃 중 원래 질문에 없던 엔티티만 추려 `pgvector`에서 후보 10건을 추가 조회하고 상위 2건만 덧붙입니다.

```python
# 3) Hybrid용: 원 질문 상위 청크와 그래프가 새로 찾은 이웃 엔티티 청크를 결합
def retrieve_hybrid_chunks(
    store: PGVectorStore,
    reranker: CrossEncoder,
    query: str,
    base_reranked: list[tuple[Document, float]],
    graph_entities: list[str],
) -> list[tuple[Document, float]]:
    merged = list(base_reranked[:3])
    seen = {doc.page_content for doc, _ in merged}

    compact_query = query.replace(" ", "")
    new_entities = [
        entity
        for entity in graph_entities
        if entity.replace(" ", "") not in compact_query
    ][:6]
    if not new_entities:
        return list(base_reranked)

    neighbor_query = " ".join(new_entities)
    extra_candidates = [
        doc
        for doc in store.similarity_search(neighbor_query, k=10)
        if doc.page_content not in seen
    ]
    if extra_candidates:
        ranked = reranker.rank(
            f"{query} {neighbor_query}",
            [doc.page_content for doc in extra_candidates],
            top_k=2,
        )
        for item in ranked:
            merged.append((extra_candidates[item["corpus_id"]], float(item["score"])))

    return merged
```

- **상위 3건 고정**: 기존 Vector RAG가 잘 찾은 핵심 청크가 확장 후보에 밀려 탈락하지 않도록 먼저 고정합니다.
- **결합 질의 재정렬**: 추가 후보는 `원 질문 + 새 이웃명`으로 `CrossEncoder`를 다시 돌려 질문과 맞물리는 청크 2건만 최종 컨텍스트에 합칩니다.

### 4.3 Few-shot Text-to-Cypher 체인

`GraphCypherQAChain`에 넘기는 `CYPHER_GENERATION_PROMPT`는 네 가지 규칙을 고정합니다.

- **스키마와 속성 제한**: 허용 라벨 3종과 관계 5종만 쓰고, 모든 노드의 유일한 속성은 `id` 하나뿐이라고 명시합니다.
- **부분 일치와 예시 3종**: 완전 일치 `{id: '...'}` 대신 `WHERE n.id CONTAINS '...'`를 쓰도록 지정하고, 멀티홉 번들·전체 상품 집계·정책별 상품 집계 Few-shot 예시 3개를 제공합니다.

`make_cypher_chain()`은 내부 임베딩 속성과 출처 라벨을 스키마에서 빼고 체인을 만듭니다.

```python
# 4) Few-shot Text-to-Cypher 체인 생성 (내부 임베딩 속성 제외)
def make_cypher_chain(graph: Neo4jGraph, llm: ChatOpenAI) -> GraphCypherQAChain:
    for label, props in graph.structured_schema.get("node_props", {}).items():
        graph.structured_schema["node_props"][label] = [
            prop for prop in props if prop["property"] not in {"embedding", "embed_text"}
        ]
    return GraphCypherQAChain.from_llm(
        llm=llm,
        graph=graph,
        cypher_prompt=CYPHER_GENERATION_PROMPT,
        qa_prompt=CYPHER_QA_PROMPT,
        exclude_types=["Document", "__Entity__", "MENTIONS"],
        return_intermediate_steps=True,
        allow_dangerous_requests=True,
        top_k=20,
    )

def run_text_to_cypher(chain: GraphCypherQAChain, query: str) -> tuple[str, int, str]:
    try:
        res = chain.invoke({"query": query})
    except Exception as err:
        return "(Cypher 실행 오류)", 0, f"실행 실패: {err}"

    steps = res.get("intermediate_steps", [])
    cypher = steps[0].get("query", "").strip() if steps else ""
    rows = steps[1].get("context", []) if len(steps) > 1 else []
    return cypher, len(rows), res.get("result", "").strip()
```

- `exclude_types`와 `structured_schema`: 내부 속성 `embedding`·`embed_text`와 출처 라벨을 숨겨 비즈니스 관계만 Cypher 생성에 노출합니다.
- `run_text_to_cypher()`: Cypher 문법 오류가 나도 벤치마크 전체가 멈추지 않게 예외를 잡아 실패 문자열을 반환합니다.

---

## 5. 로컬 실행과 4종 전략 비교

### 5.1 자동 추출과 메타 스키마 확인

```bash
cd part-04-ontology
uv run python step-02-hybrid-graphrag/extract_graph.py
```

로컬 Docker `neo4j:5-community` `5.26.35`와 LiteLLM Proxy Ollama 폴백 모델 `qwen2.5:3b`, `temperature=0.0` 조건에서 모노마켓 위키 12편을 추출한 실제 출력입니다.

```text
[지식 추출 시작] 모델: smart | 문서 12편 | 허용 클래스 3종, 허용 관계 5종
  [01/12] 01_policy_shipping.md -> 노드 3개, 관계 2개
  [02/12] 02_policy_return_refund.md -> 노드 3개, 관계 2개
  [03/12] 03_policy_membership_cs.md -> 노드 0개, 관계 0개
  [04/12] 04_seller_nordic_living.md -> 노드 2개, 관계 1개
  [05/12] 05_seller_hanbit_tech.md -> 노드 5개, 관계 3개
  [06/12] 06_seller_fresh_table.md -> 노드 5개, 관계 7개
  [07/12] 07_product_mono_kettle.md -> 노드 7개, 관계 6개
  [08/12] 08_product_air_dock.md -> 노드 7개, 관계 6개
  [09/12] 09_product_quiet_buds.md -> 노드 2개, 관계 1개
  [10/12] 10_product_artisan_blend.md -> 노드 5개, 관계 4개
  [11/12] 11_promo_winter_homecafe.md -> 노드 4개, 관계 3개
  [12/12] 12_promo_desk_setup_b2b.md -> 노드 6개, 관계 4개

[벡터 인덱스 생성] entity_embeddings: 엔티티 29개 (384차원)

[적재 완료] 원본 Document 12개
라벨별 엔티티:
  - PolicyRule: 17개
  - Category: 8개
  - Product: 4개
관계 타입별 건수:
  - TARGETS: 10건
  - APPLIES_TO: 9건
  - OVERRIDES: 8건
  - SUBCLASS_OF: 7건
  - IN_CATEGORY: 5건
APOC 메타 스키마:
  (:Category)-[:SUBCLASS_OF]->(:Category)
  (:PolicyRule)-[:APPLIES_TO]->(:Category)
  (:PolicyRule)-[:OVERRIDES]->(:PolicyRule)
  (:PolicyRule)-[:TARGETS]->(:Product)
  (:Product)-[:IN_CATEGORY]->(:Category)
```

- **정규화 성과**: 3B 모델에서도 상품 4개·표준 분류 8개와 APOC 메타 스키마 5개 패턴이 `ontology.yaml`과 일치했고, 멤버십·CS 문서는 0건으로 걸러졌습니다.
- **3B 추출 편차**: 정책명이 자유 텍스트로 갈려 `PolicyRule`이 17개로 늘었고, 전기포트 `MK-200`이 `주방가전` 대신 `전자기기`로 연결되는 분류 노이즈가 남았습니다.

### 5.2 평가 질문 5건과 정답 기준

4종 전략 비교에 쓴 `BENCHMARK_CASES` 5건과 위키 문서 기준 정답입니다.

| 번호 · 유형 | 질문 핵심 | 정답 기준 |
| --- | --- | --- |
| Q1. 멀티홉 기획전 번들 | `MK-200`과 겨울 홈카페 10% 쿠폰을 함께 쓰는 다른 상품의 출고 마감과 반품 규정 | `FT-CB12`, 평일 낮 12시 마감, 신선식품 단순변심 반품 불가 |
| Q2. 멀티홉 패키지 보증 | `HT-65G`와 5,000원 패키지 쿠폰을 함께 쓰는 다른 상품의 판매가·반품·보증 기간 | `HT-QB3`, 129,000원, 밀봉 개봉 반품 불가, 초기 불량 30일 무상 교체 |
| Q3. 정책 예외 대조 | 겨울 홈카페 기획전 일반 회원이 참여 상품 2종을 단순변심 반품할 때 정책·배송비 차이 | `MK-200` 왕복 6,000원 1회 무료 우대, `FT-CB12` 반품 불가 유지 |
| Q4. 전체 상품 집계 | 모노마켓 위키 전체 상품 개수와 각 상품명·카테고리 | 총 4개: `MK-200` 주방가전, `HT-65G` 충전기, `HT-QB3` 무선오디오, `FT-CB12` 원두·콜드브루 |
| Q5. B2B 대상 집계 | B2B 법인 단체 주문 협의 적용 상품 개수, 상품명, 최소 주문 수량 | 총 3개: `HT-65G` 50개, `HT-QB3` 50개, `MK-200` 100개 이상 |

### 5.3 4종 전략 실측 비교

```bash
cd part-04-ontology
uv run python step-02-hybrid-graphrag/compare_graphrag.py
```

같은 `qwen2.5:3b`, `temperature=0.0`, `monomarket_wiki_chunks` 24청크와 `entity_embeddings` 29엔티티 환경에서 측정했습니다. 검색 보강 효과와 생성 오류를 분리해 볼 수 있게 **문서 청크 계열 2종**과 **그래프 전용 계열 2종**으로 나눴습니다.

**1. Vector RAG vs Hybrid GraphRAG**

| 질문 | 1. Vector RAG | 3. Hybrid GraphRAG |
| --- | --- | --- |
| Q1 | 기획전 `1.00`·원두 `0.98` 확보, `FT-CB12`·12시·반품 불가 정답 | `FT-CB12`·12시 정답, 추가된 전기포트 청크와 섞어 일반 반품 오답 |
| Q2 | 데스크셋업 기획전 누락, 판매가를 충전기 가격 48,000원으로 오답 | **데스크셋업 기획전 청크 `0.92` 추가 확보**, 반품·보증 정답과 판매가 누락 |
| Q3 | 전기포트·반품·기획전 확보, 3B가 두 상품 모두 12,000원 부담 오답 | **기획전 `0.99`·원두 `0.96` 양쪽 근거 확보**, 3B가 두 상품 예외 반대로 생성 |
| Q4 | 점수 `0.01~0.02`, 기획전 2건을 상품으로 오인하고 한빛 2종 누락 | **원두·기획전 보강으로 4종 확보**, 3B가 `MK-200` 중복 집계해 5개 오답 |
| Q5 | 전기포트 누락으로 한빛테크 2종만 응답 | **전기포트 청크 `0.96` 추가 확보해 총 3개·수량 포착**, 3번째 이름 `FT-CB12` 오답 |

**2. Graph Traversal 단독 vs Text-to-Cypher**

| 질문 | 2. Graph Traversal 단독 | 4. Text-to-Cypher |
| --- | --- | --- |
| Q1 | 겨울 홈카페 기획전 `0.963` 진입 성공, 수치 부재로 확인 불가 | `{id: 'MK-200'}` 완전 일치·방향 오류로 0건 |
| Q2 | 보증·`HT-65G` 진입 성공, 가격·조건 부재로 확인 불가 | `{id: 'HT-65G'}` 일치와 없는 `price` 속성 참조로 0건 |
| Q3 | 반품 예외 노드 진입 성공, 배송비 부재로 두 상품 반품 가능 오답 | 중괄호 Cypher `SyntaxError` 실행 실패 |
| Q4 | 정책 노드 4개 진입 후 문서 수와 섞여 12개 오답 | **`MATCH (p:Product)`로 4건 전수 조회 성공** |
| Q5 | 진입 노드 Top-4가 단체구매 노드를 놓쳐 확인 불가 | 없는 ID `B2B_단체주문협의`·역방향으로 0건 집계 |

### 5.4 대표 로그와 전략별 결론

전략별 차이가 가장 선명한 Q4와 Q5 구간만 추린 실제 출력이며, 긴 질문과 Cypher 줄은 가로 폭에 맞춰 줄바꿈했습니다.

```text
[질문 4/5 | 전체 상품·카테고리 집계]
Q: 모노마켓 위키에 등록된 전체 상품은 총 몇 개이며,
   각 상품이 속한 카테고리와 상품명을 모두 알려주세요.

  [1. Part 3 Vector RAG (pgvector + Rerank)]
    검색 청크: 12_promo_desk_setup_b2b.md(0.02), 11_promo_winter_homecafe.md(0.02),
              07_product_mono_kettle.md(0.02), 07_product_mono_kettle.md(0.01)
    답변:
      모노마켓 위키에 등록된 전체 상품은 4개입니다. 각 상품의 카테고리와 상품명은 다음과 같습니다:
      1. 카테고리: product, 상품명: 모노 무선 온도조절 전기포트 (MK-200)
      2. 카테고리: promo, 상품명: 모노 데스크셋업 & 기업 단체구매 프로그램
      3. 카테고리: promo, 상품명: 2026 겨울 홈카페 기획전
      4. 카테고리: product, 상품명: 프레시테이블 아티산 원두·콜드브루 세트 (FT-CB12)

  [4. Text-to-Cypher (GraphCypherQAChain + Few-shot)]
    생성 Cypher: MATCH (p:Product) OPTIONAL MATCH (p)-[:IN_CATEGORY]->(c:Category)
                 RETURN p.id AS product, p.name AS product_name,
                        collect(DISTINCT c.id) AS categories ORDER BY product
    조회 행수: 4건
    답변:
      그래프 조회 결과에서 확인 불가
      모든 상품의 카테고리와 상품명은 위의 Neo4j Cypher 조회 결과에서 확인할 수 있습니다.
      1. 모노 무선 온도조절 전기포트 (MK-200) - 카테고리: 전자기기
      2. 프레시테이블 아티산 원두·콜드브루 세트 (FT-CB12) - 카테고리: 신선식품
      3. 한빛 에어독 65W GaN 멀티충전기 (HT-65G) - 카테고리: 전자기기, 주방가전
      4. 한빛 콰이어트버즈 ANC 무선 이어버드 (HT-QB3) - 카테고리: 전자기기

[질문 5/5 | 조건부 정책 대상 집계]
Q: 모노마켓에서 B2B 법인 단체 주문 협의 정책이 적용되는 상품은 총 몇 개이며,
   각 상품의 이름과 최소 주문 수량 조건은 어떻게 되나요?

  [1. Part 3 Vector RAG (pgvector + Rerank)]
    검색 청크: 04_seller_nordic_living.md(0.96), 05_seller_hanbit_tech.md(0.84),
              09_product_quiet_buds.md(0.59), 12_promo_desk_setup_b2b.md(0.54)
    답변:
      모노마켓에서 B2B 법인 단체 주문 협의 정책이 적용되는 상품은
      `한빛 에어독 65W GaN 멀티충전기 (HT-65G)`와
      `한빛 콰이어트버즈 ANC 무선 이어버드 (HT-QB3)` 두 가지입니다.
      - `한빛 에어독 65W GaN 멀티충전기 (HT-65G)`: 최소 주문 수량은 50개 이상입니다.
      - `한빛 콰이어트버즈 ANC 무선 이어버드 (HT-QB3)`: 최소 주문 수량은 50개 이상입니다.

  [3. Hybrid GraphRAG (Graph Traversal + pgvector)]
    확장 청크: 04_seller_nordic_living.md(0.96), 05_seller_hanbit_tech.md(0.84),
              09_product_quiet_buds.md(0.59), 07_product_mono_kettle.md(0.96),
              06_seller_fresh_table.md(0.88)
    답변:
      모노마켓에서 B2B 법인 단체 주문 협의 정책이 적용되는 상품은 총 3개입니다.
      각 상품의 최소 주문 수량 조건은 다음과 같습니다:
      1. 한빛 에어독 65W GaN 멀티충전기 (HT-65G): 50개 이상
      2. 한빛 콰이어트버즈 ANC 무선 이어버드 (HT-QB3): 50개 이상
      3. 프레시테이블 아티산 원두·콜드브루 세트 (FT-CB12): 100개 이상

  [4. Text-to-Cypher (GraphCypherQAChain + Few-shot)]
    생성 Cypher: MATCH (r:PolicyRule {id: 'B2B_단체주문협의'})<-[:OVERRIDES|TARGETS]-(p:Product)
                 RETURN count(DISTINCT p) AS product_count, collect(DISTINCT p.id) AS products,
                        collect(DISTINCT p.min_order_quantity) AS min_quantities
    조회 행수: 1건
    답변:
      그래프 조회 결과에서 확인 불가
```

- **Hybrid 검색 보강**: 그래프 이웃 확장으로 Vector RAG가 놓친 데스크셋업 기획전 `0.92`, 원두 상품 `0.96`, 전기포트 상품 `0.96` 청크를 끌어올렸습니다.
- **Graph 단독의 한계**: 자동 추출 노드에 가격·수량 속성이 없어 세부 수치를 묻는 3건에서 모두 확인 불가로 빠졌습니다.
- **Text-to-Cypher의 양면성**: 전수 집계 Q4에서는 유일하게 4건을 정확히 찾았지만, 복합 조건에서는 스키마와 `id` 문구 불일치로 0건이나 문법 오류를 냈습니다.
- **3B 생성 모델 한계**: Hybrid가 누락 청크를 보강해도 `qwen2.5:3b`가 다중 근거의 상품 조건을 섞어, 추출과 최종 합성에는 더 큰 모델이 필요합니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-04-ontology/step-02-hybrid-graphrag)
