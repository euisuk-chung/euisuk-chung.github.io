---
type: "Blog Post"
title: "[Anthropic][Interpretability] (22.03.08) 문맥 학습은 언제 생길까?"
description: "앤스로픽이 반복되는 토큰을 찾는 induction head와 문맥 학습의 관계를 훈련 시점, 모델 구조 변경, 헤드 제거 실험으로 어떻게 확인했는지 살펴봅니다."
date: "2022-03-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/in-context-learning-and-induction-heads"
generated:
  by: "process:anthropic-research"
  at: "2026-12-13T19:21:56+09:00"
sources:
  - id: "article-craft-import-1510"
    resource: "https://www.anthropic.com/research/in-context-learning-and-induction-heads"
    title: "In-context learning and induction heads"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-induction/cover.jpg"
redirect_from:
  - "/2026/12/13/anthropic-research-in-context-learning-and-induction-heads/"
---

오늘 하루만 빨간 삼각형 다음에는 파란 원을 찍기로 한 인쇄소가 있습니다. 종이 한쪽에서 빨간 삼각형과 파란 원이 붙어 있는 걸 봤다면, 한참 뒤에 빨간 삼각형이 다시 나왔을 때 다음 도형을 짐작할 수 있습니다. 내일은 파란 원 대신 검은 별을 찍기로 하면 어떨까요? 오늘의 규칙을 잘 외운 사람일수록 내일 첫 줄을 유심히 봐야 합니다.

언어 모델도 입력을 읽는 동안 앞에서 본 예시를 활용해 다음 토큰을 더 잘 예측할 수 있습니다. 이런 능력을 문맥 학습(in-context learning)이라고 합니다. [앤스로픽의 2022년 연구](https://www.anthropic.com/research/in-context-learning-and-induction-heads)는 훈련 중에 이 능력이 언제 나타나는지 추적했습니다. 입력에서 반복을 찾는 특정 어텐션 헤드가 생기는 시점과 비교하기 위해서입니다.

## 반복을 찾았다는 걸 어떻게 알까

모델이 ‘대한’ 뒤에 ‘민국’을 예측했다고 해서 방금 본 문장을 참고했다고 말하기는 어렵습니다. 훈련 데이터에서 워낙 자주 본 조합일 수 있으니까요. 연구진은 무작위로 뽑은 토큰을 한 번 더 이어 붙였습니다. 예를 들어 첫 묶음이 A B D C라면 두 번째 묶음의 첫 A를 본 순간에 B의 예측 점수를 높이는 헤드를 찾습니다.

여기서 어텐션이 향할 곳은 첫 A의 **다음 자리**입니다. 그 자리에서 읽어 올 값은 B이고, 그 자리를 찾을 단서는 바로 앞에 A가 있었다는 사실입니다. [앞 글에서 살펴본 두 층짜리 회로](https://euisuk-chung.github.io/2021/12/22/anthropic-research-a-mathematical-framework-for-transformer-circuits/)에서는 첫 층이 직전 토큰의 정보를 전달해 줍니다. 다음 층에서 그 단서를 이용해 B를 찾아 예측에 반영하는 헤드가 induction head입니다. [원문에서 반복 입력에 대한 어텐션 패턴을 볼 수 있습니다.](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html#argument-phase-change)

## 문서 뒤쪽에서 예측이 얼마나 나아지나

이제 자연스러운 글을 읽힙니다. 실제로 등장한 토큰에 모델이 높은 확률을 줬을수록 예측 손실은 작습니다. 연구진은 여러 문서에 걸쳐 50번째와 500번째 토큰의 평균 손실을 비교했습니다. 두 시점 모두 예측을 잘하는 모델과, 앞부분을 읽은 덕을 뒤에서 특히 많이 보는 모델을 구분할 수 있습니다.

아래 숫자는 계산을 보여 주기 위한 가상 예시입니다. 단위는 나트(nat)입니다.

| 모델 | 50번째 손실 | 500번째 손실 | 뒤에서 줄어든 양 |
| --- | ---: | ---: | ---: |
| 가 | 3.2 | 2.6 | 0.6 |
| 나 | 2.7 | 2.6 | 0.1 |

두 모델은 500번째 위치에서 같은 점수를 받습니다. 그런데 문서를 더 읽으면서 손실이 크게 줄어든 쪽은 가입니다. 이 차이에는 글에 반복해서 나오는 이름이나 문체에 익숙해진 효과도 담깁니다. 과제 설명과 예시 몇 개를 보고 새로운 분류 문제를 푸는 능력까지 이 숫자 하나로 평가하기는 어렵습니다.

## 두 변화가 함께 움직이는지 시험하다

[훈련 과정의 그래프](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html#argument-phase-change)를 보면 두 층 이상인 모델에서 문서 뒤쪽의 상대적인 이득이 훈련 초반 짧은 구간에 급격히 커집니다. 무작위 입력의 반복 패턴을 따라가는 헤드도 이때 나타납니다. 두 변화에 공통된 원인이 있을 가능성이 남습니다. 그래서 연구진은 회로가 만들어지는 조건을 바꿔 봤습니다.

기본 구조가 한 층이면 직전 토큰의 정보를 미리 전달할 층이 없습니다. 연구진은 현재 위치의 키와 직전 위치의 키를 섞되 각 헤드가 섞는 비율을 학습하게 했습니다. [이렇게 키를 바꾼 실험](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html#argument-architectural-requirements)에서는 한 층에서도 문맥 학습이 나타났고, 두 층 이상에서는 나타나는 시점이 앞당겨졌습니다.

[훈련이 끝난 모델에서 헤드의 출력을 차단한 실험](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html#argument-ablations)은 기여도를 더 직접적으로 보여 줍니다. 어텐션만 쓰는 작은 모델에서 induction head를 차단하면 문서 뒷부분에서 얻던 이득이 거의 사라졌습니다. 다른 헤드를 차단했을 때는 오히려 이 차이가 커지는 경우도 있었습니다. 앞부분의 예측이 더 나빠져도 차이가 커질 수 있으니, 표의 마지막 열을 볼 때는 앞의 두 열도 함께 확인해야 합니다.

큰 모델에서 같은 시기에 변화가 관찰됐다는 사실만으로 작은 모델에서 측정한 기여율까지 그대로 적용할 수는 없습니다. [저자들의 논의](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html#discussion)에서 눈여겨볼 대목도 여기입니다. 반복을 활용하는 회로가 존재하는지, 특정 모델이 문맥을 활용할 때 그 회로에 얼마나 의존하는지는 서로 다른 실험으로 답해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/in-context-learning-and-induction-heads)
