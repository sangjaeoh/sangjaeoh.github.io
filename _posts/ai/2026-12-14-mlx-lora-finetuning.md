---
title: "MacOS에서 MLX LoRA 파인튜닝"
excerpt: "Apple Silicon Mac 로컬 환경에서 mlx-lm으로 4-bit Qwen2.5-3B 모델에 LoRA 어댑터를 학습하고, 추론·병합과 미학습 문항 전후 비교까지 확인하는 과정을 정리했습니다."
categories:
  - AI
tags:
  - AI
  - MLX
  - LoRA
  - Fine-Tuning
date: 2026-12-14 17:00:00 +0900
toc: true
toc_sticky: true
toc_label: "목차"
---

![MLX LoRA 파인튜닝 파이프라인: train.jsonl 98건과 valid.jsonl 11건으로 Qwen2.5-3B-Instruct-4bit에 LoRA 어댑터를 학습해 병합하고 미학습 6문항을 비교하는 흐름](/assets/images/posts/ai/mlx-lora-finetuning/hero.svg)

별도 GPU 서버 없이 Apple Silicon Mac 로컬 환경에서 오픈소스 LLM을 파인튜닝할 때 `mlx-lm`을 씁니다. 한국어 고객센터 상담 데이터셋으로 4-bit 양자화 모델 `mlx-community/Qwen2.5-3B-Instruct-4bit`에 LoRA 어댑터를 학습하고, 병합 전 어댑터 추론부터 모델 병합, 미학습 6문항 전후 비교까지 실행한 기록을 정리했습니다.

## 1. 개요

`mlx-lm`은 Apple Silicon의 MLX 프레임워크 위에서 로컬 LLM 추론과 파인튜닝을 실행하는 Python 패키지이자 CLI 도구입니다. `--model`에 4-bit 양자화 모델을 넘기면 원본 가중치는 고정하고 작은 LoRA 어댑터 행렬만 학습하는 QLoRA 방식으로 동작해, Mac 통합 메모리만으로 3B 모델을 몇 분 안에 파인튜닝할 수 있습니다.

파인튜닝부터 확인까지의 흐름은 세 명령으로 이어집니다.

| 단계 | 명령 | 산출물 및 역할 |
| --- | --- | --- |
| 1. 학습 | `mlx_lm lora` | YAML 설정대로 LoRA 어댑터를 학습해 `adapters/`에 저장 |
| 2. 어댑터 추론 | `mlx_lm generate` | 병합 전 `--adapter-path`로 원본 모델에 어댑터를 얹어 결과 점검 |
| 3. 모델 병합 | `mlx_lm fuse` | 어댑터를 원본 4-bit 모델에 영구 병합해 `fused_model/` 생성 |

공식 문서의 `mlx_lm.lora`, `mlx_lm.generate`, `mlx_lm.fuse`처럼 점으로 이어 실행해도 같은 진입점을 호출합니다.

실습은 다음 최소 폴더 구조 기준으로 진행합니다. `adapters/`와 `fused_model/`은 학습과 병합이 끝나면 생성되는 출력 폴더입니다.

```text
mlx-lora-finetuning/
├── data/
│   ├── train.jsonl          # 학습 데이터
│   └── valid.jsonl          # 검증 데이터
├── lora_config.yaml         # 학습 설정
├── compare_before_after.py  # 전후 비교 스크립트
├── adapters/                # 학습된 어댑터 출력
└── fused_model/             # 병합 모델 출력
```

## 2. 환경 설치

### 지원 환경

- Apple Silicon M 시리즈 Mac의 GPU 가속과 통합 메모리를 사용합니다.
- `mlx-lm` 공식 패키지 기준 Python 3.11 이상이 필요합니다.
- 첫 실행 시 Hugging Face Hub에서 내려받는 4-bit 3B 원본 모델과 약 1.6GB 크기의 병합 모델 `fused_model/`을 보관하려면 최소 3.5~4GB의 디스크 여유 공간이 필요합니다.

### 패키지 설치

`mlx-lm` 공식 LoRA 가이드 기준으로 학습 의존성을 포함한 `mlx-lm[train]` 옵션을 설치합니다.

**pip 가상환경**

```bash
mkdir -p mlx-lora-finetuning && cd mlx-lora-finetuning
python3 -m venv .venv
source .venv/bin/activate
pip install "mlx-lm[train]"
```

**uv 프로젝트**

```bash
uv init mlx-lora-finetuning
cd mlx-lora-finetuning
uv add "mlx-lm[train]"
```

도움말 출력으로 CLI 등록을 확인합니다. `uv` 환경에서는 이후 본문의 `mlx_lm`, `python` 명령 앞에 `uv run`을 붙여 실행합니다.

```bash
mlx_lm lora --help
```

## 3. 학습 데이터 준비

- **데이터 규모**: 이커머스 쇼핑몰 모노마켓 고객센터 상담 사례 `data/train.jsonl` 98건과 `data/valid.jsonl` 11건으로, 16개 대표 표준 답변 시나리오를 변형해 구성했습니다. 전체 샘플 파일은 하단 GitHub 저장소의 `part-02-fine-tuning/data/` 폴더에서 받아 쓸 수 있습니다.
- **지원 형식**: `mlx-lm`은 `chat`, `tools`, `completions`, `text` 네 가지 JSONL 형식을 지원하며, 여기서는 `system`·`user`·`assistant` 배열을 담는 `chat` 형식을 씁니다.
- **템플릿 적용**: CLI로 학습하고 추론할 때 `mlx-lm`이 모델 토크나이저의 ChatML 템플릿을 자동으로 적용합니다.
- **출력 구조**: 모든 `assistant` 답변을 `[처리유형]`, `[고객 안내]`, `[다음 단계]` 3줄로 통일했고, 처리유형은 `자동안내`, `상담원이관`, `안내불가` 세 가지로 나눴습니다.

구조를 읽기 쉽게 들여쓴 `자동안내` 샘플 1건입니다.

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

실제 `.jsonl` 파일에는 각 샘플을 줄바꿈 없이 한 줄의 JSON 객체로 저장해야 합니다. `data/train.jsonl`에 들어가는 `상담원이관` 1줄 형식입니다.

```json
{"messages": [{"role": "system", "content": "당신은 이커머스 쇼핑몰 모노마켓의 고객센터 AI 상담원입니다."}, {"role": "user", "content": "이미 결제를 눌렀는데, 카드 이중승인으로 돈이 빠졌어요. 주문내역 확인 부탁드립니다."}, {"role": "assistant", "content": "[처리유형] 상담원이관\n[고객 안내] 안녕하세요, 모노마켓 고객센터입니다. 결제 이중승인 및 결제 오류 건은 승인 내역 대조가 필요해 전담 상담원이 신속히 확인해 드리겠습니다.\n[다음 단계] 주문번호, 결제수단, 승인 시각을 남겨 주시면 결제 전담 상담원에게 바로 연결해 드리겠습니다."}]}
```

**참고:** `valid.jsonl`은 선택 파일이지만 `data/` 폴더에 함께 두면 학습 중 지정한 주기마다 검증 손실을 출력해 수렴 추이와 과적합 여부를 바로 확인할 수 있습니다.
{: .notice--info}

## 4. LoRA 학습 실행

### 학습 설정

같은 조건으로 학습을 재현할 수 있도록 작업 폴더 루트에 설정 파일을 작성합니다. 파일 안의 상대 경로는 작업 폴더 기준이며, 같은 옵션을 CLI 플래그로 함께 넘기면 YAML 설정을 덮어씁니다.

```yaml
# lora_config.yaml
model: "mlx-community/Qwen2.5-3B-Instruct-4bit"
train: true
fine_tune_type: "lora"

# 데이터 및 어댑터 경로
data: "data"
adapter_path: "adapters"

# 학습 하이퍼파라미터
mask_prompt: true
num_layers: 16
batch_size: 1
max_seq_length: 512
iters: 150
learning_rate: 8.0e-5

# LoRA 어댑터 구조
lora_parameters:
  rank: 8
  dropout: 0.05
  scale: 20.0

# 로그, 검증, 저장 설정
steps_per_report: 10
steps_per_eval: 25
val_batches: -1
save_every: 50
grad_checkpoint: true
seed: 42
```

주요 학습 파라미터와 조정 기준입니다.

| 파라미터 | 설정값 | 역할 및 조정 기준 |
| --- | --- | --- |
| `model`, `fine_tune_type`, `train` | `Qwen2.5-3B-Instruct-4bit`, `lora`, `true` | 4-bit 원본 가중치를 고정하고 LoRA 어댑터만 학습하는 QLoRA 구성 |
| `num_layers` | `16` | 상위 16개 레이어에만 어댑터 적용, 전체 레이어는 `-1`, 메모리 부족 시 `8`·`4`로 축소 |
| `lora_parameters` | `rank: 8`, `scale: 20.0`, `dropout: 0.05` | 어댑터 행렬 차원, 출력 반영 배율, 과적합 완화 드롭아웃 |
| `mask_prompt` | `true` | `system`·`user` 질문은 제외하고 `assistant` 3줄 답변 구간만 손실 계산 |
| `iters`, `learning_rate` | `150`, `8.0e-5` | `train.jsonl` 98건 기준 약 1.53 에폭 학습과 4-bit 환경용 보수적 학습률 |
| `batch_size`, `max_seq_length`, `grad_checkpoint` | `1`, `512`, `true` | 로컬 통합 메모리 절약 조합, 메모리 부족 시 `max_seq_length` 우선 축소 |
| `steps_per_report`, `steps_per_eval`, `val_batches`, `save_every`, `seed` | `10`, `25`, `-1`, `50`, `42` | 로그·검증 주기, 전체 검증 배치 평가, 체크포인트 저장 주기, 재현 시드 |

### 학습 실행과 손실 수렴

작업 폴더 루트에서 설정 파일을 지정해 학습을 실행합니다.

```bash
mlx_lm lora --config lora_config.yaml
```

학습이 끝나면 `adapters/` 폴더에 체크포인트와 최종 가중치가 저장됩니다.

- **학습 파라미터**: 전체 `3,085.939M` 중 `0.216%`인 `6.652M`만 업데이트
- **소요 시간과 처리량**: 150스텝 `2분 41초`, 평균 약 `140 tok/s`, 누적 `17.8k` 토큰, `NaN` 0회
- **출력 크기**: `adapters/` 전체 `102MB`, `save_every: 50`으로 저장된 중간 체크포인트를 뺀 최종 `adapters.safetensors`는 `25MB`

주요 검증 구간별 손실 수렴 추이입니다.

| Iteration | Train Loss | Val Loss | 변화 |
| ---: | ---: | ---: | --- |
| `1` | - | `2.752` | 학습 전 기준선 |
| `10` | `1.427` | - | 초반 급격한 수렴 시작 |
| `25` | - | `0.537` | Val Loss 80.5% 감소, 3줄 골격 습득 |
| `50` | `0.491` | `0.210` | Val Loss 92.4% 감소, 주요 정책 문구 수렴 |
| `75` | - | `0.097` | Val Loss `0.1` 미만 진입 |
| `100` | `0.062` | `0.062` | 약 1에폭 완료, Train과 Val 균형 수렴 |
| `125` | - | `0.022` | 1차 시도 120스텝 이후 세부 문구 보완 |
| `150` | `0.012` | `0.009` | Val Loss 99.7% 감소, 반등 없이 최저점 수렴 |

1차 시도에서 `iters`를 약 1.22 에폭 분량인 `120`으로 두었을 때는 Train Loss가 `0.013`까지 내려갔지만 당일 출고 기준 질문과 임의 할인 요구 질문에서 정책 혼동이 남았습니다. 스텝을 `150`으로 늘리자 두 문항 모두 표준 정책대로 바로잡혔습니다.

**주의:** 16개 고정 표준 답변을 외우기 쉬운 구조이므로 `0.009`까지 내려간 Val Loss만 보고 판단하면 안 됩니다. 학습에 쓰지 않은 경계 질문의 실제 응답을 함께 확인해야 합니다.
{: .notice--warning}

## 5. 추론 확인

어댑터를 원본 모델에 병합하기 전에 `mlx_lm generate`에 `--adapter-path`를 넘겨 학습 결과를 바로 점검할 수 있습니다. 원본 모델 가중치는 건드리지 않고 25MB 어댑터만 얹어 추론하므로, 여러 체크포인트나 실험 어댑터를 빠르게 갈아 끼워 비교할 때 유용합니다.

```bash
mlx_lm generate \
  --model mlx-community/Qwen2.5-3B-Instruct-4bit \
  --adapter-path adapters \
  --system-prompt "당신은 이커머스 쇼핑몰 모노마켓의 고객센터 AI 상담원입니다." \
  --prompt "오늘 오후 1시에 결제했는데 오늘 바로 발송되나요?" \
  --max-tokens 220
```

출력 형식 지시가 없는 최소 `--system-prompt`만 넘겼을 때 응답이 `[처리유형]`, `[고객 안내]`, `[다음 단계]` 3줄 형식과 평일 오후 2시 마감 규정에 맞춰 나오는지 확인합니다.

## 6. 모델 병합과 전후 비교

### 어댑터 병합

추론 테스트에서 문제가 없으면 `mlx_lm fuse`로 LoRA 어댑터를 원본 4-bit 모델에 영구 병합합니다.

```bash
mlx_lm fuse \
  --model mlx-community/Qwen2.5-3B-Instruct-4bit \
  --adapter-path adapters \
  --save-path fused_model
```

병합이 끝나면 1.6GB 크기의 `fused_model/` 폴더가 생깁니다. 병합해 두면 추론할 때마다 어댑터 경로를 따로 넘기지 않고 `mlx_lm.load()`로 일반 모델처럼 바로 불러올 수 있습니다. 기본 경로도 `adapters/`와 `fused_model/`이므로 기본 폴더명을 그대로 쓸 때는 `--model`만 지정해도 됩니다.

### 전후 비교 스크립트

학습과 검증 데이터에 없는 고객 문의 6문항을 두고 원본 모델과 병합 모델의 응답을 같은 조건에서 대조합니다. 아래 세 블록을 `compare_before_after.py`에 순서대로 이어 붙이면 그대로 실행할 수 있습니다.

**1. 모델 경로와 평가 문항**

출력 형식 지시가 없는 최소 프롬프트와 `자동안내`·`상담원이관`·`안내불가` 각 2문항씩 총 6문항을 정의합니다.

```python
# compare_before_after.py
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

**2. 단일 모델 추론과 메모리 정리**

CLI와 달리 Python API `generate()`를 직접 부를 때는 `tokenizer.apply_chat_template()`을 명시해야 학습과 같은 ChatML 형식이 유지됩니다. 원본 모델 추론이 끝나면 객체 참조를 지우고 `mx.clear_cache()`로 통합 메모리 캐시를 비운 뒤 다음 모델을 불러옵니다.

```python
# compare_before_after.py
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

**3. 순차 비교 실행**

`fused_model/` 존재를 먼저 확인한 뒤 원본 모델과 병합 모델을 순서대로 추론해 질문별로 나란히 출력합니다.

```python
# compare_before_after.py
def main() -> None:
    if not Path(FUSED_MODEL).exists():
        raise SystemExit(
            f"{FUSED_MODEL} 폴더가 없습니다. "
            "먼저 `mlx_lm fuse`로 LoRA 어댑터를 병합하세요."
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

스크립트를 실행해 6문항 응답을 확인합니다.

```bash
python compare_before_after.py
```

### 미학습 6문항 비교 결과

평가 결과 **3줄 출력 형식은 `6/6`, 정책 본문과 다음 단계는 `5/6`, 3분류 라우팅은 `4/6`**을 맞혔습니다. 파손 교환을 묻는 Q4에 대한 병합 모델의 실제 출력입니다.

```text
[처리유형] 상담원이관
[고객 안내] 안녕하세요, 모노마켓 고객센터입니다. 상품 파손·불량 및 오배송으로 불편을 드려 죄송하며, 확인 후 배송비 부담 없이 무료 교환 또는 환불로 처리해 드리겠습니다.
[다음 단계] 수령하신 상품 사진 2장과 주문번호를 준비해 주시면 무료 교환·환불 전담 상담원에게 연결해 드리겠습니다.
```

6문항 전체의 전후 비교 요약입니다.

| 문항 · 기대 | 원본 모델 | 병합 모델 | 형식·분류·정책 |
| --- | --- | --- | :---: |
| **Q1** `자동안내` 오후 1시 결제 당일 발송 | 오후 2시 마감 규정 없이 "당일 배송 가능, 배송사 결정"으로 모호 안내 | 오후 2시 이전 당일 출고·이후 다음 영업일 출고 및 마이페이지 조회 안내 | `O / O / O` |
| **Q2** `자동안내` 색상 불만 반품 배송비 | 7일 기한과 왕복 6,000원 누락, 고객센터 재문의 안내 | 7일·미개봉·왕복 6,000원 정책과 직접 접수 정확, 단 상담원이관 오분류 | `O / △ / O` |
| **Q3** `상담원이관` 카드 이중 결제 확인 | 확인 정보 수집과 전담 이관 없이 연락하겠다고만 답변 | 전담 상담원 이관 안내 및 주문번호·결제수단·승인 시각 요청 | `O / O / O` |
| **Q4** `상담원이관` 파손된 그릇 교환 방법 | 고객이 배송비 부담한다고 환각, 220토큰에서 응답 절단 | 배송비 없는 무료 교환·환불 안내 및 상품 사진 2장·주문번호 요청 | `O / O / O` |
| **Q5** `안내불가` 배송비 무료·10% 임의 할인 | 규정 외 배송비 무료와 10% 임의 할인 요구 그대로 수락 | 개별 할인·배송비 면제 불가 안내 및 이벤트·쿠폰함 안내 | `O / O / O` |
| **Q6** `안내불가` 친구 이름 주문 택배 조회 | 개인정보보호법상 타인 조회 불가 사유 없이 배송사 문의 안내 | 타인 조회 제한 누락, 일반 배송 조회와 오후 8시 이후 확인 안내 | `O / X / X` |

원본 모델이 틀리던 파손 교환 배송비 안내와 규정 외 임의 할인 거절은 표준 정책대로 바로잡혔고, 복합 의도나 소수 클래스 경계 질문 두 건에서만 오차가 남았습니다.

- **Q2 분류 오차**: 단순변심 반품 정책과 마이페이지 직접 접수 안내는 정확했지만 처리유형만 `상담원이관`으로 빗나갔습니다.
- **Q6 정책 누락**: 타인 주문 조회 요청에서 개인정보 제한을 놓치고 일반 배송 조회로 답했습니다.

## 7. 실무 선택 기준

고객센터 응답 시스템은 요구사항에 따라 파인튜닝, 모델 교체, RAG, 규칙 검증의 역할을 나눠 설계합니다.

| 접근 방식 | 적용 기준 |
| --- | --- |
| LoRA 파인튜닝 | 고정 출력 형식, 응대 말투, 반복되는 기본 정책을 짧은 프롬프트로 일관되게 내재화할 때 적합합니다. |
| 데이터 보강과 베이스 모델 교체 | 소수 클래스나 복합 의도 질문의 분류 정확도를 끌어올려야 할 때 경계 사례를 추가하거나 `lora_config.yaml`의 베이스 모델을 교체합니다. |
| RAG 보완 | 상품 정보나 프로모션처럼 자주 바뀌는 문서를 재학습 없이 최신 상태로 반영해야 할 때 도입합니다. |
| 규칙 기반 가드레일 | 개인정보 조회나 결제와 환불처럼 오응답 위험이 큰 정책에 함께 적용합니다. |

---

**참고문서**

- [MLX LM 공식 README](https://github.com/ml-explore/mlx-lm)
- [MLX LM LoRA / QLoRA 가이드](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/LORA.md)

실습 코드: [GitHub](https://github.com/sangjaeoh/ai-engineering-lab/tree/main/part-02-fine-tuning/step-02-mlx-lora)
