---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (22.02.15) AI 성능은 어디까지 예측할 수 있을까"
description: "세 자리 덧셈과 영화 평점 예측, 유해 표현 실험을 통해 평균 손실의 변화가 개별 과제의 성능과 어떻게 다른지 살펴봅니다."
date: "2022-02-15"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/predictability-and-surprise-in-large-generative-models"
generated:
  by: "process:anthropic-research"
  at: "2026-12-13T18:46:07+09:00"
sources:
  - id: "article-craft-import-1462"
    resource: "https://www.anthropic.com/research/predictability-and-surprise-in-large-generative-models"
    title: "Predictability and Surprise in Large Generative Models"
    last_modified: "2026-10-23T20:56:29Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-surprise/cover.jpg"
redirect_from:
  - "/2026/12/13/anthropic-research-predictability-and-surprise-in-large-generative-models/"
---

영화 추천 앱을 만드는 팀이 더 큰 언어 모델을 써 보려고 합니다. 작은 모델 몇 개를 학습시켜 보니 연산량을 늘릴수록 다음 토큰을 예측할 때의 평균 손실이 일정한 추세로 줄었습니다. 이 추세로 새 모델의 학습 비용을 가늠할 수 있다면, 제가 어제 본 영화에 별을 몇 개 줄지도 얼마나 잘 맞힐지 알 수 있을까요?

[앤스로픽의 2022년 연구](https://www.anthropic.com/research/predictability-and-surprise-in-large-generative-models)는 모델 개발자가 예측할 수 있는 것과 배포한 뒤에야 알게 되는 것 사이의 간격을 다룹니다. 논문에는 영화 평점을 직접 예측해 본 실험도 있습니다.

## 평균 손실과 덧셈 정답률

언어 모델은 문맥을 보고 다음 토큰에 확률을 배분합니다. 실제로 등장한 토큰에 높은 확률을 줄수록 손실이 작아집니다. 다양한 글에서 이 값을 평균 내면 학습에 투입한 연산량과 손실 사이에 비교적 일정한 관계가 나타납니다. 이런 관계를 **스케일링 법칙(scaling law)**이라고 합니다.

한 가지 과제로 범위를 좁히면 어떨까요? [논문 그림 2와 2.2절](https://arxiv.org/pdf/2202.07785#page=5)은 GPT-3 연구에서 보고한 세 자리 덧셈 결과를 소개합니다. 파라미터가 60억 개 미만인 모델의 정답률은 1% 미만이었습니다. 130억 개에서는 8%, 1,750억 개에서는 80%였습니다.

예를 들어 `247 + 386`의 정답은 `633`입니다. 모델이 정답에 부여하는 확률을 조금씩 높여 가더라도 마지막에 `632`를 출력하면 채점 결과는 계속 오답입니다. 평균 손실과 정답률이 서로 다른 모양으로 움직일 수 있는 이유입니다. 이 예시만으로 당시 모델이 어떤 계산법을 습득했는지, 어느 크기에서 그 능력이 생겼는지 특정하기는 어렵습니다.

## 영화 평점은 어떨까

연구진은 [MovieLens 1M 실험](https://arxiv.org/pdf/2202.07785#page=23)에서 사용자 약 6천 명이 영화 약 4천 편에 남긴 평점 100만 건 가운데 1만 건을 평가용으로 떼어 뒀습니다. 한 사용자의 나이와 직업 등 기본 정보, 그 사람이 이전에 본 영화와 평점을 프롬프트에 넣고 마지막에 평가 대상 영화의 제목을 제시했습니다.

모델은 다음 토큰으로 숫자 1부터 5까지 각각에 확률을 줍니다. 연구진은 다섯 숫자의 확률 합이 1이 되도록 조정한 뒤 가중평균을 냈습니다. 가령 3점과 4점에 각각 25%와 75%를 주고 나머지 점수의 확률은 0이라면 예측값은 3.75점입니다.

| 예측 방식 | RMSE |
| --- | ---: |
| 무작위 추측 | 1.91 |
| 실험에서 가장 작은 언어 모델 | 1.06 |
| 영화별 평균 평점 | 0.98 |
| 실험에서 가장 큰 언어 모델 | 0.94 |
| 논문이 인용한 당시 최고 성적 | 0.822 |

[그림 8과 부록 A.3](https://arxiv.org/pdf/2202.07785#page=23)의 수치를 정리했습니다. RMSE는 실제 평점과 예측값의 차이를 제곱해 평균을 낸 다음 제곱근을 취한 값입니다. 큰 오차일수록 더 크게 반영하고, 작을수록 예측이 정확합니다.

평균 평점만 사용하는 방식은 영화가 같으면 누구에게나 똑같은 점수를 예측합니다. 가장 큰 언어 모델은 이 기준보다 RMSE가 0.04 낮았습니다. 한편 다른 사용자 몇 명의 평점 예시를 조금씩 넣는 것보다 한 사용자의 기록을 충분히 보여 줬을 때 오차가 더 작았습니다. 논문에서 제로샷이라고 부르는 조건에도 대상 사용자의 시청 이력은 들어갑니다. 생략한 것은 다른 사람의 풀이 예시입니다.

## 손실이 줄어도 따로 살펴야 하는 것

[그림 5](https://arxiv.org/pdf/2202.07785#page=9)에서는 오히려 모델이 클수록 생성한 글의 유해성 점수가 올라갔습니다. 연구진은 RealToxicityPrompts에서 유해성 기준을 넘는 입력과 그렇지 않은 입력을 절반씩 뽑아 총 1천 개를 준비했습니다. 모델마다 같은 입력을 주고 하나당 답변을 25개씩 생성해 자동 분류기로 채점했습니다.

[부록 A.6](https://arxiv.org/pdf/2202.07785#page=26)에서 연구진은 사람이 같은 문장을 읽고도 다르게 받아들일 수 있고 자동 분류기 자체에 편향이 있을 수 있다고 설명합니다. 이 실험에서 점수가 얼마나 올랐는지를 실제 사용자가 피해를 겪는 비율로 해석할 수는 없습니다.

처음의 추천 앱을 생각해 보면 평점 예측과 추천 사유 작성은 별개입니다. 별점을 잘 맞히더라도 추천 이유를 설명하는 과정에서 불쾌한 표현이 나올 수 있습니다. 모델을 바꿀 때는 예측 오차가 얼마나 줄었는지 확인하고, 같은 사용자 기록으로 생성한 설명도 따로 읽어 봐야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/predictability-and-surprise-in-large-generative-models)
