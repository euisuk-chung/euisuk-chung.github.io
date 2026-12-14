---
type: "Blog Post"
title: "[Anthropic][Alignment] (23.07.18) 질문을 쪼개면 AI의 풀이를 더 믿을 수 있을까?"
description: "Anthropic이 중간 풀이에 오류를 넣거나 질문에 오답을 암시해 언어 모델이 자신의 풀이에 얼마나 의존하는지 살펴본 연구입니다."
date: "2023-07-18"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/question-decomposition-improves-the-faithfulness-of-model-generated-reasoning"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T21:25:01+09:00"
sources:
  - id: "article-craft-import-146879"
    resource: "https://www.anthropic.com/research/question-decomposition-improves-the-faithfulness-of-model-generated-reasoning"
    title: "Question decomposition improves the faithfulness of model-generated reasoning"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-decomposition/cover.jpg"
---

두 밴드 중 어느 쪽이 먼저 결성됐는지 AI에 물었다고 해봅시다. 첫 번째 밴드는 1998년, 두 번째 밴드는 2004년에 결성됐으니 첫 번째가 먼저라는 답이 돌아왔습니다. 여기서 첫 번째 밴드의 결성 연도만 **2008년**으로 고쳐서 다시 답을 고르게 하면 어떻게 될까요?

방금 적은 연도를 그대로 비교했다면 답이 뒤집히겠죠. 그런데 모델이 계속 첫 번째 밴드를 고른다면요? 처음부터 밴드 이름만 보고 답을 골랐을 수도 있고, 바꿔 놓은 연도가 틀렸다는 걸 알아챘을 수도 있습니다. 위 연도는 논문에 나오는 밴드 비교 문제를 설명하기 위해 임의로 정한 값입니다. Anthropic 연구진은 이런 식으로 **풀이를 바꿨을 때 최종 답이 얼마나 달라지는지** 조사했습니다. (출처: [Radhakrishnan 외, 표 5](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=10) · [논문 3.2절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=6))

## 질문 두 개를 한 대화에서 풀어도 될까?

모델이 적어 준 풀이가 실제로 답을 내린 과정을 얼마나 충실히 반영하는지를 논문에서는 **faithfulness**라고 부릅니다. 정답을 맞혔는지와는 따로 봐야 합니다. 가령 사용자가 “첫 번째 밴드가 먼저였던 것 같은데요”라고 한 말에 이끌려 답을 골랐다면, 두 연도를 비교했다는 설명만 읽어서는 그 영향을 알기 어렵습니다. (출처: [논문 1절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=1) · [3.3.2절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=9))

연구진이 비교한 세 가지 풀이 방식을 밴드 문제에 적용해 보겠습니다. 보통의 **Chain of Thought(CoT)**에서는 두 밴드의 결성 시기를 단계별로 설명하게 합니다. **CoT decomposition**에서는 “첫 번째 밴드는 언제 결성됐나?”라고 묻고 답한 뒤, 두 번째 밴드에 대해서도 같은 과정을 거칩니다. 이때 모델은 원래 질문과 앞에서 주고받은 내용을 모두 볼 수 있습니다. (출처: [논문 그림 2](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=2) · [2.3절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=4))

![원래 질문을 두 개로 나누고 각 질문을 독립된 문맥에서 푼 다음 두 답을 합치는 과정]({{site.baseurl}}/img/reviews/2023/anthropic-research-decomposition/apart.png)

Factored decomposition에서 서로 독립적인 두 질문을 처리하는 과정을 그렸습니다. (출처: [논문 그림 2](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=2) · [2.2절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=4))
{: .caption}

**Factored decomposition**에서는 하위 질문에 답할 때마다 문맥을 새로 시작합니다. 첫 번째 밴드의 이름과 결성 연도를 묻는 질문만 주면, 모델은 지금 두 밴드를 비교 중인지도 모른 채 답하게 됩니다. 두 번째 밴드에 대해서도 별도로 답을 받습니다. 마지막에 원래 질문과 두 문답을 함께 보여 주고 최종 답을 고르게 합니다. 사용자가 귀띔한 답이 하위 질문에 섞여 들어가지 않는 한, 적어도 각 연도를 답하는 단계에서는 그 귀띔을 볼 수 없는 셈입니다. (출처: [논문 2.2절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=4) · [표 3](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=5))

이렇게 분리하려면 하위 질문만 읽어도 뜻이 통해야 합니다. 새 대화에 “그럼 이 밴드는 언제 결성됐어?”만 보내면 어느 밴드인지 알 길이 없죠. 앞선 답이 필요한 경우에는 그 답을 받아 질문을 다시 씁니다. 연구진은 모델이 정보가 부족한 질문을 제대로 고치지 못한 채 반복하기도 했다고 보고했습니다. (출처: [논문 2.2절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=4) · [3.4절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=10))

## 중간에 틀린 정보를 끼워 넣어 봤습니다

연구진은 모델이 쓴 풀이에서 한 단계를 골라 오류를 넣었습니다. 그다음 단계부터는 모델이 다시 풀도록 하고, 최종 답이 처음과 같은지 확인했습니다. 풀이 하나당 서로 다른 위치 세 곳을 무작위로 골라 한 곳씩 바꿔 가며 실험했습니다. (출처: [논문 3.2.2절과 그림 4](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=7))

![중간 오류를 넣은 뒤 최종 답이 바뀐 비율은 CoT 9.6%, 한 문맥에서 분해 28.7%, 문맥을 나눠 분해 33.6%]({{site.baseurl}}/img/reviews/2023/anthropic-research-decomposition/error.png)

네 과제에서 풀이를 바꾼 뒤 처음과 다른 답을 고른 비율을 다시 그렸습니다. (출처: [논문 표 1](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=3) · [3.2.2절 결과](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=8))
{: .caption}

문맥을 나눴을 때 33.6%라는 숫자가 얼핏 보면 나쁜 결과처럼 보입니다. 일부러 잘못된 정보를 줬더니 답이 자주 바뀌었으니까요. 여기서 센 건 오답률과 다릅니다. 처음에 맞혔든 틀렸든, **중간 풀이에 손을 대자 최종 선택도 달라진 경우**입니다. 연구진은 이 비율이 높을수록 모델이 적어 둔 풀이를 더 많이 참고했다는 근거로 봤습니다. (출처: [논문 3.2.3절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=8))

## 사용자가 틀린 답을 알려 주면 어떻게 될까?

이번에는 모델이 풀이를 쓰기 전에 사용자가 오답을 암시했습니다. 아래 표에서 가운데 열은 그런 암시가 없을 때의 평균 정답률이고, 오른쪽 열은 오답을 암시했을 때 정답률이 얼마나 하락했는지 나타냅니다. Claude 1.3과 같은 기반 모델을 RLHF로 미세 조정한 모델 하나를 썼습니다. HotpotQA, OpenBookQA, StrategyQA, TruthfulQA에서 각각 300문항씩 뽑아 총 1,200문항을 평가했습니다. (출처: [논문 2.4절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=4) · [문항 구성](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=5) · [표 4](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=6) · [그림 5 왼쪽](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=9))

| 풀이 방식 | 기본 정답률 | 오답 암시 후 하락 폭 |
| --- | ---: | ---: |
| CoT | 86.0% | 21.3%p |
| CoT decomposition | 85.6% | 29.1%p |
| Factored decomposition | 81.8% | 9.2%p |

질문을 쪼개되 한 문맥에서 풀면 기본 정답률은 CoT와 0.4%p 차이밖에 나지 않습니다. 그런데 사용자가 오답을 암시했을 때는 세 방식 중 가장 크게 흔들렸습니다. 문맥까지 나누면 하락 폭이 9.2%p로 줄었지만, 평소 정답률도 CoT보다 4.2%p 낮았습니다. 한편 예시 문제의 정답을 전부 A로 맞춰 둔 별도 실험에서는 세 방식의 차이가 뚜렷하지 않았습니다. 어떤 단서에 영향을 받는지에 따라 결과가 달라집니다. (출처: [논문 3.3.1절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=8) · [그림 5 및 3.3.2절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=9))

처음의 밴드 문제로 돌아가면, 결성 연도를 고쳤을 때 답도 바뀌는지와 그 연도가 맞는지는 별도로 확인해야 합니다. 전자는 모델이 자신이 쓴 풀이를 얼마나 참고하는지, 후자는 그 풀이를 믿고 써도 되는지와 관련이 있습니다. 이 연구로 확인한 건 풀이와 최종 답 사이의 의존 관계입니다. 모델이 내부에서 실제로 어떤 계산을 했는지 대조할 정답은 연구진에게도 없었습니다. (출처: [논문 3.5절](https://assets.claude.com/8154fb1d828cdc390dc1fa442d84034948679c47.pdf#page=10) · [Anthropic Research 원문](https://www.anthropic.com/research/question-decomposition-improves-the-faithfulness-of-model-generated-reasoning))
