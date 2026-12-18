---
type: "Conference Recap"
title: "[ICML 2026] 비 올 확률 70%, 야외 공연을 취소할까? — AI 예측 워크숍 84편 읽기"
description: "ICML 2026 AI 예측 워크숍 구두 발표 5편을 살펴보고, 채택 논문 84편을 판단의 불확실성부터 예측시장과 시계열 응용까지 주제별로 정리합니다."
date: "2026-12-18"
tags:
  - "Conference"
  - "AI Agent"
  - "시계열"
  - "머신러닝"
resource: "https://forecasting-workshop.github.io/papers.html"
generated:
  by: "process:blog-review"
  at: "2026-12-18T11:34:21+09:00"
sources:
  - id: "icml-2026-forecast-workshop"
    resource: "https://forecasting-workshop.github.io/papers.html"
    title: "Forecasting as a New Frontier of Intelligence — Accepted Papers"
  - id: "icml-2026-54091"
    resource: "https://icml.cc/virtual/2026/workshop/54091"
    title: "Forecasting as a New Frontier of Intelligence"
  - id: "icml-forecast-openreview-2026"
    resource: "https://openreview.net/group?id=ICML.cc/2026/Workshop/Forecast"
    title: "Forecast@ICML26"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T11:34:21+09:00"
source_id: "icml-2026-forecast-workshop"
source_revision: "sha256:54d3edaaf0843913cb64f0b4bdc03b6d1a41fb41d35d5c14c89e4d56e8c1ec94"
source_url: "https://forecasting-workshop.github.io/papers.html"
visual_sources:
  - path: "/img/reviews/2026/icml-forecasting-workshop/allocation.svg"
    kind: "reviewer-diagram"
    source_url: "https://icml.cc/virtual/2026/79774"
    caption: "gpt-5.4-mini의 문제당 추론 비용과 정확도를 발표 초록의 수치로 비교했습니다."
---

## 비 올 확률은 같은데 왜 한 팀만 행사를 취소했을까

토요일 야외 행사를 준비하고 있습니다. 월요일에 물어보니 비가 올 확률이 70%랍니다. 금요일 아침, 강한 비구름이 예상보다 늦게 도착한다는 예보가 나왔습니다. 다시 물어봤더니 여전히 70%라고 합니다.

이 숫자를 보고 공연팀은 행사를 취소했고, 옆 부스의 운영팀은 예정대로 진행했습니다. 공연팀은 낮에 10분만 비가 와도 장비를 전부 걷어야 합니다. 부스에는 천막이 있고요. 게다가 그 70%는 **토요일 하루 중 한 번이라도 비가 올 확률**이었습니다. 낮 공연 시간에 비가 올 가능성은 두 팀 모두 아직 모릅니다.

제가 만든 예시지만, 2026년 7월 11일 서울에서 열린 ICML 워크숍 *Forecasting as a New Frontier of Intelligence*의 논문 목록을 읽으며 자꾸 이 상황이 떠올랐습니다. 새 근거가 생겼는데 왜 숫자가 그대로일까. 애초에 지금 결정에 필요한 질문을 했을까. 내일 결과를 모르는 오늘, 둘 중 무엇부터 확인할 수 있을까. (출처: [워크숍 프로그램](https://forecasting-workshop.github.io/), [ICML 공식 일정](https://icml.cc/virtual/2026/workshop/54091))

[공식 채택 목록](https://forecasting-workshop.github.io/papers.html)에는 구두 발표 5편, 스포트라이트 10편, 포스터 69편이 있습니다. 먼저 의사결정에 가까운 세 가지 질문과 구두 발표 다섯 편을 살펴보고, 뒤에는 **84편 전체**를 주제별로 정리했습니다. 각 항목의 제목을 누르면 해당 논문으로 이동합니다.

## 예측을 믿기 전에 던질 세 가지 질문

### 1. 같은 70%에 몇 명이 동의했을까

열 명이 모두 70%라고 답했습니다. 다른 방에서는 다섯 명이 45%, 나머지 다섯 명이 95%라고 답했습니다. 두 방의 평균은 70%로 같습니다. 그런데 어느 방에서 서로 다른 전제를 놓고 이야기하고 있을 가능성이 더 클까요?

**Beta-Bernoulli Calibrator**는 모델이 말한 사건 확률 하나를 받아 그 확률에 대한 분포를 만듭니다. 학습할 때 실제 결과와 사람들의 전망을 함께 씁니다. 위의 예시에서 평균과 함께 사라졌던 의견 차이를 다룰 수 있습니다. 여러 사람이 동의했다는 사실만으로 그들의 전망이 옳다는 결론까지 나오지는 않습니다. (출처: [Dai 외, 20번](https://openreview.net/forum?id=CJd8EW3Oqj))

### 2. 새 소식을 읽고 판단을 바꿨을까

EvolveCast는 모델이 처음에 얼마를 답했는지와 새 정보가 들어온 뒤 얼마나 움직였는지를 나눠 봅니다. 연구진이 조사한 모델은 사람에 비해 기존 판단을 보수적으로 수정했습니다. 처음과 마지막에 모두 70%를 답했더라도, 실은 중간에 한 번 40%까지 낮췄다가 다시 올렸을 수 있습니다. 최종 숫자만 저장하면 그 과정이 사라집니다. (출처: [EvolveCast, 31번](https://openreview.net/forum?id=8YeXiIc44s))

반대로 바뀌지 않아야 할 때도 있습니다. 66번 연구는 같은 사건에 관한 질문 표현이나 출처 요약의 문구를 바꿨습니다. 평가한 네 모델에서는 50%를 경계로 더 가능성 높다고 본 쪽이 뒤집히기도 했습니다. 두 연구를 나란히 읽고 나니 **새 사실을 추가하는 시험과 같은 사실을 다시 말하는 시험**을 따로 해 봐야겠다는 생각이 들었습니다. (출처: [Presentation Robustness, 66번](https://openreview.net/forum?id=ohagh74v0a))

### 3. 이 숫자를 보고 행동을 정할 수 있을까

25번 논문은 예측을 보여 주는 화면에 주목합니다. 화면에 보이는 정보는 같은데 필요한 행동이 달라지는 두 상황을 찾아봅니다. 맨 앞의 행사에 대입하면 새벽에만 비가 오는 경우와 낮 공연 중에 비가 오는 경우입니다. 하루 강수 확률만 표시한 화면은 둘을 구별할 수 없습니다. 숫자를 소수점 두 자리까지 보여 줘도 마찬가지입니다. (출처: [Auditing Actionability, 25번](https://openreview.net/forum?id=Vu3NvCY2jo))

비용을 넣으면 질문이 한층 구체적입니다. 다음은 설명을 위한 가정입니다. 실내 대관을 확정하면 30만 원이 들고, 야외 공연 도중 비가 오면 100만 원의 손해가 납니다. 비가 오지 않으면 추가 비용은 없습니다.

| 공연 중 강수 확률 | 야외 진행 시 평균 손해 | 실내 대관 비용 | 평균 비용이 작은 쪽 |
| --- | ---: | ---: | --- |
| 20% | 20만 원 | 30만 원 | 야외 |
| 30% | 30만 원 | 30만 원 | 동일 |
| 70% | 70만 원 | 30만 원 | 실내 |

이 단순한 계산에서 필요한 건 **공연 중 강수 확률이 30%를 넘는지**입니다. 토요일에 비가 올 확률 70%를 표의 마지막 줄에 바로 넣은 순간부터 다른 문제를 푼 셈입니다.

## 구두 발표 다섯 편에서 본 예측의 차이

### 01. 근거와 확률을 같이 고쳐 쓰는 BLF

Kevin Murphy의 Bayesian Linguistic Forecaster는 검색할 때마다 지금까지의 판단을 짧은 근거 요약과 숫자로 남깁니다. 다음 도구를 사용하면 두 항목을 함께 갱신합니다. 여러 번 독립적으로 시도한 결과는 확률을 로그 오즈로 바꿔 합친 뒤 극단값을 누그러뜨리고, 출처별로 사건 발생 빈도가 다른 점도 보정합니다. 로그 오즈는 사건이 일어날 가능성과 일어나지 않을 가능성의 비율에 로그를 취한 값입니다.

비교 상대가 특히 흥미롭습니다. 예측시장에선 이미 사람들이 제시한 확률을 쓸 수 있습니다. 저자는 여기에 다른 유형의 질문에 대한 과거 빈도를 합친 기준선을 두었습니다. 공개 논문 v1의 표 1에서 이 기준선의 전체 Brier Index는 78.0, BLF는 83.5입니다. 이 지표는 높을수록 좋습니다. 400개 질문에 판정 시점이 여럿이라 표의 전체 관측 수는 791개이고 BLF 행은 790개입니다. 83.5를 정답률 83.5%로 읽으면 안 됩니다. (출처: [ICML 발표](https://icml.cc/virtual/2026/79802), [공개본 v1 표 1](https://arxiv.org/pdf/2604.18576v1))

### 02. 한 문제에 얼마만큼의 계산을 쓸까

답을 검토하게 할 수도 있고, 여러 예측을 따로 만들어 모을 수도 있습니다. 세 번째 방법은 간단히 한 번 답한 뒤 판단이 불확실할 때만 더 많은 작업을 배정하는 것입니다. 연구진은 모델들의 지식 기준일 이후에 판정된 이진 질문 228개를 사용했고, 두 결과의 개수를 맞췄습니다.

![gpt-5.4-mini의 세 방법 중 문제별 배분은 문항당 0.18달러, 병렬 집계는 0.90달러, 반복 검토는 1.67달러]({{ '/img/reviews/2026/icml-forecasting-workshop/allocation.svg' | relative_url }})

문항당 비용은 막대 길이, 정확도는 오른쪽 숫자로 표시했습니다. 발표 초록 수치로 직접 그렸습니다. (출처: [Aboutorabi 외, ICML 구두 발표](https://icml.cc/virtual/2026/79774))
{: .caption}

gpt-5.4-mini에서는 문제별 배분이 가장 저렴했고 관측 정확도도 가장 높았습니다. gpt-5.4-nano에서는 가장 성능이 좋은 병렬 집계 방식과 비교해 비용이 약 13분의 1이었지만, 정확도 차이는 통계적으로 뚜렷하지 않았습니다. 비용을 아꼈다는 주장과 정답을 더 맞혔다는 주장은 이렇게 갈립니다.

### 03. 문장을 이어 쓰던 모델은 숫자의 흐름도 읽을까

연구진은 Qwen3-0.6B의 가중치를 고정하고 내부 상태에 선형 변환 하나를 붙였습니다. 평범한 텍스트에서 얻은 내부 표현을 숫자 궤적으로 읽을 수 있는지 알아보기 위해서입니다. 출력 토큰의 확률분포에서는 한 번의 계산으로 서로 교차하지 않는 분위수 전망도 얻었습니다. 예를 들어 하위 10% 경계가 상위 90% 경계보다 높아지는 모순을 피한다는 뜻입니다. (출처: [Roger 외, ICML 발표](https://icml.cc/virtual/2026/79768))

이 실험이 보여 주는 건 다음 값을 예상하는 데 쓸 수 있는 정보가 사전학습 뒤에 남는다는 점입니다. 그 정보로 아직 나오지 않은 뉴스를 얼마나 잘 맞히는지는 별도의 평가가 필요합니다.

### 04. 동물의 다음 움직임을 어떻게 표현할까

동물이 나무 뒤로 들어가면 화면에서 잠시 사라집니다. 이때 픽셀 색을 예측하는 대신 몸 위 여러 점이 어느 방향으로 움직이는지 기록할 수 있습니다. *Forecasting Motion in the Wild*는 점들의 이동 경로를 행동을 나타내는 단위로 쓰고, 가려지는 구간까지 고려하는 확산 트랜스포머를 제안합니다. 연구진은 장면 전환을 탐지하고 카메라 움직임을 보정해 동물 영상에서 300시간 분량의 움직임을 모았습니다. (출처: [Thakkar 외, ICML 발표](https://icml.cc/virtual/2026/79780))

### 05. 석 달치 뉴스를 날짜순으로 다시 보여 주는 FutureSim

FutureSim은 2026년 1월부터 3월까지 뉴스를 차례로 공개합니다. 이미 판정된 문제의 결과도 시간에 맞춰 들어옵니다. 에이전트가 예전 전망을 기억하고 다음 판단에 반영할 기회가 생깁니다. 공개 논문 v1의 평가에는 330개 질문이 쓰였습니다.

가장 좋은 에이전트의 정확도는 약 25%였습니다. 앞의 228개 이진 질문에서 나온 80.7%와 비교하면 큰 차이처럼 보이지만, 여기서는 정해진 보기가 없는 질문에 가능한 답을 직접 쓰고 그중 가장 높은 확률을 준 답을 채점합니다. 후보가 둘이라고 놓고 계산한 50% 기준선은 여기서 쓸 수 없습니다. (출처: [ICML 발표](https://icml.cc/virtual/2026/79737), [FutureSim v1의 과제와 평가 방법](https://arxiv.org/pdf/2605.15188v1))

## 주제별로 찾는 워크숍 논문 84편

번호는 [워크숍 채택 목록](https://forecasting-workshop.github.io/papers.html)의 순서입니다. 01–05는 구두 발표, 06–15는 스포트라이트, 16–84는 포스터입니다. 분류와 한글 소제목은 제가 붙였습니다. 항목별 요약은 [OpenReview에 공개된 초록](https://openreview.net/group?id=ICML.cc/2026/Workshop/Forecast)을 기준으로 했습니다. 47·60·61번은 두 사이트의 제목이 달라 같은 논문 ID로 확인했습니다.

### 구두 발표 빠른 찾기

- **01** [BLF와 순차적 확률 갱신](https://openreview.net/forum?id=Iw4jKx6hIx)
- **02** [추론 비용 배분](https://openreview.net/forum?id=VF3SHjyHB5)
- **03** [언어 사전학습과 시계열](https://openreview.net/forum?id=WwxELkT48R)
- **04** [동물의 움직임 예측](https://openreview.net/forum?id=UuKdJjQcfM)
- **05** [FutureSim과 시간순 평가](https://openreview.net/forum?id=s0F0l0Jl7e)

### 사람이 결정할 때 빠지기 쉬운 정보

- **20** [같은 70%에도 의견이 갈린다](https://openreview.net/forum?id=CJd8EW3Oqj) — 사람들이 매긴 확률과 실제 결과로 보정기를 훈련합니다. 모델의 숫자 하나를 사건 확률에 대한 베타분포로 바꿔 판단의 퍼짐까지 담습니다.

- **25** [화면에 남은 정보로 결정할 수 있을까](https://openreview.net/forum?id=Vu3NvCY2jo) — 화면에 똑같이 보이는 두 상황에서 내려야 할 행동이 달라지는지 검사합니다. 예측값을 보여 주는 방식 자체를 평가 대상으로 삼습니다.

- **27** [어떤 결과에 확률을 물어야 할까](https://openreview.net/forum?id=l39W17uBcb) — 모든 정보를 알 때와 같은 결정을 내리게 해 주는 가장 단순한 결과 구분을 찾고, 구분을 고른 일과 확률 예측에 함께 점수를 줍니다.

- **18** [나중에 고른 최선 경로의 함정](https://openreview.net/forum?id=sIl7i83c68) — 보행자의 실제 경로를 본 뒤 가장 가까운 후보를 고르는 점수와, 관측이 불완전할 때 미리 택한 행동의 안전성을 같은 계획기로 비교합니다.

- **31** [EvolveCast](https://openreview.net/forum?id=8YeXiIc44s) — 새 정보가 주어진 뒤 사람과 모델이 확률을 얼마나 바꾸는지 봅니다. 실험한 모델은 사람에 비해 기존 판단을 적게 수정했습니다.

- **35** [지정학 질문의 표현 효과](https://openreview.net/forum?id=G3F96WLjgw) — 국가·지수·예측 기간을 고정해도 질문 형식에 따라 전망이 얼마나 달라지는지 외부 검색 없이 비교합니다.

- **45** [사건 발생과 실제 피해 사이](https://openreview.net/forum?id=7E6kblWqAP) — Seed-20 사례에서 발생 가능성, 영향이 전달될 가능성, 전달됐을 때의 실질적 영향을 나눠 묻습니다. 직접 답하거나 검색을 더한 방식보다 두 확률 점수가 개선됐다고 보고합니다.

- **37** [긴 전망 보고서를 채점하는 법](https://openreview.net/forum?id=BscmCO2BMk) — 한 문장으로 정답을 적기 어려운 보고서를 읽은 뒤, 그와 관련된 구체적인 질문을 더 잘 예측하게 되는지 살핍니다.

- **83** [같은 자료를 준 12개 모델](https://openreview.net/forum?id=YnNHhcgORk) — 외부 자료를 주지 않을 때와 같은 시점의 뉴스를 줄 때를 비교합니다. 자료가 도움이 됐어도 실험에 포함된 모델은 예측시장 기준선을 넘지 못했습니다.

- **66** [같은 사건을 다르게 말하면](https://openreview.net/forum?id=ohagh74v0a) — Prophet Arena의 종료된 시장 200개에서 질문과 근거 요약의 표현을 바꿉니다. 네 모델의 확률이 50% 경계를 넘나드는 경우도 있었습니다.

### 예측을 맡기기 전에 점검할 편향과 평가 설계

- **06 · 스포트라이트** [기억이 대충 맞을 때](https://openreview.net/forum?id=hboiVmIX3a) — 비슷한 과거 사건의 세부 사항을 얼마나 정확히 기억하는지와 새 사건의 예측 오차를 연결해 봅니다.

- **11 · 스포트라이트** [ForecastBench-Sim](https://openreview.net/forum?id=gg3ak5iwPb) — 전략 게임 Freeciv의 모의 세계에서 질문을 만들고 시간을 앞으로 돌립니다. 실제 결과를 수개월 기다리지 않고 확률과 인과적 갱신을 평가합니다.

- **21** [실시간 에이전트의 작업 기록](https://openreview.net/forum?id=SXVjN9VLeJ) — Kalshi에서 결과가 나오기 전에 확률을 제출하고, 최종 점수와 함께 여러 단계 중 어디서 값이 달라졌는지 추적합니다.

- **22** [어려운 문제를 고르는 대회](https://openreview.net/forum?id=sla6EBQBNA) — 강한 예측자끼리 실력 차이가 드러나는 질문을 남기는 대항식 대회를 설계하고, 어떤 질문이 선별됐는지 초기 결과를 소개합니다.

- **41** [말한 확률은 믿음일까](https://openreview.net/forum?id=mUDSfYM8jv) — 공개 가중치 모델 8개에 이진 질문 75개와 의미를 반대로 바꾼 짝을 제시합니다. 두 대답이 일관된 믿음을 반영하는지 살핍니다.

- **57** [정보원의 편향](https://openreview.net/forum?id=Vugn5qZWpq) — 출처별로 기사에서 읽어 낸 확률이 시장 가격의 흐름과 얼마나 벌어지는지를 퍼센트포인트로 잽니다. 시장 가격은 비교 기준입니다.

- **60** [OptimismBench](https://openreview.net/forum?id=sgB6Jwgjod) — 같은 사건의 긍정형과 부정형을 짝지어 어느 방향으로 답이 기우는지 봅니다. 기본 모델과 대화용 모델도 대조합니다.

- **61** [결과를 기다리지 않는 일관성 검사](https://openreview.net/forum?id=U27ZfUx7JE) — 일어날 확률과 일어나지 않을 확률의 합이 1인지 등 여러 조건을 적용합니다. 각 답을 계약 가격으로 보면 모순을 수치로 드러낼 수 있습니다.

- **67** [다른 예측을 임시 채점 기준으로](https://openreview.net/forum?id=8ZrpbYgFe6) — 미래의 결과 대신 예측자 사이의 답을 비교해 즉시 점수를 내고, 나중에 실제 결과로 채점한 순위와 대조합니다.

- **82** [HorizonBench](https://openreview.net/forum?id=52YiEhiL35) — 주어진 시점까지의 뉴스만으로 앞으로 주목할 질문을 일찍 발굴할 수 있는지 평가합니다. 누가 질문을 골랐는지도 성능에 영향을 줍니다.

### 에이전트가 근거를 찾고 학습하는 방법

- **08 · 스포트라이트** [뉴스에서 만드는 서술형 문제](https://openreview.net/forum?id=fHxZNsmUxB) — 기사에서 보기를 주지 않는 미래 예측 질문을 만들고 실제 사건에 대한 답을 강화학습에 사용합니다.

- **12 · 스포트라이트** [ForecastCompass](https://openreview.net/forum?id=V4uDGayOmw) — 예측에 쓰인 요인을 기억하고 결과가 나온 뒤 기록을 수정합니다. Prophet Arena와 FutureX에서 이 기억을 다음 문제에 재사용합니다.

- **13 · 스포트라이트** [Future-as-Label](https://openreview.net/forum?id=vIXPxsiCID) — 시간이 지나면 알 수 있는 실제 결과를 학습 신호로 삼습니다. 사람이 일일이 정답을 달지 않고도 확률과 보정 품질을 평가합니다.

- **14 · 스포트라이트** [실제 결과로 강화학습하기](https://openreview.net/forum?id=lbpDR9pj5F) — 실현된 결과에 부여한 확률을 보상으로 써서 gpt-oss-120b를 훈련하고, 따로 떼어 둔 Metaculus 질문에서 비교합니다.

- **23** [역사적 유추를 찾는 검색](https://openreview.net/forum?id=8YwDmls8ys) — CANA는 현재 상황과 닮은 과거 사례를 찾고 대응 관계를 설명에 반영합니다. 적절한 유추를 만드는 능력도 평가합니다.

- **34** [에이전트가 실패할 순간](https://openreview.net/forum?id=d3Qq4weuwz) — 작업 도중 오류를 선택적으로 주입해 실패 사례를 만들고 작은 모델이 미리 위험을 알릴 수 있는지 확인합니다.

- **38** [언제 큰 모델로 넘길까](https://openreview.net/forum?id=QqtvS8ZMhb) — 작은 모델의 토큰 점수 차이를 오답 확률로 보정합니다. 더 정확해질 가능성이 추가 비용을 정당화할 때만 큰 모델을 부릅니다.

- **40** [시점을 의식하는 내부 특징](https://openreview.net/forum?id=ppN6CmoNOk) — 언어 모델 안에서 시간과 관련된 특징을 찾아 강조하면, 질문에 지정한 시점 이후의 정보에 덜 의존하는지 시험합니다.

- **47** [AuditForecast](https://openreview.net/forum?id=TEKsCA3Ml0) — 검색한 자료에서 최종 확률에 이르는 과정을 나중에 검토할 수 있게 구조화하고 정확도와 확률 보정도 비교합니다.

- **51** [AI 발전은 얼마나 예측할 수 있을까](https://openreview.net/forum?id=GGhWR2ohHZ) — 구조와 학습 자료가 다른 모델들이 능력을 비슷한 순서로 얻는지 살펴 다음에 나타날 능력을 추정합니다.

- **52** [중간 계산도 하나의 전망으로](https://openreview.net/forum?id=sn6pO7YmYw) — 반복 계산하는 모델의 각 중간 단계에 학습 신호를 줍니다. 계산을 일찍 끊거나 더 오래 이어 갈 때의 결과를 함께 평가합니다.

- **74** [SciPaths](https://openreview.net/forum?id=9iQtBHHBBx) — 과학적 발견에 앞서 어떤 연구가 필요할지 예측합니다. 논문 각각을 맞히는 수준에서 선행 연구 사이의 의존 관계로 평가 범위를 넓힙니다.

- **78** [시간 순서대로 학습한 선형 판독기](https://openreview.net/forum?id=jGrQOk2Xa0) — 언어 모델의 내부 활성값에서 전망을 읽는 작은 선형 모델을 학습합니다. 시간순으로 자료를 나눠 프롬프트를 바꾸는 방식과 비교합니다.

- **84** [WorldFork](https://openreview.net/forum?id=wT44VGxSzR) — 가정이 달라질 때마다 가능한 미래를 여러 갈래로 전개합니다. 각 가정과 증거, 해소되지 않은 불확실성이 결론을 어떻게 뒷받침하는지 기록합니다.

### 여러 예측을 합치고 시장에서 평가하는 법

- **07 · 스포트라이트** [덜 잃어서 나는 차이](https://openreview.net/forum?id=TSA5kRUKZv) — 실험에서는 LLM과 시장의 적중 수준이 비슷해도 틀렸을 때의 손실이 달라 수익 차이가 났습니다. 예측자 간 동의 정도도 함께 봅니다.

- **09 · 스포트라이트** [WALLA](https://openreview.net/forum?id=V54NQF6qgQ) — 각 참여자가 예측에 거는 몫을 활용해 중앙 조정자 없이 확률을 합칩니다. 더 나은 정보를 제공할 유인과 집계 성능을 같이 분석합니다.

- **10 · 스포트라이트** [Forecast-to-Trade](https://openreview.net/forum?id=pTiRAPtDzK) — 텍스트를 이용한 주식 전망을 포트폴리오 행동으로 옮기는 과정을 계층적 강화학습으로 나누고 거래 비용을 높여 시험합니다.

- **15 · 스포트라이트** [정확하면 이익도 날까](https://openreview.net/forum?id=LYSTj2Cnuu) — 주문이 가격에 미치는 영향이 달라질 때 예측 정확도와 이익을 연결할 수 있는 조건을 이론적으로 따집니다.

- **24** [확률을 서로 양립하게 만들기](https://openreview.net/forum?id=Tqos7VqQhH) — 독립적으로 받은 예측을 함께 성립할 수 있는 범위 안으로 옮깁니다. 과거 Polymarket 자료로 수정 전후의 확률 점수와 손익을 비교합니다.

- **26** [Raven-Agent](https://openreview.net/forum?id=JgekLYbn9w) — 자기 확률을 실제 주문으로 바꾸는 단계를 분리해, 확률 보정이 잘돼도 거래 결과가 달라지는 문제를 다룹니다.

- **30** [여러 모델이 함께 틀리는 정도](https://openreview.net/forum?id=JAYM7AGe50) — 모델 수를 늘렸을 때보다 서로 다른 문제에서 실수하는 모델을 조합했을 때 어떤 이점이 생기는지 분석합니다.

- **39** [자산 간 상관관계의 변화](https://openreview.net/forum?id=PK18JRw1W8) — LLM이 상관행렬을 구조화된 숫자로 바로 출력하게 하고, 가장 최근 상관관계가 유지된다고 보는 단순한 예측과 비교합니다.

- **43** [ForesightFlow](https://openreview.net/forum?id=N0ONKv1KfP) — 뉴스가 공개되기 전에 가격이 움직인 정도를 확률 점수 분해로 측정합니다. 사전 움직임만으로 원인까지 특정할 수는 없습니다.

- **53** [시장의 반응을 배우는 에이전트](https://openreview.net/forum?id=C2gibjVzHs) — 시장의 숨은 상태를 학습한 모형으로 여러 행동의 결과를 미리 전개하고, 불확실성을 감안해 시장을 안정시키는 행동을 고릅니다.

- **55** [그날 알 수 있었던 물가 지표](https://openreview.net/forum?id=mi8QiWomm3) — 나중에 확정된 값이 섞이지 않도록 당시의 소비자물가 추정치를 넣습니다. 과거의 비슷한 국면을 찾는 방법도 비교합니다.

- **56** [MacroBench](https://openreview.net/forum?id=TaOQd4cmKg) — 거시경제 자료의 정체를 가리고 모델이 과거 사건을 알아봤는지도 검사합니다. 익명화만으로 평가 자료가 깨끗해지는지 점검합니다.

- **59** [TradeFM](https://openreview.net/forum?id=ZMEIc25o0a) — 미국 주식 호가장의 개별 주문 사건을 토큰으로 학습하고 시뮬레이터로 거래 흐름을 여러 시간 단위에서 복원합니다.

- **65** [선호 학습과 집단의 획일화](https://openreview.net/forum?id=Qaxb5pqRkj) — 선호에 맞게 훈련한 모델들이 오답까지 공유하면, 여러 참여자의 오류가 독립적이라는 기대가 어떻게 흔들리는지 분석합니다.

- **69** [예측이 시장에 영향을 준다는 설명](https://openreview.net/forum?id=cqnuY2xFQl) — 시장 참여자의 기대가 가격을 다시 움직일 수 있다고 알려 주자 모델과 입력 기간에 따라 예측 변화의 방향이 달랐습니다.

### 시계열에 문맥을 더하고 불확실성을 표현하는 법

- **81** [내일이 월드컵 결승이라면](https://openreview.net/forum?id=QSWVA0PnPi) — 미래 조건을 문장으로 바꿨을 때 무엇이 달라져야 하고 무엇이 유지돼야 하는지 구분합니다. 과거에 관측되지 않은 조건의 영향을 묻는 실험입니다.

- **75** [SERAF](https://openreview.net/forum?id=oLwaBjoj3h) — 숫자의 모양과 의미가 비슷한 과거 사례를 검색해 시계열 예측에 보탭니다. 두 종류의 유사성을 실제 데이터셋 일곱 개에서 시험합니다.

- **70** [시간 정보를 다시 포장하기](https://openreview.net/forum?id=WlHeFUW23D) — 관측 간격이 불규칙한 기록을 개체별 문맥으로 묶고, 표 형식 데이터와 순차 기록 사이를 오가는 공통 입력 방식을 다룹니다.

- **16** [한꺼번에 여러 신뢰 수준 맞추기](https://openreview.net/forum?id=QgCF3VkvCa) — 순차적으로 새 값이 들어올 때 여러 예측 구간이 각각 목표 비율만큼 실제 값을 포함하도록 조정합니다. 구간을 너무 넓히지 않는 것도 중요합니다.

- **48** [불연속 사건과 베이지안 계산](https://openreview.net/forum?id=7u0BQ2Lpv7) — 변화 시점을 아는 경우 점프의 불확실성을 해석적으로 계산해, 가능한 경로를 뽑았을 때 일부 표본에만 가중치가 쏠리는 문제를 줄입니다.

- **50** [HMTMO-GP](https://openreview.net/forum?id=qvaYT6ZNOd) — 서로 연관된 과제와 여러 출력 변수가 어느 수준에서 정보를 공유할지 계층형 가우시안 과정으로 정합니다.

- **54** [숨은 공간에서 경로 만들기](https://openreview.net/forum?id=oBvLAlzGq3) — 확률적으로 두 상태를 잇는 과정을 잠재 공간에 두고, 가능한 미래가 여러 갈래이면서 시간적으로 서로 의존하는 상황을 모델링합니다.

- **76** [합계의 예측 구간](https://openreview.net/forum?id=Pn1mlWbDEf) — 개별 시계열을 합쳤을 때의 오차를 모의실험하고, 여러 시점에 걸친 합계의 예측 구간을 관측 오차로 교정합니다.

- **44** [FC-TPP](https://openreview.net/forum?id=23WjbgikEQ) — 하나의 사건이 다음 조건을 충족시키는 추론을 연쇄적으로 적용해 숨은 상태를 갱신합니다. 발생 시각과 사건을 예측하면서 규칙을 얼마나 지키는지 봅니다.

- **46** [사건 기호를 설명문으로](https://openreview.net/forum?id=idEEtE5Jhv) — 사건 종류를 표시하는 기호에 언어 정보를 더해 언제, 어디서, 어떤 사건이 일어날지 함께 예측합니다.

### 시계열 모델의 설계와 계산 비용

- **28** [DELPHYNE](https://openreview.net/forum?id=DPrS5jDoR3) — 일반 시계열과 금융 자료로 함께 학습할 때 다른 분야에서 배운 것이 오히려 성능을 해치는 조건과 모델 구조를 살핍니다.

- **33** [DuoMamba](https://openreview.net/forum?id=9payEItr83) — 추세와 나머지 성분으로 미리 나누지 않고 Mamba-2 구조를 씁니다. 분해 전처리의 효과가 모델 구조에 따라 달라지는지 봅니다.

- **58** [합성 자료의 배합](https://openreview.net/forum?id=aO9AcXA6Se) — 어떤 생성기가 유리한지가 예측기 구조에 따라 바뀝니다. 한 생성기를 고르는 방법과 여러 생성기의 자료를 섞는 방법을 비교합니다.

- **64** [숫자를 토큰으로 만들기 전](https://openreview.net/forum?id=aqoyILOwDn) — 입력을 다항식으로 변환해 구조적 단서를 제공합니다. 모델 크기를 늘리지 않고 새 시계열에 바로 적용하는 조건을 시험합니다.

- **68** [양자화에 민감한 지점](https://openreview.net/forum?id=0EXEP7wrLS) — 숫자 정밀도를 낮춘 뒤 한 번의 출력 차이보다 여러 단계에 걸쳐 궤적이 얼마나 변하는지 측정합니다.

- **73** [SC-JEPA](https://openreview.net/forum?id=SNjhsnUvhH) — 서로 다른 시간 범위에서 이상 징후의 전조를 포착하도록 잠재 표현을 학습하고 다섯 벤치마크에서 조기 경보 성능을 봅니다.

- **77** [StretchTime](https://openreview.net/forum?id=wFBzV0hWw1) — 관측 번호가 일정하게 증가해도 현상이 변하는 속도는 다릅니다. 시간의 흐름에 맞춰 주의 기제를 조절하는 구조를 시험합니다.

- **79** [TimeRouter](https://openreview.net/forum?id=zwDRjyd0md) — 여러 시계열 기반 모델을 준비해 두고 입력에 따라 어떤 모델의 출력을 얼마나 반영할지 가벼운 모듈로 정합니다.

- **80** [VSTF](https://openreview.net/forum?id=yhzJD1zUxi) — 시계열을 시간과 주파수 관점에서 보고 영상·순차 모델의 표현을 결합합니다. 장기 예측에 더해 결측 복원과 이상 탐지로도 평가합니다.

### 물리 실험과 도시·의료 현장에서 달라지는 조건

- **17** [지역별 기온의 단기 변화](https://openreview.net/forum?id=WH72pFAjgI) — 적은 자료와 연산으로 가까운 시점의 기온 분포를 예측하도록 U-Net 기반 합성곱 모델을 훈련합니다.

- **29** [열 수요 시나리오](https://openreview.net/forum?id=pn2Dn315u1) — 먼저 서로 다른 수요 경로 후보를 찾고 흐름 정합으로 경로를 다듬습니다. 후보마다 확률을 매겨 난방 수요의 불확실성을 전달합니다.

- **32** [평균 오차가 가리는 교통 상황](https://openreview.net/forum?id=CmagUOHWQC) — 차량 속도 자료를 교통 상태에 따라 나눠 봅니다. 평균 성능이 양호해도 특정 상태에서 예측 구간이 실제 속도를 얼마나 자주 놓치는지 확인합니다.

- **49** [정체가 전파되는 모양](https://openreview.net/forum?id=KA5RdNascV) — 확산 모델로 교통 흐름을 생성할 때 정체의 경계가 도로 위에서 이어지고 움직이는 모양을 보존하려 합니다.

- **63** [차량과 정체가 움직이는 방향](https://openreview.net/forum?id=8ryqliR6m3) — 교통 이론에서 얻은 방향을 그래프의 정보 전달에 반영합니다. 차량은 앞으로 가도 정체가 뒤로 퍼지는 상황을 떠올리면 됩니다.

- **36** [여러 기관의 도시 물 관리](https://openreview.net/forum?id=jm8DOafA7D) — 기관마다 자료를 보관하고 센서 관측이 누락되는 조건에서 연합학습을 적용합니다. 예측의 불확실성까지 함께 전달하는 구조를 다룹니다.

- **42** [Foresight-Phys](https://openreview.net/forum?id=GhUK6VGW67) — 실제로 수행한 물리 실험의 결과를 AI가 미리 예측할 수 있는지 평가하는 문제 모음입니다.

- **71** [RIFT](https://openreview.net/forum?id=nb9fVwdBVI) — 변수들이 서로 영향을 주는 물리 방정식에서 LLM과 물리 해석기를 비교합니다. 짧은 기간의 성능 우위가 긴 기간에도 유지되는지 살핍니다.

- **19** [AgentRx](https://openreview.net/forum?id=wtI0bIBaAc) — 여러 형태의 임상 자료를 한 에이전트에 주거나 여러 에이전트가 나눠 보게 합니다. 해당 벤치마크에서는 단일 에이전트의 정확도와 보정이 더 좋았습니다.

- **62** [주간 인플루엔자 유사 증상 자료](https://openreview.net/forum?id=DSXfEnYCbK) — 모델 크기를 키우는 접근과 주기성을 구조에 넣는 접근을 비교합니다. 이 자료에서 후자가 유리했지만 가장 긴 예측 구간은 여전히 어려웠습니다.

- **72** [수술 후 경과 예측](https://openreview.net/forum?id=8G9ljUNQo7) — CT와 병리 슬라이드에서 얻은 고정 표현이 기존 임상 정보에 어떤 추가 단서를 주는지 평가합니다. 이 실험만으로 진료 효과를 판단할 수는 없습니다.

## 예측을 부탁할 때 제가 바꿀 한 문장

처음의 행사로 돌아가 보겠습니다. 이제 저는 “토요일에 비 올까요?” 대신 이렇게 물어볼 것 같습니다.

> 금요일 오후 3시에 실내 대관 여부를 확정해야 합니다. 그때까지 나온 예보로 토요일 낮 2시부터 4시 사이 공연장에 비가 10분 이상 올 확률을 알려 주세요. 어제와 달라졌다면 어떤 관측 때문에 바뀌었나요?

이렇게 물으면 나중에 비가 왔는지, 그날 어디까지 알고 있었는지, 대관 결정을 왜 그렇게 내렸는지 따로 확인할 수 있습니다. 그중 두 가지는 토요일이 오기 전에도 점검할 수 있습니다.
