---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.06.03) AI 악용 사례를 위협 분류 체계로 정리하는 이유"
description: "앤스로픽이 조사한 악용 계정의 관측 통계를 방어 계획에 활용할 때 표본의 범위를 설명합니다."
date: "2026-06-03"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/attack-navigator"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-2a04a7e7-4c8c-4263-80be-2170c59ee84e"
    resource: "https://www.anthropic.com/research/attack-navigator"
    title: "Mapping AI-enabled cyber threats: Insights from the LLM ATT&CK Navigator"
    last_modified: "2026-10-23T20:56:16Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-navigator/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-attack-navigator/"
---

앤스로픽이 차단한 계정 가운데 위험 등급이 중간 이상인 비율이 33.5%에서 56.1%로 올랐습니다. 그렇다면 이 등급에 해당하는 계정은 몇 개나 늘었을까요? 보고서의 마지막 그래프에서 막대 위에 적힌 숫자를 더해 보면 오히려 177개에서 170개로 일곱 개 줄었습니다. 두 결과가 동시에 성립하는 이유를 알아보려면 먼저 앤스로픽이 어떤 계정을 어떻게 분류했는지 살펴봐야 합니다. (출처: [앤스로픽 연구 보고서](https://www.anthropic.com/research/attack-navigator))

## 이미 조사한 계정에서 공통 패턴을 봤습니다

앤스로픽은 2025년 3월부터 2026년 3월까지 사이버 관련 이용 정책을 위반해 차단한 계정 중 활동을 분류할 기록이 충분한 832개를 분석했습니다. 자동 탐지 시스템과 위협 정보팀의 조사를 통해 찾아낸 계정들입니다. 연구진은 계정별 조사 내용을 요약하고 식별 정보를 제거했습니다. (출처: [분석 대상과 자료 처리](https://www.anthropic.com/research/attack-navigator#about-the-dataset))

조사자 한 명이 “한 달 사이에 같은 행동을 세 차례 관찰했다”고 기록했고, 다른 조사자는 별개의 계정에서 그 행동을 두 번 봤다고 합시다. 관찰 기록은 다섯 건, 계정은 두 개입니다. 두 조사자가 같은 기법을 가리켰다면 기법은 한 종류입니다. 이렇게 문장이 서로 달라도 같은 기준으로 집계할 수 있도록 연구진은 MITRE ATT&CK 18판을 썼습니다. 전술은 무엇을 하려 했는지, 기법은 어떤 방식으로 행동했는지를 나타냅니다. (출처: [조사 기록의 분류 방법](https://www.anthropic.com/research/attack-navigator#about-the-dataset))

![분석 계정 832개에서 행동 13,873건을 관찰해 기법 482종과 전술 14개로 구분한 집계표](/img/reviews/2026/anthropic-research-navigator/units.png)

계정 수, 행동 관찰 건수, 기법과 전술의 종류를 구분해 그렸습니다. (출처: [데이터셋 집계](https://www.anthropic.com/research/attack-navigator#about-the-dataset))
{: .caption}

LLM ATT&CK Navigator는 조사 기록을 이 분류표에 옮겨 보여 줍니다. 방어팀은 여러 계정에 공통으로 나타나는 행동을 찾을 수 있습니다. 여기서 한 걸음 더 나아가, 드물게 관찰됐지만 피해가 클 수 있는 사례를 먼저 검토하려면 어떤 정보가 필요할까요? (출처: [Navigator와 위험 평가](https://www.anthropic.com/research/attack-navigator#the-llm-attck-navigator-and-aries-risk-score))

## 한 항목이 0점이어도 다른 두 항목을 남기는 이유

연구진은 AI가 위험한 행동에 얼마나 기여할 수 있는지 평가하기 위해 ARiES(AI Risk Enablement Score)를 만들었습니다. Threat는 의도와 기술 수준 등 행위자에 관한 정보입니다. Vulnerability는 이 평가에서 모델이 요청을 얼마나 도울 수 있는지, 어떤 환경에서 쓰였는지를 가리킵니다. 소프트웨어 결함의 심각도와는 의미가 다릅니다. Impact에는 이미 확인한 영향과 앞으로 생길 수 있는 결과를 함께 반영합니다. (출처: [ARiES의 세 항목](https://www.anthropic.com/research/attack-navigator#the-llm-attck-navigator-and-aries-risk-score))

![행위자 정보와 모델의 기여 가능성에 각각 35점, 영향에 30점을 배정한 ARiES 구성](/img/reviews/2026/anthropic-research-navigator/score.png)

세 항목의 점수를 더해 최대 100점으로 평가합니다. (출처: [항목별 배점과 위험 등급](https://www.anthropic.com/research/attack-navigator#the-llm-attck-navigator-and-aries-risk-score))
{: .caption}

계산 방식을 보려고 가상의 점수를 넣어 봅시다. 앞 두 항목이 20점과 15점이고 마지막 항목이 0점이면 세 값을 곱한 결과는 0입니다. 더하면 35점입니다. 연구진은 한 항목에 관한 정보가 불분명해도 나머지 단서를 검토 순서에 반영하려고 덧셈을 택했습니다. 35점이라는 결과를 사고가 일어날 확률 35%로 읽을 근거는 없습니다. (출처: [연구진이 덧셈을 택한 이유](https://www.anthropic.com/research/attack-navigator#the-llm-attck-navigator-and-aries-risk-score))

기법을 얼마나 다양하게 썼는지만 세어도 비슷한 순서를 얻을 수 있을까요? 이 자료에서 기법의 가짓수와 위험 점수 사이의 상관계수는 0.27이었습니다. 두 값이 함께 커지는 경향은 약했습니다. 기법의 종류를 많이 관찰했다는 이유만으로 개별 계정의 위험 등급을 짐작하기는 어렵습니다. (출처: [기법의 다양성과 위험 점수 비교](https://www.anthropic.com/research/attack-navigator#high-risk-actors-and-their-tactics))

## 중간 위험 이상은 일곱 개 줄었는데 비중은 왜 올랐을까

원문 마지막 그림의 두 그래프는 세로축 눈금이 다릅니다. 막대 높이를 바로 비교하는 대신 각 막대에 적힌 수를 옮겼습니다. 기간은 그래프 위의 월 표기를 따랐습니다. 세로축에는 조직 수라고 쓰여 있지만 본문과 그래프 상단의 표본 수는 계정 단위입니다. 아래 계산에서도 계정을 기준으로 삼았고, 실제 조직 수나 사람 수는 추정하지 않았습니다. (출처: [기간별 위험 등급 분포](https://www.anthropic.com/research/attack-navigator#live-exploitation-actors-on-the-rise))

![첫 기간과 다음 기간의 계정 수는 낮음 352개와 133개, 중간 173개와 167개, 높음 2개와 2개, 심각 2개와 1개](/img/reviews/2026/anthropic-research-navigator/table.png)

두 기간의 막대 위에 표시된 수를 같은 표에 옮겼습니다. (출처: [원문 그림 Risk category distribution](https://www.anthropic.com/research/attack-navigator#live-exploitation-actors-on-the-rise))
{: .caption}

첫 기간에는 중간 173개, 높음 2개, 심각 2개를 합쳐 177개입니다. 전체 529개로 나누면 33.5%입니다. 다음 기간에는 같은 세 등급을 합쳐 170개이고, 전체 303개로 나누면 56.1%입니다. 두 비율의 차이는 약 22.6%포인트이고, 뒤의 비율은 앞의 약 1.7배입니다. (출처: [두 기간의 위험 등급별 계정 수와 비중](https://www.anthropic.com/research/attack-navigator#live-exploitation-actors-on-the-rise))

전체 표본 수 차이 226개 가운데 219개가 낮은 등급에서 나옵니다. 분모인 전체 계정 수가 분자인 중간 위험 이상 계정 수보다 훨씬 큰 비율로 줄어든 겁니다. 이 계산은 비중이 오른 이유를 산술적으로 설명합니다. 낮은 등급의 계정이 왜 덜 잡혔는지, 같은 계정의 등급이 바뀌었는지는 분포만 보고 알 수 없습니다. (출처: [위험 등급별 분포 비교](https://www.anthropic.com/research/attack-navigator#live-exploitation-actors-on-the-rise))

## 표본으로 알 수 있는 것

회사 보안팀에서 이 결과를 참고한다면 내부 보고서에도 관찰 기간과 서비스, 조사 대상을 고르는 기준, 집계 단위를 먼저 적겠습니다. 예를 들어 분기 중간에 기록을 수집하는 서비스가 늘었다면 그 시점을 표시하고, 두 기간 모두 기록이 있는 서비스만 따로 비교해 볼 수 있습니다. 그래야 조사 범위의 변화를 실제 행동의 변화와 구별하기 쉽습니다.

이번 연구에서 비교할 수 있는 범위는 앤스로픽이 조사한 차단 계정 두 집단입니다. 이 안에서 중간 위험 이상인 계정의 비중은 올랐고 그 수는 소폭 줄었습니다. 전체 클로드 이용자 중 악용 계정의 비율이나 인터넷 전체의 사고 발생률을 계산하는 데 필요한 분모는 이 조사에 없습니다. (출처: [연구 대상의 선정 범위](https://www.anthropic.com/research/attack-navigator#about-the-dataset))
