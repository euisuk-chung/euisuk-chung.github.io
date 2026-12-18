---
type: "Paper Review"
title: "[Paper Review] 구매 확률이 같은 두 고객, 남은 쿠폰 한 장은 누구에게 보낼까?"
description: "구매 점수와 쿠폰 발송 효과의 차이를 따라가며 예측 결과에 어떤 정보를 더해야 실제 결정의 손실이 줄어드는지 살펴봅니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "머신러닝"
  - "데이터분석"
  - "수학"
resource: "https://openreview.net/pdf?id=Vu3NvCY2jo"
generated:
  by: "process:blog-review"
  at: "2026-12-18T12:03:57+09:00"
sources:
  - id: "openreview-vu3nvcy2jo"
    resource: "https://openreview.net/pdf?id=Vu3NvCY2jo"
    title: "Auditing Actionability in AI Forecasting Interfaces"
    author: "Srinivas Raghav V C, Aditya Sri Ram Barnala"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T12:03:57+09:00"
original_source_url: "https://openreview.net/pdf?id=Vu3NvCY2jo"
source_authors:
  - "Srinivas Raghav V C"
  - "Aditya Sri Ram Barnala"
source_document_sha256: "63d040f479c80e6afc024db1395eb64a5415eb6090eac0aed78506142f305f10"
source_id: "openreview-vu3nvcy2jo"
source_revision: "sha256:63d040f479c80e6afc024db1395eb64a5415eb6090eac0aed78506142f305f10"
source_title: "Auditing Actionability in AI Forecasting Interfaces"
source_type: "paper"
source_url: "https://openreview.net/pdf?id=Vu3NvCY2jo"
visual_sources:
  - path: "/img/reviews/2026/forecast-actionability/audit.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=Vu3NvCY2jo#page=2"
    page: 2
    figure: "Figure 1"
    caption: "같은 점수에서 갈리는 행동과 배포 전 점검 순서. Srinivas Raghav V C·Aditya Sri Ram Barnala, 그림 1, PDF 2쪽. CC BY 4.0, 원문 발췌, 번역 없음."
  - path: "/img/reviews/2026/forecast-actionability/intervals.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=Vu3NvCY2jo#page=3"
    page: 3
    figure: "Figure 3"
    caption: "실제 자료에서 확인한 손실 감소와 95% 신뢰구간. Srinivas Raghav V C·Aditya Sri Ram Barnala, 그림 3, PDF 3쪽. CC BY 4.0, 원문 발췌, 번역 없음."
  - path: "/img/reviews/2026/forecast-actionability/cost.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=Vu3NvCY2jo#page=5"
    page: 5
    figure: "Figure 4"
    caption: "연락 비용에 따른 구매 이력의 가치. Srinivas Raghav V C·Aditya Sri Ram Barnala, 그림 4, PDF 5쪽. CC BY 4.0, 원문 발췌, 번역 없음."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/F1XyPE2kCc4"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=F1XyPE2kCc4">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

두 고객이 이번 주 안에 물건을 살 가능성이 같다고 합니다. 한 사람은 쿠폰이 없어도 살 생각이고, 다른 사람은 쿠폰을 받아야 지갑을 엽니다. 쿠폰이 한 장 남았다면 누구에게 보내시겠어요?

두 번째 고객을 골랐다면 결정을 내리는 순간 이미 예측 모델이 답한 질문을 바꾼 셈입니다. **“누가 살까?”에서 “누구에게 보내면 구매 여부가 바뀔까?”로요.** 그런데 정작 쿠폰을 보내는 담당자에게는 구매 확률 하나만 보입니다. 이때 어떤 정보가 더 있어야 할까요? (출처: [1절의 구매 사례](https://openreview.net/pdf?id=Vu3NvCY2jo#page=1))

Srinivas Raghav V C와 Aditya Sri Ram Barnala는 이 문제를 점검하는 절차를 제안했습니다. 여기서 **인터페이스**는 의사결정자가 볼 수 있는 정보 전체를 뜻합니다. 사람이 보는 화면일 수도, 쿠폰 발송 프로그램이 받는 점수 하나일 수도 있습니다. 공개 PDF는 익명본이어서 저자명은 학회 워크숍 명단을 따랐습니다. (출처: [워크숍 채택 목록](https://forecasting-workshop.github.io/papers.html), [논문 초록](https://openreview.net/pdf?id=Vu3NvCY2jo#page=1))

| 원문 순서 | 질문 |
| --- | --- |
| 1. Introduction | 구매 가능성만으로 쿠폰을 보낼 수 있을까? |
| 2. Decision sufficiency | 점수 하나로 줄이면서 무엇을 잃었을까? |
| 3. Audit procedure | 새 정보가 실제로 도움이 됐는지 어떻게 가려낼까? |
| 4. Empirical audit | 여덟 가지 사례에서 어디까지 결론을 내려도 될까? |
| 5. Related work and conclusion | 예측기와 배포된 인터페이스는 각각 무엇을 검증해야 할까? |
| 부록 A–C | 반례와 신뢰하한, 비용 변화, 재현에 필요한 기록 |

[ICML 2026 예측 워크숍 84편 정리](https://euisuk-chung.github.io/2026/12/18/icml-forecasting-workshop/)에서 25번으로 소개한 논문입니다. (출처: [Auditing Actionability in AI Forecasting Interfaces](https://openreview.net/pdf?id=Vu3NvCY2jo#page=1))

## 핵심 기여와 혁신성

예측 확률이 잘 맞는지 확인하려면 비슷한 점수를 받은 고객을 모아 실제 구매 비율과 비교할 수 있습니다. 이 과정을 **확률 보정 평가**라고 합니다. 한편 쿠폰의 가치를 알려면 보낸 경우와 보내지 않은 경우에 구매가 얼마나 달라지는지 알아야 합니다. 같은 사람의 같은 순간을 두 번 관찰할 수는 없습니다. 그래서 어떤 단위에서 효과를 비교할 수 있는지가 중요합니다. (출처: [1절](https://openreview.net/pdf?id=Vu3NvCY2jo#page=1), [4절](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3))

이 논문에서 눈여겨볼 부분은 **정보를 추가하자는 제안에 반대해 보는 절차**입니다. 기존 점수를 더 잘 가공하기만 해도 결정을 똑같이 개선할 수 있을까요? 그렇다면 새 고객 정보를 가져올 필요가 없습니다. 이 비교를 거친 뒤에도 이득이 남는지 확인하고, 그 이득을 입증한 집단과 행동을 함께 기록합니다. (출처: [명제 1과 3절](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2))

## 기술적 세부사항

한 번의 결정에 쓰인 전체 이력을 $`X`$, 예측 목표를 $`Y`$, 전달된 정보를 $`I(X)`$라고 하겠습니다. 쿠폰 사례에서 $`Y`$는 구매 여부입니다. 행동을 정하는 데 필요한 값 $`q(X)`$는 쿠폰 때문에 추가로 생기는 이익에서 발송 비용을 뺀 값으로 둘 수 있습니다. $`q`$가 양수면 보내고 음수면 보내지 않는 상황입니다. (출처: [1절](https://openreview.net/pdf?id=Vu3NvCY2jo#page=1), [그림 1](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2))

어떤 정보 $`J`$를 본 뒤 행동을 고르는 규칙을 정책 $`\pi`$라고 합니다. 잘못 선택할 때 치르는 손실이 $`L`$이라면, 수없이 결정을 반복했을 때 평균 손실과 그 정보로 달성 가능한 최저 수준은 다음과 같습니다. (출처: [식 1](https://openreview.net/pdf?id=Vu3NvCY2jo#page=1))

```math
\begin{aligned}
\mathcal{R}(\pi;J,q)&=\mathbb{E}[L(\pi(J(X)),q(X))],\\
\mathcal{R}^{*}(J;q)&=\inf_{\pi}\mathcal{R}(\pi;J,q).
\end{aligned}
```

별표는 주어진 정보로 가능한 모든 정책을 고려한다는 뜻입니다. 덕분에 점수가 같아도 다른 결정을 내려야 하는 상황을, 담당자가 점수를 제대로 활용하지 못한 상황과 나눠 생각할 수 있습니다.

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

쿠폰을 보낸 고객이 상품을 구입했습니다. 발송 시스템에는 성공으로 기록하기 쉽습니다. 그런데 그 고객이 원래 구매할 작정이었다면 발송 비용만 더 들었습니다. 저자들은 앱을 열 가능성을 보고 알림을 보내는 상황에서도 같은 질문을 꺼냅니다. 알림이 없었어도 앱을 열었을 사용자를 어떻게 구별할 수 있을까요? (출처: [1절](https://openreview.net/pdf?id=Vu3NvCY2jo#page=1))

여기서 저자들이 **행동에 쓸 수 있다(actionable)**고 말하는 범위는 구체적입니다. 누구를 대상으로 어떤 행동을 결정할 때, 그 행동의 효과를 판단할 정보가 남아 있어야 합니다. 예를 들어 고객별 점수를 표시한다고 해서 고객별 쿠폰 효과까지 알아냈다는 뜻은 아닙니다. 저자들은 이 차이를 수식으로 정의하고, 필요한 정보를 보충한 뒤, 실제로 어느 수준의 판단까지 뒷받침되는지 확인합니다. (출처: [1절 Contributions](https://openreview.net/pdf?id=Vu3NvCY2jo#page=1))

### 📖 **Chapter 2: Decision sufficiency**

**정의 1. 점수를 만드는 과정에서 잃은 정보**

전체 이력을 넘기는 경우와 점수만 넘기는 경우를 비교합니다. 두 경우 최선의 정책이 치르는 평균 손실이 같으면 그 점수는 해당 결정에 충분합니다. 차이가 얼마나 벌어지는지를 나타내는 값이 DIG입니다. (출처: [식 2](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2))

```math
\mathrm{DIG}(I,q)=\mathcal{R}^{*}(I;q)-\mathcal{R}^{*}(X;q)\geq 0
```

전체 이력을 가진 쪽은 필요하면 같은 점수를 만든 뒤 그 점수만 보고 행동해도 됩니다. 선택지가 더 많으니 최선의 결과가 나빠질 이유가 없습니다. 이 때문에 차이는 음수가 될 수 없습니다.

**식 3. 잃어버린 정보 중 얼마를 되찾았을까**

점수와 함께 과거 구매 이력을 넘기면 어떨까요? 실제로 행동을 선택하기 전에 얻을 수 있는 이런 추가 근거를 논문은 *certificate*라고 부릅니다. 아래 식에서 $`C`$가 추가 근거이고 CV는 그 가치입니다. (출처: [식 3](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2))

```math
\mathrm{CV}(C;I,q)=\mathcal{R}^{*}(I;q)-\mathcal{R}^{*}((I,C);q)
```

DIG는 전체 이력과 비교하고 CV는 지금 추가하려는 정보와 비교합니다. 따라서 CV가 양수라도 여전히 놓치는 구분이 있을 수 있습니다. 실제 점검에서 개선 폭과 개선 후 남은 손실을 모두 보는 이유입니다.

![그림 A에서는 같은 예측을 받은 두 이력의 순이익 부호가 다릅니다. 그림 B는 판단 단위 명시부터 최종 판정까지의 절차입니다.]({{ '/img/reviews/2026/forecast-actionability/audit.png' | relative_url }})

A는 같은 점수에서 갈리는 행동, B는 배포 전 점검 순서입니다. (출처: [Srinivas Raghav V C·Aditya Sri Ram Barnala, 그림 1, PDF 2쪽 원문 발췌](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

**정리 1과 명제 1. 예측이 완벽해도 틀릴 수 있는 결정**

저자들은 예측 목표를 매번 맞히고도 행동을 절반이나 틀리는 경우를 보입니다. 부록 A의 두 동전 예시에서 직접 계산해 보겠습니다. 명제 1은 이 문제를 잘 학습된 모델로 확장합니다. 전체 이력을 보면 평균 반응 $`m(X)=\mathbb{E}[q\mid X]`$를 정확하게 추정할 수 있다고 합시다. 같은 점수 안에서 평균 반응이 달라지고 그 차이가 발송 기준선을 넘나들면, 점수만 받은 시스템은 두 상황에 맞춰 행동을 바꿀 수 없습니다. (출처: [정리 1과 명제 1](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2))

### 📖 **Chapter 3: Audit procedure**

먼저 한 줄로 주장할 내용을 적습니다. 쿠폰 사례라면 “같은 구매 점수대의 고객에게 연락할지 결정할 때, 과거 구매 이력이 있으면 잘못된 발송 결정에 따르는 손실을 줄일 수 있다”가 됩니다. 그리고 어떤 비용을 적용할지, 발송 집단과 비교 집단을 어떻게 구성했는지 밝힙니다. 이 문장이 다음 다섯 검사의 기준입니다. (출처: [3절 Audit gates](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2))

1. **효과를 알아낼 수 있을까?** 발송 집단과 비교 집단을 가지고 해당 점수대의 반응 차이를 추정할 수 있는지 살핍니다. 자료가 뒷받침하는 범위에 맞춰 주장을 좁히거나 반응 자료를 더 요청합니다.
2. **발송 전에 알 수 있었을까?** 지난달 구매 이력은 쓸 수 있어도 이번 쿠폰을 받고 나서 생긴 결제 기록은 쓸 수 없습니다.
3. **기존 예측은 제 역할을 할까?** 단순한 기준 예측과 비교해 지금 쓰는 예측기가 목표를 제대로 맞히는지 살핍니다.
4. **같은 정보로도 해결될까?** 점수의 확률을 다시 보정하거나 점수 구간을 세분화합니다. 기존 정보만으로 차이가 사라지면 인터페이스를 고치면 됩니다.
5. **새 자료에서도 손실을 줄일까?** 데이터를 여러 묶음으로 나눠 각 묶음의 평가에는 나머지 묶음으로 학습한 모델을 씁니다. 이를 교차 적합이라고 합니다.

다섯 번째 단계에서는 같은 평가 대상 $`i`$에 두 가지 방식으로 결정을 내립니다. $`\ell_i`$는 그 결정으로 생긴 손실입니다. 두 손실을 짝지어 빼면 양수일 때 추가 정보가 도움이 됩니다. (출처: [식 4](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2))

```math
D_i=\ell_i(I)-\ell_i(I,C),\qquad H_0:\mathbb{E}[D]\leq 0
```

귀무가설 $`H_0`$는 평균적으로 이득이 없다는 주장입니다. 저자들은 평가 대상을 다시 뽑을 때마다 두 결과를 한 쌍으로 묶어 차이의 평균을 구합니다. 이런 **짝지은 부트스트랩**으로 추정한 신뢰구간의 아래 끝이 0을 넘어야 개선 판정을 내립니다. 여러 후보를 비교할 때는 우연히 좋아 보이는 후보를 고를 위험도 반영합니다. 마지막으로 남은 손실이 크면 더 강한 주장은 받아들이지 않습니다. (출처: [3절](https://openreview.net/pdf?id=Vu3NvCY2jo#page=2), [부록 A](https://openreview.net/pdf?id=Vu3NvCY2jo#page=5))

### 📖 **Chapter 4: Empirical audit**

저자들이 결과표에 사용한 *regret*은 가장 좋은 결정을 내렸을 때보다 더 치른 손실입니다. 먼저 올바른 행동을 확인할 수 있는 통제 실험과 실제 자료에 모의 조건을 결합한 실험을 봅니다. 표는 같은 행에서 추가 정보를 넣기 전과 후를 가로로 읽으면 됩니다. (출처: [표 1과 그림 2](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3))

| 자료 | 판단 단위 | 추가 정보 | 추가 전 → 후 |
| --- | --- | --- | --- |
| CVSim | 개인 | 반응의 시간 경로 | 0.246 → 0.064 |
| ETTh1 | 일정 길이의 시계열 구간 | 반응에 관한 맥락 | 0.417 → 0.019 |
| 종양 모의실험 | 개인 | 행동 선택용 모델 출력 | 0.222 → 0.083 |

**실제 자료에서 개선을 확인한 두 사례**

X5 RetailHero에서는 연락 비용을 3%포인트로 둡니다. 구매 가능성을 나타내는 점수에 과거 구매 이력을 더하자 같은 점수대의 고객 집단에서 손실이 줄었습니다. Drink Less에서는 앱을 열 가능성에 사용자와 상황에 따른 반응 정보를 덧붙였습니다. 여기서 비교 단위는 무작위 배정을 받은 사용자입니다. (출처: [4절 Real-data refinements](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3))

![실제 자료 다섯 건 중 X5 RetailHero와 Drink Less의 신뢰구간만 점선으로 표시한 0의 오른쪽에 있습니다.]({{ '/img/reviews/2026/forecast-actionability/intervals.png' | relative_url }})

점은 손실 감소 추정치, 가로선은 95% 신뢰구간입니다. (출처: [Srinivas Raghav V C·Aditya Sri Ram Barnala, 그림 3, PDF 3쪽 원문 발췌](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

**판정을 유보하거나 범위를 좁힌 세 사례**

myBPmyLife에서 효과가 커 보인 정보는 이미 결과를 본 뒤에야 만들 수 있었습니다. 저자들은 이 값을 결과를 미리 알 수 있었다면 어디까지 좋아질지 보여 주는 상한으로만 남깁니다. 실제로 사용할 추가 근거는 더 필요했습니다. (출처: [표 1과 4절](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3))

HeartSteps는 개선 추정치가 작게나마 양수였지만 신뢰구간이 0을 걸쳤고, 개선 후에도 손실이 크게 남았습니다. iFlex는 전력 수요에 관한 집계된 사건 단위에서 판단할 자료가 있었습니다. 가구마다 어떤 행동을 취하면 좋을지까지 주장을 넓히지는 않았습니다. (출처: [그림 3과 Refusals and lowered claims](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3))

**기존 정보만 활용한 비교**

연구진은 다섯 사례 모두에서 점수 순서를 보존한 보정, 구간 세분화, 이웃 점수의 값을 이용한 평활화, 기존 입력의 조합까지 비교했습니다. 이런 방법으로도 같은 효과가 난다면 새 근거의 가치로 계산하지 않습니다. 이 구분을 나중에 확인할 수 있게 대상별 손실 차이와 비교 결과를 남기도록 권합니다. (출처: [4절 No-gap controls and reporting](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3))

### 📖 **Chapter 5: Related work and conclusion**

개입 효과를 추정하는 업리프트 모델링은 예컨대 연락을 받았을 때 고객의 구매 가능성이 얼마나 바뀌는지 묻습니다. 의사결정을 고려한 학습은 행동 결과를 예측기 학습에 반영합니다. 저자들은 이런 방법으로 만든 시스템이 운영 단계에 들어왔을 때 **결정을 내리는 쪽에 어떤 정보가 도착하는가**를 따로 묻습니다. 결론은 지금 정보로 결정을 내릴 수 있는지 인증하거나, 정보를 보강하거나, 반응 자료를 요청하거나, 주장을 좁히거나, 해당 주장을 기각하는 형태로 남습니다. (출처: [5절](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3), [결론](https://openreview.net/pdf?id=Vu3NvCY2jo#page=4))

### 📖 **Chapter A: Proof details**

**정리 1의 증명.** 서로 독립인 공정한 동전 두 개 $`Z,U`$를 던집니다. 예측 목표와 화면에 보이는 정보는 모두 첫째 동전입니다. 행동은 둘째 동전의 면을 맞히는 일입니다. 맞히면 손실은 0, 틀리면 1입니다. 아래 표는 논문의 구성을 네 경우로 풀어 쓴 것입니다. (출처: [부록 A](https://openreview.net/pdf?id=Vu3NvCY2jo#page=5))

| 첫째 동전 | 둘째 동전 | 화면 | 정답 행동 |
| --- | --- | --- | --- |
| 앞 | 앞 | 앞 | 앞 |
| 앞 | 뒤 | 앞 | 뒤 |
| 뒤 | 앞 | 뒤 | 앞 |
| 뒤 | 뒤 | 뒤 | 뒤 |

화면에 ‘앞’이 나왔을 때 첫 두 행 중 어느 쪽인지 알 수 없습니다. ‘뒤’여도 사정은 같습니다. 두 동전을 다 본다면 손실은 0이고 화면만 보면 최저 평균 손실이 1/2입니다. 두 값의 차이인 DIG도 1/2입니다.

**평가 자료에서 얻는 하한.** 부록은 부트스트랩 외에 계산으로 구할 수 있는 하한도 제시합니다. 학습된 추가 근거와 평가용 묶음을 고정한 뒤, 평가 대상의 손실 차이가 서로 독립이고 $`-B\le D_i\le B`$라면 호프딩 부등식을 쓸 수 있습니다. (출처: [식 5와 그 아래 전개](https://openreview.net/pdf?id=Vu3NvCY2jo#page=5))

```math
\Pr\left(\widehat{\Delta}-\mathbb{E}[D]\ge t\right)
\le \exp\left(-\frac{nt^2}{2B^2}\right)
```

$`\widehat{\Delta}`$는 평가 대상 $`n`$개에서 구한 평균 감소량입니다. 실제 평균을 $`t`$ 이상 과대평가할 확률을 $`\alpha`$ 이하로 제한하려면 관측 평균에서 $`B\sqrt{2\log(1/\alpha)/n}`$을 빼서 하한을 구합니다. 여러 후보를 비교할 때는 후보 수에 따라 허용 오류율을 나누는 본페로니 보정을 적용하거나, 후보 선택용 자료를 따로 둡니다.

### 📖 **Chapter B: Action-cost sensitivity**

![연락 비용을 2~6%포인트로 바꾼 다섯 조건에서 구매 이력의 추정 가치가 모두 0보다 큽니다.]({{ '/img/reviews/2026/forecast-actionability/cost.png' | relative_url }})

가로축은 연락 비용, 세로축은 구매 이력을 추가해 줄인 손실입니다. (출처: [Srinivas Raghav V C·Aditya Sri Ram Barnala, 그림 4, PDF 5쪽 원문 발췌](https://openreview.net/pdf?id=Vu3NvCY2jo#page=5), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

연락 비용이 높으면 같은 반응을 기대하더라도 발송을 포기할 수 있습니다. 연구진은 X5에서 비용을 2~6%포인트로 바꿔 계산했습니다. 다섯 조건에서 구매 이력의 가치는 양수였고, 3%포인트에서 6%포인트로 갈수록 추정한 이득은 작아졌습니다. (출처: [부록 B](https://openreview.net/pdf?id=Vu3NvCY2jo#page=5))

### 📖 **Chapter C: Reproducibility checklist**

전처리와 데이터 분할, 인터페이스와 추가 근거를 만드는 과정, 기존 점수만 이용한 비교 방법을 기록합니다. 평가 대상별 손실 차이, 신뢰구간, 남은 손실, 판정 절차도 필요합니다. 이때 가장 먼저 확인할 기록은 **입력값을 알게 된 시점**입니다. 결과를 보고 만든 값은 배포용 정보에서 분리해야 합니다. 부록은 재현에 필요한 항목을 열거합니다. (출처: [부록 C](https://openreview.net/pdf?id=Vu3NvCY2jo#page=5))

## 실험 결과 심층 분석

다음 표에서 신뢰구간은 **같은 평가 대상에서 두 방식의 손실을 뺀 값**에 붙습니다. 예를 들어 X5의 0.093은 0.324에서 0.231을 뺀 값입니다. 구매율이 9.3%포인트 올랐다고 해석하면 단위가 달라집니다. (출처: [표 1·그림 3·4절 본문](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3))

| 조건 | 추가 전 → 후 | 감소량 | 감소량의 95% 신뢰구간 | 양수였던 데이터 분할 |
| --- | --- | --- | --- | --- |
| X5, 연락 비용 3%포인트 | 0.324 → 0.231 | 0.093 | [0.077, 0.111] | 30회 중 29회 |
| Drink Less, 사용자 단위 | 0.134 → 0.098 | 0.036 | [0.027, 0.045] | 50회 중 44회 |

두 구간의 하한은 모두 양수입니다. 다만 29회와 44회는 데이터를 다르게 나눠 평균 손실 감소를 확인한 횟수입니다. 개입으로 이익을 얻은 사람의 수를 세려면 같은 사람에게 연락했을 때와 연락하지 않았을 때의 결과를 모두 알아야 합니다. 논문은 X5에서 점수대별 개선, Drink Less에서 무작위 배정 사용자 단위의 부분 개선까지 판정합니다. (출처: [표 1과 실험 설계](https://openreview.net/pdf?id=Vu3NvCY2jo#page=3))

## 기술적 함의와 응용

처음의 쿠폰 한 장으로 돌아가 보겠습니다. 처음에는 두 고객이 쿠폰을 받았을 때 어떻게 반응할지 제가 미리 알려 드렸습니다. 담당자에게는 바로 그 정보가 빠져 있었습니다.

제가 발송 내역을 검토한다면 먼저 구매 점수 옆에 **연락하지 않은 비교 집단의 구매율**이 있는지 확인하겠습니다. 그래야 평소에도 잘 사는 고객에게 보냈을 때의 실적과, 연락 덕분에 추가로 생긴 구매를 구분할 실마리가 생깁니다. 이때도 점수대별 근거만 있다면 결론은 “이 점수대에서 발송 기준을 바꿔 볼 근거가 있다”까지입니다. 한 장 남은 쿠폰을 두 사람 중 누구에게 줄지는 여전히 열린 질문입니다.
