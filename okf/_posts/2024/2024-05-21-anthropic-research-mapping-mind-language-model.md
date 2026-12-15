---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.05.21) 3,355만 개 중 한 토큰에 몇 개가 켜질까?"
description: "Claude 3 Sonnet의 중간 층을 분석한 세 가지 특징 사전에서 토큰당 활성 특징 수와 미활성 비율을 비교하고 금문교와 샌프란시스코 사례를 살펴본다."
date: "2024-05-21"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/mapping-mind-language-model"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T09:52:46+09:00"
sources:
  - id: "article-15c70876-9e99-4bf9-87ee-05876a6f12ac"
    resource: "https://www.anthropic.com/research/mapping-mind-language-model"
    title: "Mapping the mind of a large language model"
    last_modified: "2026-11-13T22:37:05.592Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-mapping/cover.jpg"
---

Anthropic이 공개한 금문교 그림을 확대해 보니 한글이 보인다. 영어로 쓴 다리 이름, 일본어와 한국어로 된 설명, 금문교 사진에 같은 특징이 반응했다. 흥미로운 건 이 특징을 찾는 데 쓴 희소 오토인코더(SAE)가 학습할 때 본 데이터다. 연구진은 텍스트를 읽은 Claude 3 Sonnet의 내부 상태만 모아서 SAE를 훈련했다. 이 학습 데이터에는 사진이 한 장도 없었다. (출처: [Anthropic의 금문교 사례](https://www.anthropic.com/research/mapping-mind-language-model) · [다국어 예시 원본](https://assets.claude.com/c896a301ad3d1ef4237cb05b68d78b467c444097.png) · [논문의 학습 데이터 설명](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#discussion-limitations))

## 금문교에 반응한 건 무엇일까

언어 모델의 내부 상태는 숫자가 길게 늘어선 벡터다. 하나의 개념을 표현하는 데 여러 뉴런이 관여하고 같은 뉴런이 여러 개념의 표현에 참여한다. 그래서 특정 뉴런 하나만 골라서는 그 뉴런이 무엇을 나타내는지 설명하기 어렵다. 연구진은 여러 입력에서 반복해서 나타나는 활성 패턴을 찾았다. 이런 패턴을 특징(feature)이라고 부른다. (출처: [Anthropic의 특징 사전 설명](https://www.anthropic.com/research/mapping-mind-language-model))

[4월 연구 노트]({{site.baseurl}}/2024/04/26/anthropic-research-circuits-updates-april-2024/)에서 다룬 SAE는 특징들을 조합해 원래 신호를 복원하는 법을 배운다. 이번에는 Claude 3 Sonnet이 계산을 절반쯤 마친 시점에 각 토큰의 잔차 스트림을 기록했다. 앞선 층에서 다음 층으로 넘겨주는 이 벡터가 SAE의 입력이다. 사전에 있는 각 특징은 이번 입력을 복원할 때 얼마나 강하게 참여하는지에 따라 활성값을 갖는다. (출처: [희소 오토인코더의 구조](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#scaling-sparse-autoencoders) · [실험 대상 층](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#scaling-sae-experiments))

![영어로 쓴 금문교 이름, 한국어와 일본어 설명, 금문교 사진에서 같은 특징이 활성화된 사례]({{site.baseurl}}/img/reviews/2024/anthropic-research-mapping/bridge.png)

금문교 특징에 반응이 나타난 입력 유형을 원문에서 골랐다. 화살표는 반응 여부만 나타낸다. (출처: [Anthropic의 금문교 그림](https://assets.claude.com/c896a301ad3d1ef4237cb05b68d78b467c444097.png) · [논문에 실린 특징 예시](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#assessing-tour))
{: .caption}

이 특징의 번호는 34M/31164353이다. 앞부분은 분석에 쓴 사전의 크기, 뒷부분은 그 사전 안에서 특징을 찾아보기 위한 번호다. 텍스트에서 찾은 방향이 사진을 처리할 때도 나타났다는 점이 중요하다. 사진을 본 적이 없다는 설명은 이 분석 도구의 학습 과정에만 해당한다. (출처: [금문교 특징의 식별자](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#assessing-tour) · [이미지에 대한 일반화](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#discussion-limitations))

## 사전 크기와 한 번에 쓰는 특징 수

연구진은 같은 모델에 크기가 다른 SAE 세 개를 학습했다. 가장 큰 사전은 33,554,432개의 특징을 담을 수 있다. 원문은 편의상 이 사전을 34M이라고 부른다. 이 숫자를 곧바로 Claude가 아는 개념의 수로 읽으면 곤란하다. 사전의 크기는 연구진이 실험을 설계하면서 정한 값이다. (출처: [Our SAE experiments](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#scaling-sae-experiments))

![세 사전의 크기는 약 100만, 400만, 3,400만이며 토큰당 활성 특징 수는 세 경우 모두 평균 300개 미만이다]({{site.baseurl}}/img/reviews/2024/anthropic-research-mapping/capacity.png)

토큰별로 활성값이 0이 아닌 특징을 세고 평균을 구했다. 연구진은 세 경우 모두 300개 미만이라고 보고했다. (출처: [세 SAE의 크기와 활성 특징 수](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#scaling-sae-experiments))
{: .caption}

가장 큰 사전에서 이 비율의 상한을 계산해 보자. 300을 33,554,432로 나누고 100을 곱하면 약 0.000894%다. 실제 평균은 300개보다 작으니 사전 전체의 **0.0009% 미만**이 한 토큰에서 켜진 셈이다. 개별 토큰마다 300개를 넘지 않는다는 뜻은 아니다. (출처: [계산에 사용한 사전 크기와 평균의 상한](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#scaling-sae-experiments))

## 표본 전체에서 한 번도 켜지지 않은 특징

이번에는 토큰 하나를 고르는 대신 특징 하나를 고정한다. 학습이 끝난 시점에 토큰 1,000만 개를 살펴보고 그 특징이 한 번이라도 켜졌는지 확인한다. 연구진은 이 표본에서 한 번도 켜지지 않은 특징을 ‘dead feature’로 분류했다. 그 비율은 1M에서 약 2%, 4M에서 약 35%, 34M에서 약 65%였다. 다른 입력에서도 영원히 켜지지 않는다는 판정은 아니다. (출처: [미활성 특징의 정의와 비율](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#scaling-sae-experiments))

같은 문단에 65%라는 숫자가 한 번 더 나온다. 세 SAE 모두 원래 모델의 활성값이 보인 분산을 최소 65% 설명했다. 앞에서 나온 약 65%는 가장 큰 사전의 전체 특징 중 표본에서 한 번도 켜지지 않은 특징의 비율이다. 같은 숫자여도 무엇을 기준으로 나눴는지가 다르다. (출처: [활성값의 분산과 미활성 특징 비율](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#scaling-sae-experiments))

## 샌프란시스코 하나가 열한 개로 나뉜다

가장 큰 사전에는 표본 내내 조용했던 특징이 많았다. 그래도 사전을 키워야 볼 수 있는 차이가 있었다. 연구진은 작은 사전의 한 특징이 큰 사전에서는 관련된 여러 특징으로 나뉘는 현상을 특징 분할(feature splitting)이라고 불렀다. (출처: [금문교에 가까운 특징들과 특징 분할](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#feature-survey-neighborhoods-golden))

![샌프란시스코에 대응한 특징 하나가 4M 사전에서는 두 개, 34M 사전에서는 열한 개로 나뉜 사례]({{site.baseurl}}/img/reviews/2024/anthropic-research-mapping/split.png)

같은 모델을 서로 다른 크기의 사전으로 분석한 사례다. 점 하나가 특징 하나를 뜻한다. (출처: [샌프란시스코 특징 비교](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#feature-survey-neighborhoods-golden))
{: .caption}

금문교 주변에서 연구진이 찾은 지진 관련 특징들은 또 다른 경우다. 4M과 34M 사전에서 보인 이 특징들과 비슷한 항목을 1M 사전의 해당 영역에서는 찾기 어려웠다. 같은 모델을 분석해도 도구의 크기에 따라 드러나는 구분이 달라진다. 작은 사전에서 지진 관련 특징을 찾지 못했다는 사실만으로 모델이 지진을 모른다고 결론낼 수 없는 이유다. (출처: [지진 관련 특징의 비교](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#feature-survey-neighborhoods-golden))

결국 3,355만 개는 분석 도구가 준비한 자리 수이고, 평균 300개 미만은 한 토큰을 복원할 때 사용한 특징 수다. 여기서 금문교처럼 이름을 붙일 수 있는 특징을 발견해도 모델이 답을 만들 때 여러 특징을 어떻게 조합했는지는 따로 추적해야 한다. 연구진도 복원 오차와 희소성만으로 사람이 이해하기 좋은 특징을 찾았는지 평가하기 어렵다고 짚었다. (출처: [연구의 한계](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#discussion-limitations) · [Anthropic Research 원문](https://www.anthropic.com/research/mapping-mind-language-model))
