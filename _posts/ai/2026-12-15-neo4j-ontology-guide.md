---
title: "Neo4j 기반 기본 온톨로지"
excerpt: "3클래스·5관계 YAML 온톨로지 검증, Neo4j 제약 조건과 APOC 메타 조회, Cypher 기반 카테고리 상속·규칙 덮어쓰기 추론과 집계를 정리했습니다."
categories:
  - AI
tags:
  - Neo4j
  - Ontology
  - Cypher
  - Knowledge Graph
date: 2026-12-15 15:23:00 +0900
last_modified_at: 2026-12-15 17:02:00 +0900
toc: true
toc_sticky: true
toc_label: "목차"
series: llm
---

## 1. 온톨로지와 Neo4j 그래프 모델

### 1.1 스키마와 인스턴스 계층 설계

배송·반품·프로모션 규정이 여러 문서에 흩어져 있으면 벡터 청크 검색만으로 카테고리 상속이나 예외 규칙 덮어쓰기를 일관되게 판정하기 어렵습니다. Neo4j 속성 그래프에 도메인 규칙을 **3개 클래스와 5개 관계**로 고정하면 Cypher 쿼리 하나로 최종 적용 정책을 계산할 수 있습니다.

| 구분 | 역할 | 모노마켓 구성 |
| --- | --- | --- |
| 온톨로지 스키마 | 허용 클래스·관계 방향, 분류 계층과 상시 정책 정의 | `Category`, `PolicyRule`, `Product` 3클래스·5관계, 카테고리 8개·상시 정책 7개 |
| 지식 그래프 인스턴스 | 스키마 규약에 맞춰 적재하는 상품과 한시 프로모션 | 상품 4개, 프로모션 정책 3개, 분류와 지정 대상 관계 |

<figure>
  <img src="/assets/images/posts/ai/neo4j-ontology-guide/ontology-schema.svg"
       alt="상단 온톨로지 계층의 PolicyRule과 Category 2개 클래스 및 OVERRIDES, APPLIES_TO, SUBCLASS_OF 관계, 하단 인스턴스 계층의 Product 클래스와 두 계층을 잇는 TARGETS, IN_CATEGORY 관계로 구성된 3클래스 5관계 모노마켓 온톨로지 구조">
</figure>

- **속성 흡수 기준**: 입점사, 물류센터, 보증 기간, 프로모션 기간은 별도 노드로 분리하지 않고 `Product`와 `PolicyRule` 속성으로 흡수해 추가 조인 홉 없이 바로 조회하게 했습니다.
- **최소 연결 원칙**: 상품마다 출고·반품 규칙을 복제하지 않고 최하위 카테고리 하나만 `IN_CATEGORY`로 연결해 추후 자동 추출 단계에서도 같은 스키마를 재사용합니다.

### 1.2 카테고리 상속과 규칙 덮어쓰기

상품의 최종 적용 정책은 카테고리 상속 규칙과 상품 지정 규칙을 후보로 모은 뒤, `OVERRIDES` 관계로 밀려난 상위 규칙을 제외해 확정합니다.

<figure>
  <img src="/assets/images/posts/ai/neo4j-ontology-guide/rule-inference-flow.svg"
       alt="EFFECTIVE_RULES_CYPHER가 SUBCLASS_OF와 TARGETS 후보 규칙 수집, NOT EXISTS OVERRIDES 덮어쓰기 제거, 적용 출처와 덮어쓴 기본 규칙 반환 3단계로 동작하며 겨울 홈카페 기획전에서 MK-200은 기획전 무료 반품 우대로 덮어쓰이고 FT-CB12는 신선식품 반품 불가 예외를 유지하는 흐름도">
</figure>

- `SUBCLASS_OF*0..`: 상품의 직접 카테고리부터 최상위 `전체상품`까지 `APPLIES_TO` 정책을 거슬러 올라갑니다.
- `TARGETS`: 프로모션이나 B2B 규칙처럼 특정 상품에 직접 걸린 `PolicyRule`을 후보에 더합니다.
- `OVERRIDES*1..`: 후보 안에서 다른 규칙이 덮어쓰지 않은 정책만 남겨 최종 규칙과 덮어쓴 근거를 반환합니다.

---

## 2. 로컬 인프라와 프로젝트 구성

### 2.1 Neo4j 컨테이너와 환경 변수

로컬 그래프 DB는 루트 `infra/docker-compose.yml`의 `neo4j:5-community` 이미지와 `graph` 프로파일로 실행합니다.

```yaml
# infra/docker-compose.yml
services:
  # 그래프 DB
  neo4j:
    image: neo4j:5-community
    profiles: ["graph", "agent", "all"]
    ports:
      - "127.0.0.1:7474:7474"   # Neo4j Browser
      - "127.0.0.1:7687:7687"   # Bolt
    environment:
      NEO4J_AUTH: ${NEO4J_AUTH:-neo4j/ai_password}
      NEO4J_PLUGINS: '["apoc"]'
      NEO4J_dbms_security_procedures_unrestricted: "apoc.*"
      NEO4J_dbms_security_procedures_allowlist: "apoc.*"
      NEO4J_server_memory_heap_initial__size: "256m"
      NEO4J_server_memory_heap_max__size: "512m"
      NEO4J_server_memory_pagecache_size: "256m"
    healthcheck:
      test: ["CMD-SHELL", "wget --no-verbose --tries=1 --spider http://127.0.0.1:7474 || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 30s
    volumes:
      - neo4j_data:/data
    deploy:
      resources:
        limits:
          memory: 1536m
```

- `127.0.0.1`: Browser `7474`와 Bolt `7687` 포트를 루프백에만 바인딩해 외부 접근을 막습니다.
- `NEO4J_PLUGINS`: `apoc` 플러그인과 `apoc.*` 프로시저를 허용해 `apoc.meta.data()` 메타 스키마 조회를 활성화합니다.
- `1536m`: 컨테이너 메모리 상한 안에서 JVM 힙 512m과 페이지 캐시 256m을 고정해 OOM을 방지합니다.

저장소 루트의 `.env`를 Docker Compose는 `--env-file` 옵션으로, Python 스크립트는 `load_dotenv(find_dotenv())`로 함께 읽습니다.

```bash
NEO4J_URI=bolt://127.0.0.1:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=ai_password
NEO4J_AUTH=neo4j/ai_password
```

### 2.2 실습 디렉터리 트리

```text
ai-engineering-lab/
├── .env                                        # Neo4j 접속 및 인증 환경변수
├── infra/
│   └── docker-compose.yml                      # neo4j:5-community + APOC 서비스 정의
└── part-04-ontology/
    ├── pyproject.toml                          # 온톨로지 실습 패키지 의존성
    └── step-01-neo4j-ontology/
        ├── ontology.yaml                       # 3클래스·5관계 규약 및 상시 정책 계층
        ├── seed_data.yaml                      # 상품 4종·프로모션 규칙 3종 인스턴스
        ├── build_graph.py                      # 검증·제약 조건·적재·APOC 메타 확인 스크립트
        └── explore_ontology.py                 # 상속·덮어쓰기 추론 및 4종 탐색 스크립트
```

---

## 3. 스키마 선언과 그래프 구축

### 3.1 필수 라이브러리 설치

적재와 추론 스크립트는 아래 세 패키지를 사용합니다.

| 패키지 | 역할 |
| --- | --- |
| `neo4j` | Bolt 프로토콜 드라이버, 트랜잭션과 Cypher 실행 |
| `pyyaml` | `ontology.yaml`과 `seed_data.yaml` 파싱 |
| `python-dotenv` | 상위 디렉터리 `.env` 탐색과 환경변수 로드 |

```bash
# 새 프로젝트에 필수 라이브러리 설치
uv init --python 3.11
uv add neo4j pyyaml python-dotenv

# 실습 저장소 환경 동기화
cd part-04-ontology
uv sync
```

### 3.2 허용 클래스·관계와 상시 정책

`ontology.yaml`은 허용할 3개 클래스와 5개 관계의 출발·도착 클래스를 고정하고, 카테고리 계층과 상시 정책 간 덮어쓰기를 선언합니다.

```yaml
# part-04-ontology/step-01-neo4j-ontology/ontology.yaml
# 모노마켓 도메인 온톨로지 설계도 (3클래스 · 5관계)

classes:
  - Category
  - PolicyRule
  - Product

relations:
  SUBCLASS_OF: {source: Category, target: Category}
  IN_CATEGORY: {source: Product, target: Category}
  APPLIES_TO: {source: PolicyRule, target: Category}
  OVERRIDES: {source: PolicyRule, target: PolicyRule}
  TARGETS: {source: PolicyRule, target: Product}

# ... Category 8종 · 상시 PolicyRule 7종 노드 선언 생략 ...

edges:
  # 카테고리 분류 계층
  - {type: SUBCLASS_OF, source: cat_general, target: cat_all}
  - {type: SUBCLASS_OF, source: cat_kitchen, target: cat_general}
  - {type: SUBCLASS_OF, source: cat_electronics, target: cat_general}
  - {type: SUBCLASS_OF, source: cat_charger, target: cat_electronics}
  - {type: SUBCLASS_OF, source: cat_audio, target: cat_electronics}
  - {type: SUBCLASS_OF, source: cat_fresh, target: cat_all}
  - {type: SUBCLASS_OF, source: cat_coffee, target: cat_fresh}

  # 카테고리 수준 상시 정책
  - {type: APPLIES_TO, source: rule_shipping_standard, target: cat_all}
  - {type: APPLIES_TO, source: rule_return_standard, target: cat_all}
  - {type: APPLIES_TO, source: rule_defect_free, target: cat_all}
  - {type: APPLIES_TO, source: rule_return_elec_seal, target: cat_electronics}
  - {type: APPLIES_TO, source: rule_shipping_coldchain, target: cat_fresh}
  - {type: APPLIES_TO, source: rule_return_fresh_block, target: cat_fresh}

  # 카테고리 예외의 상위 규칙 덮어쓰기
  - {type: OVERRIDES, source: rule_shipping_coldchain, target: rule_shipping_standard}
  - {type: OVERRIDES, source: rule_return_elec_seal, target: rule_return_standard}
  - {type: OVERRIDES, source: rule_return_fresh_block, target: rule_return_standard}
```

### 3.3 상품·프로모션 인스턴스 데이터

`seed_data.yaml`은 개별 상품 4종과 한시 프로모션 정책 3종, 최하위 카테고리 연결과 상품 지정 규칙 연결을 담습니다.

```yaml
# part-04-ontology/step-01-neo4j-ontology/seed_data.yaml
# 모노마켓 지식 그래프 인스턴스 데이터

nodes:
  Product:
    - id: MK-200
      name: 모노 무선 온도조절 전기포트
      price: 69000
      seller: 노르딕리빙
      warehouse: 용인 통합 물류센터
      b2b_min_qty: 100
      source: 07_product_mono_kettle.md
    # ... HT-65G, HT-QB3 생략 ...
    - id: FT-CB12
      name: 프레시테이블 아티산 원두·콜드브루 세트
      price: 34000
      seller: 프레시테이블
      warehouse: 이천 콜드체인 센터
      source: 10_product_artisan_blend.md

  # 프로모션별 상품 지정 정책
  PolicyRule:
    - id: rule_promo_winter_coupon
      kind: promo
      name: 겨울 홈카페 10% 동시구매 쿠폰
      promo: 2026 겨울 홈카페 기획전
      period: 2026-12-01 ~ 2026-12-31
      summary: 참여 상품 2종 동시 구매 시 10% 공식 쿠폰 할인
    - id: rule_promo_winter_free_return
      kind: return
      name: 겨울 홈카페 기획전 무료 반품 우대
      promo: 2026 겨울 홈카페 기획전
      period: 2026-12-01 ~ 2026-12-31
      summary: 기획전 기간 일반 회원 단순변심 왕복배송비 6,000원 1회 면제
    # ... rule_promo_desk_coupon 생략 ...

edges:
  # 상품별 최하위 카테고리
  - {type: IN_CATEGORY, source: MK-200, target: cat_kitchen}
  # ... HT-65G, HT-QB3 생략 ...
  - {type: IN_CATEGORY, source: FT-CB12, target: cat_coffee}

  # 상품 지정 프로모션·단체구매 규칙과 반품 우대 덮어쓰기
  - {type: TARGETS, source: rule_promo_winter_coupon, target: MK-200}
  - {type: TARGETS, source: rule_promo_winter_coupon, target: FT-CB12}
  - {type: TARGETS, source: rule_promo_winter_free_return, target: MK-200}
  - {type: OVERRIDES, source: rule_promo_winter_free_return, target: rule_return_standard}
  # ... 데스크셋업·B2B TARGETS 생략 ...
```

- **대상 분리**: 쿠폰 `TARGETS`는 `MK-200`과 `FT-CB12`를 모두 가리키지만, 무료 반품 우대 `TARGETS`는 `MK-200`에만 걸어 신선식품 반품 불가 예외를 유지합니다.

### 3.4 적재 전 식별자·연결 규칙 검증

Neo4j 5 Community Edition은 라벨 간 연결 규칙을 DB 차원에서 막지 않으므로, `build_graph.py`가 적재 전에 식별자와 관계 방향을 검증합니다.

```python
# part-04-ontology/step-01-neo4j-ontology/build_graph.py
IDENT_RE = re.compile(r"^[A-Za-z_][A-Za-z0-9_]*$")

# ... load_yaml, make_driver 생략 ...

# 스키마 식별자와 관계 참조 검증
def validate_schema(classes: list[str], relations: dict) -> None:
    for label in classes:
        if not IDENT_RE.fullmatch(label):
            raise ValueError(f"잘못된 클래스 이름: {label}")
    for rel_type, spec in relations.items():
        if not IDENT_RE.fullmatch(rel_type):
            raise ValueError(f"잘못된 관계 이름: {rel_type}")
        if spec["source"] not in classes or spec["target"] not in classes:
            raise ValueError(f"선언되지 않은 클래스를 참조한 관계: {rel_type}")

# ... collect_nodes 생략 ...

# 관계가 온톨로지 규칙에 맞는지 검증
def validate_edge(edge: dict, relations: dict, node_labels: dict[str, str]) -> None:
    rel_type = edge["type"]
    if rel_type not in relations:
        raise ValueError(f"허용되지 않은 관계: {rel_type}")

    for endpoint in ("source", "target"):
        if edge[endpoint] not in node_labels:
            raise ValueError(f"존재하지 않는 노드 ID: {edge[endpoint]}")

    src_label = node_labels[edge["source"]]
    dst_label = node_labels[edge["target"]]
    spec = relations[rel_type]
    if src_label != spec["source"] or dst_label != spec["target"]:
        raise ValueError(
            f"연결 규칙 위반: ({src_label})-[:{rel_type}]->({dst_label}), "
            f"허용: ({spec['source']})-[:{rel_type}]->({spec['target']})"
        )
```

- `IDENT_RE`: Cypher 라벨과 관계 타입은 `$param` 바인딩을 지원하지 않아 f-string으로 삽입하므로 영문자·숫자·밑줄만 허용해 쿼리 주입을 차단합니다.

### 3.5 유일성 제약과 트랜잭션 적재

이전 단계의 잔존 인덱스와 제약을 정리한 뒤 3개 클래스에 `UNIQUE` 제약을 생성하고 단일 쓰기 트랜잭션으로 적재합니다.

{% raw %}
```python
# 이전 스키마·단계 잔존 제약과 벡터 인덱스를 정리하고 현재 클래스 UNIQUE 제약 생성
def setup_constraints(driver: Driver, classes: list[str]) -> None:
    expected = {f"{label.lower()}_id_unique" for label in classes}
    driver.execute_query("DROP INDEX entity_embeddings IF EXISTS")

    existing = driver.execute_query(
        "SHOW CONSTRAINTS YIELD name, type WHERE type = 'UNIQUENESS' RETURN name",
        routing_=RoutingControl.READ,
    ).records
    for row in existing:
        name = row["name"]
        if name not in expected and IDENT_RE.fullmatch(name):
            driver.execute_query(f"DROP CONSTRAINT `{name}` IF EXISTS")

    for label in classes:
        constraint_name = f"{label.lower()}_id_unique"
        driver.execute_query(
            f"CREATE CONSTRAINT {constraint_name} IF NOT EXISTS "
            f"FOR (n:`{label}`) REQUIRE n.id IS UNIQUE"
        )

# 검증된 노드와 관계를 Neo4j에 적재
def load_graph(
    driver: Driver,
    nodes: list[tuple[str, dict]],
    edges: list[dict],
    relations: dict,
    node_labels: dict[str, str],
) -> None:
    for edge in edges:
        validate_edge(edge, relations, node_labels)

    def write_all(tx) -> None:
        tx.run("MATCH (n) DETACH DELETE n")
        for label, props in nodes:
            tx.run(
                f"MERGE (n:`{label}` {{id: $id}}) SET n += $props",
                id=props["id"],
                props=props,
            )
        for edge in edges:
            src_label = node_labels[edge["source"]]
            dst_label = node_labels[edge["target"]]
            rel_type = edge["type"]
            tx.run(
                f"MATCH (a:`{src_label}` {{id: $source}}), "
                f"(b:`{dst_label}` {{id: $target}}) "
                f"MERGE (a)-[r:`{rel_type}`]->(b) SET r += $props",
                source=edge["source"],
                target=edge["target"],
                props=edge.get("props", {}),
            )

    with driver.session() as session:
        session.execute_write(write_all)
```
{% endraw %}

- `setup_constraints()`: 단일 DB를 다음 GraphRAG 단계와 공유하므로 이전 실행의 `entity_embeddings` 벡터 인덱스와 불필요한 `UNIQUENESS` 제약을 먼저 지웁니다.
- `load_graph()`: `session.execute_write(write_all)` 단일 쓰기 트랜잭션에서 `DETACH DELETE`와 재적재를 묶어 중간 실패 시 부분 적재를 막습니다.

---

## 4. Cypher 기반 규칙 추론 구현

### 4.1 상속·덮어쓰기 공통 쿼리

`explore_ontology.py`의 `resolve_rules()`는 카테고리 상속과 상품 지정 규칙을 합쳐 계산하는 단일 쿼리 `EFFECTIVE_RULES_CYPHER`를 실행합니다.

```python
# part-04-ontology/step-01-neo4j-ontology/explore_ontology.py
# 카테고리 상속과 상품 지정 규칙을 합쳐 최종 적용 규칙을 추론하는 공통 쿼리
EFFECTIVE_RULES_CYPHER = """
MATCH (p:Product)
WHERE $product_id IS NULL OR p.id = $product_id
OPTIONAL MATCH (p)-[:IN_CATEGORY]->(:Category)-[:SUBCLASS_OF*0..]->(cat:Category)
               <-[:APPLIES_TO]-(r:PolicyRule)
WHERE $kind IS NULL OR r.kind = $kind
WITH p,
     collect(DISTINCT CASE WHEN r IS NOT NULL
         THEN {rule: r, origin: '카테고리: ' + cat.name} END) AS cat_entries
OPTIONAL MATCH (tr:PolicyRule)-[:TARGETS]->(p)
WHERE $include_promo AND ($kind IS NULL OR tr.kind = $kind)
WITH p, cat_entries,
     collect(DISTINCT CASE WHEN tr IS NOT NULL
         THEN {
             rule: tr,
             origin: coalesce('프로모션: ' + tr.promo, '상품 지정')
         } END) AS target_entries
WITH p, cat_entries + target_entries AS entries
WITH p, entries, [e IN entries | e.rule] AS candidates
UNWIND entries AS entry
WITH p, entry.rule AS rule, entry.origin AS origin, candidates
WHERE NOT EXISTS {
    MATCH (other:PolicyRule)-[:OVERRIDES*1..]->(rule)
    WHERE other IN candidates
}
OPTIONAL MATCH (rule)-[:OVERRIDES*1..]->(base:PolicyRule)
WHERE base IN candidates
RETURN p.id AS product_id,
       rule.kind AS kind,
       rule.name AS name,
       rule.summary AS summary,
       rule.cutoff_hour AS cutoff_hour,
       origin,
       collect(DISTINCT base.name) AS overridden
ORDER BY product_id, kind, name
"""

# 단일 상품 또는 전체 상품의 최종 적용 규칙 조회
def resolve_rules(
    runner: Driver | Transaction,
    product_id: str | None = None,
    kind: str | None = None,
    include_promo: bool = False,
) -> list[dict]:
    params = {
        "product_id": product_id,
        "kind": kind,
        "include_promo": include_promo,
    }
    if isinstance(runner, Driver):
        return runner.execute_query(
            EFFECTIVE_RULES_CYPHER,
            params,
            routing_=RoutingControl.READ,
            result_transformer_=Result.data,
        )
    return runner.run(EFFECTIVE_RULES_CYPHER, params).data()
```

- `WHERE other IN candidates`: 전역 `OVERRIDES` 엣지가 있더라도 `include_promo=False`일 때나 타 상품 전용 우대 규칙이 기본 규칙을 가리지 않도록 해당 상품의 후보 집합 안에서만 덮어쓰기를 판정합니다.

### 4.2 롤백 시뮬레이션과 정책 집계

`resolve_rules()`가 `Driver`와 `Transaction`을 모두 받으므로, 신상품 임시 등록 시뮬레이션과 전체 상품 정책 집계가 같은 추론 쿼리를 그대로 재사용합니다.

```python
# 정책을 직접 연결하지 않은 신상품의 규칙 자동 추론
def demo_new_product_inference(driver: Driver) -> None:
    print("\n[2. 정책 연결 없는 신상품 자동 추론]")
    with driver.session() as session:
        tx = session.begin_transaction()
        try:
            tx.run(
                "MATCH (parent:Category {id: 'cat_electronics'}) "
                "CREATE (sub:Category {id: 'cat_webcam', name: '웹캠'})"
                "-[:SUBCLASS_OF]->(parent) "
                "CREATE (p:Product {id: 'HT-WC4', name: '한빛 4K 웹캠', price: 89000, "
                "seller: '한빛테크', warehouse: '인천 물류센터', warranty_days: 30}) "
                "CREATE (p)-[:IN_CATEGORY]->(sub)"
            )
            # ... 상속 계층 조회 생략 ...
            rules = resolve_rules(tx, "HT-WC4", include_promo=False)
        finally:
            tx.rollback()
    # ... 결과 출력 생략 ...

# ... demo_promo_override 생략 ...

# 최종 출고 정책, 반품 정책, 상품 지정 정책별 집계
def demo_aggregations(driver: Driver) -> None:
    print("\n[4. 최종 적용 정책별 상품 집계]")

    shipping_groups: dict[str, list[str]] = defaultdict(list)
    for rule in resolve_rules(driver, kind="shipping", include_promo=True):
        label = f"{rule['name']} ({rule['cutoff_hour']}시)"
        shipping_groups[label].append(rule["product_id"])
    # ... return_groups 및 출력 생략 ...

    target_rows = driver.execute_query(
        "MATCH (r:PolicyRule)-[:TARGETS]->(p:Product) "
        "RETURN r.name AS policy, count(p) AS cnt, collect(p.id) AS products "
        "ORDER BY cnt DESC, policy",
        routing_=RoutingControl.READ,
    ).records
```

- **롤백 시뮬레이션**: 미커밋 트랜잭션 안에서는 방금 생성한 임시 노드를 바로 조회할 수 있으므로, 추론 후 `tx.rollback()`으로 DB 반영을 되돌립니다.
- **집계 일관성**: 단순 `APPLIES_TO` 카운트는 덮어쓰인 기본 규칙을 중복 집계하므로 `resolve_rules(..., include_promo=True)` 결과로 상품 수를 셉니다.

---

## 5. 로컬 실행과 검증 결과

### 5.1 컨테이너 기동과 적재 확인

```bash
# 1. 루트에서 환경변수 파일 준비
cp .env.example .env

# 2. Neo4j 컨테이너 기동 및 헬스체크 대기
docker compose -f infra/docker-compose.yml --env-file .env --profile graph up -d --wait neo4j

# 3. 스키마 검증, 위반 차단, Neo4j 적재 및 APOC 메타 확인
cd part-04-ontology
uv run python step-01-neo4j-ontology/build_graph.py
```

로컬 Docker `neo4j:5-community` `5.26.35`와 Python `neo4j` 드라이버 `6.4.1` 환경에서 `build_graph.py`를 실행한 실제 출력입니다.

```text
[1. 온톨로지 위반 차단]
  차단됨: 연결 규칙 위반: (Product)-[:IN_CATEGORY]->(PolicyRule), 허용: (Product)-[:IN_CATEGORY]->(Category)
  차단됨: 허용되지 않은 관계: LIKES

[2. Neo4j 적재 완료] 노드 22개, 관계 29개

[3. APOC 메타 스키마]
  (:Category)-[:SUBCLASS_OF]->(:Category)
  (:PolicyRule)-[:APPLIES_TO]->(:Category)
  (:PolicyRule)-[:OVERRIDES]->(:PolicyRule)
  (:PolicyRule)-[:TARGETS]->(:Product)
  (:Product)-[:IN_CATEGORY]->(:Category)
```

- 적재 직후 `inspect_apoc_schema()`가 `CALL apoc.meta.data()` 읽기 라우팅 조회로 실제 그래프 시그니처를 출력하며, 결과 5종이 `ontology.yaml` 정의와 일치합니다.

### 5.2 추론 시나리오와 정책별 집계

```bash
cd part-04-ontology
uv run python step-01-neo4j-ontology/explore_ontology.py
```

| 시나리오 | 핵심 질의 대상 | 확인 결과 |
| --- | --- | --- |
| 1. 기본 상속 추론 | 전체 4개 상품, `include_promo=False` | `FT-CB12` 신선식품 예외 2건, `HT-65G`·`HT-QB3` 전자기기 밀봉 예외 1건이 상위 규칙을 덮어씀 |
| 2. 신상품 자동 추론 | `웹캠` 하위 `HT-WC4` 임시 등록 후 롤백 | 정책 엣지 없이 전자기기 반품 예외·14시 출고·파손 무료 처리 3건 자동 추론, 롤백 후 DB 상품 4건 유지 |
| 3. 기획전 반품 대조 | 겨울 홈카페 쿠폰 대상 상품 적용 전후 비교 | `MK-200`은 기획전 무료 반품 우대로 교체, `FT-CB12`는 신선식품 반품 불가 예외 유지 |
| 4. 정책별 상품 집계 | 최종 출고·반품 정책 및 상품 지정 규칙 | 최종 출고 2종·기획전 반영 반품 3종·상품 지정 규칙 4종별 상품 수 집계 |

신상품 자동 추론부터 정책별 상품 집계까지 2~4번 구간의 실제 출력이며, 가로 폭을 넘는 세 줄만 줄바꿈했습니다.

```text
[2. 정책 연결 없는 신상품 자동 추론]
  임시 등록: HT-WC4 (한빛 4K 웹캠) | 입점사: 한빛테크 | 출고지: 인천 물류센터 | 보증: 30일
  상속 계층: 웹캠 -> 전자기기 -> 일반상품 -> 전체상품
    - [카테고리: 전체상품] 파손·불량·오배송 무료 처리:
      배송비 무료 교환·환불, 수령 상품 사진 2장과 주문번호로 무료 교환·환불 전담 상담원 이관
    - [카테고리: 전자기기 | 덮어씀: 일반 단순변심 반품] 전자기기 밀봉 개봉 반품 불가:
      밀봉 씰 개봉 시 단순변심 반품 불가, 미개봉만 7일 이내 왕복 6,000원
    - [카테고리: 전체상품] 일반 출고 마감:
      평일 오후 2시 이전 결제 당일 출고, 제주·도서산간 추가 배송비 3,000원
  트랜잭션 롤백 완료 (현재 DB 상품 수: 4건)

[3. 겨울 홈카페 기획전 반품 규칙 덮어쓰기 (적용 전 -> 후)]
  FT-CB12 (프레시테이블 아티산 원두·콜드브루 세트)
    기본 상속: 신선식품 단순변심 반품 불가
    기획전 후: 신선식품 단순변심 반품 불가 (카테고리 예외 유지)
  MK-200 (모노 무선 온도조절 전기포트)
    기본 상속: 일반 단순변심 반품
    기획전 후: 겨울 홈카페 기획전 무료 반품 우대 (기획전 우대로 덮어씀)

[4. 최종 적용 정책별 상품 집계]
  최종 출고 정책별 상품:
    - 일반 출고 마감 (14시): 3건 (HT-65G, HT-QB3, MK-200)
    - 신선식품 콜드체인 출고 (12시): 1건 (FT-CB12)
  기획전 반영 최종 반품 정책별 상품:
    - 전자기기 밀봉 개봉 반품 불가: 2건 (HT-65G, HT-QB3)
    - 겨울 홈카페 기획전 무료 반품 우대: 1건 (MK-200)
    - 신선식품 단순변심 반품 불가: 1건 (FT-CB12)
  상품 지정 프로모션·단체구매 규칙별 대상:
    - 법인 단체 주문 협의: 3건 (HT-65G, HT-QB3, MK-200)
    - 겨울 홈카페 10% 동시구매 쿠폰: 2건 (FT-CB12, MK-200)
    - 데스크셋업 5,000원 패키지 쿠폰: 2건 (HT-65G, HT-QB3)
    - 겨울 홈카페 기획전 무료 반품 우대: 1건 (MK-200)
```

- 신규 상품을 최하위 카테고리 하나에만 연결해도 상위 예외와 기본 규정이 자동 상속되고, 기획전 우대도 `TARGETS`·`OVERRIDES` 분리에 따라 대상별로만 선택 적용됩니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-04-ontology/step-01-neo4j-ontology)
