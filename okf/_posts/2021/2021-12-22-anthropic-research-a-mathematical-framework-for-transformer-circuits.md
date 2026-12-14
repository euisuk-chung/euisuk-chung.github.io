---
type: "Blog Post"
title: "[Anthropic][Interpretability] (21.12.22) 트랜스포머는 반복을 어떻게 알아볼까"
description: "앞에서 본 토큰의 다음 토큰을 예측하는 induction head의 동작을 작은 트랜스포머의 QK 회로와 OV 회로로 나눠 살펴봅니다."
date: "2021-12-22"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/a-mathematical-framework-for-transformer-circuits"
generated:
  by: "process:anthropic-research"
  at: "2026-12-13T18:09:44+09:00"
sources:
  - id: "article-craft-import-1429"
    resource: "https://www.anthropic.com/research/a-mathematical-framework-for-transformer-circuits"
    title: "A Mathematical Framework for Transformer Circuits"
    last_modified: "2026-09-28T03:21:42Z"
status: "stable"
year: "2021"
image: "/img/reviews/2026/anthropic-research-circuits/cover.jpg"
redirect_from:
  - "/2026/12/13/anthropic-research-a-mathematical-framework-for-transformer-circuits/"
---

`A B C D A` 다음에 올 토큰을 하나 고른다면 저는 일단 `B`를 고르겠습니다. 앞에서 `A` 다음에 `B`가 한 번 나왔으니까요. 그런데 마지막 `A`가 첫 번째 `A`를 찾아서 그대로 복사한다면 결과는 다시 `A`입니다. 반복을 이어 가려면 같은 토큰을 찾아 놓고 그 **다음 자리**를 읽어야 합니다.

[앤스로픽의 2021년 연구](https://www.anthropic.com/research/a-mathematical-framework-for-transformer-circuits)는 어텐션 층이 최대 두 개이고 MLP가 없는 작은 트랜스포머를 분석했습니다. 이 모델에서 앞선 패턴을 이어 쓰는 어텐션 헤드를 **induction head**라고 부릅니다. 위 예시는 논문에 나온 동작을 다섯 토큰으로 줄여 본 것입니다.

## 어텐션 맵에서 알 수 있는 것

어텐션 맵을 보면 현재 위치에서 앞의 어느 위치에 가중치를 얼마나 줬는지 알 수 있습니다. 그렇다면 마지막 `A`가 두 번째 자리인 `B`에 큰 가중치를 줬을 때, 다음 토큰으로 `B`가 나올 확률도 올라갈까요?

이 질문에 답하려면 그 자리에서 어떤 정보를 읽어 왔고, 그 정보가 최종 출력에 어떻게 반영되는지도 봐야 합니다. [연구진은 어텐션 헤드의 연산을 두 부분으로 나눴습니다.](https://transformer-circuits.pub/2021/framework/index.html#splitting-attention-head-terms-into-circuits)

| 회로 | 계산에서 하는 일 | 예시에서 확인할 질문 |
| --- | --- | --- |
| QK | 현재 위치의 쿼리와 각 위치의 키를 비교해 어텐션 점수를 만든다 | 마지막 A가 왜 두 번째 자리를 보는가? |
| OV | 선택한 위치들의 값에 출력 변환을 적용해 잔차 스트림에 더할 정보를 만든다 | 그 자리에서 읽은 정보가 B의 출력 점수를 높이는가? |

[잔차 스트림(residual stream)](https://transformer-circuits.pub/2021/framework/index.html#residual-comms)은 각 토큰 위치에 있는 벡터입니다. 헤드는 이 벡터에서 필요한 정보를 읽고 계산 결과를 다시 더합니다. 그래서 두 번째 층은 토큰 자체의 정보와 첫 번째 층이 앞에서 가져온 정보를 함께 쓸 수 있습니다.

## 한 칸 차이를 어떻게 해결했을까

앞에서 본 `A B C D A`에 첫 번째 층의 헤드가 바로 앞 토큰의 정보를 가져온다고 해 보겠습니다. 논문에서는 이런 헤드를 previous token head라고 부릅니다.

| 위치 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 입력 토큰 | A | **B** | C | D | A |
| 직전 토큰 정보 | 시작 | **A** | B | C | D |

표에서 두 번째 열을 세로로 읽으면 됩니다. 이 자리의 토큰은 `B`이고, 직전 토큰은 `A`입니다. 두 번째 층이 키를 만들 때 첫 번째 층이 가져온 정보를 쓰면, 마지막 위치의 쿼리는 앞에 `A`가 있었던 자리를 찾을 수 있습니다. 그 조건에 맞는 위치가 바로 2번입니다. 이제 2번 자리에서 원래 토큰인 `B`의 정보를 읽어 출력 점수를 높이면 됩니다.

첫 번째 헤드의 출력이 다음 헤드의 키 계산에 들어가는 연결을 [K-composition](https://transformer-circuits.pub/2021/framework/index.html#three-kinds-of-composition)이라고 합니다. 앞선 헤드가 쿼리나 값 계산에 영향을 줄 수도 있어 각각 Q-composition, V-composition으로 구분합니다. [원문의 induction head 도식](https://transformer-circuits.pub/2021/framework/index.html#how-induction-heads-work)에서 눈여겨볼 부분은 키를 만들 때 참조한 토큰과 복사할 토큰의 위치가 한 칸 어긋난다는 점입니다.

## 답만 바꿔도 같은 규칙이 작동할까

입력을 `A X C D A`로 바꿔 보겠습니다. 이전과 똑같이 두 번째 자리를 보더라도 이번에 복사할 토큰은 `X`입니다. 두 경우에 어텐션 맵이 같아도 출력에 미치는 효과는 달라질 수 있습니다. 그래서 헤드가 하는 일을 분석할 때는 어디에 어텐션을 주는지와 그 결과 어떤 토큰의 점수가 올라가는지를 함께 확인해야 합니다.

이 사고 실험에는 조건이 하나 있습니다. 앞에서 `A` 뒤에 서로 다른 토큰이 여러 번 나왔다면 참조할 위치가 하나로 정해지지 않습니다. 실제 모델에서는 여러 위치의 값이 가중합으로 섞이고 다른 헤드들도 출력에 기여합니다. 여기까지 살펴본 회로는 [작은 모델에서 연구진이 확인한 패턴](https://transformer-circuits.pub/2021/framework/index.html#induction-heads)입니다. 더 큰 모델이 문맥에서 학습하는 능력 가운데 이 회로가 어느 정도를 설명하는지는 별도로 검증해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/a-mathematical-framework-for-transformer-circuits)
