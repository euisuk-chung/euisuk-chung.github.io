---
type: "Blog Post"
title: "[Anthropic][Uncategorized] (26.12.04) 사전학습 손실로 AI 개발 속도를 조절할 수 있을까"
description: "사전학습 손실과 종합 역량 지표가 각각 무엇을 측정하며, 개발 속도 기준으로 쓸 때 어디에서 한계가 생기는지 살펴봅니다."
date: "2026-12-04"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:17:15+09:00"
sources:
  - id: "da681d56-5568-4496-b3a3-f00c518dc34d"
    resource: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
    title: "Measuring model capabilities for pacing the frontier"
    last_modified: "2026-12-16T13:43:19.158Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-pacing/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-measuring-capabilities-pacing-frontier/"
---

Claude 3.5 Sonnet과 3.7 Sonnet은 앤스로픽 내부 코드에서 측정한 사전학습 손실이 소수점 넷째 자리까지 같다. 그런데 여러 과제의 성적을 종합한 점수는 10점 넘게 벌어졌다. 새 모델이 어느 수준에 이르면 개발을 잠시 멈추고 안전성을 확인하기로 했다면, 두 모델은 같은 시점에 검토 대상이 되어야 할까? (출처: [앤스로픽 원문](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier))

재러드 캐플런이 이 질문을 꺼내는 이유는 연구에 쓰는 AI가 다음 AI의 개발 속도까지 바꾸기 때문이다. 새 모델이 실험을 설계하고 결과를 분석하면 다음 모델을 완성하기까지 걸리는 시간이 줄어들 수 있다. 사람이 모델의 행동을 이해하고 감시할 능력을 갖출 때까지 개발 속도를 조절하려면, 우선 어느 지점에서 멈출지 정해야 한다. (출처: [개발 속도에 관한 제안](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#our-proposal))

## 손실은 언제 알 수 있나

파이썬 코드에서 `return` 다음에 실제로 등장한 토큰이 `x`라고 하자. 모델 A는 여기에 80%, 모델 B는 20%의 확률을 줬다. 두 모델이 모두 첫 번째 후보로 `x`를 골랐더라도 이 위치의 손실은 A가 더 작다. 실제 토큰에 부여한 확률에 로그를 취하고 부호를 바꿔 계산하기 때문이다. 여러 위치에서 이 값을 평균하면 모델이 평가용 텍스트를 얼마나 잘 예측했는지 알 수 있다. (출처: [사전학습 손실의 의미](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier))

![가상의 다음 토큰 x에 두 모델이 부여한 확률 80%와 20%](/img/reviews/2026/anthropic-research-pacing/loss.png)

다음 토큰의 확률과 손실 관계를 설명하기 위해 만든 예시다. (출처: [원문의 손실 설명](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier))
{: .caption}

손실은 대규모 강화학습을 시작하기 전부터 볼 수 있다. 아직 전용 평가 문제가 없는 능력도 손실이 낮아지는 과정에서 나타날 수 있다. 연구팀은 이 신호를 보고 어느 능력을 먼저 조사할지 정한 뒤, 소규모 강화학습이나 지도 미세조정으로 모델이 실제로 과제를 풀 수 있는지 확인할 수 있다. (출처: [손실을 일찍 측정하는 이점](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#advantages-of-loss-as-a-pacing-measure))

## 그래프 두 개를 겹치기 전에

앤스로픽과 OpenAI는 각자 보유한 코드로 손실을 측정했다. 어떤 코드를 많이 학습했는지에 따라 유리한 평가 데이터가 달라진다. 단위까지 다르므로 두 연구소의 숫자를 한 줄로 세워 모델의 우열을 가릴 수 없다. 각 연구소 안에서 모델이 바뀔 때 손실과 과제 점수가 어떻게 움직였는지 살펴보자. (출처: [그림 1과 측정 조건](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#loss-and-eci-trends-over-time))

![앤스로픽과 OpenAI의 코드 데이터에서 각각 측정한 손실](/img/reviews/2026/anthropic-research-pacing/scale.png)

왼쪽은 앤스로픽, 오른쪽은 OpenAI의 모델별 손실이다. Claude 3 Opus는 최종본에 가까운 체크포인트를 썼다. (출처: [그림 1a·1b 재구성](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#loss-and-eci-trends-over-time))
{: .caption}

앤스로픽은 여러 벤치마크를 하나의 점수로 묶는 Epoch Capabilities Index를 내부 평가에 맞게 구성해 AECI라고 부른다. Sonnet 세 모델의 손실은 모두 0.2787이다. 그런데 AECI는 차례로 130.0, 132.9, 140.5다. 본문은 대략적인 수치를 소개한다. 여기서는 그림에 연결된 데이터의 소수점 값을 썼다. 3.7 Sonnet의 손실은 최종 출시본에 가까운 체크포인트에서 얻었다. (출처: [그림 1의 측정 시점](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#loss-and-eci-trends-over-time) · [그림 3a의 모델별 데이터](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-1-loss-only-includes-pretraining-progress))

![Sonnet 세 모델의 사전학습 손실과 AECI 비교표](/img/reviews/2026/anthropic-research-pacing/sonnet.png)

손실이 같은 3.5와 3.7 Sonnet 사이에서 AECI는 10.5점 올랐다. (출처: [그림 3a 재구성](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-1-loss-only-includes-pretraining-progress))
{: .caption}

OpenAI 모델에서는 순서까지 뒤집힌다. GPT-4.5의 손실은 0.8765로 o3의 0.9024보다 낮다. 반면 AECI는 o3가 148.8점으로 GPT-4.5보다 12점 높다. GPT-4o와 o1은 손실이 0.9044로 같지만 AECI는 각각 127.3과 142.5다. 사전학습을 마칠 때 기록한 숫자는 그 뒤에 강화학습으로 얻은 능력을 반영할 수 없다. 다만 이 표로 강화학습만의 효과를 분리해 계산할 수는 없다. (출처: [그림 3b와 후속 훈련](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-1-loss-only-includes-pretraining-progress))

![GPT-4.5와 o3, GPT-4o의 사전학습 손실과 AECI](/img/reviews/2026/anthropic-research-pacing/order.png)

세 모델 중 손실은 GPT-4.5가 가장 낮고 AECI는 o3가 가장 높다. (출처: [그림 3b 재구성](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-1-loss-only-includes-pretraining-progress))
{: .caption}

## 어느 모델을 멈추게 될까

가령 손실이 0.89 미만으로 내려가면 다음 훈련을 보류한다고 정해 보자. GPT-4.5는 검토를 기다리지만 o3는 그대로 통과한다. 최종 역량이 큰 모델부터 점검하려던 팀이라면 원하는 순서와 반대로 검토하게 된다. 0.89는 두 모델 사이에서 임의로 고른 값이다. (출처: [손실 기준을 적용할 때 생기는 역전](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-1-loss-only-includes-pretraining-progress))

![가상 기준 0.89를 적용하면 GPT-4.5는 보류되고 o3는 통과한다](/img/reviews/2026/anthropic-research-pacing/gate.png)

그림 3b에 가상의 기준을 적용한 예다. 실제 연구소의 규정과는 무관하다. (출처: [그림 3b](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-1-loss-only-includes-pretraining-progress))
{: .caption}

손실이 높을 때는 해석이 더 까다롭다. 학습할 때와 다른 형식으로 코드를 제시하면 손실이 높아질 수 있다. 학습률을 마지막에 어떻게 낮추는지, 보조 학습 목표에 얼마나 비중을 두는지도 영향을 준다. 이런 차이가 후속 훈련을 마친 모델의 성능에까지 남으리라는 보장은 없다. 개발자가 측정값을 속이지 않아도 규칙이 연구 방향을 바꿀 수 있는 이유다. (출처: [측정 기준이 최적화 목표가 될 때](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-2-loss-can-be-gamed-or-goodharted))

그렇다고 AECI만 보고 결정하기도 어렵다. 대부분의 모델이 만점을 받는 시험은 실력 차이를 보여 주지 못한다. 평가 문제가 학습 데이터에 섞이거나, 평가할 때 모델에 허용한 연산량이 달라져도 점수가 움직인다. 실제로 원문 그림 2에서 Claude에는 내부 최적 설정을, OpenAI 모델에는 공개 설정을 썼다. 외부에서 재시험하기 어려운 사내 모델일수록 독립 평가자가 직접 접근할 수 있어야 한다는 게 캐플런의 제안이다. (출처: [그림 2의 설정](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#loss-and-eci-trends-over-time) · [종합 평가의 한계](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-2-loss-can-be-gamed-or-goodharted))

## 강화학습 쪽으로 투자가 옮겨 간다면

사전학습에만 한도를 두면 개발팀은 강화학습에 더 많은 자원을 쓸 유인이 생긴다. 캐플런은 이때 보상 설계의 오류를 우려한다. 연구자가 실제로 원한 행동과 높은 점수를 받는 행동이 어긋나면, 보상을 더 강하게 최적화할수록 문제가 커질 수 있다. (출처: [강화학습과 보상 설계](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-3-a-loss-limit-would-push-labs-toward-rl))

![자동 감사에서 네 모델이 받은 목표 불일치 행동 점수와 오차 범위](/img/reviews/2026/anthropic-research-pacing/audit.png)

Haiku 5.5의 3.19에서 Fable 5.2의 2.67까지 낮아졌다. 가로선은 원문 데이터의 오차 값이다. (출처: [그림 4 재구성](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-3-a-loss-limit-would-push-labs-toward-rl))
{: .caption}

네 모델은 비슷한 시기에 후속 훈련을 받았고, 사전학습 모델의 역량이 높은 쪽에서 자동 감사 점수가 더 양호했다. 하지만 훈련 조건이 완전히 같지 않았고 Fable 5.2는 평가 상황을 알아차리는 능력도 가장 높았다. 이 관찰만으로 사전학습과 강화학습 중 어느 쪽이 더 안전한지 판정하기는 어렵다. (출처: [그림 4의 비교 조건과 한계](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-3-a-loss-limit-would-push-labs-toward-rl))

## 다음 연구에 투입하기 전에 물어야 할 것

감시 모델이 특정한 문제 행동을 포착하는 능력과 사람이 추론 기록을 읽고 판단 근거를 이해하는 능력은 별개다. 감시 모델의 성능을 함께 높이면 탐지력을 유지할 수 있어도, 사람이 읽을 수 있는 기록에서 중요한 추론이 빠질 가능성은 남는다. 그래서 캐플런은 모델이 실제로 감시를 피할 수 있는지 직접 시험하자고 제안한다. (출처: [감시 가능성의 여러 의미](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantage-3-a-loss-limit-would-push-labs-toward-rl))

![훈련 후 종합 역량과 감시 회피 능력, AI 연구 속도와 사람의 관여를 점검하는 세 질문](/img/reviews/2026/anthropic-research-pacing/end.png)

사전학습 손실에 더해 살펴볼 세 가지 항목이다. (출처: [캐플런의 제안](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#our-proposal))
{: .caption}

처음의 두 Sonnet 모델로 돌아가자. 손실은 같았고 최종 과제 점수는 달랐다. 이제 필요한 정보는 두 모델을 연구에 투입했을 때 실험 시간이 얼마나 줄고 어떤 결정을 사람이 계속 맡느냐다. 캐플런은 최첨단 역량을 끌어올린 내부 모델을 훈련 직후 일정 기간 후속 AI 역량 연구에 쓰지 않는 방안도 소개한다. 그 시간에 역량과 안전성을 함께 평가하면 다음 실험을 시작할 근거를 더 확보할 수 있다. (출처: [연구 투입 유예와 평가](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#our-proposal))
