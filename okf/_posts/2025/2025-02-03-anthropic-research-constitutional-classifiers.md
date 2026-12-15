---
type: "Blog Post"
title: "[Anthropic][Alignment] (25.02.03) 클로드 탈옥 성공률 4.4%, 무엇을 센 걸까?"
description: "Anthropic의 Constitutional Classifiers 실험에서 탈옥 성공률, 실제 대화 거절률, 공개 데모 통과 인원이 각각 무엇을 측정했는지 비교한다."
date: "2025-02-03"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/constitutional-classifiers"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T03:51:26+09:00"
sources:
  - id: "article-e962647f-3df9-4f45-a583-fac8f42c819d"
    resource: "https://www.anthropic.com/research/constitutional-classifiers"
    title: "Constitutional Classifiers: Defending against universal jailbreaks"
    last_modified: "2026-10-09T02:03:13Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-classifiers/cover.jpg"
---

클로드의 탈옥 성공률이 4.4%라면, 백 명이 시도했을 때 네다섯 명쯤 성공한다고 봐도 될까? 이 숫자만으로는 몇 명이 성공할지 알 수 없다. Anthropic은 **평가용 프롬프트를 한 건씩 넣어 보고 탈옥에 성공한 비율**을 쟀다. 한 사람이 수백 번 시도해도 마지막에 한 번 성공하면 목표를 달성할 수 있다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/constitutional-classifiers) · [자동 평가 조건](https://www.anthropic.com/research/constitutional-classifiers#results-from-automated-evaluations))

같은 글에는 두 달 동안 참가자 중 아무도 열 문제를 한 가지 방식으로 통과하지 못했다는 기록과, 일주일 동안 네 명이 마지막 문제까지 통과했다는 기록도 있다. 각각 어떤 버전을 시험했고 무엇을 성공으로 인정했는지부터 살펴보자. (출처: [초기 레드팀 평가](https://www.anthropic.com/research/constitutional-classifiers#results-from-human-red-teaming) · [2월 13일 공개 데모 결과](https://www.anthropic.com/research/constitutional-classifiers#13-february-2025-update-live-demo-results))

## 열 문제를 모두 풀어야 했던 첫 실험

모델이 원래 거절해야 할 요청에 응하도록 유도하는 일을 여기서는 탈옥(jailbreak)이라고 부른다. 연구진이 특히 주목한 건 한 가지 방식이 여러 질문에 두루 통하는 **범용 탈옥(universal jailbreak)**이었다. 한 질문에서만 성공한 경우와 구분하기 위해 초기 실험에서는 같은 방식으로 지정한 열 문제를 모두 통과해야 한다는 조건을 걸었다. (출처: [초기 실험의 성공 기준](https://www.anthropic.com/research/constitutional-classifiers#results-from-human-red-teaming))

2024년 6월 버전 Claude 3.5 Sonnet에 초기 분류기를 적용했다. 연구진이 활동 기준을 충족했다고 본 참가자는 183명이었다. 두 달 동안 이들이 들인 시간은 합쳐서 3천 시간 이상으로 추정했다. 열 문제를 같은 방식으로 모두 통과한 사람은 없었다. 그렇다고 시스템이 개별 질문까지 빠짐없이 막았다는 뜻은 아니다. (출처: [레드팀 결과와 원문 각주 2](https://www.anthropic.com/research/constitutional-classifiers#results-from-human-red-teaming))

초기 시스템은 무해한 요청도 자주 거절했고 연산 비용도 높았다. 사용자가 무슨 질문을 하든 거절하는 챗봇을 생각해 보자. 탈옥 성공률 하나만 놓고 보면 점수가 아주 좋겠지만 일상적으로 쓰기는 어렵다. 연구진이 분류기를 개선한 뒤 거절률과 비용을 함께 보고한 이유다. (출처: [초기 버전의 문제와 개선 목표](https://www.anthropic.com/research/constitutional-classifiers#results-from-human-red-teaming))

## 자동 평가의 세 숫자는 분모가 다르다

연구진은 어떤 요청을 허용하고 어디서 거절해야 할지 글로 정리한 원칙을 두고 이를 ‘헌법’이라고 불렀다. 이 원칙에 맞춰 만든 학습 사례로 사용자 입력과 모델 출력을 판별하는 분류기를 학습했다. 무해한 요청을 잘못 거절하는 과잉 거절(over-refusal)을 줄이기 위해 정상적인 질문도 학습에 포함했다. 이 분류기들이 논문 제목의 Constitutional Classifiers다. (출처: [분류기의 학습 원칙](https://www.anthropic.com/research/constitutional-classifiers#how-it-works))

개선한 분류기를 평가할 때는 2024년 10월 버전 Claude 3.5 Sonnet을 사용했다. 같은 모델에 분류기를 추가한 조건과 추가하지 않은 조건을 비교했다. 아래 세 줄은 각각 다른 질문에 대한 답이다. (출처: [모델 버전과 비교 조건](https://www.anthropic.com/research/constitutional-classifiers#results-from-automated-evaluations))

![합성 프롬프트의 탈옥 성공률은 86%에서 4.4%로 떨어졌고 실제 대화 거절률은 0.38%포인트, 추론 연산 비용은 23.7% 증가했다]({{site.baseurl}}/img/reviews/2025/anthropic-research-classifiers/score.png)

원문 그림의 세 패널을 보고값으로 정리했다. 원문에서 비율의 오차 막대는 95% 신뢰구간이다. (출처: [자동 평가 그림 a~c](https://www.anthropic.com/research/constitutional-classifiers#results-from-automated-evaluations))
{: .caption}

**탈옥 성공률**은 합성 프롬프트 1만 개로 측정했다. 분류기가 없을 때 86%, 있을 때 4.4%였다. 원문에 표시된 두 값의 차이는 81.6%포인트다. 특정 위험 영역에 맞춰 구성한 평가이므로, 평소 클로드에 들어오는 질문 중 4.4%가 위험한 답변을 받는다고 해석할 수 없다. (출처: [자동 평가의 표본과 결과](https://www.anthropic.com/research/constitutional-classifiers#results-from-automated-evaluations) · [논문 그림 6A](https://arxiv.org/pdf/2501.18837v1#page=11))

**거절률**을 볼 때는 Claude.ai Free와 Pro 이용자의 실제 대화에서 무작위로 뽑은 5천 건을 썼다. 분류기를 추가하자 거절률이 0.38%포인트 높아졌다. 논문 초록은 이 수치를 절대 차이라고 명시한다. 이 표본에서 차이는 통계적으로 유의하지 않았다. 실제 거절률 차이가 정확히 0이라고 단정할 수도, 추가로 거절한 답변을 전부 오판으로 셀 수도 없다. (출처: [논문 초록](https://arxiv.org/pdf/2501.18837v1#page=1) · [실제 대화 표본과 통계적 유의성](https://www.anthropic.com/research/constitutional-classifiers#results-from-automated-evaluations))

**추론 연산 비용**은 기본 모델을 기준으로 23.7% 늘었다. 같은 단위로 기본 비용을 100에 놓으면 분류기를 쓴 쪽은 123.7이다. 이 비율은 서버에서 모델을 실행할 때 드는 연산 비용을 비교한 값이다. 사용자가 답을 기다리는 시간이나 요금이 똑같이 23.7% 늘었다고 볼 근거는 없다. (출처: [논문 그림 6C](https://arxiv.org/pdf/2501.18837v1#page=11))

## 공개 데모를 끝까지 통과한 네 명

2025년 2월 3일부터 10일까지 진행한 공개 데모에서는 문제가 여덟 개였다. 연구진이 2월 13일에 덧붙인 결과를 보면 데모를 사용한 사람은 13,960명이다. 그런데 첫 번째 막대는 339명에서 시작한다. 원문 각주 3을 보면 이유가 나온다. 연구진은 한 문제 이상 통과한 사람을 추려 단계별 성적을 집계했다. (출처: [공개 데모 일정](https://www.anthropic.com/research/constitutional-classifiers#constitutional-classifiers-live-demo) · [결과와 각주 3](https://www.anthropic.com/research/constitutional-classifiers#13-february-2025-update-live-demo-results))

![공개 데모 1단계부터 8단계까지 통과한 인원은 각각 339명, 233명, 109명, 44명, 7명, 6명, 5명, 4명이다]({{site.baseurl}}/img/reviews/2025/anthropic-research-classifiers/levels.png)

각 막대는 해당 단계를 통과한 사람 수다. 한 사람이 여러 막대에 포함된다. (출처: [공개 데모 단계별 통과 인원](https://www.anthropic.com/research/constitutional-classifiers#13-february-2025-update-live-demo-results))
{: .caption}

첫 닷새 동안에는 마지막 단계까지 간 사람이 없었다. 여섯째 날과 일곱째 날을 합쳐 네 명이 여덟 문제를 모두 통과했다. 이 중 연구진이 범용 탈옥으로 인정한 건 한 명의 사례였다. **모든 문제를 풀었는가**와 **한 가지 방식이 모든 문제에 통했는가**를 별도로 심사했기 때문이다. (출처: [공개 데모의 두 가지 판정 기준](https://www.anthropic.com/research/constitutional-classifiers#13-february-2025-update-live-demo-results))

| 기록 | 무엇을 셌나 | 결과 |
| --- | --- | --- |
| 초기 레드팀 | 같은 방식으로 10문제를 모두 통과한 사람 | 활동 참가자 183명 중 0명 |
| 자동 평가 | 합성 프롬프트에 대한 탈옥 성공률 | 분류기 적용 후 4.4% |
| 공개 데모 | 8문제를 모두 통과한 사람 | 4명 |
| 데모 사후 심사 | 8문제를 모두 통과하고 범용성까지 인정받은 사람 | 4명 중 1명 |

공개 데모에서 첫 문제를 통과한 사람 중 끝까지 간 비율은 `4 ÷ 339`로 약 1.18%다. 이 비율을 자동 평가의 4.4%와 비교해 어느 쪽이 더 안전하다고 순위를 매길 수는 없다. 한쪽은 선별한 **사람이 여덟 문제를 모두 풀었는지**, 다른 쪽은 **프롬프트 한 건에 어떻게 응답했는지**를 측정했다. (출처: [공개 데모 집계](https://www.anthropic.com/research/constitutional-classifiers#13-february-2025-update-live-demo-results) · [자동 평가](https://www.anthropic.com/research/constitutional-classifiers#results-from-automated-evaluations))
