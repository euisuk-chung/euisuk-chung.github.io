---
type: "Blog Post"
title: "[Anthropic][Economics] (26.04.22) 앤스로픽은 왜 경제 지수에 월간 설문을 더했나"
description: "앤스로픽이 이용 통계와 노동시장 자료에 사람들의 경험과 기대를 더하기 위해 발표한 월간 설문을 정리합니다."
date: "2026-04-22"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/economic-index-survey-announcement"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-6fab995f-d13b-4c5a-abd7-e481376c51f8"
    resource: "https://www.anthropic.com/research/economic-index-survey-announcement"
    title: "Announcing the Anthropic Economic Index Survey "
    last_modified: "2026-10-23T20:56:23Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-monthly/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-economic-index-survey-announcement/"
---

고객 지원팀 두 곳에서 Claude로 답변 초안을 만드는 횟수가 늘었다고 해보겠습니다. 한 팀은 신입 사원이 초안을 쓸 때 도움을 받습니다. 다른 팀은 신입을 더 뽑으려던 계획을 미루고 기존 직원들이 문의를 나눠 처리합니다. 두 팀의 서비스 이용 기록은 비슷해 보여도 채용 담당자가 들려줄 이야기는 꽤 다를 겁니다.

앤스로픽은 이런 변화를 당사자에게 직접 묻기 위해 2026년 4월 22일 **Anthropic Economic Index Survey**를 시작한다고 발표했습니다. Claude 사용자에게 매달 대화형 인터뷰를 요청해, 일하는 방식과 앞으로의 기대가 얼마나 빨리 달라지는지 살펴보겠다는 계획입니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/economic-index-survey-announcement))

## 기록된 이용과 체감하는 일의 변화

AI 사용 기록을 분석하면 어떤 업무에 도구가 쓰이는지 알 수 있습니다. 고용률과 임금 추이를 보면 노동시장에서 어떤 변화가 일어났는지 확인할 수 있고요. 다만 팀장이 채용 계획을 미뤘더라도 기존 직원이 그대로 일한다면, 당장 직원 수는 달라지지 않습니다. 설문은 이 사이에 어떤 일이 있었는지 물어볼 기회입니다. (출처: [경제 지수에 설문을 추가한 배경](https://www.anthropic.com/research/economic-index-survey-announcement))

연구진은 Anthropic Interviewer로 현재의 경험, 향후 1년의 예상, 10년 뒤의 바람을 묻겠다고 밝혔습니다. 아래는 발표문의 질문 범위를 앞의 고객 지원팀 사례에 맞춰 풀어 쓴 예입니다. (출처: [조사 항목 안내](https://www.anthropic.com/research/economic-index-survey-announcement#frequently-asked-questions))

| 시점 | 질문 예시 | 답변을 읽는 기준 |
| --- | --- | --- |
| 지금 | 지난달까지 직접 쓰던 답변 중 어떤 것을 AI에 맡겼나요? | 본인이 겪거나 관찰한 변화 |
| 앞으로 1년 | 내년에는 신입 채용이 어떻게 달라질 것 같나요? | 응답자의 예상 |
| 10년 뒤 | AI가 보편화된 뒤에도 신입이 어떤 경험을 쌓을 수 있으면 좋겠나요? | 응답자가 바라는 모습 |

한 팀장이 “내년에는 채용이 줄 것 같다”고 하면서 “장기적으로는 신입이 복잡한 고객 문제를 다룰 기회가 더 많아졌으면 한다”고 답할 수 있습니다. 앞 문장은 실제 채용 인원이 줄었다는 증거가 되지 않고, 뒷문장은 10년 뒤에 일어날 일을 예측한 말로 읽기 어렵습니다.

## 같은 질문을 여러 시점에서 묻습니다

발표 당시 초청 대상은 개설한 지 2주 이상 된 Claude 개인 계정 사용자입니다. 앤스로픽은 매달 이 가운데 일부를 무작위로 뽑고, 다음 달에는 초청 대상을 바꿉니다. 초대는 웹이나 Cowork 데스크톱 앱에서 볼 수 있고 모바일로만 쓰는 사람에게는 이메일로 갈 수 있습니다. 매달 새로 뽑은 집단의 답변을 비교하는 방식이라 한 사람의 생각이 어떻게 바뀌었는지까지 추적하기는 어렵습니다. (출처: [참여 조건과 표본 교체 방식](https://www.anthropic.com/research/economic-index-survey-announcement#frequently-asked-questions))

예를 들어 두 달 연속 100명씩 응답했다고 가정해 보죠. A 직군은 80%, B 직군은 20%가 AI에 초안을 맡긴다고 답합니다. 두 달 내내 각 직군의 비율은 같습니다. 달라진 건 인터뷰에 응한 사람들의 구성뿐입니다.

![첫 달에는 A 직군 25명과 B 직군 75명, 다음 달에는 A 직군 75명과 B 직군 25명이 참여한 가상 예시](/img/reviews/2026/anthropic-research-monthly/mix.png)

표본 구성에 따른 차이를 설명하려고 만든 가상 예시입니다. 막대는 직군별 인원수, 오른쪽은 초안을 AI에 맡긴 비율입니다. (출처: [월별 표본 교체 방식](https://www.anthropic.com/research/economic-index-survey-announcement#frequently-asked-questions))
{: .caption}

첫 달에는 A 직군에서 20명, B 직군에서 15명이 초안을 맡겼습니다. 합하면 35명입니다. 다음 달에는 각각 60명과 5명으로 총 65명입니다. **직군별 비율이 그대로여도 전체 비율은 35%에서 65%로 뜁니다.** 월간 수치를 비교할 때는 어떤 직군에서 응답이 늘었는지, 직군 구성을 같은 비중으로 맞춰도 차이가 남는지 확인하고 싶습니다.

## 이전 인터뷰에서 직업은 어떻게 파악했을까

월간 설문 공지와 같은 날 공개된 경제 분석에는 별도의 자료가 쓰였습니다. 앞서 12월에 진행한 인터뷰에 159개국에서 80,508명이 참여했습니다. 이때는 일주일 동안 Claude.ai 계정 사용자 전체를 초청했습니다. 새 월간 설문의 첫 달 응답자 수로 80,508명을 쓰면 두 조사 대상이 뒤섞입니다. (출처: [12월 인터뷰 모집과 참여 규모](https://www.anthropic.com/features/81k-interviews) · [기존 인터뷰에 대한 경제 분석](https://www.anthropic.com/research/81k-economics))

이전 조사에서 직업을 직접 밝힌 사람은 전체의 약 11%였습니다. 연구진은 28%의 직업을 답변 속 단서로 추정했고 나머지 61%는 미상으로 남겼습니다. 연구진이 직업을 직접 밝힌 사람만 따로 분석했을 때도 직업별 AI 노출도와 일자리 걱정 사이의 관계는 같은 방향으로 나타났습니다. 월별로 응답자 구성을 비교하려면 직업을 모르는 사람이 얼마나 되는지도 살펴봐야 하는 이유입니다. (출처: [경제 분석 보고서 부록 14쪽](https://assets.claude.com/3a8d990bc90098038eabd77b0d12ff636ed58d50.pdf#page=14))

처음의 두 팀으로 돌아가 보면, “초안 작성을 맡기기 시작했다”는 답변 다음에 듣고 싶은 이야기는 서로 다릅니다. 첫 팀에는 신입이 직접 판단하는 일이 어떻게 바뀌었는지, 두 번째 팀에는 미뤘던 채용 공고를 실제로 냈는지 물어보고 싶습니다. 월간 설문으로 이런 변화의 조짐을 찾았다면 이후 채용 자료에서 같은 흐름이 나타나는지 대조해 볼 수 있습니다. (출처: [설문과 이용 기록을 함께 분석하려는 목적](https://www.anthropic.com/research/economic-index-survey-announcement))
