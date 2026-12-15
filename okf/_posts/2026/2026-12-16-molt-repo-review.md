---
type: "Repo Review"
title: "[Repo Review] MoLT — 프롬프트는 두 번 읽고 새 토큰은 한 번만 읽는 법"
description: "MoLT-KV가 프롬프트를 두 번 읽고 새 토큰은 한 번씩 처리하는 과정을 따라가며, 이전 토큰과 현재 층의 정보를 어디서 읽고 언제 캐시에 쓰는지 살펴봅니다."
date: "2026-12-16"
tags:
  - "Repo Review"
  - "Transformer"
  - "딥러닝"
  - "PyTorch"
resource: "https://github.com/hustvl/MoLT/tree/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5"
generated:
  by: "process:blog-review"
  at: "2026-12-16T06:02:08+09:00"
sources:
  - id: "github:hustvl/molt"
    resource: "https://github.com/hustvl/MoLT/tree/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5"
    title: "Mixture-of-Loops Transformer"
status: "stable"
year: "2026"
analyzed_at: "2026-12-16T05:59:41+09:00"
source_id: "hustvl/molt"
source_revision: "16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5"
source_title: "Mixture-of-Loops Transformer"
source_type: "repo"
source_url: "https://github.com/hustvl/MoLT/tree/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5"
visual_sources:
  - path: "/img/reviews/2026/molt-repo-review/hybrid-cache.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L145-L173"
    caption: "MoLT-KV의 2번 층이 이전 네 위치와 현재 토큰의 세 층을 함께 읽는 과정입니다."
---

## 여덟 토큰을 생성하는데 왜 일곱 번만 호출할까요?

MoLT 저장소의 사용 예제에는 짧은 요청이 하나 있습니다. 토큰 네 개를 주고, 가장 점수가 높은 토큰을 하나씩 골라 여덟 개를 더 붙여 달라는 요청입니다. 설정은 `num_loops=2`입니다. 같은 층들을 두 바퀴씩 돈다면 새 토큰 여덟 개에 열여섯 바퀴가 필요할까요? (출처: [저장소의 생성 예제](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_MOLT.md#L43-L72))

예제에서 고른 방식은 `mol_hybrid`입니다. 입력 네 개를 한꺼번에 두 바퀴 처리하면 **첫 번째로 붙일 토큰의 점수가 이미 나와 있습니다.** 그 토큰을 다시 모델에 넣는 건 두 번째 토큰의 점수가 필요할 때입니다. 마지막 토큰까지 고르면 바로 반환하므로 새 토큰을 처리하는 `mol_step`은 일곱 번만 호출됩니다. (출처: [생성 루프](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L453-L476))

여기까지는 첫 토큰을 언제 고르는지에 관한 이야기입니다. 그런데 왜 그 일곱 번은 매번 한 바퀴만 돌아도 될까요?

## 반복할 때 다음 바퀴에 무엇을 넘길까

Mixture-of-Loops Transformer(MoLT)는 같은 층 묶음인 **스택**을 반복해서 사용하면서, 앞서 계산한 정보 가운데 필요한 것을 어텐션으로 골라 읽는 모델입니다. 어텐션에서 키(K)는 지금 찾는 정보와 얼마나 관련 있는지 점수를 매기는 데 쓰이고, 값(V)은 그 점수에 따라 섞어 가져올 내용입니다. 이 둘을 저장해 두면 다음 토큰을 처리할 때 다시 읽을 수 있습니다. (출처: [MoLT 개요](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/README.md#L34-L36) · [어텐션 계산](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L222-L249))

반복을 연결하는 방법은 모델에 따라 달라집니다. 여기서 가장 중요한 차이는 **지금 읽는 토큰의 직전 바퀴 계산을 기다려야 하는가**입니다. (출처: [세 모델의 입력과 참조 범위](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_MOLT.md#L26-L37) · [생성 방식](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_MOLT.md#L82-L94))

| 모델 | 다음 바퀴의 시작점 | 생성할 때 쓰는 방식 |
| --- | --- | --- |
| MoLT-R | 직전 바퀴의 출력 | 고정 횟수 반복 |
| MoLT-KV | 원래 토큰 임베딩 | 고정 반복, MoL, MoL-Hybrid |
| U-MoLT | 인코더가 임베딩에서 다시 시작 | 세 방식 모두 지원 |

MoLT-R은 같은 위치의 이전 결과를 다음 바퀴의 입력으로 받습니다. 반면 MoLT-KV는 임베딩에서 다시 시작하고, 이전 바퀴의 기억을 읽을 때 **현재 위치보다 앞선 토큰만** 허용합니다. 다섯 번째 토큰을 계산할 때 첫 네 토큰의 기억이 준비돼 있으면 바로 시작할 수 있습니다. 이 규칙 덕분에 생성 일정을 바꿀 수 있습니다. 두 일정의 예측이 항상 같다는 보장은 없습니다. (출처: [반복 입력 분기](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L223-L239) · [생성 방식별 차이](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_MOLT.md#L114-L119))

## 코드의 입구는 어디일까요?

분석 기준은 [hustvl/MoLT의 커밋 16eac5a](https://github.com/hustvl/MoLT/tree/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5)입니다. 아래 경로는 `language_tasks/BlaGPT/`를 기준으로 합니다. 추론을 따라갈 때는 모델 이름과 같은 파일 한 곳만 보면 생성 루프를 놓치기 쉽습니다.

- `bla_gpt/molt.py`에서 MoLT-R과 MoLT-KV가 공유하는 층을 만듭니다. `generate`는 MoLT-R에 지원되지 않는 일정을 거른 뒤 공통 생성 함수를 부릅니다. (출처: [스택 구성](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L111-L130) · [생성 진입점](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L250-L263))
- `bla_gpt/u_molt.py`에 공통 생성 함수와 어텐션 구현이 있습니다. 지원되는 입력이면 저장소 루트의 `libs/mola_triton/`으로 계산을 넘기고, 일반 경로에서는 PyTorch 연산으로 점수를 계산합니다. (출처: [모듈 연결](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L16-L21) · [어텐션 분기](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L281-L293) · [디렉터리 안내](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_UMOLT.md#L13-L21))
- `tests/test_molt_decoding.py`에는 캐시 없이 계산하는 비교 경로가 있습니다. 생성된 문장이 그럴듯한지보다 캐시에 어떤 값이 남아야 하는지 먼저 확인할 수 있습니다. (출처: [캐시 검증](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/tests/test_molt_decoding.py#L176-L220))

## 네 토큰을 읽고 다섯 번째 토큰을 처리하기까지

### 1. 마지막 바퀴의 캐시를 그대로 두면 한 바퀴 전 기억이 남습니다

프롬프트 전체를 먼저 처리하는 단계를 프리필(prefill)이라고 합니다. 고정 반복 방식은 바퀴별로 각 층의 캐시를 따로 둡니다. 이 중 이전 바퀴의 기억을 읽도록 지정한 층을 **Loop KV 층**이라고 부릅니다. 두 바퀴를 도는 동안 이 층이 읽는 값은 다음처럼 바뀝니다. (출처: [바퀴별 캐시 할당과 채우기](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L216-L239) · [층별 분기](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L145-L160))

| 시점 | Loop KV 층이 읽는 순서 방향의 정보 |
| --- | --- |
| 첫 바퀴 | 해당 층의 입력으로 만든 앞 토큰들의 Local KV |
| 두 번째 바퀴 | 첫 바퀴의 최종 출력을 변환한 앞 토큰들의 Memory KV |
| 생성 시작 | 두 번째 바퀴의 최종 출력으로 다시 만든 Memory KV |

두 번째 바퀴에 **사용한** 기억은 첫 바퀴가 만든 것입니다. 이 상태에서 두 번째 바퀴의 캐시만 넘기면 첫 바퀴의 정보가 남습니다. 그래서 `prefill_mol_hybrid`는 마지막 바퀴의 층별 캐시를 가져온 뒤, Loop KV 층의 항목을 마지막 출력으로 새로 만든 값으로 덮어씁니다. 일반 층은 마지막 바퀴에서 만든 Local KV를 그대로 둡니다. (출처: [프리필 직후 캐시 교체](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L296-L306))

아래는 그 과정을 줄인 의사코드입니다. 각 층이 쓰는 변환은 다르며, 위치 정보와 구체적인 텐서 연산은 생략했습니다. (출처: [MoLT-KV 프리필 구현](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L297-L306))

```text
마지막_출력, 바퀴별_캐시 ← 프롬프트를 두 바퀴 처리
생성용_캐시 ← 바퀴별_캐시의 마지막 항목
각 Loop KV 층에 대해:
    생성용_캐시[층] ← 해당 층의 변환(마지막_출력 전체)
첫_점수 ← 어휘별 점수 계산(마지막_출력의 끝 위치)
반환 첫_점수, 생성용_캐시, 프롬프트 길이
```

여기서 네 위치의 출력 중 마지막 위치만 어휘별 점수로 바꿉니다. 반면 다음 계산에 필요한 기억은 네 위치 모두에 대해 만듭니다. 반환할 점수를 한 위치로 줄여도 캐시에 남겨야 하는 토큰은 네 개입니다.

### 2. 다섯 번째 토큰은 어디까지 볼 수 있을까요?

저장소 테스트에는 층이 세 개이고 0번과 2번 층만 Loop KV로 지정한 작은 MoLT-KV가 나옵니다. 이 설정으로 네 토큰 뒤에 다섯 번째 토큰을 넣는 경우를 따라가 보겠습니다. 토큰은 1부터, 층 번호는 코드처럼 0부터 셉니다. (출처: [테스트 모델](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/tests/test_molt_decoding.py#L11-L19) · [네 토큰 뒤에 이어 붙이는 테스트](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/tests/test_molt_decoding.py#L202-L220))

![2번 층이 이전 네 토큰의 Memory KV와 현재 토큰의 세 층에서 얻은 Local KV를 한 번에 비교하고, 계산이 끝난 뒤 새 기억을 추가합니다.]({{ '/img/reviews/2026/molt-repo-review/hybrid-cache.svg' | relative_url }})

MoLT-KV의 다섯 번째 토큰이 읽고 남기는 정보입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [층별 읽기](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L145-L173) · [캐시 갱신](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L269-L282))
{: .caption}

2번 층에서 어텐션의 한 헤드가 비교할 대상은 일곱 개입니다. 입력 순서를 따라가면 앞의 네 토큰이 보입니다. 같은 토큰을 계산한 층들을 따라가면 0번, 1번, 그리고 2번 층 자신의 입력에서 만든 Local KV가 보입니다. 이 경로는 `depth_sources="full"`일 때의 동작입니다. (출처: [기본 설정](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L43-L47) · [읽을 층 선택](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L116-L125) · [같은 위치의 KV 구성](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L161-L173))

그럼 다섯 번째 토큰이 자신을 이미 보고 있는 건 아닐까요? 2번 층에 들어온 입력은 지금 쓸 수 있습니다. 아직 계산하지도 않은 **이번 바퀴의 최종 출력**을 읽는 경로만 막혀 있습니다. 둘을 구분하면 앞 토큰만 읽는다는 규칙과 자기 층의 입력을 읽는다는 설명이 동시에 성립합니다.

### 3. 일곱 점수에 softmax를 한 번만 적용합니다

PyTorch 경로에서 `_joint_attention`은 앞 토큰들과 비교한 점수 네 개와 같은 위치의 층들과 비교한 점수 세 개를 이어 붙입니다. 그다음 softmax로 일곱 가중치의 합을 1로 맞춥니다. 예를 들어 일곱 점수가 모두 같다고 가정하면 앞 토큰 쪽은 전체 가중치의 4/7, 현재 토큰 쪽은 3/7을 받습니다. 실제 비중은 입력에 따라 달라집니다. 두 방향에 미리 절반씩 배정하는 단계가 없습니다. (출처: [점수 결합과 가중합](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L222-L249))

첫 토큰에는 앞 토큰이 없습니다. 여기서도 현재 층의 정보는 읽을 수 있습니다. 설정으로 층 방향의 참조마저 끈 경우를 위해 일반 구현에는 허용된 위치가 하나도 없는 행의 가중치를 0으로 만드는 처리도 있습니다. (출처: [참조 범위 설정](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_MOLT.md#L32-L37) · [빈 행 처리](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L244-L249))

### 4. 한 바퀴를 마친 다음에야 새 기억을 씁니다

`mol_step`은 새 토큰 하나를 받아 스택을 한 번 호출합니다. 일반 층은 각 층에서 곧바로 Local KV를 추가합니다. Loop KV 층의 Memory KV는 마지막 층까지 통과해 정규화한 출력으로 만듭니다. 이 값을 캐시에 붙인 뒤 다음 입력 위치를 한 칸 옮깁니다. 이렇게 다섯 번째 토큰은 여섯 번째 토큰부터 읽을 수 있는 과거가 됩니다. (출처: [스택 내부 갱신](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L145-L173) · [스택 이후 갱신](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L269-L282))

이제 첫 예제의 호출 수를 셀 수 있습니다. 같은 MoLT-KV에 네 토큰을 주고 여덟 토큰을 생성할 때, 공통 함수에서 프롬프트를 처리하는 부분과 이후의 호출을 나누면 다음과 같습니다. 표의 숫자는 코드에서 센 스택 통과 횟수입니다. (출처: [생성 분기](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L453-L476) · [고정 반복](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L223-L248) · [MoL과 하이브리드](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L269-L306))

| 일정 | 프롬프트 처리 | 이후 7번의 입력 | 합계 |
| --- | --- | --- | --- |
| 고정 2회 | 네 토큰 묶음 2회 | 매번 2회 | 16회 |
| MoL | 한 토큰씩 4회 | 매번 1회 | 11회 |
| MoL-Hybrid-2 | 네 토큰 묶음 2회 | 매번 1회 | 9회 |

네 토큰을 한꺼번에 읽는 한 바퀴와 한 토큰을 읽는 한 바퀴는 연산량이 다릅니다. 따라서 16회와 9회의 비율로 실행 시간이 얼마나 줄어들지 계산할 수는 없습니다.

### 5. 캐시가 제대로 바뀌었는지는 어떻게 확인할까요?

테스트는 첫 예측의 점수를 비교한 뒤 **캐시 안의 값까지** 들여다봅니다. 0번과 2번 층에는 마지막 출력에서 다시 계산한 Memory KV가 있어야 하고, 1번 층에는 고정 반복의 마지막 Local KV가 있어야 합니다. 첫 점수가 맞아도 캐시를 잘못 넘기면 그다음 예측부터 달라질 수 있기 때문입니다. 별도 테스트에서는 네 토큰의 프롬프트 뒤에 토큰을 세 차례 넣고 매 단계의 결과를 캐시 없이 계산한 기준값과 비교합니다. (출처: [투영값 검사](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/tests/test_molt_decoding.py#L176-L199) · [연속 입력 검사](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/tests/test_molt_decoding.py#L202-L220))

U-MoLT는 여기에 예측을 담당하는 디코더가 더 있습니다. 프리필의 마지막 디코더에서 질의는 끝 위치만 계산하지만, 나중에 읽을 디코더 KV는 프롬프트 전체에 대해 보존합니다. 그래서 같은 테스트에서도 디코더의 층별 캐시를 한 번 더 검사합니다. (출처: [U-MoLT 프리필](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L583-L597) · [디코더의 참조 범위](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_MOLT.md#L105-L112) · [추가 검사](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/tests/test_molt_decoding.py#L194-L196))

## 설치와 사용 예제 읽기

문서는 `language_tasks/BlaGPT/`에서 아래 명령으로 의존성을 설치하도록 안내합니다. PyTorch는 대상 환경에 맞는 빌드가 필요합니다. 이 리뷰에서는 설치와 실행 없이 코드를 읽었습니다. (출처: [설치 안내](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_UMOLT.md#L59-L75) · [의존성 목록](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/requirements-umolt.txt#L1-L5))

```bash
python -m pip install -r requirements-umolt.txt
```

본문의 생성 예제를 찾으려면 `README_MOLT.md`의 Direct use를 보면 됩니다. 작은 모델을 초기화해 임의의 토큰 ID를 넣으며, 학습된 체크포인트를 불러오는 단계는 없습니다. `temperature=0`은 각 단계에서 가장 높은 점수의 토큰을 택합니다. 기본 일정은 고정 반복이므로 하이브리드 예제는 `schedule="mol_hybrid"`와 `num_loops=2`를 함께 지정합니다. (출처: [사용 예제](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_MOLT.md#L39-L72) · [기본 일정](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/molt.py#L250-L254) · [토큰 선택](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L460-L470))

## 결과를 해석할 때 주의할 점

캐시는 요청 하나에 속하며 호출할 때마다 그 내용이 바뀝니다. 서로 다른 요청에 같은 상태를 이어 쓰면 앞 요청의 토큰이 남습니다. 생성 함수는 프롬프트와 생성 예정 길이의 합이 `block_size`를 넘으면 오류를 냅니다. (출처: [상태 사용 조건](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/README_MOLT.md#L114-L119) · [길이 검사](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/language_tasks/BlaGPT/bla_gpt/u_molt.py#L436-L449))

최상위 README에는 400B 토큰 학습 결과가 나오지만, 해당 규모의 전체 학습 절차는 이 커밋의 공개 예정 목록에 남아 있습니다. 또한 저장소 루트에서 별도 라이선스 파일을 확인하지 못했습니다. 공개된 코드를 재배포할 수 있는 범위는 별도로 확인해야 합니다. (출처: [공개 범위](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/README.md#L21-L28) · [저자 보고 결과](https://github.com/hustvl/MoLT/blob/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5/README.md#L34-L38) · [분석 시점의 파일 목록](https://github.com/hustvl/MoLT/tree/16eac5a8af0ebdc72d1b1a3e38ff8fa6ddea5ac5))

## 다음 토큰에 남길 것

첫 예제에서 여덟 개를 생성하는 데 새 토큰을 일곱 번만 넣는 이유는 프롬프트를 읽은 직후 첫 토큰을 고를 수 있기 때문입니다. 그 일곱 번에 한 바퀴씩만 쓰는 이유는 MoLT-KV가 이전 위치에서 끝낸 계산을 캐시에 남겨 두기 때문입니다. 이 두 결정을 이어 주는 지점이 프리필 직후입니다. 마지막 바퀴가 읽었던 기억을 마지막 바퀴가 만든 기억으로 바꾸는 순간, 다음 토큰에 필요한 준비가 끝납니다.

**이 글에서 다루지 못한 부분**

Triton 커널의 역전파와 성능, 대규모 학습 실험, U-MoLT의 학습 손실 구현은 분석 범위에서 제외했습니다. 테스트에서는 비교 대상과 조건만 확인했습니다.
