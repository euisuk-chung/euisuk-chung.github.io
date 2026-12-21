---
type: "Blog Post"
title: "[Anthropic][Economics] (26.11.05) 과학자들은 Claude를 연구의 어느 단계에 쓰나"
description: "Claude와 Claude Code 연구 세션 20만 7천 건에서 나타난 활용 유형과 연구 가속 시나리오를 구분해 살펴봅니다."
date: "2026-11-05"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/how-researchers-use-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "526aec2e-52b2-4d23-875b-29827ae37752"
    resource: "https://www.anthropic.com/research/how-researchers-use-claude"
    title: "AI for scientific discovery: How researchers use Claude"
    last_modified: "2026-12-18T20:06:18.361Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-scientists/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-how-researchers-use-claude/"
---

과학자들에게 중요한 연구 결과를 얻는 데 가장 큰 몫을 하는 일이 무엇이냐고 물었더니 **아이디어를 내고 가설을 세우는 일**이 첫손에 꼽혔다. 그런데 Claude를 쓴 기록에서 가장 많이 보인 일은 **데이터 분석**이었다. 두 답 사이에 얼마나 차이가 있는지 보려면 연구자가 점수를 매긴 대상과 앤스로픽이 센 대상을 먼저 구분해야 한다. (출처: [앤스로픽 연구 글](https://www.anthropic.com/research/how-researchers-use-claude) · [업무별 이용 기록과 설문 비교](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))

## 20만 7천 건에서 한 건은 무엇인가

앤스로픽은 2026년 8월 2일부터 9월 30일까지 개인용 요금제에서 과학 연구에 해당하고 분야와 업무를 분류할 수 있었던 세션 207,049건을 분석했다. 한 연구자가 같은 논문을 위해 아침에 통계 분석을 하고 저녁에 그림 설명을 다듬었다면, 별개로 연 두 대화가 각각 한 건씩 잡힐 수 있다. 이 숫자만으로 몇 명이 연구에 참여했는지, 논문을 몇 편 썼는지는 알 수 없다. (출처: [표본 선정과 집계 단위](https://www.anthropic.com/research/how-researchers-use-claude#how-we-conducted-this-research))

![연구 세션 207,049건 중 Claude 128,914건과 Claude Code 78,135건의 비중](/img/reviews/2026/anthropic-research-scientists/sample.png)

그림 1. 왼쪽은 Chat과 Cowork를 합친 Claude, 오른쪽은 Claude Code다. (출처: [본표본 구성](https://www.anthropic.com/research/how-researchers-use-claude#how-we-conducted-this-research))
{: .caption}

연구진은 언어 모델을 이용해 과학 연구에 관한 대화를 가려낸 뒤 SciNet 분류표에 따라 분야와 세부 분야, 업무를 붙였다. 보고서 분석에 남긴 대화 정보는 이런 분류 결과다. 따라서 데이터 분석을 다룬 대화가 얼마나 많았는지는 집계할 수 있다. 그 분석이 나중에 논문의 핵심 발견으로 이어졌는지까지 추적한 자료는 없다. (출처: [분류 절차와 개인정보 보호 방식](https://www.anthropic.com/research/how-researchers-use-claude#how-we-conducted-this-research))

## 무엇을 기준으로 많이 쓴다고 할까

어떤 분야가 전 세계 연구자의 10%를 차지하고 연구 세션에서도 10%를 차지한다고 하자. 다른 분야는 연구자 비중이 2%인데 세션에서는 6%를 차지한다. 대화 건수는 첫 번째 분야가 많다. 반면 세션 비중을 연구자 비중으로 나눈 값은 차례로 1과 3이다. 이 가상 사례처럼 분야의 규모를 감안하면 눈에 띄는 분야가 달라진다.

원문 그림 1에서 컴퓨터과학·수학·통계학은 연구자 비중에 비해 이용 비중이 컸다. 이 비교에서 특정 분야가 두드러져도 그 분야의 연구자 개개인이 얼마나 자주 접속했는지는 알 수 없다. 전 세계 연구자 구성과 특정 서비스의 대화 구성을 비교한 값이기 때문이다. (출처: [원문 그림 1과 분야별 해석](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-scientific-fields))

업무별로 비교할 때는 기준을 바꾼다. 이번에는 연구자들이 평소 그 일에 얼마나 시간을 쓰는지가 기준이다. 회색 막대는 SciNet이 추정한 연구 시간 비중이다. 남색과 초록색은 각 도구에서 해당 업무로 분류된 세션의 비중이다. 대화창을 켜 둔 시간을 재서 그린 그래프로 읽으면 안 된다. (출처: [원문 그림 3과 연구 시간 추정 방식](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))

![데이터 분석은 추정 연구 시간의 27.6%, Claude 세션의 33.7%, Claude Code 세션의 48.1%](/img/reviews/2026/anthropic-research-scientists/analysis.png)

그림 2. 데이터 분석은 두 도구 모두에서 가장 큰 비중을 차지했다. (출처: [원문 그림 3의 데이터 분석 항목](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))
{: .caption}

**데이터 분석과 수집에 드는 시간은 비슷한데, 도구에서 보이는 빈도는 크게 다르다.** 연구 시간에서 분석이 27.6%, 수집이 28.6%를 차지했다. Claude Code에서는 두 업무가 각각 48.1%, 11.9%였다. 같은 도구에서 분석 세션이 수집 세션보다 약 네 배 많았던 셈이다. (출처: [업무별 시간과 이용 비중](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))

![데이터 수집은 추정 연구 시간의 28.6%, Claude 세션의 11.5%, Claude Code 세션의 11.9%](/img/reviews/2026/anthropic-research-scientists/gather.png)

그림 3. 그림 2와 눈금이 같다. 수집 항목에서는 회색 막대가 가장 길다. (출처: [원문 그림 3의 데이터 수집 항목](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))
{: .caption}

수집이라는 이름 아래에도 성격이 다른 일이 섞여 있다. 현장에 나가서 새로 관찰해야 하는 일과 이미 온라인에 올라온 자료를 모으는 일은 다르다. 실제로 온라인 데이터 수집처럼 전 과정을 컴퓨터에서 처리할 수 있는 일 중에는 시간 비중보다 이용 비중이 큰 경우도 있었다. (출처: [수집 업무 안에서 나타난 차이](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))

글쓰기와 소통은 Claude 세션의 32.0%, 추정 연구 시간의 16.0%를 차지했다. 전자를 후자로 나누면 상대 이용 비율은 2다. 여기서 두 배라는 말은 평소 시간을 쓰는 비중에 비해 Claude에서 더 자주 보였다는 뜻이다. 같은 원고를 두 배 빨리 썼는지 확인하려면 소요 시간을 따로 재야 한다. (출처: [글쓰기와 소통 비중](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks) · [상대 이용 비율의 정의](https://www.anthropic.com/research/how-researchers-use-claude#how-use-relates-to-capabilities))

## 가장 중요한 일로 꼽은 가설 수립은 왜 적게 보일까

아이디어와 가설 수립은 추정 연구 시간의 7.1%였다. Claude 세션에서는 4.2%, Claude Code에서는 2.1%였다. 그런데 별도 설문에서 과학자 528명에게 주요 연구 성과에 기여하는 정도에 따라 네 가지 업무에 100점을 나눠 달라고 하자 이 항목이 평균 35.6점으로 가장 높았다. 응답자는 주로 생명과학·보건 분야에서 AI를 적극적으로 쓰는 사람들이었다. (출처: [원문 그림 3과 그림 4, 설문 대상](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))

![아이디어와 가설 35.6점, 수집 23.6점, 분석 23.3점, 글쓰기와 소통 17.5점](/img/reviews/2026/anthropic-research-scientists/points.png)

그림 4. 네 업무에 배분한 점수의 평균이다. 수집과 분석은 0.3점 차이였다. (출처: [원문 그림 4 오른쪽 패널](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))
{: .caption}

같은 설문에서 가설을 세울 때 AI를 어떻게 쓰는지 묻자 53%가 보조 도구로 쓴다고 답했다. 대화 기록과 설문이 다르게 보일 만한 경우를 생각해 보자. 그래프에서 유난히 멀리 떨어진 점 하나를 발견해 다른 설명을 떠올렸다면, 그 대화는 데이터 분석으로 분류돼도 새 가설을 얻는 데 기여했을 수 있다. 연구진 역시 여러 작업에 섞여 있는 아이디어 구상이 집계에서 빠질 가능성을 언급한다. 이 자료만으로 연구자가 직접 생각하기를 선호하는지, AI의 제안에 만족하지 못했는지 구별하기는 어렵다. (출처: [원문 그림 4 왼쪽 패널과 분류의 한계](https://www.anthropic.com/research/how-researchers-use-claude#how-claude-use-varies-across-research-tasks))

## 같은 예산으로 얻는 연구 결과는 얼마나 늘어날까

여기부터는 모형에 가정을 넣어 계산한 값이다. 예컨대 AI를 보조 도구로 사용한다는 응답을 해당 단계의 작업 시간 중 25%를 AI가 맡는 경우로 간주한다. 이어서 연구자가 절약한 시간을 다른 일에 쓰고 AI 이용에도 비용이 든다고 놓는다. 이렇게 계산한 산출량을 같은 예산에서 AI를 쓰지 않았을 때와 비교한다. (출처: [연구 시간과 산출량을 연결한 모형](https://www.anthropic.com/research/how-researchers-use-claude#approach))

![현재 수준의 AI를 널리 쓰는 시나리오에서 화학 1.41배, 컴퓨터과학 1.96배, 통계학 2.02배](/img/reviews/2026/anthropic-research-scientists/current.png)

그림 5. 원문 그림 13의 첫 시나리오에서 세 분야를 골라 선형 눈금으로 다시 그렸다. (출처: [현재 역량을 널리 도입한 시나리오](https://www.anthropic.com/research/how-researchers-use-claude#scenario-1-current-capabilities))
{: .caption}

더 강한 가정을 넣으면 차이가 벌어진다. 사람이 물리적으로 수행할 필요가 없는 단계를 모두 자동화해도 실험이나 현장 관측은 사람이 맡는다고 하자. 이때 같은 예산으로 얻는 산출량이 통계학·컴퓨터과학 등에서는 약 15~16배, 화학·생물학 등에서는 약 3~4배로 계산됐다. 모형은 사람과 AI의 시간 비용을 반영했고 장비와 재료비는 제외했다. 실제로 각 분야가 이 속도에 도달할 시점을 예측한 결과로 해석할 수는 없다. (출처: [세 번째 시나리오의 전제와 비용 범위](https://www.anthropic.com/research/how-researchers-use-claude#scenarios-2-and-3-greater-automation))

이 차이를 작은 일정에 대입해 보자. 자료를 모으는 데 8일, 분석하는 데 2일이 들고 두 일을 순서대로 해야 한다고 하자. 분석 시간을 절반으로 줄여도 전체 일정은 10일에서 9일로 줄어든다. 이 예에서 다음에 확인할 것은 분석 도구를 몇 번 열었느냐보다, 자료를 기다리는 8일 동안 어떤 일을 미리 해 둘 수 있느냐다.
