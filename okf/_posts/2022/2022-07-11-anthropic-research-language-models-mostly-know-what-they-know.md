---
type: "Blog Post"
title: "[Anthropic][Alignment] (22.07.11) AI는 자기가 아는 걸 얼마나 잘 알까?"
description: "앤스로픽이 답변을 쓴 뒤 정답 여부를 평가하는 P(True)와 질문만 보고 정답을 낼 가능성을 추정하는 P(IK)를 어떻게 구분해 검증했는지 살펴봅니다."
date: "2022-07-11"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/language-models-mostly-know-what-they-know"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T00:01:14+09:00"
sources:
  - id: "article-craft-import-3362"
    resource: "https://www.anthropic.com/research/language-models-mostly-know-what-they-know"
    title: "Language models (mostly) know what they know"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-know/cover.jpg"
redirect_from:
  - "/2026/12/14/anthropic-research-language-models-mostly-know-what-they-know/"
---

2013년에 설립된 로데오 명예의 전당은 미국 어느 주에 있을까요?

[앤스로픽 연구진의 실험](https://arxiv.org/pdf/2207.05221#page=18)에서 파라미터 520억 개짜리 모델은 이 질문에 스스로 정답을 낼 가능성을 18%로 추정했습니다. 질문 앞에 아이다호 로데오 명예의 전당을 소개하는 위키백과 글을 붙였더니 [그 값이 78%로 뛰었습니다](https://arxiv.org/pdf/2207.05221#page=19). 모델을 다시 훈련하지 않고 읽을 자료만 추가했습니다.

여기서 78%는 이 질문을 여러 번 풀려서 얻은 정답률이 아닙니다. 아직 답을 쓰기 전에 모델이 예상한 값입니다. 그럼 이 예상이 얼마나 정확한지는 어떻게 알 수 있을까요?

## 답을 먼저 보여 줄지부터 정해야 한다

[Language Models (Mostly) Know What They Know](https://www.anthropic.com/research/language-models-mostly-know-what-they-know)는 모델이 자기 답변을 평가하는 문제를 두 가지로 나눕니다.

| 평가 | 모델이 보는 내용 | 로데오 문제에서 묻는 것 |
| --- | --- | --- |
| P(True) | 질문과 답안 | ‘아이다호’라는 답이 맞을까? |
| P(IK) | 질문과 주어진 자료 | 지금 답을 쓰면 맞힐 수 있을까? |

직접 퀴즈를 풀 때도 주 이름이 바로 떠오르지 않다가 누가 답을 말해 주면 맞는지 판단할 수 있는 경우가 있습니다. 반대로 평소 잘 풀던 문제에서도 방금 적은 답에는 실수가 있을 수 있습니다.

[그림 11](https://arxiv.org/pdf/2207.05221#page=13)에서는 이미 쓴 답을 채점할 때 같은 문제에 대한 다른 답안까지 보여 주는 방법을 시험했습니다. 그림 위쪽의 두 과제에서 평가 예시 20개와 비교 답안을 함께 제공한 조건이 세 방법 중 가장 낮은 Brier 점수를 기록했습니다. 이 점수는 예측한 확률과 실제 결과 사이의 오차를 재므로 낮을수록 좋습니다.

## 같은 질문에 30번 답하게 한 이유

답을 쓰기 전에 정답을 낼 가능성을 예측하려면 학습할 때 기준이 필요합니다. [논문 5절](https://arxiv.org/pdf/2207.05221#page=14)에서 연구진은 질문마다 샘플링 온도를 1로 두고 답을 30개씩 생성했습니다. 논문 예시처럼 20개가 맞고 10개가 틀렸다면 이 조건에서 관찰한 정답 비율은 약 67%입니다.

연구진은 같은 질문에 ‘안다’는 레이블을 20번, ‘모른다’는 레이블을 10번 붙였습니다. 과반수가 맞혔다는 이유로 전부 ‘안다’로 처리하면 30번 모두 맞힌 문제와 구분할 수 없기 때문입니다. 언어 모델에 확률을 예측하는 출력부인 **value head**를 추가하고, 질문의 마지막 토큰 위치에서 이 레이블을 예측하도록 학습했습니다. 이때 추정하는 값이 P(IK)입니다.

## 상식 퀴즈로 배운 감각이 수학에도 통할까

[표 1](https://arxiv.org/pdf/2207.05221#page=18)에서 연구진은 520억 파라미터 모델의 P(IK) 학습에 쓰는 문제를 바꿔 봤습니다. 한쪽에는 상식 퀴즈인 TriviaQA만, 다른 쪽에는 산술 문제와 문맥에 맞는 단어 예측, 파이썬 함수 작성까지 넣었습니다. 두 조건 모두 수학 문장제인 GSM8K는 이 학습에서 제외하고 평가에 썼습니다.

| P(IK) 학습 데이터 | GSM8K AUROC | GSM8K Brier 점수 |
| --- | ---: | ---: |
| TriviaQA | 0.624 | 0.200 |
| 네 과제 혼합 | 0.752 | 0.121 |

AUROC를 계산할 때는 30번 중 절반을 **넘게** 맞힌 질문과 나머지를 두 그룹으로 나눴습니다. 각 그룹에서 한 문제씩 뽑았을 때, 더 자주 맞힌 그룹의 문제에 더 높은 P(IK)를 주는지 보는 지표입니다. 같은 점수는 반만 인정합니다. 0.752를 수학 문제의 정답률 75.2%로 읽으면 전혀 다른 이야기가 됩니다.

두 지표 모두 네 과제를 섞었을 때 좋아졌지만 [그림 15](https://arxiv.org/pdf/2207.05221#page=16)를 보면 흥미로운 차이가 있습니다. 상식 퀴즈만 쓴 모델은 대체로 자신을 과소평가했고, 네 과제를 섞은 쪽은 오히려 과대평가하는 경향이 생겼습니다. 저자들은 GSM8K에 모델이 자주 틀리면서 자신감도 낮은 문제가 많아 이런 사례가 Brier 점수를 크게 좌우한다고 [각주 6](https://arxiv.org/pdf/2207.05221#page=15)에서 덧붙였습니다.

## 78%라는 숫자를 어디에 쓸까

로데오 문제에서 자료를 붙인 뒤 추정치가 오른 건 모델이 주어진 문맥을 반영했다는 단서입니다. 이 값을 믿고 답을 자동으로 보내려면 비슷한 확률을 받은 다른 문제도 모아 봐야 합니다. 예컨대 80% 안팎으로 예상한 문제를 100개 모았을 때 실제로 80개 정도를 맞히는지 확인하는 겁니다. 이런 일치 정도를 확률 보정(calibration) 관점에서 평가합니다.

검토할 시간이 부족해서 틀릴 만한 답부터 골라 읽고 싶다면 순서를 잘 매기는지가 중요합니다. 어느 점수부터 검토를 생략할지 정하려면 그 구간의 실제 정답률까지 알아야 합니다. 같은 모델의 같은 점수를 보더라도 두 결정에 필요한 검증은 다릅니다.

[Anthropic Research 원문](https://www.anthropic.com/research/language-models-mostly-know-what-they-know)
