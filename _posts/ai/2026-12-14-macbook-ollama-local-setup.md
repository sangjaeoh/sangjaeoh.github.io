---
title: "MacOS 에서 Ollama 설치하고 실행하기"
excerpt: "macOS에서 Ollama 공식 설치 스크립트와 앱으로 로컬 실행 환경을 구성하고, qwen2.5:3b 모델 실행과 로컬 API 호출까지 확인하는 방법을 정리했습니다."
categories:
  - AI
tags:
  - AI
  - Ollama
  - LLM
  - macOS
date: 2026-12-14 15:40:00 +0900
toc: true
toc_sticky: true
toc_label: "목차"
---

MacBook 로컬 환경에서 외부 API 키 없이 오픈소스 LLM을 실행할 때 Ollama를 자주 씁니다. Ollama 공식 문서 기준으로 macOS에 설치하고, 경량 모델 `qwen2.5:3b`를 내려받아 터미널 대화와 로컬 API 호출까지 확인하는 절차를 정리했습니다.

## 1. 지원 환경

Ollama 공식 macOS 문서 기준 요구 사항입니다.

- macOS Sonoma 14 이상
- Apple Silicon M 시리즈는 CPU와 GPU 가속을 모두 지원하며, Intel Mac은 CPU만 지원합니다.
- 모델 파일 크기가 수 GB 이상이므로 디스크 여유 공간이 필요합니다. 이 글에서 사용할 `qwen2.5:3b`는 약 1.9 GB입니다.

## 2. Ollama 설치

Ollama 공식 다운로드 페이지에서는 터미널 스크립트 설치를 기본으로 안내합니다. 앱 설치 파일로 직접 설치하는 방식도 함께 제공합니다.

### 터미널 스크립트 설치

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

스크립트는 macOS용 `Ollama.app`을 `/Applications`에 설치하고 `/usr/local/bin/ollama` 심볼릭 링크를 만든 뒤 Ollama를 백그라운드로 자동 시작합니다. 심볼릭 링크를 만드는 과정에서 관리자 비밀번호를 물을 수 있습니다.

### 수동 설치

스크립트 대신 직접 설치하려면 [Ollama 공식 다운로드 페이지](https://ollama.com/download/mac)에서 `Ollama.dmg`를 내려받아 마운트한 뒤 `Ollama.app`을 `Applications` 폴더로 옮깁니다. 앱을 처음 실행하면 `/usr/local/bin/ollama` 경로에 CLI 링크를 만들 권한을 요청합니다.

### 설치 확인

```bash
ollama --version
```

버전 번호가 출력되면 CLI 등록이 완료된 상태입니다.

## 3. 모델 다운로드와 실행

터미널에서 `ollama run`을 실행하면 로컬에 없는 모델은 자동으로 내려받고 바로 대화 프롬프트를 엽니다.

```bash
ollama run qwen2.5:3b
```

프롬프트 `>>>`가 나타나면 질문을 입력해 응답을 확인할 수 있습니다. 대화를 종료할 때는 `/bye`를 입력합니다.

대화 창을 열지 않고 모델 파일만 미리 내려받으려면 `ollama pull`을 씁니다.

```bash
ollama pull qwen2.5:3b
```

**참고:** `ollama ps`를 실행하면 메모리에 올라간 모델과 프로세서 점유 비율이 나옵니다. Apple Silicon Mac에서는 `PROCESSOR` 열의 `100% GPU` 같은 표시로 GPU 가속 여부를 바로 알 수 있습니다.
{: .notice--info}

## 4. 로컬 API 서버 확인

macOS에서는 Ollama 앱이 메뉴 막대에서 백그라운드 서버를 함께 실행합니다. 기본 주소는 `http://localhost:11434`입니다. 앱 없이 터미널에서 서버만 직접 띄워야 할 때는 `ollama serve`를 실행합니다.

로컬 서버가 응답하는지 Ollama 채팅 API로 확인합니다.

```bash
curl http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:3b",
    "messages": [
      {
        "role": "user",
        "content": "한 문장으로 인사해 주세요."
      }
    ],
    "stream": false
  }'
```

`stream: false`를 지정하면 토큰 단위로 나누지 않고 완성된 JSON 응답을 한 번에 받습니다. 모델 답변은 응답 본문의 `message.content`에 담깁니다.

OpenAI 호환 클라이언트를 연결할 때는 `/v1/chat/completions` 엔드포인트를 호출합니다.

```bash
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:3b",
    "messages": [
      {
        "role": "user",
        "content": "한 문장으로 인사해 주세요."
      }
    ]
  }'
```

로컬 요청은 API 키 없이 동작하며, 답변은 `choices[0].message.content`에서 읽습니다.

## 5. 자주 쓰는 명령어와 파일 경로

로컬 모델을 관리할 때 자주 쓰는 명령어입니다.

| 명령어 | 역할 |
| --- | --- |
| `ollama ls` | 로컬에 설치된 모델 목록 조회 |
| `ollama ps` | 현재 메모리에 로드된 모델 상태 확인 |
| `ollama stop qwen2.5:3b` | 실행 중인 모델을 메모리에서 내림 |
| `ollama rm qwen2.5:3b` | 로컬 모델 파일 삭제 |
| `ollama serve` | 로컬 API 서버 수동 실행 |

macOS에서 Ollama가 사용하는 주요 경로입니다.

- `~/.ollama`: 내려받은 모델 파일과 설정 저장 위치
- `~/.ollama/logs/app.log`: 데스크톱 앱 로그
- `~/.ollama/logs/server.log`: 로컬 API 서버 로그

**주의:** macOS 앱으로 실행 중인 Ollama에 `OLLAMA_HOST` 같은 환경 변수를 적용하려면 셸의 `export` 대신 `launchctl setenv`로 설정한 뒤 앱을 재시작해야 합니다.
{: .notice--warning}

---

**참고문서**

- [Ollama macOS 가이드](https://docs.ollama.com/macos)
- [Ollama Quickstart](https://docs.ollama.com/quickstart)
