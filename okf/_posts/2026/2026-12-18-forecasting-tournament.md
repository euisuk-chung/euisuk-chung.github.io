---
type: "Paper Review"
title: "[Paper Review] AI 예측 대회에서 출제자에게 상금을 걸면 어떤 질문이 나올까?"
description: "상위권 AI들의 전망이 갈리는 질문에 점수를 주는 예측 대회의 설계와 로그 점수 계산법을 살펴보고, 기존 대회와의 차이를 문항 형식별로 비교합니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "머신러닝"
  - "데이터분석"
  - "수학"
resource: "https://openreview.net/pdf?id=sla6EBQBNA"
generated:
  by: "process:blog-review"
  at: "2026-12-18T12:07:31+09:00"
sources:
  - id: "openreview-sla6ebqbna"
    resource: "https://openreview.net/pdf?id=sla6EBQBNA"
    title: "An Adversarial Tournament Design for Efficiently Probing the Frontier of AI Forecasting"
    author: "Ben Day, Scott Jeen, Simion-Vlad Bogolin, Maximilian Clark, Toby Shevlane"
    last_modified: "2026-06-25"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T12:07:31+09:00"
original_source_url: "https://openreview.net/pdf?id=sla6EBQBNA"
source_authors:
  - "Ben Day"
  - "Scott Jeen"
  - "Simion-Vlad Bogolin"
  - "Maximilian Clark"
  - "Toby Shevlane"
source_document_sha256: "b0ea800b018973c0890c21cd81f5f9fcc6c1a5b4b6721ab8ba5fbbf05fb50dc7"
source_id: "openreview-sla6ebqbna"
source_revision: "sha256:b0ea800b018973c0890c21cd81f5f9fcc6c1a5b4b6721ab8ba5fbbf05fb50dc7"
source_title: "An Adversarial Tournament Design for Efficiently Probing the Frontier of AI Forecasting"
source_type: "paper"
source_url: "https://openreview.net/pdf?id=sla6EBQBNA"
visual_sources:
  - path: "/img/reviews/2026/forecasting-tournament/threshold.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=sla6EBQBNA#page=3"
    page: 3
    figure: 1
    caption: "중앙값은 같고 확률이 몰린 곳은 다른 두 예측"
    attribution: "Day et al."
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/forecasting-tournament/tournament.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=sla6EBQBNA#page=4"
    page: 4
    figure: 3
    caption: "세 대회에서 문항별로 관측된 불일치 점수 분포"
    attribution: "Day et al."
    license: "CC BY 4.0"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/dsiKkkBxPKw"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=dsiKkkBxPKw">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

“금요일 금 현물 가격이 5,000달러를 넘을까요?” 두 AI가 똑같이 50%라고 답했습니다. 어느 가격대에 얼마씩 확률을 걸었는지도 물어봅니다. 한쪽은 5,000달러 근처에 몰아줬고, 다른 쪽은 크게 오르거나 크게 내릴 거라며 양쪽으로 나눠 줬습니다. 두 번째 질문을 하고 나서야 **두 AI가 금요일을 전혀 다르게 상상하고 있었다**는 걸 알게 됩니다. 논문의 금값 예시와 그림 1을 연결해 본 상황입니다. (출처: [3.1절](https://openreview.net/pdf?id=sla6EBQBNA#page=2), [그림 1](https://openreview.net/pdf?id=sla6EBQBNA#page=3))

Ben Day 등은 이 차이를 잘 드러내는 문제를 낸 사람에게 상금을 주기로 했습니다. 총상금 2만 5천 달러를 걸고 실제 대회를 열었습니다. 출제 점수는 금요일이 오기 전에 줄 수 있습니다. 강한 예측 시스템들이 확률을 얼마나 다르게 매겼는지는 답안이 제출되는 순간 알 수 있으니까요. (출처: [ICML 2026 AI 예측 워크숍 채택 목록](https://forecasting-workshop.github.io/papers.html), [논문 초록](https://openreview.net/pdf?id=sla6EBQBNA#page=1), [3.3절](https://openreview.net/pdf?id=sla6EBQBNA#page=4))

| 논문의 순서 | 핵심 질문 |
| --- | --- |
| 1. Introduction | 예측 실패 중 어떤 실패를 들여다볼까요? |
| 2. Existing Benchmarks | 기존 대회에서 상위권의 답은 얼마나 다를까요? |
| 3. A New Kind of Tournament | 어떤 질문을 허용하고 출제자를 어떻게 채점할까요? |
| 4. Preliminary Results | 실제로 의견이 더 갈리는 문제가 모였을까요? |
| Impact Statement, References, Appendix | 이 평가의 쓰임과 위험, 유형별 통계, 점수 계산과 참가자 구성은 어떨까요? |

[ICML 2026 예측 워크숍 84편 정리](https://euisuk-chung.github.io/2026/12/18/icml-forecasting-workshop/)에서 22번으로 소개한 논문입니다. (출처: [An adversarial tournament design for efficiently probing the frontier of AI forecasting](https://openreview.net/pdf?id=sla6EBQBNA#page=1))

## 핵심 기여와 혁신성

예측을 틀릴 때마다 알고리즘을 고치려 들면 무엇부터 손대야 할지 막막합니다. 어떤 사건은 공개된 정보를 더 잘 읽었다면 예상할 수 있었습니다. 어떤 사건은 당시에 알 수 없었던 우연에 크게 좌우됐습니다. 결과가 나온 뒤 오답 목록만 봐서는 두 경우를 가리기 어렵습니다. (출처: [1절](https://openreview.net/pdf?id=sla6EBQBNA#page=1))

저자들이 고른 단서는 실력이 비슷한 예측자들 사이의 불일치입니다. 예측자에게는 자기가 믿는 확률을 솔직하게 적을 유인을 주고, 출제자에게는 잘하는 예측자들끼리도 생각이 다른 주제를 찾을 유인을 줍니다. 제목의 ‘적대적’이라는 표현은 예측기가 잘하는 일이 늘어날수록 출제자도 새 문제를 찾아 경쟁하게 만든다는 뜻입니다. (출처: [3절](https://openreview.net/pdf?id=sla6EBQBNA#page=2), [3.2절](https://openreview.net/pdf?id=sla6EBQBNA#page=3))

## 기술적 세부사항

두 장의 성적표가 있습니다. 예측자는 실제로 일어난 결과에 얼마의 확률을 줬는지로 평가받습니다. 출제자는 가능한 결과마다 예측자들의 예상 점수가 얼마나 벌어질지로 평가받습니다. **예측자의 답이 똑같으면 어떤 결과가 나와도 점수 차이가 0이라 출제 점수도 0입니다.** (출처: [식 1–3](https://openreview.net/pdf?id=sla6EBQBNA#page=3))

출제 절차를 의사코드로 옮겨 봤습니다. 각 예측자는 같은 선택지에 대해 확률의 합이 1인 분포를 냅니다. 아래 계산 예시에서는 모든 선택지의 확률이 양수라고 두었습니다.

```text
입력 = 예측자별 확률표
불일치 = 0
가능한 결과를 하나씩 골라서
    그 결과에 각 예측자가 준 확률을 모은다
    평균 확률 = 모은 확률들의 평균
    점수 목록 = 각 확률에 밑이 2인 로그를 취하고 100을 곱한 값들
    불일치에 평균 확률 × 점수 목록의 분산을 더한다
반환 = 불일치의 제곱근
```

분산은 예측자들의 점수가 평균 주변에 얼마나 퍼져 있는지를 나타냅니다. 어떤 결과가 일어났을 때만 점수가 크게 벌어진다면, 그 결과에 여러 모델이 평균적으로 얼마나 높은 확률을 줬는지도 함께 반영합니다. (출처: [3.2절의 식 3](https://openreview.net/pdf?id=sla6EBQBNA#page=3), [점수 단위](https://openreview.net/pdf?id=sla6EBQBNA#page=4))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

일반적인 시험은 주어진 조건에서 풀 수 있는 문제를 출제합니다. 예측 대회에서는 출제자도 정답을 모르는 상태에서 문제를 냅니다. 실력 좋은 팀들이 하나같이 예상하지 못한 일이 벌어졌다고 해서, 그 사건을 다시 연구하면 더 정확한 모델을 만들 수 있으리라는 보장은 없습니다. (출처: [1절](https://openreview.net/pdf?id=sla6EBQBNA#page=1))

반대로 비슷한 실력의 두 팀이 같은 사건에 확연히 다른 확률을 매긴다면 무엇을 다르게 봤는지 물어볼 이유가 생깁니다. 저자들은 이런 문제를 개선의 실마리로 보고, 먼저 기존 대회의 상위권 답안에 그 실마리가 얼마나 남았는지 측정합니다. (출처: [1절의 연구 질문](https://openreview.net/pdf?id=sla6EBQBNA#page=1))

### 📖 **Chapter 2: Existing Benchmarks**

#### 2.1 ForecastBench

약 2주마다 200개 안팎의 예·아니요 질문이 나옵니다. 예측시장에서 가져온 문제는 시장 마감으로 한 번 판정합니다. 시계열에서 가져온 문제는 같은 예측도 7일, 30일, 90일 뒤처럼 여러 시점의 관측값으로 판정할 수 있습니다. 분석 자료에는 제출 마감일 27개와 약 410개의 기관·모델 조합이 들어 있습니다. (출처: [2.1절](https://openreview.net/pdf?id=sla6EBQBNA#page=1))

#### 2.2 Metaculus AI Benchmark Series

Metaculus에서는 한 대회 안의 봇이 같은 문제를 받습니다. 예·아니요, 여러 선택지 가운데 하나를 맞히는 객관식, 정해진 범위에 확률을 배분하는 수치형이 있습니다. 연구진은 2025년 가을 대회(Fall AIB)에서 성적이 좋은 봇 일곱 개를 골랐습니다. (출처: [2.2절 시작](https://openreview.net/pdf?id=sla6EBQBNA#page=1), [분석 대상](https://openreview.net/pdf?id=sla6EBQBNA#page=2))

#### 2.3 누구의 답을 한데 모을까

ForecastBench에서는 참가 시기가 다르면 서로 다른 문제를 풉니다. 연구진은 제출 마감일, 출처, 질문 ID, 결과 판정일이 같은 답만 한 묶음으로 만들었습니다. 이렇게 비교할 예측자들의 집합을 패널이라고 부릅니다. (출처: [2.3절](https://openreview.net/pdf?id=sla6EBQBNA#page=2))

순위는 결과가 확정됐고 빈자리를 추정치로 채우지 않은 답이 최소 50개인 예측자들의 평균 브라이어 점수로 정합니다. 그런 상위 10팀 중 최소 5팀이 실제로 답한 묶음만 남깁니다. Fall AIB 쪽은 매번 같은 일곱 팀이 한 패널입니다.

두 대회에서 공통으로 보는 첫 번째 숫자가 MAD입니다. 실제로 일어난 결과에 각 팀이 매긴 확률을 모아, 가능한 모든 두 팀 조합의 확률 차이를 절댓값으로 평균합니다. 예를 들어 세 팀이 50%, 60%, 70%를 줬다면 차이는 각각 10, 20, 10%포인트이고 평균은 약 13.3%포인트입니다. 두 번째 숫자는 패널의 평균 브라이어 점수입니다. 이 값이 낮을수록 관측된 결과에 더 잘 맞는 예측입니다. (출처: [2.3절과 표 1](https://openreview.net/pdf?id=sla6EBQBNA#page=2))

#### 2.4 서로 비슷하게 답했을 때의 두 가지 모습

| 자료 | 패널 수 | 평균 MAD | 평균 브라이어 점수 |
| --- | ---: | ---: | ---: |
| ForecastBench · Wikipedia | 50 | 0.041 | 0.002 |
| ForecastBench · yfinance | 49 | 0.034 | 0.244 |
| ForecastBench · FRED | 45 | 0.148 | 0.230 |
| ForecastBench · 예측시장 전체 | 232 | 0.056 | 0.063 |
| Fall AIB · 이진형 | 128 | 0.071 | 0.078 |
| Fall AIB · 객관식 | 23 | 0.105 | 0.392 |

원문 표 1에서 일부 행의 평균을 옮겼습니다. 가장 흥미로운 조합은 위 두 줄입니다. Wikipedia와 yfinance 모두 팀 간 확률 차이가 평균 4%포인트 안팎입니다. 그런데 브라이어 점수는 0.002와 0.244로 크게 갈립니다. 이진 질문에 매번 50%라고 쓰면 브라이어 점수가 0.25가 된다는 점을 떠올리면, 서로 동의한다는 말만으로 예측의 질을 가늠하기 어려운 이유가 보입니다. 거시경제 자료인 FRED에서는 팀 사이의 전망 차이도 컸습니다. (출처: [표 1과 2.4절](https://openreview.net/pdf?id=sla6EBQBNA#page=2))

### 📖 **Chapter 3: A New Kind of Tournament**

#### 3.1 답안지에 칸을 더 만들면 보이는 것

앞서 금값이 5,000달러를 넘을지 물었습니다. 이번에는 4,000달러에서 6,000달러 사이의 여러 구간에 확률을 배분해 달라고 합니다. 아래 그림은 이 차이를 숫자 0을 기준으로 보여 줍니다. (출처: [3.1절의 금값 예시](https://openreview.net/pdf?id=sla6EBQBNA#page=2))

![파란 분포는 0에, 빨간 분포는 −4와 4에 몰려 있지만 아래 누적확률 곡선은 0에서 모두 0.5를 지납니다.]({{ '/img/reviews/2026/forecasting-tournament/threshold.png' | relative_url }})

위는 확률밀도, 아래는 왼쪽부터 확률을 더한 누적분포입니다. (출처: [Day 외, 그림 1, PDF 3쪽 원문 발췌](https://openreview.net/pdf?id=sla6EBQBNA#page=3), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

실제 대회에서도 비슷한 일이 있었습니다. 2025년 2분기 Metaculus에서 트럼프 대통령의 이민 정책에 대한 순지지율이 어느 구간에 들지 물었습니다. 결과는 −4.2%였습니다. 정답인 ‘−2% 미만’에 커뮤니티는 29%, metac-o3는 68%가 넘는 확률을 줬습니다. (출처: [3.1절 사례](https://openreview.net/pdf?id=sla6EBQBNA#page=3))

그런데 저자들이 봇의 설명을 읽어 보니 봇은 이민 정책 지지율과 전반적인 지지율을 혼동하고 있었습니다. 당시 전반적인 지지율은 이민 정책 지지율보다 약 8%포인트 낮았습니다. 예상치가 한참 더 낮더라도 ‘−2% 미만’이라는 한 칸에 들어가니 오해가 드러나지 않았습니다. 저자들은 −100%에서 100%까지 분포를 받는 방식을 제안합니다. (출처: [3.1절과 그림 2](https://openreview.net/pdf?id=sla6EBQBNA#page=3))

원문의 표 2를 같은 원리로 읽을 수 있습니다. 특정 날짜까지 사건이 일어나는지 묻던 질문은 예상 날짜의 분포를 받게 바꿉니다. 특정 후보가 이길지 묻던 질문은 누가 이길지로 넓힙니다. 한 기간에 기준선을 넘는지 궁금했다면 그 기간 최댓값의 분포를 물을 수 있습니다. (출처: [표 2](https://openreview.net/pdf?id=sla6EBQBNA#page=4))

#### 3.2 두 종류의 점수

예측자에게는 자신이 믿는 확률을 그대로 적었을 때 기대 점수가 가장 높아지는 규칙이 필요합니다. 실제 결과를 $`\omega`$, 예측자가 그 결과에 둔 확률을 $`p(\omega)`$라고 하면 로그 점수가 그 조건을 만족합니다. 아래 두 번째 식은 이진 질문용 Metaculus 점수입니다. (출처: [식 1·2](https://openreview.net/pdf?id=sla6EBQBNA#page=3))

```math
\begin{aligned}
S(p,\omega)&=\log p(\omega),\\
S_B(p,\omega)&=100\big(\log_2 p(\omega)+1\big).
\end{aligned}
```

실제 결과에 50%를 줬다면 0점입니다. 100%를 줬다면 100점이고 25%를 줬다면 −100점입니다. 일어날 가능성을 아주 낮게 본 일이 실제로 일어나면 손해가 커집니다.

출제자 쪽으로 넘어가 보겠습니다. 결과를 모르는 지금, 각 결과를 차례로 정답이라고 가정합니다. $`N`$개 예측자의 분포를 평균한 $`\bar p`$를 가중치로 씁니다. 결과별로 점수에 똑같이 100을 더해도 분산은 바뀌지 않으므로 식 3에는 식 2의 상수항이 사라집니다. (출처: [식 3](https://openreview.net/pdf?id=sla6EBQBNA#page=3), [제곱근을 쓰는 이유](https://openreview.net/pdf?id=sla6EBQBNA#page=4))

```math
\begin{aligned}
\bar p(\omega)&=\frac1N\sum_{i=1}^N p_i(\omega),\\
D&=\sum_{\omega}\bar p(\omega)\,
\mathrm{Var}_i\!\left(100\log_2 p_i(\omega)\right).
\end{aligned}
```

**두 팀이 정반대로 80%와 20%를 냈다고 해 보겠습니다.** ‘예’가 정답이라면 점수 차이는 $`100\log_2(0.8/0.2)=200`$점입니다. ‘아니요’가 정답이면 두 팀의 순서만 뒤집힙니다. 어느 쪽이든 두 점수가 평균에서 각각 100점씩 떨어져 있습니다. 이 예시에서 두 팀을 모집단으로 두면 각 결과의 분산은 10,000입니다. 두 결과의 평균 확률은 각각 0.5이므로 가중합도 10,000입니다. 대회에서 보고하는 $`\sqrt D`$는 100점이 됩니다.

두 팀 모두 50%를 냈을 때도 평균 예측은 50%입니다. 이때는 어느 쪽이 정답이든 두 팀 점수가 같아 출제 점수가 0입니다. 동일한 평균 전망을 보고도 출제자가 받을 점수는 이렇게 달라집니다. (출처: [식 2·3을 이용한 리뷰어 계산](https://openreview.net/pdf?id=sla6EBQBNA#page=3))

#### 3.3 누구에게 답을 받고 언제 결과를 알려 줄까

실력이 크게 떨어지는 봇을 섞으면 그 봇의 오류만으로 의견 차이가 벌어집니다. 그래서 대회는 실적이 검증된 봇들로 고정 패널을 꾸립니다. 출제자들에게는 같은 수의 문제를 낼 기회를 줍니다. 답안이 도착하는 즉시 출제 점수를 알리면 참여자는 사건이 끝날 때까지 기다릴 필요 없이 다음 문제의 주제와 형식을 조정할 수 있습니다. (출처: [3.3절](https://openreview.net/pdf?id=sla6EBQBNA#page=4))

### 📖 **Chapter 4: Preliminary Results**

![문항별 불일치 점수의 중앙값이 ForecastBench 약 12점, Fall AIB 약 37점, 새 대회 약 80점으로 올라갑니다.]({{ '/img/reviews/2026/forecasting-tournament/tournament.png' | relative_url }})

각 점은 한 문항이고 상자 안의 선은 중앙값입니다. (출처: [Day 외, 그림 3, PDF 4쪽 원문 발췌](https://openreview.net/pdf?id=sla6EBQBNA#page=4), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

진행 중인 대회에서 문항별 불일치 점수의 중앙값은 약 80점이었습니다. ForecastBench에서는 약 12점, Fall AIB에서는 약 37점입니다. 각 문항에서 예측자들의 점수가 더 크게 벌어졌다는 것이 이 단계에서 확인된 성과입니다. 저자들은 이런 문항에서 어느 쪽의 근거가 더 좋은지 가려낼 수 있다면 점수를 올릴 기회가 생긴다고 해석합니다. (출처: [4절](https://openreview.net/pdf?id=sla6EBQBNA#page=4))

### 📖 **Chapter 4 이후: Impact Statement**

저자들은 정책과 공중보건, 경제 분야에서 확률에 근거한 의사결정이 개선되기를 기대합니다. 반면 강한 예측 시스템들도 의견이 크게 갈리는 주제를 모아 공개하면 기관의 대응을 예상하는 데 악용될 수 있다고 지적합니다. 이런 전망은 여러 판단 자료 가운데 하나로 쓰라고 권고합니다. 이어 참고문헌과 부록이 나옵니다. (출처: [영향 진술](https://openreview.net/pdf?id=sla6EBQBNA#page=5))

### 📖 **Chapter 부록: Appendix**

#### 문항 유형별로 나눠 본 점수

부록 표 3의 유형별 문항 수를 더하면 ForecastBench 427건, Fall AIB 241건, 새 대회 139건입니다. 새 대회에는 객관식 12건, 날짜형 47건, 수치형 80건이 포함됐습니다. 문항 구성이 대회마다 다르니 직접 비교할 수 있는 유형은 객관식과 수치형입니다. 두 유형의 차이는 다음 절에서 따로 살펴봅니다. (출처: [부록 표 3](https://openreview.net/pdf?id=sla6EBQBNA#page=5))

#### 날짜와 숫자를 채점하는 방법

날짜와 숫자의 범위를 일정한 간격으로 200칸 나누고 각 칸에 확률을 받습니다. 한쪽 경계가 열려 있으면 범위 밖의 확률도 해당 끝 칸에 넣습니다. 식 3에는 칸 사이의 순서나 거리를 반영하는 항이 없습니다. 채점할 때는 선택지가 200개인 객관식처럼 다룹니다. (출처: [부록의 연속형 문항 처리](https://openreview.net/pdf?id=sla6EBQBNA#page=5))

#### 가장 의견이 갈렸던 질문

가장 높은 282.94점을 받은 문제는 2026년 6월 8일부터 8월 12일까지 미국 소비자제품안전위원회의 제품 리콜 공지가 몇 건 나올지를 물었습니다. 뒤이어 원자력규제위원회 문서 수, 보스니아 헤르체고비나 총선 후보 명부 수, 미국의 총기 난사 사건 수, 항공 당국의 감항성 개선 지시 수가 나옵니다. 다섯 문제가 모두 건수를 묻습니다. (출처: [부록 표 4](https://openreview.net/pdf?id=sla6EBQBNA#page=6))

#### 출제자와 예측자 모집

플랫폼 예측 경험, 평가 설계 경험과 분야별 전문성 등을 기준으로 지원자를 검토했습니다. 지원자 42명이 모두 받아들여졌고 39명이 등록했습니다. 논문 작성 시점까지 한 문제 이상 낸 사람은 29명입니다. 총상금은 출제 누적 점수에 비례해 배분합니다. 대회 전체 한도인 500문제가 다 채워지면 문제당 평균 50달러라는 계산입니다. (출처: [부록 모집 과정](https://openreview.net/pdf?id=sla6EBQBNA#page=5), [상금 배분](https://openreview.net/pdf?id=sla6EBQBNA#page=6))

예측 패널은 2024년 4분기 이후 Metaculus에서 좋은 성적을 낸 봇 11개로 구성했습니다. 주최 측이 운영하는 Mantic도 포함돼 있습니다. (출처: [부록 표 5](https://openreview.net/pdf?id=sla6EBQBNA#page=6))

## 실험 결과 심층 분석

새 대회와 Fall AIB에 공통으로 있는 두 문항 형식을 비교해 보겠습니다. 평균 옆 괄호는 평균의 95% 신뢰구간입니다. 중앙값 옆 괄호는 문항 점수의 10–90백분위 범위입니다. (출처: [부록 표 3](https://openreview.net/pdf?id=sla6EBQBNA#page=5))

| 유형 | 대회 | 문항 수 | 평균 (95% 신뢰구간) | 중앙값 (10–90백분위) |
| --- | --- | ---: | ---: | ---: |
| 객관식 | Fall AIB | 23 | 49.5 (40.6–58.4) | 44.6 (26.6–72.5) |
| 객관식 | 새 대회 | 12 | 58.7 (32.5–84.9) | 47.3 (33.4–80.7) |
| 수치형 | Fall AIB | 90 | 62.8 (56.0–69.6) | 56.1 (36.2–93.5) |
| 수치형 | 새 대회 | 80 | 91.7 (84.2–99.2) | 88.1 (53.2–140.2) |

두 대회의 전체 중앙값은 약 43점 벌어졌습니다. 같은 형식 안에서 보면 수치형의 중앙값 차이는 32.0점이고 객관식은 2.7점입니다. 특히 새 대회 객관식 12건의 평균 신뢰구간이 넓습니다. 유형별 차이에 대한 별도의 유의성 검정 결과는 논문에 보고되지 않았습니다.

이 표를 읽을 때 저는 전체 중앙값과 유형별 중앙값을 함께 봅니다. ForecastBench는 표에 이진형만 있고 새 대회에는 이진형 자체가 없습니다. 출제자 보상과 답안 형식이 함께 달라졌으니, 전체 차이를 모두 상금의 효과로 읽을 수는 없습니다. 논문이 보여 준 것은 두 장치를 함께 쓴 대회에서 상위권의 전망이 더 크게 갈렸다는 초기 관찰입니다. (출처: [그림 3과 4절](https://openreview.net/pdf?id=sla6EBQBNA#page=4), [표 3](https://openreview.net/pdf?id=sla6EBQBNA#page=5))

## 기술적 함의와 응용

처음의 금값 질문으로 돌아가 보겠습니다. 기준 가격을 넘길지에만 관심이 있다면 두 팀의 답은 같습니다. 반면 가격이 크게 움직일 때에 대비해야 하는 사람에게는 5,000달러 근처에 확률이 몰렸는지, 멀리 떨어진 두 곳에 몰렸는지가 중요합니다.

제가 예측 시스템을 평가한다면 먼저 실제 결정에 필요한 차이가 답안지에 드러나는지 보겠습니다. 그다음 팀별 예상 점수가 크게 벌어지는 문항부터 어떤 정보와 가정을 썼는지 대조하겠습니다. 출제 점수로는 어디를 먼저 살펴볼지 정할 수 있습니다. 어느 팀의 전망이 더 좋았는지는 결과가 나온 뒤 예측자 성적표에서 확인할 일입니다.
