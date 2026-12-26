---
type: "Blog Post"
title: "[OpenAI][Publication] (16.02.25) 가중치의 크기와 방향을 나누면 학습이 왜 빨라질까"
description: "가중치의 크기와 방향을 따로 학습할 때 경사가 어떻게 달라지는지 계산하고 CIFAR-10과 게임 실험에서 수렴 속도와 최종 성능을 구분해 봅니다."
date: "2016-02-25"
tags:
  - "OpenAI"
resource: "https://openai.com/index/weight-normalization/"
generated:
  by: "process:openai-research"
  at: "2026-12-26T22:52:53+09:00"
sources:
  - id: "3UtnFM7mYb4GWkPwbbXUzw"
    resource: "https://openai.com/index/weight-normalization/"
    title: "Weight normalization: A simple reparameterization to accelerate training of deep neural networks"
    last_modified: "2026-12-18T03:24:00.424Z"
  - id: "arXiv:1602.07868v3"
    resource: "https://arxiv.org/abs/1602.07868v3"
    title: "Weight Normalization: A Simple Reparameterization to Accelerate Training of Deep Neural Networks"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-weight-normalization/cover.jpg"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/MFJOY-KEjcI"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=MFJOY-KEjcI">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

같은 사진으로 학습한 두 모델이 있습니다. 한쪽은 학습 초반부터 오분류가 빠르게 줄었습니다. 그런데 200에포크 뒤 처음 보는 사진을 줬더니 이 모델의 오류율은 8.46%, 다른 모델은 8.43%였습니다. 학습이 빨라졌다는데, 어떤 수치를 보고 그렇게 말할 수 있을까요? (출처: [논문 그림 1과 2](https://arxiv.org/pdf/1602.07868v3#page=6))

앞의 모델에 쓴 방법이 2016년 2월 25일 OpenAI가 소개한 Weight Normalization입니다. Tim Salimans와 Diederik P. Kingma는 뉴런에 들어오는 가중치를 두 부분으로 나눠 학습했습니다. 이 글에서는 6월에 수정된 논문 3판을 기준으로, 이 작은 변화가 경사하강법에 어떤 차이를 만드는지 살펴봅니다. (출처: [OpenAI 연구 소개](https://openai.com/index/weight-normalization/) · [논문 버전 기록](https://arxiv.org/abs/1602.07868v3))

## 가중치 두 개를 바꿔서 같은 방향을 유지하려면

입력 두 개를 받는 뉴런의 가중치가 (3, 4)라고 해보겠습니다. 첫 번째 입력이 1만큼 커지면 활성화 함수를 거치기 전 값은 3만큼, 두 번째 입력이 1만큼 커지면 4만큼 증가합니다. 이 비율을 그대로 두고 반응의 크기만 줄이려면 두 가중치를 같은 비율로 바꿔야 합니다.

벡터의 길이를 먼저 구해 보면 5입니다. 각 성분을 5로 나누면 (0.6, 0.8)이 되고 길이는 1이 됩니다. 이 상태에서 원하는 길이 2를 곱하면 (1.2, 1.6)이 됩니다. 이제 입력에 대한 상대적인 민감도를 그대로 유지하면서 숫자 하나로 반응의 크기를 조절할 수 있습니다.

![왼쪽의 길이 5인 벡터와 오른쪽에서 같은 방향으로 길이를 2로 줄인 벡터]({{ '/img/reviews/2016/openai-research-weight-normalization/geometry.png' | relative_url }})

왼쪽은 방향을 구할 때 쓴 벡터, 오른쪽 주황색은 크기를 조절한 가중치입니다. 설명을 위해 직접 그린 예입니다. (출처: [논문 2절 식 2](https://arxiv.org/pdf/1602.07868v3#page=2))
{: .caption}

일반화하면 식은 이렇게 됩니다.

```math
u = \frac{v}{\lVert v\rVert_2}, \qquad w = g u, \qquad y = \phi(w^\top x + b)
```

학습할 파라미터는 벡터 $`v`$와 스칼라 $`g`$, 편향 $`b`$입니다. 순전파 때는 $`v`$에서 방향 $`u`$를 구하고 여기에 $`g`$를 곱해 실제 가중치 $`w`$를 만듭니다. 이때 $`v`$는 영벡터일 수 없고, $`w`$의 길이는 정확히는 $`|g|`$입니다. 앞의 예처럼 $`g`$가 양수일 때 방향이 그대로 유지됩니다. (출처: [논문 2절](https://arxiv.org/pdf/1602.07868v3#page=2))

## 같은 가중치에서 출발해도 다음 한 걸음이 달라집니다

(3, 4)를 (6, 8)로 바꿔도 방향은 같습니다. 그래서 같은 $`g`$를 쓰면 순전파 결과가 같습니다. 역전파에서도 둘이 같을까요?

손실을 $`L`$, 가중치에 대한 경사를 $`q = \nabla_w L`$이라고 쓰면 두 파라미터가 받는 경사를 나란히 놓고 볼 수 있습니다. (출처: [논문 식 3과 4](https://arxiv.org/pdf/1602.07868v3#page=3))

```math
\frac{\partial L}{\partial g}=u^\top q, \qquad
\nabla_v L=\frac{g}{\lVert v\rVert_2}\left(q-u(u^\top q)\right)
```

먼저 경사가 (3, 4)라고 가정해 보죠. 현재 방향 (0.6, 0.8)과 나란하므로 내적은 5입니다. 오른쪽 괄호에서 (3, 4)를 그대로 빼면 (0, 0)이 남습니다. 경사하강법으로 한 번 업데이트하면 크기를 담당하는 $`g`$만 바뀝니다.

반대로 경사가 (4, −3)이면 어떨까요? 내적이 0이라 이번엔 $`g`$가 그대로입니다. 방향을 담당하는 쪽에는 (4, −3)에 $`g/\lVert v\rVert_2`$를 곱한 값이 전달됩니다. 앞에서 비교한 두 벡터의 길이는 각각 5와 10이었죠. 같은 입력에 같은 값을 출력했지만 두 번째 벡터가 받는 경사의 크기는 첫 번째의 절반입니다.

여기서 학습이 안정될 수 있는 이유가 하나 나옵니다. 모멘텀이 없는 기본 경사하강법에서는 $`v`$에 더하는 변화량이 $`v`$와 직각을 이룹니다. 직각삼각형에서 빗변의 길이를 구하듯 다음 벡터의 길이를 계산할 수 있습니다.

```math
\lVert v + \Delta v\rVert_2^2 = \lVert v\rVert_2^2 + \lVert \Delta v\rVert_2^2
```

업데이트가 크게 튈수록 분모가 커집니다. 다른 조건이 같다면 다음 경사에 곱하는 계수는 작아집니다. 다만 모멘텀이 이전 경사를 섞거나 Adam이 성분마다 다른 비율을 곱하면 직각이라는 전제가 깨질 수 있습니다. 저자들이 실제로 쓴 Adam에서도 비슷한 경향을 관찰했지만 이 등식이 항상 성립한다고 볼 수는 없습니다. (출처: [논문 2.1절](https://arxiv.org/pdf/1602.07868v3#page=3))

## 배치에 어떤 사진이 함께 들어왔을까

Batch Normalization을 학습에 쓰면 같은 사진이라도 옆에 어떤 사진이 들어왔는지에 따라 정규화 결과가 달라질 수 있습니다. 미니배치에서 구한 평균을 빼고 표준편차로 나누기 때문입니다. Weight Normalization에서 나눗셈에 필요한 값은 현재 가중치를 만드는 벡터의 길이입니다. 다른 사진이 들어와도 그 길이는 같습니다. 물론 여러 사진의 손실을 모아 파라미터를 업데이트하는 과정은 그대로입니다. (출처: [논문 2.2절](https://arxiv.org/pdf/1602.07868v3#page=3))

그런데 논문의 초기화 과정에는 미니배치가 등장합니다. 처음 한 번은 실제 데이터를 흘려보내 각 뉴런의 출력을 맞췄기 때문입니다. 예를 들어 방향만 적용한 값의 평균이 6, 표준편차가 2라면 크기를 0.5, 편향을 −3으로 두면 됩니다. 평균 6이 0으로 옮겨지고 표준편차는 1이 됩니다. 다음 배치에서도 이 통계가 유지된다는 보장은 없습니다. 저자들은 순환 구조에는 별도의 일반적인 초기화를 권했습니다. (출처: [논문 3절 식 5와 6](https://arxiv.org/pdf/1602.07868v3#page=4))

## CIFAR-10에서 속도와 오류율을 따로 보면

연구진은 ConvPool-CNN-C를 수정한 합성곱 신경망을 미니배치 100장씩 Adam으로 200에포크 학습했습니다. 학습률은 각 방식에 맞춰 네 후보 중에서 골랐습니다. 논문 그림 1의 가로축은 에포크이고 세로축은 **학습 데이터의 오류율**입니다. 초반에는 배치 정규화가 가중치 정규화보다 에포크당 조금 더 빨리 개선됐고, 후반에는 두 방식이 비슷했습니다. 둘 다 기본 방식보다 빨리 수렴했습니다. (출처: [논문 5.1절과 그림 1](https://arxiv.org/pdf/1602.07868v3#page=5))

에포크 하나에 걸리는 시간도 다릅니다. 저자들의 구현에서는 배치 정규화를 쓰면 기본 방식보다 학습이 약 16% 느려졌고, 가중치 정규화의 추가 비용은 눈에 띄지 않았다고 합니다. 이 16%는 당시 구현에서 측정한 배치 정규화의 비용입니다. 가중치 정규화를 쓰면 학습 시간이 일률적으로 16% 줄어든다는 뜻으로 읽으면 곤란합니다. (출처: [논문 5쪽](https://arxiv.org/pdf/1602.07868v3#page=5))

학습을 마치고 데이터 증강 없이 비교한 **테스트 오류율**은 다음과 같습니다. 같은 연구진의 CNN으로 비교한 다섯 행만 추렸습니다. (출처: [논문 그림 2](https://arxiv.org/pdf/1602.07868v3#page=6))

| 학습 방식 | 테스트 오류율 |
| --- | ---: |
| 기본 방식 | 8.43% |
| 가중치 정규화 | 8.46% |
| 배치 평균만 빼는 방식 | 8.52% |
| 배치 정규화 | 8.05% |
| 가중치 정규화 + 배치 평균 제거 | **7.31%** |

첫 두 행의 차이는 0.03%포인트입니다. 가중치 정규화만 적용한 모델은 초반에 더 빨리 배웠지만 마지막 테스트에서 기본 방식과 비슷했습니다. 오히려 눈에 띄는 건 세 번째와 마지막 행입니다. 평균만 빼는 조작은 기본 방식에 붙였을 때와 가중치 정규화에 붙였을 때 결과가 달랐습니다. 이 조합을 쓰면 학습 중 배치 평균을 다시 계산하므로 샘플 사이의 의존성도 돌아옵니다. (출처: [논문 4절과 5.1절](https://arxiv.org/pdf/1602.07868v3#page=5))

## 게임 점수에서는 무엇을 비교했을까

심층 강화학습 실험에서 연구진은 DQN으로 네 게임을 학습시켰습니다. 같은 연구진의 구현끼리 비교하면 Space Invaders의 최고 평가 점수는 1,779에서 2,179로 올랐지만 Breakout에서는 410에서 403으로 내려갔습니다. 그림 6에 실린 값은 학습 중 얻은 최고 평가 점수입니다. 학습이 끝난 시점의 평균 점수와 구별해야 합니다. (출처: [논문 그림 5와 6](https://arxiv.org/pdf/1602.07868v3#page=8))

같은 실험을 다시 설계한다면 먼저 목표를 정해 볼 만합니다. 정해 둔 학습 오류율에 얼마나 빨리 도달하는지 궁금하다면 에포크와 실제 경과 시간을 함께 기록합니다. 새 데이터에서도 더 잘 맞히는지가 궁금하다면 같은 평가 조건에서 테스트 오류율을 비교합니다. 처음의 8.46%와 8.43%가 답하는 건 두 번째 질문입니다. 첫 번째 질문의 답은 학습 도중에 남긴 기록에 있습니다.
