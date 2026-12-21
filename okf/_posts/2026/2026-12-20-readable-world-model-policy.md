---
type: "Paper Review"
title: "[Paper Review] 미로의 코드를 읽으면 강화학습 없이도 길을 찾을 수 있을까?"
description: "미로와 주방 시뮬레이터의 코드를 읽은 에이전트가 행동 규칙을 직접 작성하는 과정과 시행착오를 줄인 조건, 연속 제어에서의 한계를 살펴봅니다."
date: "2026-12-20"
tags:
  - "Paper Review"
  - "강화학습"
  - "머신러닝"
  - "AI Agent"
resource: "https://arxiv.org/abs/2611.34656v1"
generated:
  by: "process:blog-review"
  at: "2026-12-20T06:05:27+09:00"
sources:
  - id: "arxiv:2611.34656v1"
    resource: "https://arxiv.org/abs/2611.34656v1"
    title: "Do We Still Need Reinforcement Learning When We Can Read the World Model?"
    author: "Mingchao Zhang, Miduo Cui, Kangze He, Yuanjun Li, Dapeng Li, Ce Zhang, Chuanchen Luo, Xue Yan, Mingzhe Xing, Zhumin Chen, Hangyu Mao, Bin Zhang, Zhiwei Xu"
    last_modified: "2026-11-25T16:29:37Z"
status: "stable"
year: "2026"
analyzed_at: "2026-12-20T06:05:27+09:00"
doi: "10.48550/arXiv.2611.34656"
source_authors:
  - "Mingchao Zhang"
  - "Miduo Cui"
  - "Kangze He"
  - "Yuanjun Li"
  - "Dapeng Li"
  - "Ce Zhang"
  - "Chuanchen Luo"
  - "Xue Yan"
  - "Mingzhe Xing"
  - "Zhumin Chen"
  - "Hangyu Mao"
  - "Bin Zhang"
  - "Zhiwei Xu"
source_document_sha256: "a37d7b2219668c3bca0313179318fd8f474342c13e7d77d2ece96d23512d2143"
source_id: "2611.34656"
source_revision: "2611.34656v1"
source_title: "Do We Still Need Reinforcement Learning When We Can Read the World Model?"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.34656v1"
visual_sources:
  - path: "/img/reviews/2026/readable-world-model-policy/synthesis.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2611.34656v1#page=4"
    page: 4
    figure: "Figure 2"
    caption: "정책 합성과 온라인·오프라인 수정 과정. Zhang 외, Figure 2, PDF 4쪽, CC0 1.0, 원본 영역 발췌, 번역 없음."
  - path: "/img/reviews/2026/readable-world-model-policy/corner.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2611.34656v1#page=14"
    page: 14
    figure: "Figure 9"
    caption: "모서리에서 제동과 회전을 함께 수행하는 정책. Zhang 외, Figure 9, PDF 14쪽, CC0 1.0, 원본 영역 발췌, 번역 없음."
  - path: "/img/reviews/2026/readable-world-model-policy/fourrooms.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2611.34656v1#page=16"
    page: 16
    figure: "Figure 10"
    caption: "미로 생성 규칙으로 미관찰 칸을 해석하는 방법. Zhang 외, Figure 10, PDF 16쪽, CC0 1.0, 원본 영역 발췌, 번역 없음."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/NkxqBxtG3KM"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=NkxqBxtG3KM">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

미로에서 문을 하나 발견했습니다. 아직 가 보지 않은 벽 쪽에도 문이 있을까요? 미로를 만든 코드에 ‘이 벽에는 통로를 딱 하나 뚫는다’고 적혀 있다면, 굳이 그쪽까지 걸어가 보지 않아도 됩니다.

논문에 나온 FourRooms 실험이 딱 그렇습니다. 코딩 에이전트가 미로 생성 코드를 읽고 짠 프로그램과, 코드를 못 본 채 짠 프로그램이 모두 목적지에 도착했습니다. 성공률은 양쪽 모두 100%였습니다. 그런데 개발 검증 기록에서 한 판에 쓴 행동 수는 평균 **28.40회와 34.39회**였습니다. 같은 성공률 뒤에 숨은 여섯 걸음이 어디서 사라졌을까요? (출처: [그림 10](https://arxiv.org/pdf/2611.34656v1#page=16), [부록 D.4, 표 24](https://arxiv.org/pdf/2611.34656v1#page=36))

Mingchao Zhang 등의 [Do We Still Need Reinforcement Learning When We Can Read the World Model?](https://arxiv.org/abs/2611.34656v1)는 환경을 구현한 소스 코드를 읽을 수 있을 때, 과제마다 강화학습을 새로 해야 하는지 묻습니다. 2026년 11월 25일 제출된 v1의 본문 8개 장과 부록 5개를 살펴봤습니다.

| 원문 순서 | 따라갈 질문 |
| --- | --- |
| 1장 서론 → 2장 관련 연구 | 게임 규칙을 아는 것과 게임을 잘하는 것 사이에 무엇이 필요할까요? |
| 3장 정책 합성 → 4장 성능과 표본 효율 | 행동을 정하는 코드를 어떻게 쓰고, 얼마나 많은 시행착오를 거쳤을까요? |
| 5장 정책 분석 → 6장 소스 접근 비교 | 규칙을 읽은 흔적이 실제 행동에 남았을까요? |
| 7장 조건 변경 → 8장 논의와 결론 | 보상이나 시야가 줄고 지도가 달라져도 통할까요? |
| 부록 A–E | 평가 설정, 프롬프트, 추론 비용, 사례별 제작 기록, 정책 구현을 차례로 대조합니다. |

## 핵심 기여와 혁신성

강화학습(RL)에서 **정책**은 지금까지 본 정보를 바탕으로 다음 행동을 고르는 방법입니다. 열쇠를 주워 문을 열고 목표에 도착해야 비로소 점수를 주는 게임이라면, 처음에는 열쇠를 줍는 행동이 얼마나 중요한지 알아내는 데만 많은 시도가 필요할 수 있습니다.

그런데 개발자가 작성한 시뮬레이터에는 대개 어떤 열쇠가 어떤 문을 여는지 이미 적혀 있습니다. 연구진은 코딩 에이전트에게 그 규칙을 읽히고, 관찰이 들어올 때마다 행동을 돌려주는 **프로그램 자체를 작성**하게 했습니다. 이를 PS-RWM(Policy Synthesis with Readable World Models)이라 부릅니다. 완성한 프로그램은 대규모 언어 모델(LLM)을 다시 호출하지 않고도 한 판을 끝까지 진행합니다. (출처: [1장](https://arxiv.org/pdf/2611.34656v1#page=1), [3장](https://arxiv.org/pdf/2611.34656v1#page=4))

이 논문에서 특히 눈여겨본 대목은 비교 대상을 한 번 더 바꾼 점입니다. 강화학습과 코딩 에이전트를 비교한 뒤, **같은 코딩 에이전트에게서 환경 소스 코드만 빼고** 다시 정책을 만들게 했습니다. 이 두 번째 비교가 있어야 코드를 잘 짜는 모델의 능력과 환경의 구현을 미리 읽는 이득을 구분해 볼 수 있습니다. (출처: [6장](https://arxiv.org/pdf/2611.34656v1#page=15), [부록 A.3](https://arxiv.org/pdf/2611.34656v1#page=29))

## 기술적 세부사항

연구진이 말하는 ‘읽을 수 있는 세계 모델’은 여기서는 시뮬레이터의 구현입니다. 어떤 행동을 하면 상태가 어떻게 바뀌는지, 무엇을 관찰할 수 있는지, 언제 보상을 받고 언제 게임이 끝나는지를 코드에서 확인할 수 있습니다. 이 규칙들로 좋은 정책을 만들 때 목표는 다음과 같습니다. (출처: [3.1절과 정의 1](https://arxiv.org/pdf/2611.34656v1#page=4))

```math
J_{\mathcal{E}}(\boldsymbol{\pi}) =
\mathbb{E}\!\left[\sum_{t=0}^{T-1}\gamma^{t} r_t\right]
```

$`\mathcal{E}`$는 환경, $`\boldsymbol{\pi}`$는 그 안에서 행동하는 모든 에이전트의 정책을 모은 것입니다. 한 판이 $`T`$단계라면 시점 $`t`$에 받은 보상 $`r_t`$에 할인율 $`\gamma`$를 시점만큼 거듭제곱해 곱한 뒤 더합니다. 할인율이 0과 1 사이라면 같은 점수도 빨리 얻을수록 값이 큽니다. 바깥의 기댓값은 시작 위치나 게임 전개가 달라질 때 이 합이 평균적으로 얼마나 될지를 뜻합니다.

목표를 정하는 식과 실험 성적표는 쓰임이 다릅니다. 전투에서는 이긴 판의 비율, 미로에서는 성공한 판의 비율, 연속 제어에서는 한 판의 누적 보상 등을 봅니다. 여기에 **그 수준에 도달할 때까지 환경을 몇 번 움직였는가**라는 개발 비용 지표가 따로 붙습니다. (출처: [표 1](https://arxiv.org/pdf/2611.34656v1#page=6), [표 4](https://arxiv.org/pdf/2611.34656v1#page=9))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

온라인 강화학습은 행동을 시도하고 그 결과를 모으며, 오프라인 강화학습은 누군가 이미 남긴 기록으로 정책을 배웁니다. 전자에는 새로 시도하는 비용이 들고 후자는 기록에 어떤 상황이 들어 있는지가 중요합니다. 환경의 반응을 예측하는 세계 모델을 두면 실제로 움직이기 전에 후보 행동을 미리 비교할 수 있습니다. (출처: [1장](https://arxiv.org/pdf/2611.34656v1#page=1))

저자들은 여기서 한 걸음 더 나아갑니다. 미로를 만드는 함수에는 길을 내는 규칙이 있지만 출구를 찾는 방법까지 적혀 있지는 않습니다. 그 사이를 코딩 에이전트가 채울 수 있을까요? 환경과 상호작용하는 목적도 달라집니다. 먼저 규칙을 코드로 옮겨 둔 뒤 그 코드가 어디서 잘못되는지 찾아 고칠 수 있습니다. (출처: [서론의 연구 질문](https://arxiv.org/pdf/2611.34656v1#page=2))

### 📖 **Chapter 2: Related Work**

**2.1 World Models for Decision-Making.** AlphaZero는 이미 아는 게임 규칙을 탐색에 활용하면서 강화학습으로 정책을 개선합니다. Dreamer 계열은 학습한 세계 모델 안에서 상상한 경험을 정책 학습에 씁니다. WorldCoder는 경험에서 환경의 작동 방식을 프로그램으로 복원하고 그 위에서 계획을 세웁니다. 이번 연구에서는 처음부터 환경 프로그램이 주어지고 코딩 에이전트가 행동을 결정할 프로그램을 만듭니다. (출처: [2.1절](https://arxiv.org/html/2611.34656v1#S2.SS1))

**2.2 LLMs for Decision-Making.** 언어 모델은 행동 계획을 제안하거나, 실행 결과를 읽고 계획을 바꾸거나, 강화학습에 쓸 보상 함수를 작성할 수 있습니다. Code as Policies처럼 실행할 동작을 코드로 만든 선행 연구도 있습니다. 이번 논문은 다양한 과제에서 정책을 만드는 데 든 경험의 양을 세고, 환경 소스 접근을 허용했을 때 생성된 규칙이 어떻게 변했는지 조사합니다. (출처: [2.2절](https://arxiv.org/html/2611.34656v1#S2.SS2))

### 📖 **Chapter 3: Policy Synthesis from Readable World Models**

**3.1 Problem Formulation.** 미로 전체의 실제 상태와 플레이어가 지금 보는 칸은 다릅니다. 플레이어는 보이는 칸과 이전 행동을 기억해 다음 행동을 정합니다. 여러 명이 함께 움직이는 환경에서는 각자 결정을 내리고, 그 행동들이 모여 다음 상태를 만듭니다. 소스 코드를 읽는 권한은 정책을 만드는 시점에 주어집니다. 완성한 정책이 매번 정답 지도를 들여다볼 수 있는 것은 아닙니다. (출처: [3.1절](https://arxiv.org/html/2611.34656v1#S3.SS1))

![환경 소스에서 정책 코드를 작성하고 온라인 실행 또는 오프라인 기록으로 수정한 뒤 선택한 정책을 평가하는 과정]({{ '/img/reviews/2026/readable-world-model-policy/synthesis.png' | relative_url }})

초안을 고칠 때 온라인에서는 실행 결과를, 오프라인에서는 기존 기록을 씁니다. (출처: [Zhang 외, 그림 2, PDF 4쪽](https://arxiv.org/pdf/2611.34656v1#page=4) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · 원본 영역 발췌, 번역 없음)
{: .caption}

**3.2 Policy Construction and Refinement.** 그림에서 가운데에 있는 정책 코드는 조건문일 수도 있고, 기록에서 학습한 회귀 모델을 호출할 수도 있습니다. 온라인에서는 실행하다 막힌 위치와 그때 선택한 행동을 조사합니다. 오프라인에서는 높은 점수를 받은 기록의 행동과 후보 프로그램의 예측이 일치하는지 살필 수 있습니다. 그 일치율만으로 새 프로그램이 직접 움직일 때의 점수를 알 수는 없습니다. (출처: [3.2절](https://arxiv.org/html/2611.34656v1#S3.SS2))

아래는 논문의 정책 제작과 평가 절차를 구분해 옮긴 **의사코드**입니다.

```text
첫 후보 ← 환경 구현과 과제 설명을 읽고 정책 작성
개발 예산 안에서 후보를 검토한다
    온라인이면 후보를 실행하고 궤적과 점수를 기록한다
    오프라인이면 고정된 기록에서 후보의 행동을 분석한다
    개발 근거를 토대로 다음 후보를 만든다
개발 중 가장 좋은 평가를 받은 후보를 고정한다
별도 평가에서는 고정한 프로그램만 호출해 행동을 받는다
```

**3.3 Evaluation Protocol.** 평가자는 개발 중간 버전과 최종 버전을 별도 난수 시드로 시험합니다. 시작 조건 등을 정하는 시드를 분리하고 그 결과를 코딩 에이전트에게 돌려주지 않습니다. 이때 쓴 환경 단계는 개발 비용에서 빠집니다. 반대로 정책을 고치기 위해 실행한 실패한 시도는 비용에 들어갑니다. (출처: [3.3절](https://arxiv.org/html/2611.34656v1#S3.SS3), [4.1절](https://arxiv.org/html/2611.34656v1#S4.SS1))

### 📖 **Chapter 4: Policy Performance and Sample Efficiency**

**4.1 Experimental Setup.** 실제 합성 실험은 Codex에 `gpt-6-astra`를 연결해 추론 강도를 `max`로 두고 설정별로 세 번 독립 실행했습니다. 온라인에서는 예비 시험과 실패까지 합쳐 처음 1,600회 시도 안에서 100판을 모두 마친 개발 검증 중 성적이 가장 높은 버전을 선택합니다. 여기서 한 판과 한 단계는 단위가 다릅니다. 미로 한 판에서 30번 움직이면 환경은 30단계를 진행합니다. (출처: [4.1절](https://arxiv.org/pdf/2611.34656v1#page=6))

| 온라인 과제 | 측정값 | 환경 모델을 직접 쓰지 않는 비교군 | 환경 모델을 쓰는 비교군 |
| --- | --- | --- | --- |
| SMAC, 스타크래프트 협동 전투 | 승률 | QMIX | MBVD |
| MPE, 여러 개체의 협동 | 누적 보상 | MAPPO | SeqWM |
| MiniGrid, 격자 세계 | 성공률 | DQN | DreamerV3 |
| Box2D, 착륙과 보행 | 누적 보상 | PPO | DreamerV3 |

**4.2 Overall Policy Performance.** 온라인 과제 16개 중 15개에서 PS-RWM이 표의 세 번째 열에 있는 비교군보다 높은 평균 성적을 기록했습니다. 마지막 열까지 포함하면 결과가 달라집니다. MPE의 Speaker–Listener에서는 SeqWM이, Box2D의 두 BipedalWalker 과제에서는 DreamerV3가 앞섰습니다. (출처: [그림 3](https://arxiv.org/pdf/2611.34656v1#page=7))

오프라인 D4RL의 Maze2D 세 과제 평균 정규화 점수는 PS-RWM 176.9, CQL 62.0이었습니다. 이 점수는 백분율이 아니어서 100을 넘길 수 있습니다. 반면 정밀한 연속 동작이 필요한 MuJoCo 이동과 Adroit 조작에서는 상대적으로 약했습니다. 지시를 따라 물체를 찾는 BabyAI에서는 시범을 한 건도 제공하지 않은 조건에서도 여섯 과제 모두 성공률 100%를 기록했습니다. 여기서도 환경 구현은 볼 수 있었습니다. (출처: [표 2](https://arxiv.org/pdf/2611.34656v1#page=8), [표 3](https://arxiv.org/pdf/2611.34656v1#page=9))

**4.3 Sample Efficiency.** 다음은 목표에 처음 도달한 시점까지의 **환경 단계 수**입니다. 괄호는 세 번 중 성공한 횟수이고 평균은 성공한 실행만 대상으로 계산했습니다. (출처: [표 4 발췌](https://arxiv.org/pdf/2611.34656v1#page=9))

| 과제와 목표 | 모델 프리 RL | 모델 기반 RL | PS-RWM |
| --- | ---: | ---: | ---: |
| DoorKey 성공률 80% | DQN 미도달 (0/3) | DreamerV3 400,000 (3/3) | 1,789 (3/3) |
| FourRooms 성공률 80% | DQN 미도달 (0/3) | DreamerV3 3,100,000 (3/3) | 3,651 (3/3) |
| 8m_vs_9m 승률 80% | QMIX 490,910 (3/3) | MBVD 320,452 (3/3) | 27,413 (2/3) |
| BipedalWalker 보상 170.72 | PPO 633,333 (3/3) | DreamerV3 2,166,667 (3/3) | 529,773 (3/3) |

DoorKey에서 DreamerV3의 단계 수를 PS-RWM의 단계 수로 나누면 약 224배입니다. 그런데 BipedalWalker에서 PPO와 같은 방식으로 비교하면 약 1.2배입니다. 같은 코드 합성 방식도 어떤 환경을 선택하느냐에 따라 절약하는 경험의 양이 크게 달라집니다.

오프라인에서는 HalfCheetah 기록의 1%인 10개 궤적, 즉 상태 전이 1만 건으로도 Matérn 커널 릿지 회귀를 써서 관찰에서 행동을 예측했습니다. 정규화 점수는 41.03으로, 그 궤적들의 평균 40.886에 가까웠습니다. 과제별 강화학습 없이 정책을 만든다는 말에는 이처럼 기존 기록에 통계 모델을 맞추는 경우도 포함됩니다. (출처: [4.3절과 표 5](https://arxiv.org/pdf/2611.34656v1#page=10))

### 📖 **Chapter 5: Understanding Synthesized Policies**

**5.1 Decision-Making Mechanisms.** 스타크래프트 전투에서 승패 말고도 살펴볼 수 있는 숫자가 있습니다. 아군 중 몇 명이 살아남았을까요? SMAC 지도 네 개의 평균 아군 사망률은 QMIX 84.45%, PS-RWM 34.80%였습니다. 전투 하나의 행동 기록을 펼치면 원거리 유닛인 추적자는 공격 사이에 뒤로 물러나고, 근접 유닛인 광전사 다섯은 16~25단계에 같은 적을 집중 공격합니다. 한편 Maze2D에서는 목표 지점에 들어간 뒤에도 그 안에 머무르는 동작이 중요합니다. (출처: [표 6](https://arxiv.org/pdf/2611.34656v1#page=10), [그림 5·6](https://arxiv.org/pdf/2611.34656v1#page=11))

**5.2 Interpretability of Synthesized Policies.** 어떻게 광전사 다섯이 같은 적을 골랐을까요? 각자 보이는 적의 거리와 체력, 보호막을 같은 규칙으로 따져 목표를 정합니다. 적이 사정거리 안에 있으면 공격하고 밖에 있으면 접근합니다. 각 유닛이 같은 우선순위를 쓰면 개별 결정도 한곳에 모일 수 있습니다. (출처: [목록 1](https://arxiv.org/pdf/2611.34656v1#page=12))

미로에서의 마지막 동작도 코드로 읽을 수 있습니다. 아래는 `maze2d-large`의 마지막 경유지에서 쓰는 계산을 옮긴 **의사코드**입니다. 현재 속도가 원하는 속도보다 너무 빠르면 속도 오차가 진행 방향과 반대로 생깁니다. 목표를 지나치면 목표 방향까지 뒤집혀 제동을 겁니다. (출처: [목록 2](https://arxiv.org/pdf/2611.34656v1#page=12))

```text
d ← 목표 중심까지 남은 거리
목표 속력 ← min(최대 속력, 위치 이득 × d)
목표 속도 ← (목표 위치 − 현재 위치) × 목표 속력 / max(d, 10⁻¹²)
각 축의 명령 ← 속도 이득 × (목표 속도 − 현재 속도) + 항력 보정 계수 × 현재 속도
반환값 ← 축별 허용 범위로 제한한 명령
```

**5.3 Policy Evolution through Feedback.** 온라인 보행 과제에서는 몸통이 발보다 너무 앞서 넘어지는 장면을 보고, 두 규칙의 전진 속도 임곗값을 0.29에서 0.22로 낮췄습니다. 그러면 낮은 속도에서도 지지하는 쪽 무릎의 목표 각도가 더 빨리 커지고 다리를 바꾸는 시점이 앞당겨질 수 있습니다. 그림 8의 수정 버전은 해당 시범 실행에서 1,600단계까지 버텼습니다. (출처: [그림 7](https://arxiv.org/pdf/2611.34656v1#page=13), [그림 8](https://arxiv.org/pdf/2611.34656v1#page=14))

![U자 미로 오른쪽 위 모서리에서 처음에는 수직으로 감속만 하고 수정 뒤에는 왼쪽 가속과 감속을 동시에 적용하는 예]({{ '/img/reviews/2026/readable-world-model-policy/corner.png' | relative_url }})

가운데는 멈추기를 기다리고 오른쪽은 제동과 회전을 함께 시작합니다. (출처: [Zhang 외, 그림 9, PDF 14쪽](https://arxiv.org/pdf/2611.34656v1#page=14) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · 원본 영역 발췌, 번역 없음)
{: .caption}

오프라인 U자 미로의 초록색 점은 위쪽으로 속도 2.70으로 움직입니다. 처음에는 속도가 1.10 미만으로 떨어질 때까지 기다렸습니다. 수정 뒤에는 회전 위치에 도착했고 예상 정지 범위가 통로 안에 들어오면 감속하면서 왼쪽으로 힘을 줍니다. 나중에 같은 상태에서 평가해 보니 목표에 들어가기까지 걸린 단계가 167에서 99로 줄었습니다. 이 기록은 한 모서리에서 출발한 두 버전의 비교입니다. (출처: [5.3절](https://arxiv.org/pdf/2611.34656v1#page=14))

### 📖 **Chapter 6: The Role of Readable World Models**

**6.1 With vs. Without Readable World Models.** 이번에는 두 조건 모두 같은 종류의 코딩 에이전트가 프로그램을 만듭니다. 온라인에서는 과제 설명, 입출력 명세, 개발용 실행 피드백을 양쪽에 주고 한쪽에만 환경 소스를 추가했습니다. 오프라인 Kitchen에서는 고정된 시범 기록과 목표, 입출력 규칙이 공통입니다. 다음은 세 번의 독립 실행 평균과 표본 표준편차입니다. (출처: [표 7](https://arxiv.org/pdf/2611.34656v1#page=15), [표 8](https://arxiv.org/pdf/2611.34656v1#page=16), [부록 A.3](https://arxiv.org/pdf/2611.34656v1#page=29))

| 과제와 지표 | 소스 미제공 | 소스 제공 |
| --- | ---: | ---: |
| FourRooms 성공률(%) | 100.00 ± 0.00 | 100.00 ± 0.00 |
| 바람 없는 LunarLander 누적 보상 | 291.38 ± 2.19 | 289.60 ± 1.29 |
| BipedalWalker 누적 보상 | 236.03 ± 79.24 | 295.62 ± 7.63 |
| Kitchen Partial 정규화 점수 | 40.92 ± 12.88 | 96.17 ± 2.84 |
| Kitchen Partial 네 과업 모두 완료한 비율(%) | 3.00 ± 5.20 | 92.33 ± 5.69 |

**6.2 How World Model Access Changes Policy Synthesis.** 첫 문단의 미로로 돌아가 보겠습니다. 아래 그림에서 주황색으로 표시한 네 칸은 플레이어 시야 밖에 있습니다. 그런데 시야 안에서 이미 통로 하나를 봤습니다.

![FourRooms에서 현재 시야와 한 벽에 통로가 하나뿐이라는 규칙을 이용해 보이지 않는 네 칸을 벽으로 추론한 과정]({{ '/img/reviews/2026/readable-world-model-policy/fourrooms.png' | relative_url }})

같은 관찰에서 주황색 칸을 위쪽 프로그램은 벽으로, 아래쪽은 미확인 칸으로 둡니다. (출처: [Zhang 외, 그림 10, PDF 16쪽](https://arxiv.org/pdf/2611.34656v1#page=16) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · 원본 영역 발췌, 번역 없음)
{: .caption}

미로 생성 규칙을 안다면 그 벽의 나머지 칸을 탐색 후보에서 빼면 됩니다. 구현을 못 본 프로그램은 확인한 칸과 미확인 칸의 경계를 따라가며 지도를 채웁니다. 저자들이 그림에 사용한 두 사례는 **처음 보인 장면이 같고 실제 전체 지도는 다릅니다**. 한 화면에 두 프로그램의 해석을 옮겨 놓은 이유입니다. (출처: [부록 D.4](https://arxiv.org/pdf/2611.34656v1#page=36))

Kitchen에서는 같은 원리가 과거 데이터를 분류하는 데 쓰입니다. 시범 두 개가 60번째 단계에서 같은 점수를 냈지만 이후 하나는 버너를, 다른 하나는 주전자를 움직입니다. 구현에서 각 물체의 완료 조건을 찾아 기록에 대입하면 어느 구간이 주전자 동작인지 구분할 수 있습니다. 점수가 같다는 이유로 두 구간을 한데 섞지 않아도 됩니다. (출처: [6.2절](https://arxiv.org/pdf/2611.34656v1#page=16), [목록 3·4](https://arxiv.org/pdf/2611.34656v1#page=37))

### 📖 **Chapter 7: Policy Synthesis under Challenging Conditions**

**7.1 Sparse-Reward Environments.** 중간 점수를 없애고 마지막에만 결과를 알려주면 어떨까요? SMAC 네 지도에서 QMIX는 희소 보상 조건의 승률이 모두 0%였습니다. PS-RWM은 세 지도에서 100%였지만 `8m_vs_9m`에서는 중간 보상을 줬을 때 85.33%에서 55.67%로 떨어졌습니다. 오프라인 `maze2d-large`의 한 사례에서는 양의 보상이 붙은 전이가 1% 미만이어도 이동 기록을 이용해 속도 제어 규칙을 만들 수 있었습니다. (출처: [표 9와 7.1절](https://arxiv.org/pdf/2611.34656v1#page=17))

**7.2 Partial Observability.** FourRooms 정책이 받는 시야를 7×7칸에서 5×5칸으로 바꾸면 기존 프로그램의 성공률은 1%까지 내려갔습니다. 오히려 전체 지도를 주어도 11.33%였습니다. 입력을 해석하는 방식이 맞지 않았기 때문입니다. 추가 실행 없이 한 차례 코드를 수정하자 각각 98.67%와 100%로 돌아왔습니다. 반면 SMAC에서는 보이는 범위만 달라져도 주변 유닛에 의존하던 규칙이 흔들렸고, 고친 뒤 오히려 점수가 떨어지는 사례도 있었습니다. (출처: [표 10](https://arxiv.org/pdf/2611.34656v1#page=18))

BabyAI의 GoToSeq에서는 각 시야에 맞춰 정책을 따로 만들었습니다. 7×7과 3×3에서 성공률은 모두 100%였지만 평균 길이는 60.2단계에서 135.8단계로 늘었습니다. 여기서도 성공률만 보면 더 좁은 시야로 길을 찾느라 들인 수고가 가려집니다. (출처: [표 11](https://arxiv.org/pdf/2611.34656v1#page=19))

**7.3 Generalization to Environment Variations.** 장애물을 피하는 MiniGrid 정책을 무작위 6×6 맵으로 옮기면 성공률이 15.33%였고, 한 번 수정하자 100%가 됐습니다. SMAC에서는 유닛 수 변화로 관찰 형식이 달라져 원래 코드가 실행되지 않았습니다. 한 번 고치면 실행은 됐지만 10 대 11 전투에서 승률 94.33%, 27 대 30에서는 0%였습니다. 입력을 맞추는 일과 전술이 통하는 일은 별개였습니다. (출처: [표 12](https://arxiv.org/pdf/2611.34656v1#page=20))

### 📖 **Chapter 8: Discussion and Conclusion**

저자들은 규칙을 직접 살필 수 있는 시뮬레이터나 소프트웨어 환경, 실제 시스템을 가상으로 재현한 디지털 트윈에 주목합니다. 구현과 실제 환경의 차이, 정밀한 연속 제어, 환경별 가정에 의존하는 코드, 코딩 에이전트의 계산 비용도 함께 짚습니다. 합성한 초기 전략을 강화학습으로 개선하는 조합도 제안합니다. 불완전하거나 불확실한 세계 모델에서 상호작용 피드백으로 정책의 신뢰성을 높이는 일은 후속 연구로 남겼습니다. (출처: [8장](https://arxiv.org/html/2611.34656v1#S8))

### 📖 **Chapter A: Experimental Setup and Evaluation**

**A.1 Online Experimental Setup.** 시나리오별로 한 판의 길이와 개발 목표가 다릅니다. SMAC에서는 여러 유닛이 동시에 결정한 한 차례를 환경 한 단계로 셉니다. QMIX와 MBVD의 예산은 약 200만 단계이고 나머지 온라인 비교군은 기본 1천만 단계입니다. 다섯 개체가 나오는 Spread의 SeqWM 비교는 800만 단계에서 잘랐습니다. Box2D는 훈련 중 보상을 10만 단계씩 묶고 최근 최대 다섯 구간을 평균 냈습니다. (출처: [표 13·14](https://arxiv.org/pdf/2611.34656v1#page=27))

**A.2 Offline Experimental Setup.** HalfCheetah는 궤적 번호를 한 번 섞은 뒤 앞에서부터 10개, 100개, 300개, 1천 개를 골라 작은 표본이 큰 표본에 포함되게 했습니다. BabyAI 전체 자료 실험은 과제당 시범 2천 건을 쓰고, 시범 수를 바꾸는 실험은 별도의 1천 건에서 뽑았습니다. 시범 수가 0일 때 데이터 요약도 제공하지 않았습니다. 표 2의 기존 D4RL 비교 점수는 선행 연구에서 가져왔고 BabyAI와 HalfCheetah 데이터 효율 비교는 저자들이 다시 실행했습니다. (출처: [표 15·16](https://arxiv.org/pdf/2611.34656v1#page=28), [A.2.3절](https://arxiv.org/pdf/2611.34656v1#page=29))

**A.3 With and Without Readable World Model Access.** 온라인 두 조건의 프로그램에는 현재 시나리오 이름과 경과 단계 필드를 주지 않습니다. SMAC에서는 각 유닛이 자기 관찰, 가능한 행동 표시, 직전 행동을 받습니다. Kitchen에서는 물체별 목표 좌표와 판정 임곗값 등의 구현 정보가 개발 때 차이를 만들고 최종 시험은 같은 시드 100개를 씁니다. (출처: [표 17과 A.3.2절](https://arxiv.org/pdf/2611.34656v1#page=29))

**A.4 Settings for Challenging Conditions.** SMAC에서 피해와 처치에 주던 중간 보상을 빼는 것과 반대로 DoorKey에는 중간 보상을 추가했습니다. 원래 목표에 도착해야 점수를 받던 게임입니다. 아래 식은 열쇠, 문, 최종 목적지에 차례로 가까워지는 일을 점수로 바꿉니다. (출처: [A.4.1절](https://arxiv.org/pdf/2611.34656v1#page=30))

```math
r_t^{\mathrm{dense}} = r_t^{\mathrm{sparse}} + 0.99\Phi(s_{t+1})-\Phi(s_t),
\qquad \Phi(s)=-\frac{k+\min(d/14,1)}{3}
```

기존 보상에 다음 상태의 잠재값을 0.99배 한 뒤 현재 상태의 잠재값을 뺀 차이를 더합니다. $`k`$는 열쇠를 얻기 전 2, 문을 열기 전 1, 연 뒤 0이고 $`d`$는 해당 목표까지 가로와 세로 거리의 합입니다. 목표까지 14칸 이내에서는 거리가 줄수록 잠재값이 커집니다. 에피소드가 실제로 끝나면 잠재값을 0으로 두고, 시간 제한으로 잘린 경우에는 그대로 유지합니다. LunarLander에서는 희소 보상으로 바꾸면 종료 결과에 따라 +100, −100 또는 시간 초과 0을 줍니다. 기존 중간 점수를 더한 총점과는 척도가 다릅니다. 이어 시야 크기와 전투 인원, 지도 크기 등을 바꾸는 조건을 구체화합니다. (출처: [A.4.1–2절](https://arxiv.org/pdf/2611.34656v1#page=30), [표 18·19](https://arxiv.org/pdf/2611.34656v1#page=31))

### 📖 **Chapter B: Prompts and Policy Interfaces**

**B.1 Online Policy Synthesis.** 에이전트가 받은 지시에는 온라인 실험 중 모델을 학습하거나 과제에 맞춰 학습된 가중치를 불러오지 말라는 조건이 있습니다. 개선 가능성이 보이면 먼저 수십 판을 돌리고 유망할 때 같은 버전으로 총 100판을 채웁니다. 몇 판에서 우연히 좋은 결과가 나와도 그 상태로 최종 제출할 수 없습니다. (출처: [B.1절](https://arxiv.org/pdf/2611.34656v1#page=31))

**B.2 Offline Policy Synthesis: A Representative Maze2D Example.** 오프라인에서는 과제 명세서가 읽을 수 있는 소스와 데이터를 정합니다. 실행 규약에는 현재 위치와 속도, 단계 번호, 직전 보상 등의 입력과 두 축에 각각 −1에서 1 사이의 값을 반환하는 출력이 명시됩니다. 연구 기록에는 읽은 전이 수, 증거, 가설, 채택하거나 기각한 변경을 남깁니다. 고정한 프로그램에는 실행에 필요한 계수나 참조 벡터를 담을 수 있지만 원래 데이터셋을 다시 열 수는 없습니다. (출처: [B.2절](https://arxiv.org/pdf/2611.34656v1#page=32))

**B.3 Interaction-Free One-Round Revision.** 7장에서 ‘한 번 고쳤다’는 말의 범위도 여기서 정합니다. 기존 정책과 새 조건 설명, 환경 코드만 보고 한 번 수정합니다. 새 조건에서 점수를 먼저 받아 본 뒤 다시 고칠 기회가 없습니다. (출처: [B.3절](https://arxiv.org/pdf/2611.34656v1#page=32))

### 📖 **Chapter C: Token Usage and Inference Cost**

**C.1 Accounting Method.** 환경 단계가 줄어든 만큼 총비용도 줄었는지 궁금하다면 부록 C를 볼 차례입니다. 논문이 적용한 토큰 단가로 계산한 추론 비용은 다음과 같습니다. (출처: [C.1절](https://arxiv.org/pdf/2611.34656v1#page=33))

```math
\mathrm{Cost}_{\mathrm{USD}}=\frac{10(I-H)+H+50O}{10^6}
```

전체 입력 토큰 $`I`$에는 캐시에서 재사용한 $`H`$가 들어 있습니다. 그래서 새 입력에만 100만 개당 10달러를 적용하고 캐시 입력에는 1달러를 적용합니다. 추론 토큰을 포함한 출력 $`O`$는 같은 단위로 50달러입니다.

**C.2 Online Experiments.** 온라인 비용은 처음 목표에 도달한 시점 대신 시도 한도 안에서 마지막으로 100판 검증을 마친 시점까지 누적합니다. MiniGrid의 시나리오당 평균은 소스 제공 시 0.91달러, 미제공 시 0.47달러였습니다. SMAC에서는 순서가 바뀌어 각각 17.13달러와 18.55달러였습니다. (출처: [표 20](https://arxiv.org/pdf/2611.34656v1#page=33))

**C.3 Offline Experiments.** 기존 기록만 읽고 정책을 만든 실험에서도 추론 비용이 발생합니다. 시나리오당 추정 평균은 BabyAI 3.09달러, Maze2D 6.28달러, Kitchen 7.37달러입니다. 표에 나온 금액의 범위는 정책을 만든 코딩 에이전트의 토큰 비용입니다. (출처: [표 21](https://arxiv.org/pdf/2611.34656v1#page=33))

### 📖 **Chapter D: Policy Construction Case Studies**

**D.1 Hopper: Defining the Behavior to Learn.** 같은 데이터에서 어떤 행동을 본보기로 삼을지부터 결과가 갈렸습니다. A는 400단계 이상 이어지고 평균 보상이 2.5 이상인 구간에서 4만 8천 건을 뽑았습니다. B는 고르게 뽑은 표본 6천 건에 이후 최대 100단계의 보상을 고려한 표본 1만 8천 건을 더했습니다. 같은 시드 100개에서 정규화 점수는 A 45.81, B 12.52였습니다. 두 프로그램은 회귀 방식도 달라 이 차이 전체를 표본 선정에만 돌릴 수 없습니다. (출처: [표 22](https://arxiv.org/pdf/2611.34656v1#page=34))

**D.2 Walker2d: Choosing Which Errors Govern Selection.** 높은 보상을 기록한 상태에서 행동 예측의 평균제곱오차는 0.0858에서 0.0727로 줄었습니다. 하지만 거의 멈춰 있는 상태를 따로 확인하자 0.3227에서 0.3763으로 커졌습니다. 최종 프로그램의 정규화 점수는 3.72였습니다. 저자들은 실제로 어느 방향으로 움직였는지 보상식에서 역으로 추론했습니다. (출처: [표 23과 변위 상한](https://arxiv.org/pdf/2611.34656v1#page=35))

```math
x_T-x_0 \leq \Delta t\left(R-T+0.006T\right)
```

왼쪽은 종료 위치에서 시작 위치를 뺀 순이동 거리입니다. $`R`$은 정규화 전 누적 보상, $`T`$는 단계 수, $`\Delta t`$는 한 단계의 시간입니다. 여섯 제어 입력의 범위에서 한 단계의 제어 비용이 최대 0.006이므로 이를 매번 최대한 돌려줘도 오른쪽보다 많이 전진할 수 없습니다. 100판 중 67판에서 이 상한이 음수였습니다. 아무리 유리하게 계산해도 시작점보다 뒤에서 끝났다는 뜻입니다.

**D.3 Maze2D: Using Dynamics to Guide Controller Selection.** 기록의 보상이 같은 행의 위치에 대응하므로 새 행동의 결과를 판단하려면 다음 위치를 추정해야 했습니다. 에이전트는 벽과 떨어진 공간의 전이로 속도 변화식을 맞추고 과거 시작 관찰 2,970개에서 후보 아홉 개를 비교했습니다. 행동이 속도에 미치는 계수를 기준값과 ±10%로 바꿔 가며 가장 불리한 경우를 고려했습니다. 이 범위는 민감도 시험에 쓴 값입니다. 벽과의 충돌 충격을 직접 계산할 수 없어 벽에 지나치게 가까운 경로에는 불이익을 줬습니다. (출처: [D.3절](https://arxiv.org/pdf/2611.34656v1#page=35), [후보 선택과 평가](https://arxiv.org/pdf/2611.34656v1#page=36))

**D.4 FourRooms: Inferring Unobserved Structure.** 처음의 약 여섯 걸음을 계산한 기록입니다. 두 조건에서 각각 세 프로그램을 골랐고 프로그램마다 개발 검증 100판을 마쳤습니다. 각 열은 평균 행동 횟수입니다. (출처: [표 24](https://arxiv.org/pdf/2611.34656v1#page=36))

| 개발 중 환경 코드 | 세션 1 | 세션 2 | 세션 3 | 통합 평균 |
| --- | ---: | ---: | ---: | ---: |
| 제공 | 30.56 | 25.73 | 28.91 | 28.40 |
| 미제공 | 35.77 | 29.09 | 38.31 | 34.39 |

검증에 사용한 난수 시드 묶음이 두 조건에서 다릅니다. 따라서 이 5.99회는 두 집단의 기록상 평균 차이입니다. 똑같은 지도를 한 장씩 짝지어 매번 여섯 동작씩 줄였다고 읽으면 곤란합니다.

**D.5 Kitchen: Organizing Demonstrations with Source Rules.** 일곱 물체의 완료 조건을 기록 전체에 대입하되 실제 점수를 주는 목표는 네 개입니다. 시범 22에서는 전자레인지 다음에 버너가, 시범 109에서는 전자레인지 다음에 주전자가 목표 상태에 도달했습니다. 점수가 없는 버너도 동작의 경계를 나누는 데 사용했기 때문에 주전자용 예시에는 두 번째 구간만 들어갑니다. 이 구간의 이름은 관찰한 결과를 나타냅니다. 구간 안의 모든 동작이 꼭 필요했는지까지 알려주지는 않습니다. (출처: [D.5절](https://arxiv.org/pdf/2611.34656v1#page=36), [목록 3·4](https://arxiv.org/pdf/2611.34656v1#page=37))

### 📖 **Chapter E: Policy Implementations and Reproducibility Materials**

**E.1 Materials and Code Index.** 저자들은 소스 접근 차이를 추적할 사례로 부록 D.4와 D.5를 연결하고 SMAC에서 사용한 정책 함수 전체를 E.2에 수록했습니다. (출처: [E.1절](https://arxiv.org/pdf/2611.34656v1#page=37))

**E.2 SMAC Policy Functions.** 5장에서 본 전투를 시작으로 네 지도의 정책이 차례로 이어집니다. 함수 안에서 무엇을 기억하느냐가 다릅니다.

| 절과 지도 | 코드에서 확인할 수 있는 결정 |
| --- | --- |
| [E.2.1, 3s5z_vs_3s6z](https://arxiv.org/pdf/2611.34656v1#page=38) | 추적자와 광전사가 각각 후퇴와 집중 공격을 결정합니다. 유닛별로 별도 기억을 갖습니다. |
| [E.2.2, 3s_vs_5z](https://arxiv.org/pdf/2611.34656v1#page=41) | 적과 벌릴 수 있는 거리와 직전 이동 방향 등을 점수로 매겨 가능한 이동 중 하나를 고릅니다. |
| [E.2.3, 8m_vs_9m](https://arxiv.org/pdf/2611.34656v1#page=42) | 아군의 예상 사격을 고려해 적에게 남을 체력을 추정한 뒤 표적을 고릅니다. |
| [E.2.4, corridor](https://arxiv.org/pdf/2611.34656v1#page=43) | 첫 이동 방향을 유닛별로 정해 두고, 이후 경과 횟수와 가까운 적까지의 거리에 따라 행동을 바꿉니다. |

## 실험 결과 심층 분석

흥미롭게도 논문에는 ‘16개 중 15개’라는 결과가 두 번 나옵니다. 하나는 **최종 성적**이 모델 프리 강화학습 비교군보다 높은 과제 수이고, 다른 하나는 **미리 정한 목표**를 독립 실행 세 번 모두 달성한 과제 수입니다. BipedalWalker에서는 PS-RWM이 PPO보다 적은 단계로 목표 보상에 도달했지만 최종 성적은 DreamerV3가 더 좋았습니다. 먼저 목표선을 넘는 일과 마지막에 가장 높은 점수를 내는 일은 구분해야 합니다. (출처: [그림 3](https://arxiv.org/pdf/2611.34656v1#page=7), [표 4](https://arxiv.org/pdf/2611.34656v1#page=9))

더구나 MiniGrid의 목표는 성공률 80%인 반면 Box2D에서는 모델 프리 비교군 세 실행 중 가장 낮은 최종 시험 평균 보상을 목표로 정했습니다. 도달 여부도 PS-RWM은 개발 검증, Box2D의 강화학습은 평활한 훈련 보상으로 판정합니다. 표 4의 환경 단계 비율을 그대로 학습 시간이나 총비용 비율로 옮길 수 없는 이유입니다. (출처: [4.3절](https://arxiv.org/html/2611.34656v1#S4.SS3), [부록 A.1.2](https://arxiv.org/html/2611.34656v1#A1.SS1.SSS2), [부록 C](https://arxiv.org/pdf/2611.34656v1#page=33))

저는 환경 구현의 기여를 보여주는 가장 선명한 사례로 Kitchen Partial을 꼽고 싶습니다. 같은 데이터에서 네 과업을 전부 마친 비율의 평균이 **89.33%p** 차이 났고, 물체별 완료 규칙이 어떤 행동을 시범으로 남길지 바꾸는 과정까지 추적할 수 있습니다. 다만 표 8의 ±는 독립적으로 만든 정책 세 개 사이의 표본 표준편차입니다. 이 차이에 대한 유의성 검정과 신뢰구간은 논문에 보고되지 않았습니다. (출처: [표 8](https://arxiv.org/pdf/2611.34656v1#page=16), [부록 D.5](https://arxiv.org/html/2611.34656v1#A4.SS5))

## 기술적 함의와 응용

이 논문을 읽고 나니 시뮬레이터로 무언가를 학습시키기 전에 한 번 열어 보고 싶은 파일이 생겼습니다. **지도를 만드는 함수와 점수를 매기는 함수**입니다. 한쪽은 앞으로 확인하러 갈 필요가 없는 곳을 알려줬고, 다른 쪽은 이미 쌓여 있는 기록을 어느 지점에서 끊어 읽어야 하는지 알려줬습니다.

그렇다면 강화학습은 여전히 필요할까요? 저자들이 제시한 답의 범위는 분명합니다. 환경의 규칙을 읽을 수 있다면 과제별 강화학습을 시작하기 전에 실행 가능한 정책부터 얻어 볼 수 있습니다. 그 정책으로 충분한지는 직접 움직여 봐야 압니다. FourRooms에서는 두 조건 모두 성공률이 100%였지만 소스 코드를 읽은 쪽이 개발 검증에서 평균 여섯 동작을 덜 썼습니다. Walker2d에서는 좋은 행동을 더 잘 흉내 낸 프로그램도 뒤로 걸었습니다. (출처: [8장](https://arxiv.org/html/2611.34656v1#S8), [부록 D.2](https://arxiv.org/html/2611.34656v1#A4.SS2), [부록 D.4](https://arxiv.org/html/2611.34656v1#A4.SS4))
