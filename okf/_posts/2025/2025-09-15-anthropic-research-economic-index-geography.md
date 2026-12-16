---
type: "Blog Post"
title: "[Anthropic][Economics] (25.09.15) 한국의 클로드 사용량, 3.7%와 3.73은 어떻게 다를까?"
description: "앤트로픽의 2025년 9월 경제 지수에서 한국의 클로드 대화 비중 3.7%와 생산가능인구를 반영한 사용 지수 3.73이 각각 무엇을 뜻하는지 살펴본다."
date: "2025-09-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/economic-index-geography"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T06:44:15+09:00"
sources:
  - id: "article-93dd16b5-fb57-44a1-9720-b41cdf5a9a2e"
    resource: "https://www.anthropic.com/research/economic-index-geography"
    title: "Anthropic Economic Index: Tracking AI’s role in the US and global economy"
    last_modified: "2026-10-23T20:56:25Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-geography/cover.jpg"
---

앤트로픽이 2025년 9월에 공개한 경제 지수에서 한국을 찾아보면 첫 번째 그래프에는 **3.7%**, 그다음 그래프에는 **3.73**이라고 적혀 있다. 얼핏 보면 소수점 아래 한 자리를 더 보여 준 것 같다. 그런데 미국을 보면 첫 그래프에서는 21.6%였던 숫자가 다음 그래프에선 3.62로 바뀐다. 한국과 미국의 순서도 뒤집힌다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/economic-index-geography) · [국가별 그래프 두 개](https://www.anthropic.com/research/economic-index-geography#across-countries))

## 한국에서 나온 대화가 얼마나 될까?

첫 그래프는 전 세계에서 관측한 클로드 대화 중 각 나라가 차지하는 비중을 보여 준다. 미국이 21.6%, 인도가 7.2%다. 그다음은 브라질, 일본, 한국 순인데, 그래프에 표시된 숫자는 셋 다 3.7%다. 이 숫자만 보고 세 나라의 대화 건수가 정확히 같다고 할 수는 없다. (출처: [나라별 클로드 사용량 비중](https://www.anthropic.com/research/economic-index-geography#across-countries))

![전체 대화에서 미국이 21.6%, 인도가 7.2%, 브라질과 일본, 한국이 각각 3.7%를 차지했다]({{site.baseurl}}/img/reviews/2025/anthropic-research-geography/share.png)

원문에서 사용량 상위 30개국 중 앞의 다섯 나라를 골랐다. (출처: [국가별 사용 비중 그래프](https://www.anthropic.com/research/economic-index-geography#across-countries))
{: .caption}

그럼 한국에서 클로드를 쓰는 사람이 몇 명이라는 얘기일까? 같은 날 공개된 상세 보고서의 2장 각주를 보면 무엇을 한 건으로 셌는지 나온다. 앤트로픽은 2025년 8월 4일부터 11일까지 Claude.ai 무료 및 프로 요금제에서 오간 **대화 100만 건**을 무작위로 뽑았다. 정책 위반 가능성이 있다고 표시된 대화는 표본에서 제외했다. 지역은 각 대화의 접속 IP로 구분했고, VPN이나 호스팅 서비스 등에서 들어온 대화는 지역 분석에서 뺐다. (출처: [상세 보고서 2장 각주 2](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#chapter-2-claude-usage-across-the-united-states-and-the-globe))

한 사람이 열 번 대화를 시작해도 열 건이고, 열 사람이 한 번씩 대화해도 열 건이다. 두 경우 모두 대화 수는 같은데 이용자 수는 열 배 차이가 난다. 그래서 3.7%를 한국인의 클로드 이용률로 읽거나 전 세계 클로드 사용자 중 한국인의 비율로 읽으면 곤란하다.

## 3.73에는 왜 퍼센트 기호가 없을까?

두 번째 그래프는 국가마다 인구가 다르다는 점을 감안한다. 우선 전 세계 15~64세 인구 중에서 한국의 같은 연령대 인구가 차지하는 비중을 구한다. 그리고 앞에서 본 한국의 대화 비중을 이 값으로 나눈다. 앤트로픽은 이 지수를 **AUI(Anthropic AI Usage Index)**라고 부른다. (출처: [AUI 계산 방법과 연령 기준](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#per-capita-usage-of-claude-is-concentrated-in-technologically-advanced-countries))

![AUI는 세계 클로드 대화 중 해당 국가의 비중을 세계 15~64세 인구 중 해당 국가의 비중으로 나눈 값이다]({{site.baseurl}}/img/reviews/2025/anthropic-research-geography/formula.png)

두 비중이 같으면 지수는 1이다. (출처: [상세 보고서 2장의 AUI 정의](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#per-capita-usage-of-claude-is-concentrated-in-technologically-advanced-countries))
{: .caption}

가상의 두 나라가 클로드 대화에서 똑같이 4%씩 차지한다고 해 보자. 세계 생산가능인구 중 A국의 비중은 2%, B국의 비중은 8%다.

| 나라 | 대화 비중 | 생산가능인구 비중 | AUI |
| --- | --- | --- | --- |
| A국 | 4% | 2% | 2 |
| B국 | 4% | 8% | 0.5 |

A국의 대화 비중은 인구 비중으로 예상한 값의 두 배다. B국은 예상치의 절반이다. 이때 15~64세는 두 나라의 인구 규모를 비교하는 기준이다. 대화에 참여한 사람들의 나이를 조사해서 이 연령대의 대화만 골랐다는 뜻은 아니다. (출처: [인구 보정 기준](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#per-capita-usage-of-claude-is-concentrated-in-technologically-advanced-countries) · [대화 표집 방식](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#chapter-2-claude-usage-across-the-united-states-and-the-globe))

실제 그래프에서는 이스라엘이 7.00으로 가장 높고 싱가포르, 호주, 뉴질랜드가 그 뒤를 잇는다. 한국이 3.73으로 다섯 번째, 미국이 3.62로 여섯 번째다. 표본이 너무 적으면 추정치가 불안정해서 이 그래프에는 관측치가 200건 이상인 나라만 넣었다. (출처: [국가별 AUI](https://www.anthropic.com/research/economic-index-geography#across-countries) · [상세 보고서 그림 2.2의 표본 조건](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#per-capita-usage-of-claude-is-concentrated-in-technologically-advanced-countries))

![AUI는 이스라엘 7.00, 싱가포르 4.57, 호주 4.10, 뉴질랜드 4.05, 한국 3.73, 미국 3.62 순이다]({{site.baseurl}}/img/reviews/2025/anthropic-research-geography/rank.png)

상위 20개국 중 여섯 나라를 옮겼다. 점선은 인구 비중과 대화 비중이 같은 지점이다. (출처: [국가별 AUI 그래프](https://www.anthropic.com/research/economic-index-geography#across-countries))
{: .caption}

한국의 대화 비중이 한국의 생산가능인구 비중의 **3.73배**라는 얘기다. 한국이 미국보다 클로드를 3.73배 많이 썼다는 뜻으로 읽으면 비교 대상이 달라진다. 미국에도 미국의 인구 비중으로 나눈 지수가 따로 있기 때문이다.

## 같은 나라 안에서도 쓰는 일이 다르다

국가별 지수를 비교해 보니 생산가능인구 1인당 GDP가 1% 높은 나라에서 AUI가 약 0.7% 높은 경향이 있었다. 원문 산점도는 두 축 모두 로그를 취했다. 서로 다른 나라를 한 시점에 비교한 결과로, 내년에 한국의 소득이 오르면 클로드 사용량이 얼마나 늘지 예측하기는 어렵다. (출처: [소득과 AUI 산점도](https://www.anthropic.com/research/economic-index-geography#across-countries))

미국 안에서는 워싱턴 D.C.의 지수가 3.82로 가장 높았다. 여기서 기준은 미국 전체의 대화와 생산가능인구다. 워싱턴 D.C.에서는 문서 편집과 정보 검색이, 캘리포니아에서는 코딩이, 뉴욕주에서는 금융 관련 요청이 다른 지역에 비해 두드러졌다. 하와이는 인구 대비 사용량이 낮은 편이었지만 관광 관련 요청이 차지하는 비중은 미국의 나머지 지역의 두 배였다. (출처: [미국 내 지역별 차이](https://www.anthropic.com/research/economic-index-geography#patterns-within-the-united-states) · [상세 보고서의 미국 내 비교](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#claude-diffusion-across-the-united-states))

## 많이 쓰는 나라일수록 일을 더 자주 맡겼을까?

첫 조사와 이번 조사를 비교하면 사용자가 최소한으로 개입하고 클로드에 바로 일을 시킨 직접 지시형 대화의 비중은 27%에서 39%로 올랐다. 그런데 이번 조사에서 나라별로 비교하면 인구 대비 클로드 사용량이 높은 나라에서 오히려 사용자와 클로드가 함께 작업하는 방식이 더 흔한 경향을 보였다. (출처: [상호작용 유형과 국가별 차이](https://www.anthropic.com/research/economic-index-geography#patterns-of-interaction) · [조사 시기](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#chapter-1-claudeai-usage-over-time))

어느 쪽이 맞느냐고 묻기 전에 두 가지를 확인해야 한다. 앞에서는 시간에 따라 전체 대화가 어떻게 바뀌었는지 봤고, 뒤에서는 같은 시점에 나라별로 어떤 차이가 있었는지 봤다. 또 국가별 비교에 쓰인 자동화 범주에는 직접 지시 외에도 실행 결과를 다시 클로드에 전달하는 피드백 루프가 들어간다. 이 결과만으로 처음 클로드를 쓰던 사람이 시간이 흐르면서 일하는 방식을 어떻게 바꿨는지는 알기 어렵다. (출처: [직접 지시와 피드백 루프의 분류](https://www.anthropic.com/research/economic-index-geography#patterns-of-interaction))

한국 옆의 두 숫자를 다시 보면, 전 세계 클로드 대화에서 한국이 차지한 몫은 3.7%이고 인구 비중을 반영한 지수는 3.73이다. 정작 “한국에서 몇 명이나 클로드를 쓸까?”가 궁금하다면 같은 사람이 여러 번 쓴 대화를 구분할 수 있는 이용자 통계가 더 필요하다.
