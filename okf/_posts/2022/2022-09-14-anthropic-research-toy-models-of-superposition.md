---
type: "Blog Post"
title: "[Anthropic][Interpretability] (22.09.14) 두 차원에 특징 다섯 개를 담는 법"
description: "앤스로픽의 작은 신경망이 드물게 나타나는 특징 다섯 개를 평면에 배치하는 과정과 서로 다른 특징 사이에 간섭이 생기는 이유를 살펴봅니다."
date: "2022-09-14"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/toy-models-of-superposition"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T03:45:17+09:00"
sources:
  - id: "article-craft-import-3405"
    resource: "https://www.anthropic.com/research/toy-models-of-superposition"
    title: "Toy models of superposition"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-superposition/cover.jpg"
redirect_from:
  - "/2026/12/14/anthropic-research-toy-models-of-superposition/"
---

종이에 한 점을 찍고 그 점에서 출발하는 화살표 다섯 개를 그려 봅시다. 다섯 방향을 골고루 벌려 놓으면 화살표 끝이 정오각형을 이룹니다. [앤스로픽의 2022년 연구](https://www.anthropic.com/research/toy-models-of-superposition)에서는 작은 신경망에 입력값을 압축했다가 복원하는 일을 시켰더니 이런 모양이 나왔습니다.

평면에 화살표를 다섯 개 그리는 일은 어렵지 않습니다. 문제는 화살표마다 길이를 다르게 정하고 다섯 벡터를 더한 뒤, 그 합만 보고 원래 길이를 알아맞히는 일입니다. 정오각형의 중심에서 꼭짓점을 향하는 벡터 다섯 개의 길이가 같으면 합은 0입니다. 아무것도 입력하지 않았을 때와 구별할 수 없죠.

## 다섯 개 중 하나만 켜진다면

반대로 한 번에 화살표 하나만 쓸 수 있다면 합을 보고도 어느 화살표를 얼마나 길게 그렸는지 알 수 있습니다. 방향으로 종류를, 길이로 크기를 읽으면 됩니다. 이 두 상황 사이에 연구진이 실험한 조건이 있습니다.

[원문의 입력 데이터 설계](https://transformer-circuits.pub/2022/toy_model/index.html#demonstrating-setup-x)에서 숫자 하나가 특징 하나에 해당합니다. 각 숫자는 정해진 확률로 0이 되고, 나머지 경우에는 0과 1 사이에서 균일하게 뽑습니다. 0이 될 확률을 희소성(sparsity)이라고 합니다.

특징 다섯 개가 각각 독립적으로 5% 확률로 켜진다고 해봅시다. 이 조건으로 직접 계산하면 다음과 같습니다.

| 켜진 특징 수 | 계산 방법 | 확률 |
| --- | --- | ---: |
| 없음 | 0.95를 다섯 번 곱함 | 77.38% |
| 한 개 | 5 × 0.05 × 0.95의 네제곱 | 20.36% |
| 두 개 이상 | 전체에서 앞의 두 경우를 뺌 | 2.26% |

둘 이상이 동시에 켜지는 입력은 전체의 약 2.26%입니다. 그러면 드물게 생기는 복원 오류를 감수하면서 여러 특징에 평면을 나눠 주는 편이 평균적으로 유리할 수 있습니다. 이렇게 숨은 공간의 차원 수보다 많은 특징을 여러 방향에 겹쳐 표현하는 현상을 연구진은 **superposition**이라고 부릅니다.

## 하나만 켜져도 생기는 간섭

[실험 모델](https://transformer-circuits.pub/2022/toy_model/index.html#demonstrating-setup-model)은 각 특징에 해당하는 벡터에 입력값을 곱하고 모두 더해 압축합니다. 복원할 때는 이 합과 각 특징 벡터의 내적을 구한 뒤 편향을 더합니다. 연구진은 이 값을 그대로 출력하는 모델과 마지막에 ReLU를 적용해 음수를 0으로 바꾸는 모델을 비교했습니다.

이 복원 방식에는 특징이 하나만 켜져도 생기는 문제가 있습니다. 계산을 단순하게 하려고 정오각형의 다섯 방향에 길이가 1인 벡터를 놓고 편향은 0으로 두겠습니다. 한 방향에만 1을 입력하면 자기 자신과의 내적은 1입니다. 그런데 이웃 방향과 이루는 각이 72도라서 그쪽 내적도 약 0.31이 됩니다. 입력하지 않은 특징이 출력에 조금씩 섞입니다.

![위쪽 벡터와 내적하면 양옆은 약 0.31, 반대편 두 방향은 약 −0.81이 되는 정오각형](/img/reviews/2026/anthropic-research-superposition/interference.jpg)

[원논문의 정오각형 배치](https://transformer-circuits.pub/2022/toy_model/index.html#geometry-perturb)를 단위벡터로 다시 그려 내적을 계산한 예시입니다.
{: .caption}

반대편 두 방향과의 각은 144도입니다. 내적이 약 −0.81이므로 ReLU를 통과하면 0이 됩니다. 이웃 쪽에 남은 양수는 ReLU만으로 지울 수 없습니다. [원문의 오각형 실험](https://transformer-circuits.pub/2022/toy_model/index.html#geometry-perturb)에서는 모델이 음의 편향으로 작은 양수를 줄이고 벡터 길이도 조정합니다. 위 계산은 각도의 효과만 보기 위한 예시입니다.

## 언제 다섯 방향이 나타날까

정오각형은 다섯 특징의 중요도가 같고 각각 5% 확률로 켜지는 조건에서 나타났습니다. 중요도는 [복원 오차에 곱하는 가중치](https://transformer-circuits.pub/2022/toy_model/index.html#demonstrating-setup-loss)입니다. 다섯 개 중 하나만 더 자주 켜지게 하자 이웃한 방향들이 그 특징에서 멀어졌습니다. 반대로 그 특징이 켜지는 빈도를 충분히 낮추자 해당 벡터는 원점으로 가고 나머지 네 개가 서로 마주 보는 두 쌍으로 배치됐습니다.

[특징 20개를 5차원으로 압축한 별도 실험](https://transformer-circuits.pub/2022/toy_model/index.html#demonstrating-basic-results)에서는 특징마다 중요도를 다르게 줬습니다. 선형 모델은 중요도가 높은 다섯 개를 표현했습니다. ReLU를 쓰는 모델도 모든 특징이 매번 켜지면 비슷하게 행동했습니다. 특징들이 드물게 켜질수록 다섯 개를 넘어 더 많은 특징에 방향을 할당하는 모습이 나타났습니다.

처음의 정오각형을 가로축과 세로축으로 나눠 보면 한 축의 값에 여러 화살표가 영향을 줍니다. 그래서 뉴런 하나가 서로 다른 입력에 반응하더라도 여러 뉴런을 함께 보면 각각의 특징을 구분할 여지가 있습니다. 이 실험에서는 연구자가 특징을 미리 정해 두어 방향과 입력을 직접 대조할 수 있었습니다. 실제 언어 모델에서는 어떤 방향이 어떤 개념에 해당하는지부터 별도로 검증해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/toy-models-of-superposition)
