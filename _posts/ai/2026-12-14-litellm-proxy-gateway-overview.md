---
title: "LiteLLM Proxy로 멀티 모델 게이트웨이 구성하기"
excerpt: "실습 코드와 설정을 바탕으로 LiteLLM Proxy의 개념, 아키텍처, 폴백 라우팅, Structured Output, 로컬 실행 흐름까지 핵심만 정리했습니다."
categories:
  - AI
tags:
  - LiteLLM
  - LLM
  - Ollama
  - LangChain
date: 2026-12-14 16:30:00 +0900
last_modified_at: 2026-12-15 15:25:02 +0900
toc: true
toc_sticky: true
toc_label: "목차"
series: llm
---

## 1. LiteLLM과 게이트웨이 개요

### 1.1 왜 LLM 게이트웨이가 필요한가

클라우드 LLM과 로컬 모델을 함께 쓰는 환경에서는 제공사마다 SDK와 인증 방식이 다릅니다. 앞단에 LiteLLM Proxy를 두면 **OpenAI 호환 API 하나로 여러 모델을 통합 호출**할 수 있습니다.

<figure>
  <img src="/assets/images/posts/ai/litellm-proxy-gateway-overview/direct-vs-proxy.svg"
       alt="클라이언트가 Gemini SDK, OpenAI SDK, Ollama HTTP와 키·폴백 코드를 직접 품는 구조와 LiteLLM Proxy 하나로 진입점을 통합한 구조 비교">
</figure>

**제공사 직접 호출의 문제점**

- 제공사마다 SDK와 요청 포맷이 달라 **모델 교체 시 앱 코드를 수정**해야 합니다.
- API 키와 재시도·폴백 로직이 여러 서비스에 흩어집니다.
- 클라우드 모델과 로컬 Ollama 모델을 같은 인터페이스로 다루기 어렵습니다.

**LiteLLM Proxy 도입의 장점**

- 여러 LLM 제공사 API를 **OpenAI 호환 API 하나**로 통일합니다.
- API 키와 폴백 규칙을 **프록시 설정 파일 한 곳**에서 중앙 관리합니다.
- 앱 코드 변경 없이 설정 수정만으로 백엔드 모델을 교체할 수 있습니다.

### 1.2 Python SDK vs LiteLLM Proxy

LiteLLM은 앱 내부에 라이브러리를 넣는 **Python SDK 방식**과 별도 HTTP 서버로 띄우는 **LiteLLM Proxy 방식**을 모두 제공합니다.

| 항목 | Python SDK | LiteLLM Proxy |
| --- | --- | --- |
| 실행 방식 | 앱 프로세스 내부에서 직접 호출 | 별도 HTTP 게이트웨이 서버로 운영 |
| API 키 관리 | 각 앱 환경변수에 제공사 키 분산 | 프록시에 키 집중, 앱은 프록시 키만 보유 |
| 모델 교체 · 폴백 | 코드 수정 후 앱 재배포 필요 | YAML 설정 변경과 프록시 재시작으로 반영 |
| 네트워크 · 운영 | 프로세스 추가 없음, 네트워크 홉 최소 | 컨테이너 운영 필요, 로컬 네트워크 1홉 추가 |
| 적합한 상황 | 단일 실험 스크립트, 빠른 프로토타입 | 여러 앱 공유, 로컬 · 클라우드 혼합 폴백 |

---

## 2. 게이트웨이 아키텍처와 구성 요소

### 2.1 전체 요청 흐름

클라이언트 앱과 두 모델 백엔드 사이에 Docker 기반 LiteLLM Proxy를 배치합니다.

<figure>
  <img src="/assets/images/posts/ai/litellm-proxy-gateway-overview/gateway-architecture.svg"
       alt="ChatOpenAI 클라이언트가 127.0.0.1:4000/v1 OpenAI 호환 API로 smart와 local 별칭을 호출하면 Docker의 LiteLLM Proxy가 인증과 별칭 매핑을 거쳐 gemini-2.5-flash와 호스트 Ollama qwen2.5:3b로 라우팅하고 smart 실패 시 local로 폴백하는 아키텍처">
</figure>

- 클라이언트는 제공사 SDK를 몰라도 `http://127.0.0.1:4000/v1`로 **`smart`와 `local` 별칭**만 호출합니다.
- 프록시가 `master_key` 인증과 `model_list` 매핑을 거쳐 Gemini 또는 호스트 Ollama로 요청을 전달합니다.
- `smart` 호출이 실패하면 라우터가 폴백 규칙에 따라 **`local`로 자동 전환**합니다.

### 2.2 핵심 구성 요소

| 구성 요소 | 설명 |
| --- | --- |
| `model_list` | 논리 별칭과 실제 제공사·모델·인증 정보를 연결합니다. |
| `router_settings` | 주 모델 실패 시 대체 별칭으로 넘기는 폴백 순서와 라우팅 정책을 정의합니다. |
| `general_settings` | 프록시 진입 시 검증할 `master_key` 등 서버 전역 인증 옵션을 설정합니다. |
| `docker-compose.yml` | 루프백 포트 격리, 설정 마운트, 호스트 Ollama 연결, 헬스체크와 메모리 상한을 구성합니다. |
| `llm_gateway.py` | OpenAI 호환 클라이언트로 별칭 호출, 폴백 추적, 구조화 출력을 실습하는 코드입니다. |

### 2.3 실습 파일 구조

```text
ai-engineering-lab/
├── .env                                        # 공통 키 · 엔드포인트 환경변수
├── infra/
│   ├── docker-compose.yml                      # LiteLLM Proxy 컨테이너 정의
│   └── litellm_config.yaml                     # 별칭 매핑 · 폴백 · 마스터 키 설정
└── part-01-basics/
    ├── pyproject.toml                          # 클라이언트 의존성 정의
    └── step-02-llm-gateway/
        └── llm_gateway.py                      # 폴백 · Structured Output 실습 코드
```

---

## 3. 프록시와 컨테이너 설정

### 3.1 모델 매핑과 폴백 설정

```yaml
# infra/litellm_config.yaml
# LiteLLM Proxy 설정
model_list:
  - model_name: "smart"
    litellm_params:
      model: "gemini/gemini-2.5-flash"
      api_key: "os.environ/GEMINI_API_KEY"

  - model_name: "local"
    litellm_params:
      model: "ollama/qwen2.5:3b"
      api_base: "http://host.docker.internal:11434"

# 실패 시 폴백 순서
router_settings:
  fallbacks:
    - "smart": ["local"]

general_settings:
  master_key: "os.environ/LITELLM_MASTER_KEY"
```

**핵심 설정 포인트**

- `model_name`: 모델명 대신 `smart`, `local` 같은 **역할 별칭**을 써서 앱 코드와 구현 모델을 분리합니다.
- `gemini/`, `ollama/`: 모델 앞의 접두사로 LiteLLM이 사용할 제공사 어댑터를 지정합니다.
- `os.environ/...`: 비밀 키를 YAML에 평문으로 두지 않고 컨테이너 환경변수에서 읽어 옵니다.
- `host.docker.internal:11434`: 컨테이너 안의 `127.0.0.1`은 컨테이너 자신을 가리키므로 호스트 Ollama 주소를 명시합니다.
- `router_settings.fallbacks`: `smart`가 키 누락·할당량 초과·장애로 실패하면 **`local`로 자동 전환**합니다.

### 3.2 Docker Compose 런타임 설정

```yaml
# infra/docker-compose.yml
services:
  # LLM 게이트웨이
  litellm:
    image: ghcr.io/berriai/litellm:main-stable
    profiles: ["gateway", "rag", "graph", "agent", "all"]
    ports:
      - "127.0.0.1:4000:4000"
    volumes:
      - ./litellm_config.yaml:/app/config.yaml:ro
    env_file:
      - ../.env
    command: ["--config", "/app/config.yaml", "--port", "4000"]
    extra_hosts:
      - "host.docker.internal:host-gateway"
    healthcheck:
      test: ["CMD-SHELL", "python3 -c \"import urllib.request; urllib.request.urlopen('http://127.0.0.1:4000/health/liveliness', timeout=3)\""]
      # ...
    deploy:
      resources:
        limits:
          # 초기 로딩 시 약 1GB 사용
          memory: 1536m
```

**런타임 설계 포인트**

- `profiles`: `gateway` 프로파일로 묶어 필요한 프록시 컨테이너만 단독 기동합니다.
- `127.0.0.1:4000:4000`: 루프백 인터페이스에만 바인딩해 외부 네트워크 노출을 차단합니다.
- `:ro` 마운트: 컨테이너 내부에서 설정 파일을 덮어쓰지 못하도록 읽기 전용으로 연결합니다.
- `extra_hosts`: Linux Docker 엔진에서도 `host.docker.internal`이 호스트 Ollama로 연결되게 보장합니다.
- `/health/liveliness`: 업스트림 LLM을 호출하지 않고 프로세스 생존만 확인해 헬스체크 과금과 오탐을 피합니다.

### 3.3 환경 변수 구성

루트 디렉터리의 `.env` 파일에 게이트웨이와 로컬 Ollama 연결 값을 설정합니다.

```bash
LITELLM_MASTER_KEY=sk-local-dev-key
LITELLM_BASE_URL=http://127.0.0.1:4000/v1
GEMINI_API_KEY=
OLLAMA_BASE_URL=http://127.0.0.1:11434
```

- `LITELLM_MASTER_KEY`는 프록시 서버 인증과 클라이언트 호출 양쪽에 같은 값을 씁니다.
- **`GEMINI_API_KEY`를 비워 두면** 별도 장애를 만들지 않아도 `smart` → `local` 폴백 동작을 바로 시험할 수 있습니다.

---

## 4. 클라이언트 연동과 핵심 동작

### 4.1 필수 라이브러리 설치

클라이언트 코드 구현에 필요한 Python 패키지는 세 가지입니다.

| 패키지 | 역할 |
| --- | --- |
| `langchain-openai` | OpenAI 호환 클라이언트 `ChatOpenAI` 제공 |
| `pydantic` | `ConceptCard` 스키마 정의와 응답 검증 |
| `python-dotenv` | `.env` 파일의 환경변수 로드 |

```bash
# 새 프로젝트에 필수 라이브러리 설치
uv init
uv add langchain-openai pydantic python-dotenv

# 실습 저장소를 클론한 경우
cd part-01-basics
uv sync
```

### 4.2 OpenAI 호환 클라이언트 생성

```python
# part-01-basics/step-02-llm-gateway/llm_gateway.py
import os

from dotenv import find_dotenv, load_dotenv
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field

# 환경설정 로드
load_dotenv(find_dotenv())

BASE_URL = os.getenv("LITELLM_BASE_URL", "http://127.0.0.1:4000/v1")
API_KEY = os.getenv("LITELLM_MASTER_KEY", "sk-local-dev-key")

# ...

# LLM 클라이언트 생성
def make_llm(model: str, temperature: float = 0.0) -> ChatOpenAI:
    return ChatOpenAI(
        model=model,
        base_url=BASE_URL,
        api_key=API_KEY,
        temperature=temperature,
    )
```

- 백엔드가 Gemini와 로컬 Ollama여도 클라이언트 의존성은 **`langchain-openai` 하나**로 끝납니다.
- `base_url`과 `api_key`만 프록시로 맞추면 LiteLLM Proxy가 OpenAI 포맷을 각 제공사 네이티브 API로 변환합니다.

### 4.3 별칭 호출과 폴백 추적

```python
# 모델별 호출 및 폴백 확인
def demo_fallback() -> None:
    prompt = "LiteLLM Proxy의 역할을 한 문장으로 설명해줘."
    for alias in ("local", "smart"):
        res = make_llm(alias, temperature=0.2).invoke(prompt)
        served_by = res.response_metadata.get("model_name", "unknown")
        print(f"[{alias} -> {served_by}] {res.content.strip()}")
```

- 클라이언트 코드는 분기 없이 `local`과 `smart`를 같은 루프로 호출합니다.
- 폴백이 일어나도 예외 없이 정상 `AIMessage`가 반환되므로 본문만 봐서는 실제 응답 모델을 알기 어렵습니다.
- **`res.response_metadata.get("model_name")`**을 함께 출력하면 요청 별칭과 실제 처리 모델을 대조해 폴백 여부를 추적할 수 있습니다.

### 4.4 프록시 경유 Structured Output

<figure>
  <img src="/assets/images/posts/ai/litellm-proxy-gateway-overview/structured-output-flow.svg"
       alt="ConceptCard 스키마 정의, temperature 0.0 JSON Schema 요청, LiteLLM Proxy 중계와 폴백, Pydantic 타입·길이 검증으로 이어지는 4단계 흐름">
</figure>

```python
# 응답 형식 정의
class ConceptCard(BaseModel):
    term: str = Field(description="기술 용어")
    analogy: str = Field(description="이해하기 쉬운 비유 한 문장")
    key_benefit: str = Field(description="가장 큰 장점 한 문장")
    keywords: list[str] = Field(description="키워드 3개", min_length=3, max_length=3)

# ...

# 정해진 형식으로 응답 받기
def demo_structured_output() -> None:
    llm = make_llm("smart", temperature=0.0).with_structured_output(ConceptCard)
    card = llm.invoke("LiteLLM Proxy를 설명하는 카드를 한국어로 작성해줘.")
    print(card.model_dump_json(indent=2))
```

- `with_structured_output(ConceptCard)`는 Pydantic 스키마를 JSON Schema로 변환해 요청하고 응답을 객체로 역직렬화합니다.
- `temperature=0.0`으로 출력 변동성을 낮추고, `min_length=3`, `max_length=3`으로 `keywords` 개수를 검증 단계에서 강제합니다.
- **폴백 시 주의**: 3B급 소형 로컬 모델로 전환되면 중첩 필드나 배열 길이 제약을 놓칠 수 있으므로 폴백 대상 모델까지 스키마 준수 여부를 확인해야 합니다.

---

## 5. 로컬 실습 실행 흐름

### 5.1 프록시 기동

```bash
# 1. 로컬 폴백용 Ollama 모델 다운로드
ollama pull qwen2.5:3b

# 2. 루트에서 환경변수 파일 준비
cp .env.example .env

# 3. LiteLLM Proxy 컨테이너만 선택 기동
cd infra
docker compose --profile gateway up -d

# 4. 헬스체크 통과(healthy) 확인
docker compose --profile gateway ps
```

- 호스트 머신에서 Ollama가 실행 중이어야 컨테이너가 `host.docker.internal:11434`로 접근할 수 있습니다.
- `litellm` 컨테이너는 초기 로딩에 약 20~30초 걸리며 상태가 `healthy`로 바뀌면 요청을 받을 준비가 끝납니다.

### 5.2 클라이언트 실행

```bash
cd part-01-basics
uv run python step-02-llm-gateway/llm_gateway.py
```

### 5.3 실행 결과

`.env`의 `GEMINI_API_KEY`를 비워 둔 상태에서 `llm_gateway.py`를 실행한 출력입니다.

```text
[local -> local] LiteLLM Proxy의 역할은 다양한 LiteLLM 모델을 통합하여 하나의 API를 통해 편리하게 호출할 수 있도록 하는 역할입니다.
[smart -> ollama/qwen2.5:3b] LiteLLM Proxy의 역할은 다양한 LiteLLM 모델을 통합하여 사용자에게 다양한 텍스트 생성이나 처리 서비스를 제공하는 역할입니다.
{
  "term": "LiteLLM Proxy",
  "analogy": "LiteLLM Proxy는 대형 언어 모델(Large Language Model)의 일부 기능을 소프트웨어 프록시(Software Proxy)를 통해 접근할 수 있게 해주는 도구입니다. 이는 큰 모델의 복잡성과 비용을 줄이고, 사용자에게 필요한 기능만 제공하는 간단한 API를 제공합니다.",
  "key_benefit": "소프트웨어 프록시를 통해 대형 언어 모델의 기능을 쉽게 접근할 수 있습니다.",
  "keywords": [
    "LiteLLM Proxy",
    "대형 언어 모델",
    "소프트웨어 프록시"
  ]
}
```

- `[local -> local]`: `local` 별칭이 호스트 Ollama로 바로 전달되어 정상 응답했습니다.
- `[smart -> ollama/qwen2.5:3b]`: `GEMINI_API_KEY`가 비어 있어 Gemini 호출이 실패하자 폴백 규칙에 따라 **로컬 `qwen2.5:3b`로 자동 전환**되었고, 실제 처리 모델명이 응답 메타데이터에 기록되었습니다.
- JSON 출력: `demo_structured_output()`도 폴백된 `qwen2.5:3b`로 실행되어 **`ConceptCard`의 네 필드와 `keywords` 3개 제약**을 통과한 결과를 반환했습니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-01-basics/step-02-llm-gateway)
