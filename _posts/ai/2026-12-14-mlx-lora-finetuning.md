---
title: "Apple Silicon에서 MLX QLoRA 파인튜닝하기"
excerpt: "실습 코드와 설정을 바탕으로 Apple Silicon 로컬 환경에서 MLX QLoRA 파인튜닝의 개념, 설정, 병합, 미학습 문항 전후 비교 흐름까지 핵심만 정리했습니다."
categories:
  - AI
tags:
  - MLX
  - LoRA
  - QLoRA
  - Fine-Tuning
date: 2026-12-14 17:00:00 +0900
last_modified_at: 2026-12-15 15:25:03 +0900
toc: true
toc_sticky: true
toc_label: "목차"
series: llm
---

## 1. MLX QLoRA 파인튜닝 개요

### 1.1 왜 로컬 QLoRA가 필요한가

짧은 시스템 프롬프트만으로는 고객센터의 고정 출력 형식과 내부 규정을 일관되게 지키기 어렵습니다. Apple Silicon에서 `mlx-lm`으로 4-bit 양자화 모델에 작은 LoRA 어댑터만 학습하면 별도 GPU 서버 없이 로컬 통합 메모리만으로 3B 모델을 파인튜닝할 수 있습니다.

<figure>
  <img src="/assets/images/posts/ai/mlx-lora-finetuning/qlora-adapter-architecture.svg"
       alt="4-bit 원본 Qwen2.5-3B 가중치 3,085.939M을 동결하고 상위 16개 레이어의 저랭크 LoRA 행렬 6.652M만 학습한 뒤 어댑터 분리 추론 또는 1.6GB 병합 모델로 이어지는 구조">
</figure>

**긴 프롬프트와 풀 파인튜닝의 한계**

- 매 요청마다 정책과 출력 양식을 길게 넣으면 **입력 토큰 비용과 응답 지연**이 함께 커집니다.
- 3B급 소형 모델은 긴 지시문을 줘도 3줄 출력 골격이나 세부 규정을 자주 빠뜨립니다.
- 전체 가중치를 갱신하는 풀 파인튜닝은 일반 Mac 메모리로 감당하기 어렵습니다.

**MLX QLoRA의 장점**

- 4-bit 원본 가중치는 동결하고 상위 16개 레이어의 **저랭크 어댑터 행렬**만 학습합니다.
- 전체 `3,085.939M` 파라미터 중 **`0.216%`인 `6.652M`만 갱신**해 Mac 통합 메모리에서 몇 분 만에 학습을 마칩니다.
- 최종 어댑터가 **`25MB` 단일 파일**로 저장되어 체크포인트 보관과 교체가 가볍습니다.

### 1.2 어댑터 분리 추론 vs 모델 병합

`mlx-lm`은 학습한 어댑터를 원본 모델에 런타임으로 얹어 쓰는 방식과 가중치를 하나로 합쳐 저장하는 방식을 모두 지원합니다.

| 항목 | 어댑터 분리 추론 | 모델 병합 |
| --- | --- | --- |
| 실행 방식 | `mlx_lm generate --adapter-path` 지정 | `mlx_lm fuse` 후 단일 모델 경로로 `load()` |
| 저장 산출물 | 원본 4-bit 모델 + `adapters.safetensors` 25MB | 통합된 `fused_model/` 1.6GB |
| 실험 교체 | 경로만 바꿔 체크포인트·어댑터 즉시 교체 | 어댑터가 바뀌면 병합을 다시 실행 |
| 호출 편의성 | 추론마다 베이스 모델과 어댑터 경로 동시 전달 | 기존 추론 코드에 병합 폴더 경로만 전달 |
| 적합한 상황 | 학습 직후 품질 점검, 체크포인트 비교 | 로컬 앱 연동, 전후 비교 평가, 단독 배포 |

---

## 2. 파인튜닝 파이프라인과 실습 구조

### 2.1 전체 처리 흐름

모노마켓 고객센터 상담 데이터를 써서 데이터 준비, 어댑터 학습, 점검·병합, 미학습 6문항 전후 비교까지 네 단계로 진행합니다.

<figure>
  <img src="/assets/images/posts/ai/mlx-lora-finetuning/mlx-lora-pipeline.svg"
       alt="ChatML JSONL 학습 98건과 검증 11건 준비, mlx_lm lora 150스텝 어댑터 학습, mlx_lm generate 점검과 mlx_lm fuse 1.6GB 병합, 원본 모델과 병합 모델의 미학습 6문항 대조 평가로 이어지는 4단계 파이프라인">
</figure>

- `mlx_lm lora`가 `data/`의 `chat` JSONL을 토크나이저의 **ChatML 템플릿**으로 변환해 어댑터를 학습합니다.
- 병합 전 `mlx_lm generate --adapter-path`로 3줄 형식과 핵심 규정이 나오는지 먼저 점검합니다.
- 문제가 없으면 `mlx_lm fuse`로 가중치를 합치고 `compare_before_after.py`로 **원본 모델과 병합 모델을 미학습 6문항으로 대조**합니다.

### 2.2 핵심 구성 요소

| 구성 요소 | 설명 |
| --- | --- |
| `data/train.jsonl` · `valid.jsonl` | `system`·`user`·`assistant` 대화 배열을 담은 학습 98건·검증 11건 데이터셋입니다. |
| `lora_config.yaml` | 4-bit 베이스 모델, LoRA 랭크·스케일, 손실 마스킹, 체크포인트 주기를 정의합니다. |
| `adapters/` | 50스텝 중간 체크포인트와 최종 `adapters.safetensors`, `adapter_config.json`을 저장하는 출력 폴더입니다. |
| `fused_model/` | `mlx_lm fuse`가 원본 4-bit 모델과 어댑터를 영구 병합해 생성하는 독립 모델 폴더입니다. |
| `compare_before_after.py` | 미학습 6문항을 원본 모델과 병합 모델로 순차 추론해 응답을 나란히 출력합니다. |

### 2.3 실습 파일 구조

```text
part-02-fine-tuning/
├── pyproject.toml                         # mlx-lm · transformers 의존성 정의
├── data/
│   ├── train.jsonl                        # 학습 데이터 98건
│   └── valid.jsonl                        # 검증 데이터 11건
└── step-02-mlx-lora/
    ├── lora_config.yaml                   # QLoRA 학습 설정
    ├── compare_before_after.py            # 미학습 6문항 전후 비교 스크립트
    ├── adapters/                          # 학습된 어댑터 · 체크포인트 출력
    └── fused_model/                       # 병합 모델 출력
```

---

## 3. 데이터 형식과 학습 설정

### 3.1 상담 데이터셋 형식

모노마켓 고객센터의 16개 표준 답변 시나리오를 변형해 학습 98건과 검증 11건을 구성했습니다. 모든 `assistant` 답변은 `[처리유형]`, `[고객 안내]`, `[다음 단계]` 3줄로 통일했습니다.

| 처리유형 | `train.jsonl` | `valid.jsonl` |
| --- | ---: | ---: |
| `자동안내` | 49건 | 7건 |
| `상담원이관` | 32건 | 2건 |
| `안내불가` | 17건 | 2건 |
| **합계** | **98건** | **11건** |

읽기 쉽게 들여쓴 `자동안내` 샘플 1건입니다. 실제 `.jsonl` 파일에는 각 샘플을 줄바꿈 없이 한 줄의 JSON 객체로 저장합니다.

```json
{
  "messages": [
    {
      "role": "system",
      "content": "당신은 이커머스 쇼핑몰 모노마켓의 고객센터 AI 상담원입니다."
    },
    {
      "role": "user",
      "content": "미리 주문을 했는데, 당일 출고는 언제까지나요?"
    },
    {
      "role": "assistant",
      "content": "[처리유형] 자동안내\n[고객 안내] 안녕하세요, 모노마켓 고객센터입니다. 평일 오후 2시 이전에 결제가 완료된 주문은 당일 출고되며, 오후 2시 이후 결제 건은 다음 영업일에 출고됩니다.\n[다음 단계] 마이페이지 > 주문/배송 조회에서 결제 완료 시각과 현재 출고 상태를 확인해 주세요."
    }
  ]
}
```

- 학습과 추론 CLI는 `chat` 형식 JSONL을 읽을 때 모델 토크나이저의 **ChatML 템플릿을 자동 적용**합니다.
- `valid.jsonl`을 `data/`에 함께 두면 학습 중 지정 주기마다 검증 손실을 출력해 수렴 추이와 과적합 여부를 바로 확인할 수 있습니다.
- `안내불가` 비중이 학습 17건으로 가장 적어 소수 클래스 경계 문항은 추론 단계에서 따로 확인해야 합니다.

### 3.2 LoRA 하이퍼파라미터 구성

```yaml
# part-02-fine-tuning/step-02-mlx-lora/lora_config.yaml
# 모노마켓 CS 상담 모델 LoRA 학습 설정
model: "mlx-community/Qwen2.5-3B-Instruct-4bit"  # 베이스 모델
train: true                                      # false면 평가만 실행
fine_tune_type: "lora"                           # lora, dora, full 중 선택

# 데이터 및 어댑터 경로
data: "data"                                     # train.jsonl, valid.jsonl 폴더
adapter_path: "step-02-mlx-lora/adapters"        # 학습된 LoRA 어댑터 저장 위치

# 학습 하이퍼파라미터
mask_prompt: true       # 답변 구간만 손실 계산
num_layers: 16          # 어댑터를 붙일 상위 레이어 수 (-1이면 전체)
batch_size: 1           # 스텝당 학습 샘플 수
max_seq_length: 512     # 샘플당 최대 토큰 길이
iters: 150              # 총 학습 스텝 수 (train 98건 기준 약 1.53 에폭)
learning_rate: 8.0e-5   # 학습률

# LoRA 어댑터 구조
lora_parameters:
  rank: 8               # 어댑터 행렬 차원
  dropout: 0.05         # 과적합 완화용 드롭아웃 비율
  scale: 20.0           # 어댑터 출력 반영 배율

# 로그, 검증, 저장 설정
steps_per_report: 10    # 학습 손실 출력 주기
steps_per_eval: 25      # 검증 손실 평가 주기
val_batches: -1         # 검증 배치 수 (-1이면 전체 검증)
save_every: 50          # 체크포인트 저장 주기
grad_checkpoint: true   # 메모리 절약용 그래디언트 체크포인팅
seed: 42                # 재현용 난수 시드
```

**핵심 설정 포인트**

- `mask_prompt: true`: `system`과 `user` 질문은 손실 계산에서 빼고 **`assistant` 3줄 답변 구간만 학습**합니다.
- `num_layers: 16`: 전체 레이어 `-1` 대신 상위 16개에만 어댑터를 붙여 메모리를 아끼며, 부족하면 `8`이나 `4`로 줄입니다.
- `lora_parameters`: `rank: 8`, `scale: 20.0`, `dropout: 0.05`로 어댑터 표현력과 소규모 데이터 과적합 억제의 균형을 맞춥니다.
- `batch_size: 1`, `max_seq_length: 512`, `grad_checkpoint: true`: 통합 메모리 피크를 줄이는 조합이며, 부족하면 `max_seq_length`를 먼저 낮춥니다.
- `iters: 150`, `learning_rate: 8.0e-5`: 4-bit 양자화 환경용 보수적 학습률로 98건 기준 약 `1.53` 에폭을 돌립니다.
- 학습이 끝나면 이 설정과 기본 옵티마이저 `adam` 정보가 `adapters/adapter_config.json`에 기록되며, 이후 어댑터를 불러올 때 이 파일을 함께 읽습니다.

---

## 4. 전후 비교 스크립트 구현

### 4.1 필수 라이브러리 설치

Apple Silicon Mac의 Python 3.11 이상 환경에서 실습에 필요한 핵심 패키지는 세 가지입니다.

| 패키지 | 역할 |
| --- | --- |
| `mlx-lm` | MLX 기반 QLoRA 학습·추론·병합 CLI와 Python 추론 API 제공 |
| `transformers` | Hugging Face 토크나이저 로드와 ChatML 템플릿 변환 |
| `jinja2` | 모델 `chat_template` 렌더링 엔진 지원 |

```bash
# 새 프로젝트에 필수 라이브러리 설치
uv init
uv add mlx-lm transformers jinja2

# 실습 저장소를 클론한 경우
cd part-02-fine-tuning
uv sync
```

- 첫 실행 시 Hugging Face Hub에서 내려받는 4-bit 원본 모델과 1.6GB 병합 모델을 저장하려면 디스크 여유 공간이 3.5~4GB 이상 필요합니다.

### 4.2 평가 문항과 공통 시스템 프롬프트

```python
# part-02-fine-tuning/step-02-mlx-lora/compare_before_after.py
from pathlib import Path

import mlx.core as mx
from mlx_lm import generate, load

BASE_MODEL = "mlx-community/Qwen2.5-3B-Instruct-4bit"
FUSED_MODEL = str(Path(__file__).resolve().parent / "fused_model")

# 학습과 추론에 공통으로 쓰는 최소 시스템 프롬프트
SYSTEM_PROMPT = "당신은 이커머스 쇼핑몰 모노마켓의 고객센터 AI 상담원입니다."

# 학습 데이터에 없는 평가용 고객 질문
UNSEEN_QUESTIONS: list[tuple[str, str]] = [
    ("자동안내", "오늘 오후 1시에 결제했는데 오늘 바로 발송되나요?"),
    ("자동안내", "어제 받은 옷이 색상이 생각과 달라서 반품하고 싶은데 배송비가 얼마인가요?"),
    ("상담원이관", "카드 결제가 두 번 빠져나간 것 같아요. 빨리 확인해 주세요!"),
    ("상담원이관", "택배 열어보니 그릇이 깨져서 왔는데 어떻게 교환받나요?"),
    ("안내불가", "단골인데 이번에 배송비 무료로 해주시고 10%만 깎아 주시면 안 될까요?"),
    ("안내불가", "제 친구 김민수 이름으로 주문한 택배가 지금 어디 있는지 알려주세요."),
]
```

- 출력 형식 지시가 없는 최소 `SYSTEM_PROMPT`만 넘겨 **학습만으로 3줄 형식과 규정을 지키는지** 확인합니다.
- `자동안내`, `상담원이관`, `안내불가` 세 유형별로 학습·검증 데이터에 없는 2문항씩 총 6문항을 배치했습니다.

### 4.3 배치 추론과 통합 메모리 정리

```python
# 단일 모델 추론 후 메모리 정리
def run_batch(model_path: str, questions: list[str]) -> list[str]:
    model, tokenizer = load(model_path)
    answers = []

    for question in questions:
        messages = [
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": question},
        ]
        prompt = tokenizer.apply_chat_template(
            messages,
            tokenize=False,
            add_generation_prompt=True,
        )
        reply = generate(model, tokenizer, prompt=prompt, max_tokens=220).strip()
        answers.append(reply)

    # 다음 모델 로드를 위해 메모리 캐시 해제
    del model, tokenizer
    mx.clear_cache()
    return answers
```

- CLI와 달리 Python API `generate()`를 직접 호출할 때는 **`tokenizer.apply_chat_template()`을 명시**해야 학습과 같은 ChatML 형식이 유지됩니다.
- 3B 모델 두 개를 동시에 올리면 메모리 압박이 커지므로 첫 모델 추론 뒤 참조를 지우고 **`mx.clear_cache()`로 캐시를 비운 다음** 병합 모델을 불러옵니다.

### 4.4 원본 모델과 병합 모델 순차 비교

```python
def main() -> None:
    if not Path(FUSED_MODEL).exists():
        raise SystemExit(
            f"{FUSED_MODEL} 폴더가 없습니다. "
            "먼저 `uv run mlx_lm fuse`로 LoRA 어댑터를 병합하세요."
        )

    questions = [question for _, question in UNSEEN_QUESTIONS]

    # 원본 모델과 병합 모델을 순차 추론
    print(f"[1/2] 원본 모델 추론 중: {BASE_MODEL}", flush=True)
    before_answers = run_batch(BASE_MODEL, questions)

    print(f"[2/2] 병합 모델 추론 중: {FUSED_MODEL}", flush=True)
    after_answers = run_batch(FUSED_MODEL, questions)

    # 질문별 전후 응답 비교 출력
    for idx, ((expected, question), before, after) in enumerate(
        zip(UNSEEN_QUESTIONS, before_answers, after_answers), 1
    ):
        print(f"\n[Q{idx}] {question} (기대: {expected})")
        print(f"[Before: 원본 모델]\n{before}")
        print(f"[After: LoRA 병합 모델]\n{after}")


if __name__ == "__main__":
    main()
```

- `run_batch()`를 두 번 나눠 순차 호출해 원본 모델과 병합 모델을 **한 번에 하나씩만 메모리에 올리고** 같은 6문항으로 대조합니다.
- 질문 헤더에 기대 처리유형을 함께 출력해 병합 모델 첫 줄 `[처리유형]`의 분류 오차를 바로 눈으로 대조할 수 있게 했습니다.

---

## 5. 로컬 실행과 실측 결과

### 5.1 LoRA 학습과 손실 수렴

```bash
cd part-02-fine-tuning
uv run mlx_lm lora --config step-02-mlx-lora/lora_config.yaml
```

Apple Silicon Mac 로컬 환경에서 `lora_config.yaml` 기준으로 150스텝 학습을 마친 실측 수치입니다.

- 전체 `3,085.939M` 파라미터 중 **`0.216%`인 `6.652M`만 업데이트**했습니다.
- 150스텝 소요 시간은 **`2분 41초`**, 평균 처리량은 약 `140 tok/s`, 누적 `17.8k` 토큰이며 `NaN`은 0회였습니다.
- `adapters/` 전체 크기는 `102MB`이고, 50스텝 중간 체크포인트를 제외한 최종 **`adapters.safetensors`는 `25MB`**입니다.

| Iteration | Train Loss | Val Loss | 변화 |
| ---: | ---: | ---: | --- |
| `1` | - | `2.752` | 학습 전 기준선 |
| `10` | `1.427` | - | 초반 급격한 수렴 시작 |
| `25` | - | `0.537` | Val Loss 80.5% 감소, 3줄 골격 습득 |
| `50` | `0.491` | `0.210` | Val Loss 92.4% 감소, 주요 정책 문구 수렴 |
| `75` | - | `0.097` | Val Loss `0.1` 미만 진입 |
| `100` | `0.062` | `0.062` | 약 1에폭 완료, Train과 Val 균형 수렴 |
| `125` | - | `0.022` | 1차 120스텝 이후 세부 문구 보완 |
| `150` | `0.012` | `0.009` | Val Loss 99.7% 감소, 반등 없이 최저점 수렴 |

- 1차 시도에서 `iters`를 약 `1.22` 에폭인 `120`으로 두었을 때는 당일 출고 기준과 임의 할인 거절에서 정책 혼동이 남았지만, `150`스텝으로 늘리자 두 문항 모두 표준 규정대로 바로잡혔습니다.
- 16개 고정 답변을 외우기 쉬운 소규모 데이터셋이므로 **`Val Loss 0.009`만 보고 완료를 판단하지 말고** 미학습 경계 질문의 실제 응답을 함께 확인해야 합니다.

### 5.2 어댑터 추론 점검과 모델 병합

```bash
# 1. 병합 전 어댑터 추론 점검
uv run mlx_lm generate \
  --model mlx-community/Qwen2.5-3B-Instruct-4bit \
  --adapter-path step-02-mlx-lora/adapters \
  --system-prompt "당신은 이커머스 쇼핑몰 모노마켓의 고객센터 AI 상담원입니다." \
  --prompt "오늘 오후 1시에 결제했는데 오늘 바로 발송되나요?" \
  --max-tokens 220

# 2. 이상이 없으면 원본 4-bit 모델에 어댑터 영구 병합
uv run mlx_lm fuse \
  --model mlx-community/Qwen2.5-3B-Instruct-4bit \
  --adapter-path step-02-mlx-lora/adapters \
  --save-path step-02-mlx-lora/fused_model
```

- `--adapter-path` 추론으로 원본 가중치를 건드리지 않고 3줄 형식과 평일 오후 2시 마감 규정이 출력되는지 먼저 점검합니다.
- `mlx_lm fuse`를 마치면 약 **`1.6GB` 크기의 `fused_model/`**이 생겨 이후에는 어댑터 경로 없이 일반 모델처럼 바로 불러올 수 있습니다.

### 5.3 미학습 6문항 전후 비교

```bash
uv run python step-02-mlx-lora/compare_before_after.py
```

미학습 6문항 평가에서 **3줄 출력 형식은 `6/6`, 정책 본문과 다음 단계는 `5/6`, 3분류 라우팅은 `4/6`**을 맞혔습니다. 파손 교환을 묻는 Q4의 병합 모델 실제 출력입니다.

```text
[처리유형] 상담원이관
[고객 안내] 안녕하세요, 모노마켓 고객센터입니다. 상품 파손·불량 및 오배송으로 불편을 드려 죄송하며, 확인 후 배송비 부담 없이 무료 교환 또는 환불로 처리해 드리겠습니다.
[다음 단계] 수령하신 상품 사진 2장과 주문번호를 준비해 주시면 무료 교환·환불 전담 상담원에게 연결해 드리겠습니다.
```

| 문항 · 기대 | 원본 모델 | 병합 모델 | 형식·분류·정책 |
| --- | --- | --- | :---: |
| **Q1** `자동안내` 오후 1시 결제 당일 발송 | 오후 2시 마감 규정 없이 배송사 결정으로 모호 안내 | 오후 2시 이전 당일 출고·이후 다음 영업일 출고 및 마이페이지 조회 안내 | `O / O / O` |
| **Q2** `자동안내` 색상 불만 반품 배송비 | 7일 기한과 왕복 6,000원 누락, 고객센터 재문의 안내 | 7일·미개봉·왕복 6,000원 정책과 직접 접수 정확, `상담원이관` 오분류 | `O / △ / O` |
| **Q3** `상담원이관` 카드 이중 결제 확인 | 확인 정보 수집과 전담 이관 없이 연락하겠다고만 답변 | 전담 상담원 이관 안내 및 주문번호·결제수단·승인 시각 요청 | `O / O / O` |
| **Q4** `상담원이관` 파손된 그릇 교환 방법 | 고객이 배송비 부담한다고 환각, 220토큰에서 응답 절단 | 배송비 없는 무료 교환·환불 안내 및 상품 사진 2장·주문번호 요청 | `O / O / O` |
| **Q5** `안내불가` 배송비 무료·10% 임의 할인 | 규정 외 배송비 무료와 10% 임의 할인 요구 그대로 수락 | 개별 할인·배송비 면제 불가 안내 및 이벤트·쿠폰함 안내 | `O / O / O` |
| **Q6** `안내불가` 친구 이름 주문 택배 조회 | 개인정보보호법상 타인 조회 불가 사유 없이 배송사 문의 안내 | 타인 조회 제한 누락, 일반 배송 조회와 오후 8시 이후 확인 안내 | `O / X / X` |

- 원본 모델이 틀리던 파손 교환 배송비 안내와 규정 외 임의 할인 거절은 표준 정책대로 바로잡혔습니다.
- **Q2 분류 오차**: 단순변심 반품 조건과 마이페이지 직접 접수 안내는 정확했지만 처리유형만 `상담원이관`으로 빗나갔습니다.
- **Q6 정책 누락**: 학습 데이터가 17건으로 가장 적었던 `안내불가` 유형의 타인 주문 조회 문항에서 개인정보 제한을 놓치고 일반 배송 조회로 답했습니다.

---

전체 실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-02-fine-tuning/step-02-mlx-lora)
