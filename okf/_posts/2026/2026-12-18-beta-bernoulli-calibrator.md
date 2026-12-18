---
type: "Paper Review"
title: "[Paper Review] Beta-Bernoulli Calibrator — 같은 70%라도 얼마나 믿을 수 있을까?"
description: "한 번의 사건 결과로는 알기 어려운 확률의 불확실성을 사람들의 예측으로 학습하는 방법과 언어 모델의 예측 오차가 줄어든 조건을 살펴봅니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "NLP"
  - "머신러닝"
  - "딥러닝"
resource: "https://openreview.net/pdf?id=CJd8EW3Oqj"
generated:
  by: "process:blog-review"
  at: "2026-12-18T12:04:34+09:00"
sources:
  - id: "openreview-cjd8ew3oqj"
    resource: "https://openreview.net/pdf?id=CJd8EW3Oqj"
    title: "Aligning LLMs with Human Uncertainty: A Beta-Bernoulli Calibrator for LLM Forecasting"
    author: "Hui Dai, Ryan Teehan, Parsa Torabian, Mengye Ren"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T12:00:55+09:00"
original_source_url: "https://openreview.net/pdf?id=CJd8EW3Oqj"
source_authors:
  - "Hui Dai"
  - "Ryan Teehan"
  - "Parsa Torabian"
  - "Mengye Ren"
source_document_sha256: "62d17cc28603c0b36145d365791040976d7c4c56932b022518a756aa8fef0165"
source_id: "openreview-cjd8ew3oqj"
source_revision: "sha256:62d17cc28603c0b36145d365791040976d7c4c56932b022518a756aa8fef0165"
source_title: "Aligning LLMs with Human Uncertainty: A Beta-Bernoulli Calibrator for LLM Forecasting"
source_type: "paper"
source_url: "https://openreview.net/pdf?id=CJd8EW3Oqj"
visual_sources:
  - path: "/img/reviews/2026/beta-bernoulli-calibrator/pipeline.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=CJd8EW3Oqj#page=8"
    page: 8
    figure: 2
    caption: "질문과 초기 예측을 받아 보정 확률과 불확실성을 함께 계산하는 과정입니다."
    attribution: "Hui Dai, Ryan Teehan, Parsa Torabian, Mengye Ren"
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/beta-bernoulli-calibrator/errors.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=CJd8EW3Oqj#page=4"
    page: 4
    figure: 1
    caption: "왼쪽부터 자기 보고, 반복 응답, BBC의 불확실성 순위별 오차입니다."
    attribution: "Hui Dai, Ryan Teehan, Parsa Torabian, Mengye Ren"
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/beta-bernoulli-calibrator/recovery.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=CJd8EW3Oqj#page=11"
    page: 11
    figure: 3
    caption: "발생 가능성이 높은 경우, 중간인 경우, 낮은 경우의 분포 복원 결과입니다."
    attribution: "Hui Dai, Ryan Teehan, Parsa Torabian, Mengye Ren"
    license: "CC BY 4.0"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/eDJ-4wM2Uvk"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=eDJ-4wM2Uvk">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

다음 달에 신제품을 출시할 수 있을지 두 팀에 물어봤다고 해 보겠습니다. 첫 팀의 다섯 명은 모두 70%라고 답했습니다. 다른 팀의 답은 40%, 50%, 70%, 90%, 100%였습니다. **두 팀 모두 평균은 70%입니다.** 어느 쪽 회의에 참석해 사람들 이야기를 더 들어 보고 싶으신가요?

출시일을 지켰다면 두 팀의 평균 예측은 같은 점수를 받습니다. 출시가 미뤄져도 마찬가지입니다. 이 한 번의 결과로는 두 팀의 의견이 얼마나 갈렸는지 복원할 수 없습니다. 바로 이 지점에서 Hui Dai 등은 실제 결과와 함께 사람들이 미리 써 낸 확률을 학습에 쓰기로 합니다. (출처: [ICML 2026 예측 워크숍 논문 서론](https://openreview.net/pdf?id=CJd8EW3Oqj#page=1))

논문 *Aligning LLMs with Human Uncertainty*가 제안한 **Beta-Bernoulli Calibrator(BBC)**는 언어 모델이 내놓은 첫 답을 받아 확률을 보정합니다. 읽으면서 가장 궁금했던 부분은 여기에 딸려 나오는 두 번째 숫자였습니다. 모델이 자기 예측을 얼마나 불확실하게 보는지 알면, 실제로 오차가 클 질문을 미리 가려낼 수 있을까요? (출처: [2절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=2), [4절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=4))

| 원문 순서 | 따라가 볼 질문 |
| --- | --- |
| 1. Introduction | 사람들의 전망에서 평균 외에 무엇을 배울 수 있을까? |
| 2. Beta-Bernoulli Calibrator | 확률의 분포를 어떻게 표현하고 학습할까? |
| 3. Experiments | 결과만 학습할 때와 얼마나 다를까? |
| 4. Analysis | 오차가 커질 문항과 새로운 시장에서도 유용할까? |
| 부록 A–E | 전체 구조, 관련 연구, 한계, 평가 기준, 합성 실험 |
| 부록 F–I | 데이터 구성, 손실 유도, 훈련, 비교 방법 |
| 부록 J–M | 추가 모델, 예측 특화 모델, 구성 요소별 실험, 프롬프트 |

[ICML 2026 예측 워크숍 84편 정리](https://euisuk-chung.github.io/2026/12/18/icml-forecasting-workshop/)에서 20번으로 소개한 논문입니다. (출처: [Aligning LLMs with Human Uncertainty: A Beta-Bernoulli Calibrator for LLM Forecasting](https://openreview.net/pdf?id=CJd8EW3Oqj#page=1))

## 핵심 기여와 혁신성

보통 예측 확률을 보정하려면 과거에 70%라고 했던 사건들이 실제로 얼마나 자주 일어났는지 봅니다. 그런데 똑같이 70%라고 답한 두 질문 중 하나는 이미 날짜가 확정된 행사를, 다른 하나는 아직 협상 중인 계약을 다룰 수 있습니다. 초기 확률만 입력받는 보정 함수는 이 두 문항을 구별할 단서가 없습니다.

BBC는 **질문 문장도 함께 읽습니다.** 다른 모델이 산출한 초기 확률을 가져와 그 질문에서 가능한 확률값들이 어디에 얼마나 몰릴지 추정합니다. 학습 때는 사람들의 전망이 모인 모양을 활용하고, 새 문항을 처리할 때는 사람들의 응답을 다시 수집할 필요가 없습니다. 원래 예측 모델의 가중치에 접근하지 않아도 되는 구조입니다. (출처: [2.3–2.4절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=2), [부록 A–B](https://openreview.net/pdf?id=CJd8EW3Oqj#page=8))

## 기술적 세부사항

어떤 사건이 일어날 확률을 $`p`$, 실제로 일어나면 1, 일어나지 않으면 0인 결과를 $`y`$라고 하겠습니다. 베타분포는 0에서 1 사이의 확률값에 얼마나 무게를 둘지 표현합니다. 베르누이분포는 그 확률에 따라 한 번의 결과가 어떻게 나올지 표현합니다. 단일 베타분포라면 다음과 같습니다. (출처: [2.2절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=2))

```math
p\sim\mathrm{Beta}(\alpha,\beta),\qquad
y\mid p\sim\mathrm{Bernoulli}(p)
```

```math
\hat p=\frac{\alpha}{\alpha+\beta},\qquad
\hat u=\frac{\hat p(1-\hat p)}{\alpha+\beta+1}
```

두 양수 $`\alpha,\beta`$의 비율이 평균 $`\hat p`$를 정합니다. 비율이 같으면 합이 커질수록 확률의 분산 $`\hat u`$는 작아집니다. 이 관계를 숫자로 대입해 봤습니다.

| 베타분포의 두 값 | 평균 | 확률의 표준편차 |
| --- | --- | --- |
| 7, 3 | 70% | 약 13.8%p |
| 70, 30 | 70% | 약 4.6%p |

두 경우 모두 다음 결과가 1일 확률은 70%입니다. 달라진 것은 그 70% 주변에 얼마만큼의 무게가 몰려 있느냐입니다. 논문은 이 분산을 지식 부족에서 오는 **인식적 불확실성**의 추정치로 씁니다. 실제 구현에서는 여러 베타분포를 섞으므로 최종 분산에는 각 분포의 중심이 서로 떨어진 정도까지 들어갑니다. (출처: [2.2절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=2), [부록 H.1](https://openreview.net/pdf?id=CJd8EW3Oqj#page=12))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

언어 모델에 미래를 물으면 모델은 “가능성은 20%입니다”처럼 말로 확률을 답할 수 있습니다. 예측을 개선하려고 결과를 잘 맞힌 사례를 골라 모델을 다시 학습하거나, 결과가 나온 뒤 보상을 주는 방법도 있습니다. 저자들은 비용이 많이 들고 내부를 바꿀 수 없는 모델에 적용하기 어렵다는 점을 짚습니다. (출처: [서론](https://openreview.net/pdf?id=CJd8EW3Oqj#page=1))

이때 이미 예측 플랫폼에 쌓여 있는 자료가 눈에 들어옵니다. 결과는 문항당 한 번만 나오지만 전망은 그 전에 여러 번 기록됩니다. 이 기록을 남겨 두면 같은 평균을 두고 사람들이 얼마나 다른 의견을 냈는지도 학습할 수 있습니다. 저자들은 그 일을 작은 언어 모델에 맡깁니다. (출처: [서론의 연구 질문](https://openreview.net/pdf?id=CJd8EW3Oqj#page=1))

### 📖 **Chapter 2: Beta-Bernoulli Calibrator**

**2.1. Preliminaries**에서 한 문항을 이루는 세 가지 자료를 구분합니다. 사건의 설명과 판정 기준, 최종 결과, 사람이 제출한 확률들입니다. 이 중 결과를 확인했다고 해서 사건 발생 전의 참확률까지 관측한 것은 아닙니다. 계약이 성사됐다는 사실은 계약 당일 아침의 성공 확률이 100%였다는 뜻이 아니니까요. (출처: [2.1절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=2))

**2.2. Overview**에서는 이런 이유로 확률 자체에 분포를 둡니다. **2.3. Model architecture and input**에서는 질문과 첫 예측을 하나의 문장으로 연결합니다. 보정용 언어 모델이 문장을 읽고, 그 표현을 받아 숫자를 내는 작은 신경망이 분포의 모양을 정합니다. 그림에서 위쪽 화살표는 예측에 필요한 정보, 아래쪽 회색 상자는 학습 때 필요한 정보입니다. (출처: [2.2–2.3절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=2))

![입력 모델의 예측을 작은 언어 모델에 전달하고, 실제 결과와 인간 예측으로 학습한 혼합분포의 평균과 분산을 출력합니다.]({{ '/img/reviews/2026/beta-bernoulli-calibrator/pipeline.png' | relative_url }})

질문과 초기 예측을 받아 보정 확률과 불확실성을 함께 계산하는 과정입니다. (출처: [Dai 외, 그림 2, PDF 8쪽, 원문 발췌](https://openreview.net/pdf?id=CJd8EW3Oqj#page=8), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

**2.4. Objective functions**에서 두 종류의 오차를 더합니다. 한 문항의 실제 결과를 맞히는 손실과 사람들의 전망이 모인 모양을 맞히는 손실입니다. 사람 예측의 정규화된 히스토그램을 $`h`$, 모델이 예측한 분포를 같은 구간으로 표현한 것을 $`g`$로 쓰면 다음처럼 읽을 수 있습니다. (출처: [2.4절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=2), [부록 G](https://openreview.net/pdf?id=CJd8EW3Oqj#page=12))

```math
L=-y\log\hat p-(1-y)\log(1-\hat p)
+D_{\mathrm{KL}}(h\Vert g)
```

앞의 두 항은 이진 교차 엔트로피(BCE)입니다. 앞서 계산한 두 분포에 출시 성공을 대입하면 둘 다 $`-\log 0.7`$을 받습니다. 베타분포의 두 값을 열 배로 키워도 벌점이 그대로입니다. 평균만으로 분포의 폭을 정할 수 없는 이유입니다.

마지막 항인 KL 발산은 사람이 자주 고른 확률 구간에 모델이 너무 적은 무게를 두면 커집니다. 이를테면 의견이 40%와 90% 근처로 갈렸는데 모델이 가운데에만 무게를 두면 이 항이 차이를 알아챕니다. 이 방식은 사람들의 전망이 잠재 확률분포를 어느 정도 대변한다는 가정에 기대고 있습니다. (출처: [2.4절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=2), [부록 E](https://openreview.net/pdf?id=CJd8EW3Oqj#page=10))

### 📖 **Chapter 3: Experiments**

**3.1. Experimental setup.** Metaculus와 Polymarket에서 판정이 끝난 이진 문항 11,355개를 모았습니다. 시간 순서대로 학습 7,824개, 검증 1,917개, 시험 1,614개로 나눴습니다. 시험 문항은 2025년 8월부터 2026년 1월까지 판정됐고, 저자들에 따르면 이 시기는 실험 모델들의 지식 기준일보다 뒤입니다. (출처: [3.1절](https://openreview.net/pdf?id=CJd8EW3Oqj#page=3), [표 5](https://openreview.net/pdf?id=CJd8EW3Oqj#page=11))

보정기는 Llama-3.2-1B입니다. 패딩을 제외한 마지막 토큰의 끝에서 두 번째 층 표현을 가져와 두 층짜리 신경망에 넣습니다. 실제 실험에서는 베타분포 다섯 개와 그 가중치를 출력합니다. 각 성분의 두 모수는 1보다 크게 제한해 양 끝으로 지나치게 쏠리는 예측을 막았습니다. (출처: [훈련 설정](https://openreview.net/pdf?id=CJd8EW3Oqj#page=3))

일곱 가지 입력 모델에 대해 먼저 말로 답한 확률을 얻고, 이를 그대로 쓰거나 여러 번 받아 평균을 냅니다. 내부 토큰 확률을 볼 수 있는 모델에선 ‘예’와 ‘아니요’의 상대 확률도 씁니다. 이어서 기존 확률 보정법, 예측에 특화된 모델과 비교합니다. BBC끼리는 사람 예측을 학습에 넣었는지로 나눴습니다. (출처: [비교 방법](https://openreview.net/pdf?id=CJd8EW3Oqj#page=3))

**3.2. Results.** Claude Sonnet 4의 초기 예측을 보정한 결과입니다. 브라이어 점수는 확률과 실제 결과 간 제곱 오차의 평균입니다. AUC는 발생한 사건에 더 높은 순위를 매기는 능력을, ECE는 확률 구간별 예측과 실제 빈도의 평균적인 차이를 봅니다. (출처: [표 1](https://openreview.net/pdf?id=CJd8EW3Oqj#page=3), [부록 D](https://openreview.net/pdf?id=CJd8EW3Oqj#page=9))

| 방법 | 브라이어 ↓ | 정확도 ↑ | AUC ↑ | ECE ↓ |
| --- | ---: | ---: | ---: | ---: |
| 최초 응답 | 0.146 | 0.799 | 0.723 | 0.104 |
| 응답 3회 평균 | 0.143 | 0.800 | 0.736 | 0.100 |
| Platt 보정 | 0.129 | 0.827 | 0.723 | 0.034 |
| 등위 회귀 | 0.129 | 0.832 | 0.724 | 0.038 |
| BBC, 결과만 학습 | 0.128 | 0.833 | 0.732 | 0.036 |
| BBC, 결과와 사람 예측 학습 | 0.125 | 0.837 | 0.742 | 0.027 |
| 사람 예측 평균 | 0.061 | 0.923 | 0.958 | 0.055 |

최초 응답에서 BBC까지 브라이어 점수가 14.4% 줄었습니다. **사람 예측을 추가한 효과만 보려면 0.128과 0.125를 비교해야 합니다.** 두 BBC의 인간 예측 분포 대비 KL 발산도 9.004에서 8.775로 줄었습니다. 한편 사람 예측 평균은 이 시험에서 여전히 훨씬 낮은 브라이어 점수를 기록했습니다. (출처: [표 1](https://openreview.net/pdf?id=CJd8EW3Oqj#page=3), [사람 기준선 설명](https://openreview.net/pdf?id=CJd8EW3Oqj#page=4))

### 📖 **Chapter 4: Analysis**

**불확실성과 오차.** 입력 모델에 자신감을 말하게 하고 1에서 그 값을 뺀 경우, 여러 번 물어서 응답의 분산을 구한 경우, BBC의 분산을 쓴 경우를 비교했습니다. 각 방식으로 문항을 불확실성 순으로 줄 세운 다음 300개씩 이동하며 오차를 평균 냈습니다. (출처: [그림 1](https://openreview.net/pdf?id=CJd8EW3Oqj#page=4))

![가로축은 불확실성 순위, 세로축은 브라이어 점수입니다. BBC에서는 오른쪽으로 갈수록 여러 모델의 오차가 대체로 커집니다.]({{ '/img/reviews/2026/beta-bernoulli-calibrator/errors.png' | relative_url }})

왼쪽부터 자기 보고, 반복 응답, BBC의 불확실성 순위별 오차입니다. (출처: [Dai 외, 그림 1, PDF 4쪽, 원문 발췌](https://openreview.net/pdf?id=CJd8EW3Oqj#page=4), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

왼쪽에서는 자신감이 낮아져도 오차가 오히려 내려가는 구간이 있습니다. 가운데에서는 초반에 오차가 급격히 커진 뒤 차이가 줄어듭니다. 오른쪽에서는 여러 입력 모델에서 불확실성이 클수록 오차도 대체로 커집니다. 여기서 확인한 관계는 **비슷한 순위의 문항들을 모았을 때 평균 오차가 어떻게 달라지는가**입니다. (출처: [그림 1 해설](https://openreview.net/pdf?id=CJd8EW3Oqj#page=4))

**다른 시장에서의 평가.** 저자들은 학습에 쓰지 않은 Kalshi의 3,208문항으로 옮겨 갑니다. Qwen3-32B에서 처음 답한 확률의 ECE는 0.097이었고 Platt 보정 뒤 0.148, 등위 회귀 뒤 0.141, BBC 적용 뒤 0.059였습니다. 같은 입력 모델의 브라이어 점수도 BBC로 0.238에서 0.228로 내려갔습니다. (출처: [표 2](https://openreview.net/pdf?id=CJd8EW3Oqj#page=4))

**구성 요소 실험과 결론.** 저자들은 초기 확률을 제거했을 때 순위 성능이 떨어지고, 추론문까지 더 읽혀도 이득이 작았다고 정리합니다. 어느 단계의 정보가 효과를 냈는지는 부록 L에서 더 자세히 나옵니다. (출처: [4절 마지막 두 단락](https://openreview.net/pdf?id=CJd8EW3Oqj#page=4))

### 📖 **Chapter A: BBC pipeline overview**

그림 2를 다시 보면 초기 확률을 구하는 모델과 보정기가 분리되어 있습니다. 작은 모델이 분포까지 계산할 수 있었던 조건 중 하나는 앞단의 모델이 이미 사건에 대한 첫 판단을 마쳤다는 점입니다. (출처: [그림 2](https://openreview.net/pdf?id=CJd8EW3Oqj#page=8))

### 📖 **Chapter B: Related work**

기존 보정법은 점수를 공통 함수로 바꾸거나 비슷한 점수끼리 묶어 실제 발생 빈도에 맞춥니다. 증거 기반 딥러닝은 분류 확률 자체를 분포로 표현합니다. BBC는 후자의 표현을 다른 모델이 답한 확률을 보정하는 데 활용합니다. (출처: [부록 B](https://openreview.net/pdf?id=CJd8EW3Oqj#page=8))

언어 모델의 확신을 측정하는 방법으로는 직접 질문, 토큰 확률, 반복 응답, 내부 표현을 읽는 분류기, 모델 자체의 미세 조정이 있습니다. 수학 문제에서는 이미 정해진 정답을 얼마나 잘 아느냐가 중요하지만, 미래 예측에서는 사건 자체에도 우연이 개입합니다. 이 구분이 확률과 그 확률에 대한 불확실성을 따로 표현하는 배경입니다. (출처: [부록 B의 예측 연구](https://openreview.net/pdf?id=CJd8EW3Oqj#page=9))

### 📖 **Chapter C: Limitations**

저자들이 짚은 한계는 정치·경제 주제에 치우친 플랫폼 자료, 보정기 크기에 따른 성능 상한을 충분히 탐색하지 못한 점, 새 정보가 들어올 때마다 판단을 갱신하는 과정이 빠져 있다는 점입니다. 시간과 중간 증거를 함께 반영하는 방법을 후속 방향으로 언급합니다. (출처: [부록 C](https://openreview.net/pdf?id=CJd8EW3Oqj#page=9))

### 📖 **Chapter D: Evaluation metrics**

70%라고 답한 사건 100개 중 실제로 70개가 일어났다면 그 구간은 잘 보정됐습니다. ECE는 이런 차이를 구간별로 절댓값으로 구해 구간 크기만큼 가중합니다. 반면 정확도는 0.5를 경계로 답을 나누므로 51%와 99%를 같은 ‘예’로 처리합니다. 브라이어 점수로 보면 두 답의 차이가 고스란히 남습니다. (출처: [부록 D](https://openreview.net/pdf?id=CJd8EW3Oqj#page=9), [신뢰도 도표](https://openreview.net/pdf?id=CJd8EW3Oqj#page=10))

### 📖 **Chapter E: Why human forecasts help: a toy experiment**

참분포를 직접 아는 환경을 만들기 위해 3만 개의 합성 문항을 생성했습니다. 문항마다 베타분포를 정한 뒤 결과를 한 번 뽑고, 같은 분포에서 사람의 전망에 해당하는 표본을 1,000개씩 뽑았습니다. 이 실험의 ‘사람’은 모의 표본입니다. (출처: [부록 E](https://openreview.net/pdf?id=CJd8EW3Oqj#page=10))

![세 조건 모두 사람 예측을 모사한 표본까지 학습한 파란 선이 결과만 학습한 빨간 점선보다 검은 참분포를 더 잘 따라갑니다.]({{ '/img/reviews/2026/beta-bernoulli-calibrator/recovery.png' | relative_url }})

발생 가능성이 높은 경우, 중간인 경우, 낮은 경우의 분포 복원 결과입니다. (출처: [Dai 외, 그림 3, PDF 11쪽, 원문 발췌](https://openreview.net/pdf?id=CJd8EW3Oqj#page=11), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

왼쪽의 참모수는 (50, 10)입니다. 결과만 배운 모델은 (1.4, 0.4)를 내놓았습니다. 평균은 0.778로 발생 쪽을 가리키지만, 분포의 모양은 검은 선과 다릅니다. 사람 예측까지 배운 모델은 (44.8, 9.1)에 평균 0.831을 기록했습니다. 세 조건을 합친 브라이어 점수는 0.194에서 0.183으로 내려갔습니다. (출처: [표 3·4](https://openreview.net/pdf?id=CJd8EW3Oqj#page=10))

### 📖 **Chapter F: Dataset**

**F.1–F.2.** Metaculus에서는 사람 예측이 하나 이상 있는 문항을 남기고 다른 질문의 집단 예측치를 맞히는 메타 질문을 뺐습니다. Polymarket은 스포츠·암호화폐·날씨를 제외하고 가격 이력이 학습 5건, 검증 30건, 시험 100건 이상이어야 했습니다. 본 데이터에서 정치·거버넌스는 6,163건, 경제·비즈니스는 1,960건입니다. 외부 평가용 Kalshi에서는 거래량 1만 초과인 사건에서 시장을 하나씩 무작위로 골라 이진 질문을 만들었습니다. (출처: [전처리와 표 5](https://openreview.net/pdf?id=CJd8EW3Oqj#page=11), [표 6·7](https://openreview.net/pdf?id=CJd8EW3Oqj#page=12))

**F.3.** 두 플랫폼에서 ‘사람들의 예측 분포’가 만들어지는 방식이 다릅니다. Metaculus는 개별 참여자가 제출한 확률을 100개 구간으로 집계합니다. Polymarket은 시장이 열린 동안 기록한 가격을 구간별로 셉니다. **앞쪽은 사람 사이의 차이이고 뒤쪽은 시간에 따른 시장의 움직임입니다.** 한때 40%이던 시장 가격이 나중에 90%가 됐다고 해서 같은 순간에 사람들이 두 편으로 갈렸다고 해석할 수는 없습니다. (출처: [F.3 시작](https://openreview.net/pdf?id=CJd8EW3Oqj#page=11), [가격 이력의 의미](https://openreview.net/pdf?id=CJd8EW3Oqj#page=12))

### 📖 **Chapter G: Objective function: learning from binary outcomes**

관측하지 못한 확률 $`p`$를 가능한 값 전체에 걸쳐 적분하면 사건이 발생한 경우의 우도는 $`\mathbb{E}[p]`$, 발생하지 않은 경우에는 $`1-\mathbb{E}[p]`$입니다. 여기에 음의 로그를 취하면 앞서 본 BCE가 됩니다. 확률분포 전체를 출력하더라도 한 번의 결과에 매기는 이 점수에는 평균만 남습니다. (출처: [부록 G 유도식](https://openreview.net/pdf?id=CJd8EW3Oqj#page=12))

### 📖 **Chapter H: Training details**

**H.1.** 의견이 두 곳에 몰릴 수 있어 베타분포를 여러 개 섞습니다. 각 성분의 무게 $`w_k`$는 음수가 아니며 합이 1입니다. 각 성분의 평균을 다음과 같이 가중해 최종 예측을 얻습니다. 사람 예측과 대조할 때는 이 평균을 내기 전의 혼합분포 전체를 씁니다. (출처: [부록 H.1](https://openreview.net/pdf?id=CJd8EW3Oqj#page=12))

```math
\hat p=\sum_{k=1}^{K} w_k\frac{\alpha_k}{\alpha_k+\beta_k}
```

**H.2.** 보정기 본체에서는 LoRA로 일부 매개변수를 조정하고 마지막 신경망 층을 함께 학습합니다. LoRA의 랭크 두 가지, 학습률 두 가지, 무작위 시드 세 가지를 조합해 15에포크씩 훈련했습니다. 검증 브라이어 점수로 고른 상위 다섯 모델을 본 실험에 사용했습니다. 구성 요소 실험은 설정을 고정한 세 시드 평균입니다. (출처: [부록 H.2](https://openreview.net/pdf?id=CJd8EW3Oqj#page=13))

### 📖 **Chapter I: Baseline Details**

Platt 보정은 초기 확률에 선형 변환을 가한 뒤 시그모이드 함수를 통과시킵니다. 등위 회귀는 순서 제약 아래 제곱 오차를 줄이며 같은 값으로 묶이는 구간도 만듭니다. 두 방식에서 사건 내용을 따로 읽는 단계는 없습니다. 예측 특화 모델 중 OpenForecaster는 정확도와 브라이어 점수로, Future-as-a-label은 BCE를 이용해 강화학습했습니다. (출처: [부록 I](https://openreview.net/pdf?id=CJd8EW3Oqj#page=13))

### 📖 **Chapter J: Results for more input LLMs**

Qwen2.5-72B, Qwen2.5-7B, Llama-3.1-8B도 입력 모델로 시험했습니다. 표 8은 실행 간 편차를 보여 주고, 그림 5와 6은 각각 확률별 실제 발생률과 불확실성 순위별 오차를 보여 줍니다. 서로 다른 성질을 점검하는 그림들입니다. (출처: [표 8](https://openreview.net/pdf?id=CJd8EW3Oqj#page=14), [그림 5](https://openreview.net/pdf?id=CJd8EW3Oqj#page=15), [그림 6](https://openreview.net/pdf?id=CJd8EW3Oqj#page=16))

### 📖 **Chapter K: BBC further improves forecasting-specialized models**

OpenForecaster-8B의 브라이어 점수는 0.157에서 BBC 적용 후 0.136으로 내려갔습니다. AUC는 0.663에서 0.690으로 올랐습니다. 반면 ECE만 고른다면 등위 회귀가 0.044로 BBC의 0.051보다 낮습니다. 어떤 보정기를 택할지는 어떤 오차를 줄일지에 따라 달라집니다. (출처: [표 9](https://openreview.net/pdf?id=CJd8EW3Oqj#page=16))

### 📖 **Chapter L: Additional ablation studies**

**L.1–L.2.** Claude Sonnet 4에서 성분 한 개를 썼을 때 브라이어 점수는 0.129였고, 3·5·7·10개에서는 모두 반올림해 0.126이었습니다. 손실의 가중치도 바꿨습니다. 사람 예측만 배운 경우와 두 신호를 같은 비중으로 배운 경우의 AUC 평균은 모두 0.744였습니다. (출처: [표 10](https://openreview.net/pdf?id=CJd8EW3Oqj#page=17), [표 11](https://openreview.net/pdf?id=CJd8EW3Oqj#page=18))

**L.3.** 사람의 예측 수를 줄이는 실험과 내용 자체를 바꾸는 실험은 결과가 달랐습니다. Claude에서 문항당 예측을 10%만 남기면 결과만 학습한 경우에 비해 AUC는 0.729에서 0.738로 높아지고 ECE는 0.030에서 0.061로 나빠졌습니다. ‘일부만 있어도 된다’는 말을 적용할 때는 어느 지표인지 확인해야 합니다. (출처: [표 12](https://openreview.net/pdf?id=CJd8EW3Oqj#page=18))

내용을 바꿀 때는 무작위 값으로 교체하거나, 0.5에서 떨어진 거리를 조절하거나, 일정한 수만큼 옮겼습니다. 0.5까지의 거리를 절반으로 줄이니 Claude의 ECE는 0.174까지 커졌습니다. 반대로 확률을 약간 낮추는 변형이 때때로 유리한 현상은 시험 문항의 83%가 ‘아니요’였다는 사실과 연결해 설명합니다. (출처: [변형 방법](https://openreview.net/pdf?id=CJd8EW3Oqj#page=15), [저자 해석](https://openreview.net/pdf?id=CJd8EW3Oqj#page=16), [표 13](https://openreview.net/pdf?id=CJd8EW3Oqj#page=19))

**L.4–L.5.** Claude의 보정기를 Llama 1B에서 8B로 바꾸니 AUC가 0.744에서 0.752로 올랐습니다. 그보다 눈에 띄는 차이는 입력에서 나옵니다. 문항만 읽으면 0.650, 초기 확률도 읽으면 0.744, 추론문까지 읽으면 0.745입니다. 이 실험에서 작은 보정기가 활용한 정보 중 초기 확률의 몫이 컸습니다. (출처: [표 14·15](https://openreview.net/pdf?id=CJd8EW3Oqj#page=19))

### 📖 **Chapter M: Prompts**

모델은 질문과 판정 기준, 오늘 날짜와 마감일을 전달받습니다. 답하기 어렵더라도 기본 발생률을 택해 확률을 숫자로 내도록 했습니다. 확신도 분석에서는 방금 말한 확률에 어느 정도 자신이 있는지도 따로 묻습니다. 일반 응답에서 생성 온도는 0, 반복 응답을 평균 내는 실험에서는 1입니다. (출처: [그림 7](https://openreview.net/pdf?id=CJd8EW3Oqj#page=17), [그림 8](https://openreview.net/pdf?id=CJd8EW3Oqj#page=20))

## 실험 결과 심층 분석

처음 읽을 때는 83.7%라는 정확도가 높아 보였습니다. 그런데 시험 문항의 약 83%가 ‘아니요’였다면 모든 질문에 ‘아니요’라고 답해도 비슷한 정확도가 나옵니다. 그래서 저는 같은 질문들에 대해 **어느 사건에 더 높은 확률을 배정했는가**를 보여 주는 AUC와 확률이 실제 결과에서 얼마나 어긋났는지 보여 주는 브라이어 점수를 함께 봤습니다. (출처: [표 1](https://openreview.net/pdf?id=CJd8EW3Oqj#page=3), [시험 결과 비율](https://openreview.net/pdf?id=CJd8EW3Oqj#page=16))

Claude Sonnet 4를 쓴 두 BBC의 AUC는 결과만 학습할 때 0.732 ± 0.003, 사람 예측도 학습할 때 0.742 ± 0.007입니다. ±는 선택된 모델 다섯 개의 표준편차입니다. 이 차이에 대한 별도 통계적 유의성 검정과 신뢰구간은 논문에 보고되지 않았습니다. (출처: [선정 방식](https://openreview.net/pdf?id=CJd8EW3Oqj#page=13), [표 8](https://openreview.net/pdf?id=CJd8EW3Oqj#page=14))

## 기술적 함의와 응용

도입의 출시 회의로 돌아가 보겠습니다. 제가 일정을 조율하는 입장이라면 평균 70% 옆에 두 번째 팀의 다섯 숫자를 남겨 두겠습니다. 40%를 쓴 사람이 누구이고 어떤 일정을 전제로 했는지 물어볼 수 있으니까요.

BBC를 쓸 때도 높은 분산은 추가로 검토할 문항을 고르는 단서가 될 수 있습니다. 다만 실제로 누가 무엇 때문에 망설였는지까지 알려면 판단 근거를 따로 봐야 합니다. 특히 가격이 시간에 따라 움직인 자료와 여러 사람이 각자 써 낸 전망을 구별해 두어야 그 다음 질문을 제대로 고를 수 있습니다.
