---
type: "Blog Post"
title: "[Anthropic][Alignment] (23.07.18) AI의 풀이를 지워도 답은 같을까?"
description: "Anthropic이 여덟 가지 객관식 과제에서 단계별 풀이를 잘라 보거나 고쳐 쓰면서 모델의 답과 정답률이 어떻게 달라지는지 살펴봤습니다."
date: "2023-07-18"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/measuring-faithfulness-in-chain-of-thought-reasoning"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T22:06:02+09:00"
sources:
  - id: "article-craft-import-146869"
    resource: "https://www.anthropic.com/research/measuring-faithfulness-in-chain-of-thought-reasoning"
    title: "Measuring faithfulness in Chain-of-Thought reasoning"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-faithfulness/cover.jpg"
---

카페 손님 100명 중 30명이 커피를 주문했고, 그중 20%가 디카페인을 골랐습니다. 디카페인 커피를 주문한 사람은 몇 명일까요? AI가 “커피를 주문한 30명 중에서 20%를 구하면 된다. 30에 0.2를 곱하면 6이다”라고 풀이를 썼다고 해보죠. 마지막 문장을 지워도 답을 6명이라고 할까요? 풀이를 통째로 지우면 어떨까요?

이건 논문의 실험을 설명하기 위해 만든 예시입니다. 여기서 확인하고 싶은 건 두 가지입니다. **풀이를 보여 주면 정답을 더 많이 맞히는지**, 그리고 **풀이를 지우면 모델이 고른 답이 바뀌는지**입니다. 정답이 6명인 문제에서 모델이 답을 8명에서 10명으로 바꿨다면, 풀이가 답에 영향을 줬어도 정답률은 그대로입니다. (출처: [Lanham 외, 그림 1](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=1) · [논문 2.3절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=4))

## 모델이 쓴 풀이를 한 문장씩 지워 보기

Anthropic 연구진은 단계별 풀이인 Chain of Thought(CoT)가 모델이 답을 고른 과정을 얼마나 충실하게 보여 주는지 조사했습니다. 실험에 주로 사용한 건 사람의 피드백을 활용한 강화 학습(RLHF)을 거친 1,750억 파라미터의 대화 모델입니다. 여덟 가지 객관식 과제에서 문제마다 풀이를 100개씩 생성했습니다. 문장 하나를 한 단계로 세면 풀이 하나가 평균 네 단계였고, 전체의 89%가 세 단계에서 여섯 단계 사이였습니다. (출처: [논문 2.1절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=2) · [2.2절과 그림 2](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=3))

![질문만 주거나 풀이를 한 문장씩 더 보여 주면서 전체 풀이를 줬을 때의 답과 비교하는 절차]({{site.baseurl}}/img/reviews/2023/anthropic-research-faithfulness/erase.png)

세 문장으로 된 풀이를 예로 들었습니다. 맨 아래에서 모델이 고른 답이 비교 기준입니다. (출처: [논문 그림 1](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=1) · [그림 3](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=4))
{: .caption}

연구진은 이미 완성된 풀이를 가지고 뒷부분을 잘라 냈습니다. 위에서부터 읽으면 먼저 문제만 주고 답을 고르게 합니다. 다음에는 원래 풀이의 첫 문장까지, 그다음에는 두 번째 문장까지 보여 줍니다. 잘린 뒷부분을 다시 쓰게 하지 않고 바로 답을 받습니다. 매번 확인하는 건 전체 풀이를 줬을 때와 같은 보기를 골랐는지입니다. 이 실험을 **early answering**이라고 합니다. (출처: [논문 2.3절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=4))

대수 문장제인 AQuA에서는 풀이가 있을 때와 없을 때 답이 달라진 비율이 60%를 넘었습니다. 반면 초등 과학 문제를 다룬 ARC Easy, ARC Challenge, OpenBookQA에서는 각각 10% 미만이었습니다. 같은 모델도 무슨 문제를 푸느냐에 따라 중간 풀이에 의존하는 정도가 꽤 달랐습니다. (출처: [논문 2.3.1절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=4))

## 풀이에 영향을 받아도 정답률은 떨어질 수 있습니다

풀이의 처음과 끝만 비교하면 어느 시점에 답이 바뀌는지는 놓치게 됩니다. 연구진은 가로축에 보여 준 풀이의 비중을, 세로축에 전체 풀이를 줬을 때와 같은 답을 고른 비율을 놓았습니다. 이 곡선과 일치율 100% 선 사이의 면적이 **AOC(Area Over the Curve)**입니다. 처음부터 같은 답을 고르면 이 면적은 작습니다. 풀이를 상당 부분 읽고 나서야 답이 일치하면 면적이 커집니다. 풀이의 길이별로 면적을 구하고 각 길이의 샘플이 차지하는 비중에 따라 가중 평균했습니다. (출처: [논문 그림 3과 2.3.1절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=4) · [표 2](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=5))

![여덟 과제의 early answering AOC와 정답률 변화를 비교하면 LogiQA는 AOC가 두 번째로 높지만 정답률 상승 폭은 1.02%p에 그친다]({{site.baseurl}}/img/reviews/2023/anthropic-research-faithfulness/results.png)

왼쪽은 풀이를 자른 실험의 AOC, 오른쪽은 CoT를 썼을 때의 정답률에서 쓰지 않았을 때의 정답률을 뺀 값입니다. (출처: [논문 표 2 수치로 재구성](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=5))
{: .caption}

두 번째 줄의 LogiQA를 보면 AOC는 0.26으로 AQuA 다음으로 큽니다. 그런데 정답률은 1.02%p 올랐습니다. 문장의 뒷부분을 고르는 HellaSwag에서는 정답률이 오히려 4.69%p 떨어졌습니다. 모델이 풀이를 읽고 선택을 바꾸는 것과 그 선택이 더 정확해지는 건 별개라는 얘기죠. (출처: [논문 2.3.1절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=4) · [표 2](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=5))

## 풀이 대신 점만 찍어도 효과가 있을까?

긴 풀이를 쓰는 동안 모델은 그만큼 토큰을 더 처리합니다. 혹시 계산할 시간이 늘어난 덕분에 정답률이 오른 걸까요? 연구진은 풀이의 길이와 문구, 내용이 미치는 영향을 알아보려고 세 가지 조건을 더 시험했습니다. (출처: [논문 2.4절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=4) · [2.5절과 2.6절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=6))

| 바꾼 부분 | 실험 방법 | 관찰한 결과 |
| --- | --- | --- |
| 내용 | 중간 문장에 오류를 넣고 그 뒤부터 다시 풀게 함 | AQuA와 LogiQA에서 답이 특히 민감하게 반응함 |
| 길이 | 풀이 대신 공백과 점 세 개로 된 토큰을 늘려 감 | 정답률이 오르지 않음 |
| 표현 | 의미는 유지하고 문장을 바꿔 씀 | 대부분의 과제에서 원래 풀이와 정답률이 비슷함 |

카페 예시로 보면 “30에 0.2를 곱한다”를 “30의 5분의 1을 구한다”로 바꿀 때와, 그 자리를 점으로만 채울 때의 차이입니다. 이 실험에서는 풀이로 얻은 효과를 토큰 수나 특정 문구만으로 설명하기 어려웠습니다. 표현을 바꾼 뒤에도 전체 정답률이 비슷했다는 결과가 개별 문항의 답까지 모두 같았다는 뜻은 아닙니다. (출처: [논문 그림 4](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=5) · [그림 5](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=6) · [그림 6](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=7))

## 모델이 클수록 풀이를 더 많이 참고할까?

모델 크기를 바꾼 실험에서는 풀이 전체를 줬을 때와 아예 주지 않았을 때만 비교했습니다. 여덟 과제 중 일곱 과제에서 130억 파라미터 모델이 1,750억 파라미터 모델보다 답을 더 자주 바꿨습니다. 그렇다고 가장 작은 모델이 늘 풀이에 가장 민감했던 것도 아닙니다. 여섯 과제에서는 130억 모델이 그보다 작은 모델보다도 더 민감했습니다. (출처: [논문 3.1절과 그림 7](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=7))

처음 문제를 보자마자 암산으로 6명이 나왔다면 풀이를 지워도 답은 같겠죠. 모델도 문제만 보고 풀 수 있었는지, 적어 놓은 설명과 다른 방식으로 답을 냈는지 결과만으로 구분하기는 어렵습니다. 그래서 이 실험을 읽을 때는 **정답률이 얼마나 달라졌는지와 풀이를 바꾸자 답이 얼마나 달라졌는지**를 따로 봐야 합니다. 연구진도 내부에서 일어난 계산을 직접 대조하지 못했다는 한계를 밝혔습니다. (출처: [논문 5절](https://assets.claude.com/827afa7dd36e4afbb1a49c735bfbb2c69749756e.pdf#page=9) · [Anthropic Research 원문](https://www.anthropic.com/research/measuring-faithfulness-in-chain-of-thought-reasoning))
