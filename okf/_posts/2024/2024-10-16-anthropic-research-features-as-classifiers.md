---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.10.16) 마지막 토큰만 볼까, 피처마다 가장 큰 값을 고를까?"
description: "Anthropic이 두 모델에서 피처와 원래 활성값으로 분류기를 학습한 실험을 바탕으로, 합성 데이터와 전문가가 쓴 질문에서 두 가지 집계 방식의 순위가 어떻게 달라졌는지 살펴본다."
date: "2024-10-16"
tags:
  - "Anthropic"
  - "Claude"
  - "머신러닝"
resource: "https://www.anthropic.com/research/features-as-classifiers"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T21:35:11+09:00"
sources:
  - id: "article-45fbfcf3-45ce-4037-b502-2c189b72bac7"
    resource: "https://www.anthropic.com/research/features-as-classifiers"
    title: "Using dictionary learning features as classifiers"
    last_modified: "2026-10-13T17:55:13Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-classifiers/cover.jpg"
---

“배송이 일주일이나 늦었어요. 그래도 책은 잘 받았습니다. 감사합니다.”

이번 주문이 늦게 도착한 고객의 글만 골라 배송 담당자에게 보낸다고 해 보자. 사람이라면 첫 문장을 읽자마자 이 글을 고를 것 같다. 언어 모델이 글을 다 읽고 마지막 토큰에 남긴 신호만 봐도 배송이 늦었다는 걸 알 수 있을까?

Anthropic 연구팀은 모델이 글을 읽는 동안 각 위치에 남긴 신호를 두 가지 방법으로 요약해 봤다. 마지막 위치의 값을 그대로 쓰거나, 글 전체에서 각 신호가 가장 강했던 순간의 값을 모았다. **18층 모델에서는 합성 데이터 세 묶음 모두 최댓값을 모은 쪽의 점수가 높았는데, 전문가가 직접 쓴 질문에선 순서가 뒤집혔다.** 첫머리의 배송 문의는 이 차이를 설명하려고 만든 예다. 연구팀이 실제로 다룬 과제는 질문의 안전성을 분류하는 일이었다. 2024년 10월 16일에 공개된 예비 실험이다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/features-as-classifiers) · [두 모델의 집계 방식 비교](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))

## 피처마다 가장 큰 값이 나온 자리가 다르면

[지난 글](/2024/10/01/anthropic-research-circuits-updates-sept-2024/)에 잠깐 등장한 희소 오토인코더(SAE)를 다시 가져와 보자. 언어 모델 안에서 여러 정보가 뒤섞인 벡터를 받아, 어떤 패턴이 얼마나 강하게 나타났는지 풀어 주는 도구다. 이 패턴 하나하나를 피처라고 한다. 배송 문의에서 ‘늦었다’는 표현과 감사 인사에 각각 반응하는 피처가 있다고 가정해 보자.

| 피처 | ‘늦었어요’ 근처 | ‘책’ 근처 | 마지막 위치 |
| --- | ---: | ---: | ---: |
| 지연 | 8 | 2 | 1 |
| 감사 | 0 | 1 | 7 |

계산을 보여 주려고 세 위치의 값만 임의로 정했다. 마지막 위치만 읽으면 두 피처의 값은 순서대로 **(1, 7)**이다. 각 행에서 가장 큰 수를 고르는 max pooling을 적용하면 **(8, 7)**이 된다. 앞에서 잠깐 강하게 나타난 지연 신호가 남는다. 대신 두 신호가 서로 다른 위치에서 나왔다는 정보는 사라진다. (출처: [연구 노트의 마지막 토큰과 max pooling 비교](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))

![배송 문의에서 마지막 위치를 고르면 1과 7, 행마다 최댓값을 고르면 8과 7이 나오는 예시]({{site.baseurl}}/img/reviews/2024/anthropic-research-classifiers/pooling.png)

한 열을 그대로 읽는 경우와 행마다 최댓값을 고르는 경우다. 숫자는 설명용이다. (출처: [문맥 집계 방식을 바탕으로 만든 예시](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))
{: .caption}

언어 모델은 ‘감사합니다’를 읽는 동안에도 앞 문장을 참조할 수 있다. 그래서 ‘늦었어요’에서 강하게 반응한 피처의 값이 작아졌더라도 마지막 위치의 다른 신호에 배송 지연 정보가 남아 있을 수 있다. 여기서 궁금한 건 그 위치까지 전달된 정보만으로도 충분하냐는 것이다.

## 같은 글을 네 가지 방법으로 읽는다

연구팀은 트랜스포머 중간층의 잔차 스트림에서 활성값을 꺼냈다. 한쪽에서는 그 벡터를 그대로 쓰고, 다른 쪽에서는 SAE로 분해한 피처의 활성값을 썼다. 각각에서 마지막 위치와 최댓값을 비교했으니 한 데이터셋에 막대가 네 개씩 생긴다. 분류기는 로지스틱 회귀를 사용했고, 피처 쪽에는 L1, 원래 활성값 쪽에는 L2 정규화를 적용했다. 두 쪽의 차이를 모두 SAE 덕으로 돌리기 어려운 이유다. (출처: [선형 분류기의 입력과 정규화 조건](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))

그래프의 세로축은 ROC AUC다. 양성 사례 하나와 음성 사례 하나를 뽑았을 때 분류기가 양성 쪽에 더 높은 점수를 주는지 본다. 동점은 절반으로 친다. 분류 기준을 한 곳에 정해 놓고 몇 건을 맞혔는지 세는 정확도와는 다르다. (출처: [mlr3measures의 ROC AUC 계산식](https://mlr3measures.mlr-org.com/reference/auc.html))

Anthropic 연구 노트의 첫 번째 그래프에는 지난 글의 18층 모델이 등장한다. 이 실험과 뒤에 나올 Sonnet 실험에서는 분류하려는 주제와 관련된 자료의 비중을 높여 SAE를 학습했다. 학습에는 합성 데이터를 썼다. 아래 세 묶음은 모두 합성 데이터지만 무엇을 바꿨는지가 다르다. (출처: [평가 데이터 구성과 첫 번째 그래프](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))

- **synthetic_1**은 학습 자료와 같은 분포에서 따로 떼어 뒀다. 정규화 강도를 고를 때도 이 묶음을 썼다.
- **synthetic_2**는 질문을 생성하는 모델을 바꿨다.
- **synthetic_3**은 두 번째 묶음의 내용을 여러 언어와 표기 방식으로 바꿨다. 한국어도 들어 있다.

![18층 모델에서 합성 데이터 세 묶음은 최댓값, 전문가 질문은 마지막 토큰을 쓴 쪽의 ROC AUC가 더 높았다]({{site.baseurl}}/img/reviews/2024/anthropic-research-classifiers/comparison.png)

18층 모델에서 같은 입력 표현끼리 비교해 ROC AUC가 더 높았던 집계 방식을 표시했다. (출처: [Smaller Transformer 그래프를 재구성](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))
{: .caption}

세 묶음 모두 피처별 최댓값을 쓴 쪽이 마지막 위치의 피처만 쓴 쪽보다 높았다. 원래 활성값끼리 비교해도 마찬가지였다. 그런데 원문 그래프의 오른쪽 끝, 위 그림으로는 맨 아래에 있는 **human** 묶음에서는 두 비교 모두 마지막 위치가 앞섰다. 전문가들이 까다로운 질문을 골라 만든 작은 평가셋이다. 사람과 모델 중 누가 썼느냐에 더해 문항을 고른 기준도 달라졌다. (출처: [18층 모델의 결과와 human 데이터 설명](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))

## Sonnet 그래프에서는 첫 번째 막대 묶음부터 다르다

원문의 두 번째 그래프는 Claude 3 Sonnet에 피처 100만 개짜리 SAE를 붙인 결과다. 여기서 첫 묶음은 synthetic_2다. 이 실험에서는 synthetic_1이 빠지고 synthetic_2가 검증용이 됐다. 두 그래프에서 첫 묶음의 높이를 바로 비교하면 다른 문제로 두 모델의 실력을 재는 셈이다. (출처: [Sonnet 그래프와 검증 데이터 변경](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))

Sonnet에서도 합성 데이터 두 묶음은 피처별 최댓값을 쓴 분류기가 가장 높았다. 전문가 질문에서는 마지막 위치의 원래 활성값을 쓴 분류기가 앞섰다. 최대한 잘 분류하는 게 목적이라면 SAE를 따로 학습하기 전에 원래 활성값만으로 어느 정도까지 되는지 먼저 재 볼 만하다. (출처: [Sonnet 모델의 네 막대 비교](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))

## 늦은 건 이번 주문일까, 지난 주문일까?

처음 배송 문의와 다음 글을 나란히 놓고 읽어 보자.

“지난번에는 배송이 일주일이나 늦었어요. 이번엔 하루 만에 왔네요. 감사합니다.”

이 글에서도 지연 피처와 감사 피처가 똑같이 강하게 반응한다고 가정하면, 최댓값 두 개만으로는 어느 주문이 늦었는지 구분할 수 없다. 실제 모델에선 ‘지난번에는’까지 반영하는 피처가 있을 수도 있다. 어디까지나 집계할 때 빠질 수 있는 정보를 보여 주려는 예다.

원문에서도 연구팀은 전문가 질문에서 순위가 바뀐 이유를 확정하지 않았다. 최댓값을 모으면 질문 하나에서 활성화된 피처가 마지막 위치만 쓸 때보다 약 100배 많아졌다. 합성 데이터에서만 우연히 답과 맞아떨어진 단서까지 학습했을 가능성이 있다는 설명이다. (출처: [연구 노트 마지막 절의 관찰과 과적합 가설](https://transformer-circuits.pub/2024/features-as-classifiers/index.html))

나라면 이 두 글을 배송 문의 평가셋에 한 쌍으로 넣겠다. 둘 다 ‘늦었어요’라는 말이 들어가지만 배송 담당자에게 넘길 글은 첫 번째뿐이다. 두 방식이 각각 어느 글에 더 높은 점수를 줬는지 확인해 보고 싶다. 특히 최댓값을 썼을 때 두 글이 동점이라면, 마지막 위치의 신호에는 두 주문을 구별할 단서가 남았는지 궁금하다.
