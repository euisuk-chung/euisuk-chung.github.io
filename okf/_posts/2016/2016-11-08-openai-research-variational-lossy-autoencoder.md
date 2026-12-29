---
type: "Blog Post"
title: "[OpenAI][Publication] (16.11.08) 손실을 허용하는 변분 오토인코더"
description: "변분 오토인코더에서 디코더가 볼 수 있는 주변 픽셀의 범위가 잠재 코드에 남을 정보를 어떻게 바꾸는지 살펴봅니다."
date: "2016-11-08"
tags:
  - "OpenAI"
resource: "https://openai.com/index/variational-lossy-autoencoder/"
generated:
  by: "process:openai-research"
  at: "2026-12-28T21:10:50+09:00"
sources:
  - id: "5YXhqjEJMBHyB13wF3LhEO"
    resource: "https://openai.com/index/variational-lossy-autoencoder/"
    title: "Variational lossy autoencoder"
    last_modified: "2026-12-18T03:21:39.548Z"
  - id: "arXiv:1611.02731v2"
    resource: "https://arxiv.org/abs/1611.02731v2"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-variational-lossy-autoencoder/cover.jpg"
---

나비 사진을 보고 날개 모양을 기억해 뒀다가 다시 그린다고 해 보겠습니다. 날개 끝의 작은 무늬까지 원본과 똑같아야 할까요? 같은 사진을 복구하려면 필요하겠지만, 실루엣이 비슷한 사진을 찾는 데는 무늬가 달라도 괜찮을 수 있습니다.

그렇다면 모델에 날개 모양과 무늬를 일일이 구별해 주지 않고도 한쪽만 남길 수 있을까요? 2016년 11월 8일 OpenAI가 소개한 Variational Lossy Autoencoder(VLAE)는 디코더가 주변에서 어떤 정보를 얻을 수 있는지 조절합니다. 나비는 설명을 위한 예이고, 아래 실험은 2017년 3월 4일 개정한 논문의 CIFAR-10 결과입니다. (출처: [OpenAI 원문](https://openai.com/index/variational-lossy-autoencoder/) · [Chen 외, 논문 3.1절](https://arxiv.org/pdf/1611.02731v2#page=5))

## 디코더가 잘할수록 잠재 코드가 필요 없어질 수도 있습니다

변분 오토인코더(VAE)의 인코더는 사진을 보고 잠재 코드의 분포를 구합니다. 디코더는 그 분포에서 뽑은 코드를 단서로 사진을 복원합니다. 이때 디코더가 이미 그린 픽셀도 볼 수 있다면 다음 픽셀을 예상할 단서가 두 곳에 생깁니다. (출처: [논문 2절](https://arxiv.org/pdf/1611.02731v2#page=2))

예를 들어 주황색 날개 안쪽을 그리는 중이라면 바로 위와 왼쪽 픽셀도 주황색일 가능성이 큽니다. 디코더가 주변을 보는 것만으로 다음 색을 잘 맞힌다면, 인코더가 매번 그 색을 따로 적어 줬을 때 얻는 이득이 작습니다. 그런데 사진마다 다른 정보를 코드에 남기는 데는 비용이 듭니다.

논문이 이 비용을 설명할 때 쓰는 관점이 Bits-Back Coding입니다. 입력을 전달하는 데 드는 평균 비용을 따져 보면, 모델이 이미지 자체에 할당한 확률 외에 인코더가 추정하는 분포와 실제 모델의 사후분포가 어긋나서 드는 비용이 있습니다. 입력을 x, 잠재 코드를 z로 쓰면 한 이미지에 대한 관계를 이렇게 정리할 수 있습니다. (출처: [논문 2.2절](https://arxiv.org/pdf/1611.02731v2#page=3) · [정보를 담는 비용에 대한 논의](https://arxiv.org/pdf/1611.02731v2#page=4))

```math
\begin{aligned}
-\mathrm{ELBO}(x) &= -\log p(x) \\
&\quad + D_{\mathrm{KL}}(q(z|x)\|p(z|x))
\end{aligned}
```

오른쪽 두 번째 항은 두 분포가 같으면 0입니다. 디코더가 코드 없이도 같은 수준으로 사진을 설명할 수 있다면, 아예 코드를 무시하고 인코더의 분포를 사전분포에 맞추는 편이 이 비용을 없애기 쉽습니다. 저자들은 충분히 표현력이 있는 디코더에서 최적화가 잘돼도 코드가 쓰이지 않을 수 있다고 설명합니다. 모든 디코더가 학습 중에 반드시 이렇게 된다는 예측은 아닙니다. (출처: [논문 4쪽](https://arxiv.org/pdf/1611.02731v2#page=4))

## 주변을 어디까지 보여 줄까

VLAE는 PixelCNN 디코더가 다음 픽셀을 예측할 때 이미 그린 픽셀 중 가까운 일부만 보게 합니다. 이 범위를 수용 영역이라고 합니다. 코드는 계속 볼 수 있습니다. 주변만 보면 충분한 질감은 디코더가 처리할 수 있지만, 멀리 떨어진 두 날개가 같은 윤곽을 이루게 하려면 주변 밖의 정보도 필요합니다. (출처: [논문 3.1절](https://arxiv.org/pdf/1611.02731v2#page=5))

연구팀은 CIFAR-10 사진에 대해 수용 영역을 4×2, 5×3, 7×4로 바꿔 복원 예시를 비교했습니다. 논문의 표기는 현재 픽셀 바로 위에 있는 직사각형의 크기입니다. 같은 줄에서 왼쪽에 있는 픽셀도 폭에 따라 일부 참조합니다. 수용 영역이 넓어질수록 디코더가 더 많은 구조를 주변에서 알아낼 수 있어 잠재 코드에는 좀 더 거친 형태가 남았습니다. (출처: [논문 4.3절](https://arxiv.org/pdf/1611.02731v2#page=9) · [논문 그림 3(a)–(c)](https://arxiv.org/pdf/1611.02731v2#page=10))

그림 3에서 더 재미있는 비교는 (c)와 (d)입니다. 둘 다 7×4인데 (d)는 이웃을 흑백으로만 보여 줍니다. 디코더가 날개 색을 바로 옆에서 베껴 오기 어려워진 셈입니다. 저자들은 두 조건에서 비슷한 수준의 형태 정보가 남았고, 흑백으로 주변을 보여 준 쪽에서는 잠재 코드에 색이 더 잘 보존돼 대상을 알아보기 쉬워졌다고 설명합니다. 이 관찰은 복원 예시를 눈으로 비교한 결과입니다. (출처: [논문 그림 3(c)–(d)](https://arxiv.org/pdf/1611.02731v2#page=10))

## 2.95비트가 알려 주는 것

![CIFAR-10에서 DenseNet 기반 VLAE는 차원당 2.95비트, PixelCNN++는 2.92비트로 보고됐습니다.]({{ '/img/reviews/2016/openai-research-variational-lossy-autoencoder/figure.png' | relative_url }})

CIFAR-10의 우도 평가입니다. VLAE는 중요도 샘플 512개로 우도를 근사했습니다. (출처: [논문 표 5를 재구성한 표](https://arxiv.org/pdf/1611.02731v2#page=9))
{: .caption}

이 지표는 모델이 원본 이미지에 얼마나 높은 확률을 주는지 차원당 비트 수로 환산합니다. 같은 데이터에서는 작은 쪽이 좋습니다. 표 5에서 PixelCNN++는 2.92, DenseNet 기반 VLAE는 2.95입니다. 이 두 숫자를 잠재 코드만 저장한 파일 크기로 보거나, 두 모델이 물체를 분류하는 능력의 차이로 읽을 수는 없습니다. (출처: [논문 표 5](https://arxiv.org/pdf/1611.02731v2#page=9))

가령 나비의 종을 구분하는 데 날개 색이 꼭 필요하다면 어떨까요? 그때는 주변 색을 가린 조건과 그대로 둔 조건에서 잠재 코드만 꺼내 같은 분류기를 학습시켜 보겠습니다. 사진을 잘 설명하는 모델과 내가 나중에 쓸 정보를 코드에 남기는 모델을 같은 평가로 골라도 되는지 확인하는 방법입니다.

같은 논문을 다룬 [Ilya23 영상](https://www.youtube.com/watch?v=OJFFX7x_YxY)에서도 잠재 표현과 디코더의 관계를 살펴볼 수 있습니다.
