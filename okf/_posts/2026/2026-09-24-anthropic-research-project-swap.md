---
type: "Blog Post"
title: "[Anthropic][Economics] (26.09.24) AI 에이전트가 대신 책을 교환하면 어떤 일이 생길까"
description: "앤스로픽의 책 교환 실험에서 사람의 취향을 대변하는 일과 실제 거래 협상에 어떤 차이가 있었는지 살펴봅니다."
date: "2026-09-24"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/project-swap"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:33:55+09:00"
sources:
  - id: "article-d688b7e4-0c57-4c8a-8d35-3c40dc59ed5f"
    resource: "https://www.anthropic.com/research/project-swap"
    title: "Project Swap: What happens when agents trade for us?"
    last_modified: "2026-11-13T22:37:05.635Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-swap/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-project-swap/"
---

평소 추리 소설을 즐겨 읽지만 이번 휴가에는 여행기를 읽고 싶다고 해 보겠습니다. 나 대신 책을 교환하러 간 에이전트가 인기 있는 추리 소설을 구해 왔습니다. 다른 사람들과 협상을 잘했어도 내가 읽고 싶던 책은 못 구한 셈입니다.

앤스로픽은 사내 책 교환 행사인 **Project Swap**에서 이 두 가지를 따로 평가했습니다. 에이전트가 내 취향을 얼마나 잘 파악했는지, 그리고 파악한 취향을 바탕으로 얼마나 유리하게 교환했는지입니다. 이 실험에서 최적의 배정과 협상 결과 사이에 생긴 점수 차이의 약 85%는 첫 번째 문제에서 나왔습니다. (출처: [Project Swap 연구 요약](https://www.anthropic.com/research/project-swap) · [그림 4, 점수 차이의 구성](https://www.anthropic.com/research/project-swap#the-information-powering-the-market-limited-outcomes))

## 에이전트가 보지 못한 순위표

직원 201명이 여섯 사무실에서 각자 책 한 권을 내놓기로 했습니다. 책은 같은 사무실 안에서만 교환했습니다. 가장 큰 샌프란시스코 시장에는 115명이 참여했고, 세 명이 참여한 더블린은 규모가 작아 대부분의 분석에서 빠졌습니다. (출처: [실험 설계](https://www.anthropic.com/research/project-swap#how-the-experiment-worked) · [각주 2, 사무실별 참가자 수](https://www.anthropic.com/research/project-swap#footnote-2))

![같은 사무실에 속한 직원들이 에이전트에게 취향을 알리고 책을 교환하는 과정](/img/reviews/2026/anthropic-research-swap/market.png)

참가자가 책을 한 권씩 내고 에이전트끼리 협상했습니다. (출처: [그림 1의 분산형 시장 재구성](https://www.anthropic.com/research/project-swap#how-the-experiment-worked))
{: .caption}

샌프란시스코에서 교환 대상인 책 전부를 읽고 싶은 순서대로 적으려면 115권을 비교해야 합니다. 연구팀은 대신 약 5분 동안 좋아하는 책과 이번 여름에 읽고 싶은 책을 물었습니다. Claude Fable 5가 대화를 바탕으로 책 전체의 순위를 추정했습니다. 실제 행사에서 이 순위표를 들고 협상한 모델은 Opus 4.8이었습니다. (출처: [대화와 실제 거래에 사용한 모델](https://www.anthropic.com/research/project-swap#how-the-experiment-worked))

![에이전트가 쓴 전체 책의 추정 순위와 사람이 평가용으로 정한 최대 열 권의 순위](/img/reviews/2026/anthropic-research-swap/rank.png)

에이전트는 사람이 직접 작성한 순위를 보지 못했습니다. (출처: [실험 설계](https://www.anthropic.com/research/project-swap#how-the-experiment-worked) · [각주 4](https://www.anthropic.com/research/project-swap#footnote-4) · [각주 5](https://www.anthropic.com/research/project-swap#footnote-5))
{: .caption}

참가자는 자신이 어떤 책을 받게 됐는지 알기 전에 연구팀이 제시한 최대 열 권에 따로 순위를 매겼습니다. 연구팀은 평가 목록에 실제로 배정된 책도 넣었습니다. 결과를 미리 안 상태에서 그 책에 더 좋은 순위를 줄 여지를 줄이면서, 정작 받은 책이 몇 순위였는지도 확인할 수 있는 구성입니다. (출처: [각주 4, 평가용 도서 구성과 시점](https://www.anthropic.com/research/project-swap#footnote-4))

## 61%를 셀 때 한 건은 책 두 권입니다

세 권을 놓고 사람이 여행기, 소설, 시집 순으로 읽고 싶다고 했는데 에이전트는 소설, 여행기, 시집 순으로 예상했다고 해 보겠습니다.

![사람은 여행기를, 에이전트는 소설을 첫째로 꼽고 둘 다 시집은 마지막에 놓은 예시](/img/reviews/2026/anthropic-research-swap/pairs.png)

세 쌍 중 여행기와 소설의 순서만 다릅니다. 설명을 위해 만든 예시입니다. (출처: [선호 순서 일치율의 정의](https://www.anthropic.com/research/project-swap#how-well-claude-guesses-preferences))
{: .caption}

여행기와 시집을 비교해도, 소설과 시집을 비교해도 둘 다 시집을 뒤에 놓았습니다. 세 쌍 중 두 쌍에서 순서가 일치하지만 정작 첫 번째로 고른 책은 다릅니다. 열 권이면 이렇게 비교할 수 있는 쌍이 45개입니다.

![책 두 권의 순서가 일치한 비율은 무작위 50%, 인기순 약 53%, 협업 필터링 약 55%, Claude 61%](/img/reviews/2026/anthropic-research-swap/agree.png)

순위를 제출한 188명의 비교 결과입니다. 무작위 선택의 기댓값은 50%입니다. (출처: [그림 3과 비교 방법별 일치율](https://www.anthropic.com/research/project-swap#how-well-claude-guesses-preferences))
{: .caption}

다른 독자들이 함께 평가한 책을 바탕으로 취향을 짐작하는 협업 필터링은 약 55%였습니다. Claude는 61%로 이보다 약 6%포인트 높았습니다. 이 비교만으로 몇 명이 가장 원하던 책을 받았는지는 알 수 없습니다. (출처: [선호 추정과 비교 기준](https://www.anthropic.com/research/project-swap#how-well-claude-guesses-preferences))

## 협상에서 잃은 0.05점과 취향을 짐작하면서 잃은 0.29점

샌프란시스코에서는 아홉 명이 『프로젝트 헤일메리』를 첫손에 꼽았습니다. 이런 경우에는 모두가 1순위 책을 받게 하기가 어렵습니다. 연구팀은 받은 책이 자기 순위표에서 1위면 1점, 꼴찌면 0점을 주고 그 사이를 같은 간격으로 나눴습니다. 열 권 중 5위라면 약 0.56점입니다. 이 점수를 참가자 전체에 걸쳐 평균 냈습니다. (출처: [그림 4, 배정 점수와 인기 도서 사례](https://www.anthropic.com/research/project-swap#the-information-powering-the-market-limited-outcomes) · [각주 12, 점수의 가정](https://www.anthropic.com/research/project-swap#footnote-12))

![사람 순위로 최적 배정하면 0.89점, Claude 순위로 최적 배정하면 0.60점, 에이전트가 협상하면 0.55점](/img/reviews/2026/anthropic-research-swap/gap.png)

세 결과 모두 사람의 순위로 채점했습니다. 협상 결과는 중립적인 지시로 시장을 80회 다시 돌린 평균이며 신뢰구간은 원문에 있습니다. (출처: [그림 4 왼쪽 패널 재구성](https://www.anthropic.com/research/project-swap#the-information-powering-the-market-limited-outcomes))
{: .caption}

먼저 연구팀이 사람의 선호를 기준으로 평균 점수가 가장 높게 책을 배정하면 0.89점입니다. 이번엔 **배정에 쓰는 순위표만** Claude가 추정한 순위표로 바꿉니다. 여전히 합계가 최대가 되도록 배정하되 결과는 다시 사람의 순위표로 채점하니 0.60점입니다. 여기서 0.29점이 줄었습니다. (출처: [그림 4, 최적 배정 두 가지](https://www.anthropic.com/research/project-swap#the-information-powering-the-market-limited-outcomes))

마지막으로 Claude의 같은 순위표를 들고 에이전트끼리 직접 협상하면 0.55점이 나옵니다. 0.05점이 더 줄었습니다. 처음과 끝의 차이인 0.34점 가운데 0.29점이 차지하는 비중이 약 85%입니다. 이때 85%의 분모는 **최적 배정과 협상 결과의 점수 차이**입니다. (출처: [그림 4, 선호 추정과 협상의 기여분](https://www.anthropic.com/research/project-swap#the-information-powering-the-market-limited-outcomes))

## 사람이 직접 순위를 매기지 않은 책은 어떻게 채점했을까?

시장을 다시 돌릴 때는 처음과 다른 책을 받을 수 있습니다. 그 책이 참가자가 평가한 열 권에 없다면 점수도 비어 있습니다. 연구팀은 Claude가 비슷한 순위에 놓았던 다른 책들에 사람들이 준 평균 점수로 빈칸을 채웠습니다. (출처: [각주 14, 누락된 점수 추정](https://www.anthropic.com/research/project-swap#footnote-14))

빈칸을 그대로 빼고 계산하면 협상 점수는 0.55점에서 0.62점으로 오릅니다. 그런데 그 과정에서 재실행에 참여한 사람 중 38%가 빠지고, 특히 결과가 나빴던 사람들이 제외된다고 합니다. 협상이 한층 나아진 것처럼 보이지만 실제로 달라진 건 평균에 들어간 사람들입니다. (출처: [각주 14, 추정하지 않은 경우의 비교](https://www.anthropic.com/research/project-swap#footnote-14))

## 배정표에 있는 책을 손에 쥐기까지

책을 나눠 주고 3주 뒤에 진행한 설문에서 응답자들의 만족도는 10점 만점에 평균 7.2점이었습니다. 다만 최종 설문 응답률은 59%였고 참가자는 앤스로픽 직원들이었습니다. 배정 점수 0.55와 만족도 7.2는 질문도 응답자도 다릅니다. (출처: [후속 설문](https://www.anthropic.com/research/project-swap#people-generally-liked-their-books-and-would-give-an-agent-a-third-of-their-yearly-book-budget) · [표본과 응답률의 한계](https://www.anthropic.com/research/project-swap#limitations))

실제 행사에서는 원래 주인이 책을 가져오지 않아 빈손으로 돌아간 사람도 있었습니다. 책을 두고 간 기록과 가져간 기록이 없어 어떤 책은 왜 사라졌는지조차 확인하기 어려웠다고 합니다. 처음의 여행기 예시로 돌아가면, 에이전트가 내 취향을 알아듣고 교환에 합의했어도 휴가 가방에 여행기를 넣으려면 책이 교환대에 도착해야 합니다. (출처: [거래 이행과 수령 문제](https://www.anthropic.com/research/project-swap#discussion-implications-for-agentic-markets))
