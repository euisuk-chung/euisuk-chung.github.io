---
type: "Blog Post"
title: "[Anthropic][Economics] (25.04.28) 코딩을 맡긴 뒤 개발자는 뭘 할까"
description: "Anthropic이 코딩 관련 대화 50만 건에서 자동화와 협업을 나눈 기준과 개발자가 오류를 확인해 다시 알려 주는 과정의 비중을 살펴본다."
date: "2025-04-28"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/impact-software-development"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T15:17:57+09:00"
sources:
  - id: "article-bbcdbb72-304f-4e66-ae75-db33947b5c44"
    resource: "https://www.anthropic.com/research/impact-software-development"
    title: "Anthropic Economic Index: AI’s impact on software development"
    last_modified: "2026-12-01T13:29:02.900Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-devimpact/cover.jpg"
---

“장바구니에서 상품을 하나씩 지울 수 있게 해 줘.”

Claude가 고친 코드를 실행해 보니 상품은 사라졌는데 결제 금액이 그대로다. “마지막 상품을 지웠는데도 합계가 12,000원으로 남아 있어. 0원이 돼야 해.” 다시 수정을 요청하고 같은 순서로 확인한다.

이렇게 사람이 직접 실행해 보고 오류까지 찾아냈다면, 방금 한 일은 자동화일까, 협업일까?

장바구니는 설명을 위해 만든 예시다. Anthropic의 분류 기준을 적용하면 **구현을 맡기고 실행 결과를 돌려주는 대화도 자동화에 들어간다.** Claude Code 대화의 79%가 자동화였다는 연구 결과를 읽을 때 가장 먼저 확인할 부분이다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/impact-software-development) · [자동화와 협업의 분류 기준](https://www.anthropic.com/research/impact-software-development#how-do-developers-interact-with-claude))

## 같은 장바구니를 두고도 부탁하는 방식이 다르다

연구진은 대화에서 AI가 작업을 맡아 처리하는 경우를 자동화(automation), 사용자가 AI와 함께 작업하거나 도움을 받아 이해를 넓히는 경우를 역량 보완(augmentation)으로 분류했다. 같은 기능을 구현하더라도 사용자가 무엇을 직접 하고 무엇을 맡기는지에 따라 유형이 달라진다. 아래는 원문 첫 번째 그림의 다섯 가지 유형을 장바구니 사례에 대입한 예다. (출처: [대화 유형별 정의](https://www.anthropic.com/research/impact-software-development#how-do-developers-interact-with-claude))

| 구분 | 유형 | 장바구니를 고치는 상황 |
| --- | --- | --- |
| 자동화 | Directive | 삭제 기능을 구현해 달라고 맡기고 별다른 추가 지시 없이 결과를 받는다. |
| 자동화 | Feedback Loop | 코드를 실행한 뒤 합계가 틀린 경우를 알려 주고 다시 고치게 한다. |
| 역량 보완 | Learning | 화면에 표시되는 합계가 왜 바뀌지 않는지 설명을 듣는다. |
| 역량 보완 | Task Iteration | 합계를 저장할지 매번 계산할지 함께 따져 가며 구현을 다듬는다. |
| 역량 보완 | Validation | 직접 작성한 코드에서 빠뜨린 예외 처리가 있는지 검토를 받는다. |

Feedback Loop와 Task Iteration은 둘 다 대화가 길어질 수 있다. 첫 사례에서 사람이 돌려준 정보는 “마지막 상품을 없애도 금액이 남는다”는 실행 결과다. 반면 합계를 어디서 계산할지 두 가지 설계를 비교하고 함께 코드를 다듬는다면 사람이 설계 과정에도 참여한다. 대화가 몇 번 오갔는지만 세서는 이 차이가 보이지 않는다.

## 79%의 분모는 무엇일까

분석 대상은 코딩 관련 대화 50만 건이고, 기간은 2025년 4월 6일부터 13일까지다. 연구진은 Claude.ai와 Claude Code에서 처음에 같은 수로 표본을 뽑았다. Claude.ai에서는 Claude를 이용해 코딩 관련 대화를 골랐다. 두 서비스를 합쳐 집계할 때는 필요에 따라 양쪽의 가중치를 다시 절반씩 맞췄다. 주제와 작업 방식은 대화에서 개인을 식별할 수 없는 형태로 정보를 추출해 분류했다. (출처: [분석 방법](https://www.anthropic.com/research/impact-software-development#how-we-analyzed-conversations-on-claude-code-and-claudeai) · [표본 구성과 가중치](https://www.anthropic.com/research/impact-software-development#footnote-1))

표본에는 Claude.ai의 Free와 Pro, Anthropic의 자체 API로 구동한 Claude Code 세션이 들어갔다. Team과 Enterprise 플랜, 별도의 API 사용은 제외했다. 따라서 여기서 79%는 **분석한 Claude Code 대화 가운데 자동화로 분류한 비율**이다. 개발자가 일한 시간 중 얼마를 줄였는지, 전체 코드 중 얼마나 많은 줄을 AI가 썼는지는 이 수치로 알 수 없다. (출처: [표본 범위](https://www.anthropic.com/research/impact-software-development#footnote-1) · [연구의 한계](https://www.anthropic.com/research/impact-software-development#limitations))

![Claude.ai와 Claude Code 각각의 코딩 대화에서 바로 맡긴 경우와 결과를 돌려준 경우가 차지하는 비율]({{site.baseurl}}/img/reviews/2025/anthropic-research-devimpact/patterns.png)

각 서비스의 코딩 대화 전체를 기준으로 자동화 두 유형을 비교했다. (출처: [원문 첫 번째 그림을 바탕으로 재구성](https://www.anthropic.com/research/impact-software-development#how-do-developers-interact-with-claude))
{: .caption}

Claude Code에서는 Directive가 43.8%, Feedback Loop가 35.8%였다. Claude.ai에서는 각각 27.5%, 21.3%였다. 두 유형 모두 Claude Code에서 비중이 컸다. 특히 Claude Code에서 오간 대화 세 건 중 한 건 이상이 실행 결과를 돌려주며 작업을 맡긴 경우였다는 점이 눈에 들어온다. (출처: [서비스별 대화 유형](https://www.anthropic.com/research/impact-software-development#how-do-developers-interact-with-claude))

한 가지 주의할 점이 있다. 원문 요약은 Claude Code의 자동화 비율을 79%로 제시하지만 그림의 두 값을 더하면 79.6%다. 원문에는 이 차이가 생긴 이유가 설명돼 있지 않다. 여기서는 요약 수치와 그림의 세부 수치를 구분해 적었다. (출처: [본문과 첫 번째 그림](https://www.anthropic.com/research/impact-software-development#how-do-developers-interact-with-claude))

## Claude.ai 안에서만 비교하면 어떨까

두 서비스를 비교하면 사용하는 사람도, 도구에 맡기려는 일도 달라질 수 있다. 원문 부록에서는 Claude.ai 하나로 범위를 좁혀 소프트웨어 관련 대화와 그 밖의 대화를 비교했다. 이번에는 단번에 일을 맡기는 비율이 오히려 소프트웨어 쪽에서 낮았다. (출처: [원문 부록](https://www.anthropic.com/research/impact-software-development#appendix))

![Claude.ai의 소프트웨어 관련 대화는 다른 대화보다 Directive가 11.2%포인트 낮고 Feedback Loop가 18.3%포인트 높았다]({{site.baseurl}}/img/reviews/2025/anthropic-research-devimpact/contrast.png)

같은 서비스 안에서 작업 종류에 따라 자동화 비율이 어떻게 달라지는지 비교했다. (출처: [원문 부록 표를 바탕으로 재구성](https://www.anthropic.com/research/impact-software-development#appendix))
{: .caption}

소프트웨어 관련 대화에서 Directive는 27.5%로 다른 대화의 38.7%보다 11.2%포인트 낮았다. 반대로 Feedback Loop는 21.3%로 다른 대화의 3.0%보다 18.3%포인트 높았다. 두 차이를 합치면 자동화 비율이 왜 41.7%에서 48.8%로 7.1%포인트 높아지는지 설명된다. 코딩 쪽의 차이를 만든 건 **사람이 실행 결과를 다시 알려 주는 유형**이었다. (출처: [소프트웨어와 그 밖의 작업 비교](https://www.anthropic.com/research/impact-software-development#appendix))

## 어떤 작업을 맡겼을까

두 서비스에 같은 가중치를 줬을 때 UI·UX 컴포넌트 개발이 12%, 웹·모바일 앱 개발이 8%를 차지했다. 언어별로는 JavaScript와 TypeScript를 합쳐 31%, HTML과 CSS를 합쳐 28%였다. Claude.ai의 Artifacts가 HTML을 쓰기 때문에 HTML 비중은 다소 높게 잡혔을 수 있다. 화면을 만드는 작업이 자주 등장한다는 관찰과 특정 직무가 얼마나 줄어들 것이라는 전망 사이에는 아직 거리가 있다. (출처: [개발 작업과 언어별 분포](https://www.anthropic.com/research/impact-software-development#what-are-developers-building-with-claude) · [Artifacts에 관한 주석](https://www.anthropic.com/research/impact-software-development#footnote-2))

프로젝트 유형도 대화 내용으로 추정했다. 원문 그래프에서 스타트업 업무는 Claude Code 32.9%, Claude.ai 13.1%다. 기업 업무는 각각 23.8%, 25.9%로 표시돼 있다. 원문 첫머리에는 Claude Code의 기업 업무 비중이 13%라고 적혀 있어 뒤의 본문 및 그래프와 맞지 않는다. 위 수치는 항목과 서비스가 모두 표시된 그래프를 따랐다. (출처: [원문 요약](https://www.anthropic.com/research/impact-software-development) · [프로젝트 유형별 그래프와 본문](https://www.anthropic.com/research/impact-software-development#who-is-using-claude-for-coding))

여기서 기업 업무 비중을 기업의 도입률로 읽기는 어렵다. 소속을 직접 조사한 자료가 아니고, Claude.ai의 기업용 플랜도 빠져 있다. 프로젝트 유형을 구분하지 못한 대화도 Claude.ai에서 5%, Claude Code에서 2%를 제외한 뒤 나머지를 기준으로 비율을 다시 계산했다. (출처: [분류의 한계](https://www.anthropic.com/research/impact-software-development#limitations) · [기업용 플랜에 관한 주석](https://www.anthropic.com/research/impact-software-development#footnote-3))

장바구니 사례로 돌아가 보자. 대화 기록에는 “합계가 그대로다”라는 말과 Claude가 다시 고친 코드가 남는다. 그 코드가 테스트를 통과했는지, 결국 서비스에 반영됐는지, 개발자가 검토하는 데 몇 분이 걸렸는지는 별도로 확인해야 한다. 이 연구에서 관찰한 건 개발자가 어떤 일을 어떤 방식으로 맡겼는지까지다. (출처: [분석 범위와 한계](https://www.anthropic.com/research/impact-software-development#limitations))
