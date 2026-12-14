---
type: "Blog Post"
title: "[Anthropic][Interpretability] (23.03.16) 트랜스포머에서 왜 특정 좌표만 유독 튈까?"
description: "앤스로픽의 회전 실험에서 잔차 스트림과 MLP 입력의 첨도가 어떻게 달라졌는지 살펴보고, 연구진이 Adam을 원인 후보로 꼽은 이유를 짚습니다."
date: "2023-03-16"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/privileged-bases-in-the-transformer-residual-stream"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T17:24:23+09:00"
sources:
  - id: "article-craft-import-27641"
    resource: "https://www.anthropic.com/research/privileged-bases-in-the-transformer-residual-stream"
    title: "Privileged bases in the transformer residual stream"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-basis/cover.jpg"
---

트랜스포머의 한 레이어에서 토큰별 활성값을 따라가며 두 곳에 측정기를 달았다고 해 보겠습니다. 첫 번째는 레이어 사이로 정보가 지나가는 잔차 스트림(residual stream)에, 두 번째는 MLP에 입력이 들어가기 직전에 둡니다. 앤스로픽이 두 지점에서 측정한 평균 첨도는 한 실험에서 각각 **3.0과 53**이었습니다.

두 곳에서 숫자가 이렇게 달라진 이유를 알려면 중간에 연구진이 무엇을 끼워 넣었는지 봐야 합니다. 이 실험에서는 모든 레이어가 잔차 스트림을 읽을 때 같은 방식으로 좌표축을 돌립니다. 위의 숫자는 이 조건에서 원문 그래프의 레이어 5를 읽은 값입니다. (출처: [Elhage 외, Optimizing in an arbitrary basis](https://transformer-circuits.pub/2023/privileged-basis/index.html#arbitrary-basis))

## 큰 값이 생긴 위치를 세어 보면

어텐션과 MLP는 잔차 스트림에서 필요한 정보를 읽고 계산 결과를 다시 더합니다. 이때 벡터에 담긴 정보가 같아도 각 좌표에 적히는 숫자는 달라질 수 있습니다. 가령 동쪽으로 10m 걸었다면 동서축과 남북축에 기록되는 이동 거리는 각각 10m와 0m입니다. 좌표축을 45도 돌리면 두 성분의 절댓값이 모두 약 7.07m가 됩니다. 걸어간 길은 그대로인데 한쪽에 몰려 있던 값이 두 축에 나뉘었습니다.

그런데 학습을 마친 트랜스포머에서는 유독 일부 좌표에서 큰 값이 관찰됩니다. 연구진은 파라미터 2억 개짜리 모델에 길이 1,024인 시퀀스 128개를 넣었습니다. 각 레이어의 1,280개 좌표 중 배치 전체에서 한 번이라도 활성값의 절댓값이 6을 넘은 좌표를 세었습니다. (출처: [연구 배경](https://transformer-circuits.pub/2023/privileged-basis/index.html#story) · [Measuring Outliers](https://transformer-circuits.pub/2023/privileged-basis/index.html#experiments))

| 레이어 번호 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 기준을 넘긴 좌표 수 | 0 | 0 | 22 | 31 | 36 | 45 | 46 | 41 | 44 | 69 |

레이어 9에서 한 좌표가 천 번이나 기준을 넘었더라도 표에는 한 번만 더합니다. 그래서 마지막 칸의 69는 큰 값이 나온 **좌표의 수**입니다. 이 표만으로는 큰 값이 토큰 하나에 얼마나 몰렸는지 알기 어렵습니다.

## 기준값 6을 정하지 않고도 차이를 볼 수 있을까?

이번에는 토큰 하나를 고정하고 좌표 1,280개의 분포를 봅니다. 각 값이 평균에서 얼마나 떨어졌는지를 표준편차 단위로 바꾼 다음 네제곱해서 평균을 냅니다. 이 값이 첨도(kurtosis)입니다. 평균에서 표준편차의 두 배만큼 떨어진 값은 네제곱하면 16이고, 네 배만큼 떨어진 값은 256입니다. 멀리 떨어진 값 몇 개가 결과를 크게 바꾸는 이유입니다.

연구진은 토큰마다 구한 첨도를 평균했습니다. 이 글에서 쓰는 첨도는 정규분포일 때 3입니다. 기본 모델의 레이어 1에서는 평균 첨도가 59였는데, 저장해 둔 활성 벡터에 같은 무작위 회전을 적용하고 다시 재니 약 3이 됐습니다. 첫 표에서 레이어 1의 좌표 수는 0이었죠. 절댓값 6을 넘지 않아도 다른 좌표에 비해 유독 큰 값은 있을 수 있습니다. (출처: [Activation Kurtosis의 회전 전후 그래프](https://transformer-circuits.pub/2023/privileged-basis/index.html#experiments))

## 학습할 때부터 좌표계를 나눠 본 결과

여기까지는 학습이 끝난 뒤 관찰하는 방향을 바꿨습니다. 어느 과정에서 특정 축에 값이 몰리는지 알아내려면 학습 조건도 바꿔 봐야 합니다.

연구진은 먼저 LayerNorm에서 평균을 빼는 연산을 없애고 모든 좌표에 하나의 학습 가능한 배율을 공유하게 했습니다. 그래도 큰 첨도가 관찰됐습니다. 이 모델의 가중치 행렬에 회전을 반영해 순전파를 반복했을 때 테스트 손실의 변화도 작았습니다. 다만 이 방법으로는 학습 중 그래디언트를 계산할 때 생기는 반올림 오차의 영향까지 확인할 수 없습니다. (출처: [LayerNorm과 유한 정밀도 실험](https://transformer-circuits.pub/2023/privileged-basis/index.html#theories))

그래서 두 모델을 새로 학습했습니다. 하나는 모든 레이어가 같은 회전을 써서 정보를 읽고, 계산한 결과를 반대 방향으로 돌려 잔차 스트림에 더했습니다. 다른 하나는 읽거나 쓰는 지점마다 별도의 회전을 썼습니다. 두 조건 모두 회전 행렬은 학습을 시작할 때 정해 두고 끝까지 고정했습니다.

![레이어 5에서 공유 회전과 독립 회전 모두 잔차 스트림의 평균 첨도는 3.0이지만 MLP 직전에는 각각 53과 3.0이다.](/img/reviews/2023/anthropic-research-basis/rotation.jpg)

레이어 5에서 측정 위치별 평균 첨도를 비교했습니다. (출처: [Elhage 외, 잔차 스트림과 MLP 입력 그래프를 바탕으로 재구성](https://transformer-circuits.pub/2023/privileged-basis/index.html#arbitrary-basis))
{: .caption}

첫 번째 측정기만 봤다면 두 모델의 차이를 놓쳤을 겁니다. 잔차 스트림에서는 둘 다 3에 가깝지만, MLP 직전에는 여러 레이어가 같은 좌표계를 쓰는 모델에서 큰 첨도가 다시 나타납니다. 각자 다른 좌표계를 쓰면 초반 레이어에서만 작은 차이가 남습니다. 두 모델의 학습 손실은 기본 모델과 비슷했습니다. (출처: [회전 방식별 측정 결과](https://transformer-circuits.pub/2023/privileged-basis/index.html#arbitrary-basis) · [학습 손실 곡선](https://transformer-circuits.pub/2023/privileged-basis/index.html#loss))

## Adam이 원인일까?

Adam은 가중치의 각 성분마다 그래디언트의 이동평균과 제곱의 이동평균을 따로 관리합니다. 같은 그래디언트도 좌표축을 돌리면 성분별 크기가 달라지니, 각 성분의 업데이트 크기를 조절한 뒤 원래 축으로 되돌려도 처음부터 원래 축에서 계산한 결과와 달라질 수 있습니다.

연구진은 이 성질 때문에 Adam을 유력한 후보로 꼽았습니다. 다만 이 연구에서는 Adam을 SGD로 바꿔 학습했을 때 같은 현상이 사라지는지까지 실험하지 않았습니다. (출처: [결론과 후속 실험 제안](https://transformer-circuits.pub/2023/privileged-basis/index.html#conclusion))

처음의 3.0과 53으로 돌아가 보겠습니다. 모델의 어느 레이어에서 큰 값이 보였다고 기록할 때 한 가지를 더 적어 두면 좋겠습니다. 그 값은 잔차 스트림에 저장된 상태에서 읽었나요, 아니면 MLP가 계산에 쓸 좌표계로 옮긴 뒤에 읽었나요? (출처: [Anthropic Research 원문](https://www.anthropic.com/research/privileged-bases-in-the-transformer-residual-stream))
