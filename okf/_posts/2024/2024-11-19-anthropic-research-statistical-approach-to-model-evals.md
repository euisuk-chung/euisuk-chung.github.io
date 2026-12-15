---
type: "Blog Post"
title: "[Anthropic][Alignment] (24.11.19) 벤치마크 세 개 중 두 개를 이긴 모델이 더 나을까?"
description: "Anthropic이 소개한 가상 모델 두 개의 점수표로 문항별 점수 차이와 표준오차, 신뢰구간을 읽는 방법을 살펴본다."
date: "2024-11-19"
tags:
  - "Anthropic"
  - "머신러닝"
resource: "https://www.anthropic.com/research/statistical-approach-to-model-evals"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T23:54:24+09:00"
sources:
  - id: "article-67f305e3-1e59-48db-b647-68dae6d42a0b"
    resource: "https://www.anthropic.com/research/statistical-approach-to-model-evals"
    title: "A statistical approach to model evaluations"
    last_modified: "2026-10-13T18:00:03Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-evalstats/cover.jpg"
---

두 모델이 수학과 코딩 문제를 풀었다고 해 보자. 첫 번째 모델은 MATH에서 앞섰고 두 번째 모델은 HumanEval과 MGSM에서 앞섰다. 셋 중 두 개를 이겼으니 두 번째 모델을 쓰면 될까?

Evan Miller가 논문 첫머리에 제시한 가상의 비교 사례다. 벤치마크는 실제로 쓰이는 것들이지만 Galleon과 Dreadnought라는 모델과 아래 점수는 설명을 위해 지어냈다. 원문 순서대로 두 모델을 A와 B라고 부르겠다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/statistical-approach-to-model-evals) · [논문 표 1의 가상 모델 비교](https://arxiv.org/pdf/2411.00640v1#page=2))

| 평가 | 문항 수 | A | B | A에서 B를 뺀 차이 |
| --- | ---: | ---: | ---: | ---: |
| MATH | 5,000 | 65.5% | 63.0% | +2.5%p |
| HumanEval | 164 | 83.6% | 86.7% | −3.1%p |
| MGSM | 2,500 | 75.3% | 78.0% | −2.7%p |

논문을 읽다 보니 HumanEval에서 숫자가 하나 맞지 않는다. 표 1에 적힌 B의 점수는 87.7%다. A의 83.6%에서 이 값을 빼면 −4.1%포인트인데, 같은 표의 차이 열에는 −3.1%포인트라고 적혀 있다. 여기서는 **표 5의 차이와 계산이 맞는 표 2의 86.7%**를 썼다. (출처: [표 1의 점수와 차이](https://arxiv.org/pdf/2411.00640v1#page=2) · [표 2의 점수](https://arxiv.org/pdf/2411.00640v1#page=3) · [표 5의 차이와 신뢰구간](https://arxiv.org/pdf/2411.00640v1#page=8))

표의 %p는 퍼센트포인트를 뜻한다. 점수 차이가 가장 큰 HumanEval은 문항 수가 가장 적다. 164개 중 한 문제만 더 맞혀도 정답률이 약 0.61%포인트 달라진다. (출처: [논문 표 2의 문항 수와 점수](https://arxiv.org/pdf/2411.00640v1#page=3))

## 문제지를 바꿔도 이 차이가 남을까?

이미 푼 문제에서 어느 쪽이 몇 점 앞섰는지는 표만 봐도 안다. 내가 궁금한 건 같은 난이도 분포에서 다른 문제를 뽑아도 비슷한 차이가 날지다. 같은 조건으로 문제지를 새로 만들 때마다 평균이 얼마나 흔들릴지 나타내는 값이 평균의 표준오차(SEM)다.

문항들이 독립이고 표본이 충분히 크다면 중심극한정리에 따라 표본평균의 분포를 정규분포로 근사할 수 있다. 이때 평균에서 표준오차의 1.96배를 빼고 더해 대략적인 95% 신뢰구간을 구한다. 두 모델을 비교할 때는 먼저 문항별로 두 점수의 차이를 구하고 그 차이의 평균과 표준오차를 계산하면 된다. (출처: [권고 1의 중심극한정리와 표준오차](https://www.anthropic.com/research/statistical-approach-to-model-evals#recommendation-1-use-the-central-limit-theorem) · [권고 4의 문항별 비교](https://www.anthropic.com/research/statistical-approach-to-model-evals#recommendation-4-analyze-paired-differences))

## 두 모델이 같은 문제를 틀렸다면

네 문제를 두 모델에 똑같이 냈다고 하자. 둘 다 맞히거나 둘 다 틀린 문항에서 점수 차이는 0이다. A만 맞히면 +1, B만 맞히면 −1이다. 이 규칙으로 평균 점수는 같지만 문항별 결과는 다른 두 경우를 만들어 봤다.

![문제 네 개에서 두 모델이 같은 두 문제를 맞힌 경우와 서로 다른 두 문제를 맞힌 경우의 차이]({{site.baseurl}}/img/reviews/2024/anthropic-research-evalstats/pairs.png)

두 경우 모두 각 모델의 정답률은 50%다. 두 번째에서만 문항별 차이가 +1과 −1로 갈린다. (출처: [권고 4를 바탕으로 만든 가상 예시](https://www.anthropic.com/research/statistical-approach-to-model-evals#recommendation-4-analyze-paired-differences))
{: .caption}

두 경우에 평균 차이는 똑같이 0이다. 그런데 첫 번째의 차이는 네 번 모두 0이고 두 번째의 차이는 매번 0에서 한 점씩 떨어져 있다. 각 모델의 총점만 남기면 이 차이를 복원할 수 없다. 각 모델의 점수 분산을 고정하면 두 모델의 문항별 점수 사이에 양의 상관이 강할수록 평균 차이의 표준오차가 작아지는 이유다. 네 문항은 원리를 보여 주려고 고른 예시라 이걸로 두 모델의 실력이 같다고 판단할 수는 없다. (출처: [논문 8쪽의 상관과 분산 설명](https://arxiv.org/pdf/2411.00640v1#page=8))

## 같은 지문에서 나온 문제는 어떻게 셀까?

독해 지문 하나에 딸린 질문이 열 개라고 해 보자. 모델이 등장인물 둘을 한 번 혼동하면 여러 문제를 한꺼번에 틀릴 수 있다. 이때 지문을 무작위로 뽑고 거기에 딸린 질문은 모두 포함한다고 하자. 그래서 표준오차를 구할 때 같은 지문에 딸린 문제를 묶어서 계산한다. 여러 언어로 번역한 수학 문제라면 같은 원문에서 나온 번역들을 묶는다. (출처: [권고 2의 클러스터 표준오차](https://www.anthropic.com/research/statistical-approach-to-model-evals#recommendation-2-cluster-standard-errors))

논문의 표 4는 앞서 본 가상 모델 대신 실제 Anthropic 모델을 평가한 결과다. DROP에서 같은 자료로 계산한 표준오차가 문항을 독립으로 봤을 때 0.44, 지문별로 묶었을 때 1.34였다. 점수는 그대로인데 불확실성의 추정치가 약 세 배로 커졌다. (출처: [논문 표 4의 실제 측정값](https://arxiv.org/pdf/2411.00640v1#page=4))

한편 [피처 스티어링 실험]({{site.baseurl}}/2024/10/25/anthropic-research-evaluating-feature-steering/)처럼 한 문항에 답을 여러 번 받는 경우도 있다. 매번 다른 답이 나올 수 있으니 그 문항에서 받은 점수를 먼저 평균 낸다. 같은 문제에 열 번 답하면 그 문제에서의 평균을 더 정밀하게 추정할 수 있다. 다만 문제의 종류는 여전히 하나다. (출처: [권고 3의 문항 내 변동 줄이기](https://www.anthropic.com/research/statistical-approach-to-model-evals#recommendation-3-reduce-variance-within-questions))

## 처음의 점수표에 신뢰구간을 더하면

![두 가상 모델의 점수 차이에 대한 95% 신뢰구간 중 MATH만 0을 포함하지 않는다]({{site.baseurl}}/img/reviews/2024/anthropic-research-evalstats/intervals.png)

점은 A에서 B를 뺀 차이, 가로선은 논문이 제시한 95% 신뢰구간이다. 양수면 A가 앞선다. (출처: [논문 표 5의 가상 수치로 다시 그린 그래프](https://arxiv.org/pdf/2411.00640v1#page=8))
{: .caption}

가장 큰 격차를 보였던 HumanEval의 구간은 −7.2에서 +1.0%포인트까지다. B가 앞선 쪽에서 시작해 A가 조금 앞선 쪽까지 이어진다. MGSM도 0을 포함한다. 오히려 점수 차이가 가장 작았던 MATH만 +1.2에서 +3.8%포인트로 구간 전체가 0보다 크다. 각 평가를 5% 유의수준으로 따로 봤을 때 A가 앞섰다는 근거가 남는 건 MATH 하나다. 나머지 두 평가에서 두 모델이 동등한지는 여전히 모른다. (출처: [논문 표 5와 결과 해석](https://arxiv.org/pdf/2411.00640v1#page=8))

나라면 다음 평가를 설계하기 전에 모델을 바꿀 만큼 의미 있는 차이가 몇 퍼센트포인트인지 정해 두겠다. 예를 들어 3%포인트 차이가 실제로 있을 때 그 차이를 얼마나 높은 확률로 찾아내고 싶은지 정하면, 허용할 오탐률과 예상되는 점수 차이의 분산을 바탕으로 필요한 문항 수를 추정할 수 있다. 이렇게 검정력 분석(power analysis)을 해 두면 문항을 더 모을지, 같은 문항의 답변을 더 받을지 정하는 데 도움이 된다. (출처: [권고 5의 검정력 분석](https://www.anthropic.com/research/statistical-approach-to-model-evals#recommendation-5-use-power-analysis))
