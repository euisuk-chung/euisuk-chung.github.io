---
type: "Blog Post"
title: "[Anthropic][Economics] (25.11.25) AI가 아껴 준 시간, 어떻게 쟀을까?"
description: "앤트로픽이 Claude 대화 10만 건으로 업무 시간을 추정한 방법과 작업별 시간 절감이 미국 노동생산성에 미칠 영향을 계산한 가정을 살펴본다."
date: "2025-11-25"
tags:
  - "Anthropic"
  - "Claude"
  - "데이터분석"
resource: "https://www.anthropic.com/research/estimating-productivity-gains"
generated:
  by: "process:anthropic-research"
  at: "2026-12-18T00:10:55+09:00"
sources:
  - id: "article-228c70d4-9df8-4183-b18c-d6044a2701b4"
    resource: "https://www.anthropic.com/research/estimating-productivity-gains"
    title: "Estimating AI productivity gains from Claude conversations"
    last_modified: "2026-11-13T22:37:05.596Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-gains/cover.jpg"
---

매주 월요일에 영업 보고서를 만든다고 해 보자. 지점별 파일을 열어 숫자를 모으고 요약을 쓰는 데 보통 100분이 걸린다. 이번 주에는 Claude와 20분 만에 초안을 만들었다. 그런데 지점마다 환불을 매출에서 빼는 기준이 달랐다. 원본을 다시 열어 숫자를 맞추는 데 30분을 더 썼다.

초안까지 걸린 시간만 보면 80%를 아꼈다. 제출까지 따지면 절감률은 50%다. 설명을 위해 만든 예지만, 앤트로픽의 생산성 연구를 읽으면서 내가 가장 궁금했던 대목이기도 하다. **대화 기록만 보고 어디까지를 일한 시간으로 셀 수 있을까?**

## 대화 한 건에 시간을 두 번 묻는다

2025년 11월 앤트로픽의 Alex Tamkin과 Peter McCrory는 Claude.ai에서 Free, Pro, Max 사용자의 익명화된 대화 10만 건을 분석했다. 같은 보고서 작성이라도 5분이면 끝나는 일과 닷새가 걸리는 일이 있다. 업무 이름만 세면 이런 차이가 사라진다. 연구팀은 대화마다 실제로 어떤 일을 맡겼는지 보고 두 가지 시간을 추정했다. 추정도 Claude가 맡았다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/estimating-productivity-gains) · [분석 표본과 방법](https://www.anthropic.com/research/estimating-productivity-gains#estimating-task-length-and-time-savings))

![같은 대화 기록으로 전문가 혼자 일할 때와 Claude의 도움을 받을 때의 소요 시간을 각각 추정하는 도식]({{site.baseurl}}/img/reviews/2025/anthropic-research-gains/clocks.png)

두 추정치 모두 같은 대화에서 출발한다. 비교할 때는 시간 단위를 맞춘다. (출처: [원문 부록의 두 시간 추정 프롬프트](https://www.anthropic.com/research/estimating-productivity-gains#appendix))
{: .caption}

첫 질문은 필요한 배경지식과 도구가 있는 전문가가 혼자 했다면 몇 시간이 걸렸을지다. 두 번째는 사용자가 Claude와 그 일을 하면서 몇 분을 썼을지다. 두 번째 프롬프트에는 답을 읽고 다음 질문을 생각하는 시간, 결과물을 고치는 시간도 들어 있다. 작업과 직접 관련이 있다면 대화 밖에서 코드를 실행하는 시간도 고려하라고 했다. (출처: [전문가 단독 작업과 상호작용 시간 추정](https://www.anthropic.com/research/estimating-productivity-gains#appendix))

시간을 고려하라고 하는 것과 실제로 얼마나 걸렸는지 확인하는 일은 다르다. 영업 보고서로 돌아가 보자. 사용자가 “환불 기준이 다른데 다시 계산해 줘”라고 썼다면 기록에 단서가 남는다. 파일을 내려받은 뒤 직접 고치고 퇴근했다면 그 30분은 대화에 나타나지 않는다. 다른 대화에서 같은 작업을 이어 가도 한 세션만 보고는 전체 시간을 알기 어렵다. (출처: [대화 이후 작업과 여러 세션의 한계](https://www.anthropic.com/research/estimating-productivity-gains#results) · [분석의 한계](https://www.anthropic.com/research/estimating-productivity-gains#limitations))

## 같은 답을 반복하면 정확한 걸까?

연구팀은 먼저 공유에 동의한 사용자의 대화로 질문 표현을 바꿔 봤다. 필요한 기술을 갖춘 직원이라고 물을 때와 해당 분야의 숙련자라고 물을 때 추정이 달라지는지 봤다. 표현마다 대화 1,800건을 분석했고, 추정 시간을 로그로 바꿔 구한 상관계수는 0.89~0.93이었다. 어떤 일이 더 오래 걸릴지에 대한 판단은 꽤 일관됐다. (출처: [질문 표현을 바꾼 검증](https://www.anthropic.com/research/estimating-productivity-gains#estimating-task-length-and-time-savings))

하지만 매번 두 배로 길게 예상해도 두 예측 사이의 상관계수는 높을 수 있다. 그래서 오픈소스 프로젝트의 Jira 이슈 1,000건을 따로 살펴봤다. 개발자가 처음에 예상한 시간과 나중에 기록한 시간이 모두 남아 있는 자료다. 개발자는 코드베이스를 알았고, Claude Sonnet 4.5에는 이슈 제목과 설명만 줬다. 여기에 실제 시간이 딸린 예시 열 개를 추가한 조건도 비교했다. (출처: [소프트웨어 개발 시간 검증, 보고서 8쪽](https://assets.claude.com/e5645986a7ce8fbcc48fa6d2fc67753c87642c30.pdf#page=8))

![Jira 이슈 1천 건에서 개발자와 Claude의 추정치를 기록 시간과 비교한 두 가지 상관계수 표]({{site.baseurl}}/img/reviews/2025/anthropic-research-gains/tickets.png)

예시를 더하자 순위 상관은 낮아졌고 로그 시간의 피어슨 상관은 소폭 높아졌다. (출처: [Jira 검증 결과, 보고서 8쪽](https://assets.claude.com/e5645986a7ce8fbcc48fa6d2fc67753c87642c30.pdf#page=8))
{: .caption}

스피어만 순위 상관은 오래 걸린 일부터 줄을 세웠을 때 순서가 얼마나 비슷한지 본다. 개발자는 0.50, Claude는 0.44, 예시를 받은 Claude는 0.39였다. 소요 시간에 로그를 취한 뒤 피어슨 상관을 구하면 각각 0.67, 0.46, 0.48이다. Claude는 짧은 일을 길게, 긴 일을 짧게 잡는 경향도 보였다. 어느 지표도 “시간을 맞힌 비율”로 읽을 수 없다. 이 검증으로 영업 보고서를 다 쓴 뒤 검수에 들인 시간까지 알아낸 것도 아니다. (출처: [실제 기록과 추정치 비교](https://www.anthropic.com/research/estimating-productivity-gains#estimating-task-length-and-time-savings))

## 대화에서 84%를 아꼈는데 회사에서는?

연구팀은 전체 결과를 요약할 때 약 80%의 시간 절감을 언급한다. 결과 절에서 **대화별 추정 절감률의 중앙값**으로 제시한 수치는 84%다. 업무마다 차이도 컸다. 보고서에서 정보를 모으는 일은 약 95%, 진단 영상을 확인하는 일은 20%로 추정했다. 해당 업무를 Claude에게 맡긴 대화에서 나온 값이다. (출처: [연구 개요](https://www.anthropic.com/research/estimating-productivity-gains#overview) · [업무별 절감률, 보고서 12쪽](https://assets.claude.com/e5645986a7ce8fbcc48fa6d2fc67753c87642c30.pdf#page=12))

한 주에 40시간 일하는 사람이 정보 취합에 2시간을 쓴다고 가정하자. 여기서 95%를 아끼면 114분이 남는다. 일주일 전체로는 4.75%다. 다른 업무 시간이 그대로라는 가정도 필요하다. 줄어든 시간에 동료의 검토가 끝나기를 기다려야 한다면 보고서를 제출하는 시각은 그대로일 수도 있다.

## 미국 노동생산성으로 옮겨 가는 세 단계

연구팀은 대화를 미국 직업 정보망 O*NET의 업무에 연결하고 업무마다 추정 시간의 중앙값을 구했다. 그런 다음 각 업무에서 AI 사용 전후에 시간이 얼마나 달라지는지 로그 차이로 계산했다. 한 직종 안에서는 해당 업무가 차지하는 시간으로, 직종 사이에서는 미국 전체 임금에서 각 직종이 차지하는 비중으로 가중치를 줬다. (출처: [업무 분류와 집계](https://www.anthropic.com/research/estimating-productivity-gains#estimating-task-length-and-time-savings) · [가중치와 계산 방식](https://www.anthropic.com/research/estimating-productivity-gains#results))

| 단계 | 무엇을 반영했나 | 자료 |
| --- | --- | --- |
| 업무 | AI 도움을 받을 때와 혼자 할 때의 시간 차이 | 대화별 추정 시간과 O*NET 업무 분류 |
| 직종 | 그 업무에 쓰는 시간 비중 | Claude의 업무별 시간 배분 추정 |
| 미국 전체 | 직종별 고용 인원과 평균 임금 | 미국 노동통계국의 2024년 5월 OEWS |

![미국 노동생산성 증가분 추정치 연 1.80퍼센트에서 소프트웨어 개발자 기여분 0.34퍼센트포인트가 차지하는 비중을 표시한 그림]({{site.baseurl}}/img/reviews/2025/anthropic-research-gains/share.png)

소프트웨어 개발자의 기여분을 전체 증가분으로 나누면 약 19%다. (출처: [직종별 기여도 표, 보고서 15쪽](https://assets.claude.com/e5645986a7ce8fbcc48fa6d2fc67753c87642c30.pdf#page=15))
{: .caption}

이 계산에서는 대화에 등장하지 않은 업무의 개선폭을 0으로 뒀다. 연구 당시 모델의 성능과 사람의 활용 능력이 그대로이고, 관찰한 업무에 10년에 걸쳐 AI가 전면 도입된다고 가정했다. 이 조건에서 미국 노동생산성이 연간 1.8% 더 높아질 수 있다는 추정이 나왔다. 소프트웨어 개발자가 약 19%를 차지한다는 설명에서 분모는 미국 전체의 추정 증가분이다. 개발자 한 명이 근무 시간의 19%를 아꼈다는 뜻으로 해석하면 분모가 달라진다. (출처: [가정과 직종별 기여도](https://www.anthropic.com/research/estimating-productivity-gains#results) · [직종별 분석, 보고서 17쪽](https://assets.claude.com/e5645986a7ce8fbcc48fa6d2fc67753c87642c30.pdf#page=17))

다음 주에 영업 보고서를 다시 만든다면 초안이 나온 시각과 숫자를 다 확인한 시각을 각각 적어 두고 싶다. 같은 기준으로 완성한 보고서끼리 비교하려면 두 번째 시각까지 필요하다. 그래야 AI 덕분에 빨라진 부분과 여전히 내가 시간을 쓰는 부분을 나눠 볼 수 있다.
