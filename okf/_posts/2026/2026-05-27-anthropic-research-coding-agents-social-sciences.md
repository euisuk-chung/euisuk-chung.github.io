---
type: "Blog Post"
title: "[Anthropic][Economics] (26.05.27) 사회과학자의 코딩 에이전트 도입은 어디까지 왔나"
description: "사회과학자 1,260명 조사에서 일반 챗봇과 코딩 에이전트 도입률, 연구 산출량의 연관성을 구분합니다."
date: "2026-05-27"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/coding-agents-social-sciences"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-3be8c04c-4e55-4d88-b83c-cea68bc7e418"
    resource: "https://www.anthropic.com/research/coding-agents-social-sciences"
    title: "Coding agents in the social sciences"
    last_modified: "2026-11-18T17:12:33.279Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-social/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-coding-agents-social-sciences/"
---

설문 데이터에서 무응답을 빼고 평균을 구하려고 합니다. 한 연구자는 챗봇에 코드를 물어본 뒤 직접 실행합니다. 다른 연구자는 Claude Code에 파일을 읽고 분석까지 해 달라고 매주 세 번씩 요청합니다. 둘 다 코딩에 AI를 썼지만, 앤스로픽이 발표한 설문에서 코딩 에이전트 정기 사용자로 집계될 사람은 두 번째 연구자입니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/coding-agents-social-sciences))

## 챗봇 사용과 코딩 에이전트 사용을 나눠 물었습니다

연구진은 2026년 2월 20일부터 3월 24일까지 미국과 캐나다에서 정량 자료를 다루는 사회과학자를 중심으로 설문을 진행했습니다. 참여 조건을 충족하고 설문을 끝까지 작성한 1,260명이 분석 대상입니다. 모집할 때 Claude Max 계정을 제공하는 실험에 참여할 기회가 있다고 알렸습니다. AI에 관심이 많은 사람이 더 적극적으로 응답했을 수 있어 이 비율을 사회과학자 전체에 적용하기는 어렵습니다. (출처: [조사 대상과 모집 방식](https://www.anthropic.com/research/coding-agents-social-sciences#a-new-survey-on-ai-coding-agent-use-among-quantitative-social-scientists) · [부록 2쪽](https://assets.claude.com/403415e54964751190003985896630e56829e797.pdf#page=2))

연구에 생성형 AI를 **써 본 적이 있는지** 물었을 때는 81%가 그렇다고 답했습니다. 코딩 에이전트는 질문이 더 구체적이었습니다. 명령줄에 통합된 코딩 도구를 **일주일에 한 번보다 자주** 쓰는지 묻고, 후속 문항에서 사용한 제품까지 확인했습니다. 이 조건을 충족한 응답자는 약 다섯 명 중 한 명이었습니다. 81%에서 20%를 뺀 값을 에이전트 도입을 포기한 비율로 읽을 수 없는 이유입니다. (출처: [사용 빈도와 도구 확인 문항](https://www.anthropic.com/research/coding-agents-social-sciences#coding-agents-havent-reached-most-social-scientists))

## 경제학과 사회학에서 얼마나 달랐나

![경제학·정치학·사회학·교육학의 생성형 AI 사용 경험과 코딩 에이전트 정기 사용률](/img/reviews/2026/anthropic-research-social/field.png)

분야별 응답자 수와 두 사용률을 그림 1에서 발췌했습니다. (출처: [Anthropic 그림 1](https://www.anthropic.com/research/coding-agents-social-sciences#coding-agents-havent-reached-most-social-scientists))
{: .caption}

원문 본문과 그림 1에 숫자가 조금 다르게 적혀 있습니다. 전체 정기 사용률은 본문에 20%, 그림의 기준선에 19%로 나옵니다. 경제학은 본문이 39%, 그림이 38%입니다. 차이가 생긴 이유는 명시돼 있지 않아 여기서는 분야별 비교에 그림의 표시값을 썼습니다. (출처: [그림 1과 바로 아래 설명](https://www.anthropic.com/research/coding-agents-social-sciences#coding-agents-havent-reached-most-social-scientists))

경제학과 사회학을 비교하면 생성형 AI를 써 본 비율은 91%와 78%로 13%포인트 차이가 납니다. 코딩 에이전트를 정기적으로 쓴 비율은 38%와 11%로 격차가 27%포인트까지 벌어집니다. 교육학은 정기 사용률이 4%였지만 응답자가 45명이라 소수의 응답만 달라져도 비율이 크게 움직입니다. (출처: [분야별 표본과 사용률](https://www.anthropic.com/research/coding-agents-social-sciences#coding-agents-havent-reached-most-social-scientists))

경력별로는 박사과정 27%, 박사후연구원 28%, 조교수 19%, 부교수 12%, 정교수 9%였습니다. 이 수치는 여러 경력 단계에 있는 사람들을 같은 시기에 조사한 결과입니다. 박사과정 때 에이전트를 쓰던 사람이 정교수가 되면서 사용을 줄였다는 뜻은 아닙니다. (출처: [경력별 사용률 그림 2](https://www.anthropic.com/research/coding-agents-social-sciences#coding-agents-havent-reached-most-social-scientists))

소속 기관을 기준으로 봐도 격차가 보입니다. 연구진이 Nature Index를 기준으로 나눈 미국·캐나다 상위 25개 기관에서는 24%, 그 밖의 기관에서는 17%가 정기 사용자였습니다. 차이는 7%포인트입니다. 17%를 기준으로 7%포인트가 얼마나 큰지 계산하면 약 41%입니다. 원문 요약의 ‘약 40% 더 높다’는 표현이 가리키는 비교입니다. (출처: [기관별 비교 그림 3](https://www.anthropic.com/research/coding-agents-social-sciences#adoption-is-highly-uneven) · [부록의 기관 분류](https://assets.claude.com/403415e54964751190003985896630e56829e797.pdf#page=3))

## 분석 코드와 논문 초안 중 어디에 더 많이 썼나

![코딩 에이전트 정기 사용자와 나머지 AI 사용자가 코드 작성, 문장 수정, 연구 방법 상담, 초안 작성에 AI를 쓴 비율](/img/reviews/2026/anthropic-research-social/use.png)

연구에 AI를 쓴 두 집단의 복수 응답에서 네 항목을 골랐습니다. (출처: [Anthropic 그림 4 왼쪽 패널](https://www.anthropic.com/research/coding-agents-social-sciences#researchers-mainly-use-ai-to-code-and-edit-not-write))
{: .caption}

코딩 에이전트를 정기적으로 쓰지 않는 AI 사용자 중에도 77%는 AI로 코드를 작성한 경험이 있었습니다. 첫 예시에서 챗봇에 코드를 물어본 연구자가 여기에 속합니다. 정기 사용자 쪽은 이 비율이 97%였습니다. 이 집단에서도 문장을 다듬는 데 AI를 쓴 비율은 87%, 글 초안을 쓰는 데 활용한 비율은 54%로 차이가 났습니다. 설문은 각 작업에 AI를 썼는지 물었습니다. 정기 사용자라고 해서 모든 작업을 코딩 에이전트에 맡겼다고 볼 수는 없습니다. (출처: [연구 작업별 AI 활용 문항](https://www.anthropic.com/research/coding-agents-social-sciences#researchers-mainly-use-ai-to-code-and-edit-not-write))

## 조기 도입과 산출량 사이의 연관성

연구진은 응답자들에게 설문 직전 6개월 동안 새로 시작한 실증 연구, 공개한 워킹페이퍼, 학술지에 투고한 논문 등의 건수를 물었습니다. 워킹페이퍼는 동료들이 읽고 의견을 줄 수 있도록 공개하는 연구 원고입니다. 학술지에 정식으로 심사를 요청하는 일과는 구분해서 셌습니다. (출처: [연구 단계별 산출량 조사](https://www.anthropic.com/research/coding-agents-social-sciences#coding-agent-users-are-posting-more-working-papers-and-sending-out-more-grant-proposals-but-not-submitting-more-to-journals))

어떤 분야에서는 워킹페이퍼를 활발하게 공개하고, 다른 분야에서는 곧바로 학술지에 보내는 일이 흔할 수 있습니다. 연구진은 분야와 경력 단계, 설문에 답한 주차를 회귀분석으로 보정했습니다. 이렇게 구한 두 집단의 평균 건수 차이를 정기 사용자가 아닌 집단의 평균으로 나눴습니다. 가령 비교 집단이 평균 두 편을 공개했고 보정한 차이가 한 편이라면 그래프에는 50%로 표시됩니다. (출처: [부록 4쪽의 회귀모형과 계산 방식](https://assets.claude.com/403415e54964751190003985896630e56829e797.pdf#page=4))

![워킹페이퍼 공개는 73%, 연구비 신청은 33% 많았으며 학술지 신규 투고와 재투고의 신뢰구간은 0을 포함한다](/img/reviews/2026/anthropic-research-social/outputs.png)

그림 5의 다섯 항목을 다시 그렸습니다. 가로선은 원문 눈금에서 읽은 95% 신뢰구간의 근삿값입니다. (출처: [Anthropic 그림 5](https://www.anthropic.com/research/coding-agents-social-sciences#coding-agent-users-are-posting-more-working-papers-and-sending-out-more-grant-proposals-but-not-submitting-more-to-journals))
{: .caption}

정기 사용자 쪽에서 실증 연구 시작 건수는 9%, 연구비 신청은 33%, 워킹페이퍼 공개는 73% 많았습니다. 특히 워킹페이퍼는 추정치가 크고 신뢰구간도 넓습니다. 반면 학술지 신규 투고는 3% 많고 재투고는 6% 적었는데, 두 항목 모두 95% 신뢰구간이 0을 포함했습니다. 학술지 투고가 늘었다고 결론 내릴 만한 근거는 약했습니다. (출처: [그림 5의 조정 추정치와 신뢰구간](https://www.anthropic.com/research/coding-agents-social-sciences#coding-agent-users-are-posting-more-working-papers-and-sending-out-more-grant-proposals-but-not-submitting-more-to-journals))

73%는 같은 사람이 에이전트를 도입하기 전후에 얼마나 더 썼는지를 나타내지 않습니다. 코딩 시간이 줄어 원고를 일찍 공개했을 수도 있고, 원래 여러 연구를 동시에 진행하던 사람이 도구를 먼저 도입했을 수도 있습니다. 이 설문은 원고의 질도 평가하지 않았습니다. 12월에 발표한 후속 연구에서는 아직 도입하지 않은 연구자 중 일부에게 Claude Code 이용 기회를 무작위로 배정해 비교했습니다. (출처: [기초 설문의 한계](https://www.anthropic.com/research/coding-agents-social-sciences#discussion) · [12월 후속 무작위 실험](https://www.anthropic.com/research/social-science-rct))

마지막 두 문항에서는 논문 생산성에 대한 기대와 사회과학 전체에 미칠 영향에 대한 기대를 각각 10점 척도로 물었습니다. 응답자의 70%가 논문 생산성 쪽에 더 높은 점수를 줬습니다. 이 결과를 읽을 때도 첫 질문처럼 무엇을 물었는지 구분해야 합니다. 논문을 쓰는 일이 더 수월해질 것으로 기대하더라도 그만큼 연구 분야 전체가 나아질지에는 말을 아낄 수 있습니다. (출처: [두 기대를 비교한 그림 6과 본문](https://www.anthropic.com/research/coding-agents-social-sciences#researchers-expect-ai-tools-to-raise-productivity-but-are-less-confident-that-they-will-improve-social-science-overall))
