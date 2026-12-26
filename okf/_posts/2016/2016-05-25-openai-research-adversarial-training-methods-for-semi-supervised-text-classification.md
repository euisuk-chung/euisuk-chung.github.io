---
type: "Blog Post"
title: "[OpenAI][Publication] (16.05.25) 텍스트 분류에서 단어 임베딩에 작은 교란을 주는 이유"
description: "영화 리뷰의 임베딩에서 교란 방향을 고르는 두 방법을 비교하고 정답이 없는 데이터가 학습에 어떻게 쓰이는지 설명합니다."
date: "2016-05-25"
tags:
  - "OpenAI"
resource: "https://openai.com/index/adversarial-training-methods-for-semi-supervised-text-classification/"
generated:
  by: "process:openai-research"
  at: "2026-12-26T23:09:42+09:00"
sources:
  - id: "3jmQcCkuF8PQ8eGn5kx9LO"
    resource: "https://openai.com/index/adversarial-training-methods-for-semi-supervised-text-classification/"
    title: "Adversarial training methods for semi-supervised text classification"
    last_modified: "2026-12-17T22:53:57.031Z"
  - id: "arXiv:1605.07725v4"
    resource: "https://arxiv.org/abs/1605.07725v4"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-adversarial-training-methods-for-semi-supervised-text-classification/cover.jpg"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/blXlZYNmbEk"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=blXlZYNmbEk">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

“이 영화는 좋았다”에서 ‘좋았다’를 ‘싫었다’로 바꾸면 정답도 바뀝니다. 영화 리뷰 분류기가 두 문장을 보고 서로 다른 답을 냈다고 해서 문제가 있다고 하긴 어렵죠. 그렇다면 의미를 뒤집을 단어를 직접 고르지 않고도 분류기가 작은 변화에 얼마나 민감한지 알아볼 수 있을까요?

2016년 5월 OpenAI가 소개한 연구에서는 문장을 신경망에 입력하는 과정을 한 단계 더 따라갑니다. 단어를 숫자 벡터로 바꾼 직후에 작은 변화를 줍니다. 당시 발표와 수정 시점을 구분하기 위해, 아래 식과 실험 수치는 2021년 11월에 수정된 논문 4판을 기준으로 읽었습니다. (출처: [OpenAI 연구 소개](https://openai.com/index/adversarial-training-methods-for-semi-supervised-text-classification/) · [논문 버전 기록](https://arxiv.org/abs/1605.07725v4))

## 단어를 고른 뒤에는 연속적인 공간이 있습니다

단어를 사전의 번호로 나타내면 123번 단어와 124번 단어가 비슷하다는 보장이 없습니다. 번호에 0.01을 더한 값을 어디에서 찾아야 할지도 애매합니다. 반면 임베딩 테이블에서 단어에 해당하는 행을 꺼내고 나면 벡터의 각 성분을 조금씩 조절할 수 있습니다.

연구진은 문장의 단어 임베딩을 순서대로 모은 입력을 만들고 그 위에 교란을 더했습니다. 변형된 벡터가 사전에 있는 단어와 일치할 필요는 없습니다. 이 벡터열을 LSTM에 넣고 마지막 출력을 이용해 문장을 분류합니다. 임베딩 자체의 크기를 키우면 같은 교란이 상대적으로 작아지는 문제도 있어서 단어 빈도를 고려해 임베딩을 정규화했습니다. (출처: [논문 그림 1과 3절](https://arxiv.org/pdf/1605.07725v4#page=2))

## 정답이 있는 리뷰에서 방향을 고르는 법

긍정으로 표시된 리뷰가 하나 있다고 해보죠. 임베딩을 조금 움직일 수 있다면 어느 방향으로 움직였을 때 긍정이라는 정답을 가장 놓치기 쉬울까요? 현재 모델에서 정답에 대한 손실을 키우는 방향을 구한 뒤 그 입력으로도 긍정을 맞히도록 훈련하는 방식이 적대적 학습입니다.

문장의 임베딩을 이어 붙인 벡터를 $`s`$, 정답을 $`y`$라고 하겠습니다. 아래는 논문 식을 음의 로그우도 손실 기준으로 다시 쓴 근사식입니다. (출처: [논문 식 5와 6](https://arxiv.org/pdf/1605.07725v4#page=3))

```math
q = \nabla_s[-\log p(y\mid s)], \qquad
r = \epsilon \frac{q}{\lVert q\rVert_2}
```

경사가 0이 아닐 때 길이로 나누면 방향이 남습니다. 여기에 허용한 크기를 곱합니다. 손실이 국소적으로 직선처럼 변한다고 보면 같은 거리만큼 움직일 때 손실이 가장 가파르게 증가하는 방향입니다. 문장을 구성하는 모든 단어를 각각 같은 거리만큼 움직인다는 의미는 아닙니다.

## 별점이 없는 리뷰도 쓸 수 있을까

정답이 없으면 위 식의 첫 항부터 계산하기 어렵습니다. 이때는 원래 리뷰에 대해 모델이 내놓은 예측 분포를 기준으로 삼습니다. 임베딩에 변화를 줬을 때 그 분포가 얼마나 달라지는지 KL 발산으로 측정합니다. 허용 범위 안에서 두 분포의 차이가 커지는 방향을 근사한 다음, 그 차이를 줄이도록 모델을 학습합니다. 이게 가상 적대적 학습입니다. (출처: [논문 3절과 식 8](https://arxiv.org/pdf/1605.07725v4#page=4))

원래 모델이 긍정에 0.6, 부정에 0.4를 줬다고 해보겠습니다. 이 두 숫자가 비교의 기준이 됩니다. 긍정을 확정 정답으로 저장하는 경우와 달리 모델이 어느 정도 망설였는지도 남습니다. 대신 원래 판단이 틀렸더라도 주변의 예측이 그와 비슷하게 유지될 수 있습니다. 예측이 안정적이라는 사실만으로 분류가 정확하다고 볼 수 없는 이유입니다.

## IMDB에서 임의로 흔들었을 때와 비교하기

IMDB의 학습용 리뷰는 정답이 있는 25,000개와 정답이 없는 50,000개로 구성됐고, 테스트에는 25,000개를 썼습니다. 아래는 논문에서 양방향 LSTM을 별도로 표시한 행을 제외하고, 교란을 주는 방법에 따라 비교한 결과입니다. (출처: [논문 표 1](https://arxiv.org/pdf/1605.07725v4#page=4) · [논문 표 2](https://arxiv.org/pdf/1605.07725v4#page=7))

| 학습 방식 | 테스트 오류율 |
| --- | ---: |
| 임베딩을 정규화한 기준 모델 | 7.39% |
| 정답이 있는 리뷰에 무작위 교란 | 7.20% |
| 두 종류의 리뷰에 무작위 교란 | 6.78% |
| 적대적 학습 | 6.21% |
| 가상 적대적 학습 | 5.91% |
| 적대적 학습과 가상 적대적 학습을 결합 | 6.09% |

![IMDB에서 전체 리뷰에 무작위 교란을 준 경우 오류율 6.78%, 가상 적대적 학습은 5.91%]({{ '/img/reviews/2016/openai-research-adversarial-training-methods-for-semi-supervised-text-classification/figure.png' | relative_url }})

정답이 없는 리뷰까지 활용한 두 조건의 오류율 차이는 0.87%포인트다. (출처: [논문 표 2의 수치로 재구성](https://arxiv.org/pdf/1605.07725v4#page=7))
{: .caption}

먼저 정답이 없는 리뷰까지 사용한 무작위 교란과 가상 적대적 학습을 비교해 보겠습니다. 오류율 차이는 0.87%포인트입니다. 어디로 움직일지 모델의 예측을 보고 정한 쪽이 더 낮았습니다. 두 학습법을 합친 행은 6.09%로, 가상 적대적 학습만 쓴 행보다 조금 높습니다. 방법을 하나 더 붙였다고 개선 폭도 더해지지는 않았습니다. (출처: [논문 표 2와 분석](https://arxiv.org/pdf/1605.07725v4#page=7))

처음 예문으로 돌아가면, 이 실험은 사람이 단어 하나를 바꿔 썼을 때 의미가 보존되는지 판정하지 않습니다. 임베딩 근방에서 예측을 안정시키는 방식이 영화 리뷰 분류에 도움이 되는지 본 실험입니다. 오탈자나 실제 표현 변경에도 모델이 잘 견디는지 묻고 싶다면 정답을 유지하는 문장 쌍을 따로 준비해야 합니다.
