---
type: "Blog Post"
title: "[OpenAI][Publication] (16.06.16) 생성 모델은 데이터의 어떤 특징을 배울까"
description: "생성 모델이 이미지 분포를 학습하는 세 가지 방법을 비교하고 GAN의 다양성을 평가한 실험을 살펴봅니다."
date: "2016-06-16"
tags:
  - "OpenAI"
resource: "https://openai.com/index/generative-models/"
generated:
  by: "process:openai-research"
  at: "2026-12-26T23:09:42+09:00"
sources:
  - id: "7dhdExMj2jFmTXdmDbugzY"
    resource: "https://openai.com/index/generative-models/"
    title: "Generative models"
    last_modified: "2026-12-18T01:15:16.389Z"
  - id: "arXiv:1606.03498v1"
    resource: "https://arxiv.org/abs/1606.03498v1"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-generative-models/cover.jpg"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/i28y1a2d4lU"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=i28y1a2d4lU">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

침실 사진을 생성하는 모델이 있다고 해보죠. 침대 양옆에 협탁이 있고 벽에는 창문도 있습니다. 그럴듯한 한 장이 나왔습니다. 그런데 다른 숫자를 넣어도 계속 같은 침실이 나온다면, 이 모델이 침실 사진을 잘 배웠다고 할 수 있을까요?

OpenAI가 2016년 6월에 쓴 글은 생성 모델에 임의의 값을 입력해 이미지를 만드는 장면에서 출발합니다. 한 장을 보고 완성도를 따져 보는 일과 여러 장을 모아 어떤 사진이 얼마나 자주 나오는지 살피는 일은 서로 다른 질문에 답합니다. 두 번째 질문까지 생각해야 생성 모델이 학습하는 대상인 **분포**가 보입니다. (출처: [OpenAI의 생성 모델 해설](https://openai.com/index/generative-models/))

## 사진과 같은 개수의 숫자를 뽑으면 될까

가로세로가 각각 32픽셀인 컬러 사진을 생각해 보겠습니다. 픽셀마다 빨강, 초록, 파랑의 밝기를 하나씩 두면 사진 한 장에 3,072개의 값이 필요합니다. 각 값을 따로 무작위로 뽑아 채우면 옆 픽셀끼리 이어지는 선이나 벽의 질감을 기대하기 어렵습니다.

DCGAN의 생성자는 임의로 뽑은 코드에서 시작합니다. 학습을 거치면서 코드 속 여러 값이 함께 작용해 이미지의 여러 부분을 결정하게 됩니다. 같은 코드를 조금씩 바꾸며 결과를 비교할 수 있는 이유입니다. 다만 코드의 특정 좌표 하나가 반드시 창문의 개수처럼 사람이 붙인 개념 하나에 대응할 필요는 없습니다. (출처: [OpenAI의 DCGAN 사례](https://openai.com/index/generative-models/#dcgan))

## 정답 사진이 없을 때 무엇으로 학습할까

고양이 사진을 분류할 때는 예측을 정답 라벨과 비교하면 됩니다. 생성자에 임의의 코드를 하나 넣었을 때는 이 코드가 어느 사진을 만들어야 하는지 정해져 있지 않습니다. 당시 글에서 소개한 세 방법은 이 상황에서 학습에 필요한 신호를 서로 다른 곳에서 얻습니다. (출처: [생성 모델의 세 접근법](https://openai.com/index/generative-models/#three-approaches-to-generative-models))

| 방법 | 학습할 때 보는 것 | 이미지를 만들 때 하는 일 |
| --- | --- | --- |
| GAN | 판별자가 실제 사진과 생성한 사진을 얼마나 잘 구분하는가 | 무작위 코드를 생성자에 넣어 이미지를 얻습니다. |
| VAE | 입력을 얼마나 잘 복원하는가, 인코더의 분포가 사전분포와 얼마나 다른가 | 잠재 변수를 뽑아 디코더에 넣습니다. |
| PixelRNN | 앞서 본 픽셀을 조건으로 다음 픽셀에 얼마나 높은 확률을 주는가 | 이미 뽑은 픽셀에 따라 다음 픽셀을 순차적으로 뽑습니다. |

예를 들어 흑백 이미지의 픽셀을 순서대로 $`x_1,\dots,x_n`$이라고 하겠습니다. 각 위치에서 앞부분을 이미 알고 있다고 두면 이미지 전체의 확률을 다음과 같이 쓸 수 있습니다. (출처: [PixelRNN 논문 2절](https://arxiv.org/pdf/1601.06759v3#page=2))

```math
p(x)=\prod_{i=1}^{n}p(x_i\mid x_1,\dots,x_{i-1})
```

훈련할 때는 원본 사진에 다음 픽셀의 값까지 들어 있습니다. 새 사진을 만들 때는 아직 채우지 않은 칸에 어떤 값이 들어갈지 모릅니다. 앞에서 뽑은 결과를 기다려야 다음 칸의 조건이 정해집니다. 이 차이 때문에 학습 목표를 비교적 쉽게 적을 수 있어도 생성에는 시간이 걸립니다.

## 같은 침실만 만드는 생성자를 판별자가 알아볼까

판별자에게 사진을 한 장씩 보여 준다고 해보죠. 같은 침실만 반복해서 만들어도 매번 한 장의 완성도는 높을 수 있습니다. 생성자가 데이터의 일부에만 몰리는 현상을 확인하려면 표본끼리 얼마나 닮았는지도 살펴야 합니다.

원문에 연결된 논문 *Improved Techniques for Training GANs*는 미니배치 안의 다른 표본을 함께 보는 방법을 제안했습니다. 판별자의 중간 표현을 변환한 뒤 표본 사이의 거리를 계산하고, 가까울수록 큰 값을 주는 유사도를 더합니다. 비슷한 표본이 많으면 이 합이 커집니다. 판별자가 사진 자체의 특징과 함께 이 값도 이용하게 하는 방법이 minibatch discrimination입니다. (출처: [논문 3.2절](https://arxiv.org/pdf/1606.03498v1#page=3))

그렇다면 이 기능을 빼면 결과가 얼마나 달라질까요? 논문 표 3은 CIFAR-10 실험에서 이미지 50,000장으로 계산한 Inception Score를 비교합니다. 아래의 ±는 논문에 표시된 표준편차입니다. (출처: [논문 표 3과 실험 조건](https://arxiv.org/pdf/1606.03498v1#page=8))

| 비교 조건 | Inception Score |
| --- | ---: |
| 실제 이미지 | 11.24 ± 0.12 |
| 연구진이 사용한 기법 조합 | 8.09 ± 0.07 |
| 위 조합에서 미니배치 특징 제거 | 3.87 ± 0.03 |

![CIFAR-10에서 미니배치 특징 제거 전후 Inception Score가 8.09에서 3.87로 달라짐]({{ '/img/reviews/2016/openai-research-generative-models/figure.png' | relative_url }})

가운데와 아래 막대를 비교하면 같은 조합에서 미니배치 특징을 뺀 영향을 볼 수 있다. (출처: [논문 표 3의 평균값으로 재구성](https://arxiv.org/pdf/1606.03498v1#page=8))
{: .caption}

여기서 연구진의 조합에는 논문이 소개한 기법 중 feature matching과 historical averaging은 들어 있지 않습니다. 세 번째 행은 그 조합에서 미니배치 특징을 뺀 조건입니다. 실제 이미지와 생성 이미지의 차이를 알고 싶다면 첫 두 행을, 해당 특징을 제거한 영향을 보려면 뒤의 두 행을 비교해야 합니다. (출처: [논문 표 3 설명](https://arxiv.org/pdf/1606.03498v1#page=8))

## 점수가 높으면 방의 배치도 다양할까

Inception Score는 분류기가 개별 이미지에 대해서는 특정 부류에 높은 확률을 주고, 전체 묶음에 대해서는 여러 부류에 확률이 퍼질 때 높아집니다. 한 장의 예측 분포와 전체 평균 분포 사이의 KL 발산을 이용하는 이유입니다. (출처: [논문 4절](https://arxiv.org/pdf/1606.03498v1#page=4))

처음의 침실 예시에는 이 점수를 그대로 쓰기 어려운 이유가 있습니다. 침대와 창문의 배치가 제각각이어도 분류기가 전부 같은 부류로 분류하면 그 안의 차이는 점수에 잘 드러나지 않습니다. 같은 방을 되풀이하는지 궁금하다면 입력 코드를 여러 개 뽑아 결과를 늘어놓고 서로 비슷한 사진끼리 묶어 보는 편이 질문에 더 가깝습니다.
