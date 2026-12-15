---
type: "Blog Post"
title: "[Anthropic][Uncategorized] (26.12.15) 에이전트 100개는 10개보다 얼마나 빠를까?"
description: "Anthropic의 내부 과제 14개에서 에이전트 팀 규모에 따라 같은 점수에 도달하는 시간과 출력 토큰 수가 어떻게 달라졌는지 살펴본다."
date: "2026-12-15"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/institute/scaling-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T18:21:51+09:00"
sources:
  - id: "d97be18a-0a83-448c-b265-0be44d82e0e5"
    resource: "https://www.anthropic.com/institute/scaling-agents"
    title: "Evidence from scaling agents at Anthropic"
    last_modified: "2026-12-15T07:39:58.272Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-scaling/cover.jpg"
---

마감이 오늘 저녁인 작업에 에이전트 10개를 붙였다. 지금이라도 90개를 더 띄우면 저녁 전에 끝낼 수 있을까?

Anthropic의 내부 실험에서 답을 찾아보니, 의외로 먼저 정해야 할 게 있었다. **어디까지 하면 끝났다고 볼 것인가?** 같은 실험에서 목표를 낮게 잡았을 때는 에이전트 100개를 쓴 팀이 약 4.2배 빨랐고, 목표를 높여 잡으니 약 10배 빨랐다. (출처: [보고서 15쪽 그림 11](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf#page=15))

2026년 12월 15일 The Anthropic Institute가 공개한 글은 3월부터 10월까지의 사내 사용 기록과 별도로 설계한 실험을 함께 다룬다. 그중에서도 팀 규모를 정할 때 도움이 될 만한 그림 세 장을 골랐다. (출처: [Anthropic Research 원문](https://www.anthropic.com/institute/scaling-agents) · [팀 규모를 바꾼 통제 실험](https://www.anthropic.com/institute/scaling-agents#how-agent-teams-scale-in-controlled-settings-of-ai-rd-and-science))

## 에이전트가 바빠진 이유

10월에 Anthropic이 가장 많이 사용한 사내 플랫폼에서는 한 번에 약 4만 3천 개의 에이전트가 돌아갔다. 같은 프로젝트에서 10개 이상이 함께 일한 에이전트의 비중은 3월 1%에서 10월 72%로 늘었다. 직원 한 명이 에이전트 수십 개와 일일이 대화했을까? 보통 사람은 팀을 조율하는 에이전트 하나에 요청을 전달하고, 에이전트들끼리 세부 작업을 주고받았다. (출처: [사내 에이전트 사용 기록과 그림 3·4](https://www.anthropic.com/institute/scaling-agents#agents-at-work-at-anthropic))

그런데 평소보다 처리가 느려진 팀을 들여다본 엔지니어가 있었다. 간단한 명령 하나에도 계획서를 쓰고 예행연습을 하고 결과 보고를 남기는 절차가 생겼다. 이 팀은 하루 동안 다른 에이전트에게 **61,435번**이나 허가를 요청했다. 서류 처리를 맡기려고 에이전트를 11개 더 불러왔다. 메시지 수를 생산성 지표로 썼다면 이 팀이 꽤 일을 잘한다고 생각했을지도 모른다. (출처: [에이전트 간 협업과 승인 요청 사례](https://www.anthropic.com/institute/scaling-agents#agents-are-working-alongside-people))

## 그림 9를 세로로 읽을 때와 가로로 읽을 때

이번에는 목표가 명확한 일을 보자. 모델을 학습할 때 같은 계산을 수없이 반복하니 한 스텝만 빨라져도 전체 학습 시간을 아낄 수 있다. 연구진은 Claude Mythos 5를 쓰는 다섯 팀에 학습 스텝을 최적화하는 일을 세 시간씩 맡겼다. 에이전트들은 설정을 바꾸거나 중복 연산을 걷어 내고, 동료가 찾은 방법 위에 다른 아이디어를 더했다. (출처: [학습 스텝 최적화 실험](https://www.anthropic.com/institute/scaling-agents#how-agent-teams-scale-in-controlled-settings-of-ai-rd-and-science))

![세 시간 뒤 학습 스텝의 속도는 에이전트 5개일 때 기존의 약 1.5배, 20개일 때 약 1.9배였다]({{site.baseurl}}/img/reviews/2026/anthropic-research-scaling/step.png)

다섯 팀 중 두 팀의 결과를 원래 학습 속도와 비교했다. (출처: [보고서 12쪽 그림 9](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf#page=12))
{: .caption}

원문 그래프의 가로축은 에이전트가 코드를 고치는 데 쓴 시간이고, 세로축은 고친 코드를 실행했을 때의 학습 속도다. 둘 다 시간과 관련이 있어 헷갈리기 쉽다.

- **세 시간 시점에 세로로 읽으면** 에이전트 5개가 고친 코드는 원래보다 약 1.5배, 20개가 고친 코드는 약 1.9배 빠르다.
- **1.5배 높이에서 가로로 읽으면** 20개를 쓴 쪽이 그 수준에 이르는 데 걸린 시간은 5개를 쓴 쪽의 절반 정도다.

연구진은 두 번째 질문에 답하기 위해 *team scaling factor*를 썼다. 팀을 얼마나 키웠을 때 목표에 도달하는 속도가 얼마나 빨라졌는지를 나타내는 지수다. 이 예에서는 에이전트 수를 4배로 늘려 약 2배 빠르게 목표에 도달했다. 4의 제곱근이 2이므로 지수는 약 0.5다. 1에 가까우면 규모를 늘린 만큼 속도가 오르고, 0에 가까우면 규모를 키워도 얻는 게 적다. (출처: [연구진의 지수 정의와 계산 예시](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf#page=13))

## 같은 분야의 과제끼리도 차이가 컸다

다음 실험에서는 Claude Fable 5.2로 내부 과제 14개를 풀었다. 세 팀이 쓸 수 있는 시간을 아래와 같이 정했다. 에이전트 수와 실행 시간을 곱하면 모두 1,800 에이전트·시간이다. (출처: [그림 10의 실험 조건](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf#page=14))

| 에이전트 수 | 팀에 주어진 시간 | 합산 시간 |
| ---: | ---: | ---: |
| 10개 | 180시간 | 1,800시간 |
| 30개 | 60시간 | 1,800시간 |
| 100개 | 18시간 | 1,800시간 |

먼저 에이전트 10개가 **18시간 시점**에 얻은 점수를 확인한다. 각 팀이 그 점수의 95%에 언제 도달했는지를 재서 과제별 지수를 추정했다. 작은 팀에 허용한 180시간을 전부 쓴 뒤의 점수와 혼동하기 쉬운 부분이다. (출처: [과제별 기준 점수와 추정 방법](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf#page=14))

![수학 증명 두 과제의 지수는 0.90과 0.87이고 소프트웨어 구축 네 과제는 0.38부터 0.69까지 분포한다]({{site.baseurl}}/img/reviews/2026/anthropic-research-scaling/factor.png)

과제 14개의 지수를 분야별로 모았다. 숫자 하나가 과제 하나다. (출처: [보고서 14쪽 그림 10](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf#page=14))
{: .caption}

예를 들어 서로 다른 모듈의 처리 속도를 따로 재는 일이라면 누가 먼저 끝나든 결과를 모을 수 있다. 반면 한 사람이 데이터 형식을 정해야 나머지 작업이 시작된다면, 그 결정이 나기 전까지는 일손을 더 보태도 기다릴 수밖에 없다. 내가 팀을 구성한다면 ‘소프트웨어 개발’이라는 분류보다 **앞선 작업의 결과를 기다리지 않고 시작할 수 있는 일이 몇 개인지**부터 세어 볼 것 같다.

## 그림 11의 95%는 분모가 다르다

여기서부터는 **에이전트 100개가 18시간 동안 얻은 최종 점수**가 기준이다. 그림 11은 과제 14개의 결과를 평균 내고, 그 기준의 절반과 95%에 도달할 때까지 걸린 시간과 사용한 출력 토큰 수를 보여 준다. 원문 왼쪽과 오른쪽 그래프의 가로축은 모두 로그 눈금이다. 아래에는 그래프에 표시된 배수를 그대로 옮겼다. (출처: [시간과 출력 토큰 비교](https://www.anthropic.com/institute/scaling-agents#how-agent-teams-scale-in-controlled-settings-of-ai-rd-and-science))

![목표 50%에서 100개를 쓴 팀은 4.2배 빠르고 출력 토큰은 2.5배, 목표 95%에서는 10배 빠르고 출력 토큰은 1.14배였다]({{site.baseurl}}/img/reviews/2026/anthropic-research-scaling/targets.png)

에이전트를 10개에서 100개로 늘렸을 때의 도달 속도와 출력 토큰 수다. (출처: [보고서 15쪽 그림 11](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf#page=15))
{: .caption}

아까 저녁 마감 얘기로 돌아가 보자. 가령 작은 팀이 어떤 목표에 도달하는 데 10시간을 쓰고 출력 토큰을 100만 개 썼다고 하자. 여기에 두 번째 행의 배수를 대입하면 큰 팀은 1시간에 도달하고 출력 토큰은 114만 개를 쓴다. **9시간을 앞당기기 위해 출력 토큰 14만 개를 더 쓸지** 판단하는 문제로 바뀐다. 이 숫자는 배수의 의미를 설명하기 위해 넣은 가상 예시다. 입력 토큰이나 도구 사용료까지 포함한 청구액은 이 표만으로 계산할 수 없다.

왜 초반에는 차이가 덜 났을까? 연구진은 문제를 읽고 일을 나누고 공통으로 쓸 코드를 준비하는 시간이 필요하다는 가설을 제시한다. 이 과정이 끝나야 여러 시도를 동시에 진행할 수 있다는 설명이다. 실제로 수학 증명 과제에서는 에이전트들이 아직 증명하지 못한 보조정리를 공동 작업 목록에 올리고 필요한 일감을 가져가는 방식으로 중복을 줄였다. (출처: [초기 준비 시간에 대한 해석과 보조정리 대기열 사례](https://www.anthropic.com/institute/scaling-agents#how-agent-teams-scale-in-controlled-settings-of-ai-rd-and-science))

한 가지가 더 남는다. 이 실험에서는 처음부터 규모가 다른 팀을 출발시켰다. 이미 돌아가는 팀에 90개를 뒤늦게 합류시키면 진행 상황을 공유하는 시간도 들 것이다. 그때도 같은 배수가 나올지는 이 결과만으로 알 수 없다. (출처: [팀별 실행 조건](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf#page=15))

내가 다음에 이 실험을 해 본다면 먼저 통과해야 할 테스트를 고르고, 작은 팀과 큰 팀이 그 테스트를 **처음 통과한 시각**을 기록하겠다. 그때까지 쓴 토큰 수와 사람이 판단을 내려야 해서 멈춘 시간도 같이 적어 두면, 다음번에 에이전트를 늘릴지 아니면 작업 순서부터 바꿀지 결정하기가 한결 쉬울 것이다.
