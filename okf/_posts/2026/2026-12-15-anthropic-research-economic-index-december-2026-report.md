---
type: "Blog Post"
title: "[Anthropic][Economics] (26.12.15) AI를 많이 쓰는 산업의 생산성은?"
description: "미국 63개 산업의 시간당 실질 부가가치와 클로드 이용자 설문을 비교해 산업별 생산성 격차에서 AI의 기여분을 추정하기 어려운 이유를 살펴본다."
date: "2026-12-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/economic-index-december-2026-report"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T18:21:32+09:00"
sources:
  - id: "b6c41d0e-7f25-4a83-9d1b-3e58a2c70f41"
    resource: "https://www.anthropic.com/research/economic-index-december-2026-report"
    title: "Anthropic Economic Index report: Undercurrents"
    last_modified: "2026-12-15T10:00:13.187Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-currents/cover.jpg"
---

은행과 운송 회사에서 일하는 사람들이 작년보다 한 시간에 더 많은 일을 해냈다고 하자. 은행 쪽 증가율이 더 높고 AI도 더 많이 쓴다면, 그 차이를 AI 덕분이라고 봐도 될까?

한 가지 기록이 더 필요하다. **은행의 생산성은 그전에도 더 빨리 오르고 있었을까?** 실제로 미국의 금융과 기술 산업에서는 챗GPT가 나오기 한참 전부터 생산성이 상대적으로 빨리 늘었다. Anthropic의 경제 보고서 《Undercurrents》는 이 차이가 최근 들어 얼마나 더 벌어졌는지를 살폈다. (출처: [노동생산성 분석과 그림 1](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity))

## 산업마다 AI를 얼마나 쓰는지 어떻게 잴까?

연구진은 미국 63개 산업의 실질 부가가치를 총노동시간으로 나눠 2026년 2분기까지 분기별 노동생산성을 구했다. 물가 변동을 걷어 내고 일한 시간 한 시간당 얼마의 가치를 더했는지 보는 지표다. (출처: [그림 1의 자료와 계산 방법](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity))

AI를 쓰는 정도는 간접적으로 추정했다. 클로드 대화에서 관찰한 업무로 직업별 AI 노출도를 구하고, 그 산업에서 각 직업의 고용 규모와 임금에 따라 가중치를 줬다. 같은 개발자라도 산업 전체에서 개발자가 차지하는 몫에 따라 산업 평균에 미치는 영향이 달라진다. 어떤 은행이 실제로 AI 이용권을 몇 개 샀는지는 이 방법으로 알 수 없다. (출처: [직업별 관측 노출도를 산업별로 합산하는 방법](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity))

## 이전 추세대로라면 5%p, 실제로는 13%p

그림 1의 위쪽 패널에서 산업을 AI 노출도가 평균보다 높은 쪽과 낮은 쪽으로 나눠 보자. 챗GPT 출시 직전과 비교해 시간당 생산성이 높은 노출도 그룹에서는 20% 넘게, 낮은 그룹에서는 약 3% 올랐다. 그런데 두 선은 이미 2012년부터 조금씩 벌어지고 있었다. (출처: [그림 1 상단의 두 그룹 비교](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity))

![2025년부터 2026년 2분기까지 생산성 증가율 격차는 이전 추세로 예상한 5%p보다 큰 13%p였다]({{site.baseurl}}/img/reviews/2026/anthropic-research-currents/growth.png)

두 그룹의 격차가 1년 반 동안 얼마나 더 벌어졌는지 비교했다. (출처: [그림 1 하단과 본문 수치로 작성](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity))
{: .caption}

2020~2024년의 추세가 이어졌다면 2025년 초부터 2026년 2분기까지 두 그룹의 격차는 5%포인트 더 벌어졌을 것이다. 실제로는 13%포인트 벌어졌다. 두 값을 빼면 8%포인트다. 여기에는 AI와 무관하게 한쪽 산업의 성장세가 바뀐 영향도 들어갈 수 있다. (출처: [추세선과 실제 격차 비교](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity))

## 산업 하나를 점 하나로 바꿔 보면

원문 그림 2의 가로축은 산업별 AI 노출도다. 세로축은 2025년 이후의 연간 생산성 증가율에서 그 산업의 2020~2024년 증가율을 뺀 값이다. 가령 매년 2%씩 성장하다가 5%씩 성장하는 산업이라면 세로축의 3%포인트 지점에 찍힌다. (출처: [그림 2의 축과 비교 기간](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity))

점들을 가장 잘 설명하는 직선은 오른쪽으로 갈수록 올라간다. 노출도가 10%포인트 높은 산업에서 연간 증가율이 예전보다 빨라진 폭은 평균 2.4%포인트 더 컸다. 이 기울기의 95% 신뢰구간은 1.2~3.5%포인트다. 연구진은 관측 결과를 일부 참고해 2025년을 시작점으로 골랐고, 시작점을 앞당기면 변화 폭이 작아진다고 밝혔다. (출처: [그림 2의 회귀분석과 시작 시점](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity) · [부록 A](https://www.anthropic.com/research/economic-index-december-2026-report#appendix))

| 미국 전체에 대한 추정 방법 | AI가 연간 노동생산성 증가율에 기여한 폭 |
| --- | --- |
| 산업별 직선 관계를 미국 전체에 적용 | 4.4%포인트 |
| 근로자가 보고한 시간 절약을 환산 | 약 0.4%포인트 |
| 연구진이 여러 근거를 종합해 제시한 범위 | 0.3~1.0%포인트 |

앞의 두 추정치는 열 배 넘게 차이 난다. 전기 장비나 컴퓨터 제조업은 직원의 AI 노출도가 그리 높지 않아도 생산성이 빠르게 늘었다. AI에 필요한 장비 주문이 늘어나는 경로는 직원의 클로드 사용 기록으로 포착하기 어렵다. 연구진이 제시한 마지막 범위는 여러 자료를 종합한 판단이다. 위에서 계산한 회귀계수의 신뢰구간과는 의미가 다르다. (출처: [산업별 사례와 미국 전체 기여도 추정](https://www.anthropic.com/research/economic-index-december-2026-report#labor-productivity))

## 내 일이 빨라졌다는 응답은 어떨까?

클로드 개인 구독자 중 2026년 4월과 10월 설문에 모두 응한 취업자 약 650명에게서도 차이가 보였다. AI 덕분에 업무 생산성이 많이 또는 대단히 많이 올랐다고 답한 비율을 직업별 노출도에 따라 비교했다. (출처: [설문 표본과 그림 3](https://www.anthropic.com/research/economic-index-december-2026-report#evidence-from-survey-respondents))

![생산성이 크게 올랐다는 응답은 노출도가 높은 직업에서 73%에서 84%로, 낮은 직업에서 61%에서 67%로 늘었다]({{site.baseurl}}/img/reviews/2026/anthropic-research-currents/survey.png)

4월에 답한 직업을 기준으로 나눈 두 그룹의 가중 응답률이다. (출처: [그림 3의 점 추정치로 작성](https://www.anthropic.com/research/economic-index-december-2026-report#evidence-from-survey-respondents))
{: .caption}

높은 쪽은 11%포인트, 낮은 쪽은 6%포인트 올랐다. 표본이 작아서 실제 상승 폭이 두 그룹에서 같을 가능성도 남아 있다. 84%는 그렇게 답한 사람의 비율이다. 한 시간에 만들어 낸 가치가 84% 늘었다고 읽으면 곤란하다. (출처: [설문 응답의 해석과 불확실성](https://www.anthropic.com/research/economic-index-december-2026-report#evidence-from-survey-respondents))

그렇다면 일하는 사람의 몫은 어떻게 달라졌을까? 직업별 실업률과 실질 시급을 비교한 그림 6과 7에서는 생산성에서 보였던 최근의 뚜렷한 격차 확대가 보이지 않는다. 처음의 은행과 운송 회사 예시로 돌아가면, 한 시간에 만들어 낸 가치와 그 한 시간에 받은 급여를 각각 추적해야 하는 이유다. (출처: [실업률과 실질 시급](https://www.anthropic.com/research/economic-index-december-2026-report#unemployment-and-pay) · [Anthropic Research 원문](https://www.anthropic.com/research/economic-index-december-2026-report))
