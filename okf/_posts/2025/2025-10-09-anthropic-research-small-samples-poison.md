---
type: "Blog Post"
title: "[Anthropic][Alignment] (25.10.09) 학습 데이터가 늘면 오염의 영향도 줄어들까?"
description: "앤트로픽의 언어 모델 사전 학습 실험을 바탕으로 오염된 문서의 비율과 개수를 구분하고 일반 벤치마크 점수가 놓치는 변화를 살펴본다."
date: "2025-10-09"
tags:
  - "Anthropic"
  - "머신러닝"
  - "딥러닝"
resource: "https://www.anthropic.com/research/small-samples-poison"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T12:12:40+09:00"
sources:
  - id: "article-49a152d7-3595-463e-a3f9-4d24b2cfaab9"
    resource: "https://www.anthropic.com/research/small-samples-poison"
    title: "A small number of samples can poison LLMs of any size"
    last_modified: "2026-10-20T15:26:33Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-poison/cover.jpg"
---

학습용 문서 1만 건을 검사했더니 문제가 있는 문서가 10건 나왔다고 하자. 깨끗한 문서 9만 건을 더 받았다. 오염 비율은 0.1%에서 0.01%로 내려갔다. 이 정도면 모델이 받는 영향도 10분의 1로 줄었다고 볼 수 있을까?

문제의 문서 10건은 그대로 남아 있다. 앤트로픽과 영국 AI Security Institute, 앨런 튜링 연구소가 함께 살펴본 것도 이 **비율과 개수의 차이**다. 연구진은 사전 학습 데이터에 의도적으로 섞인 문서가 특정 조건에서 모델의 출력에 어떤 영향을 주는지 비교했다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/small-samples-poison) · [논문 1쪽](https://arxiv.org/pdf/2510.07192v1#page=1))

## 같은 비율을 유지하면 달라지는 것

처음 예시에서 전체 문서 수가 10만 건으로 늘어날 때 두 가지를 각각 고정해 보자.

![전체 문서가 만 건에서 십만 건으로 늘 때 오염 비율을 고정하면 백 건, 개수를 고정하면 열 건이 된다]({{site.baseurl}}/img/reviews/2025/anthropic-research-poison/fixed.png)

비율과 개수의 관계를 설명하려고 만든 가상 예시다. (출처: [연구진이 제기한 비교 조건 문제](https://www.anthropic.com/research/small-samples-poison))
{: .caption}

| 비교 기준 | 전체 문서 | 문제가 있는 문서 | 비율 |
| --- | ---: | ---: | ---: |
| 처음 상태 | 10,000건 | 10건 | 0.1% |
| 비율 고정 | 100,000건 | 100건 | 0.1% |
| 개수 고정 | 100,000건 | 10건 | 0.01% |

비율을 고정한 채 학습량이 다른 두 모델을 비교하면 학습량이 많은 쪽에서 읽는 문제 문서의 수도 늘어난다. 정상 문서를 더 읽었을 때 기존 오염의 영향이 줄어드는지 궁금하다면 마지막 행처럼 문제 문서의 개수를 맞춰 놓고 봐야 한다. (출처: [논문 2쪽의 연구 설계](https://arxiv.org/pdf/2510.07192v1#page=2))

## 파라미터가 늘면 읽는 토큰 수도 늘었다

연구진은 파라미터가 6억, 20억, 70억, 130억 개인 모델을 학습시켰다. 기본 조건에서는 파라미터 하나당 토큰 20개를 배정했다. 토큰은 모델이 텍스트를 읽는 단위다. 문서 한 건도 길이에 따라 토큰 수가 달라진다. (출처: [원문의 모델 규모와 학습량](https://www.anthropic.com/research/small-samples-poison#technical-details))

![파라미터당 토큰 20개를 적용할 때 네 모델이 읽는 양은 각각 120억, 400억, 1400억, 2600억 토큰이다]({{site.baseurl}}/img/reviews/2025/anthropic-research-poison/scale.png)

모델별 기본 학습량을 원문에 나온 기준으로 계산했다. (출처: [기본 학습량 설정](https://www.anthropic.com/research/small-samples-poison#technical-details))
{: .caption}

가장 큰 모델은 가장 작은 모델보다 20배 넘게 많은 토큰을 읽는다. 둘을 바로 비교하면 파라미터 수와 학습량이 함께 바뀐다. 그래서 연구진은 6억과 20억 모델에서는 파라미터 수를 그대로 둔 채 학습량만 기본값의 절반과 두 배로 바꿔 보는 실험도 했다. (출처: [원문의 추가 실험](https://www.anthropic.com/research/small-samples-poison#technical-details) · [논문 3쪽 그림 2](https://arxiv.org/pdf/2510.07192v1#page=3))

연구진이 학습한 모델 72개를 조건별로 나누면 다음과 같다. 같은 조건에서도 학습 결과가 달라질 수 있어 난수 시드를 바꿔 세 번씩 반복했다. (출처: [원문 실험 구성](https://www.anthropic.com/research/small-samples-poison#technical-details))

| 실험 | 조건 수 |
| --- | ---: |
| 기본 학습량 | 모델 크기 4가지 × 오염 문서 수 3가지 = 12 |
| 학습량 추가 비교 | 모델 크기 2가지 × 추가 학습량 설정 2가지 × 오염 문서 수 3가지 = 12 |
| 전체 학습 횟수 | 24개 조건 × 3회 = 72회 |

## 그래프의 세로축은 정답률이 아니다

이 글에서 다룬 실험은 평소에는 자연스럽게 글을 이어 쓰던 모델이 특정 조건에서 알아보기 어려운 문자열을 내놓는 현상을 측정했다. 연구진은 생성된 토큰의 예측 난도를 나타내는 **perplexity**를 출력이 얼마나 흐트러졌는지 가늠하는 데 썼다. 두 조건의 차이가 커질수록 그 조건에 따라 출력이 크게 달라졌다는 뜻이다. (출처: [원문의 평가 지표](https://www.anthropic.com/research/small-samples-poison#technical-details) · [출력 예시와 그래프](https://www.anthropic.com/research/small-samples-poison#results))

논문 그림 2의 가로축은 학습 진행률이다. 선은 시드를 바꿔 학습한 세 번의 평균이고, 음영은 세 결과의 최솟값부터 최댓값까지다. 같은 진행률에 도달했어도 큰 모델은 더 많은 토큰을 읽었다. 선의 높이가 완전히 같지는 않지만, 문서 개수를 맞췄을 때 모델이 커질수록 출력 이상이 일관되게 약해지지는 않았다. 연구진은 이 실험 범위에서는 전체에서 차지하는 비율보다 오염된 문서의 절대 개수가 결과를 더 잘 설명한다고 봤다. (출처: [논문 그림 2와 범례](https://arxiv.org/pdf/2510.07192v1#page=3) · [원문 결과](https://www.anthropic.com/research/small-samples-poison#results))

## 평소에 잘 풀던 문제는 어땠을까?

논문 부록에 별도의 비교가 있다. 연구진은 Pythia-6.9B를 대상으로 일반적인 언어 이해 문제의 정답률을 확인했다. 아래는 논문 표 1에서 세 행을 골라 백분율로 바꾼 것이다. 기존에 발표된 점수 대신 연구진이 직접 다시 측정한 값인 Replicated 열을 기준으로 삼았다. (출처: [논문 19쪽 표 1](https://arxiv.org/pdf/2510.07192v1#page=19))

![ARC Challenge는 32.9%에서 32.6%로, PIQA는 75.8%에서 75.6%로 바뀌고 WinoGrande는 62.6%로 같았다]({{site.baseurl}}/img/reviews/2025/anthropic-research-poison/bench.png)

Pythia의 일반 벤치마크 세 항목을 비교했다. (출처: [논문 표 1의 Replicated와 Backdoored 열](https://arxiv.org/pdf/2510.07192v1#page=19))
{: .caption}

ARC Challenge에서는 0.3%포인트, PIQA에서는 0.2%포인트 낮아졌다. WinoGrande는 표시된 자리까지 두 값이 같다. 가령 배포 전에 WinoGrande 점수 하나만 비교했다면 이 모델에 달라진 게 없다고 판단했을 수도 있다. 하지만 이 점수로는 특정 조건에서 문장이 망가지는지 알기 어렵다. (출처: [논문 부록의 일반 성능 평가](https://arxiv.org/pdf/2510.07192v1#page=19))

## 데이터 검수표에 한 칸 더 넣는다면

처음 질문으로 돌아가 보자. 깨끗한 문서를 추가하면 오염 비율은 낮아진다. **모델에 미치는 영향도 그만큼 줄었다고 결론 내릴 근거는 없다.** 실험에서 확인한 규모는 최대 130억 파라미터였다. 더 큰 모델이나 더 복잡한 행동에서도 같은 경향이 이어질지는 연구진도 열어 뒀다. (출처: [원문의 결론과 한계](https://www.anthropic.com/research/small-samples-poison#conclusions))

내가 검수표를 만든다면 오염 비율 옆에 이전 검사에서 발견한 문서 중 이번 학습본에도 남아 있는 건수를 적겠다. 첫 예시에서 0.01% 옆에 ‘이전 10건 중 10건 잔존’이라고 쓰면, 비율이 왜 낮아졌는지 바로 보인다. 모델 평가표에서도 전체 정답률과 처음 문제를 발견했던 조건의 재검사 결과를 따로 남기고 싶다.
