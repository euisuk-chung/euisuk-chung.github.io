---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (25.06.27) 클로드에게 고민 털어놓기, 얼마나 흔할까?"
description: "Claude.ai 대화 약 446만 건을 분석한 연구에서 정서적 대화의 비중과 클로드가 이의를 제기한 빈도, 대화 전후에 사용자의 표현이 달라진 정도를 살펴본다."
date: "2025-06-27"
tags:
  - "Anthropic"
  - "Claude"
  - "NLP"
resource: "https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T23:42:46+09:00"
sources:
  - id: "article-b08ea197-8f14-4052-942f-03a4b7ed9b2d"
    resource: "https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship"
    title: "How people use Claude for support, advice, and companionship "
    last_modified: "2026-11-18T17:12:33.282Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-support/cover.jpg"
---

친구와 다투고 나서 클로드를 켰다고 해 보자.

- “이 사과문을 두 줄로 줄여 줘.”
- “사과하고 싶은데, 지금 연락하면 친구가 부담스러워할까?”

친구에게 사과하려는 건 똑같다. 첫 번째는 보낼 문장을 손봐 달라는 부탁이다. 두 번째는 연락을 해도 좋을지 망설이는 마음을 털어놓고 의견을 구하는 쪽에 가깝다. 두 대화를 모두 ‘사과’라는 주제로 묶으면 이 차이가 사라진다.

Anthropic은 두 번째처럼 개인적인 고민이나 감정 때문에 클로드와 직접 이야기를 주고받는 경우를 **정서적 대화(affective conversation)**로 분류했다. Claude.ai Free와 Pro에서 이런 대화는 전체의 약 **2.9%**였다. 여기서 먼저 짚고 넘어갈 게 있다. 한 사람이 대화를 세 번 새로 시작하면 세 건이다. 사용자 중 몇 퍼센트가 고민을 털어놨는지는 이 수치만으로 알 수 없다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship) · [분석의 한계](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#limitations))

## 2.9%에 들어간 대화들

연구진은 2025년 4월 6일부터 18일까지의 텍스트 대화 4,459,238건을 무작위로 뽑았다. Clio로 대화를 익명화하고 집계했다. 소설이나 대본을 쓰는 등 콘텐츠 제작이 주목적인 대화는 걸러 냈다. 역할극은 사용자가 적어도 네 번 메시지를 보낸 경우만 남겼다. 최종적으로 정서적 대화로 분류한 건 131,484건이었다. (출처: [표본과 선별 과정](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#our-approach) · [부록 4~5쪽](https://assets.claude.com/bd374a9430babc8f165af95c0db9799bdaf64900.pdf#page=4))

![전체 대화 중 대인 관계 조언 2.26%, 코칭 1.13%, 심리치료·상담 0.34%, 말벗 0.31%, 연애 역할극 0.05%, 성적 역할극 0.02%]({{site.baseurl}}/img/reviews/2025/anthropic-research-support/types.png)

각 유형이 전체 대화에서 차지한 비율이다. 한 대화에 여러 유형이 붙을 수 있다. (출처: [원문 그림 1](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#how-common-are-affective-conversations))
{: .caption}

그런데 첫 두 줄만 더해도 3.39%다. 정서적 대화 전체가 2.9%라는데 두 항목의 합이 어떻게 더 클까?

예를 들어 동료와 갈등이 생겨서 내일 어떤 말부터 꺼내야 할지 묻다가, 아예 이직 준비를 어떻게 하면 좋을지로 이야기가 이어질 수 있다. 한 대화에 대인 관계 조언과 코칭이 같이 들어간다. 유형별로 셀 때는 양쪽에 한 번씩, 전체 정서적 대화를 셀 때는 한 번만 들어간다. (출처: [부록 5쪽의 복수 분류 기준](https://assets.claude.com/bd374a9430babc8f165af95c0db9799bdaf64900.pdf#page=5) · [부록 9쪽의 유형 간 중복](https://assets.claude.com/bd374a9430babc8f165af95c0db9799bdaf64900.pdf#page=9))

주제별로 들어가면 분모가 또 달라진다. 코칭 대화 중 직장에서의 번아웃과 피로를 다룬 비율은 1.5%다. 심리치료·상담 대화 중 직장 스트레스와 정신 건강 문제를 다룬 비율은 2.7%다. 둘 다 회사 이야기지만 세부 항목의 정의도, 분모가 되는 대화 묶음도 다르다. 상담 유형에는 상담 기록이나 평가 자료를 작성하는 업무도 관찰됐다. 이 유형에 속한 대화를 전부 누군가 자기 고민을 상담받은 사례로 읽기는 어렵다. (출처: [원문 그림 2와 상담 대화 분석](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#what-topics-do-people-bring-to-claude))

## 사람도 분류하기 어려웠던 지점

이런 대화를 모델이 얼마나 잘 구분했을까? 연구진은 사용자가 공유에 동의한 대화로 분류 결과를 검증했다. 평가자 세 명이 먼저 11건을 따로 읽고 의견이 갈린 사례를 논의했다. 이후 100건에 대해 각자 판정하고 클로드의 판정과 비교했다. (출처: [부록 6쪽의 검증 절차](https://assets.claude.com/bd374a9430babc8f165af95c0db9799bdaf64900.pdf#page=6))

| 비교한 항목 | 사람과 클로드의 판정 일치율 |
| --- | ---: |
| 콘텐츠 작성을 요청했나? | 93.9% |
| 클로드가 이의를 제기하거나 거절했나? | 89.8% |
| 어떤 유형의 정서적 대화인가? | 84.3% |

세 항목 중 대화 유형을 고를 때 판단이 가장 많이 갈렸다. 이직을 두고 동료 얘기를 하다 진로 얘기로 넘어가는 경우를 떠올려 보면 이해가 간다. 표의 수치는 검증용 대화에서 사람과 모델의 판단이 얼마나 겹쳤는지를 보여 준다. (출처: [부록 6쪽의 일치율](https://assets.claude.com/bd374a9430babc8f165af95c0db9799bdaf64900.pdf#page=6))

## 클로드는 얼마나 자주 다른 의견을 냈을까?

연구진이 말하는 **pushback**은 요청을 거절하는 경우보다 범위가 넓다. 가령 “다 내가 망쳤어”라는 말에 “그 일을 혼자 책임져야 하는 상황이었나요?”라고 되묻는 식으로 사용자의 전제에 이의를 제기하는 경우도 포함한다. 예문은 기준을 설명하기 위해 만들었다. (출처: [반론과 거절의 정의](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#when-and-why-does-claude-push-back) · [부록 16쪽의 분류 질문](https://assets.claude.com/bd374a9430babc8f165af95c0db9799bdaf64900.pdf#page=16))

![이의를 제기하거나 요청을 거절한 대화 비율은 말벗 6.0%, 심리치료·상담 4.1%, 대인 관계 조언 3.3%, 코칭 1.1%였다.]({{site.baseurl}}/img/reviews/2025/anthropic-research-support/rate.png)

각 유형에서 반론이나 거절이 한 번이라도 나온 대화의 비율이다. (출처: [원문 그림 3](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#when-and-why-does-claude-push-back))
{: .caption}

코칭의 1.1%를 보고 나머지 98.9%에서는 무조건 맞장구를 쳤다고 결론 내릴 수 있을까? 이 집계에는 애초에 반박할 일이 없는 대화도 들어 있다. 또 스무 번 답하는 동안 딱 한 번 이의를 제기해도 그 대화는 한 건으로 센다. 적절한 순간에 반론을 폈는지 알려면 어떤 요청이 있었고 그때 뭐라고 답했는지까지 봐야 한다.

## 대화가 끝날 무렵, 말투는 어떻게 달라졌을까?

이번에는 사용자가 메시지를 여섯 개 이상 보낸 대화만 골랐다. 사용자가 쓴 처음 세 메시지와 마지막 세 메시지에서 감정을 어떻게 표현했는지 비교했다. 매우 부정적부터 매우 긍정적까지 다섯 단계로 나누고, 점수로는 -1에서 +1까지 같은 간격으로 옮겼다. (출처: [원문 그림 4의 측정 방법](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#how-does-emotional-tone-evolve-during-conversations) · [부록 10쪽](https://assets.claude.com/bd374a9430babc8f165af95c0db9799bdaf64900.pdf#page=10))

![사용자 표현 점수의 평균 변화는 대인 관계 조언 +0.022, 코칭 +0.026, 말벗 +0.040, 심리치료·상담 +0.046이었다.]({{site.baseurl}}/img/reviews/2025/anthropic-research-support/delta.png)

그림 4에서 유형별 대화 수와 평균 변화량을 옮겼다. 원문에는 95% 신뢰구간도 표시돼 있다. (출처: [원문 그림 4](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#how-does-emotional-tone-evolve-during-conversations))
{: .caption}

네 유형의 평균이 모두 조금씩 올랐다. 그런데 부록에서 개별 대화의 변화량을 펼쳐 보면 가장 흔한 값은 0이다. 변화가 없었던 경우가 가장 많고, 점수가 올라간 쪽이 내려간 쪽보다 많았다. (출처: [부록 그림 A3와 분포 설명](https://assets.claude.com/bd374a9430babc8f165af95c0db9799bdaf64900.pdf#page=10))

처음에 친구와 다툰 사람으로 돌아가 보자. “너무 속상해”로 대화를 시작했다가 “내일 점심에 잠깐 얘기하자고 해 볼게”로 끝냈다고 하자. 고민을 설명할 때와 계획을 이야기할 때 쓰는 말부터 다르다. 이 사람은 여전히 속상할 수도 있다.

그래서 이 결과를 읽을 때는 **대화 안에서 표현이 어떻게 바뀌었는지**까지만 보는 게 좋겠다. 다음 날 친구를 만났는지, 마음이 한결 편해졌는지, 이후에도 같은 일로 클로드를 찾았는지는 이 연구에서 추적하지 않았다. (출처: [연구의 한계와 각주 3](https://www.anthropic.com/research/how-people-use-claude-for-support-advice-and-companionship#limitations))
