---
type: "Blog Post"
title: "[Anthropic][Interpretability] (22.06.17) AI 뉴런은 무엇에 반응할까?"
description: "앤스로픽의 SoLU 실험에서 사람이 뉴런의 반응을 설명하기 쉬워진 이유와 강하게 반응한 사례만 볼 때 놓치는 부분을 살펴봅니다."
date: "2022-06-17"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/softmax-linear-units"
generated:
  by: "process:anthropic-research"
  at: "2026-12-13T21:20:24+09:00"
sources:
  - id: "article-craft-import-3381"
    resource: "https://www.anthropic.com/research/softmax-linear-units"
    title: "Softmax Linear Units"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-solu/cover.jpg"
redirect_from:
  - "/2026/12/13/anthropic-research-softmax-linear-units/"
---

파이썬의 `if score < 60`과 HTML의 `<button>`에 똑같이 등장하는 기호가 있습니다. 사람은 앞의 부등호를 비교 연산자로 읽고 뒤의 기호는 태그의 시작으로 읽습니다. 언어 모델 안에서도 두 경우에 서로 다른 뉴런이 반응할까요?

[앤스로픽 연구진이 살펴본 모델](https://transformer-circuits.pub/2022/solu/index.html#section-6-3-2)에는 이 기호가 파이썬, 채팅, 마크업 문서 중 어디에 쓰였는지에 따라 구분해서 반응하는 듯한 뉴런들이 있었습니다. 위 코드는 그 차이를 보여 주기 위해 만든 예시입니다.

이렇게 반응에 이름을 붙이기 쉬운 뉴런을 모델 설계 단계에서 더 많이 만들 수 있을까요? [Softmax Linear Units](https://www.anthropic.com/research/softmax-linear-units)는 트랜스포머의 MLP에서 활성화 함수를 바꿔 이 질문을 시험한 연구입니다.

## 이웃 뉴런의 값도 함께 본다

언어 모델이 토큰 하나를 처리할 때 MLP 안에서 여러 숫자가 나옵니다. 활성화 함수는 이 숫자들을 다음 계산에 어떻게 반영할지 정합니다. 흔히 쓰는 GeLU는 숫자 하나씩 따로 처리합니다. 첫 번째 값이 4라면 옆자리에 1이 오든 10이 오든 첫 번째 결과는 같습니다.

[논문 4.2절의 SoLU](https://transformer-circuits.pub/2022/solu/index.html#section-4-2)는 같은 토큰에서 나온 값들에 softmax를 적용해 합이 1인 가중치를 구합니다. 그다음 각 값에 자기 몫의 가중치를 곱합니다. 원문에 나온 네 숫자로 직접 계산해 봤습니다.

| 계산 단계 | 첫째 | 둘째 | 셋째 | 넷째 |
| --- | ---: | ---: | ---: | ---: |
| 입력 | 4 | 1 | 4 | 1 |
| softmax 가중치 | 0.476 | 0.024 | 0.476 | 0.024 |
| SoLU 출력 | 1.905 | 0.024 | 1.905 | 0.024 |

소수점 넷째 자리에서 각각 반올림했습니다. 입력이 4였던 두 자리가 가중치의 약 95%를 나눠 갖습니다. 두 번째 입력은 그대로 1인데도 주변에 큰 값이 둘이나 있어서 출력이 0에 가까워졌습니다.

이렇게 작은 반응을 줄이면 눈에 띄는 패턴을 찾기 쉬워질 수 있습니다. 문제는 작게 반응하는 뉴런도 예측에는 도움이 될 수 있다는 겁니다. 실제로 SoLU만 적용한 모델은 성능이 떨어졌습니다. 연구진은 [SoLU 뒤에 LayerNorm을 추가](https://transformer-circuits.pub/2022/solu/index.html#section-4-3)해 언어 모델 성능을 기존 구조와 비슷한 수준으로 끌어올렸습니다. 사람이 해석한 값은 이 정규화를 거치기 전의 출력입니다.

## 뉴런 하나에 1~2분을 준다면

[평가자들은](https://transformer-circuits.pub/2022/solu/index.html#section-6-1) 뉴런이 강하게 반응한 대목을 색으로 표시한 글을 보통 20개씩 받았습니다. 어느 모델에서 뽑았는지는 가리고 순서도 섞었습니다. 뉴런 하나를 1~2분 동안 살펴보고 가장 강한 반응 중 80% 이상을 한 가지 규칙이나 범주로 설명할 수 있으면 해석 가능으로 표시했습니다.

기본 모델과 SoLU 모델에서 각각 60개씩, 다섯 가지 모델 크기에 걸쳐 총 600개를 평가했습니다. 여기에 16층 모델에서 LayerNorm만 추가한 조건의 뉴런 60개가 더해졌습니다.

[그림 4](https://transformer-circuits.pub/2022/solu/index.html#section-6-2)의 세로축은 이 기준을 통과한 뉴런의 비율입니다. 1층, 16층, 24층, 40층 모델의 결과를 저자들이 요약한 값은 기본 모델 약 35%, SoLU 모델 약 60%입니다. 차이는 약 25%포인트입니다. 64층 모델에서는 33%와 42%로 격차가 9%포인트까지 줄었습니다. 16층에서 LayerNorm만 추가한 조건은 기본 모델과 SoLU 모델 사이에 놓였습니다. 활성화 함수 외에 정규화도 결과에 영향을 줬을 가능성이 있습니다.

## 처음 붙인 이름을 어떻게 검증할까

처음 예시에서 어떤 뉴런이 `<button>`이나 `<form>`에 강하게 반응했다고 해 보겠습니다. 이 뉴런에 ‘HTML 태그 시작’이라는 이름을 붙이고 나면 그다음엔 오히려 이 설명이 틀릴 만한 사례를 찾고 싶습니다. 같은 태그를 파이썬 문자열 안에 넣어도 반응할까요? 반응이 중간 정도인 사례에는 수식이나 채팅 기록이 섞여 있지 않을까요?

[저자들이 출판 후 남긴 주석](https://transformer-circuits.pub/2022/solu/index.html#section-6-1)에도 비슷한 고민이 담겨 있습니다. 가장 강한 반응에서 한 가지 의미가 선명하게 보여도 약한 반응까지 같은 의미로 설명할 수 있을지는 후속 실험을 거치며 확신이 줄었다고 합니다. [LayerNorm 전후의 사례를 비교한 대목](https://transformer-circuits.pub/2022/solu/index.html#section-6-4)도 함께 읽어 볼 만합니다. 약 60%라는 숫자는 사람이 짧은 시간 안에 설명을 떠올릴 수 있었던 비율입니다. 그 설명이 새로운 입력에서도 맞는지는 별도로 확인해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/softmax-linear-units)
