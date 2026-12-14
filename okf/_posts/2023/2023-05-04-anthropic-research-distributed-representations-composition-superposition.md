---
type: "Blog Post"
title: "[Anthropic][Interpretability] (23.05.04) 도형 15개를 뉴런 4개로 구별하면 뭘 잃을까?"
description: "색과 모양을 조합하는 방법과 뉴런을 여러 특징이 공유하는 방법을 비교하고, 도형을 구별하면서도 빨간색을 선형으로 읽어 내지 못하는 이유를 계산해 봅니다."
date: "2023-05-04"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/distributed-representations-composition-superposition"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T18:01:04+09:00"
sources:
  - id: "article-craft-import-144299"
    resource: "https://www.anthropic.com/research/distributed-representations-composition-superposition"
    title: "Distributed representations: Composition & superposition"
    last_modified: "2026-09-28T03:21:42Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-mix/cover.jpg"
---

빨간 원과 빨간 삼각형을 정확히 구별하는 모델이 있습니다. 그렇다면 그 안에서 빨간색을 찾는 일도 쉬울까요?

뉴런 네 개가 켜지고 꺼지는 패턴으로 도형을 구별한다고 해 보겠습니다. 모델이 도형마다 다른 패턴을 만들더라도, 그 네 값에 가중치를 곱해 더한 뒤 기준점 하나로 빨간 도형을 가려내는 일은 불가능할 수 있습니다. 아래에서 도형 네 개만 가지고 직접 확인해 보겠습니다.

## 같은 도형을 기록하는 세 가지 방법

크리스 올라(Chris Olah)는 2023년 연구 노트에서 사이먼 소프(Simon Thorpe)의 색과 모양 예시를 다시 살펴봅니다. 색은 흰색, 빨간색, 초록색, 파란색, 검은색 다섯 가지이고 모양은 원, 삼각형, 정사각형 세 가지입니다. 한 번에 도형을 하나씩 보여 주고 각 뉴런은 0이나 1만 출력한다고 가정합니다. (출처: [분산 표현에 관한 연구 노트](https://transformer-circuits.pub/2023/superposition-composition/index.html))

| 기록 방식 | 필요한 뉴런 수 | 빨간 원을 보여 주면 |
| --- | ---: | --- |
| 조합마다 전용 뉴런을 둠 | 15 | 빨간 원 전용 뉴런이 켜짐 |
| 색과 모양을 따로 기록 | 8 | 빨간색 뉴런과 원 뉴런이 켜짐 |
| 도형마다 서로 다른 네 자리 코드를 배정 | 4 | 원문 예시에서는 두 번째 뉴런만 켜짐 |

첫 번째 방법에서는 빨간 원, 빨간 삼각형, 빨간 정사각형에 각자 자리가 있습니다. 세 뉴런의 출력을 더하면 빨간 도형을 찾을 수 있습니다. 이때 모델 안에 빨간색만 담당하는 뉴런이 하나도 없다는 점이 재밌습니다. 내부 활성값으로 어떤 속성을 예측하는 **선형 프로브(linear probe)**가 정답을 맞혔다고 해서, 모델도 그 속성을 별도 단위로 관리한다고 단정하기는 어렵습니다. (출처: [Local Codes](https://transformer-circuits.pub/2023/superposition-composition/index.html#distributed-local))

두 번째 방법에서는 빨간 원과 빨간 삼각형이 빨간색 뉴런을 함께 씁니다. 빨간 원을 보고 배운 내용이 빨간 삼각형에 대한 판단에도 영향을 줄 수 있는 구조입니다. 이렇게 독립적인 특징을 결합해 대상을 나타내는 방식을 **조합(composition)**이라고 합니다. (출처: [Compositional Codes](https://transformer-circuits.pub/2023/superposition-composition/index.html#distributed-compositional))

## 네 자리 코드에서 빨간색을 찾아보면

세 번째 방법은 뉴런 4개로 가능한 16가지 패턴 중 아무것도 켜지지 않은 경우를 비워 두고, 남은 15개를 도형에 하나씩 배정합니다. 도형 하나에 대응하는 패턴을 알면 그 도형을 찾을 수 있습니다. 이제 원문에서 네 가지 패턴만 골라 보겠습니다. 왼쪽부터 A, B, C, D 순서이고 1은 켜진 상태입니다.

![빨간 원 0100과 빨간 삼각형 1110을 더한 결과와 초록 원 1100과 흰 삼각형 0110을 더한 결과가 모두 1210이다.](/img/reviews/2023/anthropic-research-mix/codes.jpg)

원문 코드에서 고른 네 패턴을 자리별로 더했습니다. (출처: [Olah가 소개한 Thorpe의 Highly Distributed Code](https://transformer-circuits.pub/2023/superposition-composition/index.html#distributed-dense))
{: .caption}

빨간 원은 B만 켜지고 빨간 삼각형은 A, B, C가 켜집니다. 두 도형에서 A는 한 번, B는 두 번, C는 한 번 켜졌습니다. 초록 원과 흰 삼각형도 같은 방식으로 세어 보면 **두 묶음 모두 좌표별 합이 (1, 2, 1, 0)**입니다. 가운데 2는 두 번 켜졌다는 집계값입니다.

각 뉴런에 어떤 가중치를 주더라도 두 묶음의 점수 합은 같습니다. B에 10점을 주면 양쪽 모두 B에서 20점씩 받는 식입니다. 그런데 빨간 도형 두 개만 기준점을 넘으려면 그 둘의 점수 합도 나머지 둘보다 커야 합니다. 두 조건을 동시에 만족시킬 방법이 없습니다.

이 계산은 원문의 코드로 직접 해 본 예시입니다. 입력 패턴을 표에서 조회하면 여전히 도형을 전부 구별할 수 있습니다. 빨간색을 읽기 어렵다는 결론은 **가중합과 기준점 하나**를 쓰는 경우에 해당합니다. 코드를 다르게 배정하면 어떤 속성을 쉽게 읽을 수 있는지도 달라집니다.

## 조합과 중첩을 함께 쓰는 경우

세 번째 방법처럼 여러 특징이 같은 뉴런을 나눠 쓰는 방식을 이 글에서는 **중첩(superposition)**으로 설명합니다. 뉴런 네 개로 열다섯 가지 대상을 가리킬 수 있었던 데는 한 번에 하나만 보여 준다는 조건이 중요했습니다. 열다섯 개 각각이 독립적으로 있거나 없을 수 있다면 구분할 경우의 수는 32,768가지가 됩니다. 네 자리로 구별할 수 있는 16가지를 훌쩍 넘습니다. (출처: [Composition vs Superposition](https://transformer-circuits.pub/2023/superposition-composition/index.html#distributed-composition-v-superposition))

그렇다면 색과 모양은 따로 두되, 색끼리는 뉴런을 공유하면 어떨까요? 도형 하나에 색이 하나뿐이라면 다섯 색이 동시에 켜지는 경우까지 준비할 필요가 없습니다. 원문의 네 번째 예시에서는 색을 뉴런 세 개로, 모양을 두 개로 기록합니다. 초록색은 A와 B, 정사각형은 D와 E를 켭니다. 두 패턴을 합치면 초록 정사각형이 됩니다. 여기서 A부터 E까지는 네 번째 예시에서 새로 배정한 뉴런입니다. (출처: [Mixing Composition and Superposition](https://transformer-circuits.pub/2023/superposition-composition/index.html#distributed-mixing))

결국 “빨간색을 알고 있나?”라는 질문에는 어떤 실험을 했는지까지 붙여야 합니다. 도형 이름을 전부 맞혔는지, 가중합 한 번으로 빨간색을 가려냈는지, 다른 모양을 볼 때도 같은 색 특징을 재사용하는지에 따라 답이 달라지니까요. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/distributed-representations-composition-superposition))
