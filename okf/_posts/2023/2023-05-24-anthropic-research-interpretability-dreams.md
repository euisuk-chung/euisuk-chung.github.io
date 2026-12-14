---
type: "Blog Post"
title: "[Anthropic][Interpretability] (23.05.24) 강아지를 맞힌 AI, 얼굴을 본 걸까?"
description: "강아지 얼굴을 구별하는 선형 프로브부터 곡선에 반응하는 뉴런과 인덕션 헤드까지, 모델이 어떤 정보를 실제로 쓰는지 확인하는 방법을 살펴봅니다."
date: "2023-05-24"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/interpretability-dreams"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T18:54:53+09:00"
sources:
  - id: "article-craft-import-144704"
    resource: "https://www.anthropic.com/research/interpretability-dreams"
    title: "Interpretability dreams"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-dreams/cover.jpg"
---

사진에 강아지 얼굴이 있는지 알아보려고 이미지 분류 모델의 중간 레이어를 하나 골랐습니다. 그 레이어의 출력값만 받아서 얼굴이 있는지 맞히는 작은 분류기를 따로 학습시켰더니 제법 잘 맞힙니다. 그럼 이 레이어에서 강아지 얼굴을 찾아냈다고 해도 될까요?

여기서 정답을 맞힌 건 **나중에 붙인 분류기**입니다. 원래 모델은 아직 눈이나 주둥이, 털에 따로 반응하고 있을 수도 있습니다. 이 단서들을 조합해서 강아지 얼굴이 있다고 판단한 쪽은 우리가 붙인 분류기일 수 있죠. Chris Olah가 2023년 5월에 쓴 글 *Interpretability Dreams*는 이 차이에서 출발합니다. (출처: [An Epistemic Foundation](https://transformer-circuits.pub/2023/interpretability-dreams/index.html#epistemic-foundation))

## 얼굴을 알아본 건 어느 쪽일까?

중간 레이어의 출력값마다 가중치를 곱해 더하고, 그 점수로 사진을 구분하는 분류기를 선형 프로브(linear probe)라고 합니다. 앞의 예시에서 프로브를 잘 학습시키면 얼굴을 감지하는 뉴런이 생기기 전 레이어에서도 얼굴의 유무를 꽤 정확히 맞힐 수 있습니다.

| 확인하려는 것 | 살펴볼 대상 |
| --- | --- |
| 이 레이어에서 얼굴 유무를 읽어 낼 수 있을까? | 새 사진에서 프로브가 내놓은 답 |
| 원래 모델도 이 단서들을 조합할까? | 눈, 주둥이, 털에 반응하는 신호가 다음 레이어의 어디로 전달되는지 |
| 그 조합이 최종 판단에 얼마나 기여할까? | 같은 사진을 두고 해당 경로의 신호를 바꿨을 때 분류 점수가 얼마나 달라지는지 |

가령 눈에 반응하는 경로를 막아도 모델이 여전히 강아지라고 답할 수 있습니다. 이때 1등으로 뽑힌 품종은 같아도 점수가 크게 떨어졌다면 어떨까요? 품종 이름만 비교했다면 눈에 관한 정보가 판단에 기여한 정도를 놓쳤을 겁니다. 이건 개입 실험을 어떻게 설계할지 생각해 보기 위한 예입니다.

이렇게 모델이 감지하는 특징(feature)과 그 특징들이 연결돼 계산을 수행하는 회로(circuit)를 추적하는 게 기계적 해석 가능성(mechanistic interpretability) 연구의 출발점입니다. 그런데 한 뉴런이 여러 특징을 표현하는 데 쓰이는 중첩(superposition)까지 고려하면, 뉴런 하나에 이름 하나를 붙이는 식으로는 모델 전체를 설명하기 어렵습니다. (출처: [Interpretability Dreams 서문](https://transformer-circuits.pub/2023/interpretability-dreams/index.html) · [특징과 중첩](/2023/05/04/anthropic-research-distributed-representations-composition-superposition/))

## 곡선을 돌려 보면 보이는 규칙

곡선에 반응하는 뉴런이 여럿 있다고 해 보겠습니다. 어떤 뉴런은 위로 볼록한 곡선에, 다른 뉴런은 옆으로 휜 곡선에 강하게 반응합니다. 이 둘이 사실은 같은 모양을 방향만 달리해서 감지한다면, 한쪽이 좋아하는 사진을 돌렸을 때 다른 쪽의 반응이 커져야 합니다.

![곡선에 반응하는 네 뉴런의 특징 시각화와 입력을 회전했을 때 서로 다른 위치에서 높아지는 반응 곡선]({{site.baseurl}}/img/reviews/2023/anthropic-research-dreams/rotate.png)

왼쪽은 뉴런별 특징 시각화, 오른쪽은 회전 각도에 따른 반응입니다. Olah 외, Distill(2020)의 원본 도표입니다. (출처: [Rotational Equivariance](https://distill.pub/2020/circuits/equivariance/#rotation-features) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

오른쪽 그래프를 위에서 아래로 읽어 보면 봉우리가 나타나는 위치가 다릅니다. 가로축을 따라 바뀌는 건 사진을 돌린 각도입니다. 같은 각도에서 네 뉴런이 모두 강하게 반응하는 게 아니라, 사진을 돌리면서 가장 강하게 반응하는 뉴런이 바뀝니다. 입력이 바뀔 때 내부 표현도 그에 맞춰 일정한 방식으로 바뀌는 성질을 **등변성(equivariance)**이라고 합니다. (출처: [Curve Detectors의 회전 실험](https://distill.pub/2020/circuits/curve-detectors/#joint-tuning-curves))

이 규칙이 유용한 건 아직 보지 않은 입력에 대한 예상도 해 볼 수 있기 때문입니다. 한 뉴런을 자극하는 새로운 사진을 찾았다면, 그 사진을 어떻게 돌려야 다른 뉴런이 반응할지 예측하고 확인하면 됩니다. Olah는 이런 식으로 관련된 특징들을 묶어서 설명할 수 있다면 모델이 커져도 분석해야 할 일이 한결 줄어들 거라고 봤습니다. (출처: [Feature Families & Equivariance](https://transformer-circuits.pub/2023/interpretability-dreams/index.html#feature-families))

## 언어 모델에서도 이런 규칙을 찾을 수 있을까?

문장 앞에 토큰 A 다음으로 B가 나왔습니다. 한참 뒤에 A가 다시 등장합니다. 이번에도 B가 뒤따를 거라고 예측하는 회로가 여러 트랜스포머에서 발견됐습니다. 이때 앞서 나온 A 바로 다음의 B에 주목해 B의 예측 점수를 높이는 어텐션 헤드가 인덕션 헤드(induction head)입니다. 같은 모델 안에서 반복되는 곡선 감지기와 달리, 여기서 관심을 갖는 건 서로 다른 모델에 비슷한 계산 방식이 나타난다는 점입니다. (출처: [Universality](https://transformer-circuits.pub/2023/interpretability-dreams/index.html#universality) · [In-context Learning and Induction Heads](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html))

연구진은 학습 중인 모델에서 문맥 앞부분과 뒷부분의 토큰 예측 손실을 비교했습니다. 앞에서 본 내용을 활용해 뒤로 갈수록 예측을 얼마나 더 잘하는지 보려는 겁니다. 인덕션 헤드가 형성되는 시기와 이 지표가 크게 개선되는 시기가 겹쳤습니다. 여기까지는 두 변화가 동시에 일어났다는 관찰입니다. (출처: [학습 중 두 변화가 나타난 시점](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html#argument-phase-change))

작은 모델에서는 한 걸음 더 들어갔습니다. 평가할 때 인덕션 헤드의 작동을 막아 보니 문맥 뒤쪽에서 얻던 이득이 크게 줄었습니다. 처음의 강아지 사진으로 돌아가면, 단서들을 읽어 낼 수 있다는 데서 그치지 않고 그 경로를 건드렸을 때 원래 모델의 판단이 달라지는지까지 확인한 셈입니다. 다만 큰 모델에서도 인컨텍스트 러닝의 대부분을 이 회로가 담당한다고 결론 내리기엔 근거가 부족합니다. (출처: [작은 모델의 제거 실험](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html#argument-ablations) · [큰 모델로 확장할 때의 한계](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html#argument-extrapolation))

*Interpretability Dreams*는 큰 모델의 내부를 어디까지 설명할 수 있을지 전망한 연구 노트입니다. 강아지 얼굴을 맞힌 프로브만 보고도 그럴듯한 설명을 붙이기는 쉽습니다. 그 설명을 검증하려면 한 가지 질문이 더 필요합니다. **내 설명이 맞다면 모델의 어느 부분을 바꿨을 때, 어떤 예측이 달라져야 할까?** (출처: [Chris Olah의 연구 구상](https://transformer-circuits.pub/2023/interpretability-dreams/index.html#possibilities) · [Anthropic Research 원문](https://www.anthropic.com/research/interpretability-dreams))
