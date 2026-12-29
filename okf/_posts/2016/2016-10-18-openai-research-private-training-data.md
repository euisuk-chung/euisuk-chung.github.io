---
type: "Blog Post"
title: "[OpenAI][Publication] (16.10.18) 비공개 학습 데이터에서 지식을 전달하는 준지도학습"
description: "손글씨 분류 모델이 교사 250명에게 라벨을 100개만 받아 어떻게 학습했는지, 질의 횟수와 정확도, 프라이버시 보장을 함께 비교합니다."
date: "2016-10-18"
tags:
  - "OpenAI"
resource: "https://openai.com/index/semi-supervised-knowledge-transfer-for-deep-learning-from-private-training-data/"
generated:
  by: "process:openai-research"
  at: "2026-12-28T21:08:04+09:00"
sources:
  - id: "1lpIz65jrkD8BIzIeJTtM0"
    resource: "https://openai.com/index/semi-supervised-knowledge-transfer-for-deep-learning-from-private-training-data/"
    title: "Semi-supervised knowledge transfer for deep learning from private training data"
    last_modified: "2026-12-18T02:30:17.924Z"
  - id: "arXiv:1610.05755v4"
    resource: "https://arxiv.org/abs/1610.05755v4"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-private-training-data/cover.jpg"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/nys00oXic8g"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=nys00oXic8g">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

손글씨 사진 100장에만 숫자를 적어 줬는데 분류 정확도가 98%라고 합니다. 그럼 나머지 사진은 치워도 될까요?

OpenAI가 2016년 10월에 소개한 PATE(Private Aggregation of Teacher Ensembles) 실험에서 학생 모델은 손글씨를 **9,000장** 봤습니다. 그중 100장에 대해서만 교사 모델들이 답을 알려 줬습니다. 100이라는 숫자는 비공개 데이터로 훈련한 교사들에게 몇 번 물어봤는지를 뜻합니다. 실험 수치는 2017년 3월 3일에 개정한 논문을 기준으로 살펴보겠습니다. (출처: [OpenAI 원문](https://openai.com/index/semi-supervised-knowledge-transfer-for-deep-learning-from-private-training-data/) · [Papernot 외, 논문 그림 4](https://arxiv.org/pdf/1610.05755v4#page=9))

## 교사마다 다른 사진을 맡기는 이유

숫자 3과 8 사이에서 헷갈리는 손글씨가 한 장 있다고 해 보겠습니다. 교사 다섯 명 중 세 명이 3을 고르고 두 명이 8을 골랐다면, 한 명만 답을 바꿔도 결과가 뒤집힙니다. 반대로 다섯 명 모두 3을 골랐다면 한 표가 바뀌어도 다수결 결과는 그대로죠.

PATE는 비공개 학습 자료를 서로 겹치지 않게 나누고 각 묶음마다 교사 모델을 하나씩 학습시킵니다. 한 레코드가 달라졌을 때 교사 하나의 투표에만 영향을 주도록 한 겁니다. 같은 사람의 자료가 여러 레코드에 걸쳐 있다면 레코드 하나에 대한 보장이 곧 그 사람의 전체 자료에 대한 보장인지도 따져 봐야 합니다. (출처: [논문 2.1절](https://arxiv.org/pdf/1610.05755v4#page=4) · [논문 3절](https://arxiv.org/pdf/1610.05755v4#page=5))

학생에게는 교사별 답이나 득표수를 보여 주지 않습니다. 숫자별 득표수에 각각 라플라스 잡음을 더한 다음 가장 큰 값을 얻은 숫자 하나만 전달합니다. 입력 사진을 x, 숫자 j를 고른 교사 수를 $`n_j(x)`$로 쓰면 다음 식이 됩니다. $`Z_j`$는 숫자마다 독립적으로 뽑은 잡음이고, $`1/\gamma`$는 그 크기를 조절하는 척도입니다. (출처: [논문 식 1](https://arxiv.org/pdf/1610.05755v4#page=4))

```math
\tilde y(x) = \arg\max_j \left(n_j(x) + Z_j\right),\quad Z_j \sim \mathrm{Lap}(1/\gamma)
```

앞의 예에서 3이 받은 표에 −0.8, 8이 받은 표에 0.6이 더해졌다고 가정해 보겠습니다. 다른 후보는 이보다 낮다고 두면 2.2 대 2.6으로 8이 선택됩니다. 같은 잡음을 만장일치였던 예에 넣으면 4.2 대 0.6이라 답이 그대로입니다. 이처럼 표가 얼마나 벌어졌느냐에 따라 잡음에 대한 민감도가 다릅니다. 실제 실험에서는 교사 250개를 두고 라플라스 분포의 척도를 20으로 잡았습니다. (출처: [논문 3절](https://arxiv.org/pdf/1610.05755v4#page=6) · [논문 4절](https://arxiv.org/pdf/1610.05755v4#page=9))

## 학생에게 8,900장이 더 필요한 까닭

그냥 교사들에게 계속 물어보면 어떨까요? 새 입력을 받을 때마다 비공개 데이터에서 나온 투표 결과를 한 번씩 더 사용하게 됩니다. 그래서 연구팀은 학생을 훈련하는 동안에만 교사에게 질문하고, 그 뒤부터는 학생 혼자 답하도록 했습니다. 학생에게 사용자가 질문하는 횟수와 학생을 가르치기 위해 교사에게 물어보는 횟수를 구별해야 합니다. (출처: [논문 2.2절](https://arxiv.org/pdf/1610.05755v4#page=4))

연구팀은 PATE에 생성적 적대 신경망(GAN)을 결합한 방식을 **PATE-G**라고 불렀습니다. 여기서 학생은 GAN의 판별기입니다. 손글씨를 0부터 9까지 분류하는 칸에 생성기가 그린 사진을 표시하는 칸을 하나 더 둡니다. 사진을 세 종류로 나눠 보면 라벨이 없어도 무엇을 가르칠 수 있는지 보입니다. (출처: [논문 2.2절](https://arxiv.org/pdf/1610.05755v4#page=4))

| 입력 | 학습할 때 원하는 출력 |
| --- | --- |
| 교사에게 물어본 사진 100장 | 교사들이 알려 준 숫자 |
| 물어보지 않은 실제 사진 8,900장 | 열 가지 숫자 중 어딘가에 속함 |
| 생성기가 그린 사진 | 생성한 사진이라는 별도 칸 |

두 번째 줄에서 판별기가 3과 8 중 무엇을 고를지는 강제하지 않습니다. 그래도 실제 손글씨를 생성기가 그린 사진으로 분류하면 손실이 생깁니다. 라벨이 없는 사진도 판별기를 훈련하는 데 쓰이는 이유입니다.

## 질문을 열 배 늘리면

![MNIST에서 질의를 100건에서 1,000건으로 늘리자 학생 정확도는 98.00%에서 98.10%로, 엡실론 상한은 2.04에서 8.03으로 바뀌었습니다.]({{ '/img/reviews/2016/openai-research-private-training-data/figure.png' | relative_url }})

MNIST 학생 모델의 정확도와 프라이버시 보장 상한을 같은 조건에서 비교했습니다. (출처: [논문 그림 4를 재구성한 표](https://arxiv.org/pdf/1610.05755v4#page=9))
{: .caption}

차등 프라이버시는 학습 자료 한 건이 달라져도 어떤 출력이 나올 확률이 얼마나 달라질 수 있는지 제한합니다. δ를 고정하면 ε 상한이 작을수록 더 엄격하게 제한합니다. ε를 유출 확률로 읽으면 안 됩니다. 이 실험에서는 δ를 10의 마이너스 5승으로 고정했습니다. (출처: [논문 3절](https://arxiv.org/pdf/1610.05755v4#page=5) · [논문 그림 4](https://arxiv.org/pdf/1610.05755v4#page=9))

평가용으로 남긴 사진은 1,000장입니다. 정확도 차이 0.10%포인트는 이 분모에 대입하면 한 장 차이입니다. 연구팀도 전체 테스트 세트에서 평가할 때보다 정확도 측정값이 더 흔들릴 수 있다고 적었습니다. 반면 거리의 집 번호 사진을 분류하는 SVHN에서는 500건에서 1,000건으로 질의를 늘렸을 때 정확도가 82.72%에서 90.66%로 올랐습니다. 이때 ε 상한은 5.04에서 8.19로 커졌습니다. 여기서는 평가 자료가 16,032장이고 δ도 10의 마이너스 6승으로 다릅니다. (출처: [논문 그림 4와 실험 조건](https://arxiv.org/pdf/1610.05755v4#page=9))

이 결과를 다른 분류 문제에 적용한다면 먼저 학생이 볼 수 있는 라벨 없는 자료부터 세어 보겠습니다. 그 자료에 실제로 구분하려는 대상이 골고루 들어 있는지 확인한 뒤에야, 교사에게 더 물어봤을 때 얻는 정확도와 프라이버시 비용을 비교할 수 있습니다.
