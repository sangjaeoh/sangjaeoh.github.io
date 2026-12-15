---
title: "Neo4j 기반 자동 지식 추출과 Hybrid GraphRAG"
excerpt: "Step 1의 3클래스 온톨로지로 위키 12편을 Neo4j에 자동 추출하고 Vector RAG, Graph Traversal, Hybrid GraphRAG, Text-to-Cypher 4종을 실측 비교했습니다."
categories:
  - AI
tags:
  - Neo4j
  - GraphRAG
  - Ontology
  - LangChain
date: 2026-12-15 17:11:00 +0900
toc: true
toc_sticky: true
toc_label: "목차"
series: llm
---

## 1. 지식 추출과 GraphRAG 설계

### 1.1 온톨로지 제약 트리플 파이프라인

LLM에게 스키마 제약 없이 자유 추출을 맡기면 같은 상품이 문서마다 다른 라벨과 이름으로 쪼개져 그래프 탐색이 깨집니다. `ontology.yaml`의 3클래스·5관계를 추출 제약으로 넘겨 위키 12편에서 트리플을 뽑고, 후처리 정규화와 벡터 색인을 거쳐 검색용 그래프를 완성합니다.

<figure>
  <img src="/assets/images/posts/ai/neo4j-hybrid-graphrag-guide/extraction-pipeline.svg"
       alt="상단 EXTRACT 단계에서 위키 12편과 3클래스 5관계 온톨로지 스키마를 LLMGraphTransformer로 추출하고 관계 정렬과 SKU 엔티티 통합을 거친 뒤, 하단 INDEX 단계에서 Neo4j에 Document 12개와 표준 SUBCLASS_OF 계층 7건을 적재하고 e5-small 384차원 벡터로 엔티티 29개와 관계 39건의 entity_embeddings 인덱스를 생성하는 파이프라인">
</figure>

- **스키마 제약**: 허용 클래스 3종, 관계 5종, 표준 카테고리 8개를 프롬프트와 검증 규칙에 고정해 허위 라벨 생성을 막습니다.
- **후처리와 색인**: 소형 모델의 관계 오추출과 문서별 상품명 분산을 정규화로 맞춘 뒤, 1홉 이웃 요약을 묶어 벡터 진입 정확도를 보강합니다.

### 1.2 4종 검색 전략 구조

자동 추출한 Neo4j 그래프와 기존 PostgreSQL `pgvector` 청크 테이블을 바탕으로 멀티홉·예외·집계 질문 5건에 네 전략을 대조합니다.

<figure>
  <img src="/assets/images/posts/ai/neo4j-hybrid-graphrag-guide/graphrag-4-strategies.svg"
       alt="1번 Vector RAG의 pgvector Top-15와 CrossEncoder Top-4 리랭킹, 2번 VectorCypherRetriever의 Neo4j 벡터 Top-4 진입과 1~2홉 Cypher 확장, 3번 Hybrid GraphRAG의 그래프 이웃 발견 기반 pgvector 확장 검색, 4번 GraphCypherQAChain의 Few-shot 3예시 Cypher 생성과 Neo4j 직접 실행을 비교한 구조도">
</figure>

- **Vector RAG vs Graph Traversal**: Vector RAG는 문맥 점수가 낮은 멀티홉 문서를 놓치고, Graph Traversal은 노드 `id`만 있어 가격·수량 같은 본문 수치를 답하지 못합니다.
- **Hybrid GraphRAG**: 그래프 탐색이 찾아낸 연관 엔티티로 `pgvector`를 추가 검색해 관계 경로와 원문 청크를 함께 전달합니다.
- **Text-to-Cypher**: `COUNT` 집계에 강하지만 소형 모델에서는 Cypher 문법 오류나 `id` 불일치로 빈 결과가 나올 위험이 큽니다.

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

- `monomarket_wiki_chunks`: Vector RAG와 Hybrid GraphRAG가 조회할 PostgreSQL `pgvector` 24개 청크 테이블이 먼저 적재되어 있어야 합니다.
- `neo4j:5-community`: 단일 DB를 사용하므로 `extract_graph.py`를 실행하면 Step 1의 수동 그래프를 비우고 위키 자동 추출 그래프로 교체합니다.

### 2.2 런타임 저장소와 디렉터리 트리

PostgreSQL 청크 테이블은 읽기 전용으로 재사용하고, Neo4j에는 추출 그래프와 `entity_embeddings` 벡터 인덱스를 새로 적재합니다.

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

Step 1 패키지에 더해 추출, GraphRAG 검색, `pgvector` 리랭킹용 패키지 8종을 추가합니다.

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

### 3.2 스키마 로드와 LLM 트리플 변환

`extract_graph.py`는 `ontology.yaml`의 클래스·관계 규약과 표준 카테고리 어휘를 읽어 `LLMGraphTransformer`에 넘깁니다.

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

- `ignore_tool_usage=True, strict_mode=False`: 함수 호출 대신 JSON 배열 프롬프트로 트리플을 뽑고, 엄격 필터링을 꺼 `normalize_graph_document()`가 관계 방향 오추출과 어휘 변형을 보정할 여지를 남깁니다.

### 3.3 관계 방향 정렬과 SKU 통합

문서별 추출 결과는 `normalize_graph_document()`에서 어휘와 관계 방향을 맞추고, `resolve_entities()`가 전체 문서의 같은 상품 모델코드를 하나로 합칩니다.

```python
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

        # 정책 -> 상품/카테고리 관계가 서로 바뀌어 추출된 경우 온톨로지 도메인·레인지로 정렬
        if rel_type == "APPLIES_TO" and src_type == "PolicyRule" and dst_type == "Product":
            rel_type = "TARGETS"
        elif rel_type == "TARGETS" and src_type == "PolicyRule" and dst_type == "Category":
            rel_type = "APPLIES_TO"
        elif rel_type == "TARGETS" and src_type == "Category" and dst_type == "Product":
            src_type = "PolicyRule"

        if (src_type, rel_type, dst_type) not in allowed_rel_set:
            continue
    # ... 어휘 검증 및 중복 제거 후 GraphDocument 반환 ...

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

- **도메인·레인지 교정**: 3B 모델이 `APPLIES_TO`와 `TARGETS`를 혼동하거나 주체를 `Category`로 잘못 잡더라도 스키마 쌍에 맞춰 관계명과 출발 클래스를 보정해 트리플 유실을 줄입니다.
- **대표 표기·클래스 통합**: 동일 모델코드는 가장 긴 상품명으로 통일하고, 한 ID에 여러 라벨이 겹치면 `Product` → `PolicyRule` → `Category` 순의 `LABEL_PRIORITY`로 단일화합니다.

### 3.4 그래프 적재와 TBox 계층 보강

정제된 `GraphDocument`를 적재할 때 원본 `Document` 출처 링크와 표준 `SUBCLASS_OF` 계층을 함께 넣습니다.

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
    # 추출된 카테고리 노드 사이의 표준 상위 분류 계층(TBox SUBCLASS_OF) 연결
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

- `baseEntityLabel=True, include_source=True`: 모든 엔티티에 공통 `__Entity__` 라벨을 붙여 단일 벡터 인덱스로 묶고 `Document -[:MENTIONS]-> __Entity__` 출처 링크를 남깁니다.
- `SUBCLASS_OF` 보강: 위키 본문에 모든 상위 분류 관계가 명시되지 않더라도 `ontology.yaml`의 계층 7건을 `MERGE`해 상속 경로를 보존합니다.

### 3.5 엔티티 임베딩 인덱스 생성

적재된 엔티티마다 1홉 이웃 관계 요약을 덧붙여 `e5-small` 384차원 코사인 벡터 인덱스를 만듭니다.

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

- `embed_text`: 엔티티 ID와 1홉 관계 이웃을 함께 색인해 질문 표현과 엔티티명이 정확히 겹치지 않아도 벡터 진입 정확도를 높입니다.

---

## 4. GraphRAG 검색 전략 구현

기준선인 Vector RAG는 `pgvector` Top-15 조회와 `CrossEncoder` Top-4 리랭킹을 그대로 쓰고, 그래프를 결합한 세 전략만 추가로 구현합니다.

### 4.1 1~2홉 그래프 탐색 쿼리

`compare_graphrag.py`의 `VectorCypherRetriever`는 `query: ` 접두사와 L2 정규화를 적용하는 `E5QueryEmbedder`로 진입 노드를 찾은 뒤, `TRAVERSAL_QUERY`로 1~2홉 관계와 연관 상품을 꺼냅니다.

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

- `neighbors` 우선순위: `(hop1_products + hop2_products + hop1_context)[..6]` 순서로 연관 `Product`를 `PolicyRule`·`Category`보다 앞세워, Hybrid 확장 시 누락 상품 문서를 우선 재검색하게 합니다.

### 4.2 그래프 이웃 기반 Hybrid 확장

`retrieve_hybrid_chunks()`는 그래프 탐색이 발견한 이웃 중 원래 질문에 없던 엔티티만 추려 `pgvector`를 재검색합니다.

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

- **보강 전략**: 원 질문 상위 3개 청크를 고정해 노이즈 역전을 막고, 미포함 이웃 엔티티로 찾은 추가 후보는 `질문 + 이웃명` 결합 질의로 재정렬해 2건만 덧붙입니다.

### 4.3 Few-shot Text-to-Cypher 체인

`make_cypher_chain()`은 내부 임베딩 속성과 출처 라벨을 스키마에서 걷어내고, `id` 속성 전용 규칙과 Few-shot 예시 3개를 담은 `CYPHER_GENERATION_PROMPT`를 연결합니다.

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

- **스키마 정제·예외 격리**: 내부 속성 `embedding`·`embed_text`와 출처 스키마 `Document`·`__Entity__`·`MENTIONS`를 제외해 LLM이 비즈니스 `id`와 5개 관계만 쓰도록 제한하고, Cypher 오류가 나도 벤치마크 루프가 멈추지 않게 실패 문자열을 반환합니다.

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

- 정규화와 SKU 통합 덕분에 3B 모델에서도 `Product` 4개·`Category` 8개가 정확히 유지됐고, 멤버십·CS 문서는 0건으로 걸러져 잡음이 빠졌습니다.
- 반면 `MK-200`이 `주방가전` 대신 `전자기기`에 연결되거나 반품 불가 규칙이 문서마다 다른 문구로 갈려 `PolicyRule`이 17개까지 늘어나는 소형 모델 편차가 남았습니다.

### 5.2 5개 질문 벤치마크 대조표

```bash
cd part-04-ontology
uv run python step-02-hybrid-graphrag/compare_graphrag.py
```

같은 `qwen2.5:3b`, `temperature=0.0`, `monomarket_wiki_chunks` 24청크와 `entity_embeddings` 29엔티티 환경에서 질문 5건을 4종 전략으로 실측한 결과입니다.

| 질문 유형 | Vector RAG | Hybrid GraphRAG 검색·답변 | Graph 단독 · Text-to-Cypher |
| --- | --- | --- | --- |
| 1. 멀티홉 기획전 번들 | 기획전·원두 문서 확보, `FT-CB12`·12시·반품 불가 정답 | 전기포트·데스크셋업 문서 추가, 생성에서 일반 반품 혼동 | Graph 단독 확인 불가, Cypher `SyntaxError` 실패 |
| 2. 멀티홉 패키지 보증 | `HT-QB3` 찾았으나 충전기 가격 48,000원 혼동 | 데스크셋업 기획전 청크 0.91·0.67 보강, 생성에서 수치 미정 응답 | Graph 단독 확인 불가, Cypher `id` 불일치 0건 |
| 3. 기획전 반품 대조 | 두 상품 모두 12,000원 고객 부담으로 혼동 | 원두 상품 문서 0.96 추가 확보, 생성에서 두 상품 정책 뒤바뀜 | Graph 단독 정책 혼동, Cypher `SyntaxError` 실패 |
| 4. 전체 상품 집계 | 청크 점수 0.01~0.02, 기획전 2건을 상품으로 오인 | 원두·기획전 보강으로 4종 확보했으나 5개로 중복 집계 | Graph 단독 12개 오인, **Cypher 4건 정확 조회** |
| 5. B2B 대상 집계 | 전기포트 문서 누락으로 한빛테크 2종만 응답 | **전기포트 문서 0.96 확보해 총 3개 포착**, 3번째 이름 혼동 | Graph 단독 확인 불가, Cypher `id` 불일치 확인 불가 |

### 5.3 집계·조건 질의 로그와 모델 한계

질문 4번과 5번에서 전략 차이가 뚜렷하게 나타난 구간만 추린 실제 출력이며, 긴 Cypher와 근거 줄은 가로 폭에 맞춰 줄바꿈했습니다.

```text
[질문 4/5 | 전체 상품·카테고리 집계]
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
    생성 Cypher: MATCH (r1:PolicyRule {id: 'B2B_단체주문협의'})-[:OVERRIDES]->(r2:PolicyRule)
                 MATCH (r2)-[:APPLIES_TO]->(c:Category)-[:SUBCLASS_OF]->(c2:Category)
                 MATCH (r2)-[:TARGETS]->(p:Product)
                 RETURN count(DISTINCT p) AS product_count, ...
    조회 행수: 1건
    답변:
      그래프 조회 결과에서 확인 불가
```

- **검색 보강 효과**: Hybrid GraphRAG는 그래프 이웃 확장으로 Vector RAG가 놓친 데스크셋업·원두·전기포트 청크를 `0.91~0.96` 점수로 끌어올렸습니다.
- **전략별 역할 분담**: `VectorCypherRetriever` 단독은 수치 누락으로 3건에서 확인 불가로 빠졌고, `GraphCypherQAChain`은 전수 집계에서는 4건을 정확히 뽑았으나 복합 조건에서 문법 오류와 `PolicyRule.id` 불일치를 냈습니다.
- **모델 크기 한계**: `qwen2.5:3b`는 확장 청크가 실려도 다중 근거에서 상품별 조건을 섞으므로, 실무 적용 시에는 추출과 최종 합성에 더 큰 모델을 두고 정책 ID 정규화를 보강해야 합니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-04-ontology/step-02-hybrid-graphrag)
