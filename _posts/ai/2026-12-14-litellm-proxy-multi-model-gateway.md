---
title: "LiteLLM Proxy로 멀티 모델 게이트웨이 구성하기"
excerpt: "LiteLLM Proxy와 Docker로 OpenAI 호환 멀티 모델 게이트웨이를 띄우고, 장애 시 로컬 Ollama 폴백과 Pydantic Structured Output을 구현하는 과정을 정리했습니다."
categories:
  - AI
tags:
  - LLM
  - LiteLLM
  - Ollama
  - LangChain
date: 2026-12-14 14:05:00 +0900
toc: true
toc_sticky: true
toc_label: "목차"
---

![LiteLLM Proxy 게이트웨이 구조: llm_gateway.py가 OpenAI 호환 API로 요청하면 smart 모델 실패 시 로컬 Ollama 모델로 자동 전환됩니다.](/assets/images/posts/ai/litellm-proxy-multi-model-gateway/hero.svg)

여러 LLM 제공사를 함께 쓰면 모델 교체나 장애 대응 때마다 앱 코드를 고쳐야 합니다. 앞단에 LiteLLM Proxy를 두면 OpenAI 호환 API 하나로 클라우드 모델과 로컬 Ollama 모델을 함께 호출하고, 장애 폴백도 설정 파일에서 제어할 수 있습니다. Docker 프록시 구성부터 클라이언트 코드, 실행 결과 확인까지 정리했습니다.

## 1. 왜 LiteLLM Proxy인가

LiteLLM은 OpenAI, Gemini, Anthropic, Ollama 등의 API를 OpenAI 호환 형식으로 통일하는 오픈소스 도구입니다. 사용 방식은 코드에서 직접 불러 쓰는 Python SDK와 별도 HTTP 서버로 띄우는 LiteLLM Proxy 두 가지입니다.

| 구분 | Python SDK | LiteLLM Proxy |
| --- | --- | --- |
| 실행 방식 | 앱 프로세스 내부에서 직접 호출 | 별도 HTTP 게이트웨이 서버로 운영 |
| 모델 교체 · 폴백 | 앱 코드 수정 및 재배포 필요 | 설정 파일 수정으로 중앙 제어 |
| API 키 · 비용 관리 | 서비스마다 환경 변수 분산 관리 | 마스터 키 기반으로 게이트웨이에서 통합 관리 |
| 잘 맞는 상황 | 단일 스크립트, 빠른 프로토타입 | 여러 앱·모델 운영, 폴백·키 관리 분리 |

이번 구성에서는 Proxy 방식을 씁니다. 앱은 프록시 주소와 모델 별칭만 알고, 실제 모델 매핑과 장애 폴백, API 키 관리는 게이트웨이로 분리합니다.

## 2. LiteLLM Proxy 구성

요청은 `llm_gateway.py`에서 로컬 프록시 주소 `http://127.0.0.1:4000/v1`로 들어갑니다. 프록시는 `smart`와 `local` 별칭을 실제 모델로 라우팅하고, `smart` 호출이 실패하면 `local`로 넘깁니다. 전체 구성은 파일 네 개로 완결됩니다.

```text
litellm-gateway/
├── .env                  # 환경변수
├── docker-compose.yml    # 컨테이너 설정
├── litellm_config.yaml   # 라우팅·폴백 설정
└── llm_gateway.py        # 클라이언트 코드
```

### 라우팅과 폴백

```yaml
# litellm_config.yaml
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

- `model_list`: 앱용 별칭 `smart`, `local`을 실제 모델과 연결합니다. 추후 백엔드 모델을 바꿔도 앱 코드는 수정하지 않습니다.
- `os.environ/...`: API 키와 `master_key`를 설정 파일에 직접 적지 않고 컨테이너 환경 변수에서 읽어 들입니다.
- `api_base`: 컨테이너에서 호스트 머신의 Ollama 서버로 접근하기 위한 주소입니다.
- `router_settings.fallbacks`: `smart` 요청이 키 누락이나 외부 API 오류로 실패하면 `local`로 자동 전환합니다.

### 컨테이너 설정

```yaml
# docker-compose.yml
services:
  litellm:
    image: ghcr.io/berriai/litellm:main-stable
    ports:
      - "127.0.0.1:4000:4000"
    volumes:
      - ./litellm_config.yaml:/app/config.yaml:ro
    env_file:
      - .env
    command: ["--config", "/app/config.yaml", "--port", "4000"]
    extra_hosts:
      - "host.docker.internal:host-gateway"
    healthcheck:
      test: ["CMD-SHELL", "python3 -c \"import urllib.request; urllib.request.urlopen('http://127.0.0.1:4000/health/liveliness', timeout=3)\""]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 20s
    deploy:
      resources:
        limits:
          # 초기 로딩 시 약 1GB 사용
          memory: 1536m
```

- `ports`: `127.0.0.1`에만 바인딩해 외부 노출을 막습니다.
- `volumes` · `command`: 설정 파일을 읽기 전용으로 마운트하고 4000 포트로 실행합니다.
- `extra_hosts`: Docker Desktop이 아닌 Linux 환경에서도 컨테이너가 호스트의 Ollama에 접근할 수 있게 합니다.
- `healthcheck`: `/health/liveliness`로 서버 준비 상태를 확인합니다.
- `memory`: LiteLLM Proxy는 초기 로딩 시 약 1GB를 사용하므로 메모리 상한을 `1536m`으로 잡았습니다.

### 환경변수

```bash
# .env
LITELLM_MASTER_KEY=sk-local-dev-key
LITELLM_BASE_URL=http://127.0.0.1:4000/v1
GEMINI_API_KEY=
```

- `LITELLM_MASTER_KEY`: 프록시 인증과 클라이언트 호출에 공통으로 씁니다.
- `LITELLM_BASE_URL`: 클라이언트가 호출할 프록시 주소입니다.
- `GEMINI_API_KEY`: 프록시가 Gemini를 호출할 때 참조하며, 비워 두면 로컬 폴백을 바로 테스트할 수 있습니다.

## 3. 클라이언트 구현

클라이언트 코드 `llm_gateway.py`는 공통 클라이언트 생성, 별칭 호출과 폴백 확인, Structured Output 파싱 세 부분으로 나뉩니다. 아래 세 블록을 한 파일에 순서대로 이어 붙이면 바로 실행할 수 있습니다.

### 클라이언트 생성

```python
# llm_gateway.py
import os

from dotenv import find_dotenv, load_dotenv
from langchain_openai import ChatOpenAI

# 환경설정 로드
load_dotenv(find_dotenv())

BASE_URL = os.getenv("LITELLM_BASE_URL", "http://127.0.0.1:4000/v1")
API_KEY = os.getenv("LITELLM_MASTER_KEY", "sk-local-dev-key")


# LLM 클라이언트 생성
def make_llm(model: str, temperature: float = 0.0) -> ChatOpenAI:
    return ChatOpenAI(
        model=model,
        base_url=BASE_URL,
        api_key=API_KEY,
        temperature=temperature,
    )
```

- `find_dotenv()`: 현재 또는 상위 디렉터리에서 `.env`를 자동으로 찾아 불러옵니다.
- `make_llm`: `ChatOpenAI`의 `base_url`과 `api_key`를 프록시로 연결해 백엔드와 무관하게 동일하게 호출합니다.
- `temperature=0.0`: 일관된 응답을 위한 기본값입니다.

### 모델 호출과 폴백

```python
# llm_gateway.py
# 모델별 호출 및 폴백 확인
def demo_fallback() -> None:
    prompt = "LiteLLM Proxy의 역할을 한 문장으로 설명해줘."
    for alias in ("local", "smart"):
        res = make_llm(alias, temperature=0.2).invoke(prompt)
        served_by = res.response_metadata.get("model_name", "unknown")
        print(f"[{alias} -> {served_by}] {res.content.strip()}")
```

`demo_fallback`은 분기 없이 `"local"`과 `"smart"`를 같은 루프로 호출합니다. 응답 메타데이터의 `model_name`을 함께 출력해 폴백 여부를 바로 확인합니다.

### Structured Output

```python
# llm_gateway.py
from pydantic import BaseModel, Field


# 응답 형식 정의
class ConceptCard(BaseModel):
    term: str = Field(description="기술 용어")
    analogy: str = Field(description="이해하기 쉬운 비유 한 문장")
    key_benefit: str = Field(description="가장 큰 장점 한 문장")
    keywords: list[str] = Field(description="키워드 3개", min_length=3, max_length=3)


# 정해진 형식으로 응답 받기
def demo_structured_output() -> None:
    llm = make_llm("smart", temperature=0.0).with_structured_output(ConceptCard)
    card = llm.invoke("LiteLLM Proxy를 설명하는 카드를 한국어로 작성해줘.")
    print(card.model_dump_json(indent=2))


if __name__ == "__main__":
    demo_fallback()
    demo_structured_output()
```

- `ConceptCard`: `Field(description=...)` 설명과 `min_length=3, max_length=3` 제약을 JSON Schema에 담아 출력 형식을 강제합니다.
- `.with_structured_output(ConceptCard)`: 수동 파싱 없이 검증된 인스턴스를 바로 받으며, 형식 안정성을 위해 `temperature=0.0`을 지정합니다.

`temperature`와 Structured Output의 역할 차이는 이전 글 [LLM 개념 가이드](/ai/llm-concepts-guide/)에서 다뤘습니다.

## 4. 실행

Docker, 로컬 Ollama, Python 3.11 이상과 `uv`가 준비된 상태에서 `litellm-gateway/` 디렉터리 안에 위 네 파일을 만든 뒤 순서대로 실행합니다.

```bash
# 로컬 모델 다운로드
ollama pull qwen2.5:3b

# LiteLLM Proxy 컨테이너 시작 (준비까지 20~30초 소요)
docker compose up -d

# 파이썬 의존성 설치 및 실행
uv init
uv add langchain-openai pydantic python-dotenv
uv run python llm_gateway.py
```

`docker compose up -d` 실행 후 `docker compose ps`로 `litellm` 컨테이너가 `healthy` 상태인지 확인한 뒤 파이썬 스크립트를 실행합니다. 프록시가 제공사별 규격을 변환해 주므로 Gemini나 Ollama 전용 SDK는 설치하지 않아도 됩니다.

**팁:** 처음 실행할 때 `.env`의 `GEMINI_API_KEY`를 비워 두면 별도 장애를 만들지 않아도 `smart` 요청이 `qwen2.5:3b`로 넘어가는 과정을 바로 확인할 수 있습니다.
{: .notice--primary}

## 5. 결과

`GEMINI_API_KEY`를 비워 두고 `llm_gateway.py`를 실행한 출력입니다.

```text
[local -> local] LiteLLM Proxy의 역할은 다양한 LiteLLM 모델을 통합하여 한 번의 요청으로 여러 모델의 결과를 얻을 수 있도록 중계하는 것입니다.
[smart -> ollama/qwen2.5:3b] LiteLLM Proxy의 역할은 다양한 LiteLLM 모델을 통합하여 사용자에게 다양한 텍스트 생성이나 처리 기능을 제공하는 역할을 합니다.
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

- `[local -> local]`: `local` 별칭 요청이 로컬 Ollama 모델로 정상 응답했습니다.
- `[smart -> ollama/qwen2.5:3b]`: `GEMINI_API_KEY` 누락으로 Gemini 호출이 실패하자 폴백 규칙에 따라 `ollama/qwen2.5:3b`가 대신 응답했습니다. 직접 호출할 때는 요청한 별칭이 그대로 남지만, 폴백이 일어나면 실제 처리한 백엔드 모델명이 기록됩니다.
- JSON 응답: `smart`로 보낸 `demo_structured_output()` 역시 폴백을 거쳐 `qwen2.5:3b`가 처리했습니다. 3B 로컬 모델이라 `analogy` 문장은 비유보다는 단순 설명에 가깝지만, `ConceptCard`의 네 필드 구조와 `keywords` 3개 제약은 정확히 지켰습니다.

---

실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-01-basics/step-02-llm-gateway)
