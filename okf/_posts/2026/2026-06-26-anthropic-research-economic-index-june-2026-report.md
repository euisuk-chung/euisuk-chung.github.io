---
type: "Blog Post"
title: "[Anthropic][Economics] (26.06.26) Claude 이용을 시간대와 결과물로 나눠 보면"
description: "앤스로픽 경제 지수 6월 보고서의 표본 개선과 이용 시간대 및 산출물 집계 결과를 설명합니다."
date: "2026-06-26"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/economic-index-june-2026-report"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-f4dee237-bbbc-408c-aecb-53f3263d0904"
    resource: "https://www.anthropic.com/research/economic-index-june-2026-report"
    title: "Anthropic Economic Index report: Cadences"
    last_modified: "2026-11-13T22:37:05.642Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-juneindex/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-economic-index-june-2026-report/"
---

금요일에 고객에게 보낼 이메일을 영어로 옮겨 달라고 했습니다. 토요일엔 여행지 숙소에 보낼 문의를 번역해 달라고 했고요. 이 두 대화를 세면 번역은 두 건, 업무는 한 건입니다. 어느 날에 어떤 일을 맡겼는지에 따라 같은 번역도 다르게 집계됩니다.

앤스로픽은 2026년 6월 경제 지수 보고서에서 Claude 이용 기록을 시간대별로 나누고 각 대화에서 얻은 결과물을 분류했습니다. 앞의 메일 두 통은 가상의 예지만, 실제로도 번역이 주된 결과였던 대화 가운데 업무용이 42%, 개인용이 44%였습니다. (출처: [6월 경제 지수 보고서](https://www.anthropic.com/research/economic-index-june-2026-report) · [그림 2.2와 번역의 용도](https://www.anthropic.com/research/economic-index-june-2026-report#what-is-each-artifact-used-for))

## 시간대별로 볼 수 있게 표본을 늘렸습니다

이전 보고서는 한 번에 일주일치 표본을 뽑았습니다. 이번에는 매일 대화의 일부를 추출하고, 별도의 Claude가 내용을 분류했습니다. 한 주에만 있었던 일과 매주 반복되는 변화를 구별할 수 있게 된 겁니다. 미국의 세금 관련 대화 비중은 4월 15일 신고 기한 직전에 치솟았다가 16일에 급락했지만, 개인적인 용무로 나눈 대화의 비중은 주말마다 올랐습니다. (출처: [표본 추출 방식](https://www.anthropic.com/research/economic-index-june-2026-report#cadences) · [분류 절차](https://www.anthropic.com/research/economic-index-june-2026-report#footnote-2) · [그림 1.4 세금 신고 기한](https://www.anthropic.com/research/economic-index-june-2026-report#tax-day))

![채팅과 Cowork에서 개인 용도 대화 비율은 평일 약 35%, 주말에는 50%에 조금 못 미쳤다](/img/reviews/2026/anthropic-research-juneindex/week.png)

그림 1.1에서 채팅과 Cowork만 골라 대화 비율을 점 100개로 나타냈습니다. (출처: [요일별 개인 용도 비율](https://www.anthropic.com/research/economic-index-june-2026-report#the-workweek))
{: .caption}

**개인 대화의 비중이 올라도 건수는 줄 수 있습니다.** 가령 평일 하루 대화가 총 100건이고 그중 35건이 개인용이라고 해 보겠습니다. 주말 하루에는 전체 60건 중 29건만 개인용이어도 비율은 약 48.3%가 됩니다. 개인 대화가 여섯 건 줄었는데도 전체 대화가 더 큰 폭으로 줄어 비중은 오른 셈입니다. 이 계산에 쓴 건수는 예시입니다.

## 저녁 6시의 레시피 요청은 무엇의 2.3배일까

현지 시각으로 새벽 5시 무렵에는 수면 관련 조언, 아침 7시에는 뉴스, 저녁 6시에는 레시피 요청이 두드러졌습니다. 여기서 눈에 띄는 숫자가 레시피의 **2.3배**입니다.

![새벽 5시 수면 상담, 오전 7시 뉴스, 오전 10시에서 11시 업무 연락, 오후 6시 레시피 요청이 두드러졌다](/img/reviews/2026/anthropic-research-juneindex/hours.png)

그림 1.2에서 주제별 비중이 높아진 시각을 골랐습니다. (출처: [시간대별 요청 비율](https://www.anthropic.com/research/economic-index-june-2026-report#daily-rhythms) · [현지 시각 추정 방법](https://www.anthropic.com/research/economic-index-june-2026-report#footnote-7))
{: .caption}

연구진은 저녁 6시 대화에서 레시피가 차지한 비율을 레시피의 하루 평균 비율로 나눴습니다. 가령 평소 대화의 1%가 레시피 요청이라면 저녁 6시엔 2.3%가 된다는 뜻입니다. 뉴스를 묻는 대화도 뉴스 자체의 평균과 비교합니다. 그래서 이 그림만으로 저녁 레시피 요청과 아침 뉴스 요청 중 어느 쪽이 더 많았는지는 알 수 없습니다.

## 무엇을 묻는지와 무엇을 받는지

보고서에서 말하는 결과물(artifact)에는 대화창에 남은 설명도 들어갑니다. 2026년 4월 10일부터 6월 10일까지 표본으로 뽑은 채팅과 Cowork 대화 중 93%에서 분류기가 주된 결과물을 하나 식별했습니다. 나머지 7%에는 Claude가 되물었을 때 사용자가 이어서 답하지 않은 대화도 포함될 수 있습니다. (출처: [결과물의 정의](https://www.anthropic.com/research/economic-index-june-2026-report#artifacts) · [표본 기간](https://www.anthropic.com/research/economic-index-june-2026-report#footnote-8) · [결과물이 불분명한 경우](https://www.anthropic.com/research/economic-index-june-2026-report#footnote-9))

![전체 대화 중 설명과 답변 17%, 문서와 보고서 15%, 안내 11%](/img/reviews/2026/anthropic-research-juneindex/types.png)

그림 2.1에서 가장 흔한 결과물 세 가지를 옮겼습니다. 분모는 결과물이 불분명한 대화까지 포함한 전체 표본입니다. (출처: [결과물별 비중](https://www.anthropic.com/research/economic-index-june-2026-report#artifacts))
{: .caption}

계획과 전략을 받은 대화만 모으면 업무용이 44%, 개인용이 49%였습니다. 업무용으로는 창업 계획이나 콘텐츠 전략이, 개인용으로는 여행 일정이나 운동 계획이 자주 등장했습니다. 이번에는 질문을 바꿔 보겠습니다. 업무용 대화만 모았을 때 가장 자주 받은 결과물은 무엇이었을까요? (출처: [그림 2.2 계획과 전략의 쓰임](https://www.anthropic.com/research/economic-index-june-2026-report#what-is-each-artifact-used-for))

![각 용도에서 문서와 보고서가 주된 결과였던 비율은 업무 20%, 학업 21%, 개인 6%였다](/img/reviews/2026/anthropic-research-juneindex/flip.png)

업무·학업·개인 대화를 각각 100%로 놓고 문서와 보고서 비중을 비교했습니다. (출처: [그림 2.2 아래 용도별 집계](https://www.anthropic.com/research/economic-index-june-2026-report#what-is-each-artifact-used-for))
{: .caption}

업무 대화에서는 문서와 보고서가 20%로 가장 흔했습니다. 업무 관련 대화를 다섯 건 골랐을 때 평균 한 건꼴입니다. 문서와 보고서 다섯 건 중 몇 건을 업무에 썼는지 알려면 이번에는 문서와 보고서를 받은 대화만 따로 모아야 합니다.

## 스프레드시트를 만들 때는 어느 쪽이 더 많이 결정했을까

연구진은 결과물을 만드는 과정에서 Claude가 스스로 선택할 여지가 얼마나 있었는지 1점부터 5점까지 매겼습니다. 비교한 결과물 31종 가운데 26종에서 Claude Code의 평균 자율성 점수가 채팅과 Cowork보다 높았습니다. 데이터와 스프레드시트 작업에서는 반대로 채팅과 Cowork가 3.09점, Claude Code가 2.74점이었습니다. (출처: [결과물별 AI 자율성 비교](https://www.anthropic.com/research/economic-index-june-2026-report#how-much-autonomy-does-claude-have-to-decide-on-its-own) · [데이터와 스프레드시트 점수](https://www.anthropic.com/research/economic-index-june-2026-report#footnote-12))

채팅과 Cowork에서는 재무 모델이나 대시보드의 구조를 설계하는 일이 더 흔했습니다. Claude Code에서는 정해진 형식에 맞춰 데이터를 추출하거나 태그를 붙이는 일이 많았습니다. 연구진은 작업 구성의 차이로 두 점수 격차의 약 70%를 설명했습니다. 같은 스프레드시트라도 어떤 열을 둘지 처음부터 정해야 하는 경우와 정해진 열에 값을 채우는 경우에는 맡기는 결정의 수가 달라집니다. (출처: [각주 12의 작업 구성 분석](https://www.anthropic.com/research/economic-index-june-2026-report#footnote-12))

## 대화 기록으로 알기 어려운 일

일이 빨라졌는지는 사용자가 더 잘 알 수 있습니다. 연구진은 5월 중순부터 6월 초까지의 이용 기록과 약 9,700명의 설문 응답을 연결했습니다. 응답자의 86%가 업무 속도가 개선됐다고 답했습니다. 여기서 86%는 그렇게 답한 사람의 비율입니다. 얼마나 시간을 절약했는지 측정한 값으로 읽으면 안 됩니다. (출처: [설문과 이용 기록 연결](https://www.anthropic.com/research/economic-index-june-2026-report#perceptions) · [응답자가 체감한 생산성 변화](https://www.anthropic.com/research/economic-index-june-2026-report#ai-and-jobs))

이용 기록이 다섯 세션 미만인 응답자는 분석에서 빠졌고, 컴퓨터·수학 분야 직종은 응답자의 약 30%를 차지했습니다. 미국 전체 고용에서 이 직종의 비중은 약 4%였습니다. 따라서 이 응답을 전체 노동자의 경험으로 넓혀 해석하기는 어렵습니다. (출처: [분석 대상 선정](https://www.anthropic.com/research/economic-index-june-2026-report#perceptions) · [그림 3.1 응답자 직업 분포](https://www.anthropic.com/research/economic-index-june-2026-report#who-responded-to-the-economic-index-survey))

처음의 두 메일에서 ‘번역’만 기록하면 금요일과 토요일의 차이는 사라집니다. 그렇다고 토요일이라는 이유로 개인 메일이라고 단정할 수도 없습니다. 주말에 늘어난 건 개인 용도로 분류된 대화의 **비율**이고, 메일 한 통의 용도를 알려면 누구에게 무슨 일로 썼는지까지 봐야 합니다.
