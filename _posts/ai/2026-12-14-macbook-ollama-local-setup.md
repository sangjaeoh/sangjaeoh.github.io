---
title: "macOS에서 Ollama 설치하고 실행하기"
excerpt: "macOS에서 Ollama 설치와 qwen2.5:3b 모델 준비, 로컬 REST API와 OpenAI 호환 API 호출 확인까지 핵심만 정리했습니다."
categories:
  - AI
tags:
  - Ollama
  - LLM
  - macOS
date: 2026-12-14 15:40:00 +0900
last_modified_at: 2026-12-15 14:32:06 +0900
toc: true
toc_sticky: true
toc_label: "목차"
---

## 1. Ollama 개요와 로컬 호출 구조

### 1.1 로컬 호출 흐름

외부 API 키나 토큰 과금 없이 MacBook에서 오픈소스 LLM을 실행할 때 Ollama를 씁니다. 모델 다운로드부터 로컬 HTTP 서버 구동까지 터미널 명령 몇 줄로 끝납니다.

<figure>
  <img src="/assets/images/posts/ai/macbook-ollama-local-setup/local-ollama-flow.svg"
       alt="터미널 ollama CLI, 네이티브 REST API /api/generate와 /api/chat, OpenAI 호환 API /v1/chat/completions 요청이 모두 localhost:11434 Ollama 서버로 모여 Metal GPU 가속을 쓰는 qwen2.5:3b 모델에서 추론되는 구조">
</figure>

- `ollama` CLI도 내부적으로는 `http://localhost:11434` 로컬 API 서버와 통신합니다.
- Apple Silicon Mac에서는 별도 드라이버 설정 없이 **Metal GPU 가속**으로 모델을 적재합니다.
- 프롬프트와 응답이 외부 서버로 나가지 않아 로컬 환경에서 바로 테스트할 수 있습니다.

### 1.2 설치 전 확인 사항

| 항목 | 기준 |
| --- | --- |
| 운영체제 | macOS Sonoma 14 이상 |
| 프로세서 | Apple Silicon Metal GPU 가속 지원, Intel Mac은 CPU 전용 |
| 저장 공간 · 메모리 | `qwen2.5:3b` 기준 디스크 약 1.9 GB, 실행 메모리 약 2.2 GB |
| 기본 주소 · 저장 경로 | `http://localhost:11434`, 모델 · 로그 저장 `~/.ollama` |

---

## 2. macOS Ollama 설치

이미 Ollama가 설치되어 있다면 [3. 모델 준비와 로컬 서버 확인](#3-모델-준비와-로컬-서버-확인)으로 건너뛰세요.

### 2.1 설치 스크립트 실행

macOS에서는 공식 설치 스크립트 한 줄로 설치합니다.

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

- `/Applications/Ollama.app` 설치와 `/usr/local/bin/ollama` CLI 링크 생성, 백그라운드 서버 기동까지 자동으로 끝납니다.
- 수동 설치가 필요하면 [공식 다운로드 페이지](https://ollama.com/download/mac)에서 `Ollama.dmg`를 받아 `Applications` 폴더로 옮긴 뒤 앱을 한 번 실행합니다.

**주의:** `/usr/local/bin/ollama` 링크 생성 시 관리자 비밀번호를 묻습니다. 권한을 거절하면 `ollama: command not found` 오류가 나므로 `Ollama.app`을 다시 실행해 CLI 설치 권한을 허용해야 합니다.
{: .notice--warning}

### 2.2 CLI 등록 확인

설치가 끝나면 버전 명령으로 CLI 등록을 확인합니다.

```bash
ollama --version
```

```text
ollama version is 0.40.21
```

- 버전 번호가 나오면 CLI 등록 완료입니다.
- `could not connect to a running Ollama instance` 경고가 함께 보이면 백그라운드 서버만 꺼진 상태이므로 다음 단계에서 서버를 확인합니다.

---

## 3. 모델 준비와 로컬 서버 확인

### 3.1 모델 다운로드

Ollama는 별도 설정 파일 없이 기본값으로 바로 동작합니다. 가볍고 한국어 응답이 무난한 `qwen2.5:3b`를 먼저 내려받습니다.

```bash
ollama pull qwen2.5:3b
```

- 마지막 줄에 `success`가 표시되면 모델 준비가 끝납니다.
- 내려받은 모델은 `~/.ollama/models`에 캐시되므로 다음 실행부터는 다시 받지 않습니다.

### 3.2 로컬 서버 응답과 환경 변수

macOS에서는 `Ollama.app`이 메뉴 막대에서 `http://localhost:11434` 주소로 서버를 자동 실행합니다. 앱 없이 CLI만 쓰거나 서버가 꺼져 있다면 다른 터미널에서 `ollama serve`를 먼저 실행한 뒤 응답을 확인합니다.

```bash
curl http://localhost:11434
```

```text
Ollama is running
```

`Ollama is running`이 돌아오면 로컬 API 서버가 정상 기동 중입니다.

**주의:** macOS `Ollama.app`은 `.zshrc`의 `export` 환경 변수를 읽지 않습니다. `OLLAMA_HOST`나 `OLLAMA_MODELS`를 바꾸려면 `launchctl setenv OLLAMA_HOST "0.0.0.0"`처럼 등록한 뒤 메뉴 막대에서 앱을 완전히 종료하고 재시작해야 합니다.
{: .notice--warning}

---

## 4. 로컬 실행과 API 호출 결과

아래 출력은 모두 Apple M1 Pro 환경에서 `qwen2.5:3b`를 실행해 캡처한 결과입니다.

### 4.1 터미널 CLI 대화

```bash
ollama run qwen2.5:3b "한 문장으로 인사해 주세요."
```

```text
안녕하세요, 무엇을 도와드릴까요?
```

- 질문 인자 없이 `ollama run qwen2.5:3b`만 실행하면 `>>>` 대화형 프롬프트가 열립니다.
- 대화형 세션은 `/bye`를 입력해 종료합니다.

### 4.2 로컬 REST API 호출

```bash
curl -s http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:3b",
    "messages": [{"role": "user", "content": "한 문장으로 인사해 주세요."}],
    "stream": false
  }'
```

```text
{
  "model": "qwen2.5:3b",
  "created_at": "2026-12-14T23:59:23.962332Z",
  "message": {
    "role": "assistant",
    "content": "안녕하세요! 무엇을 도와드릴까요?"
  },
  "done": true,
  "done_reason": "stop",
  "total_duration": 274645208,
  "load_duration": 651125,
  "prompt_eval_count": 39,
  "prompt_eval_cached_count": 24,
  "prompt_eval_duration": 59466000,
  "eval_count": 13,
  "eval_duration": 212310000
}
```

- `"stream": false`를 주면 토큰 스트리밍 없이 완성된 JSON을 한 번에 받습니다.
- `message.content`에 답변이 담기고 `done`이 `true`면 정상 응답입니다.
- 대화 히스토리 없이 단일 프롬프트만 보낼 때는 `/api/generate`에 `prompt` 필드를 전달합니다.

### 4.3 OpenAI 호환 API 호출

기존 OpenAI SDK나 호환 도구는 요청 주소만 `http://localhost:11434/v1/chat/completions`로 바꿔 그대로 연결할 수 있습니다.

```bash
curl -s http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:3b",
    "messages": [{"role": "user", "content": "한 문장으로 인사해 주세요."}]
  }'
```

```text
{
  "id": "chatcmpl-FWP2VNDSDUMSKS5ZOVD7F6OQ5Z",
  "object": "chat.completion",
  "created": 1797292764,
  "model": "qwen2.5:3b",
  "system_fingerprint": "fp_ollama",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "안녕하세요! 무엇을 도와드릴까요?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 39,
    "prompt_tokens_details": {
      "cached_tokens": 38
    },
    "completion_tokens": 13,
    "total_tokens": 52
  }
}
```

- 로컬 요청은 API 키 없이 동작하며, 답변은 표준 OpenAI 스키마 그대로 `choices[0].message.content`에서 읽습니다.
- OpenAI Python SDK처럼 키 인자가 필수인 클라이언트에는 `base_url`을 `http://localhost:11434/v1`로, `api_key`를 `"ollama"` 같은 임의 문자열로 넣으면 됩니다.

### 4.4 GPU 적재 확인과 메모리 정리

추론을 한 번 실행한 뒤 `ollama ps`로 모델이 GPU에 올라갔는지 확인합니다.

```bash
ollama ps
```

```text
NAME          ID              SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL
qwen2.5:3b    357c53fb659c    2.2 GB    100% GPU     4096       llamacpp    4 minutes from now
```

- `PROCESSOR` 열의 `100% GPU`로 **Metal GPU 가속** 적용 여부를 확인합니다.
- 모델은 마지막 요청 뒤 기본 5분간 메모리에 머물다 자동 해제되며, 남은 시간은 `UNTIL` 열에 표시됩니다.

작업을 마친 뒤 메모리를 바로 비우거나 설치된 모델을 정리할 때는 아래 명령을 씁니다.

```bash
# 메모리에 올라간 모델 즉시 해제
ollama stop qwen2.5:3b

# 내려받은 모델 목록 확인 및 삭제
ollama ls
ollama rm qwen2.5:3b
```

앱과 서버 로그는 `~/.ollama/logs/`에 기록되므로 실행 오류가 생기면 해당 디렉터리를 먼저 확인하면 됩니다.
