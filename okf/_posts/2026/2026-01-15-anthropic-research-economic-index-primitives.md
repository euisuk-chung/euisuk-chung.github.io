---
type: "Blog Post"
title: "[Anthropic][Economics] (26.01.15) AI 경제 지표에 과업의 난도와 위임 정도를 넣는 이유"
description: "자료 입력과 현장 점검을 예로 들어 Claude 사용 기록에 나타난 과업 수와 성공률까지 반영한 업무 시간 비율이 어떻게 달라지는지 살펴봅니다."
date: "2026-01-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/economic-index-primitives"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-959be683-ece3-4e93-a19e-5fec383413e6"
    resource: "https://www.anthropic.com/research/economic-index-primitives"
    title: "Anthropic Economic Index: New building blocks for understanding AI use"
    last_modified: "2026-10-23T20:56:25Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-primitives/cover.jpg"
---

창고에서 물건을 세고, 거래 명세서의 금액을 정산표에 옮기는 사람이 있습니다. 두 가지 일 가운데 입력을 AI에 맡겼습니다. 그럼 이 사람의 일은 절반이나 줄었을까요? 평소 입력을 20분 만에 끝내는지, 오전 내내 매달리는지에 따라 답이 달라집니다. 금액이 맞지 않을 때 장부를 다시 펴 보는 수고도 남습니다.

앤트로픽은 2026년 1월 경제 지표 해설에서 직업별로 AI를 쓰는 과업을 세던 방식에 몇 가지 질문을 더했습니다. 그중에서도 **사람이 어떤 판단을 맡겼고, 얼마나 오래 걸리는 일을 AI가 어느 정도 성공적으로 해냈느냐**에 초점을 맞춰 보겠습니다. (출처: [경제 지표 해설 1절](https://www.anthropic.com/research/economic-index-primitives#what-weve-learned-from-our-economic-primitives))

## 직업의 49%라는 수치가 나온 과정

연구진은 먼저 직업별 업무 목록을 Claude 사용 기록과 대조했습니다. 가령 한 직업에 과업이 여덟 가지라면 그중 두 가지 이상에서 사용 사례가 나와야 기준을 충족합니다. 이렇게 전체 과업의 25% 이상에서 사용이 관찰된 직업이 2025년 1월 표본에서는 36%였습니다. 여러 차례의 보고서에 쓰인 자료를 합치면 49%입니다. (출처: [직업별 과업 비율](https://www.anthropic.com/research/economic-index-primitives#what-weve-learned-from-our-economic-primitives))

여기서 49%의 분모는 조사 대상 직업의 수입니다. 일을 하는 사람 수나 근무 시간은 이 계산에 들어가지 않습니다. 관찰 기간이 길어지면 가끔 맡기는 일도 한 번쯤 포착될 기회가 생깁니다. 두 값의 차이를 한 달 사이에 사용자가 늘어난 폭으로 읽기도 어렵습니다. (출처: [보고서 4장 직업별 분석](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=43))

## 금액이 어긋날 때 누구에게 물어볼까

다시 창고로 돌아가 보죠. 명세서에 적힌 금액이 주문서와 다릅니다. 다음 두 요청은 업무 목록에서 똑같이 자료 입력으로 묶일 수 있습니다.

- “금액이 다르면 그 칸은 비워 두고 내가 확인할 수 있게 표시해 줘.”
- “주문서의 수정 이력과 메모를 보고 어느 쪽 금액을 넣을지 정해 줘.”

첫 번째 요청에서는 사람이 예외 처리 규칙을 정해 뒀습니다. 두 번째 요청에서는 자료를 비교해 판단하는 일까지 맡겼습니다. 연구진은 표본 대화를 Claude로 분류하면서 과업의 복잡도, 필요한 기술 수준, 사용 목적, AI에 맡긴 결정권, 성공 여부를 따로 평가했습니다. 위 두 요청의 차이는 그중 AI 자율성에 해당합니다. (출처: [보고서 표 2.1](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=20))

2025년 11월 Claude.ai 표본에서는 복잡한 과업일수록 사용자가 AI에 조금 더 많은 판단을 맡기는 경향이 있었습니다. 반면 대화에서 업무를 통째로 맡기는 자동화 패턴의 비율은 필요한 교육 수준에 따라 뚜렷하게 달라지지 않았습니다. 사람이 규칙을 세세하게 정해 놓고 실행만 전부 맡기는 상황을 떠올리면 두 지표가 왜 다르게 움직일 수 있는지 보입니다. (출처: [보고서 그림 4.2와 부록 그림 A.1 해설](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=40))

## 어려운 과업에서 속도와 성공률은 어떻게 달라졌나

연구진은 입력 내용을 이해하는 데 몇 년의 교육이 필요할지 Claude에 물었습니다. 이 추정치를 난도의 한 가지 기준으로 삼았습니다. 사용자의 실제 학력은 알 수 없습니다. 같은 사람이 제품 가격을 물을 때와 자료 분석 계획을 세워 달라고 할 때도 추정치는 달라질 수 있습니다. (출처: [해설의 과업별 분석](https://www.anthropic.com/research/economic-index-primitives#what-weve-learned-from-our-economic-primitives))

![고등학교 수준에서 9배, 대학교 수준에서 12배로 추정한 과업 처리 속도]({{ site.baseurl }}/img/reviews/2026/anthropic-research-primitives/speedup.png)

Claude.ai 과업의 추정 속도 배율을 교육 연수 두 지점에서 비교했다. (출처: [보고서 그림 4.1 왼쪽](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=39) · [해설의 배율 수치](https://www.anthropic.com/research/economic-index-primitives#what-weve-learned-from-our-economic-primitives))
{: .caption}

사람이 혼자 할 때와 Claude를 쓸 때의 소요 시간을 바탕으로 추정한 속도 차이는 교육 연수 12년 수준에서 9배, 16년 수준에서 12배였습니다. 같은 사람에게 일을 두 번 시켜 시간을 잰 실험 결과로 볼 수는 없습니다. 더구나 빨리 끝난 것처럼 보이는 대화에서도 결과가 틀릴 수 있습니다. (출처: [보고서 4장 속도 추정](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=38))

![고등학교 미만 수준 과업의 추정 성공률은 70%, 대학교 수준은 66%]({{ site.baseurl }}/img/reviews/2026/anthropic-research-primitives/success.png)

성공률을 비교할 때 왼쪽 집단의 기준은 고등학교 **미만**이다. (출처: [보고서 그림 4.1 오른쪽](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=39))
{: .caption}

기본적인 제품 문의처럼 고등학교 미만 수준으로 분류한 과업의 추정 성공률은 70%, 분석 계획 수립처럼 대학교 수준인 과업은 66%였습니다. 연구진이 성공 가능성을 반영해 속도 배율을 낮춰 잡아도 복잡한 과업에서 속도 향상 폭이 더 큰 경향은 남았습니다. (출처: [보고서 그림 4.1 해설](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=39))

## 업무 시간을 기준으로 다시 계산하기

보고서의 **Effective AI coverage**는 AI가 성공적으로 처리할 수 있을 것으로 추정한 업무 시간의 비율입니다. 과업 한 번에 걸리는 시간과 직업 정보 데이터베이스 O*NET의 수행 빈도로 각 과업이 전체 업무 시간에서 차지하는 비중을 구합니다. 여기에 과업별 성공률을 곱한 뒤 전부 더합니다. (출처: [보고서 4장 계산 방법](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=43))

창고에서 일하는 두 사람이 각각 100분 동안 일한다고 가정해 보겠습니다. 둘 다 자료 입력에만 AI를 쓰고 입력 성공률도 75%로 같습니다. 계산을 보여 주기 위해 정한 가상의 수치입니다.

| 업무 일지 | 입력 | 현장 점검 | 과업 수 기준 | 시간과 성공률 반영 |
| --- | ---: | ---: | ---: | ---: |
| 오전 담당자 | 80분 | 20분 | 1/2 | 80% × 0.75 = 60% |
| 오후 담당자 | 20분 | 80분 | 1/2 | 20% × 0.75 = 15% |

![두 담당자의 입력 비중에 똑같은 성공률을 적용하면 각각 60%와 15%가 되는 가상 사례]({{ site.baseurl }}/img/reviews/2026/anthropic-research-primitives/contrast.png)

입력에 쓰는 시간만 바꿔 계산한 예시다. (출처: [보고서 그림 4.4의 산정 방식](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=44))
{: .caption}

실제 보고서에서 자료 입력원은 아홉 가지 과업 중 두 가지에서만 Claude 사용이 관찰됐습니다. 그런데 원본 문서를 읽고 데이터를 옮기는 일이 업무 시간에서 가장 큰 몫을 차지했고 추정 성공률도 높았습니다. 그래서 시간과 성공률을 반영한 비율이 과업 수로 계산한 비율보다 높아졌습니다. 교사와 소프트웨어 개발자는 반대였습니다. (출처: [보고서 그림 4.4](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=44) · [직업별 차이 해설](https://www.anthropic.com/research/economic-index-primitives#what-weve-learned-from-our-economic-primitives))

오전 담당자의 60%를 실제로 아낀 60분으로 바꾸려면 한 가지 기록이 더 필요합니다. 정산표가 처음 채워진 시각과 원본 대조를 마치고 최종 금액을 확정한 시각을 함께 적어 보는 겁니다. 입력이 금방 끝났어도 확인에 오전을 다 썼다면, 다음번에 손볼 곳은 금액이 어긋난 항목을 골라내는 과정일 수 있습니다.
