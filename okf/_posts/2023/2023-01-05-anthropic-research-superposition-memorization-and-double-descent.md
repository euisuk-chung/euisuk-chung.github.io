---
type: "Blog Post"
title: "[Anthropic][Interpretability] (23.01.05) 데이터가 늘면 왜 오차가 커질까?"
description: "앤스로픽의 작은 신경망에서 훈련 예시를 통째로 외울 때와 입력의 특징을 학습할 때 나타나는 기하 구조를 비교하고 그 사이에서 테스트 오차가 커진 실험을 살펴봅니다."
date: "2023-01-05"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/superposition-memorization-and-double-descent"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T15:21:17+09:00"
sources:
  - id: "article-craft-import-3433"
    resource: "https://www.anthropic.com/research/superposition-memorization-and-double-descent"
    title: "Superposition, memorization, and double descent"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2023"
image: "/img/reviews/2026/anthropic-research-descent/cover.jpg"
redirect_from:
  - "/2026/12/14/anthropic-research-superposition-memorization-and-double-descent/"
---

같은 구조의 신경망에 훈련 예시를 1,000개, 2,000개, 5,000개씩 줍니다. 새 데이터로 시험을 봤더니 2,000개를 본 모델이 나머지 둘보다 오차가 큽니다. 훈련 데이터에 잘못된 정답이 섞였을까요? 이 실험에서는 입력을 그대로 복원하면 정답입니다.

[앤스로픽의 2023년 연구](https://www.anthropic.com/research/superposition-memorization-and-double-descent)에서 연구진은 이런 오차 곡선을 발견하고, 신경망이 압축한 정보가 데이터 양에 따라 어떻게 달라지는지 들여다봤습니다. 은닉층에 숫자가 딱 두 개라서 모델이 기억한 내용을 평면에 그려 볼 수 있었습니다.

## 점 하나는 무엇을 뜻할까

[앞선 연구](/2022/09/14/anthropic-research-toy-models-of-superposition/)에서는 서로 다른 특징이 같은 공간을 나눠 쓰는 중첩(superposition)을 다뤘습니다. 예를 들어 좌우와 위아래 두 축만 있는 평면에도 여러 방향을 그릴 수 있습니다. 동시에 나타나는 특징이 드물면 방향이 서로 직각을 이루지 않아도 각 특징을 구분할 수 있습니다.

이번 [실험 설정](https://transformer-circuits.pub/2023/toy-double-descent/index.html#setup)에서는 입력 하나에 숫자 1만 개가 들어갑니다. 각 자리가 0일 확률은 99.9%입니다. 평균적으로 10개 정도만 값이 있고, 입력 벡터의 길이는 1로 맞춥니다. 모델은 이 숫자들을 두 개로 압축한 다음 원래의 1만 개를 최대한 가깝게 복원합니다.

두 숫자를 좌표로 삼아 그림을 그릴 때, 점 하나를 찍는 방법이 두 가지입니다.

- **특징을 그릴 때**는 입력의 한 자리만 1로 켜서 압축합니다. 예를 들어 37번째 자리가 가리키는 방향을 볼 수 있습니다.
- **예시를 그릴 때**는 실제로 학습한 입력 하나를 통째로 압축합니다. 37번째를 포함해 여러 자리에 값이 있었다면 각 방향이 그 값만큼 섞여서 점 하나가 됩니다.

![예시가 적을 때 예시 여섯 개가 육각형을 이루는 도식과 데이터가 많을 때 특징 다섯 개가 오각형을 이루는 도식](/img/reviews/2026/anthropic-research-descent/regimes.jpg)

왼쪽 점은 훈련 예시, 오른쪽 점은 입력 특징입니다. [원문의 데이터 크기별 비교](https://transformer-circuits.pub/2023/toy-double-descent/index.html#change-with-dataset-size)를 바탕으로 두 경우를 단순화해 그렸습니다.
{: .caption}

예시가 적을 때 연구진은 처음에 특징을 그려 봤습니다. 점이 흩어져 있어서 규칙을 알아보기 어려웠습니다. 그런데 같은 모델에 훈련 예시를 하나씩 넣어 그리자 다각형이 보였습니다. 예시가 여섯 개일 때는 여섯 방향이 나타났습니다. 훈련 데이터가 충분히 많아진 쪽에서는 특징 다섯 개가 뚜렷한 오각형을 이뤘습니다. [원문의 두 표현 비교](https://transformer-circuits.pub/2023/toy-double-descent/index.html#datapoints-vs-features)에서 먼저 행 이름을 보고 점을 따라가 보세요.

## 평면에 예시 여섯 개를 외우는 방법

여기서 두 숫자로 여섯 가지 입력을 정확히 복원할 수 있다는 말이 낯설 수 있습니다. 원문의 ReLU 출력 구조로 직접 계산해 봤습니다. 계산을 짧게 하기 위해 입력을 여섯 자리로 줄이고, 한 자리만 1이고 나머지는 0인 예시 여섯 개를 준비합니다. 이 경우에는 특징 하나와 훈련 예시 하나가 일치합니다.

![육각형의 인접한 두 방향을 따로 켜면 정확히 복원되지만 동시에 켜면 각 좌표가 0.71에서 1.12로 커지는 계산](/img/reviews/2026/anthropic-research-descent/hexagon.jpg)

왼쪽은 직접 정한 여섯 방향이고, 오른쪽은 첫 두 좌표의 복원 결과입니다. [연구의 출력 모델](https://transformer-circuits.pub/2023/toy-double-descent/index.html#setup)에 맞춰 만든 계산 예시입니다.
{: .caption}

길이가 √2인 화살표 여섯 개를 60도 간격으로 놓습니다. 1번 입력을 켜면 압축 결과가 1번 화살표입니다. 복원할 때는 이 화살표와 각 화살표의 내적을 구한 뒤 1을 뺍니다. 음수는 ReLU가 0으로 만듭니다.

1번과 자기 자신의 내적은 2입니다. 1을 빼면 원래 값인 1이 남습니다. 바로 옆 화살표와의 내적은 1이라서 0이 됩니다. 나머지 화살표와의 내적은 더 작으니 모두 0입니다. 어느 번호에서 시작해도 같은 계산이 성립합니다.

이제 1번과 2번을 동시에 켜고 길이를 1로 맞춥니다. 각각의 입력값은 약 0.71입니다. 그런데 복원한 값은 두 자리 모두 약 1.12입니다. 아래 코드는 이 차이를 재현합니다.

```python
import numpy as np

angle = np.arange(6) * np.pi / 3
W = np.sqrt(2) * np.stack([np.cos(angle), np.sin(angle)])

def reconstruct(x):
    return np.maximum(W.T @ (W @ x) - 1, 0)

assert np.allclose(reconstruct(np.eye(6)), np.eye(6))
x = np.array([1, 1, 0, 0, 0, 0]) / np.sqrt(2)
print(x[:2].round(2), reconstruct(x)[:2].round(2))
```

여섯 예시를 한 번도 틀리지 않고 복원했는데, 그중 두 개를 섞자마자 오차가 생겼습니다. 이 계산은 외운 예시와 새 조합의 차이를 보여 줍니다. 데이터 양을 바꿔 신경망을 훈련한 결과는 원문의 그래프에서 따로 확인할 수 있습니다.

## 오차가 커진 구간에서 알 수 있는 것

[테스트 손실 그래프](https://transformer-circuits.pub/2023/toy-double-descent/index.html#change-with-dataset-size)의 가로축을 따라 1천, 2천, 5천을 차례로 짚어 보세요. 연구진은 각 데이터 크기에서 훈련 데이터를 뽑는 난수 시드를 달리해 모델 네 개를 훈련하고 테스트 손실을 평균 냈습니다. 앞서 내려오던 손실이 2천 부근에서 다시 올라갔다가 그 뒤로 내려갑니다. 이런 모양을 데이터 크기에 따른 **이중 하강(double descent)**이라고 합니다.

그래프의 점선은 손실이 1인 곳에 있습니다. 왜 1이 유용한 기준일까요? 모든 칸에 0을 출력하면 각 좌표의 오차를 제곱해서 더한 값은 입력 벡터 길이의 제곱과 같습니다. 입력 길이를 1로 맞췄으니 어느 예시에서나 손실이 1입니다. 예를 들어 두 칸만 0.8과 0.6이라면 0.64와 0.36을 더해 1이 됩니다. 훈련 예시가 2천 개일 때의 평균 테스트 손실은 이 기준보다도 높았습니다.

오차가 커진 구간은 예시를 나타내던 다각형이 흐려지고 특징을 나타내는 다각형은 아직 뚜렷하지 않은 구간과 겹칩니다. 두 현상이 함께 나타났다는 관찰이 흥미롭습니다. 그 사이에서 어떤 계산이 오차를 키웠는지는 [연구진이 남겨 둔 질문](https://transformer-circuits.pub/2023/toy-double-descent/index.html#conclusion)입니다.

학습 조건을 바꾸면 곡선도 달라집니다. [은닉 차원을 4로 늘린 부록 실험](https://transformer-circuits.pub/2023/toy-double-descent/index.html#wd-epochs-double-descent)에서는 학습을 오래 할수록 봉우리가 더 높아졌고, 가중치 감쇠(weight decay)를 0.01에서 1로 높이자 봉우리가 사라졌습니다. 처음의 2천이라는 숫자도 이 실험에서 관찰한 위치입니다. 다른 모델을 살펴볼 때 더 유용한 질문은 따로 있습니다. 오차가 커지기 전과 후에, 모델이 서로 구분해서 기억하는 대상은 어떻게 달라졌을까요?

[Anthropic Research 원문](https://www.anthropic.com/research/superposition-memorization-and-double-descent)
