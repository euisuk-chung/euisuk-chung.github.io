---
type: "Blog Post"
title: "[Anthropic][Interpretability] (25.02.20) 한 모델에만 나타나는 특징은 왜 해석하기 어려울까"
description: "크로스코더로 두 모델을 비교할 때 한쪽에 치우친 특징에 여러 의미가 섞이는 이유와 공유 특징의 학습 조건을 조정한 실험을 살펴본다."
date: "2025-02-20"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/crosscoder-model-diffing"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T05:29:14+09:00"
sources:
  - id: "article-639f69b3-ce51-4136-acb7-6c86d7a56775"
    resource: "https://www.anthropic.com/research/crosscoder-model-diffing"
    title: "Insights on crosscoder model diffing"
    last_modified: "2026-10-13T17:55:27Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-crossdiff/cover.jpg"
---

기본 모델을 챗봇으로 미세 조정하면 답변이 달라진다. 사용자가 오류를 짚었을 때 “지적해 주셔서 감사합니다”라고 답하는 식이다. 그렇다면 미세 조정한 모델에서만 강하게 나타나는 특징을 찾으면, 챗봇이 새로 배운 행동을 하나씩 짚어 낼 수 있을까?

Anthropic 연구진이 두 모델을 비교해 보니 의외의 결과가 나왔다. 한쪽에 치우친 특징 상당수가 서로 관련 없어 보이는 문맥에서 두루 활성화됐다. 기본 모델 쪽에도 미세 조정한 모델 쪽과 비슷한 수의 특징이 따로 잡혔다. 2025년 2월에 공개한 예비 실험에서 연구진은 이 현상이 두 모델을 비교하는 도구의 학습 방식과 어떤 관계가 있는지 살펴봤다. (출처: [Anthropic 연구 소개](https://www.anthropic.com/research/crosscoder-model-diffing) · [연구 노트의 실제 모델 관찰 결과](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

## 두 모델의 내부 상태를 같은 기준으로 비교하려면

두 모델에서 각각 특징을 찾으면 서로 다른 목록이 생긴다. 한쪽의 17번 특징과 다른 쪽의 17번 특징이 같은 패턴을 나타낸다는 보장이 없다. **크로스코더(crosscoder)**는 두 모델에서 얻은 활성값을 하나의 희소 오토인코더(SAE)에 함께 입력한다. 같은 특징 목록으로 양쪽의 활성값을 복원하도록 학습하기 때문에, 특징 하나가 양쪽을 복원할 때 각각 얼마나 쓰이는지 비교할 수 있다. (출처: [Crosscoder model diffing recap과 구조도](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

예를 들어 한 특징에 연결된 디코더 벡터의 길이가 기본 모델에서 1, 미세 조정 모델에서 99라고 하자. 미세 조정 모델 쪽의 상대 크기는 `99 ÷ (1 + 99) = 0.99`다. 연구진은 활성 빈도를 비교하는 그림에서 이 값이 0.95를 넘거나 0.05보다 작은 특징을 **전용 특징(model-exclusive feature)**으로 묶었다. 한쪽 벡터의 길이가 0이어야 한다는 조건은 없다. (출처: [상대 크기 분포와 Feature densities 그림 설명](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

| 기본 모델 쪽 길이 | 미세 조정 모델 쪽 길이 | 미세 조정 모델 쪽 비율 | 그림의 분류 기준을 적용한 예 |
| --- | --- | --- | --- |
| 1 | 99 | 0.99 | 미세 조정 모델 전용 |
| 50 | 50 | 0.50 | 공유 |
| 99 | 1 | 0.01 | 기본 모델 전용 |

두 벡터의 길이가 같아도 방향은 다를 수 있다. 그래서 연구진은 공유 특징의 두 벡터가 얼마나 같은 방향을 가리키는지도 코사인 유사도로 비교했다. 방향이 다른 공유 특징 중에는 특정 토큰에서 주로 활성화되는 경우가 많았다. 두 모델의 차이를 찾을 때 전용 특징만 보면 이런 차이를 놓칠 수 있다. (출처: [Decoder vector distributions 오른쪽 패널과 관찰 3](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

## 한쪽에 치우친 특징이 더 자주 켜졌다

여기까지는 특징이 **어느 모델에 얼마나 기여하는지**를 봤다. 이제는 **얼마나 자주 활성화되는지**를 보자. 예를 들어 토큰 1만 개 중 10개에서 활성화되면 빈도는 0.1%다. 원문 그래프의 가로축은 이 비율에 상용로그를 취한 값이다. 가로축에서 −3은 0.1%, −2는 1%에 해당한다. 오른쪽으로 한 칸 이동하면 빈도가 열 배가 된다. (출처: [Feature densities, shared and model-exclusive features](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

연구진은 Claude 3 Sonnet과 비슷한 구조의 더 작은 기본 모델과, 유용한 답변을 하도록 미세 조정한 버전을 비교했다. 전용 특징의 활성 빈도는 공유 특징보다 열 배가량 높았다. 연구진이 실제 문맥을 살펴보니 한 전용 특징이 서로 무관해 보이는 여러 상황에서 반응하는 경우도 많았다. 이렇게 한 특징에 여러 의미가 섞이는 현상을 **다의성(polysemanticity)**이라고 한다. 자주 쓰이는 단어 하나에만 반응해도 빈도는 높을 수 있으므로, 빈도만으로 다의성을 판정할 수는 없다. (출처: [실제 모델 비교와 활성 문맥 관찰](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

## 특징을 몇 개까지 학습할 수 있느냐가 왜 중요할까?

실제 모델 안에 특징이 총 몇 개나 있는지는 알기 어렵다. 연구진은 공통 패턴과 각 모델에만 있는 패턴의 수를 직접 정하고, 이 패턴들을 섞어 두 모델의 활성값을 만들었다. 이렇게 하면 데이터를 만들 때 넣은 패턴 수와 크로스코더가 학습할 수 있는 특징 수를 나란히 놓고 볼 수 있다. (출처: [A toy model of crosscoder diffing](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

![합성 특징 450개에 학습 가능 특징 4,096개를 둔 조건과 합성 특징 700개에 1,024개를 둔 조건의 빈도 비교]({{site.baseurl}}/img/reviews/2025/anthropic-research-crossdiff/density.png)

두 합성 실험의 가운데 패널에서 공유 특징과 전용 특징의 활성 빈도 분포를 비교했다. (출처: [High-density of exclusive features의 두 실험](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))
{: .caption}

첫 조건은 공유 특징 300개에 모델별 전용 특징 75개씩을 더해 총 450개를 넣었다. 크로스코더는 4,096개까지 학습할 수 있었다. 이때는 활성 빈도 차이가 뚜렷하지 않았다. 두 번째 조건은 공유 특징 500개에 양쪽 전용 특징 100개씩을 더해 700개를 넣고, 학습 가능한 특징을 1,024개로 잡았다. 이때는 실제 모델에서처럼 전용 특징이 더 자주 켜졌다. 두 조건은 데이터에 넣은 특징 수도 다르다. 1,024개라는 숫자 자체를 빈도 차이가 생기는 경계로 볼 수는 없다. (출처: [합성 데이터의 구성과 실험 조건](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

연구진은 한정된 수의 특징을 학습하는 과정에서 **여러 특징이 서로 경쟁한다**고 해석했다. 단순하게 한 모델의 복원 오차를 5만큼 줄이는 데 희소성 페널티를 2만큼 부담한다고 해 보자. 한쪽에서만 쓰면 손실이 3만큼 줄어든다. 같은 효과를 양쪽에서 낸다면 페널티도 두 배로 늘지만, 손실 감소량은 `10 − 4 = 6`이 된다. 이 숫자는 계산을 위한 예시다. 한쪽에만 쓰이는 특징이 그만큼 기여하려면 더 자주 활성화되거나 한 번에 더 많은 정보를 담아야 한다. (출처: [공유 특징과 전용 특징의 손실 비교](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

## 공유 특징을 따로 두면 전용 특징도 달라진다

연구진은 공통 패턴을 맡을 특징 일부를 미리 지정했다. 이 특징들은 두 모델에 같은 디코더 가중치를 쓰고, 활성화에 따르는 희소성 페널티 계수도 낮췄다. 나머지 특징은 기존처럼 모델마다 별도 가중치를 학습한다. 이 중에서도 양쪽에 쓰이는 특징이 생길 수 있다. (출처: [공유 특징을 지정한 손실 함수](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

![약 25만 개 중 1만 개를 공유 특징으로 지정해 페널티 계수를 기존의 0.1배에서 0.2배로 설정한 실험]({{site.baseurl}}/img/reviews/2025/anthropic-research-crossdiff/penalty.png)

한 칸은 약 1만 개다. 초록색으로 표시한 약 4%에만 낮은 계수를 적용했다. (출처: [A small variation의 실험 설정과 결과 그림](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))
{: .caption}

이렇게 학습하자 전용 특징이 활성화되는 빈도가 낮아졌다. 연구진은 그중 상당수를 구체적인 문맥과 연결할 수 있었다. 사용자의 지적을 받고 실수를 인정하는 답변, 초안을 건네는 답변, 어린아이도 이해할 수 있게 쉽게 설명해 달라는 요청이 각각 예로 나왔다. 처음 궁금했던 챗봇의 행동을 훨씬 구체적으로 살펴볼 수 있게 된 셈이다. (출처: [기본 모델과 helpful-only 모델의 비교 사례](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html))

여전히 양쪽에서 비슷한 수의 전용 특징이 나왔다. 처음 만든 합성 실험에서는 각 모델에 넣은 전용 특징의 비율을 따라갔고, 실제 모델에서 본 대칭성을 설명하지 못했다. 연구진은 같은 패턴이 두 모델에서 함께 활성화될 확률을 바꿔 보자 그 확률이 낮은 패턴이 양쪽의 전용 특징으로 잡힌다고 보고했다. 따라서 전용 특징을 세어 미세 조정으로 새로 생긴 능력의 개수를 알아내기는 어렵다. 실수를 인정하는 문장에서 어떤 특징이 켜졌다면, 다음으로 확인할 것은 그 특징을 바꿨을 때 실제 답변도 달라지는지다. (출처: [Symmetry of exclusive features와 연구진의 결론](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html) · [Anthropic Research 원문](https://www.anthropic.com/research/crosscoder-model-diffing))
