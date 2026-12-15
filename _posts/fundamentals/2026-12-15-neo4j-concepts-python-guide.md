---
title: "Neo4j 개념과 기본 사용법"
excerpt: "속성 그래프 모델과 Cypher 핵심 문법을 정리하고, Python 공식 neo4j 드라이버로 연결, 제약 조건, 생성·조회·수정·삭제를 단계별로 구현합니다."
categories:
  - Fundamentals
tags:
  - Neo4j
  - Graph Database
  - Cypher
  - Python
date: 2026-12-15 15:43:00 +0900
toc: true
toc_sticky: true
toc_label: "목차"
---

## 1. Neo4j 개요와 데이터 모델

### 1.1 RDBMS와 다단계 탐색 비교

관계형 데이터베이스는 행과 열로 정형 데이터를 저장하고, 개체 사이의 연결은 외래 키와 중간 매핑 테이블을 `JOIN`해 계산합니다. 연결이 1~2단계일 때는 무리가 없지만 같은 프로젝트 동료가 쓰는 기술 추천처럼 다단계 관계를 따라가면 자기 조인과 매핑 테이블 조인이 늘어납니다. 쿼리가 복잡해지고 인덱스 탐색 비용도 함께 커집니다.

Neo4j는 개체와 관계를 모두 일급 데이터로 저장하는 **네이티브 그래프 데이터베이스**입니다. 각 노드가 자신에게 연결된 관계의 물리적 위치를 직접 포인터로 보관하는 **인덱스 프리 인접성** 구조 덕분에, 탐색 비용이 전체 데이터 규모보다 관계를 건너는 단계인 **홉 수**에 비례합니다.

<figure>
  <img src="/assets/images/posts/fundamentals/neo4j-concepts-python-guide/rdbms-vs-graph.svg"
       alt="좌측 RDBMS는 persons, project_members 자기 조인, person_skills, skills 테이블을 4번 JOIN해 동료 기술을 찾고, 우측 Neo4j는 김민수 노드에서 WORKED_ON과 USES 관계를 직접 따라가 3홉으로 기술을 탐색하는 비교 도식">
</figure>

| 비교 항목 | RDBMS | Neo4j |
| --- | --- | --- |
| 데이터 모델 | 정규화된 테이블과 외래 키 | 노드, 방향 관계, 키-값 속성의 속성 그래프 |
| 다단계 관계 탐색 | 매핑 테이블과 다중 `JOIN` 연산 필요 | 인접 포인터를 따라 직접 탐색 |
| 스키마 변경 | `ALTER TABLE` 마이그레이션 필요 | 라벨과 속성을 유연하게 추가 가능 |
| 강점 영역 | 금융 원장, 집계 리포트, 고정 스키마 CRUD | 추천, 사기 탐지, 조직·권한 계층, 지식 그래프 |

- 2홉 이상 연결 경로, 최단 경로, 공통 이웃 탐색이 핵심인 서비스에서 **Neo4j의 장점**이 드러납니다.
- 대량 수치 집계나 고정 스키마 원장은 RDBMS에 두고, 관계 탐색이 필요한 도메인만 Neo4j로 분리해 병행하는 구성이 흔합니다.

### 1.2 속성 그래프 4가지 구성 요소

Neo4j는 **속성 그래프** 모델을 따릅니다. 그래프는 노드, 라벨, 관계, 속성 네 가지 요소로 이루어지며, 질의 언어인 Cypher는 이 구조를 ASCII 기호로 그대로 표현합니다.

<figure>
  <img src="/assets/images/posts/fundamentals/neo4j-concepts-python-guide/property-graph-model.svg"
       alt="Person 노드 김민수가 WORKED_ON 관계로 Project 노드 PRJ-SEARCH와 연결되고 USES 관계로 Skill 노드 Python과 연결된 속성 그래프 인스턴스와 노드, 라벨, 관계, 속성 4가지 요소의 Cypher 문법 매핑">
</figure>

- 노드 하나에 `:Person:Mentor`처럼 **여러 라벨을 동시에** 붙여 역할을 겹쳐 표현할 수 있습니다.
- 모든 관계는 출발 노드, 도착 노드, 단 하나의 **대문자 스네이크 케이스 타입**을 가집니다.
- `[:WORKED_ON {role: "백엔드"}]`나 `[:USES {level: "intermediate"}]`처럼 **관계 속성**에 맥락을 담으면 불필요한 중간 노드를 줄일 수 있습니다.
- 속성 값에는 문자열, 숫자, 불리언, 날짜 같은 원시 타입과 그 배열만 저장하며 중첩 맵은 별도 노드로 분리합니다.

---

## 2. Cypher 핵심 문법과 스키마

### 2.1 주요 질의 절 요약

Cypher는 테이블 조인 대신 그래프 모양을 패턴으로 적는 선언형 질의 언어입니다.

| 절 | 역할 | 실무 주의 포인트 |
| --- | --- | --- |
| `MATCH` | 지정한 패턴과 일치하는 그래프 탐색 | 시작 라벨·조건 누락 시 전체 스캔 발생 |
| `WHERE` | 매칭된 노드·관계에 필터 조건 적용 | 비교 연산 외에 패턴 존재 여부도 조건으로 사용 |
| `RETURN` | 최종 반환할 노드·관계·속성 지정 | 집계 함수와 함께 쓰면 비집계 열 기준 자동 그룹화 |
| `CREATE` | 새 노드·관계를 무조건 생성 | 같은 키로 반복 실행하면 중복 노드 발생 |
| `MERGE` | 패턴이 있으면 재사용, 없으면 생성 | 고유 제약 조건과 함께 써야 중복을 안전하게 차단 |
| `SET` | 노드·관계의 속성 추가 또는 갱신 | `ON CREATE SET`·`ON MATCH SET`으로 분기 가능 |
| `DETACH DELETE` | 노드와 연결된 모든 관계를 함께 삭제 | 관계가 남은 노드에 `DELETE`만 쓰면 오류 발생 |

`MATCH`, `WHERE`, `RETURN`을 조합해 그래프를 탐색하는 개념 이해용 예시입니다.

```cypher
// 프로젝트에 참여한 구성원 중 백엔드 팀만 이름순 조회
MATCH (p:Person)-[:WORKED_ON]-(pr:Project {code: "PRJ-SEARCH"})
WHERE p.team = "백엔드"
RETURN p.name AS name, pr.title AS project
ORDER BY name
```

- `-[:WORKED_ON]-`처럼 화살표를 생략하면 관계 방향과 무관하게 연결된 노드를 모두 매칭합니다.
- `WHERE` 절에서는 일반 값 비교뿐 아니라 `NOT (p)-[:USES]->(:Skill {name: "Neo4j"})` 같은 그래프 패턴 부정도 바로 검사할 수 있습니다.

### 2.2 MERGE 멱등 적재 패턴

반복 실행해도 중복 노드가 생기지 않게 하려면 `CREATE` 대신 `MERGE`로 생성과 갱신 시점을 나눕니다.

```cypher
// 최초 생성 시 이름과 팀을 넣고, 이미 존재하면 팀만 갱신
MERGE (p:Person {email: "minsu@example.com"})
ON CREATE SET p.name = "김민수", p.team = "백엔드"
ON MATCH SET p.team = "백엔드"
RETURN p
```

관계까지 `MERGE`할 때는 전체 패턴을 한 번에 묶지 말고 양 끝 노드를 먼저 확정한 뒤 관계만 연결합니다.

```cypher
// 피해야 할 패턴: 두 노드가 이미 있어도 관계가 없으면 양쪽 노드를 새로 생성하려 함
MERGE (p:Person {email: "minsu@example.com"})
      -[:WORKED_ON]->(pr:Project {code: "PRJ-SEARCH"})

// 권장 패턴: 양 끝 노드를 먼저 찾은 뒤 관계만 MERGE로 연결
MATCH (p:Person {email: "minsu@example.com"}), (pr:Project {code: "PRJ-SEARCH"})
MERGE (p)-[r:WORKED_ON]->(pr)
SET r.role = "백엔드"
```

- 전체 패턴 `MERGE`는 연결이 존재하지 않을 때 기존 노드를 재사용하지 않고 **중복 노드를 만듭니다**.
- 노드 `MERGE`와 관계 `MERGE`를 두 단계로 나누면 고유 제약 조건과 맞물려 멱등성이 안정적으로 유지됩니다.

### 2.3 고유 제약과 자동 인덱스

Neo4j는 스키마를 미리 선언하지 않아도 데이터를 넣을 수 있지만, 운영 코드에서는 **식별자 속성에 `UNIQUE` 제약 조건**을 먼저 거는 편이 안전합니다.

```cypher
// Neo4j 5.x 표준 고유 제약 조건 문법
CREATE CONSTRAINT person_email_unique IF NOT EXISTS
FOR (p:Person) REQUIRE p.email IS UNIQUE
```

- `UNIQUE` 제약을 걸면 같은 라벨 안에서 `email` 중복 생성을 **데이터베이스 엔진이 직접 차단**합니다.
- 제약 생성 시 해당 라벨과 속성의 **Range 인덱스**가 자동으로 함께 만들어져 `MATCH`·`MERGE` 탐색 속도가 빨라집니다.
- `IF NOT EXISTS`를 붙이면 초기화 스크립트를 여러 번 실행해도 이미 있는 제약 때문에 실패하지 않습니다.

---

## 3. 실습 환경과 예제 도메인

### 3.1 로컬 Neo4j 컨테이너 기동

실습 디렉터리에 컨테이너 설정과 Python 스크립트 두 파일을 두고 진행합니다.

```text
neo4j-basics/
├── docker-compose.yml    # Neo4j 5 커뮤니티 컨테이너 설정
└── neo4j_basics.py       # Python CRUD 예제 스크립트
```

로컬 Neo4j 서버는 `docker-compose.yml`에 `neo4j:5-community` 서비스를 정의해 띄웁니다. Browser 포트 `7474`와 Bolt 포트 `7687`을 루프백에만 바인딩하고, 헬스체크와 데이터 볼륨을 함께 구성합니다.

```yaml
# docker-compose.yml
services:
  neo4j:
    image: neo4j:5-community
    ports:
      - "127.0.0.1:7474:7474"   # Neo4j Browser
      - "127.0.0.1:7687:7687"   # Bolt
    environment:
      NEO4J_AUTH: neo4j/neo4j_password
      NEO4J_server_memory_heap_initial__size: "256m"
      NEO4J_server_memory_heap_max__size: "512m"
      NEO4J_server_memory_pagecache_size: "256m"
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://127.0.0.1:7474 || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 20s
    volumes:
      - neo4j_data:/data

volumes:
  neo4j_data:
```

- `127.0.0.1`·`7474`·`7687`: 루프백에만 바인딩해 외부 접근을 막으며, `7474`는 `http://127.0.0.1:7474` Neo4j Browser용 HTTP 포트, `7687`은 Python 드라이버용 Bolt 포트입니다.
- `NEO4J_AUTH`·메모리 옵션: 최초 기동 시 `계정/비밀번호` 인증을 초기화하고 JVM 힙 최대 `512m`, 페이지 캐시 `256m`으로 로컬 메모리 점유를 제한합니다.
- `healthcheck`·`neo4j_data`: HTTP 응답으로 준비 완료 여부를 판별하고, 명명된 볼륨에 `/data`를 마운트해 컨테이너를 재시작해도 그래프를 유지합니다.

`--wait` 옵션을 붙여 실행하면 헬스체크가 `healthy`로 바뀔 때까지 기다린 뒤 프롬프트로 돌아옵니다.

```bash
# 컨테이너 기동 후 healthy 상태까지 대기
docker compose up -d --wait
docker compose ps
```

### 3.2 개발팀 협업 그래프 구조

Python 예제에서는 개발자, 프로젝트, 기술 스택 사이의 협업 관계를 작은 그래프로 구성합니다.

| 구분 | 이름 | 고유 키 · 주요 속성 |
| --- | --- | --- |
| 노드 라벨 | `Person` | `email` 고유 키, `name`, `team` |
| 노드 라벨 | `Project` | `code` 고유 키, `title` |
| 노드 라벨 | `Skill` | `name` 고유 키 |
| 관계 타입 | `WORKED_ON` | `(:Person)-[:WORKED_ON {role}]->(:Project)` |
| 관계 타입 | `USES` | `(:Person)-[:USES {level}]->(:Skill)` |
| 관계 타입 | `REQUIRES` | `(:Project)-[:REQUIRES]->(:Skill)` |

- 구성원 3명, 프로젝트 2개, 기술 5개로 **총 10개 노드와 17개 관계**를 적재합니다.
- `PRJ-SEARCH` 프로젝트에 세 사람이 함께 참여하므로, 김민수 기준으로 동료 이지연·박도현이 사용하지만 본인은 아직 등록하지 않은 기술을 3홉 탐색으로 추천할 수 있습니다.

---

## 4. Python 연동과 초기 설정

### 4.1 필수 라이브러리 설치

Python에서 Bolt 프로토콜로 Neo4j에 접속할 때는 공식 `neo4j` 패키지를 씁니다.

| 패키지 | 역할 |
| --- | --- |
| `neo4j` | Bolt 연결 풀 관리, `execute_query` 단건 실행, 읽기·쓰기 트랜잭션 제어 |

```bash
# uv 환경
uv init --python 3.11
uv add neo4j

# pip 환경
pip install neo4j
```

### 4.2 드라이버 연결과 제약 생성

`Driver` 객체는 내부 연결 풀을 관리하므로 애플리케이션당 하나만 만들어 재사용합니다. 접속 직후 `verify_connectivity()`로 인증과 네트워크 상태를 확인하고, 실패 시 열린 연결을 즉시 닫도록 감쌉니다.

```python
# neo4j_basics.py
import os

from neo4j import Driver, GraphDatabase, RoutingControl

NEO4J_URI = os.getenv("NEO4J_URI", "bolt://127.0.0.1:7687")
NEO4J_USERNAME = os.getenv("NEO4J_USERNAME", "neo4j")
NEO4J_PASSWORD = os.getenv("NEO4J_PASSWORD", "neo4j_password")


# 드라이버 생성 및 초기 접속 확인
def create_driver() -> Driver:
    driver = GraphDatabase.driver(
        NEO4J_URI, auth=(NEO4J_USERNAME, NEO4J_PASSWORD)
    )
    try:
        driver.verify_connectivity()
    except Exception:
        driver.close()
        raise
    return driver
```

- `bolt://`·`neo4j://`: 단일 인스턴스 로컬 개발에서는 `bolt://127.0.0.1:7687`을 쓰고, 클러스터나 Neo4j Aura에서 읽기·쓰기 라우팅이 필요하면 `neo4j://`나 `neo4j+s://`를 사용합니다.

연결을 확인한 뒤 세 라벨의 고유 키에 `UNIQUE` 제약 조건을 먼저 생성합니다.

```python
# 고유 키 제약 조건과 Range 인덱스 생성
def setup_constraints(driver: Driver) -> None:
    constraints = [
        (
            "CREATE CONSTRAINT person_email_unique IF NOT EXISTS "
            "FOR (p:Person) REQUIRE p.email IS UNIQUE"
        ),
        (
            "CREATE CONSTRAINT project_code_unique IF NOT EXISTS "
            "FOR (pr:Project) REQUIRE pr.code IS UNIQUE"
        ),
        (
            "CREATE CONSTRAINT skill_name_unique IF NOT EXISTS "
            "FOR (s:Skill) REQUIRE s.name IS UNIQUE"
        ),
    ]
    for query in constraints:
        driver.execute_query(query)
```

- `CREATE CONSTRAINT`는 스키마 트랜잭션에서만 실행되므로 **데이터 적재 함수 전에** 먼저 완료해야 합니다.
- `execute_query()`·`execute_write()`: 단건 쿼리는 `driver.execute_query()`로 바로 실행하고, 여러 쿼리를 원자적으로 묶을 때만 `session.execute_write()`나 `session.execute_read()`를 씁니다.

### 4.3 시드 데이터 상수 정의

예제 그래프에 적재할 노드 데이터와 관계 데이터를 구분해 상수로 선언합니다.

**노드 시드 데이터**

```python
PEOPLE = [
    {"email": "minsu@example.com", "name": "김민수", "team": "백엔드"},
    {"email": "jiyeon@example.com", "name": "이지연", "team": "데이터"},
    {"email": "dohyun@example.com", "name": "박도현", "team": "플랫폼"},
]

PROJECTS = [
    {"code": "PRJ-SEARCH", "title": "지식 검색 플랫폼"},
    {"code": "PRJ-BILLING", "title": "정산 파이프라인"},
]

SKILLS = ["Python", "Neo4j", "Cypher", "FastAPI", "PostgreSQL"]
```

**관계 시드 데이터**

```python
MEMBERSHIPS = [
    {"email": "minsu@example.com", "code": "PRJ-SEARCH", "role": "백엔드"},
    {"email": "jiyeon@example.com", "code": "PRJ-SEARCH", "role": "데이터"},
    {"email": "dohyun@example.com", "code": "PRJ-SEARCH", "role": "인프라"},
    {"email": "minsu@example.com", "code": "PRJ-BILLING", "role": "리드"},
]

USER_SKILLS = [
    {"email": "minsu@example.com", "skill": "Python", "level": "intermediate"},
    {"email": "minsu@example.com", "skill": "PostgreSQL", "level": "advanced"},
    {"email": "jiyeon@example.com", "skill": "Python", "level": "advanced"},
    {"email": "jiyeon@example.com", "skill": "Neo4j", "level": "advanced"},
    {"email": "jiyeon@example.com", "skill": "Cypher", "level": "advanced"},
    {"email": "dohyun@example.com", "skill": "Python", "level": "intermediate"},
    {"email": "dohyun@example.com", "skill": "Neo4j", "level": "intermediate"},
    {"email": "dohyun@example.com", "skill": "FastAPI", "level": "advanced"},
]

PROJECT_SKILLS = [
    {"code": "PRJ-SEARCH", "skill": "Python"},
    {"code": "PRJ-SEARCH", "skill": "Neo4j"},
    {"code": "PRJ-SEARCH", "skill": "FastAPI"},
    {"code": "PRJ-BILLING", "skill": "Python"},
    {"code": "PRJ-BILLING", "skill": "PostgreSQL"},
]
```

- 각 딕셔너리의 키 이름은 Cypher 쿼리에서 `$email`, `$code`, `$skill`, `$role`, `$level` 파라미터와 1:1로 매핑됩니다.

---

## 5. 기본 CRUD 연산 구현

### 5.1 Create: 노드와 관계 적재

여러 `MERGE` 문을 한 번에 반영할 때는 노드를 먼저 확정하고, 이어서 관계만 연결한 뒤 두 단계를 단일 쓰기 트랜잭션으로 묶습니다.

**1단계: 노드 적재**

```python
# 1단계: 세 라벨의 노드를 먼저 MERGE로 확정
def _merge_nodes(tx) -> int:
    created = 0
    for person in PEOPLE:
        # 최초 생성 시 이름·팀 기록, 재실행 시 팀만 갱신
        res = tx.run(
            "MERGE (p:Person {email: $email}) "
            "ON CREATE SET p.name = $name, p.team = $team "
            "ON MATCH SET p.team = $team",
            person,
        )
        created += res.consume().counters.nodes_created

    for project in PROJECTS:
        res = tx.run(
            "MERGE (pr:Project {code: $code}) SET pr.title = $title",
            project,
        )
        created += res.consume().counters.nodes_created

    for skill in SKILLS:
        res = tx.run("MERGE (s:Skill {name: $name})", {"name": skill})
        created += res.consume().counters.nodes_created

    return created
```

**2단계: 관계 연결**

```python
# 2단계: 확정된 노드 사이를 관계로만 MERGE 연결
def _merge_relationships(tx) -> int:
    created = 0
    for item in MEMBERSHIPS:
        res = tx.run(
            "MATCH (p:Person {email: $email}), (pr:Project {code: $code}) "
            "MERGE (p)-[r:WORKED_ON]->(pr) SET r.role = $role",
            item,
        )
        created += res.consume().counters.relationships_created

    for item in USER_SKILLS:
        res = tx.run(
            "MATCH (p:Person {email: $email}), (s:Skill {name: $skill}) "
            "MERGE (p)-[r:USES]->(s) SET r.level = $level",
            item,
        )
        created += res.consume().counters.relationships_created

    for item in PROJECT_SKILLS:
        res = tx.run(
            "MATCH (pr:Project {code: $code}), (s:Skill {name: $skill}) "
            "MERGE (pr)-[r:REQUIRES]->(s)",
            item,
        )
        created += res.consume().counters.relationships_created

    return created
```

노드 적재와 관계 연결 두 단계를 `session.execute_write()`로 감싸 단일 쓰기 트랜잭션으로 실행합니다.

```python
# 노드·관계 적재를 단일 쓰기 트랜잭션으로 실행
def seed_graph(driver: Driver) -> tuple[int, int]:
    def write_all(tx) -> tuple[int, int]:
        return _merge_nodes(tx), _merge_relationships(tx)

    with driver.session() as session:
        return session.execute_write(write_all)
```

- `session.execute_write()`: 중간에 오류가 나면 전체를 롤백하고, 일시적인 락 충돌이나 네트워크 끊김이 생기면 트랜잭션 함수를 자동으로 재시도합니다.
- `$email`·`$role` 파라미터: 값을 자리표시자로 바인딩해 Cypher 주입을 막고 서버가 쿼리 실행 계획을 재사용하게 합니다.
- `res.consume().counters`: `tx.run()`은 결과를 지연 스트림으로 돌려주므로 `.consume()`으로 스트림을 소비한 뒤 실제 생성된 노드·관계 건수를 집계합니다.

### 5.2 Read: 1홉 조회와 3홉 탐색

단건 읽기는 `driver.execute_query()`에 `routing_=RoutingControl.READ`를 넘겨 실행합니다.

**1홉 조회: 프로젝트 참여자**

```python
# 특정 프로젝트 참여자와 역할 1홉 조회
def get_project_members(driver: Driver, code: str) -> list[dict]:
    records, _, _ = driver.execute_query(
        """
        MATCH (p:Person)-[r:WORKED_ON]->(pr:Project {code: $code})
        RETURN p.name AS name, p.team AS team, r.role AS role
        ORDER BY p.name
        """,
        code=code,
        routing_=RoutingControl.READ,
    )
    return [record.data() for record in records]
```

- `execute_query()`는 `(records, summary, keys)` 세 값을 반환하며, 각 레코드에 `record.data()`를 호출하면 `RETURN` 별칭이 키인 딕셔너리 목록을 얻습니다.
- `RoutingControl.READ`를 지정하면 클러스터 환경에서 읽기 전용 노드로 라우팅됩니다.

**3홉 탐색: 협업 동료 기반 기술 추천**

```python
# 협업 동료가 쓰지만 본인은 미보유한 기술 3홉 추천
def recommend_skills(driver: Driver, email: str) -> list[dict]:
    records, _, _ = driver.execute_query(
        """
        MATCH (me:Person {email: $email})-[:WORKED_ON]->(:Project)
              <-[:WORKED_ON]-(peer:Person)-[:USES]->(s:Skill)
        WHERE peer <> me AND NOT (me)-[:USES]->(s)
        RETURN s.name AS skill,
               count(DISTINCT peer) AS peer_count,
               collect(DISTINCT peer.name) AS peers
        ORDER BY peer_count DESC, skill ASC
        """,
        email=email,
        routing_=RoutingControl.READ,
    )
    return [record.data() for record in records]
```

- `(:Project)`처럼 변수를 생략한 익명 노드를 경유해 같은 프로젝트의 동료 `peer`와 그 기술 `s`까지 세 관계를 한 번에 이어 씁니다.
- `peer <> me`와 `NOT (me)-[:USES]->(s)`로 자기 자신과 이미 보유한 기술을 추천 대상에서 제외합니다.
- Cypher는 `GROUP BY` 없이 `RETURN`의 비집계 열 `s.name` 기준으로 자동 집계하며, `DISTINCT`로 여러 프로젝트에 겹친 동료의 중복 계산을 막습니다.

### 5.3 Update: 기존 관계 속성 갱신

이미 존재하는 노드나 관계의 속성만 바꿀 때는 `MATCH`로 대상을 찾은 뒤 `SET`으로 특정 필드를 갱신합니다.

```python
# 기존 관계의 숙련도 속성 갱신
def update_skill_level(
    driver: Driver, email: str, skill: str, level: str
) -> dict | None:
    records, _, _ = driver.execute_query(
        """
        MATCH (p:Person {email: $email})-[r:USES]->(s:Skill {name: $skill})
        SET r.level = $level
        RETURN p.name AS name, s.name AS skill, r.level AS level
        """,
        email=email,
        skill=skill,
        level=level,
    )
    return records[0].data() if records else None
```

- `SET r.level = $level`은 해당 속성만 부분 수정합니다. `SET r = $map`처럼 맵 전체를 대입하면 기존 다른 속성이 지워지므로 주의합니다.
- `MERGE`와 달리 `MATCH ... SET`은 조건에 맞는 패턴이 없으면 새 데이터를 만들지 않고 빈 결과를 반환하므로 `records` 존재 여부를 확인합니다.
- `execute_query()`는 `routing_`을 생략하면 기본값으로 `RoutingControl.WRITE`를 적용합니다.

### 5.4 Delete: 관계 포함 노드 삭제

다른 노드와 관계로 이어진 노드를 삭제할 때는 연결된 관계까지 함께 제거하는 `DETACH DELETE`를 씁니다. 기존 시드 데이터를 유지하려고 임시 노드를 연결한 뒤 곧바로 삭제합니다.

```python
# 기존 시드 보존을 위해 임시 노드 생성 후 관계 포함 삭제
def demo_detach_delete(driver: Driver) -> tuple[int, int]:
    driver.execute_query(
        """
        MATCH (pr:Project {code: $code})
        MERGE (p:Person {email: $email})
        SET p.name = $name, p.team = $team
        MERGE (p)-[r:WORKED_ON]->(pr)
        SET r.role = $role
        """,
        code="PRJ-SEARCH",
        email="guest@example.com",
        name="임시참여자",
        team="외부",
        role="자문",
    )
    _, summary, _ = driver.execute_query(
        "MATCH (p:Person {email: $email}) DETACH DELETE p",
        email="guest@example.com",
    )
    return (
        summary.counters.nodes_deleted,
        summary.counters.relationships_deleted,
    )
```

- 관계만 끊고 양 끝 노드를 남기고 싶을 때는 `MATCH ()-[r:WORKED_ON]->() DELETE r`처럼 관계 변수만 지웁니다.
- 삭제 쿼리는 `RETURN` 절이 없어 `records`가 비어 있으므로, 두 번째 반환값인 `summary.counters`에서 `nodes_deleted`와 `relationships_deleted`를 읽습니다.

---

## 6. 전체 동작과 결과 확인

### 6.1 진입점 함수 구성

연결 확인부터 제약 설정, 생성·조회·수정·삭제까지 순서대로 실행하는 `main()` 진입점을 파일 끝에 추가합니다.

```python
# 초기 설정부터 CRUD 전 과정을 순서대로 실행
def main() -> None:
    with create_driver() as driver:
        setup_constraints(driver)

        nodes_1, rels_1 = seed_graph(driver)
        nodes_2, rels_2 = seed_graph(driver)
        print(f"[1. 초기 적재] 생성 노드 {nodes_1}개, 생성 관계 {rels_1}개")
        print(f"[2. 멱등 재실행] 생성 노드 {nodes_2}개, 생성 관계 {rels_2}개")

        print("\n[3. PRJ-SEARCH 참여자 조회]")
        for row in get_project_members(driver, "PRJ-SEARCH"):
            print(f"  - {row['name']} ({row['team']}) : {row['role']}")

        print("\n[4. 김민수 기준 3홉 기술 추천]")
        for row in recommend_skills(driver, "minsu@example.com"):
            peers = ", ".join(sorted(row["peers"]))
            print(f"  - {row['skill']}: 동료 {row['peer_count']}명 ({peers})")

        updated = update_skill_level(
            driver, "minsu@example.com", "Python", "advanced"
        )
        if updated:
            print(
                f"\n[5. 숙련도 수정] {updated['name']} - "
                f"{updated['skill']}: {updated['level']}"
            )

        del_nodes, del_rels = demo_detach_delete(driver)
        print(
            f"\n[6. DETACH DELETE] 삭제 노드 {del_nodes}개, "
            f"삭제 관계 {del_rels}개"
        )


if __name__ == "__main__":
    main()
```

### 6.2 스크립트 실행과 출력 해석

`docker compose ps`에서 상태가 `healthy`로 확인되면 예제 스크립트를 실행합니다.

```bash
uv run python neo4j_basics.py
```

로컬 Docker Compose의 `neo4j:5-community` `5.26.35`, Python `3.11.15`, `neo4j` 드라이버 `6.4.1` 환경에서 `neo4j_basics.py`를 실행한 실제 출력입니다.

```text
[1. 초기 적재] 생성 노드 10개, 생성 관계 17개
[2. 멱등 재실행] 생성 노드 0개, 생성 관계 0개

[3. PRJ-SEARCH 참여자 조회]
  - 김민수 (백엔드) : 백엔드
  - 박도현 (플랫폼) : 인프라
  - 이지연 (데이터) : 데이터

[4. 김민수 기준 3홉 기술 추천]
  - Neo4j: 동료 2명 (박도현, 이지연)
  - Cypher: 동료 1명 (이지연)
  - FastAPI: 동료 1명 (박도현)

[5. 숙련도 수정] 김민수 - Python: advanced

[6. DETACH DELETE] 삭제 노드 1개, 삭제 관계 1개
```

- `seed_graph()` 첫 실행에서 노드 10개·관계 17개가 생성됐고, 두 번째 실행은 0건에 머물러 **`MERGE` 멱등성**이 확인됐습니다.
- `PRJ-SEARCH` 참여자 3명이 역할과 함께 조회됐고, 3홉 추천에서는 동료 두 명이 공통으로 쓰는 **`Neo4j`가 최상위**에 오르며 김민수가 이미 가진 `Python`은 빠졌습니다.
- 김민수의 `Python` 숙련도가 `advanced`로 갱신됐습니다.
- `guest@example.com` 임시 노드와 `WORKED_ON` 관계 1건이 **`DETACH DELETE` 한 번에** 함께 제거됐습니다.

결과와 Neo4j Browser 확인을 마치면 컨테이너와 실습 볼륨을 함께 정리합니다.

```bash
docker compose down -v
```
