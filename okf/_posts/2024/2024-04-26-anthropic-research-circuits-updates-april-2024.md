---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.04.26) AI의 특징 하나를 끄면 예측이 달라질까?"
description: "Anthropic이 희소 오토인코더로 찾은 특징을 끄거나 두 배로 키웠을 때 언어 모델의 예측 손실이 어떻게 달라졌는지 두 가지 무작위 대조군과 비교한다."
date: "2024-04-26"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/circuits-updates-april-2024"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T09:08:34+09:00"
sources:
  - id: "article-fa0e719d-a287-4e9f-a1f9-adb1fcadb2cf"
    resource: "https://www.anthropic.com/research/circuits-updates-april-2024"
    title: "Circuits Updates – April 2024"
    last_modified: "2026-10-20T15:25:58Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-april/cover.jpg"
---

음악을 들을 때 보컬 소리만 끌 수 있다면, 그 트랙에 어떤 소리가 들어 있었는지 금방 알 수 있다. 언어 모델 안에서도 비슷한 실험을 할 수 있을까? 모델 안에서 특정 개념에 반응하는 신호를 찾았다면, 그 신호를 지웠을 때 다음 단어를 예측하는 능력도 달라지는지 궁금해진다. (출처: [Jack Lindsey의 특징 개입 실험](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))

Anthropic의 2024년 4월 *Circuits Updates*에는 이 질문을 다룬 예비 실험이 실렸다. 그 결과를 이해하려면 먼저 두 가지 손실을 구분해야 한다. 하나는 모델의 내부 상태를 얼마나 잘 복원했는지, 다른 하나는 원래 언어 모델이 다음 토큰을 얼마나 잘 예측했는지 측정한다. 두 실험 모두 4층 트랜스포머를 다루지만, 아래 학습 결과표는 2층, 개입 실험의 주된 설명은 3층을 기준으로 한다. (출처: [Anthropic의 연구 소개](https://www.anthropic.com/research/circuits-updates-april-2024) · [4월 연구 노트](https://transformer-circuits.pub/2024/april-update/index.html))

## 복원에 필요한 특징은 몇 개일까

[앞서 살펴본 특징 사전 학습(dictionary learning)]({{site.baseurl}}/2023/10/05/anthropic-research-towards-monosemanticity-decomposing-language-models-with-dictionary-learning/)에서 사전의 각 항목은 모델 내부의 한 방향에 해당한다. 희소 오토인코더(SAE)는 입력마다 이 방향들을 얼마나 쓸지 정한다. 각 방향에 해당 활성값을 곱해 더하고 편향을 더하면 원래의 내부 상태에 가까운 벡터가 나온다. 한 번에 쓰는 항목이 적도록 학습하므로 이름에 ‘희소’가 붙는다. (출처: [Tom Conerly 외의 SAE 학습식](https://transformer-circuits.pub/2024/april-update/index.html#training-saes))

사전 자체는 클 수 있다. 아래 실험의 사전에는 특징이 131,072개나 있다. 연구진은 배치 크기를 4,096으로 두고 20만 스텝씩 학습했다. 표에서 달라지는 건 희소성에 부여한 가중치인 람다(λ)다. 람다가 커질수록 여러 특징을 강하게 켜 두는 데 따르는 비용이 커진다. (출처: [SAE 학습 설정과 결과표](https://transformer-circuits.pub/2024/april-update/index.html#training-saes))

![람다 2, 5, 10에서 켜진 특징 수는 평균 81.59개, 33.23개, 8.71개로 줄고 정규화한 평균제곱오차는 증가한다]({{site.baseurl}}/img/reviews/2024/anthropic-research-april/sparse.png)

4층 모델의 2층 잔차 스트림에 해당하는 세 행을 옮겼다. L0는 입력당 활성값이 0이 아닌 특징 수의 평균이다. (출처: [Update on how we train SAEs의 결과표](https://transformer-circuits.pub/2024/april-update/index.html#training-saes))
{: .caption}

람다가 2일 때 평균 81.59개를 쓰던 SAE가 10일 때는 8.71개만 쓴다. 그 대가로 정규화한 평균제곱오차(MSE)는 0.09543에서 0.25455로 커졌다. 이 표에서 직접 확인할 수 있는 건 복원 오차와 희소성 사이의 관계다. 이 숫자로 각 특징이 모델의 예측에 얼마나 중요한지까지 알 수는 없다. (출처: [원문 표의 4L Residual Stream 항목](https://transformer-circuits.pub/2024/april-update/index.html#training-saes))

## 같은 크기로 내려 보고 올려 보기

Jack Lindsey는 4층 모델의 3층을 지난 잔차 스트림에서 학습한 SAE를 예로 든다. 각 특징이 실제로 켜져 있는 입력을 뽑은 다음 그 특징의 활성값을 0으로 만들거나 두 배로 키웠다. 바뀐 값을 모델의 나머지 계산에 반영해 원래보다 예측 손실이 평균적으로 얼마나 커졌는지 측정했다. (출처: [개입할 입력의 선정과 측정 방법](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))

![설명용 활성값 3에서 시작해 특징을 끄면 0이 되고 두 배로 올리면 6이 된다]({{site.baseurl}}/img/reviews/2024/anthropic-research-april/shift.png)

활성값을 3으로 가정한 예시다. 두 조작으로 움직인 거리는 각각 3이다. (출처: [실험에 사용한 두 배율](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))
{: .caption}

여기서 한 가지 의문이 남는다. 계산 도중에 값을 바꾸면 어느 방향으로 바꿔도 성능이 떨어지지 않을까? 연구진은 같은 층의 잔차 스트림에 무작위로 변화를 주고, 그 크기를 특징 하나를 조절했을 때와 맞췄다. 그런데 모델이 거의 쓰지 않는 방향이 많다면 무작위로 고른 방향은 처음부터 불리할 수 있다. (출처: [첫 번째 대조군과 한계](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))

그래서 두 번째 대조군은 SAE가 학습한 특징들의 활성값 벡터 안에서 무작위로 방향을 골랐다. 이 경우에도 변화의 크기를 맞췄다. 첫 번째 대조군이 모델 내부 공간 전반에서 방향을 고른다면, 두 번째는 이미 학습한 특징의 조합 안에서 고른다는 차이가 있다. (출처: [특징 활성값을 바꾼 대조군](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))

## 특징을 껐을 때 손실이 더 컸다

![원문 3층 잔차 스트림 패널에서 특징을 끈 조건의 평균 손실 증가가 두 배로 키운 조건과 두 무작위 대조군보다 크다]({{site.baseurl}}/img/reviews/2024/anthropic-research-april/effect.png)

원문 상단의 3층 패널에서 네 조건의 평균을 비교했다. 원본 오차 막대는 특징 간 평균의 표준오차다. (출처: [How Strongly do Dictionary Learning Features Influence Model Behavior?의 그림](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))
{: .caption}

원문 그래프의 세로축은 해당 층 전체를 껐을 때의 손실 증가를 기준으로 정규화한 값이다. 각 막대는 문맥, 토큰, 특징에 걸친 평균이다. 특징 하나를 껐을 때 두 무작위 대조군보다 손실이 더 많이 늘었다. 변화의 크기를 같게 맞춰도 모델이 어느 방향에 더 민감하게 반응하는지 차이가 드러난다. (출처: [그림의 범례와 집계 기준](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))

특징을 두 배로 키웠을 때도 끌 때보다 영향이 작았다. 연구진은 이미 강한 신호를 더 키우면 추가 효과가 작아지는 포화 현상을 가능한 설명으로 제시했다. 한편 변화량을 여러 특징에 나눠서 동시에 약화시킨 조건에서는 단일 특징을 껐을 때와 비슷한 효과가 났다. 어느 한 특징만 특별한 역할을 한다고 결론내리기 어려운 대목이다. (출처: [특징 증폭과 여러 특징을 함께 약화한 결과](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))

## 모델이 그 특징을 어떻게 쓰는지까지 알 수 있을까

가령 야구 기사에서 자주 켜지는 특징을 발견했다고 하자. 그 특징을 끄면 예측 손실이 커진다는 사실과, 모델이 투수 이름을 예측할 때 야구라는 개념을 사용했다는 주장은 다르다. 선수 이름을 나열하는 문장 형식에도 같은 특징이 반응할 수 있다. 둘을 구분하려면 다른 종목의 선수 명단이나 이름이 없는 야구 기사 같은 비교 사례가 필요하다. 이 예시는 연구 결과를 해석하기 위한 가정이다. (출처: [특징의 의미와 모델의 실제 계산에 관한 연구 질문](https://transformer-circuits.pub/2024/april-update/index.html#ablation-exps))

4월 노트에서 함께 제안한 연구 방향 중 하나가 기여도까지 고려하는 사전 학습(attribution dictionary learning)이다. 하나의 특징을 입력 쪽에서 보면 무엇을 표현하는지가 중요하고, 출력 쪽에서 보면 어떤 계산에 기여하는지가 중요하다. 연구진은 입력을 소수의 특징으로 표현하듯이 출력에 대한 기여도 소수의 특징에 집중되도록 학습하는 방안을 제안했다. 연구진이 남겨 둔 공개 문제다. (출처: [Open Problem: Attribution Dictionary Learning](https://transformer-circuits.pub/2024/april-update/index.html#attr-dl) · [Anthropic Research 원문](https://www.anthropic.com/research/circuits-updates-april-2024))
