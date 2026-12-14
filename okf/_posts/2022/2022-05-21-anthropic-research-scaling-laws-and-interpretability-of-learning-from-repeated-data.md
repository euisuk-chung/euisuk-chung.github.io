---
type: "Blog Post"
title: "[Anthropic][Interpretability] (22.05.21) 같은 글을 100번 읽으면 어떻게 될까?"
description: "앤스로픽의 반복 데이터 실험에서 훈련 토큰 중 반복분의 비율이 같아도 반복 횟수에 따라 처음 보는 글의 예측 손실이 달라진 이유를 살펴봅니다."
date: "2022-05-21"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/scaling-laws-and-interpretability-of-learning-from-repeated-data"
generated:
  by: "process:anthropic-research"
  at: "2026-12-13T20:43:39+09:00"
sources:
  - id: "article-craft-import-3372"
    resource: "https://www.anthropic.com/research/scaling-laws-and-interpretability-of-learning-from-repeated-data"
    title: "Scaling laws and interpretability of learning from repeated data"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-repeat/cover.jpg"
redirect_from:
  - "/2026/12/13/anthropic-research-scaling-laws-and-interpretability-of-learning-from-repeated-data/"
---

사내 문서로 언어 모델을 훈련하려고 합니다. 수집한 문서에 중복이 좀 있어서 확인해 보니 전체 훈련 토큰의 10%가 반복해서 읽을 자료에서 나옵니다. 이 숫자만으로 중복을 제거할지 판단할 수 있을까요?

한 팀은 매뉴얼 열 권을 각각 열 번씩 넣었고 다른 팀은 한 권을 백 번 넣었습니다. 매뉴얼 길이가 같다면 양쪽 모두 백 권 분량입니다. 그래도 한 권의 내용을 통째로 외우기에는 두 번째 조건이 유리해 보입니다. 그럼 처음 보는 매뉴얼을 읽을 때는 어떨까요?

[앤스로픽의 2022년 연구](https://www.anthropic.com/research/scaling-laws-and-interpretability-of-learning-from-repeated-data)는 반복 자료가 차지하는 비중을 고정한 채 **몇 종류의 자료를 몇 번씩 읽느냐**를 바꿔 봤습니다.

## 반복분 10%를 세 가지 방법으로 채우기

[논문 그림 1](https://arxiv.org/pdf/2205.10487#page=2)의 실험을 계산하기 쉽게 훈련 토큰 100만 개로 줄여 보겠습니다. 90만 개는 한 번씩만 보여 줍니다. 나머지 10만 개를 채우기 위해 원문에서 무작위로 일부를 뽑습니다.

| 뽑은 원문의 길이 | 전체 훈련량 대비 원문 비율 | 원문을 보여 주는 횟수 | 훈련에 쓰는 분량 |
| ---: | ---: | ---: | ---: |
| 10,000토큰 | 1% | 10회 | 100,000토큰 |
| 1,000토큰 | 0.1% | 100회 | 100,000토큰 |
| 100토큰 | 0.01% | 1,000회 | 100,000토큰 |

가운데 줄을 보면 논문에 나오는 0.1%와 10%가 어떻게 연결되는지 알 수 있습니다. 전체 훈련량의 0.1% 길이인 원문을 100번 보여 주면 훈련할 때 읽은 양의 10%가 됩니다. 이 계산에서 첫 번째로 읽는 분량도 100회에 포함됩니다.

평가할 글은 따로 빼 둡니다. 훈련에서 반복한 구절을 잘 외웠는지와 처음 보는 글에서 다음 토큰을 잘 예측하는지를 구분하기 위해서입니다. 실제로 등장한 토큰에 모델이 높은 확률을 줄수록 예측 손실은 작아집니다.

## 반복 횟수를 늘리면 계속 나빠질까

[그림 2 왼쪽](https://arxiv.org/pdf/2205.10487#page=3)에서 가로축은 반복 자료를 학습한 횟수이고, 세로축은 처음 보는 글에서 측정한 테스트 손실입니다. 같은 색의 점을 따라가면 모델 크기를 고정하고 반복 횟수만 바꾼 결과를 볼 수 있습니다.

파라미터가 약 8억 개인 모델의 노란 선은 중간에 솟았다가 다시 내려옵니다. 원문의 비율이 약 0.1%이고 반복 횟수가 100회 안팎일 때 손실이 특히 컸습니다. [본문의 비교](https://arxiv.org/pdf/2205.10487#page=4)에 따르면 이때 손실은 중복 없이 훈련한 약 3억 4천만 개짜리 모델에 가까워집니다. 같은 손실을 내는 모델 크기로 환산하면 절반 수준이라는 얘기입니다.

반복 횟수가 더 많은 쪽에서 손실이 다시 내려온 이유는 무엇일까요? 표를 한 번 더 보면, 반복 횟수가 10배로 늘어날 때마다 외울 원문의 양은 10분의 1로 줄어듭니다. 저자들은 외울 만큼 자주 접하면서도 외우는 데 상당한 용량이 필요한 구간에서 손해가 클 수 있다고 봤습니다. [그림 2 오른쪽](https://arxiv.org/pdf/2205.10487#page=3)에서는 반복 자료의 훈련 손실이 급격히 떨어질 무렵에 테스트 손실이 중복 없는 모델의 추세에서 벗어납니다. 두 변화가 맞물렸다는 관찰이 이 가설의 근거입니다. 암기에 쓰인 용량을 직접 측정한 값은 없습니다.

## 훈련 도중에도 손실이 오를 수 있다

[그림 3](https://arxiv.org/pdf/2205.10487#page=4)은 가로축부터 다릅니다. 이번에는 한 모델이 훈련을 시작한 뒤 지금까지 읽은 토큰 수를 따라갑니다. 반복 자료의 비중을 90%까지 높인 왼쪽 패널에서는 일부 모델의 테스트 손실이 떨어지다가 중간에 올라가고, 훈련을 더 진행하면 다시 떨어집니다. 이런 현상을 더블 디센트(double descent)라고 합니다. 비중이 50%인 오른쪽에서는 손실이 한동안 줄지 않는 형태로도 나타납니다.

처음의 매뉴얼 사례로 돌아가면, 훈련 기록에 ‘반복분 10%’만 적어 두기에는 아쉽습니다. 원문이 몇 토큰이고 몇 번 노출됐는지, 훈련 도중 따로 떼어 둔 문서의 손실이 어떻게 바뀌었는지까지 기록해야 두 팀의 결과를 비교할 수 있습니다.

[논문 5.5절](https://arxiv.org/abs/2205.10487)에서 저자들은 반복할 자료를 무작위로 뽑았다고 강조합니다. 품질이 검증된 매뉴얼을 의도적으로 더 자주 보여 주는 상황에는 별도 실험이 필요합니다. 실제 목표가 사내 문의에 답하는 일이라면 처음 보는 질문에 정확히 답하는지도 함께 평가해야 합니다. 논문에서 측정한 테스트 손실만으로는 그 결과까지 알 수 없습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/scaling-laws-and-interpretability-of-learning-from-repeated-data)
