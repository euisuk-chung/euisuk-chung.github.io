---
type: "Paper Review"
title: "[Paper Review] The Forecast After the Forecast: A Post-Processing Shift in Time Series — 시계열 예측기를 고정하고 오차를 줄이는 δ-Adapter"
description: "δ-Adapter가 기존 시계열 예측기의 가중치를 고정한 채 입출력을 보정하는 원리와 예측 길이별 오차, 두 가지 예측 구간의 포함률을 살펴봅니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "시계열"
  - "딥러닝"
  - "머신러닝"
resource: "https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-18T11:30:43+09:00"
sources:
  - id: "iclr-2026-6f7d90b1198fec96defd80b5ebd5bc81"
    resource: "https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf"
    title: "The Forecast After the Forecast: A Post-Processing Shift in Time Series"
    author: "Daojun Liang, Qi Li, Yinglong Wang, Jing Chen, Hu Zhang, Xiaoxiao Cui, Qizheng Wang, Shuo Li"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T11:30:43+09:00"
source_authors:
  - "Daojun Liang"
  - "Qi Li"
  - "Yinglong Wang"
  - "Jing Chen"
  - "Hu Zhang"
  - "Xiaoxiao Cui"
  - "Qizheng Wang"
  - "Shuo Li"
source_document_sha256: "6fc89fc525136c2de179ef6407db1ceef6209d88bd323b6d90f658d631ef4d13"
source_id: "iclr-2026-6f7d90b1198fec96defd80b5ebd5bc81"
source_revision: "iclr-2026-proceedings-6f7d90b1198fec96defd80b5ebd5bc81"
source_title: "The Forecast After the Forecast: A Post-Processing Shift in Time Series"
source_type: "paper"
source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf"
visual_sources:
  - path: "/img/reviews/2026/forecast-post-processing/adapter-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25"
    page: 25
    equations: "80–81"
    caption: "Ada-X+Y의 순전파와 공동 학습 과정. Liang 외, ICLR 2026 학회본 부록 C.5 식 80–81에 근거한 리뷰어 도식."
  - path: "/img/reviews/2026/forecast-post-processing/exchange.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=26"
    page: 26
    table: "Table 8"
    caption: "Exchange에서 DistPred의 예측 길이별 오차 감소량. Liang 외, ICLR 2026 학회본 표 8의 원본과 보정 후 오차 차이를 리뷰어가 계산하고 도식화했습니다."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/e76klRqJk_c"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=e76klRqJk_c">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

환율 예측이 자꾸 빗나간다면, 모델에 입력하는 과거 환율을 조금 조정하는 편이 나을까요, 모델이 내놓은 예측값을 고치는 편이 나을까요? ICLR 2026에서 Daojun Liang 등은 같은 예측기 DistPred에 두 방법을 따로 적용했습니다. 환율 데이터에서 **입력 보정은 720일 예측의 오차를 0.809에서 0.653으로 줄였지만, 96일 예측에서는 0.084에서 0.088로 늘렸습니다.** 평균만 보면 놓치기 쉬운 차이입니다. (출처: [부록 C.6, 표 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=26))

저자들이 제안한 δ-Adapter는 이미 배포한 시계열 예측기의 가중치를 고정하고 그 앞뒤에 작은 신경망을 붙입니다. 이 신경망을 어댑터라고 부릅니다. 입력이나 출력에 가할 수 있는 변화의 크기를 제한하면서, 특정 예측 길이에서 반복되는 편향처럼 규칙성이 있는 오차를 학습합니다. 같은 틀로 모델이 어떤 관측값에 의존하는지 살피고, 단일 예측값 주위에 불확실성을 나타내는 구간도 만듭니다. (출처: [1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=2) · [ICLR 발표 페이지](https://iclr.cc/virtual/2026/poster/10007022))

| 원문 순서 | 다루는 질문 |
| --- | --- |
| 1. Introduction | 배포 환경이 달라질 때 무엇을 다시 학습할까요? |
| 2. Methodology | 문제 정의 → 출력 잔차 학습 → 입력의 1차 근사 |
| 3. The Stability of δ-Adapter | 예측 변화의 상한 → 손실 감소 조건 → 입출력 결합 |
| 4. Implementation | 보정기 구현 → 입력 선택 → 분위수·컨포멀 보정 |
| 5. Experiments | 예측 오차 → 선택한 입력 검증 → 구간 포함률 → 구성 요소 분석 |
| 6. Conclusion 및 후속 진술 | 결론, 연구 지원, 윤리, 재현 절차, 참고문헌 |
| 부록 A, B, C | 관련 연구와 용어 → 증명 → 실험 설정과 세부 결과 |

## 핵심 기여와 혁신성

계절이 바뀌거나 전력 수요의 시간대별 분포가 달라지면, 학습 당시에는 잘 맞던 모델에도 편향이 생길 수 있습니다. 예측기 전체를 다시 훈련하면 비용이 들고, 관측이 도착할 때마다 갱신하는 온라인 방식은 업데이트 시점에 어떤 정답을 실제로 알 수 있었는가에 따라 평가가 달라집니다. 미래 관측치를 앞당겨 학습에 쓰는 일을 저자들은 정답 누출이라고 부릅니다. (출처: [1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=2) · [부록 C.4](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

이 논문은 예측기를 고정한 채 두 결정을 분리합니다. 첫째, 입력과 출력 중 어디에서 오차를 줄일 수 있는지 살핍니다. 둘째, 선택한 위치에서 어느 정도까지 바꿀지 제한합니다. 저자들은 작은 보정이 도움을 주는 조건을 수식으로 제시하고, 같은 구조를 입력 선택과 구간 예측으로 확장했습니다. 실무에서 특히 눈여겨볼 부분은 출력만 받을 수 있는 모델에도 보정기를 붙일 수 있다는 점입니다. (출처: [2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=3) · [부록 C.13, 표 13](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=30))

## 기술적 세부사항

과거 $`L`$개 시점에서 관측한 변수 $`d`$개의 행렬을 $`X`$라고 하겠습니다. 예측기 $`F`$는 앞으로 $`H`$개 시점의 목표 변수 $`m`$개를 예측합니다. $`H`$가 예측 길이(horizon)입니다. 입력 쪽 어댑터 **Ada-X**와 출력 쪽 어댑터 **Ada-Y**를 함께 쓰는 덧셈형 구현은 다음과 같습니다. (출처: [2.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=2) · [부록 C.5, 식 80–81](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

```math
\begin{aligned}
\hat Y &= F\bigl(X+\delta A_\theta^{\mathrm{in}}(X)\bigr),\\
\tilde Y &= \hat Y+\delta A_\theta^{\mathrm{out}}(\hat Y).
\end{aligned}
```

첫 줄의 $`A_\theta^{\mathrm{in}}`$은 각 관측값에 더할 방향과 크기를, 둘째 줄의 $`A_\theta^{\mathrm{out}}`$은 중간 예측 $`\hat Y`$에 더할 보정량을 계산합니다. 각 원소를 −1에서 1 사이로 제한하면 $`\delta`$는 한 번에 더하거나 뺄 수 있는 최대 절댓값입니다. 최종 예측 $`\tilde Y`$와 실제 관측값의 차이로 두 어댑터의 매개변수 $`\theta`$를 함께 학습합니다. (출처: [4.1절, 식 17](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=5) · [부록 C.5](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

![입력 보정기에서 고정 예측기를 거쳐 출력 보정기로 예측하고, 학습할 때는 반대 방향으로 기울기를 전달하는 구조]({{ '/img/reviews/2026/forecast-post-processing/adapter-flow.svg' | relative_url }})

Ada-X+Y의 순전파와 역전파를 리뷰어가 그렸습니다. 초록색 두 모듈만 학습합니다. (출처: [Liang 외, 부록 C.5, 식 80–81, PDF 25쪽](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))
{: .caption}

전력 소비, 변압기, 환율, 교통, 기상 데이터를 대상으로 점 예측과 구간 예측을 구분해 평가합니다. 점 예측에서는 오차를 제곱해 평균한 MSE와 절댓값을 평균한 MAE가 낮을수록 좋습니다. 예측 구간 포함률(PICP)은 실제 값이 예측 구간 안에 든 비율입니다. 구간을 넓히면 포함률도 높아질 수 있으므로 구간 폭과 함께 해석해야 합니다. (출처: [부록 C.2–C.3, 표 6과 식 71–72](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=24) · [5.3절, 그림 5–6](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=9))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

저자들은 배포 뒤 수요 패턴이 달라지는 상황에서 출발합니다. 기존 모델의 일부 층을 조정하거나 여러 예측기를 함께 쓰면 새 패턴에 적응할 수 있습니다. 다만 예측 기간이 길면 방금 만든 예측의 정답 전체를 받기까지도 오래 걸립니다. 예를 들어 내일부터 며칠간의 수요를 예측했다면, 내일 관측값 하나가 들어와도 나머지 날의 오차는 아직 알 수 없습니다. 저자들은 이런 시차와 함께 학습 결과의 변동성, 잦은 재학습 비용을 문제로 제시합니다. (출처: [1절 도입](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=1) · [배포 후의 세 가지 문제](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=2))

해법은 모델이 이미 익힌 패턴을 보존하면서 남은 오차의 규칙을 작은 모듈이 학습하도록 하는 것입니다. 입력을 조절하면 예측기가 활용하는 관측값을 바꿀 수 있고, 출력을 조절하면 예측값과 그 주변 구간을 바꿀 수 있습니다. 2절은 이 두 위치에서 같은 방향으로 움직였을 때 손실이 어떻게 달라지는지 분석합니다. (출처: [1절의 기여 및 2.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=2))

### 📖 **Chapter 2: Methodology**

#### 2.1 Problem Setup

어댑터가 없는 예측을 이 절에서는 $`F(X)`$로 씁니다. 저자들은 입력과 출력 각각에 덧셈형과 곱셈형을 정의합니다. 식 1.1–1.4를 같은 기호로 묶어 보면, 보정 대상 $`Z`$와 어댑터가 낸 값 $`a`$에 대해 다음 두 연산을 선택할 수 있습니다. (출처: [그림 1, 식 1.1–2](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=3))

```math
\tilde Z=Z+\delta a
\quad\text{or}\quad
\tilde Z=Z\odot(1+\delta a).
```

$`\odot`$는 같은 위치끼리 곱하는 연산입니다. 덧셈형은 관측값이 0이어도 값을 움직일 수 있습니다. 곱셈형에서는 0이 그대로 유지되고, 절댓값이 큰 원소일수록 같은 비율의 보정이 더 큰 차이를 만듭니다. 입력 쪽은 $`X`$에서, 출력 쪽 일반형은 $`F(X)`$와 $`X`$에서 보정량을 얻습니다. 앞서 본 결합 구현의 식 81은 중간 예측만 출력 모듈에 넣는 경우입니다. (출처: [2.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=3) · [식 81](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

#### 2.2 Output-Side Adapters as Shrinkage Residual Learning

잔차 $`r=Y-F(X)`$는 실제 값에서 예측값을 뺀 차이입니다. 보정기가 내놓은 방향을 $`g`$라고 두면, 덧셈형 출력 보정 후 잔차는 $`r-\delta g`$가 됩니다. 제곱 오차의 기댓값에 1/2을 곱한 위험을 $`R_{\mathrm{out}}`$이라 할 때, 식 3–4에서 보정 전 위험을 빼면 두 항이 남습니다. (출처: [식 3–5와 명제 2.1](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=3))

```math
R_{\mathrm{out}}(\delta)-R_{\mathrm{out}}(0)
=-\delta\,\mathbb E\langle r,g\rangle
+\frac{\delta^2}{2}\mathbb E\|g\|^2.
```

첫 항의 내적은 보정 방향이 잔차와 얼마나 일치하는지 나타냅니다. 수요를 반복해서 낮게 예측한 시간대에 위로 보정한다면 이 내적은 양수가 됩니다. 두 번째 항은 보정 크기의 제곱에 비례해 늘어납니다. 방향을 맞혀도 너무 멀리 움직이면 오차가 다시 커지는 이유입니다. 내적의 기댓값이 양수일 때 아래 범위에서 기대 손실이 줄어듭니다. (출처: [명제 2.1](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=3))

```math
0\lt\delta\lt
\frac{2\mathbb E\langle r,g\rangle}{\mathbb E\|g\|^2}.
```

실제 학습에서는 유한한 표본으로 방향을 추정합니다. 식 6은 보정 후 제곱 오차에 매개변수 크기나 복잡도에 대한 벌점을 더합니다. 저자들은 요일별 편향이나 예측 길이에 따른 오차처럼 작은 신경망으로도 표현할 수 있는 규칙을 겨냥합니다. (출처: [식 6](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=4))

#### 2.3 Input-Side Adapters via First-Order Linearization

입력을 바꿨을 때는 예측기가 그 변화에 어떻게 반응하는지까지 고려합니다. $`u(X)`$가 입력 보정 방향이고 $`J_F(X)`$가 입력 변화에 대한 출력의 민감도를 모은 야코비 행렬이라면, 식 7은 다음과 같이 예측값을 근사합니다. (출처: [식 7–8과 명제 2.2](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=4))

```math
F(X+\delta u(X))\approx F(X)+\delta J_F(X)u(X).
```

입력값을 올리더라도 모델의 반응에 따라 예측값은 내려갈 수 있습니다. 그래서 잔차와 비교할 대상은 입력의 변화가 출력에 전달된 결과 $`J_F(X)u(X)`$입니다. 이 방향과 잔차의 평균 내적이 양수이면 충분히 작은 양의 보정으로 위험이 감소합니다. 이어지는 3절은 이때 원래 예측에서 얼마나 벗어날 수 있는지 따집니다. (출처: [명제 2.2 및 3.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=4))

### 📖 **Chapter 3: The Stability of δ-Adapter**

#### 3.1 Prediction Stability Under Bounded Input Edits

입력 차이를 일정 배수 이상으로 증폭하지 않는 예측기를 립시츠 연속이라고 합니다. 이 배수의 상한이 $`L_F`$이고 입력 어댑터의 각 원소 절댓값이 1 이하이면, 원래 예측 $`\hat Y`$와 입력을 바꾼 예측 $`\tilde Y`$의 거리는 다음 범위에 있습니다. (출처: [명제 3.1, 식 9](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=4))

```math
\|\tilde Y-\hat Y\|
\le \delta L_F\|A_\phi^{\mathrm{in}}(X)\|
\le \delta L_F\sqrt{Ld}.
```

$`\sqrt{Ld}`$는 과거 길이와 변수 수를 곱한 전체 입력 원소 수에서 나옵니다. 지수함수로 양수 배율을 만드는 곱셈형에서는 입력의 최대 절댓값도 제한합니다. 두 경우 모두 다른 조건을 고정하면 보정 강도에 비례하는 상한을 얻습니다. 이 상한은 원래 예측과의 거리를 다루므로 실제 정답에 더 가까워지는지는 따로 살펴야 합니다. (출처: [따름정리 1, 식 10](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=4))

#### 3.2 Loss Stability and Guaranteed Local Improvement

이번에는 개별 표본의 손실을 봅니다. 이 절에서 $`g`$는 예측에 대한 손실의 기울기이고, $`d`$는 출력 보정 방향입니다. 기울기가 변하는 속도가 $`\beta`$로 제한되고 보정 방향이 음의 기울기와 일정 수준 $`\alpha`$ 이상 일치하면, 정리 2는 손실 변화의 상한을 제시합니다. (출처: [식 11–12](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=4) · [식 13과 정리 3](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=5))

```math
\ell(\tilde Y,y)-\ell(\hat Y,y)
\le -\delta\alpha\|g\|\|d\|
+\frac{\beta}{2}\delta^2\|d\|^2.
```

기울기와 보정 방향이 모두 0이 아니고 $`\alpha`$가 양수이면, 충분히 작은 보정에서는 첫 항이 두 번째 항보다 절댓값이 큽니다. 정리 3은 입력 방향 $`v`$가 출력에 만든 변화 $`s=J_F(X)v`$에 같은 논리를 적용합니다. 두 정리 모두 실제로 학습한 방향이 조건을 만족할 때의 국소적 결과입니다. (출처: [3.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=5))

#### 3.3 Compositional Stability (Input + Output)

입력 보정으로 예측이 움직인 뒤 다시 출력을 조정합니다. 출력 보정 방향의 크기 상한을 $`C_d`$로 두면, 합성한 예측의 이동 거리는 $`\delta L_F\|v\|+\delta C_d`$ 이하입니다. 손실 감소를 결정하는 것은 두 보정이 출력에서 만든 합 $`s+d`$의 방향입니다. 두 효과가 서로 상쇄될 수도 있으므로 4절의 구현에서는 보정량을 제한하고, 결합 모델은 하나의 손실로 학습합니다. (출처: [명제 3.2, 식 15–16](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=5) · [부록 C.5](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

### 📖 **Chapter 4: Implementation**

#### 4.1 δ-Adapter

저자들은 층을 여러 개 연결한 작은 신경망인 다층 퍼셉트론(MLP)으로 어댑터를 구성합니다. 쌍곡탄젠트 함수로 출력을 −1과 1 사이에 두고 필요하면 경계에서 값을 잘라 냅니다. 배율이 항상 양수여야 할 경우에는 $`1+\delta a`$ 대신 $`\exp(\delta a)`$를 쓸 수 있습니다. 예측 길이에 따라 편향이 달라질 수 있으므로 각 미래 시점의 보정량을 달리할 수 있게 합니다. (출처: [4.1절, 식 17](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=5))

#### 4.2 Feature Selector

어떤 시간대의 어떤 관측값이 중요한지 알고 싶다면 입력과 같은 모양의 마스크 $`M`$을 학습합니다. 식 18의 $`X'=X\odot M`$에서 마스크가 1인 곳은 그대로 통과하고 0인 곳은 지워집니다. 이 선택용 마스크는 0부터 1까지 움직이므로 앞서 설명한 소폭의 비율 보정보다 더 강하게 입력을 억제할 수 있습니다. (출처: [식 18](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=5))

학습 중에는 곧바로 0과 1을 고르는 대신 점수에 무작위 잡음을 더하고 시그모이드 함수로 연속적인 값을 만듭니다. 이를 Gumbel-Sigmoid 완화라고 합니다. 온도를 서서히 낮추면 값이 양 끝으로 몰립니다. 추론 시에는 연속값을 유지하거나 0.5를 기준으로 잘라 이진 마스크를 얻을 수 있습니다. 순전파에서 이진 결정을 내리고 역전파에서 시그모이드의 기울기를 쓰는 방법도 소개합니다. (출처: [식 19](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=6))

예측 손실만 줄이도록 학습하면 입력을 얼마나 남길지 통제하기 어렵습니다. 식 20은 적은 수의 입력을 남기고, 각 원소의 선택을 분명하게 하며, 시간상 이웃한 위치에서 선택이 자주 바뀌지 않도록 벌점을 줍니다. 평균 유지율 $`\bar m`$이 허용 비율 $`\kappa`$를 넘을 때만 $`\max(0,\bar m-\kappa)`$가 양수가 됩니다. 가령 허용 비율이 10%라면 10% 이내에서 쓰는 동안 이 항의 추가 비용은 없습니다. (출처: [식 20](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=6) · [식 78](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

#### 4.3 Distribution Calibrator

**4.3.1 Quantile Calibrator(QC)**는 미래 값이 어떤 수준 아래에 있을지를 확률별로 학습합니다. 예를 들어 상위 분위수는 큰 값이 나올 가능성을 반영한 예측 구간의 위쪽 경계로 쓸 수 있습니다. 식 21은 기준 예측에 분위수별 이동량을 더합니다. (출처: [식 21–23](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=6))

```math
q_{\tau,\theta}(X)=\hat Y+
\varepsilon a_\theta(X,\hat Y,\tau)\odot s_\theta(X,\hat Y).
```

$`\tau`$는 분위수 수준, $`a_\theta`$는 −1에서 1 사이의 보정값, $`s_\theta`$는 사례별로 학습한 양의 척도입니다. $`\varepsilon`$은 이 척도에 비례해 이동 폭을 조절합니다. 중앙 부근의 분위수를 정한 뒤 인접한 분위수 사이의 간격을 양수로 만드는 softplus 함수를 써서 상하 순서가 뒤집히지 않게 합니다. 과소 예측과 과대 예측에 서로 다른 비용을 주는 핀볼 손실에 포함률이나 분포의 일치도, 보정 크기에 대한 벌점을 더합니다. (출처: [4.3.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=6))

**4.3.2 Conformal Calibrator(CC)**는 점 예측을 중심에 두고, 잔차의 크기를 설명하는 양의 함수 $`w_\theta`$를 학습합니다. 그런 다음 학습에 쓰지 않은 보정용 데이터에서 오차를 이 척도로 나눕니다. (출처: [식 24](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=6) · [식 25–26](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=7))

```math
\begin{aligned}
r^{(i)}&=\frac{\|Y^{(i)}-\hat Y^{(i)}\|}
{w_\theta(X^{(i)},\hat Y^{(i)})},\\
C_\alpha(X)&=\{y:\|y-\hat Y\|\le
\kappa_\alpha w_\theta(X,\hat Y)\}.
\end{aligned}
```

$`r^{(i)}`$는 보정 표본 하나의 표준화된 잔차 크기입니다. 논문은 이 점수들의 $`1-\alpha`$ 분위수를 $`\kappa_\alpha`$로 둡니다. 목표 변수가 하나라면 이 값에 새 입력의 척도를 곱해 점 예측의 양쪽으로 같은 폭을 더하고 뺍니다. 변동이 큰 구간에서 더 큰 척도를 학습했다면 구간도 더 넓어집니다. 저자들이 제시한 유한 표본 보장은 보정 표본과 새 표본의 순서를 바꾸어도 결합분포가 같은 **교환가능성**을 전제합니다. 보장의 대상은 표본 전체에 걸친 주변 포함률입니다. (출처: [식 25–26](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=7) · [부록 C.9](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=27))

### 📖 **Chapter 5: Experiments**

기본 보정 강도는 0.1이고 변압기 데이터인 ETT에서는 0.01입니다. 최적화 알고리즘 Adam의 학습률은 $`10^{-4}`$입니다. 실험은 오차를 얼마나 줄였는지, 어떤 입력을 남겼는지, 실제 값이 구간 안에 얼마나 자주 들었는지 차례로 확인합니다. (출처: [5절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=7))

#### 5.1 Effectiveness of δ-Adapter

먼저 사전학습한 단변량 모델 Sundial-S와 다변량 모델 TTM-R2를 비교합니다. 전력 소비 데이터의 표기인 ELC에서 Sundial-S의 MSE는 원본 0.427, Ada-X 0.334, Ada-Y 0.404였습니다. 같은 순서로 MAE도 0.463, 0.410, 0.451이었습니다. 반면 TTM-R2의 Weather에서는 MSE가 0.150, 0.148, 0.143으로 출력 보정에서 더 낮았습니다. (출처: [표 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=7))

다음은 미래 정답을 미리 쓰지 않도록 설정한 비교입니다. 표 2에서 Exchange의 iTransformer는 고정 모델 0.383, SOLID 0.376, TAFAS 0.392, 저랭크 행렬로 일부 가중치를 조정하는 LoRA 0.376, Ada-X+Y 0.316을 기록했습니다. SOLID는 모델의 일부 층을, TAFAS는 선형 보정기를 갱신합니다. 수치는 네 가지 예측 길이의 오차를 평균한 결과입니다. (출처: [표 2](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=7) · [부록 A.5](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=18))

표 3은 DistPred, iTransformer, FourierGNN, FreTS, Autoformer에서 입력과 출력 보정을 분리해 비교합니다. 아래는 그중 DistPred의 두 데이터셋을 옮긴 결과입니다. 전력 소비에서는 출력 쪽, 환율에서는 입력 쪽의 평균 오차가 더 낮습니다. (출처: [표 3](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=8))

| DistPred의 예측 길이별 오차 평균 | 원본 | Ada-X | Ada-Y |
| --- | ---: | ---: | ---: |
| Electricity | 0.182 | 0.178 | 0.169 |
| Exchange | 0.350 | 0.302 | 0.319 |

마지막으로 데이터를 모아 한꺼번에 학습하는 배치 방식과, 시간 순서대로 관측값이 들어올 때 갱신하는 온라인 방식을 비교합니다. Weather에서 DistPred의 MSE는 원본 0.1710, 일반 미세조정 0.1715, 온라인 계속 학습 0.1700이었습니다. 두 어댑터를 결합했을 때는 배치 0.1602, 온라인 0.1560이었습니다. 부록 표 7을 함께 보면 같은 Weather의 iTransformer에서는 두 방식 모두 0.1609입니다. (출처: [그림 2](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=8) · [표 7](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=26))

#### 5.2 Effectiveness of the Feature Selector

저자들은 학습한 위치를 **남기는 실험과 지우는 실험**을 짝지었습니다. 전력 소비 데이터에서 10~95%를 남길 때 학습한 위치를 선택하면 무작위로 남길 때보다 오차가 낮았습니다. 반대로 학습한 위치를 지우면 오차가 크게 올랐습니다. 두 방향에서 확인한 결과는 이 예측기가 어느 입력에 의존하는지 보여 줍니다. (출처: [그림 3](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=8) · [5.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=9))

선택 비율을 제한하지 않고 최고 성능을 낸 경우도 따로 제시합니다. 전력 소비에서 오차는 0.163에서 0.159로 줄었고 표 4의 마스크 비율은 97%였습니다. 환율에서는 0.099에서 0.093으로 줄고 마스크 비율은 92%였습니다. 그림 4에서는 90%, 50%, 30%, 10%만 선택하도록 조건을 바꾸어도 주요 위치 일부가 계속 남습니다. (출처: [표 4와 그림 4](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=9))

#### 5.3 Performance of Calibrator

그림 5는 기존 구간 예측 방법 CQR, EnbPI, SPCI와 두 보정기의 PICP를 비교합니다. 아래 표는 각 막대 위 숫자를 옮긴 것입니다. ETT, Traffic, Electricity에서는 CC가, Weather에서는 QC가 가장 높은 포함률을 보였습니다. (출처: [그림 5](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=9))

| PICP(%) | CQR | EnbPI | SPCI | QC | CC |
| --- | ---: | ---: | ---: | ---: | ---: |
| ETT | 84.39 | 85.11 | 86.36 | 87.13 | 87.65 |
| Traffic | 21.35 | 22.80 | 24.45 | 24.88 | 25.43 |
| Electricity | 59.27 | 60.28 | 61.78 | 61.92 | 62.35 |
| Weather | 52.24 | 53.96 | 53.44 | 54.66 | 54.37 |

그림 6은 같은 표본에 두 방법을 적용한 모습을 보여 줍니다. 첫 사례에서 QC와 CC의 포함률은 각각 0.729와 0.698이고, 둘째 사례에서는 0.656과 0.677입니다. 봉우리 주변에서 구간이 넓어지며, 저자들은 QC가 대체로 넓고 CC가 비교적 좁은 구간을 만든다고 설명합니다. 표의 데이터셋별 백분율과 이 두 사례의 표본별 비율은 집계 범위가 다릅니다. (출처: [그림 6](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=9) · [부록 C.9](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=27))

#### 5.4 Ablation Studies

구성 요소를 바꾸는 실험에서는 먼저 보정 위치와 강도를 비교합니다. 저자들은 결합형의 중앙 오차와 변동 폭이 작았고, 보정 강도를 0.2까지 키우면 개선 폭이 줄거나 일관되지 않았다고 설명합니다. 이어서 전력 소비, 기상, 교통에서 덧셈형과 곱셈형을 비교합니다. PatchTST의 MSE 감소율은 각각 5.6%, 5.1%이고 TimeMixer에서는 1.6%, 1.8%였습니다. 모델에 따라 두 연산의 우선순위가 달라졌습니다. (출처: [그림 7과 표 5](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=10))

마지막으로 그림 8은 iTransformer의 Ada-X에서 보정 강도와 학습률을 각각 바꾼 결과와 Sundial을 저랭크 행렬로 미세조정하는 LoRA 실험을 보여 줍니다. 저자들은 전자에서 예측 성능이 비교적 안정적이었고 후자에서는 변동과 성능 저하가 나타났다고 보고합니다. (출처: [그림 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=10))

### 📖 **Chapter 6: Conclusion**

저자들은 고정된 예측기의 입출력을 제한된 범위 안에서 바꾸는 원리를 다시 정리합니다. 점 예측에서는 잔차를 줄이는 방향을 찾고, 해석에서는 입력을 선택하며, 불확실성 추정에서는 분위수나 잔차의 척도를 학습합니다. 이 세 용도 모두 기존 예측기의 가중치를 유지합니다. (출처: [6절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=10))

결론 뒤에는 연구비 지원 내역과 윤리·재현성 진술, 참고문헌이 이어집니다. 윤리 진술에는 대규모 언어 모델(LLM)의 기만적 설계 패턴을 다루는 벤치마크 이야기가 등장합니다. 5절과 부록 C에서 평가한 대상은 시계열 예측기입니다. 이 논문은 LLM을 보정기로 투입해 예측 오차나 불확실성이 개선되는지 비교한 실험을 보고하지 않았습니다. 재현성 진술에서는 환경을 설치한 뒤 `bash run.sh`를 실행하거나 제공한 노트북을 사용하는 절차를 안내합니다. (출처: [감사의 글, 윤리 및 재현성 진술, 참고문헌](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=11))

### 📖 **Chapter A: Related Work**

**A.1–A.3.** 고전적 방법인 ARIMA는 시점 간 차이를 구해 시계열의 성질을 안정화하고, 지수 평활법은 과거 값에 가중치를 줍니다. 이어 저자들은 합성곱과 순환 신경망, 어텐션, 그래프 모델이 시간적 의존관계를 표현하는 방식을 검토합니다. 시계열을 성분별로 분해하는 방식에서 출발해 Transformer 구조 개선, 비 Transformer 모델, 대규모 사전학습, 정규화와 해석 가능성 연구 순으로 정리합니다. (출처: [부록 A.1–A.3](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=17))

**A.4–A.6.** FSNet은 학습 속도가 다른 모듈을 조합하고, OneNet은 시간 축과 변수 간 관계를 맡는 두 모델을 결합합니다. 이어 SOLID와 TAFAS 등 추론 시점의 적응 기법을 검토한 뒤, 자연어 처리에서 쓰는 어댑터와 LoRA, 프롬프트·접두사 튜닝을 소개합니다. δ-Adapter가 이들로부터 가져온 아이디어는 큰 모델을 고정하고 적은 수의 매개변수를 학습하는 것입니다. 실제로 수정하는 대상은 시계열의 관측 행렬과 예측값입니다. (출처: [부록 A.4–A.6](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=18))

**A.7–A.8.** 저자들은 시간적 의존성이 있을 때 컨포멀 예측이 가정하는 잔차의 교환가능성이 성립하지 않을 수 있다고 명시합니다. 이어 배포 뒤 데이터 생성 과정이 달라지는 현상과, 그 결과 남는 오차 중 작은 함수로 표현할 수 있는 부분을 구별합니다. 후자에 해당하는 사례가 달력에 따른 편향과 예측 시점별 크기 오차입니다. 부록 B에서는 이런 오차를 줄일 수 있는 수학적 조건을 설명합니다. (출처: [부록 A.7–A.8](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=19))

### 📖 **Chapter B: Theoretical Proof**

**B.1.** 출력 보정의 증명에서는 $`A=\mathbb E\|g\|^2`$, $`B=\mathbb E\langle r,g\rangle`$로 둡니다. 둘 다 양수이면 제곱 오차 위험을 최소화하는 보정 강도는 $`B/A`$이고, 이때 위험이 $`B^2/(2A)`$만큼 줄어듭니다. 반면 $`B`$가 0 이하이면 양의 보정 강도를 아무리 작게 잡아도 개선되지 않습니다. (출처: [식 27–31](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=19))

**B.2, B.2.1, B.2.2.** 입력 쪽은 연속 미분 가능성과 적분 조건을 두고 기댓값 안에서 미분합니다. 0에서 위험의 도함수가 $`-\mathbb E\langle r,J_Fu\rangle`$이므로 내적의 기댓값이 양수이면 작은 구간에서 위험이 실제로 감소합니다. 예측기가 해당 구간에서 선형 변환에 상수를 더하는 아핀 함수이면 출력 보정과 같은 이차식이 정확히 성립합니다. 비선형 모델에서는 1차 근사로 구한 최적값과 곡률이 반영된 값을 구분하며, 식 52–54는 이 차이를 방향별 이차 미분으로 분석합니다. (출처: [식 32–41](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=20) · [식 42–54](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=21))

**B.3–B.7.** B.3은 입력 원소별 제한을 전체 거리 상한으로 바꾸고, B.4는 지수함수에 평균값 정리를 적용합니다. B.5에서는 손실의 매끄러움을 이용해 출력 보정의 손실 상한을 최소화합니다. B.6은 입력이 유도한 출력 변화량을 사용하고, B.7은 삼각부등식으로 두 단계의 이동 거리를 합합니다. 마지막에는 위치별 가중치로 두 방향을 섞어 손실이 줄어드는 쪽을 더 많이 반영하는 방법도 설명합니다. 부록 C에서는 실제 결합 모델의 학습 절차를 확인할 수 있습니다. (출처: [식 55–64](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=22) · [식 65–70](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=23))

### 📖 **Chapter C: Experimental Setup and Results**

#### C.1–C.3 데이터와 학습 목적

부록 C.1의 데이터 소개에 이어 C.2가 실제 관측 주기를 설명합니다. 변압기 부하와 유온을 기록한 ETT는 1시간 간격의 ETTh1·ETTh2와 15분 간격의 ETTm1·ETTm2로 나뉩니다. 전력 소비는 321개 고객의 시간별 사용량, 환율은 8개국의 일별 자료, 교통은 시간별 도로 점유율, 기상은 10분 간격의 21개 지표입니다. 같은 길이 96이라도 ETTh에서는 4일, ETTm에서는 하루, 환율에서는 96일에 해당합니다. (출처: [부록 C.1–C.2](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=23) · [표 6](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=24))

C.3에서는 미래 시점별 가중치를 두는 MSE와 MAE, 분위수별 핀볼 손실을 구체화합니다. 핀볼 손실에서 $`u`$가 실제 값에서 예측한 분위수를 뺀 오차라면 양수일 때 비용은 $`\tau u`$, 음수일 때는 $`(1-\tau)|u|`$입니다. 높은 분위수를 학습할수록 실제 값보다 낮게 예측한 쪽의 비용이 커집니다. 마스크에 대해서는 평균 유지량, 엔트로피, 시간에 따른 변화량, 예산 초과분에 더해 변수별로 여러 시점을 묶어 선택하는 그룹 희소성 항까지 정의합니다. (출처: [식 71–77](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=24) · [식 78–79](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

#### C.4–C.5 온라인 갱신과 결합 학습

온라인 평가에서 한 번에 새로 받는 관측값은 하나입니다. 시각 $`t`$까지 관측이 끝났다면, 그 직전 $`H`$개 시점이 정답으로 모두 채워진 사례를 꺼냅니다. 예를 들어 96개 시점을 예측하는 모델은 96개 시점 전에 예측을 시작했을 사례로 학습합니다. 아래는 부록 C.4의 버퍼 규칙과 C.5의 결합 학습을 연결해 쓴 리뷰어의 의사코드입니다. 구간 표기에서 오른쪽 끝은 포함하지 않습니다. (출처: [부록 C.4–C.5](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

```text
입력: 시각 t 직전까지의 관측열 X, 과거 길이 L, 예측 길이 H
학습 입력 = X[t-H-L : t-H]
학습 정답 = X[t-H : t]
중간 예측 = F(학습 입력 + δ × Ada-X(학습 입력))
최종 예측 = 중간 예측 + δ × Ada-Y(중간 예측)
최종 예측과 학습 정답 사이의 손실을 한 번 역전파
F의 가중치를 유지하고 Ada-X와 Ada-Y의 매개변수만 함께 갱신
반환: 갱신된 두 어댑터
```

두 모듈에는 Adam 최적화기를 각각 하나씩 두되, 같은 손실의 기울기를 사용해 동시에 갱신합니다. 여기서 가중치 고정과 기울기 전달은 별개의 결정입니다. 입력 보정기가 무엇을 바꿀지 배우려면 출력에서 시작한 기울기가 고정된 예측기를 지나 입력까지 전달되어야 합니다. (출처: [식 80–81과 학습 설정](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

#### C.6–C.7 예측 길이와 학습 횟수

도입부의 환율 사례를 네 길이로 펼쳐 보겠습니다. 표 8에서 원본의 오차는 96일, 192일, 336일, 720일 순으로 0.084, 0.190, 0.319, 0.809입니다. 아래 그림에서는 예측 길이별로 원본 오차에서 각 보정기의 오차를 뺐습니다. (출처: [부록 C.6, 표 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=26))

![DistPred의 환율 예측에서 입력 보정의 오차 감소량은 96일 −0.004, 192일 0.004, 336일 0.038, 720일 0.156이며 출력 보정은 각각 0, 0.008, 0.025, 0.095입니다.]({{ '/img/reviews/2026/forecast-post-processing/exchange.svg' | relative_url }})

리뷰어가 표 8을 바탕으로 계산한 DistPred의 환율 예측 오차 감소량입니다. 양수는 개선을 뜻합니다. (출처: [Liang 외, 표 8, PDF 26쪽](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=26))
{: .caption}

입력 보정의 96일과 192일 변화는 반대 방향으로 같은 크기여서 평균을 내면 서로 상쇄됩니다. 336일과 720일의 개선이 전체 평균을 끌어내리며, 특히 720일에서 차이가 큽니다. 출력 보정은 192일에서 입력 보정보다 나은 결과를 냈습니다. 따라서 처음의 질문에 답하려면 어느 기간의 예측을 사용할지부터 정해야 합니다. (출처: [표 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=26))

C.7은 훈련 데이터를 한 번 도는 단위인 에포크에 따라 검증·테스트 오차가 어떻게 변했는지 추적합니다. 저자들은 전력 소비, 교통, 기상에서 첫 에포크부터 결합형의 테스트 MSE가 원본보다 낮았고 약 다섯 에포크 뒤부터 개선이 완만했다고 설명합니다. 일부 곡선이 일찍 끝나는 이유는 조기 종료입니다. (출처: [부록 C.7](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25) · [그림 9](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=26))

#### C.8–C.10 계산 비용과 보정 방식, 온라인 비교

표 9에서 TabPFN의 매개변수는 4,800만 개이고 Ada-X+Y가 300만 개를 더합니다. 표 첫 행에서 Ada-X+Y의 훈련·테스트 시간은 각각 392초와 395초, 메모리는 1,983MB입니다. 같은 행에서 SOLID는 511초와 667초, 2,401MB이며 TAFAS는 603초와 861초, 3,468MB입니다. 저자들은 매번 가장 최근에 완성된 표본 하나만 쓰는 점을 시간 절약의 이유로 설명합니다. (출처: [부록 C.8, 표 9](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=27))

C.9의 선택 기준은 필요한 출력입니다. 여러 확률 수준의 경계가 필요하면 저자들은 한 번에 분위수 곡선을 제공하는 QC를 권합니다. 교환가능성을 전제할 수 있고 목표 주변 포함률에 대한 보장이 중요하면 별도의 보정 표본을 쓰는 CC를 권합니다. (출처: [부록 C.9](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=27))

C.10에서는 정답 누출을 제거한 뒤 길이별 온라인 성능을 보고합니다. 720일 환율 예측에서 DistPred의 원본 오차는 0.809, SOLID는 0.806, TAFAS는 0.808, Ada-X+Y는 0.642였습니다. 같은 표에서 96일에는 TAFAS가 0.080이고 Ada-X+Y는 0.085였습니다. 네 길이의 평균에서 나타난 순위와 짧은 구간의 순위가 달라지는 사례입니다. (출처: [부록 C.10, 표 10](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=28))

#### C.11–C.14 모듈 크기, 보정 강도, 블랙박스와 시각화

C.11은 층 수 2~4개와 층별 너비 64~512를 비교합니다. 전력 소비에서 너비 128일 때 세 깊이의 오차는 모두 0.157이었습니다. 깊이를 3으로 고정하고 너비를 64에서 512로 늘리면 0.158에서 0.152로 줄었습니다. C.12에서 저자들은 환경 변화가 비교적 큰 Traffic과 Weather에 0.1, ETT에는 0.01을 적용했다고 설명합니다. 표 12의 곱셈형 결합 실험은 강도 0.1과 0.2에서 모두 테스트 오차 0.162를 기록했습니다. (출처: [표 11](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=28) · [표 12](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=29))

C.13에서는 내부에 접근하지 않는 블랙박스 모델을 다룹니다. 기존 모델을 추가 학습 없이 적용한 뒤 Ada-Y로 출력만 보정했습니다. Weather에서 TabPFN의 오차는 0.875에서 0.552로, TimesFM은 0.168에서 0.157로 줄었습니다. 여기서 추가 학습 없이 사용한 대상은 원래 예측기이며, 출력 보정기는 따로 학습합니다. (출처: [부록 C.13](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=29) · [표 13](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=30))

마지막 C.14에서는 불확실성과 입력 선택을 각각 시각화합니다. 그림 11은 봉우리와 골에서 예측 구간의 폭이 달라지는 사례를 모았습니다. 그림 12는 사전학습한 iTransformer에서 입력의 90%, 50%, 30%, 10%를 선택해, 빨간색으로 표시한 과거 구간과 그 뒤의 예측 곡선을 함께 비교합니다. 선택 비율이 달라져도 유지되는 위치가 무엇인지 직접 살펴볼 수 있습니다. (출처: [그림 11](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=30) · [그림 12](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=31))

## 실험 결과 심층 분석

**평균 개선은 어느 조건에서 나왔을까요?** 표 2에서 Exchange의 DistPred는 0.350에서 0.297로 내려갑니다. 표시된 평균값 기준으로 원본 대비 약 15.1% 감소입니다. 같은 모델의 ELC는 0.182에서 0.175로 약 3.8% 줄어듭니다. 이 수치는 각각의 원본 오차를 분모로 계산했습니다. 또 ETTh1의 iTransformer에서는 LoRA가 0.448, 결합형이 0.449입니다. 저자들이 서술한 전반적 우세와 개별 조건에서의 최저 오차를 구분해 읽을 필요가 있습니다. (출처: [표 2](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=7))

**불확실성은 어떻게 개선됐을까요?** ETT의 CC는 기존 세 방법 중 포함률이 가장 높은 SPCI보다 1.29%포인트 높습니다. Weather의 QC는 기존 최고인 EnbPI보다 0.70%포인트 높습니다. 이는 실제 값이 구간 안에 든 비율의 차이입니다. 목표로 정한 포함률에 얼마나 가까워졌는지 판단하려면 그 목표 수준과 구간 폭도 필요합니다. 그림 5는 방법별 포함률을, 그림 6은 개별 사례에서 폭이 변한 양상을 보여 줍니다. (출처: [그림 5–6](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=9))

**어디까지 확인할 수 있을까요?** 일부 그림에는 오차 막대가 있지만, 위의 방법 간 차이에 대한 유의성 검정과 신뢰구간은 논문에 보고되지 않았습니다. 학습률과 보정 강도, 온라인 버퍼의 시간 범위, 두 어댑터의 동시 갱신 절차는 명시되어 있습니다. 이 리뷰의 수치는 학회본의 표와 그림에서 대조했으며 학습을 별도로 재실행하지 않았습니다. (출처: [5절](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=7) · [재현성 진술](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=11) · [부록 C.4–C.5](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25))

## 기술적 함의와 응용

이 논문을 실무에 적용할 때 제가 우선 살필 것은 **어떤 신호를 받아 보정기를 학습할 수 있는가**입니다. 예측기의 입력까지 기울기를 전달할 수 있다면 Ada-X와 Ada-Y를 함께 훈련할 수 있습니다. 예측 결과만 받을 수 있는 서비스라면 표 13처럼 과거 예측과 뒤늦게 도착한 실제 값을 짝지어 출력 보정을 평가할 수 있습니다. 미래 시점마다 정답이 확정되는 시각을 기록해 두어야 당시 가능했던 갱신을 재현할 수 있습니다. (출처: [부록 C.4–C.5](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=25) · [표 13](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=30))

환율 사례에서 짧은 예측과 긴 예측은 서로 다른 답을 줬습니다. 전력 수요처럼 예상값과 함께 변동 범위도 필요한 업무라면 점 예측의 오차, 구간의 포함률, 구간 폭을 각각 확인해야 합니다. δ-Adapter를 쓰면 예측기는 그대로 두고, 어느 시점의 오차를 고칠지와 불확실성을 어떤 형태로 전달할지를 따로 정할 수 있습니다. (출처: [표 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=26) · [부록 C.9](https://proceedings.iclr.cc/paper_files/paper/2026/file/6f7d90b1198fec96defd80b5ebd5bc81-Paper-Conference.pdf#page=27))
