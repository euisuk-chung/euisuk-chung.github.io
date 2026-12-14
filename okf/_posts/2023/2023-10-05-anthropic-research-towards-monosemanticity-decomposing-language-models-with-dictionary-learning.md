---
type: "Blog Post"
title: "[Anthropic][Interpretability] (23.10.05) 뉴런 512개에서 특징 4,096개를?"
description: "Anthropic이 한 층짜리 언어 모델에서 아랍 문자에 반응하는 특징을 찾은 과정을 따라가며, 뉴런보다 많은 특징을 학습하는 방법과 그 한계를 살펴봅니다."
date: "2023-10-05"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/towards-monosemanticity-decomposing-language-models-with-dictionary-learning"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T01:17:08+09:00"
sources:
  - id: "article-craft-import-148355"
    resource: "https://www.anthropic.com/research/towards-monosemanticity-decomposing-language-models-with-dictionary-learning"
    title: "Towards monosemanticity: Decomposing language models with dictionary learning"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-dictionary/cover.jpg"
---

아랍 문자를 읽을 때 유독 강하게 반응하는 뉴런을 찾는다면, 뉴런마다 반응이 가장 컸던 예시를 쭉 뽑아 보면 되지 않을까요? Anthropic 연구진이 실제로 해 봤습니다. 뉴런 512개에서 각각 상위 20개 예시를 확인했더니 아랍 문자가 나온 뉴런은 딱 하나였습니다. 그 뉴런도 스무 건 중 한 건에만 아랍 문자가 있었고, 나머지는 영어 열여덟 건과 키릴 문자 한 건이었습니다. (출처: [논문의 개별 뉴런 분석](https://transformer-circuits.pub/2023/monosemantic-features/index.html#feature-arabic-neuron))

그런데 같은 층에서 여러 뉴런의 활성값을 조합해 보니 아랍 문자가 나올 때 특히 잘 반응하는 패턴이 보였습니다. 연구진이 찾은 이 패턴은 아랍어뿐 아니라 아랍 문자를 쓰는 페르시아어와 우르두어에도 반응했습니다. 그래서 여기서 구분하려는 대상은 언어보다 문자에 가깝습니다. (출처: [Anthropic 연구 소개](https://www.anthropic.com/research/towards-monosemanticity-decomposing-language-models-with-dictionary-learning) · [논문의 아랍 문자 사례](https://transformer-circuits.pub/2023/monosemantic-features/index.html#feature-arabic))

## 뉴런보다 특징이 여덟 배나 많아도 될까?

이 연구에서 뉴런은 모델 안에 이미 있는 계산 단위입니다. 특징(feature)은 뉴런들이 함께 보이는 반응을 설명하려고 연구진이 따로 학습한 패턴입니다. 한 뉴런이 서로 다른 패턴에 두루 참여할 수 있으니 그 뉴런 하나의 반응만 봐서는 공통점을 찾기 어려울 수 있습니다. 연구진은 한 가지 의미로 일관되게 설명할 수 있는 성질을 단일의미성(monosemanticity)이라고 부릅니다. (출처: [연구 개요와 문제 설정](https://transformer-circuits.pub/2023/monosemantic-features/index.html))

숫자 두 개로 예를 들어 보겠습니다. 두 뉴런의 활성값을 순서대로 적었을 때 자주 나타나는 패턴이 (1, 0), (0, 1), (1, 1) 세 가지라고 해 보죠. (3, 3)이라는 관측값은 첫째 패턴과 둘째 패턴을 각각 세 배 해서 더해도 나오고, 셋째 패턴 하나를 세 배 해도 나옵니다. 패턴을 세 개 준비해 두면 어떤 관측값은 하나만 골라 설명할 수 있습니다. 그렇다고 두 뉴런만으로 서로 독립적인 축을 세 개 만들 수 있다는 뜻은 아닙니다.

이런 패턴을 모아 둔 목록을 사전(dictionary)이라고 합니다. 실제 실험에서는 한 층짜리 트랜스포머의 MLP에서 토큰마다 나온 활성값 512개를 모았습니다. 이 값들을 잘 설명하는 사전을 찾는 데 쓴 모델이 희소 오토인코더(Sparse Autoencoder, SAE)입니다. 연구진은 80억 개의 학습 사례를 사용했고, 여러 실험 가운데 A/1이라고 이름 붙인 실행에서는 사전 크기를 4,096개로 정했습니다. (출처: [논문의 실험 개요](https://transformer-circuits.pub/2023/monosemantic-features/index.html) · [실험과 특징의 번호를 읽는 법](https://transformer-circuits.pub/2023/monosemantic-features/index.html#setup-notation))

![MLP 활성값 512개를 특징별 강도 4,096개로 바꿨다가 다시 512개로 복원하는 과정]({{site.baseurl}}/img/reviews/2023/anthropic-research-dictionary/sae.png)

A/1 실험에서 인코더와 디코더를 거칠 때 값의 개수가 어떻게 바뀌는지 그렸습니다. (출처: [희소 오토인코더 구조를 바탕으로 재구성](https://transformer-circuits.pub/2023/monosemantic-features/index.html#setup-autoencoder))
{: .caption}

인코더는 지금 입력에서 각 특징을 얼마나 쓸지 정합니다. 디코더는 그 강도에 맞춰 사전의 패턴을 더하고 기준값을 더해 원래 활성값을 복원합니다. 학습할 때는 복원 오차의 평균제곱(MSE)과 특징별 강도의 절댓값을 합한 L1 페널티를 함께 줄입니다. 앞의 가상 예에서 두 가지 표현은 복원 오차가 똑같이 0입니다. 패턴을 예시 그대로 고정하면 강도의 합은 첫 번째 방법이 6, 두 번째 방법이 3입니다. 이런 식으로 어떤 특징을 쓸 때마다 비용이 들면 적은 수의 특징을 쓰는 쪽이 유리해집니다. (출처: [논문의 학습 목적과 구조](https://transformer-circuits.pub/2023/monosemantic-features/index.html#setup-autoencoder))

## 81%를 읽을 때 먼저 볼 숫자

아랍 문자에 반응한 특징에는 A/1/3450이라는 번호가 붙었습니다. 모델 A에서 학습한 1번 사전의 3450번 특징입니다. 이 특징을 뉴런별 계수로 풀어 보면 절댓값이 0.1 이상인 계수가 27개나 되고, 절댓값이 가장 큰 세 개는 모두 음수였습니다. 가장 강하게 켜지는 뉴런 하나만 찾았을 때 놓치기 쉬운 조합입니다. (출처: [특징 표기법](https://transformer-circuits.pub/2023/monosemantic-features/index.html#setup-notation) · [3450번 특징의 뉴런별 계수](https://transformer-circuits.pub/2023/monosemantic-features/index.html#feature-arabic-neuron))

![전체 학습 토큰 중 아랍 문자는 0.13%이고 특징이 활성화된 토큰 중에는 81%, 활성값이 5를 넘을 때는 98%이다]({{site.baseurl}}/img/reviews/2023/anthropic-research-dictionary/arabic.png)

전체 학습 토큰과 3450번 특징의 반응 강도로 나눈 집단을 비교했습니다. (출처: [논문의 활성 강도별 비율로 재구성](https://transformer-circuits.pub/2023/monosemantic-features/index.html#feature-arabic-activations))
{: .caption}

전체 학습 토큰에서 아랍 문자의 비율은 0.13%였습니다. 그런데 3450번 특징이 활성화된 토큰만 모으면 81%가 아랍 문자였습니다. 아주 약하게 반응한 구간에서는 25%, 활성값이 5를 넘은 구간에서는 98%였습니다. 강한 반응만 모아서 특징에 이름을 붙이면 약하게 반응할 때의 예외를 놓칠 수 있겠죠. (출처: [아랍 문자 분류 기준과 활성값 분포](https://transformer-circuits.pub/2023/monosemantic-features/index.html#feature-arabic-activations))

반대로 아랍 문자가 나온 곳을 먼저 모은 다음, 그중 몇 곳에서 3450번이 반응했는지 물으면 어떨까요? 앞의 81%로는 답할 수 없습니다. 실제로 논문에 나온 무작위 예시 중에는 아랍어 정관사 ‘ال’이 나왔는데도 이 특징이 반응하지 않은 경우가 다섯 건 있었습니다. (출처: [3450번 특징이 놓친 사례](https://transformer-circuits.pub/2023/monosemantic-features/index.html#feature-arabic-sensitivity))

## 이 특징을 빼면 다음 토큰 예측도 달라질까?

연구진은 3450번 특징이 예측에 기여하는지도 확인했습니다. 논문에 실린 짧은 문맥 하나에서는 이 특징의 기여분을 빼자 아랍 문자 토큰의 예측이 모두 나빠졌습니다. 그런데 마침표 예측은 오히려 좋아졌습니다. 같은 문장에서도 어떤 토큰을 예측하느냐에 따라 특징의 효과가 달랐던 겁니다. (출처: [특징 제거 전후의 토큰별 예측 비교](https://transformer-circuits.pub/2023/monosemantic-features/index.html#feature-arabic-effect))

그럼 다른 특징도 이만큼 설명하기 쉬웠을까요? 연구진 중 한 명이 뉴런과 특징 중 무엇을 보고 있는지 모르는 상태에서, 반응 강도를 나눠 뽑은 사례들을 평가했습니다. 평가 대상은 뉴런과 특징을 합쳐 162개, 강도 구간으로는 412개였습니다. 논문이 보고한 해석 점수의 중앙값은 뉴런이 0점, 특징의 활성 구간이 12점이었습니다. 평가자가 한 사람이고 표본도 제한적이어서 개별 특징에 대한 판정으로 확대하기는 어렵습니다. (출처: [사람이 직접 평가한 기준과 결과](https://transformer-circuits.pub/2023/monosemantic-features/index.html#global-analysis-interp-manual))

처음부터 모든 특징을 평가에 넣은 것도 아닙니다. A/1에서 학습한 4,096개 중 1억 개 사례에 한 번도 반응하지 않은 특징이 168개였습니다. 백만 건 중 한 번보다 드물게 반응하면서 다른 특이한 성질도 보인 292개도 후속 분석에서 빠졌습니다. 4,096은 사전에 마련한 자리 수입니다. 각각에 명확한 의미를 하나씩 붙이는 데 성공했다는 숫자로 읽으면 안 됩니다. (출처: [전체 분석에서 제외한 특징](https://transformer-circuits.pub/2023/monosemantic-features/index.html#global-analysis))

## 손실 79%를 회복했다는 말의 범위

마지막으로 512개의 활성값을 통째로 바꿔 보는 실험입니다. 원래 모델, MLP 활성값을 전부 0으로 만든 모델, 그리고 SAE가 복원한 값으로 교체한 모델을 비교합니다. 여기서 손실은 모델이 실제 다음 토큰에 얼마나 높은 확률을 줬는지로 계산합니다. 정답에 낮은 확률을 줄수록 손실이 커집니다. (출처: [MLP의 성능 기여도를 비교한 실험](https://transformer-circuits.pub/2023/monosemantic-features/index.html#global-analysis-how-much))

![MLP를 끄면 늘어난 손실을 100으로 놓을 때 복원한 값으로 교체하면 21, 원래 모델은 0이다]({{site.baseurl}}/img/reviews/2023/anthropic-research-dictionary/loss.png)

원래 모델과 비교해 추가로 생긴 손실만 표시했습니다. (출처: [A/1의 손실 회복률을 100 기준으로 환산](https://transformer-circuits.pub/2023/monosemantic-features/index.html#global-analysis-how-much))
{: .caption}

MLP를 껐을 때 늘어난 손실을 100으로 놓으면 A/1이 복원한 값을 썼을 때 남은 추가 손실은 21입니다. 두 수의 차이가 논문에서 말한 79%입니다. 이 숫자로 모델을 몇 퍼센트나 이해했는지까지 말하기는 어렵습니다. 다음 토큰을 잘 예측하도록 활성값을 복원하는 일과, 그 복원에 쓰인 각 특징이 언제 무슨 일을 하는지 설명하는 일은 따로 확인해야 하니까요. (출처: [손실 회복률의 해석과 한계](https://transformer-circuits.pub/2023/monosemantic-features/index.html#global-analysis-how-much))

처음의 아랍 문자 사례에서 제가 눈여겨본 건 마침표였습니다. 3450번 특징에 ‘아랍 문자’라는 이름을 붙이고 나서도, 그 특징이 반응하지 않는 예와 오히려 예측을 방해하는 예를 찾아보면 이 이름으로 어디까지 설명할 수 있는지가 훨씬 선명해집니다. (출처: [아랍 문자와 마침표 예시](https://transformer-circuits.pub/2023/monosemantic-features/index.html#feature-arabic-effect))
