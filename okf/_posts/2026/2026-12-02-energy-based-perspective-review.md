---
type: "Paper Review"
title: "[Paper Review] 머신러닝을 에너지로 읽기: 학습·추론·합성을 잇는 관점"
description: "에너지 함수·추론·학습의 세 선택으로 생성·표현·강화학습과 언어모델의 추론 시점 계산을 연결하고, 정규화와 합성의 정확성 조건을 분석합니다."
date: "2026-12-02"
tags:
  - "Paper Review"
  - "머신러닝"
  - "딥러닝"
  - "강화학습"
  - "NLP"
resource: "https://arxiv.org/abs/2611.14383v1"
generated:
  by: "process:blog-review"
  at: "2026-12-02T06:11:01+09:00"
sources:
  - id: "arxiv:2611.14383v1"
    resource: "https://arxiv.org/abs/2611.14383v1"
    title: "An Energy-Based Perspective on Machine Learning"
    authors:
      - "Bo Dai"
      - "Yilun Du"
    last_modified: "2026-11-10T17:37:22+00:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-02T06:11:01+09:00"
source_authors:
  - "Bo Dai"
  - "Yilun Du"
source_id: "2611.14383"
source_revision: "2611.14383v1"
source_title: "An Energy-Based Perspective on Machine Learning"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.14383v1"
visual_sources:
  - path: "/img/reviews/2026/energy-based-perspective-review/ebm-three-choices.svg"
    kind: "reviewer-diagram"
    source_url: "https://arxiv.org/pdf/2611.14383v1#page=3"
    page: 3
    figure: "원문 Figure 재현 아님; §1·8 기반"
    caption: "v1 PDF 3·62쪽의 표현·학습·추론 및 합성 관계에 근거해 새로 작성한 리뷰어 도식. 원문 그림 복제·크롭·번역 없음."
  - path: "/img/reviews/2026/energy-based-perspective-review/composition-rules.svg"
    kind: "reviewer-diagram"
    source_url: "https://arxiv.org/pdf/2611.14383v1#page=8"
    page: 8
    figure: "관련 Figure 1·2; 복제 아님"
    caption: "v1 §2.3 식 (19)–(23), PDF 8–10쪽에 근거한 곱·혼합·역전 조건의 리뷰어 도식. 관련 Figure 1·2의 복제·크롭·번역 없음."
  - path: "/img/reviews/2026/energy-based-perspective-review/inference-and-amortization.svg"
    kind: "reviewer-diagram"
    source_url: "https://arxiv.org/pdf/2611.14383v1#page=53"
    page: 53
    figure: "관련 Figure 11·15; 복제 아님"
    caption: "v1 §7.1·7.4·7.5 식 (156)·(163)–(167), PDF 53·59–61쪽의 추론과 상각 관계에 근거한 리뷰어 도식. Figure 11·15 복제·크롭·번역 없음."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/H_zns-r-LIY"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=H_zns-r-LIY">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

Bo Dai와 Yilun Du의 **An Energy-Based Perspective on Machine Learning**은 에너지 기반 모델(Energy-Based Model, EBM)을 머신러닝의 여러 모델군 중 하나로 소개하는 데서 출발하여, **무엇을 표현하고, 어떻게 추론하며, 무엇을 학습하는가**라는 공통 질문으로 분야 전체를 연결하는 튜토리얼입니다. 에너지는 물리적 에너지의 측정값일 필요가 없습니다. 데이터, 예측, 행동 같은 후보 구성이 서로 얼마나 잘 맞는지를 나타내는 스칼라 함수이며, 낮은 값이 더 적합한 구성을 뜻합니다. 학습은 이 함수의 지형을 바꾸고, 추론은 그 지형에서 표본이나 해를 찾습니다. (출처: [원문 §1, PDF 3–4쪽](https://arxiv.org/html/2611.14383v1#S1))

검토 대상은 **arXiv:2611.14383v1, 78쪽**입니다. arXiv 제출일은 **2026년 11월 10일**, PDF 표지의 날짜는 **11월 11일**입니다. Georgia Tech의 CSE 6243 강의를 바탕으로 한 문서이며, 새로운 단일 알고리즘과 자체 벤치마크를 제시하는 실험 논문으로 읽어서는 안 됩니다. 로봇 계획은 여러 응용 가운데 하나이고, 주제의 중심은 판별·생성·표현·의사결정·추론 시점 계산을 잇는 통합 관점입니다. 이 글은 지정된 버전의 전문과 부록을 분석하며, 인용된 개별 연구를 모두 별도로 재검증한 리뷰는 아닙니다. (출처: [서지와 제출 이력](https://arxiv.org/abs/2611.14383v1), [PDF 표지](https://arxiv.org/pdf/2611.14383v1#page=1))

원문 목차와 이 글의 상세 리뷰는 다음 순서를 따릅니다. 하위의 이름 붙은 논의도 해당 절 안에서 원래 순서로 다룹니다.

| 장 | 원제목과 하위 절 | PDF 쪽 |
|---|---|---|
| 1 | Introduction | 3–4 |
| 2 | A Brief Introduction to Energy-Based Models: 2.1 Energy-Based Models → 2.2 Beyond EBMs: Generalized Maximum Entropy → 2.3 Adaptability and Composability of EBMs → 2.4 Inference with EBMs → 2.5 Learning for EBMs → 2.6 Unified View through Contrastive Learning | 4–20 |
| 3 | Discriminative Models: 3.1 Logistic Regression and CRFs → 3.2 Structured Prediction Energy Networks | 20–23 |
| 4 | Generative Models: 4.1 Generative Adversarial Nets → 4.2 Normalizing Flows → 4.3 Diffusion and Flow Models → 4.4 Energy-Inspired Models → 4.5 Deep Equilibrium Models → 4.6 Autoregressive Models as Approximate Ancestral Samplers | 23–34 |
| 5 | Representation Learning: 5.1 Contrastive Representation Learning → 5.2 Word2vec → 5.3 BERT → 5.4 Diffusion Representations → 5.5 Representation-Induced Decisive Models | 34–42 |
| 6 | Reinforcement Learning and Planning through EBMs: 6.1 Naturally Induced EBM Policies → 6.2 RL for EBM Policies → 6.3 Inverse RL with EBMs → 6.4 RL with EBM World Models → 6.5 Planning with Trajectory EBMs | 42–53 |
| 7 | Inference-Time Computation: 7.1 Verifiers Define the Target → 7.2 Samplers for the Target → 7.3 Compositional Reasoning → 7.4 Amortizing Inference-Time Computation → 7.5 Best-of-N Sampling-Aware Fine-Tuning | 53–61 |
| 8 | Discussion | 61–63 |
| 부록 A | Overview of Methods, Table 3 | 77–78 |

## 핵심 기여와 혁신성

중요한 문제는 모델 이름이 많다는 사실보다, 같은 계산상의 난제가 서로 다른 언어로 반복된다는 점입니다. 예를 들어 생성 모델의 정규화, 대조학습의 음성 표본, 강화학습의 확률적 정책, 언어모델의 검증기 기반 탐색은 모두 가능한 구성의 상대적 점수를 어떻게 확률과 계산으로 바꾸는가에 관련됩니다. 저자들은 이를 **에너지 함수·추론 절차·학습 방법**의 세 선택으로 정리합니다. 기존 모델을 이 틀에서 해석하는 것이 문서의 기여이며, 각 연결을 이 논문에서 처음 발명했다고 주장하는 것은 아닙니다. (출처: [원문 §1·8](https://arxiv.org/html/2611.14383v1#S8))

특히 학습 방법을 음성 표본의 생성 방식으로 비교하고, 생성 모델을 잠재함수와 표본추출기의 관계로 비교하며, 사후학습과 추론 시점 탐색을 같은 목표 분포를 근사하는 서로 다른 계산 배치로 설명합니다. 여기서 독창적인 가치는 **알려진 방법들의 차이를 지우는 것이 아니라, 어떤 항과 조건이 달라지는지를 드러내는 교육적 조직화**에 있습니다. 에너지를 합칠 수 있다는 성질은 학습한 지식을 새 조건에 재사용하는 근거를 제공하지만, 정규화 가능성·척도·추론 정확성을 자동으로 해결하지 않습니다.

![에너지 함수가 표현하는 관계를 학습이 조정하고 표본추출이나 최적화가 사용하는 세 요소의 연결]({{ '/img/reviews/2026/energy-based-perspective-review/ebm-three-choices.svg' | relative_url }})

리뷰어 도식: 표현·학습·추론의 세 선택과 합성의 위치입니다. [v1 §1·8, PDF 3·62쪽](https://arxiv.org/pdf/2611.14383v1#page=3)에 근거한 새 개요이며, 원문 Figure를 재현하거나 크롭·번역한 이미지가 아닙니다.
{: .caption}

리뷰어의 관점에서 이 틀은 논문을 읽을 때 “새 모델이 무엇인가” 다음에 “정규화와 추론 비용을 어디로 옮겼는가”를 묻게 한다는 데 학습 가치가 있습니다. 다만 저자들도 §8에서 이 틀 자체가 실제 성능의 우열을 결정하지는 않는다고 명시합니다.

## 기술적 세부사항

이 튜토리얼의 비교 축은 다음과 같습니다. 에너지의 입력은 이미지 하나일 수도, 입력과 레이블의 쌍일 수도, 전체 궤적이나 완성된 응답일 수도 있습니다. **분배함수(partition function)**는 비정규화 점수를 모두 적분하거나 합하여 전체 확률을 1로 만드는 항입니다. **추론**은 확률분포에서 표본을 뽑는 일과 가장 낮은 에너지의 후보를 찾는 일을 모두 포함하므로, 두 출력을 구분해야 합니다.

| 비교 축 | 확인할 질문 | 대표적인 차이 |
|---|---|---|
| 표현 | 스칼라 에너지, 점수 벡터, 조건부 확률 중 무엇을 직접 매개변수화하는가? | 명시적 EBM과 확산 점수망, 자기회귀 모델 |
| 정규화 | 정확히 계산하는가, 비율에서 소거하는가, 근사하는가? | softmax, NCE, 변분 추정 |
| 추론 | 표본인가 최솟값인가, 매번 계산하는가 미리 학습하는가? | MCMC, MAP, 학습된 생성기 |
| 학습 | 양성 데이터와 무엇을 대조하는가? | 모델 표본, 짧은 체인, 잡음, 학습된 표본추출기 |
| 합성 | 어떤 분포·목적함수를 얻으며 그 계산은 정확한가? | 곱·혼합·역전, 확산 및 토큰별 합성의 보정 |

기본 식은 다음과 같습니다. $`E_\theta(x)`$는 매개변수 $`\theta`$를 가진 에너지, $`Z_\theta`$는 분배함수입니다. 연속 공간에서는 적분, 이산 공간에서는 합을 사용하며, 확률적 해석에는 $`0<Z_\theta<\infty`$가 필요합니다.

```math
p_\theta(x)=\frac{\exp(-E_\theta(x))}{Z_\theta},\qquad
Z_\theta=\int\exp(-E_\theta(x))\,dx.
```

에너지를 $`x`$로 미분한 음수는 **점수(score)**, 즉 로그밀도의 기울기입니다. 입력에 의존하지 않는 $`Z_\theta`$는 이 미분에서 사라지지만, 매개변수 $`\theta`$로 미분하는 학습에서는 일반적으로 사라지지 않습니다. 이 차이가 점수 정합과 최대우도학습을 구분하는 출발점입니다. 이후 수식은 원문의 번호를 함께 적고, 근사·극한·모델 가정은 해당 절에서 설명합니다. (출처: [원문 식 (1), (39)–(40), (52)](https://arxiv.org/html/2611.14383v1#S2))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

첫 장은 **표현·추론·합성**을 분리하여 전체 논지를 설정합니다. 에너지는 변수 사이의 관계와 제약을 저장하고, 추론은 관측하지 않은 변수의 값이나 원하는 결과를 찾아냅니다. 같은 관측·잠재변수의 결합 에너지에서 어느 변수를 고정하는가를 바꾸면 생성과 잠재표현 추론이 모두 가능하다는 예가 중요합니다. 모델을 한 방향의 입력→출력 함수로만 정의할 필요가 없다는 뜻입니다. (출처: [원문 §1, PDF 3–4쪽](https://arxiv.org/html/2611.14383v1#S1))

이어서 생성 모델의 밀도·점수·표본추출 절차, 자기지도학습의 짝 맞추기와 복원, 계획의 보상·비용·제약, 검증기를 이용하는 추론 시점 계산을 차례로 연결합니다. 특히 에너지의 합은 정규화 가능한 경우 비정규화 밀도의 곱에 대응하므로, 학습한 모델에 새로운 조건을 붙일 수 있습니다. 이 장의 기여는 모든 응용의 공통 질문을 제시하는 것이며, 다음 장은 그 질문에 답하는 정규화·추론·학습 도구를 구축합니다.

### 📖 **Chapter 2: A Brief Introduction to Energy-Based Models**

이 장은 뒤의 모든 연결을 위한 수학적 기반입니다. 기본 분포와 고전 모델에서 시작하여 일반화된 최대엔트로피, 합성, 추론, 학습을 차례로 다룬 뒤, 학습 방법들의 공통 대조 구조를 정리합니다.

#### 2.1 Energy-Based Models

결합분포 $`p_\theta(x,y)`$와 조건부분포 $`p_\theta(y\mid x)`$는 같은 $`E_\theta(x,y)`$를 사용해도 **정규화하는 변수의 범위**가 다릅니다. 전자는 $`x,y`$ 모두를, 후자는 $`y`$만 적분합니다. 따라서 같은 에너지를 재사용한다는 말은 같은 정규화 상수를 쓴다는 뜻이 아닙니다. (출처: [원문 §2.1, 식 (1)–(3), PDF 4쪽](https://arxiv.org/html/2611.14383v1#S2.SS1))

**Residual EBM**은 기본분포 $`p_0`$를 두고 $`p_\theta(x)\propto p_0(x)\exp(-\widetilde E_\theta(x))`$로 나타냅니다. 원문의 관계는 $`\widetilde E_\theta=E_\theta+\log p_0`$이며, 기본분포가 이미 유용하면 잔차 에너지만 학습하기 편리합니다. **Exponential Family**에서는 에너지가 자연매개변수에 선형인 $`-\theta^\top T(x)-\log h(x)`$가 됩니다. 충분통계 $`T`$와 기준측도 $`h`$를 가진 익숙한 확률분포가 EBM의 특수한 경우임을 보여 줍니다.

**Maximum Entropy Models**은 관측된 특징의 기대값을 맞추는 분포들 중 엔트로피가 최대인 분포를 선택합니다. 라그랑주 승수로 제약을 넣고 분포에 대해 최적화하면 특징의 선형결합을 지수화한 형태가 나옵니다. 에너지를 단순한 점수로 놓는 대신, 관측 제약에 가장 적은 추가 가정을 하는 분포로 유도할 수 있다는 설명입니다. **MRF와 CRF**에서는 그래프의 국소 요인 $`\psi_c`$를 곱한 확률을 $`E=-\sum_c\log\psi_c`$로 표현합니다. 조건부 무작위장(CRF)은 입력을 조건으로 두는 같은 구성입니다. (출처: [원문 식 (4)–(10), PDF 4–5쪽](https://arxiv.org/html/2611.14383v1#S2.SS1))

마지막으로 **Hopfield Network and (Restricted) Boltzmann Machine**은 대칭 연결의 이차 에너지와 확률적 갱신의 관계를 설명합니다. 제한 볼츠만 머신(RBM)은 가시변수와 잠재변수 사이에만 연결을 두므로 한 층이 주어졌을 때 다른 층의 성분들이 조건부 독립이 됩니다. 뒤에서 블록 Gibbs 추출과 닫힌 형태의 표현을 얻는 구조적 이유가 여기에 있습니다. 일반적인 EBM은 이러한 구조를 제한하지 않는 대신 분배함수와 표본추출이 어려워집니다.

#### 2.2 Beyond EBMs: Generalized Maximum Entropy

최대엔트로피에서 **분포 사이의 발산**과 **특징 제약의 허용 오차**를 바꾸는 두 방향을 구분합니다. 원문의 식 (12)는 기준측도 $`p_0`$에서의 볼록 발산 $`D(q\Vert p_0)`$를 최소화하면서 특징 기대값의 오차를 노름으로 제한합니다. KL 발산·균등 기준측도·오차 0일 때 고전 최대엔트로피가 됩니다. (출처: [원문 §2.2, 식 (12)–(14), PDF 6–7쪽](https://arxiv.org/html/2611.14383v1#S2.SS2))

먼저 $`f`$-발산의 생성함수 $`\varphi`$를 바꾸면 최적분포는 $`p_0(\varphi')^{-1}(\lambda^\top f-\lambda_0)`$ 형태가 됩니다. KL의 경우 지수족이지만, 일반적으로는 거듭제곱 꼬리나 유계 지지집합을 가진 변형 지수족이 나옵니다. 이어서 제약의 노름과 오차를 바꾸면 쌍대문제에서 정규화 항이 생기며, 특징을 재생커널 힐베르트 공간(RKHS)의 함수로 두면 비모수 커널 지수족으로 확장됩니다. 모든 일반화가 표준 $`\exp(-E)`$의 계산 특성을 그대로 갖는다는 주장은 아니며, **어떤 모델족과 규제가 선택되는가**를 최적화 문제에서 추적하는 절입니다.

#### 2.3 Adaptability and Composability of EBMs

**Composing EBM Set Functions**는 집합 안의 에너지를 0, 바깥을 큰 상수 $`C`$로 두고 논리 연산을 설명합니다. AND는 합, OR는 soft minimum인 $`-\log(e^{-E_A}+e^{-E_B})`$, 상대적 NOT은 $`E_B-E_A+C`$로 $`B\setminus A`$를 표현합니다. 유계집합의 여집합은 비유계일 수 있으므로 NOT을 상대적인 차집합으로 정의하는 점이 중요합니다. 유한한 $`C`$에서는 집합 밖 확률을 완전히 없애는 경성 제약과 구분해야 합니다. (출처: [원문 §2.3, 식 (15)–(18), Figure 1, PDF 7–8쪽](https://arxiv.org/html/2611.14383v1#S2.SS3))

**Composing EBM Probability Distributions**에서는 에너지의 최솟값뿐 아니라 값의 차이 전체가 중요해집니다.

```math
p_{\mathrm{prod}}(x)\propto p_1(x)p_2(x),\qquad E_{\mathrm{prod}}=E_1+E_2,
```

```math
E_{\mathrm{mix}}(x)=-\log\left(w_1\frac{e^{-E_1(x)}}{Z_1}
+w_2\frac{e^{-E_2(x)}}{Z_2}\right),\qquad w_1+w_2=1,
```

```math
p_{\mathrm{inv}}(x)\propto\frac{p_1(x)}{p_2(x)^\alpha},\qquad
E_{\mathrm{inv}}=E_1-\alpha E_2,\quad\alpha>0.
```

곱에서는 각 에너지의 상수가 새 정규화 상수로 흡수되지만, **혼합에서는 지정한 가중치를 얻으려면 $`Z_1,Z_2`$가 필요합니다**. 원시 soft minimum만 쓰면 가중치는 분배함수에 비례합니다. Figure 2의 예에서는 의도한 0.5 대신 넓은 성분의 가중치가 약 0.72가 됩니다. 혼합 성분을 먼저 뽑고 그 분포에서 표본을 뽑는 방식은 이 계산을 피하지만, 혼합을 다시 다른 에너지와 합성할 때는 상대 정규화가 필요합니다. 역전은 정규화되지 않을 수도 있습니다. $`p_i=\mathcal N(0,\sigma_i^2I)`$이면 식 (22)의 조건은 $`\alpha\sigma_1^2<\sigma_2^2`$입니다. (출처: [원문 식 (19)–(22), Figure 2, PDF 8–9쪽](https://arxiv.org/html/2611.14383v1#S2.SS3))

![곱은 에너지 합으로, 혼합은 정규화된 밀도의 가중합으로, 역전은 에너지 차로 표현되며 각기 다른 조건을 요구한다는 비교]({{ '/img/reviews/2026/energy-based-perspective-review/composition-rules.svg' | relative_url }})

리뷰어 도식: 곱·혼합·역전에서 보존해야 할 조건입니다. [v1 §2.3, 식 (19)–(23), PDF 8–10쪽](https://arxiv.org/pdf/2611.14383v1#page=8)에 근거하며, 관련 Figure 1·2를 복제하거나 크롭·번역하지 않고 새로 정리했습니다.
{: .caption}

**When Is a Composition Correct?**는 조건부 모델들을 단순 곱하는 위험을 Bayes 규칙으로 설명합니다. 조건들 $`c_i`$가 $`x`$가 주어졌을 때 조건부 독립이면 다음이 성립합니다.

```math
p(x\mid c_1,\ldots,c_n)\propto p(x)\prod_{i=1}^n\frac{p(x\mid c_i)}{p(x)},
\qquad
E(x\mid c_1,\ldots,c_n)=E(x)+\sum_{i=1}^n\bigl(E(x\mid c_i)-E(x)\bigr).
```

각 차이는 상수항을 제외한 조건 판별기의 에너지입니다. 사전분포 $`p(x)`$는 한 번만 세어야 하므로, $`n`$개 조건부 분포의 곱에는 $`p(x)^{n-1}`$의 중복을 보정해야 합니다. 또한 각 성분이 **합성이 실제로 질량을 두는 영역**에서 정확해야 합니다. 조건부 독립 가정과 학습 범위 밖 일반화는 서로 다른 요구사항입니다. (출처: [원문 식 (23), PDF 9–10쪽](https://arxiv.org/html/2611.14383v1#S2.SS3))

**What Does Composition Do?**는 $`K`$개 조건이 각각 $`M`$개 값을 가질 때 $`M^K`$ 조합 대신 $`KM`$개의 개별 조건부 관계를 학습한다는 재사용 논리를 제시합니다. 이는 조건을 만족하면 성립하는 구성상의 이점이며, 모든 과제에서의 실제 표본복잡도 측정 결과는 아닙니다. 공동 학습한 전문가들의 곱과, 따로 학습한 구성요소를 새로 결합하는 합성도 구분합니다.

**Adaptation**에서는 결합 에너지의 일부 변수를 고정하는 조건화, 고정된 기본모델에 잔차 에너지를 붙이는 적응, 새 목표를 에너지 항으로 추가하는 방법을 차례로 설명합니다. **Sampling from Compositions**에서는 회귀·마진 학습의 에너지가 보정된 로그밀도가 아닐 수 있다는 점, 따로 학습한 에너지의 척도가 달라 가중치가 역온도로 작용한다는 점, 합의 영역이 작아 추출이 더 어려워진다는 점을 밝힙니다. 특히 잡음 수준별 확산 점수의 합을 역확산에 넣는 것만으로 정확한 곱 분포 표본을 얻지는 못합니다. 다음 절의 추론 방법은 이 합성된 지형을 실제로 사용하는 도구입니다.

#### 2.4 Inference with EBMs

**Metropolis-Hastings Sampling**은 현재 $`x`$에서 제안분포 $`q(x'\mid x)`$로 후보를 만든 뒤 다음 확률로 수락합니다.

```math
\alpha(x,x')=\min\left\{1,
\frac{e^{-E_\theta(x')}q(x\mid x')}{e^{-E_\theta(x)}q(x'\mid x)}\right\}.
```

분배함수는 비율에서 소거됩니다. Gibbs 추출은 완전 조건부분포를 제안으로 써서 수락확률이 1이 되며, 미분 가능한 연속변수에서는 다음 Langevin 갱신을 사용할 수 있습니다.

```math
x^{(t+1)}=x^{(t)}-\eta\nabla_xE_\theta(x^{(t)})+\sqrt{2\eta}\,\xi^{(t)},
\qquad\xi^{(t)}\sim\mathcal N(0,I).
```

유한 보폭의 무보정 Langevin은 편향이 있습니다. Metropolis 수락을 붙인 MALA는 이산화 오차를 보정하며, 유한 번 실행한 체인이 이미 정상분포에 도달했다는 보장과는 구분됩니다. Hamiltonian Monte Carlo(HMC)는 운동량과 운동에너지를 추가해 여러 leapfrog 이동 후 수락하므로 먼 거리로 이동할 수 있습니다. 원문은 보폭과 이동 횟수의 교환관계, 이를 조절하는 No-U-Turn 추출기, leapfrog 한 번일 때 MALA와의 연결까지 다룹니다. (출처: [원문 §2.4, 식 (24)–(28), PDF 11–12쪽](https://arxiv.org/html/2611.14383v1#S2.SS4))

**Amortized Sampling via Variational Inference**는 매번 긴 체인을 실행하는 대신 쉽게 추출할 수 있는 $`q_\phi`$를 학습합니다. 추론 비용을 훈련 때 지불하고 여러 표본에 나누는 것을 상각(amortization)이라고 합니다.

```math
\mathrm{KL}(q_\phi\Vert p_\theta)
=\mathbb E_{q_\phi}[E_\theta]-H(q_\phi)+\log Z_\theta,
\qquad
\log Z_\theta\geq\mathbb E_{q_\phi}[-E_\theta]+H(q_\phi).
```

여기서는 $`\phi`$를 최적화하므로 $`\log Z_\theta`$가 상수입니다. 에너지 항은 좋은 영역으로 끌어당기고 엔트로피 $`H`$는 한 점으로의 붕괴를 막습니다. 연속·재매개변수화 가능한 생성기는 에너지 기울기를 이용하고, 이산·비미분 가능 출력은 로그확률의 미분을 이용하는 REINFORCE 추정량을 쓸 수 있습니다. 후자는 더 일반적이지만 분산이 커 기준값으로 조절합니다. 역방향 KL은 일부 모드에 집중할 수 있으며, 학습된 분포를 MCMC의 초기값이나 MH 제안으로 사용해 두 접근을 결합할 수 있습니다. (출처: [원문 식 (29)–(32), PDF 12–13쪽](https://arxiv.org/html/2611.14383v1#S2.SS4))

**Prediction**은 표본 대신 최대사후확률(MAP) 후보 $`\widehat y\in\arg\min_yE_\theta(x,y)`$를 반환합니다. 이 최소화 규칙은 확률분포가 정규화되지 않더라도 최솟값이 존재하면 사용할 수 있습니다. 이산 레이블은 열거, 연속 후보는 경사하강, 구조적 출력은 조합 탐색을 적용합니다. 에너지가 $`\|y-f_\theta(x)\|^2/(2\sigma^2)`$이면 최솟값이 한 번의 신경망 계산 $`f_\theta(x)`$로 주어집니다. 일반 비볼록 에너지의 반복 최적화가 전역해를 보장하지는 않습니다.

#### 2.5 Learning for EBMs

**Maximum Likelihood Estimation**은 데이터의 음의 로그우도를 최소화합니다. 여기서는 $`Z_\theta`$가 학습변수에 의존하므로 다음 두 항이 모두 필요합니다.

```math
L_{\mathrm{NLL}}=\mathbb E_{p_d}[E_\theta(x)]+\log Z_\theta,
\qquad
\nabla_\theta L_{\mathrm{NLL}}
=\mathbb E_{p_d}[\nabla_\theta E_\theta(x)]
-\mathbb E_{p_\theta}[\nabla_\theta E_\theta(x)].
```

$`p_d`$는 데이터분포입니다. 경사하강에서는 첫 항이 데이터의 에너지를 낮추고, 두 번째 **negative phase**가 현재 모델이 내놓는 후보의 에너지를 올립니다. 두 번째 항을 없애면 잘못된 저에너지 영역을 제어할 수 없습니다. 식 (41)의 대리 손실은 표본분포에 stop-gradient를 두어 같은 기울기를 얻는 표현이며, 모델분포까지 무심코 미분하는 손실과 다릅니다. 모델 표본을 정확히 얻기 어렵다는 점이 뒤의 대안들을 만듭니다. (출처: [원문 §2.5, 식 (37)–(41), PDF 14쪽](https://arxiv.org/html/2611.14383v1#S2.SS5))

**Noise Contrastive Estimation**(잡음 대조 추정, NCE)은 데이터와 알려진 잡음을 분류합니다. Binary NCE는 $`-E_\theta(x)-\log p_n(x)-c-\log\nu`$를 로짓으로 쓰며, $`\nu`$는 데이터 한 개당 잡음 개수, $`c`$는 학습하는 로그분배함수입니다. 충분한 모델족 등 원문의 조건 아래 올바른 해에서 $`c=\log Z_\theta`$가 됩니다. Ranking NCE는 데이터 하나와 잡음 $`K`$개 가운데 진짜를 찾으며, 각 후보의 로짓은 $`-E_\theta(x_k)-\log p_n(x_k)`$입니다. 공통 정규화 항이 softmax에서 소거되어 입력별 분배함수가 다른 조건부 모델에 편리하지만, 정규화 상수 자체는 복구하지 않습니다. 잡음은 데이터가 있는 곳을 덮어야 하며, 너무 쉽게 구별되면 분류에 성공해도 유용한 밀도 관계를 배우기 어렵습니다. (출처: [원문 식 (42)–(48), PDF 14–15쪽](https://arxiv.org/html/2611.14383v1#S2.SS5))

**Pseudolikelihood Estimation**은 전체 우도 대신 $`\prod_jp_\theta(x_j\mid x_{-j})`$를 학습합니다. 한 변수만 정규화하면 되므로 어휘집합을 열거할 수 있지만, 주변 변수까지 모르는 상황을 직접 학습하지 않아 전역 상호작용에는 데이터 효율이 떨어질 수 있다고 원문이 설명합니다. 연결 논의에서는 masked diffusion이 한 변수만 가리는 대신 여러 가림 비율을 평균한다는 점을 도입합니다. 선형 스케줄에서는 각 위치를 확률 $`t`$로 가리고 손실에 $`1/t`$를 곱합니다. 원문은 이 평균이 임의 순서의 자기회귀 분해와 연결되어 음의 로그우도의 상계를 이루는 반면, 의사우도 자체는 우도의 경계가 아니라고 구분합니다. 단일 에너지에서 유도한 조건부들은 하나의 결합분포와 일관되지만, 직접 매개변수화한 가림 예측망에는 이 일관성이 자동 보장되지 않습니다. (출처: [원문 식 (49)–(51), PDF 15–16쪽](https://arxiv.org/html/2611.14383v1#S2.SS5))

**Score Matching**은 밀도 대신 로그밀도 기울기를 맞춥니다. 매끄러움과 경계 조건 아래 부분적분하면 모르는 데이터 점수 없이 학습할 수 있습니다.

```math
\nabla_x\log p_\theta(x)=-\nabla_xE_\theta(x),\qquad
L_{\mathrm{SM}}=\mathbb E_{p_d}\left[
\frac12\|\nabla_xE_\theta(x)\|^2-\mathrm{tr}(\nabla_x^2E_\theta(x))\right].
```

Hessian의 trace 앞은 **음수**입니다. Sliced score matching은 무작위 방향으로 계산을 줄이고, denoising score matching은 잡음 $`\widetilde x=x+\sigma\epsilon`$를 넣어 알려진 잡음 점수에 맞춤으로써 2차 미분을 피합니다. 이때 학습 대상은 원래 분포가 아니라 잡음이 더해진 분포의 점수입니다. 원문이 밝힌 한계는 낮은 밀도 영역에서 점수가 부정확해 모드 사이 혼합이 나빠질 수 있다는 점과 연속·미분 가능 변수의 요구입니다. 이산변수에서는 이웃 상태의 확률비를 맞추는 ratio matching이 유사한 역할을 합니다. (출처: [원문 식 (52)–(55), PDF 16–17쪽](https://arxiv.org/html/2611.14383v1#S2.SS5))

**Adversarial Training**은 변분 등식 $`\log Z_\theta=\max_q\{\mathbb E_q[-E_\theta]+H(q)\}`$를 음의 로그우도에 넣어 min–max 문제를 만듭니다. 에너지는 데이터와 생성 표본을 대조하고, 생성기는 낮은 에너지를 찾되 엔트로피를 유지합니다. 내부 최적화가 정확하면 생성기는 해당 EBM이고 최대우도와 연결됩니다. 실제 생성기가 뒤처지면 음의 로그우도 하계만 낮출 수 있다는 점을 원문은 명시합니다. (출처: [원문 식 (56)–(58), PDF 17–18쪽](https://arxiv.org/html/2611.14383v1#S2.SS5))

**Regression Training**은 다른 계열입니다. IREM은 $`K`$번 에너지 경사하강 뒤의 예측을 정답으로 회귀하며, 원문은 마지막 갱신까지의 잘린 역전파와 replay buffer를 설명합니다. EqM은 $`x_\gamma=(1-\gamma)x+\gamma\epsilon`$에서 시간 입력 없이 국소 갱신장을 회귀합니다. 명시적 에너지 변형 EqM-E의 목표는 $`\nabla E_\theta(x_\gamma)`$를 $`(\epsilon-x)c(\gamma)`$에 맞추며 $`c(0)=0`$입니다. 두 방법은 분배함수를 피하지만, 최적화 결과나 갱신장을 학습하는 것이 $`e^{-E}/Z`$의 최대우도나 평형 표본추출과 같은 일은 아닙니다. 유한 단계로 훈련했다고 더 오래 최적화하면 반드시 좋아진다는 보장도 없습니다. (출처: [원문 식 (59)–(62), PDF 18쪽](https://arxiv.org/html/2611.14383v1#S2.SS5))

#### 2.6 Unified View through Contrastive Learning

이 절은 회귀 학습을 예외로 두고 다음 대조 구조를 중심에 놓습니다.

```math
\nabla_\theta L
=\mathbb E_{p_d}[\nabla_\theta E_\theta]
-\mathbb E_q[\nabla_\theta E_\theta].
```

$`q=p_\theta`$이면 최대우도이고, 다른 학습법은 더 싼 음성 표본이나 가중 측도를 사용합니다. **Short MCMC Chains**의 CD는 데이터에서 시작한 $`k`$단계 체인, persistent CD는 이전 반복의 표본에서 이어지는 체인입니다. 짧은 체인이 방문하지 않는 잘못된 모드는 충분히 교정되지 않을 수 있습니다. 잡음에서 짧게 실행하는 에너지와 그 절차가 생성기로 유효하다는 것과, 그 에너지가 정확한 밀도라는 것은 별개입니다. (출처: [원문 §2.6, 식 (63), Figure 3·Table 1, PDF 19쪽](https://arxiv.org/html/2611.14383v1#S2.SS6))

**Pseudolikelihood as One Gibbs Step**은 데이터에서 변수 하나를 골라 조건부로 다시 뽑은 표본을 음성으로 쓰는 형태입니다. 블록을 다시 뽑는 composite likelihood는 도달하는 이웃을 넓힙니다. **Score Matching as One Langevin Step**은 보폭 $`\eta/2`$로 데이터에서 한 번 이동한 표본을 고정하고 Taylor 전개했을 때의 극한입니다.

```math
\mathbb E_{p_d}[\nabla_\theta E_\theta(x)]-
\mathbb E[\nabla_\theta E_\theta(x')]
=\frac{\eta}{2}\nabla_\theta L_{\mathrm{SM}}+o(\eta).
```

따라서 유한 보폭 한 번과 점수 정합이 정확히 같다는 주장이 아닙니다. Minimum probability flow와 Stein discrepancy 계열도 한 번의 고정된 이동으로 연결됩니다. (출처: [원문 식 (64)–(65), PDF 20쪽](https://arxiv.org/html/2611.14383v1#S2.SS6))

**NCE as Importance Sampling**에서 binary NCE의 음성 항은 $`(p_d+\nu p_n)\,\mathrm{sigm}(h_{\theta,c})`$라는 가중 측도이며, 학습 도중 항상 정규화된 확률밀도라고 읽어서는 안 됩니다. 올바른 해 $`p_{\theta,c}=p_d`$에서 모델분포와 일치합니다. Ranking NCE는 잡음을 제안으로 쓰는 자기정규화 중요도 추정입니다. **Learned Samplers**에서는 적대학습이 이 음성 표본추출기 자체를 학습해 현재 에너지를 따라가게 한다고 정리합니다. 다음 장부터는 같은 틀이 실제 모델에서 어떻게 구체화되는지 보여 줍니다.

| 학습 방법 | 음성 표본 또는 가중 방식 | 최대우도와 다른 지점 |
|---|---|---|
| MLE | 현재 모델 $`p_\theta`$ | 정확한 모델 기대값이면 차이 없음 |
| CD / persistent CD | 데이터 또는 이전 표본에서 짧은 MCMC | 미수렴·매개변수 변화에 대한 지연 |
| 의사우도 / composite likelihood | 데이터에서 변수 하나 / 블록의 Gibbs 재추출 | 국소 범위 |
| 점수 정합 | 데이터에서 한 번의 작은 Langevin 이동의 극한 | 국소성, $`\eta\to0`$ 조건 |
| Binary NCE | 데이터·잡음에 분류확률 가중 | 올바른 해에서 모델분포와 일치 |
| Ranking NCE | 잡음 후보의 자기정규화 중요도 가중 | 유한 $`K`$와 잡음 선택 |
| 적대학습 | 학습된 $`q`$ | 현재 $`p_\theta`$를 따르는 정도 |

표는 원문 Table 1(PDF 19쪽)의 비교 축을 한국어로 다시 정리한 것입니다. 수렴·국소성 조건을 생략하면 “모든 방법이 같은 학습”이라는 잘못된 결론이 되므로 차이를 마지막 열에 유지했습니다.

### 📖 **Chapter 3: Discriminative Models**

판별학습은 입력 $`x`$를 고정하고 출력 $`y`$의 에너지를 비교하는 조건부 EBM입니다. 이 장의 역할은 EBM이 항상 비싼 MCMC를 요구한다는 인상을 바로잡는 것입니다. 출력집합과 에너지 구조에 따라 정규화와 추론이 정확하게 가능할 수도 있습니다. (출처: [원문 §3, PDF 20–23쪽](https://arxiv.org/html/2611.14383v1#S3))

#### 3.1 Logistic Regression and CRFs

**Logistic Regression**의 에너지는 $`E_\theta(x,y)=-w_y^\top f(x)-b_y`$이며, 음의 에너지의 softmax가 클래스 확률입니다. 클래스 수 $`K`$를 모두 합하면 negative phase를 정확히 계산할 수 있습니다. 식 (70)의 가중치 기울기는 $`(p_\theta(k\mid x)-\mathbf1[y=k])f(x)`$이므로, 표준 교차엔트로피가 EBM 최대우도의 정확한 특수 사례가 됩니다. 고정 특징에서는 볼록이지만 특징망까지 함께 훈련하면 같은 볼록성 주장은 적용되지 않습니다. (출처: [원문 §3.1, 식 (68)–(70), Algorithm 1, PDF 21쪽](https://arxiv.org/html/2611.14383v1#S3.SS1))

**Linear-Chain CRF**는 위치별 점수와 인접 레이블 전이점수의 합을 에너지로 사용합니다. 길이 $`T`$의 출력은 $`K^T`$개지만, forward 알고리즘이 $`O(TK^2)`$에 분배함수를 계산합니다. forward–backward로 국소 주변확률을 얻어 모델 기대값을 계산하고, 예측은 합을 최댓값으로 바꾼 Viterbi로 해결합니다. **General CRFs**에서는 트리와 낮은 treewidth 구조는 정확한 계산을 확장할 수 있지만, 고리가 있는 일반 그래프는 근사 주변확률·의사우도·Gibbs CD 등이 필요합니다. (출처: [원문 식 (71)–(72), PDF 21–22쪽](https://arxiv.org/html/2611.14383v1#S3.SS1))

**Max-Margin Training**은 확률 정규화 대신 정답과 잘못된 저에너지 출력의 간격을 학습합니다. Structured perceptron, max-margin Markov network, structured SVM은 MAP 또는 손실을 더한 MAP를 사용하므로 분배함수를 요구하지 않습니다. 낮은 에너지를 선호한다는 점은 같아도, 그 값이 보정된 로그확률이라는 해석까지 따라오는 것은 아닙니다.

#### 3.2 Structured Prediction Energy Networks

**Energy**에서 SPEN은 출력 전체를 받는 깊은 망으로 레이블 상호작용을 모델링합니다. 원문의 다중레이블 예는 입력에서 각 레이블을 점수화하는 국소 항과 레이블 벡터 전체의 전역 항을 합칩니다. 그래프를 미리 제한하지 않으므로 멀리 떨어진 출력 관계도 표현할 수 있습니다. **Inference**는 이진 출력을 $`[0,1]^L`$로 완화하고 투영 경사하강한 뒤 이진화합니다. 비볼록 문제이므로 초기값과 반복 횟수에 영향을 받습니다. (출처: [원문 §3.2, 식 (73)–(74), PDF 22쪽](https://arxiv.org/html/2611.14383v1#S3.SS2))

**Learning**은 structured hinge의 손실 증강 추론을 사용합니다. 정답 에너지를 낮추고, 과제 손실이 큰데 에너지가 낮은 후보를 올립니다. 선형 structured SVM의 볼록 훈련 및 정확한 구조적 추론과 달리, 깊은 에너지는 훈련과 내부 추론이 모두 근사가 됩니다. End-to-end SPEN은 고정 횟수의 최적화 뒤 과제 손실을 역전파하고, deep value network는 과제 점수를 회귀하며, inference network는 최솟값을 별도 망으로 근사합니다. 이 장은 **표현력과 정확한 계산 사이의 교환관계**를 보여 주며, 다음 장은 같은 문제를 생성분포와 표본추출기에 적용합니다.

### 📖 **Chapter 4: Generative Models**

생성 모델을 비교하는 핵심은 **잠재함수와 표본추출기를 어떻게 묶는가**입니다. 자유로운 에너지는 표현이 간단해도 표본추출이 비싸고, 다른 모델들은 구조를 제한하거나 계산을 학습하여 비용을 옮깁니다. (출처: [원문 §4, PDF 23–34쪽](https://arxiv.org/html/2611.14383v1#S4))

#### 4.1 Generative Adversarial Nets

**Entropy-Regularized GAN**은 §2.5의 min–max 문제에서 $`q_\phi`$를 암묵적 생성기로 둡니다. 충분한 모델족과 최적화 조건 아래 $`q_\phi=p_\theta=p_d`$가 되어 에너지와 표본추출기가 모두 남습니다. 암묵적 생성기의 엔트로피를 계산하기 어려워 추정이나 경계가 필요하다는 점은 그대로입니다. (출처: [원문 §4.1, 식 (76), PDF 24쪽](https://arxiv.org/html/2611.14383v1#S4.SS1))

**The Original GAN**은 다른 해석이 필요합니다. 고정 생성기에 대한 최적 판별기의 로짓은 $`\log p_d-\log q_\phi`$라는 **밀도비**이며, 생성기가 데이터를 맞추면 판별기는 $`1/2`$로 상수가 됩니다. $`\log q_\phi`$를 모르면 이 판별기만으로 데이터 에너지를 복구할 수 없습니다. 또한 생성기 목적함수에 엔트로피가 없으므로, 고정 점수에 대한 최적 반응이 해당 Gibbs 분포를 따르도록 강제되지 않습니다. 원문은 이를 모드 붕괴의 한 원인으로 설명합니다. (출처: [원문 식 (77), PDF 24쪽](https://arxiv.org/html/2611.14383v1#S4.SS1))

**Other GAN Variants**에서는 $`f`$-GAN도 밀도비를 학습하며, Wasserstein GAN의 critic은 거리의 변분 표현을 위한 함수라고 구분합니다. WGAN의 대조 모양이 식 (41)과 닮았어도 생성 표본이 critic의 Gibbs 분포를 따른다는 조건이 없으므로 최대우도 기울기는 아닙니다. 원문 Table 2의 결론은 아래처럼 정리할 수 있습니다.

| 모델 | 판별기의 역할 | 생성기 엔트로피 | 학습 뒤 명시적 에너지 해석 |
|---|---|---|---|
| Original GAN | 데이터 대 생성 표본 분류 | 없음 | 최적점에서 판별기는 상수 |
| Wasserstein GAN | Lipschitz critic으로 거리 비교 | 없음 | critic이 로그밀도일 필요 없음 |
| 엔트로피 정규화 GAN | 에너지의 최대우도학습 | 있음 | 이상적 해에서 $`-\log p_d+\mathrm{const}`$ |

[원문 Table 2, PDF 25쪽](https://arxiv.org/pdf/2611.14383v1#page=25)를 내용 대조하여 정리했습니다. 세 모델을 단순히 “판별기가 에너지인 GAN”으로 묶으면 정규화와 생성분포의 관계를 놓칩니다.

#### 4.2 Normalizing Flows

**Change of Variables**는 단순분포 $`p_0(z)`$의 표본을 가역·미분 가능 함수 $`x=g_\theta(z)`$로 옮깁니다. 역함수 Jacobian의 절댓값 행렬식이 부피 변화에 따른 밀도 보정을 담당합니다. Coupling layer와 autoregressive flow는 삼각 Jacobian, Glow는 가역 $`1\times1`$ 합성곱을 이용하며, 연속 흐름은 trace의 시간 적분으로 이 항을 계산합니다.

**Normalizing Flows as EBMs**에서는 다음 음의 로그밀도를 에너지로 놓습니다.

```math
E_\theta(x)=-\log p_0(g_\theta^{-1}(x))
-\log\left|\det\frac{\partial g_\theta^{-1}(x)}{\partial x}\right|,
\qquad Z_\theta=1.
```

**Learning and Sampling**은 정확합니다. $`Z_\theta=1`$이 모든 매개변수에서 유지되므로 $`\nabla_\theta\log Z_\theta=0`$이고, MLE에서 모델 기대값에 해당하는 negative phase가 0이 됩니다. 이는 그 항을 임의로 생략한 것이 아니라, 정규화를 구조에 넣은 결과입니다. 표본은 $`z\sim p_0`$를 $`g_\theta`$에 한 번 통과시켜 얻습니다. 기준분포가 비정규화 EBM이면 전체 분배함수도 그 기준분포의 값으로 유지됩니다. (출처: [원문 §4.2, 식 (78)–(79), PDF 25–26쪽](https://arxiv.org/html/2611.14383v1#S4.SS2))

**Normalizing Flows and General EBMs**에서는 정확한 밀도가 변분 표본추출기의 엔트로피 계산이나 NCE의 잡음 확률에 유용하다고 설명합니다. **Limitations**는 원문이 밝힌 구조적 비용입니다. 입출력 차원이 같아 병목을 둘 수 없고, 계산하기 쉬운 Jacobian을 요구하며, 가역성의 위상 제약 때문에 분리된 모드 사이에 급격한 변환이 필요할 수 있습니다. 자유로운 EBM은 이런 구조 제약을 줄이는 대신 정규화 계산을 부담합니다.

#### 4.3 Diffusion and Flow Models

**Diffusion Models**는 $`x_t=\alpha_tx_0+\sigma_t\epsilon`$로 데이터를 훼손하고 잡음을 예측합니다. **Flow Models**는 같은 경로에서 속도 $`\dot\alpha_tx_0+\dot\sigma_t\epsilon`$를 회귀합니다. 원문은 **데이터가 $`t=0`$, 잡음이 $`t=1`$**인 시간 방향을 사용합니다. 생성은 반대 방향으로 적분하므로, 반대 관례의 flow 설명과 부호를 섞지 않아야 합니다. (출처: [원문 §4.3, 식 (80)–(82), PDF 26–27쪽](https://arxiv.org/html/2611.14383v1#S4.SS3))

**Tweedie’s Formula**는 Gaussian 훼손에서 조건부 평균과 점수를 연결합니다.

```math
\nabla_x\log p_t(x)=\frac{\alpha_t\mathbb E[x_0\mid x_t=x]-x}{\sigma_t^2},
\qquad
\mathbb E[x_0\mid x_t=x]=\frac{x+\sigma_t^2\nabla_x\log p_t(x)}{\alpha_t}.
```

$`\sigma_t>0`$인 잡음 수준에서 점수를 쓰고, 두 번째 표현은 $`\alpha_t\ne0`$인 구간에서 사용합니다. **Diffusion Models as EBMs**는 $`\nabla\log p_t=-\nabla E_\theta(\cdot,t)`$를 대입해 최적 잡음 예측 $`\epsilon^\star=\sigma_t\nabla E_\theta`$, 데이터 예측, 속도가 모두 에너지 기울기의 변형임을 보입니다. 이 연결은 연속변수와 Gaussian 훼손에 대한 것이며, 이산 확산에서는 이웃 확률비나 조건부 확률이 그 역할을 대신합니다. (출처: [원문 식 (83)–(85), PDF 27쪽](https://arxiv.org/html/2611.14383v1#S4.SS3))

**The Difference Is the Parameterization**은 세 차이를 짚습니다. 스칼라 에너지에서 미분한 점수는 보존장, 즉 어떤 잠재함수의 기울기이지만 직접 출력한 벡터장은 그럴 필요가 없습니다. 명시적 에너지는 상수를 제외한 로그밀도를 평가할 수 있어 MH와 HMC를 사용할 수 있습니다. 반면 점수를 얻기 위한 추가 역전파가 필요하며, 원문은 비교 가능한 생성 품질이지 더 좋은 품질을 일괄 입증한 것은 아니라고 설명합니다.

합성에서 이 차이가 선명해집니다. “두 분포를 곱한 뒤 잡음을 더하기”와 “각각 잡음을 더한 뒤 곱하기”는 같지 않습니다. 따라서 각 $`t`$에서 점수들을 합하면 **그 수준의 곱 분포의 점수**는 되더라도, **원래 곱 분포를 훼손한 분포의 점수**가 되지는 않습니다. 원문 Figure 4는 인용 연구 Du et al. [55]의 2차원 곱·혼합 예에서, 단순 역확산과 에너지 위의 annealed HMC가 다른 표본을 만드는 모습을 보여 줍니다. 정확도 백분율을 보고한 그래프가 아니라 이 비가환성을 시각화한 예입니다. (출처: [원문 Figure 4, PDF 28쪽](https://arxiv.org/pdf/2611.14383v1#page=28))

**Guided Sampling as a Product of Distributions**에서 classifier guidance는 $`p_t(x)p_t(y\mid x)^w`$를, classifier-free guidance(CFG)는 다음을 가리킵니다.

```math
\widetilde p_t(x\mid y)\propto
\frac{p_t(x\mid y)^{1+w}}{p_t(x)^w}
\propto p_t(x)p_t(y\mid x)^{1+w}.
```

이 문서의 CFG 가중치 관례는 조건부 계수가 $`1+w`$입니다. 각각의 잡음 수준에서는 이 분포에 대한 Langevin을 충분히 수행하거나 MH 보정을 적용할 수 있지만, 합한 점수를 역과정에 그대로 넣는 통상적 guidance는 일반적으로 목표 곱 분포의 근사 추출입니다. 유한 체인과 학습 오차까지 없어지는 것으로 읽어서는 안 됩니다. (출처: [원문 식 (86)–(88), PDF 28–29쪽](https://arxiv.org/html/2611.14383v1#S4.SS3))

#### 4.4 Energy-Inspired Models

이 절은 “실제 표본이 나오는 **유한 계산 절차**를 모델로 삼으면 어떠한가”를 묻습니다. 일반 EBM의 평형분포와 실제 근사 추출기의 출력 사이 차이를 숨기지 않고, 추출기가 정의하는 분포의 우도를 학습합니다. **Self-Normalized Importance Sampling**(SNIS)의 이 절에서 목표는 잔차 EBM $`p_\theta(x)\propto\pi(x)e^{-E_\theta(x)}`$입니다. 따라서 제안분포 $`\pi`$에서 $`K`$개를 뽑고 $`e^{-E_\theta}`$로 가중 선택합니다. 유한 $`K`$에서는 목표 EBM과 다른 분포지만 절차 자체의 정확한 표본이며, $`K\to\infty`$에서 적절한 조건 아래 EBM으로 접근합니다. 후보들을 잠재변수로 놓은 우도 하계는 에너지와 무관한 항을 제외하면 ranking NCE와 연결됩니다. 절은 이어서 잘린 rejection sampler도 설명합니다. (출처: [원문 §4.4, 식 (89), PDF 29쪽](https://arxiv.org/html/2611.14383v1#S4.SS4))

**Hamiltonian Importance Sampling**은 제안에서 얻은 한 표본과 운동량을 에너지 기울기로 이동시킵니다. 원문의 부피 보존 조건은 운동량 재척도 계수들의 곱이 1이라는 것입니다. 끝 운동량을 잠재변수로 둔 우도 하계를 최대화하며, 전 궤적을 실행하고 역전파합니다. 훈련 중 생성 궤적을 실행하지 않는 확산 회귀와 구별되는 비용입니다. (출처: [원문 식 (90), PDF 29–30쪽](https://arxiv.org/html/2611.14383v1#S4.SS4))

**Modern Hopfield Networks**는 저장 패턴의 log-sum-exp와 이차 항을 결합한 에너지를 최소화합니다. 갱신은 $`\xi_{\mathrm{new}}=X\,\mathrm{softmax}(\beta X^\top\xi)`$이며, 유사한 패턴의 가중평균으로 상태를 바꿉니다. 원문은 queries·keys·values와 $`\beta=1/\sqrt{d_k}`$를 대응시키면 Transformer attention 한 단계와 연결된다고 설명합니다. 이것은 저장 패턴 검색과 특정 에너지 갱신의 관계이며, 모든 Transformer가 전역 에너지를 끝까지 최소화한다는 주장은 아닙니다. 이 반복을 고정점까지 생각하면 다음 절로 이어집니다. (출처: [원문 식 (91), PDF 30쪽](https://arxiv.org/html/2611.14383v1#S4.SS4))

#### 4.5 Deep Equilibrium Models

**Fixed-Point Layers**는 출력 $`z^\star=f_\theta(z^\star,x)`$를 층의 정의로 삼습니다. 같은 층을 여러 번 펼치는 대신 근 찾기 알고리즘을 사용하고, 암묵함수 미분의 $`(I-\partial f/\partial z)^{-1}`$ 항으로 학습합니다. 적절한 미분 가능성과 가역성 조건 아래 반복을 모두 저장할 필요가 없다는 이점입니다. (출처: [원문 §4.5, 식 (92)–(93), PDF 30쪽](https://arxiv.org/html/2611.14383v1#S4.SS5))

**Learning DEQs**는 정답이 있는 조건부 과제와 잡음에 대응하는 정답이 없는 무조건부 생성을 구분합니다. 전자는 고정점의 과제 손실을 미분합니다. 후자는 확산 모델 증류로 짝을 만들거나, 가역 고정점으로 우도를 얻거나, 확산 denoiser 안에 고정점 층을 넣거나, EqM을 사용할 수 있습니다. EqM의 시간 비의존 장은 여러 잡음 수준의 조건부 평균입니다. 따라서 데이터 지점의 정확한 평형은 그 점에 도달한 훼손 표본들이 거의 $`\gamma\approx0`$에서 왔다는 조건에 의존하며, 저차원에서는 느슨할 수 있다고 원문이 밝힙니다. (출처: [원문 식 (94)–(95), PDF 31쪽](https://arxiv.org/html/2611.14383v1#S4.SS5))

**Connection to EBMs**에서 $`f(z,x)=z-\eta\nabla_zE(x,z)`$로 선택하면 고정점은 에너지의 **정지점**입니다. 안정적으로 수렴한 최소화 절차와 연결할 수 있지만, 정지점이라는 식만으로 모든 고정점이 최솟값인 것은 아닙니다. 더구나 일반 DEQ의 Jacobian은 대칭일 필요가 없어 스칼라 에너지의 기울기로 표현되지 않을 수 있으며, 존재·유일성도 자동 보장되지 않습니다. 원문은 유일한 고정점을 보장하도록 제한한 monotone operator 계열을 구분합니다.

#### 4.6 Autoregressive Models as Approximate Ancestral Samplers

**Fixed-Order Factorization of an EBM**은 연쇄법칙 자체가 정확하다는 데서 출발합니다. 다만 일반 에너지에서 $`p(x_i\mid x_{\lt i})`$를 계산하려면 아직 생성하지 않은 $`x_{\gt i}`$를 모두 주변화해야 합니다. 자기회귀 모델은 이 어려운 주변합을 작은 에너지 $`e_\theta(v;x_{\lt i})`$의 softmax로 직접 근사합니다. NADE는 RBM의 조건부를 평균장 한 번으로 근사하는 구체적 연결로 소개됩니다. 절 제목의 approximate는 이런 **원래 EBM의 조건부 대체 관점**에 관한 말입니다. 학습된 자기회귀 모델 자체에서는 순차 추출이 정확합니다. (출처: [원문 §4.6, 식 (96)–(98), PDF 31–32쪽](https://arxiv.org/html/2611.14383v1#S4.SS6))

**Exact Learning**은 $`-\sum_i\log p_\theta(x_i\mid x_{\lt i})`$라는 정확한 음의 로그우도를 사용합니다. 훈련 데이터의 prefix를 모두 알고 있으므로 각 단계 교차엔트로피를 병렬 계산할 수 있습니다. **Relation to Pseudolikelihood**는 조건집합의 차이가 핵심입니다. 의사우도는 모든 다른 변수를 보고 한 변수를 다시 뽑으며, 자기회귀는 prefix만 보고 미래를 주변화한 조건부에서 한 번씩 생성합니다. **Connection to Discrete Diffusion**은 순서를 무작위화한 분해와 가림 수준 평균을 연결합니다. 여러 가린 변수를 같은 문맥에서 독립적으로 동시에 복원하면 순차적 정확성과 병렬성의 교환이 생깁니다. (출처: [원문 식 (99), Figure 5, PDF 32–33쪽](https://arxiv.org/html/2611.14383v1#S4.SS6))

| 방식 | 보이는 변수 | 한 번에 배우는 예측 | 우도와의 관계 |
|---|---|---|---|
| 의사우도 | 목표 하나를 제외한 모든 변수 | 한 변수의 완전 조건부 | 전체 우도 자체가 아님 |
| 자기회귀 | 고정 순서의 prefix | 다음 변수 | 해당 모델의 정확한 우도 |
| BERT | 대체로 일정 비율이 가려진 문맥 | 가려진 위치들 | 해당 denoising 조건부의 정확한 우도 |
| Masked diffusion | 여러 가림 수준의 문맥 | 그 수준의 가려진 위치들 | 원문 스케줄·가중 아래 우도 경계와 연결 |

표는 Figure 5(PDF 33쪽)의 조건집합을 문장으로 다시 설명한 것이며, BERT와 masked diffusion의 세부 연결은 §5.3에서 이어집니다.

**The Price of the Reparameterization**에서는 표본추출을 쉽게 만든 대가를 설명합니다. 기존의 간결한 전역 에너지와 직접 연결된 구조를 잃고, 미래를 주변화한 복잡한 prefix 함수를 표현해야 합니다. 자기회귀 분포에서 $`-\log p`$를 에너지로 정의할 수 없다는 뜻이 아니라, **그것으로부터 원래 EBM의 구조와 매개변수를 일반적으로 복구할 수 없다는 뜻**입니다. **Large Language Models**는 자연스러운 왼쪽→오른쪽 순서와 유연한 Transformer가 이 비용에 잘 맞는 사례입니다. 이 장의 핵심은 모델마다 정규화와 표본추출을 쉽게 만드는 구조가 다르다는 점이며, 다음 장은 분포 자체보다 그 안의 표현을 남기는 학습으로 넘어갑니다.

### 📖 **Chapter 5: Representation Learning**

이 장에서는 에너지가 최종 산출물에서 **특징을 학습하기 위한 매개**로 바뀝니다. 짝 맞추기, 가린 부분 예측, 잡음 제거 같은 자기지도 과제에서 에너지를 학습하고, 이후 표현망을 남깁니다. 마지막 절은 반대로 학습한 짝 맞추기 모델 자체를 새로운 질문의 판별기로 사용하는 방향을 설명합니다. (출처: [원문 §5, PDF 34–42쪽](https://arxiv.org/html/2611.14383v1#S5))

#### 5.1 Contrastive Representation Learning

공통 모델은 두 관측의 표현 내적을 이용한 조건부 잔차 EBM입니다.

```math
p_\theta(y\mid x)=\frac{p(y)\exp(\phi_\theta(x)^\top\psi_\theta(y))}{Z_\theta(x)},
\qquad
Z_\theta(x)=\mathbb E_{p(y)}[\exp(\phi_\theta(x)^\top\psi_\theta(y))].
```

$`\phi,\psi`$는 두 인코더이고, $`p(y)`$는 데이터 주변분포이자 기준측도입니다. 모델이 배우는 것은 이 기준측도에 대한 양립성 또는 밀도비입니다. 배치의 다른 표본을 NCE 잡음으로 쓰면 기준측도와 잡음의 로그항이 상쇄되어 내적이 로짓으로 남습니다. 반대 방향 $`p_\theta(x\mid y)`$은 별도의 입력 의존 분배함수를 갖습니다. (출처: [원문 §5.1, 식 (100), PDF 34쪽](https://arxiv.org/html/2611.14383v1#S5.SS1))

**SimCLR: Ranking NCE within One Modality**는 같은 이미지의 두 증강을 양성 쌍으로 쓰고, 표현 정규화와 온도를 포함하면 InfoNCE가 됩니다. **CLIP: Ranking NCE across Modalities**는 이미지·텍스트의 서로 다른 인코더로 양방향 조건부를 학습합니다. 두 방법은 배치 내 softmax에서 분배함수를 소거하지만, 자기정규화 중요도 기울기의 유한 음성 표본 편향 때문에 배치 크기가 중요합니다. (출처: [원문 식 (101)–(102), PDF 34–35쪽](https://arxiv.org/html/2611.14383v1#S5.SS1))

**SigLIP: Binary NCE across Modalities**는 각 쌍을 sigmoid로 분류하고, 하나의 결합분포 분배함수에 대한 편향 $`b=-\log Z_\theta`$를 학습합니다. 원문 식 (103)의 기대값 형태에서는 각 쌍이 독립적으로 기여해 작은 배치에서도 해당 목적함수 기울기를 불편 추정할 수 있습니다. 이것을 CLIP과 동일한 조건부 MLE 기울기라고 읽어서는 안 됩니다. **AmorLIP: Maximum Likelihood with Amortized Partition Functions**는 두 조건부 MLE를 유지하되 표현 위의 작은 망으로 $`Z_\theta(x),Z_\theta(y)`$를 추정합니다. 정확한 분배함수 값이 주어지면 식 (106)의 기대값 기울기는 작은 배치에서도 불편 추정할 수 있고, 실제 구현에서는 그 값을 학습한 근사로 대체합니다. (출처: [원문 식 (103)–(106), PDF 35–36쪽](https://arxiv.org/html/2611.14383v1#S5.SS1))

**Fixed-Point Learning of EBM Representation**은 한쪽 표현을 이전 반복으로 고정하고 다른 쪽을 갱신합니다. MoCo는 이를 query encoder의 경사 갱신, key encoder의 지수이동평균, 과거 key의 queue로 구현하는 사례입니다. 고정점 관점과 실제 몇 번의 확률적 갱신을 구분해야 합니다. 원문 Figure 6의 비교를 다음 표로 읽을 수 있습니다.

| 방법 | 양성·음성 비교 | 정규화 처리 |
|---|---|---|
| SimCLR | 같은 모달리티의 ranking NCE | 배치 행의 합 |
| CLIP | 이미지↔텍스트 양방향 ranking NCE | 행과 열의 합 |
| SigLIP | 각 쌍의 binary NCE | 결합모델의 공유 편향 |
| AmorLIP | 두 조건부의 최대우도 | 표현에서 분배함수를 예측 |
| MoCo | 고정한 target 표현에 대한 ranking NCE | queue의 음성 key와 느린 target 갱신 |

[원문 Figure 6·식 (107), PDF 35–36쪽](https://arxiv.org/pdf/2611.14383v1#page=35)에 근거한 표입니다. 같은 내적 에너지라도 비교하는 확률문제와 정규화 추정법이 다릅니다.

#### 5.2 Word2vec

**Skip-Gram: Binary NCE for a Pairwise EBM**은 인코더를 단어·문맥 lookup table로 둔 경우입니다. 관측된 단어–문맥 쌍을 양성으로, 단어 주변분포와 잡음 문맥분포의 곱을 음성으로 사용합니다. 실제 잡음 문맥분포는 unigram 빈도의 $`3/4`$승을 다시 정규화한 값입니다. SigLIP처럼 편향을 따로 학습하지 않고 0으로 고정하므로 최적 내적은 다음 관계를 갖습니다.

```math
u_w^{\star\top}v_c^\star
=\log\frac{p(w,c)}{p(w)p_n(c)}-\log k.
```

$`k`$는 양성당 음성 수이며, $`p_n(c)=p(c)`$인 특별한 경우 shifted pointwise mutual information이 됩니다. 일반적인 $`3/4`$승 잡음에서 이를 무조건 원래 주변분포의 PMI라고 부르면 기준측도를 놓칩니다. **CBOW: Masked Prediction of a Single Word**는 주변 단어 임베딩 평균에서 빠진 단어를 예측합니다. 하나의 가린 위치를 갖는 창의 조건부 모델이며, 전체 어휘 softmax가 비싸면 negative sampling이나 계층 softmax를 사용합니다. 다음 절의 BERT가 이 문맥 인코더를 일반화합니다. (출처: [원문 §5.2, 식 (108)–(111), PDF 36–37쪽](https://arxiv.org/html/2611.14383v1#S5.SS2))

#### 5.3 BERT

BERT는 가려진 입력 $`\widetilde x`$에서 위치별 표현 $`h_{\theta,j}`$와 정답 토큰 임베딩 $`e_{x_j}`$의 내적을 합친 에너지를 사용합니다. **주어진 훼손 문맥에서 가린 위치들이 조건부 독립**이 되도록 에너지가 분해되므로, 분배함수도 각 위치의 어휘합들의 곱으로 계산됩니다. 따라서 이 denoising 조건부분포에 대한 MLE는 정확합니다. 이것은 깨끗한 문장 전체의 결합우도를 정확히 학습한다는 주장과 다릅니다. 원문은 BERT의 약 **15%** 고정 가림 비율을 설명하고, 실제 토큰 교체에는 [MASK]와 무작위 토큰 등이 포함된다는 연결도 언급합니다. (출처: [원문 §5.3, 식 (112)–(114), PDF 37–38쪽](https://arxiv.org/html/2611.14383v1#S5.SS3))

**Connection to Masked Discrete Diffusion and Pseudolikelihood**에서 가림을 한 위치로 줄이면 의사우도, 모든 가림 비율을 $`1/t`$ 가중으로 평균하면 원문 식 (51)의 masked diffusion 목적함수가 됩니다. BERT는 이 둘 사이에서 이웃도 모르는 상황을 배우되 한 잡음 수준의 denoiser와 표현을 학습하는 위치입니다. CBOW의 문맥 평균을 양방향 Transformer로 바꿨다는 연결과, 여러 위치를 동시에 예측하기 위해 둔 독립 가정을 함께 보아야 합니다.

#### 5.4 Diffusion Representations

**Denoising Auto-Encoders**는 훼손 입력 $`\widetilde x`$와 잠재변수 $`h`$의 결합 EBM에서 출발합니다. $`h`$를 합하거나 적분해 얻는 free energy가 입력의 에너지이고, 표현은 $`\mathbb E[h\mid\widetilde x]`$입니다. 일반적인 결합은 이 사후기대값에도 추론이 필요합니다. **Closed Form from Linearity in the Latent**는 에너지가 잠재변수에 선형이고 개별 잠재 성분 항으로 분해되는 경우를 따로 다룹니다.

```math
E_\theta(\widetilde x,h)=U_\theta(\widetilde x)-h^\top g_\theta(\widetilde x)
+\sum_jV_j(h_j).
```

이때 잠재 성분의 사후분포는 독립 지수족이 되고, 각 평균은 해당 로그분배함수의 도함수 $`A_j'(g_{\theta,j}(\widetilde x))`$입니다. 이진 잠재는 sigmoid 인코더, Gaussian 잠재는 선형 평균을 줍니다. 필요한 선형성은 **잠재변수에 대한 선형성**이므로 입력 특징 $`g_\theta`$ 자체는 깊은 비선형 망이어도 됩니다. (출처: [원문 §5.4, 식 (115)–(119), PDF 38–39쪽](https://arxiv.org/html/2611.14383v1#S5.SS4))

**From the Score to the DAE**에서는 닫힌 점수를 denoising score matching에 넣으면 복원 손실이 됩니다. 고전적인 이진 잠재·선형 특징의 경우 $`h_\theta(\widetilde x)=\mathrm{sigm}(W\widetilde x+b)`$, $`r_\theta(\widetilde x)=c+\sigma^2W^\top h_\theta(\widetilde x)`$로 인코더와 디코더 가중치가 연결됩니다. **DAE as a Conditional EBM**은 $`p_\theta(x\mid\widetilde x)=\mathcal N(x;r_\theta(\widetilde x),I)`$의 MLE가 복원 제곱오차와 같음을 보이고, affine 디코더에서 입력 표현과 목표 표현이 쌍선형으로 만나는 근거를 제공합니다. (출처: [원문 식 (120)–(123), PDF 39쪽](https://arxiv.org/html/2611.14383v1#S5.SS4))

**Diffusion Spectral Representation**은 조건을 훼손 입력 자체에서 별도 변수 $`x`$로, 잡음 수준을 하나에서 모든 $`t`$로, 목표 특징을 선형에서 비선형으로 확장합니다. $`p_{\theta,t}(\widetilde y\mid x)\propto p_t(\widetilde y)\exp(\phi_\theta(x)^\top\mu_\theta(\widetilde y,t))`$에서 조건 표현 $`\phi`$는 잡음 수준에 걸쳐 공유됩니다. 기준측도 로그항을 상수 좌표에 흡수하면 목표에 대한 점수는 $`\nabla_{\widetilde y}\mu_\theta(\widetilde y,t)^\top\phi_\theta(x)`$로, 조건 표현에 선형입니다. Tweedie 관계로 이를 복원 회귀로 훈련하고, 실제로 Jacobian을 망으로 직접 매개변수화하면 2차 미분을 피할 수 있다고 설명합니다. 이산 목표는 Gaussian 훼손 대신 masking을 사용합니다. (출처: [원문 식 (124)–(126), PDF 40쪽](https://arxiv.org/html/2611.14383v1#S5.SS4))

#### 5.5 Representation-Induced Decisive Models

**Instruction-Following Retrieval**은 문맥 $`X`$가 지시와 질의 $`Q=(I,q)`$를 만족하는지 판별합니다. InF-Embed는 문맥 임베딩과 지시 질의 임베딩의 cosine similarity를 사용합니다. 문맥 인코더가 질의에 의존하지 않으므로 문맥은 미리 인덱싱하고 새 질의만 인코딩할 수 있습니다. **Generalizing Embedding Models**에서는 질의 인코더가 새 질문의 분류기 가중치를 생성한다고 해석합니다. 데이터만 임베딩하던 접근에서 질문도 임베딩하는 접근으로 확장되는 것입니다. (출처: [원문 §5.5, 식 (127), PDF 40–41쪽](https://arxiv.org/html/2611.14383v1#S5.SS5))

**Learning InF-Embed**는 문맥 또는 지시 질의의 한쪽을 바꾼 음성 후보를 ranking NCE에 사용합니다. 지시만 약간 바꿔 관련 문맥이 달라지게 만든 어려운 음성 쌍이 지시를 무시하지 않게 합니다. **From Embeddings to Decisions**는 질의마다 바뀌는 후보 답 $`O(Q)`$ 각각의 쌍선형 점수에 softmax를 적용합니다. 고정 클래스 분류와 달리 질문이 후보를 정의합니다. 원문은 여러 토큰을 생성하는 대신 후보 분포를 한 번에 주는 계산상의 이점을 설명하지만, 이 튜토리얼에 공통 하드웨어 지연시간 비교를 보고하지는 않습니다. 이 장의 기여는 표현학습과 결정의 공통 에너지를 밝힌 것이며, 다음 장은 이 표현을 행동과 가치학습에 사용합니다. (출처: [원문 식 (128)–(129), PDF 41–42쪽](https://arxiv.org/html/2611.14383v1#S5.SS5))

### 📖 **Chapter 6: Reinforcement Learning and Planning through EBMs**

이 장은 에너지가 **행동, 전문가 궤적, 다음 상태, 전체 계획** 중 어디에 놓이는지를 차례로 바꿉니다. 로봇 사례가 등장하지만 중심은 강화학습의 정책·동역학·계획을 공통 추론 문제로 보는 일반 원리입니다. (출처: [원문 §6, PDF 42–53쪽](https://arxiv.org/html/2611.14383v1#S6))

#### 6.1 Naturally Induced EBM Policies

**Entropy-Regularized MDP**는 보상에 정책 엔트로피를 더합니다. 상태 $`s`$, 행동 $`a`$, 온도 $`\lambda>0`$에 대해 최적 정책과 soft value는 다음과 같습니다.

```math
\pi^\star(a\mid s)=\exp\left(\frac{Q^\star(s,a)-V^\star(s)}{\lambda}\right),
\qquad
V^\star(s)=\lambda\log\sum_a\exp(Q^\star(s,a)/\lambda),
```

```math
Q^\star(s,a)=r(s,a)+\gamma\mathbb E_{s'\sim P(\cdot\mid s,a)}[V^\star(s')].
```

에너지는 $`-Q^\star/\lambda`$이고, $`V^\star`$는 단순한 분배함수 자체가 아니라 **온도를 곱한 로그분배함수**입니다. $`\lambda\to0`$이면 log-sum-exp가 최댓값에 접근합니다. 원문은 확률적 추론, linearly-solvable MDP의 계산성, SBEED의 최댓값 평활화, 잡음·불확실성에 대한 강건성, 탐험, 가치기반·정책기반 방법의 연결이라는 동기들을 이 순서로 소개합니다. 강건 동역학의 반대 방향 기울임은 낮은 가치의 다음 상태를 강조하는 $`P(s'\mid s,a)e^{-V(s')/\lambda}`$임도 구분합니다. (출처: [원문 §6.1, 식 (130)–(131), PDF 42–43쪽](https://arxiv.org/html/2611.14383v1#S6.SS1))

**KL-Regularized Policy Updates**는 문제의 최종 목적함수에 엔트로피를 넣는 대신, 각 갱신이 이전 정책에서 멀리 벗어나지 않게 합니다.

```math
\pi_{k+1}(a\mid s)\propto\pi_k(a\mid s)\exp(\eta Q^{\pi_k}(s,a)).
```

이전 정책을 기준측도로 하는 잔차 EBM이며, 반복하면 과거 $`Q`$들이 에너지에 누적됩니다. 고정 기준정책 $`\pi_0`$에 KL을 두는 경우는 목적함수 자체가 바뀌며, 단일 단계 RLHF에서는 $`\pi^\star\propto\pi_0\exp(r/\lambda)`$입니다. 원문은 이어서 VAC의 가치 유인 탐험과 VPO의 로그분배함수를 이용한 낙관·비관 정규화를 설명합니다. 이전 반복과 고정 기준모델이라는 두 기준측도를 혼동하지 않는 것이 요점입니다. (출처: [원문 식 (132), PDF 43쪽](https://arxiv.org/html/2611.14383v1#S6.SS1))

#### 6.2 RL for EBM Policies

**Variational Policy Optimization**은 쉽게 뽑을 수 있는 정책족으로 목표 EBM을 역방향 KL 투영합니다. SAC의 Gaussian actor는 계산이 빠르지만 다봉 행동분포를 모두 표현할 수 없습니다. **MCMC Sampling**은 행동 방향 점수 $`\nabla_aQ/\lambda`$를 써 직접 추출하며, 매 행동에서 여러 기울기 평가가 필요합니다. Soft Q-learning의 amortized SVGD는 그 추출기를 망으로 옮깁니다. (출처: [원문 §6.2, 식 (133), PDF 44쪽](https://arxiv.org/html/2611.14383v1#S6.SS2))

**Diffusion Policies**는 온라인 RL에서 목표 정책의 표본이 직접 없다는 문제를 다룹니다. DPMD는 현재 정책에서 얻은 행동을 $`e^{\eta Q^{\pi_k}}`$로 가중한 denoising 손실로 다음 잔차 EBM 정책을 학습합니다. SDAC는 entropy-regularized 목표에서 제안한 잡음 행동과 역 Gaussian 훼손을 사용하고 $`e^{Q/\lambda}`$로 가중합니다. 환경 시간 $`t`$와 확산 시간 $`\tau`$는 다르며, 원문 식 (135)–(136)은 생성 체인 전체의 역전파를 피하는 학습 방식을 설명합니다. (출처: [원문 식 (134)–(136), PDF 44쪽](https://arxiv.org/html/2611.14383v1#S6.SS2))

**Contrastive Policy Learning**은 DPO를 연결합니다. 최적 잔차 정책에서 보상을 $`r=\lambda\log(\pi^\star/\pi_0)+\lambda\log Z(s)`$로 바꾸면, 선호 응답과 비선호 응답의 보상 차에서 $`Z(s)`$가 소거됩니다. Bradley–Terry 선호모형에 이를 넣어 별도 보상망과 현재 정책 표본 없이 정책 로그확률비를 학습합니다. 이는 두 후보의 상대 비교라는 구조적 연결이며, 고정 잡음분포의 표준 NCE와 모든 통계적 조건이 동일하다는 뜻은 아닙니다. (출처: [원문 식 (137)–(138), PDF 45쪽](https://arxiv.org/html/2611.14383v1#S6.SS2))

#### 6.3 Inverse RL with EBMs

**Maximum-Entropy IRL: Maximum Likelihood**은 전문가 궤적의 보상을 알지 못할 때 그 분포를 맞춥니다. 기준측도는 초기상태와 동역학이며 에너지는 누적보상의 음수입니다. 기울기는 전문가 궤적의 보상 특징 기대값에서 모델 궤적 기대값을 빼므로, 매 학습 단계에서 순방향 RL을 푸는 비용이 생깁니다. 원문은 guided cost learning이 중요도 추정으로 이 내부 반복을 완화하는 방식도 설명합니다. (출처: [원문 §6.3, 식 (139)–(140), PDF 45–46쪽](https://arxiv.org/html/2611.14383v1#S6.SS3))

중요한 조건은 **확률적 동역학**입니다. 모든 궤적을 단순히 보상으로 기울이면 미래가치의 backup은 $`\log\mathbb E_P[e^V]`$가 되어 유리한 우연의 전이도 강조합니다. 실제 동역학을 고정한 최대 causal entropy는 식 (131)의 $`\mathbb E_P[V]`$를 사용합니다. 결정론적 동역학에서는 두 구성이 일치하지만 일반적으로 같지 않습니다. (출처: [원문 식 (141), PDF 46쪽](https://arxiv.org/html/2611.14383v1#S6.SS3))

**Implicit Behavioral Cloning: Ranking NCE**는 보상을 복원하지 않고 $`\pi_\theta(a\mid s)\propto e^{-E_\theta(s,a)}`$를 직접 학습합니다. 원문의 유계 행동공간 균등 음성에서는 잡음 항이 상수라 softmax에서 사라집니다. 행동 출력은 에너지 최소화이며 환경 상호작용 없이 다봉·불연속 전문가 행동을 표현합니다. **GAIL: Adversarial Training**은 전문가와 현재 정책 rollout의 occupancy measure를 맞춥니다. 정책이 표본추출기가 되고 판별기가 대조 신호를 제공하지만, 판별기를 전문가의 전이 가능한 보상으로 바로 읽을 수는 없습니다. 이어지는 guided cost learning 및 adversarial IRL 연결에서는 생성기 밀도를 포함한 판별기 구조가 보상 복구에 어떤 역할을 하는지 설명합니다. (출처: [원문 식 (142)–(143), PDF 46쪽](https://arxiv.org/html/2611.14383v1#S6.SS3))

**Which EBM Is Learned**는 보상과 정책의 차이를 정리합니다. 궤적 에너지의 한 단계 항인 $`-r`$와 행동 정책의 에너지인 $`-(Q^\star-V^\star)/\lambda`$는 다릅니다. 후자는 이미 미래와 동역학을 통합합니다. 보상을 배우는 일은 더 비싸지만 새 동역학에 이전할 수 있는 항을 얻고, 정책을 직접 배우는 일은 그 계산을 피하는 대신 시연의 동역학에 묶입니다. (출처: [원문 PDF 46–47쪽](https://arxiv.org/html/2611.14383v1#S6.SS3))

#### 6.4 RL with EBM World Models

이 절은 행동이 아니라 전이 $`P_\theta(s'\mid s,a)\propto\exp(\phi_\theta(s,a)^\top\nu_\theta(s'))`$를 학습합니다. **Linear Value Functions**는 전이와 보상이 같은 특징공간에서 선형 인수분해되면 모든 정책의 $`Q`$가 그 특징에 선형이라는 Bellman 식의 결과입니다. **Linearizing the EBM World Model**은 쌍선형 값이 지수 안에 있으므로 원래 특징을 곧바로 이 선형 특징으로 간주할 수 없다고 짚습니다. 제곱 완성과 Gaussian kernel의 random Fourier feature 근사를 이용해 지수와 정규화를 함께 인수분해합니다. 유한 무작위 특징에서는 근사라는 조건이 남습니다. (출처: [원문 §6.4, 식 (144)–(148), Figure 7, PDF 47–48쪽](https://arxiv.org/html/2611.14383v1#S6.SS4))

**Learning the World Model**에서 Diff-SR은 여러 잡음 수준의 다음 상태 점수를 회귀하고, CTRL-SR은 다음 상태에 대한 ranking NCE를 사용합니다. 양성과 음성에 같은 잡음을 더해 너무 쉬운 판별을 방지하는 방식도 다룹니다. **Relation to Successor Features**는 한 단계 전이의 표현과 정책에 따른 할인 미래 점유의 표현을 구분합니다. 후자는 정책이 바뀌면 TD로 다시 학습해야 하지만, 전이를 인수분해하는 표현은 정책과 독립이고 정책별 가중치만 달라집니다. 이 충분성 주장은 원문의 전이·보상 인수분해 조건에 기초합니다. (출처: [원문 식 (149), PDF 48–49쪽](https://arxiv.org/html/2611.14383v1#S6.SS4))

**Representation-Based TD**의 실제 흐름은 다음과 같습니다. 이는 원문 Figure 7과 식 (150)을 따라 다시 쓴 설명용 의사코드이며, 새로운 구현이나 실행 결과가 아닙니다.

```text
입력: replay buffer의 (상태, 행동, 보상, 다음 상태)
1. 전이 EBM의 표현 φθ를 점수 정합 또는 ranking NCE로 학습합니다.
2. φθ를 고정하고 그 위에 sin/cos 특징과 정규화 층을 둔 Q망을 만듭니다.
3. 보상 + 할인된 target Q와 현재 Q의 차이로 TD 갱신합니다.
4. 정책은 Q를 높이도록 갱신하고 새 전이를 buffer에 추가합니다.
출력: 학습한 표현을 쓰는 Q망과 정책. 제어에 세계모델 표본은 요구하지 않습니다.
```

세계모델을 배웠다는 이유로 반드시 rollout해야 하는 것은 아니라는 점이 이 절의 핵심입니다. 전이에서 얻은 표현을 가치학습에 사용하는 경로와, 다음 절의 전체 궤적 추론 경로가 갈라집니다. (출처: [원문 식 (150), PDF 49쪽](https://arxiv.org/html/2611.14383v1#S6.SS4))

#### 6.5 Planning with Trajectory EBMs

**Planning as Inference over Trajectories**는 기본 행동정책과 동역학의 곱 $`p_0(\tau)`$를 두고 $`\mathbb E_q[R]-\lambda\mathrm{KL}(q\Vert p_0)`$를 최대화합니다. 해는 $`q^\star(\tau)\propto p_0(\tau)e^{R(\tau)/\lambda}`$입니다. 확률적 동역학에서 모든 궤적분포를 허용하면 전이 자체를 유리하게 재가중한다는 §6.3의 주의가 다시 적용됩니다. 결정론적 모델에서는 행동열을 뽑아 rollout할 수 있고, 보통 첫 행동만 실행한 뒤 재계획하는 model predictive control로 사용합니다. (출처: [원문 §6.5, 식 (151)–(153), PDF 49–50쪽](https://arxiv.org/html/2611.14383v1#S6.SS5))

**Sampling-Based Planners**에서 MPPI는 Gaussian 행동열의 rollout을 $`e^{R/\lambda}`$로 가중해 평균을 갱신하는 SNIS 해석을 갖습니다. CEM은 높은 보상의 일부만 골라 Gaussian을 다시 맞춥니다. 미분 가능한 모델이면 행동열에 대한 Langevin 또는 경사하강도 가능합니다. **Composing Trajectory Energies**는 전체 에너지를 다음 네 항으로 분해합니다.

| 에너지 항 | 역할 | 부호와 척도 |
|---|---|---|
| $`-\sum_t\log P(s_{t+1}\mid s_t,a_t)`$ | 동역학에 맞는 전이 | 높은 전이확률을 낮은 에너지로 |
| $`-\sum_t\log\pi_0(a_t\mid s_t)`$ | 행동 사전분포 | 시연 또는 기본정책의 지원 영역 |
| $`-\lambda^{-1}\sum_tr(s_t,a_t)`$ | 중간 보상·비용 | 보상은 에너지를 낮춤 |
| $`-\lambda^{-1}r_T(s_T)`$ | 종단 목표 | 온도로 상대 강도 조절 |

원문 식 (154)·Figure 8(PDF 50쪽)에 근거한 분해입니다. 목표·장애물 항은 따로 주거나 학습해 새 과제마다 더할 수 있습니다. 결정론적 동역학에서는 첫 항을 불가능한 궤적을 배제하는 경성 집합 제약으로 이해합니다.

**Diffusion Planners**는 궤적 데이터로 동역학과 행동 사전분포를 함께 학습합니다. Diffuser는 보상 guidance와 시작·목표 inpainting을, Decision Diffuser는 상태열과 역동역학 및 조건부 guidance를 사용합니다. Figure 9의 인용 예는 장애물 6개에서 배운 potential을 추가 장애물 그룹별로 합성해 재훈련 없이 계획하는 모습입니다. 다만 확산 점수 합으로 실행하는 역확산은 §4.3의 근사 합성 조건을 그대로 갖습니다. (출처: [원문 Figure 9, PDF 51쪽](https://arxiv.org/pdf/2611.14383v1#page=51))

**Sequence-Model Planners**는 Decision Transformer의 목표 return-to-go 조건화와 Trajectory Transformer의 beam search를 비교합니다. 자기회귀 계획은 앞서 정한 행동을 뒤의 정보로 수정하기 어렵고, 원문은 masked 모델로 행동을 반복 재추출하는 접근을 이어서 소개합니다. **Planning with Generative World Models**는 UniPi의 비디오 계획과 역동역학을 분리한 식 (155), 언어 subgoal·비디오·행동을 결합하는 계층 모델, 비디오 세계모델의 tree search를 설명합니다. 서로 학습된 모델이 하나의 궤적분포의 다른 요인을 제공한다는 관점입니다. (출처: [원문 식 (155), Figure 10, PDF 52쪽](https://arxiv.org/html/2611.14383v1#S6.SS5))

**Planning versus Policies**는 결정론적 조건에서 같은 궤적 EBM을 표현하는 두 수준을 정리합니다. 정책은 특정 보상에 대한 계획 계산을 상각해 빠르게 행동하고, 계획기는 항들을 유지해 새 목표에 적응하는 대신 매번 탐색합니다. 이 장은 상각과 적응의 교환관계를 확립하며, 다음 장은 이 구조를 언어모델 응답과 검증기로 옮깁니다.

### 📖 **Chapter 7: Inference-Time Computation**

이 장은 생성기와 검증기가 정의하는 목표분포, 그 분포의 표본추출, 제약 합성, 탐색의 상각, 추론 절차까지 고려한 학습을 차례로 설명합니다. 더 많은 계산을 쓰면 무엇을 근사하는지 먼저 정의한다는 점이 중요합니다. (출처: [원문 §7, PDF 53–61쪽](https://arxiv.org/html/2611.14383v1#S7))

#### 7.1 Verifiers Define the Target

사전학습 생성기 $`\pi_0(y\mid x)`$와 완성 응답의 검증 점수 $`r(x,y)`$가 있으면 목표는 잔차 EBM입니다.

```math
\pi^\star(y\mid x)=\frac{\pi_0(y\mid x)\exp(r(x,y)/\lambda)}{Z(x)},
\qquad
Z(x)=\mathbb E_{y\sim\pi_0(\cdot\mid x)}[\exp(r(x,y)/\lambda)].
```

기본모델의 지원 영역 안에서 높은 검증 점수를 선호하며, 온도가 기준모델에서 벗어나는 정도를 조절합니다. 이진 검증기와 성공확률이 양수인 경우 $`\lambda\to0`$에서 $`\pi_0(y\mid x,r=1)`$로 접근합니다. 여러 검증기는 서로 다른 가중 에너지로 합성할 수 있지만, 검증기 오류를 더 큰 최적화로 악용할 수 있다는 원문의 주의도 남습니다. (출처: [원문 §7.1, 식 (156), PDF 53쪽](https://arxiv.org/html/2611.14383v1#S7.SS1))

**Black-Box Adaptation**은 확률이나 가중치 없이 표본만 받을 수 있는 생성기도 다룹니다. BBox-Adapter는 작은 $`g_\theta(x,y)`$를 학습해 $`\pi_\theta\propto\pi_0e^{g_\theta}`$를 정의합니다. NCE 잡음을 $`\pi_0`$로 택하면 기준측도와 잡음의 로그확률이 소거되어, 접근할 수 없는 생성 확률이 필요하지 않습니다. 생성기는 후보 문장을 제안하고 adapter가 문장 수준 beam search로 점수화합니다. 원문은 매개변수에 접근하는 white-box, 토큰 확률만 받는 grey-box, 표본만 받는 black-box를 Figure 11에서 구분하며, 비디오 모델의 점수 기반 적응도 연결합니다. (출처: [원문 Figure 11, PDF 54쪽](https://arxiv.org/pdf/2611.14383v1#page=54))

![고정 생성기와 검증 점수가 잔차 EBM 목표를 정의하고 추론 탐색 또는 사후학습을 통해 접근하는 흐름]({{ '/img/reviews/2026/energy-based-perspective-review/inference-and-amortization.svg' | relative_url }})

리뷰어 도식: 검증기로 정의한 목표에 추론 탐색과 상각 학습이 접근하는 경로입니다. [v1 §7.1·7.4·7.5, 식 (156)·(163)–(167), PDF 53·59–61쪽](https://arxiv.org/pdf/2611.14383v1#page=53)에 근거한 새 도식이며, Figure 11·15의 복제·크롭·번역이 아닙니다.
{: .caption}

#### 7.2 Samplers for the Target

**Sampling Complete Responses**는 완성 응답 $`N`$개를 뽑아 선택합니다. $`e^{r/\lambda}`$로 재추출하면 유한 후보의 SNIS이며 후보 수가 커질수록 목표로 접근합니다. 최고 점수 하나를 고르는 best-of-$`N`$은 다른 분포를 가집니다. 보상분포가 연속이라 동률이 없다는 조건에서 누적분포함수(CDF) $`F_x`$를 쓰면 다음이 정확합니다.

```math
\pi_{\mathrm{BoN}}(y\mid x)=N\pi_0(y\mid x)F_x(r(x,y))^{N-1}.
```

최고 보상이 아니라 **보상의 로그 분위수** $`\log F_x(r)`$를 보상으로 하고 온도를 $`1/(N-1)`$로 둔 잔차 EBM 해석입니다($`N>1`$). 원문은 $`\mathrm{KL}(\pi_{\mathrm{BoN}}\Vert\pi_0)`$의 상계 $`\log N-(N-1)/N`$와 연속 보상에서의 등호를 설명합니다. 이산·동률 보상에서는 선택 규칙을 고려해야 하므로 이 밀도식을 그대로 일반화하지 않습니다. Rejection sampling은 상계 $`r_{\max}`$가 있으면 $`e^{(r-r_{\max})/\lambda}`$로 수락해 정확한 목표 표본을 얻고, 이진 검증기의 극한에서는 평균 $`1/\Pr_{\pi_0}(r=1)`$개의 응답이 필요합니다. Majority voting/self-consistency는 개별 응답이 아니라 같은 최종 답에 도달하는 경로들의 주변확률을 합한 0–1 손실의 Bayes 예측입니다. (출처: [원문 §7.2, 식 (157), PDF 54쪽](https://arxiv.org/html/2611.14383v1#S7.SS2))

**Sequential Sampling and Search**는 완성 전부터 계산을 배분합니다. 정확한 다음 토큰 확률에는 prefix에서 끝까지 생성했을 때의 $`\psi_t=\mathbb E[\exp(r/\lambda)\mid y_{\leq t},x]`$가 필요합니다. 목표 조건부는 기본 토큰 확률에 $`\psi_t/\psi_{t-1}`$를 곱한 형태입니다. 미래를 모두 평균하는 값은 어렵기 때문에 future discriminator·value model·process reward model이 근사합니다. SMC는 여러 부분응답을 확장·가중·재추출하고 마지막 실제 보상으로 보정하며, 적절한 조건에서 입자 수가 커질수록 목표를 복구합니다. Beam search는 높은 후보만 남기는 탐욕적 결정론적 방식이고, tree search는 되돌아가기를 추가합니다. (출처: [원문 식 (158), PDF 54–55쪽](https://arxiv.org/html/2611.14383v1#S7.SS2))

**Composing Models Token by Token**은 자주 놓치는 정규화를 짚습니다. 각 토큰에서 두 모델의 조건부를 곱한 뒤 정규화하면 전체 응답분포는

```math
q(y\mid x)=\frac{p_1(y\mid x)p_2(y\mid x)}{\prod_t Z_t(x,y_{\lt t})}
```

가 됩니다. 분모가 prefix에 따라 달라져 $`q\propto p_1p_2`$가 아닙니다. 원문은 이 누적 정규화 항을 중요도 또는 SMC 가중으로 보정해야 한다고 설명합니다. DExperts의 expert/anti-expert 및 contrastive decoding의 큰 모델/작은 모델 비율도 이러한 토큰별 곱·역전으로 읽습니다. (출처: [원문 식 (159), PDF 55쪽](https://arxiv.org/html/2611.14383v1#S7.SS2))

**Sharpening without a Verifier**는 검증 점수를 생성기 자체의 $`\log\pi_0`$로 둔 $`\pi_\alpha(y\mid x)\propto\pi_0(y\mid x)^\alpha`$입니다. 이것은 토큰별 low-temperature decoding과 다릅니다. 다음 표는 원문 Figure 12의 $`\alpha=2`$ 예를 직접 계산한 것입니다. A로 시작하는 완성 응답은 하나이며 확률 0.4, B의 완성 응답은 세 개이며 각각 0.2입니다.

| 계산 | A를 선택할 확률 | B를 선택할 확률 | 선호 |
|---|---|---|---|
| 기본 토큰 확률 | 0.40 | 0.60 | B |
| 토큰별 저온: 합한 뒤 제곱 | $`0.4^2/(0.4^2+0.6^2)\approx0.308`$ | 약 0.692 | B |
| 전체 응답 power: 제곱한 뒤 합 | $`0.4^2/(0.4^2+3\cdot0.2^2)\approx0.571`$ | 약 0.429 | A |

같은 “확률을 날카롭게 한다”는 말이어도 연산 순서가 다음 토큰의 선호까지 뒤집습니다. 원문의 값은 반올림해 0.31/0.69와 0.57/0.43으로 표시됩니다. 전체 응답 power의 어려운 미래합을 피하려고, 인용 연구 Karan and Du [100]은 위치 하나를 골라 이후 응답을 다시 제안하는 MH를 사용합니다. 제안밀도와 현재·후보의 생성확률을 수락비에 포함하며 분배함수는 소거됩니다. 튜토리얼이 전하는 GRPO와의 정확도·다양성 비교는 해당 인용 연구의 맥락이며, 여기서 공통 데이터셋 수치나 통계적 유의성을 새로 보고한 결과가 아닙니다. (출처: [원문 식 (160)–(161), Figure 12·13, PDF 55–56쪽](https://arxiv.org/pdf/2611.14383v1#page=56))

**Reasoning by Energy Minimization**은 후보를 고르기만 하는 대신 수정합니다. IREM은 학습한 에너지의 추가 경사하강, IRED는 평활한 지형부터 날카로운 지형까지의 최적화, Energy-Based Transformers는 입력과 후보 예측의 에너지를 이용합니다. 계산량은 후보당 개선 단계와 여러 초기값·재시작의 두 축으로 늘릴 수 있습니다. 확산에서도 지역적 MCMC와 전역적 분기 탐색으로 이 두 축이 나타납니다. 저자들이 인용하는 큰 Sudoku·그래프 문제로의 일반화를 모든 모델과 문제에 대한 보장으로 확장하지 않아야 합니다. (출처: [원문 PDF 56–57쪽](https://arxiv.org/html/2611.14383v1#S7.SS2))

#### 7.3 Compositional Reasoning

**Composed Energies**는 문제를 제약 $`c_k`$와 그에 관련된 해의 변수 $`y_{S_k}`$로 분해합니다.

```math
E(x,y)=\sum_{k=1}^K E_\theta(c_k,y_{S_k}).
```

3-SAT의 절, 그래프의 간선, N-queens의 행·열·대각선 같은 국소 제약을 학습하고 새 문제의 구조대로 더합니다. 제약의 종류를 학습해 더 큰 문제에 재사용한다는 장점입니다. 모든 제약을 정확하게 표현하고 동시에 만족 가능한 이상적 집합 에너지에서는 공통 최솟값이 해가 됩니다. 학습한 에너지의 합에는 가짜 최솟값이 생길 수 있어, 인용 연구가 전체 해로 추가 미세조정할 수 있다고 밝힌 조건도 유지해야 합니다. (출처: [원문 §7.3, 식 (162), Figure 14, PDF 57–58쪽](https://arxiv.org/html/2611.14383v1#S7.SS3))

**Minimizing the Composition**은 Parallel Energy Minimization(PEM)을 소개합니다. 다음은 원문 서술을 따라 다시 쓴 개념 의사코드입니다. 수락 보정이나 가중식의 추가 세부를 원문에 없는 구현처럼 만들지 않았습니다.

```text
입력: 문제의 제약들, 공유 제약 에너지, 잡음 수준들, 후보 수
1. 각 제약의 에너지를 더해 문제 전체 에너지를 구성합니다.
2. 여러 후보 해를 잡음에서 초기화합니다.
3. 평활한 수준에서 날카로운 수준으로 이동하며:
   낮은 에너지에 더 큰 exp(-E) 가중을 두어 후보들을 재추출합니다.
   잡음으로 후보들을 퍼뜨린 뒤 해당 수준의 에너지 경사로 이동합니다.
출력: 합성 에너지에서 얻은 후보 해들. 실제 제약 만족 여부를 확인합니다.
```

재추출은 나쁜 국소 영역의 후보를 버리고, 잡음은 여러 해를 유지하게 합니다. 원문은 인용 연구 Oarga and Du [135]가 고려한 N-queens·3-SAT·graph coloring의 대다수 벤치마크에서 종단간 학습 solver보다 우수했다고 서술하지만, 이 튜토리얼은 그 비교를 통합 수치표로 재보고하지 않습니다. **Relation to Planning and Verification**은 각 제약을 국소 검증기로 읽습니다. 계획의 동역학·목표·장애물과 같은 인수그래프 구조이며, 전체 문제마다 별도의 검증망을 훈련하지 않고도 합성 목적함수를 구성합니다. (출처: [원문 PDF 58쪽](https://arxiv.org/html/2611.14383v1#S7.SS3))

#### 7.4 Amortizing Inference-Time Computation

**RL Fine-Tuning**은 같은 목표를 역방향 KL로 근사합니다.

```math
\mathbb E_{\pi_\theta}[r]-\lambda\mathrm{KL}(\pi_\theta\Vert\pi_0)
=-\lambda\mathrm{KL}(\pi_\theta\Vert\pi^\star)+\lambda\log Z(x).
```

$`Z(x)`$는 학습 정책 $`\theta`$에 의존하지 않아 사라집니다. 표현력 제한이 있으면 일부 높은 확률 영역에 집중할 수 있습니다. 원문은 GRPO의 그룹 평균·표준편차를 이용한 보상 정규화, PPO형 clipping, 기준모델 KL을 이 목적에 대한 실용적 구성으로 설명합니다. (출처: [원문 §7.4, 식 (163), PDF 59쪽](https://arxiv.org/html/2611.14383v1#S7.SS4))

**Rejection-Sampling Fine-Tuning**은 통과 응답을 모아 MLE를 적용합니다. 이진 검증기에서 통과 표본은 $`\pi_0(\cdot\mid r=1)`$의 표본이며, 학습은 **정방향** $`\mathrm{KL}(\pi^\star\Vert\pi_\theta)`$를 최소화합니다. RL과 같은 극한 목표를 가질 수 있어도 KL 방향이 반대입니다. 정방향은 발견한 성공 모드들을 덮으려 하며, 제한된 모델에서는 실패 응답에도 질량을 둘 수 있습니다. 고정 개수 생성 후 통과 응답을 합치면 prompt가 기본모델의 통과율로 가중된다는 데이터 구성의 차이도 원문이 명시합니다. (출처: [원문 식 (164), PDF 59쪽](https://arxiv.org/html/2611.14383v1#S7.SS4))

**Best-of-N Distillation**의 BOND는 best-of-$`N`$ 분포로의 정방향·역방향 KL 가중합을 씁니다. 정방향 항은 선택 응답의 SFT이고, 역방향 항은 보상 분위수의 로그를 이용하는 KL 정규화 RL로 연결됩니다. Iterative BOND는 이전 모델을 새로운 기준으로 반복하고, WIND는 현재 정책을 상대로 한 승률이 에너지가 되는 고정점을 다룹니다. 이 서술은 본 문서가 정리한 인용 알고리즘들의 관계입니다. (출처: [원문 식 (165)–(166), PDF 59–60쪽](https://arxiv.org/html/2611.14383v1#S7.SS4))

**Fine-Tuned Models as Proposals**는 미세조정 모델을 최종 답으로만 쓰지 않고 중요도 추출의 제안으로 쓸 수 있음을 설명합니다. 원래 목표를 유지하려면 가중치는 $`\pi_0(y\mid x)e^{r/\lambda}/\pi_\theta(y\mid x)`$이며, 제안이 목표의 지원 영역을 덮어야 합니다. **Tradeoff Between Finetuning and Inference**는 훈련 비용을 여러 미래 입력에 상각하는 방법과 새 검증기에 매번 탐색으로 적응하는 방법의 차이를 정리합니다. 목적함수의 형식이 연결된다는 사실은 실제 탐색량과 근사오차까지 같다는 뜻이 아닙니다.

#### 7.5 Best-of-N Sampling-Aware Fine-Tuning

이 절은 한 번 뽑아도 좋게 만드는 증류에서 한 걸음 달리 나아가, **추론 때 계속 best-of-$`N`$을 쓸 것을 전제로 기본 제안모델을 훈련**합니다. **Best-of-N Policy as an EBM**에서 식 (157)의 정확한 선택분포와 구분하여, 원문 식 (167)은 승률 $`w_\theta`$에 대한 변분 근사를 사용합니다.

```math
\pi_{\mathrm{BoN}}(y\mid x)\approx
\frac{\pi_\theta(y\mid x)\exp(\beta_Nw_\theta(x,y))}{Z_\theta(x)},
\qquad
w_\theta(x,y)=\mathbb E_{y'\sim\pi_\theta}[\mathbf1\{r(x,y)\geq r(x,y')\}].
```

원문 수식에는 등호가 인쇄되어 있지만 바로 앞 문장이 **variational approximation**이라고 명시하므로, 여기서는 근사 기호로 조건을 드러냈습니다. $`\beta_N`$은 후보 수와 함께 커집니다. 기본 로그확률과 승률 모두 $`\theta`$에 의존하므로 승률을 고정한 채 미분해서는 안 됩니다. (출처: [원문 §7.5, 식 (167)–(168), PDF 61쪽](https://arxiv.org/html/2611.14383v1#S7.SS5))

**Supervised Fine-Tuning**은 기본 $`\pi_\theta`$ 대신 선택분포 아래 전문가 응답 우도를 최대화합니다. 위 근사 EBM에 대한 식 (170)의 기울기는 전문가 응답의 비정규화 로그점수 기울기에서 best-of-$`N`$이 이미 선택하는 응답의 기울기를 뺍니다. **Reinforcement Learning**은 선택 응답의 환경 보상 $`R`$을 최대화하는 REINFORCE이며, 선택용 검증 점수 $`r`$와 $`R`$가 다를 수 있습니다. 기준값은 선택분포의 기대보상입니다. 이로써 검증기 오류를 허용하는 목적을 구분하지만, 임의 오류를 모두 해결한다는 보장은 아닙니다. (출처: [원문 식 (169)–(171), PDF 61쪽](https://arxiv.org/html/2611.14383v1#S7.SS5))

이 장의 핵심은 **목표분포를 정의하는 일, 그것을 실제로 추출하는 일, 그 추출 계산에 맞춰 생성기를 학습하는 일**을 분리한 것입니다. 다음 장은 이 관점의 효용과 적용 범위를 정리합니다.

### 📖 **Chapter 8: Discussion**

**Understanding Existing Literature**는 앞의 연결을 판별·생성·표현·의사결정·추론 시점 계산의 순서로 되짚습니다. 같은 에너지 구조도 밀도를 평가할지, 표현을 남길지, 표본을 생성할지에 따라 목적이 달라집니다. **Organizing the Framework**는 학습에서의 음성 표본 선택과 추론에서의 MCMC·변분·상각을 공통 축으로 정리하며, 부록 Table 3으로 독자를 안내합니다. (출처: [원문 §8, PDF 61–62쪽](https://arxiv.org/html/2611.14383v1#S8))

**Developing New Algorithms**는 이 틀이 제공한 기존 사례들을 제시합니다. 쌍선형 표현 EBM의 NCE를 점수 정합으로 바꾸면 diffusion spectral representation, 분배함수를 상각한 MLE로 바꾸면 AmorLIP으로 이어집니다. 정책의 표현족을 확산으로 바꾸는 학습, 로그분배함수를 이용한 가치 유인, 세계모델의 표현을 TD에 쓰는 방식, 선택분포를 EBM으로 쓴 학습도 이 문맥에 놓입니다. 저자들은 별도 모델·제약·검증기의 합성이 앞으로도 유용할 것이라고 기대하지만, 이 글에서 원문에 없는 새 연구과제를 덧붙이지는 않습니다.

**Limitations**는 명시적입니다. 이 관점만으로 어떤 방법의 실제 성능이 더 좋은지 결정할 수 없습니다. 매개변수화, 아키텍처, 양성 쌍을 만드는 증강, 추정량의 통계·계산 특성, 최종 사용 목적이 함께 작용합니다. 보정된 밀도 평가에는 MLE, 표본추출에 사용할 점수에는 score matching, 후보 간 상대점수에는 NCE가 적합할 수 있다는 용도별 구분을 제시합니다. 합성 역시 척도가 호환되고 결과가 정규화 가능해야 하며, 결합한 지형의 탐색은 각 구성요소보다 훨씬 어려울 수 있습니다. 이것이 저자들이 실제 문제에 맞춰 표현·학습·추론을 함께 선택하라고 결론 내리는 근거입니다. (출처: [원문 PDF 62–63쪽](https://arxiv.org/html/2611.14383v1#S8))

원문은 이어 Acknowledgements와 References를 둡니다. 감사의 말은 연구비 지원 정보를 기록하고, 참고문헌은 이 튜토리얼의 연결들이 어느 연구에 기반하는지 제시합니다. 본문에 나온 인용 연구의 실험 결과는 그 문헌을 모두 재실행한 증거가 아니라, 이 버전이 설명한 범위로 읽었습니다.

### 📖 **Chapter A: Overview of Methods**

부록 A는 새로운 증명이나 실험이 아니라 **본문 방법들을 에너지·추론·학습·분배함수 처리로 분류한 Table 3**입니다. 아래 표는 두 쪽의 행 순서를 유지하여 핵심 구분을 다시 정리했습니다. 원문 표에는 일부 에너지 열에 점수나 비정규화 밀도 자체가 적혀 있어, 여기서는 그 열을 “표현 대상”으로 불러 부호를 잘못 통일하지 않았습니다. (출처: [원문 Appendix A, Table 3, PDF 77–78쪽](https://arxiv.org/html/2611.14383v1#A1))

| 방법 | 표현 대상과 추론 | 학습 및 정규화 처리 |
|---|---|---|
| Logistic regression | 특징의 선형 에너지, 후보 최소화 | MLE, 클래스 열거 |
| Chain CRF | 위치·전이 에너지, Viterbi | MLE 또는 마진, forward 정규화 |
| SPEN | 비분해 깊은 출력 에너지, 완화된 경사하강 | structured SVM 또는 end-to-end, 확률 정규화 없이 사용 |
| GAN | 판별 점수와 학습된 생성기 | 적대학습, 엔트로피 정규화 여부에 따라 EBM 추출 관계가 다름 |
| Normalizing flow | 변수변환 로그밀도, 가역 한 번 통과 | 정확한 MLE, $`Z=1`$·negative phase 0 |
| Diffusion / flow matching | 잡음 수준별 점수·에너지 계열, 역 SDE/ODE | denoising 또는 속도 회귀, 점수에서 정규화 소거 |
| Energy-inspired model | 에너지로 이동·선택하는 추출기의 분포 | 추출기 우도 하계, 유한 후보는 EBM의 근사 |
| Modern Hopfield | 저장 패턴 log-sum-exp 에너지, attention형 갱신 | 에너지 최소화의 구조, 표의 학습·분배함수 열은 별도 값 없음 |
| DEQ | 일반 고정점, gradient-step 조건에서 에너지 연결 | 암묵미분, 일반 고정점은 에너지 최소점일 필요 없음 |
| Autoregressive | 정규화된 조건부들의 곱, 순차 추출 | 정확한 MLE, 단계별 어휘 softmax |
| SimCLR / CLIP | 쌍선형 표현 점수 | ranking NCE, 배치합 근사 |
| SigLIP | 결합 쌍선형 에너지 | binary NCE, 공유 정규화 편향 |
| Word2vec | 단어–문맥 내적 | binary NCE, 편향 고정과 $`-\log k`$ 이동 |
| MoCo | 고정 target을 둔 표현 내적 | 고정점 반복의 근사, queue 음성 |
| AmorLIP | 쌍선형 조건부 에너지 | MLE와 작은 분배함수 예측망 |
| BERT | 가린 위치별 내적의 합 | 고정 가림 비율의 조건부 MLE, 위치별 분해 |
| DAE | 잠재·복원 표현의 쌍선형 구조 | 점수 정합과 Gaussian 복원 MLE의 연결 |
| Diffusion spectral representation | 잡음 수준별 목표와 공유 조건 표현 | 점수 정합, 분배함수 소거 |
| InF-Embed / decisive model | 질의별 후보 점수, sigmoid/softmax | ranking NCE, 질문이 정한 후보집합 |
| MaxEnt RL / soft Q | $`-Q/\lambda`$, 정확 softmax 또는 근사 추출 | soft Bellman, $`V=\lambda\log Z`$ |
| KL-regularized RL / RLHF | 기준정책을 기울인 잔차 EBM | mirror descent 계열 또는 DPO, DPO에서는 $`Z`$ 소거 |
| Diffusion policy | 목표 $`Q`$의 EBM을 확산 정책으로 표현 | 재가중 점수 정합 |
| MaxEnt IRL | 궤적의 누적보상 | MLE, 동역학 조건에 맞는 내부 추론 필요 |
| IBC / GAIL | 정책 에너지 또는 정책 표본추출기 | ranking NCE / 적대학습 |
| EBM world model | 상태–행동과 다음 상태의 쌍선형 에너지 | NCE/점수 정합, 무작위 특징으로 선형화 후 TD |
| Trajectory planning | 동역학·행동·비용·목표 항의 합 | MPPI/CEM·Langevin·확산·탐색, 항별 학습 또는 지정 |
| Best-of-N / SMC / power sampling | 생성기와 검증기 또는 power 목표 | IS·rejection·SMC·MH, 방법별 정규화·보정 |
| BBox-Adapter | 고정 생성기에 작은 점수 추가 | 생성기를 잡음으로 한 ranking NCE, 후보 탐색 |
| IREM / IRED / EBT | 완성 후보의 학습된 에너지 | 경사하강과 재시작, 최적화 또는 annealed 지형의 학습 |
| Compositional reasoning | 공유 제약 에너지의 MRF | 제약별 denoising·대조학습, PEM |
| RL / rejection-sampling fine-tuning | 검증기 기반 목표를 모델에 상각 | 역방향 KL / 정방향 KL |
| BOND | best-of-N 분포 | 정·역 KL 가중합 |
| Iterative BOND | 이전 모델의 best-of-N을 반복 | 움직이는 기준모델의 반복 증류 |
| WIND | 자기 정책 상대 승률의 잔차 EBM | 반복 증류와 연결되는 고정점 |
| Inference-aware fine-tuning | 기본정책과 승률의 근사 EBM | 선택분포 아래 우도 또는 보상, 선택 표본을 사용한 기울기 |

이 부록을 통해 본문에서 멀리 떨어진 방법도 같은 질문으로 비교할 수 있습니다. 단, 표의 짧은 셀보다 본문의 조건이 우선합니다. 특히 DEQ의 에너지 조건, 확산·토큰 합성의 보정, 궤적 기울임의 확률적 동역학 조건, best-of-N 승률 근사를 생략하면 표가 주장하는 것보다 강한 동치로 읽히게 됩니다.

## 실험 결과 심층 분석

이 문서는 **자체 통합 벤치마크나 새 모델의 정량 성능표를 제시하지 않는 튜토리얼**입니다. Table 1은 음성 표본의 분류, Table 2는 GAN 목적함수의 비교, Table 3은 방법론 분류입니다. 이들을 실험 성능 순위표로 해석할 수 없습니다. 데이터셋·하드웨어·지연시간·분산을 통일한 비교나 통계적 유의성 검정, 신뢰구간은 이 문서에 보고되지 않았습니다. (출처: [원문 §2.6·4.1·Appendix A](https://arxiv.org/html/2611.14383v1#A1))

인용 실험은 맥락에 따라 읽어야 합니다. CelebA 얼굴 속성 합성(Figure 1)은 독립 학습 성분의 조합을, 2차원 분포의 합성(Figure 4)은 역확산과 합성 MCMC의 차이를, 장애물을 늘린 계획(Figure 9)은 조건 potential의 재사용을 설명합니다. 추론에서는 power sampling과 GRPO, 합성 추론과 종단간 solver의 비교를 인용하지만 이 버전에 공통 평가조건의 수치를 새로 모아 놓지는 않았습니다. 따라서 본 리뷰도 인용 연구의 세부 실험을 직접 확인한 것처럼 개선율이나 최고 성능을 추가하지 않았습니다. (출처: [원문 §2.3](https://arxiv.org/html/2611.14383v1#S2.SS3), [§4.3](https://arxiv.org/html/2611.14383v1#S4.SS3), [§6.5](https://arxiv.org/html/2611.14383v1#S6.SS5), [§7.2–7.3](https://arxiv.org/html/2611.14383v1#S7.SS2))

검증 가능한 수치 예는 수학적 구분을 돕습니다. Figure 2의 혼합 가중치 0.5 대 약 0.72는 정규화 상수를 무시한 효과이고, Figure 12의 0.4 대 세 개의 0.2는 연산 순서의 차이입니다. 둘 다 모델의 테스트 정확도가 아닙니다. 실용적 의미는 “EBM이 몇 퍼센트 더 좋다”보다 **실제 구현이 어떤 분포를 추출하는지와 비용을 어디서 지불하는지를 확인할 수 있다**는 데 있습니다.

재현성 측면에서 원문에는 학습 목적함수, 표본추출 갱신, logistic regression의 Algorithm 1, 전체 방법 분류가 있습니다. 한편 이 자료만으로 인용된 모든 방법의 실험을 같은 설정에서 재현할 수 있다고 보기는 어렵고, 이 리뷰는 코드 실행이나 개별 인용 연구의 재현 실험을 수행하지 않았습니다. 이는 실행하지 않은 검증의 범위를 밝히는 것이며 새 실험의 실패나 방법론 결함을 주장하는 것이 아닙니다.

## 기술적 함의와 응용

저자들의 결론은 표현·학습·추론을 함께 선택해야 한다는 것입니다. 후보가 적은 판별 문제는 정확한 정규화를, 생성에서는 점수와 추출기의 일치를, 검색에서는 상대점수의 통계적 추정을, 행동과 계획에서는 동역학·기준정책·목표의 구분을 확인해야 합니다. 같은 최적분포를 말하는 모델도 파라미터화와 추정량, 실제 계산이 달라 사용 특성이 달라질 수 있습니다. (출처: [원문 §8](https://arxiv.org/html/2611.14383v1#S8))

리뷰어의 해석으로는 이 튜토리얼이 주는 가장 실질적인 도구는 **정규화 위치를 추적하는 습관**입니다. 입력으로 미분할 때 없어지는 항이 학습변수로 미분할 때는 negative phase가 되고, 혼합에서는 상대 가중치를 결정하며, 토큰별로 넣으면 전체 목표분포를 바꿉니다. 또한 낮은 에너지의 해를 찾았다는 사실과 Gibbs 분포의 표본을 얻었다는 사실을 구분하면, 생성·추론·최적화의 평가를 더 정확히 읽을 수 있습니다.

응용의 공통 구조는 학습한 성분을 고정하고 새로운 조건을 결합하는 데 있습니다. 검색의 지시, 계획의 목표와 제약, 언어모델의 검증기를 같은 방식으로 볼 수 있지만, 정규화 가능성·척도·구성요소 정확도·탐색 난도의 조건은 남습니다. 이 조건들을 명시한 채 연결을 읽는 것이, 모델 이름을 통합한다는 이 문서의 교육적 의의를 실제 분석 도구로 바꾸는 방법입니다.

검토 범위는 본문 §1–8과 부록 A 전체이며, 원문 하위 절과 이름 붙은 논의의 순서를 반영했습니다. 모든 식 (1)–(171)을 전사하거나 참고문헌 207편의 원문을 개별 검토하지는 않았습니다. 핵심 정의·기울기·합성·정책·추론 목표의 수식을 선별해 설명했으며, 인용 연구의 세부 벤치마크·증명은 이 버전이 제공한 서술 범위에서만 다뤘습니다. 원문의 arXiv 배포 조건은 [nonexclusive-distrib/1.0](http://arxiv.org/licenses/nonexclusive-distrib/1.0/)으로 확인됩니다. 이를 포괄적 그림 재사용 허가로 간주하지 않아 원문 그림 파일을 재배포하지 않았으며, 본문의 SVG는 설명한 식과 구조에 근거해 리뷰어가 새로 그린 자료입니다.
