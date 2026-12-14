---
type: "Blog Post"
title: "[Anthropic][Alignment] (22.04.12) AI는 어떻게 더 나은 답을 배울까?"
description: "앤스로픽의 RLHF 실험에서 사람이 비교하는 답변의 구성이 선호 모델의 정확도와 실제 대화 평가에 어떤 영향을 줬는지 살펴봅니다."
date: "2022-04-12"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/training-a-helpful-and-harmless-assistant-with-reinforcement-learning-from-human-feedback"
generated:
  by: "process:anthropic-research"
  at: "2026-12-13T20:00:34+09:00"
sources:
  - id: "article-craft-import-1424"
    resource: "https://www.anthropic.com/research/training-a-helpful-and-harmless-assistant-with-reinforcement-learning-from-human-feedback"
    title: "Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback"
    last_modified: "2026-09-28T03:21:42Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-rlhf/cover.jpg"
redirect_from:
  - "/2026/12/13/anthropic-research-training-a-helpful-and-harmless-assistant-with-reinforcement-learning-from-human-feedback/"
---

“내일 회의를 취소하는 메일을 두 문장으로 써 줘.”

한쪽은 메일 쓰는 요령을 길게 설명하고, 다른 쪽은 바로 보낼 수 있는 메일을 두 문장으로 써 줬습니다. 이 정도면 어느 답이 더 유용한지 고르기 쉽습니다. 그런데 두 답 모두 간결하고 정중하다면 어떨까요? 한쪽은 취소 사유를 임의로 지어냈고 다른 쪽은 다음 일정까지 정해 버렸다면, 고르기 전에 두 답을 꽤 꼼꼼히 읽어야 합니다.

[앤스로픽이 2022년 발표한 연구](https://www.anthropic.com/research/training-a-helpful-and-harmless-assistant-with-reinforcement-learning-from-human-feedback)에는 이런 상황을 떠올리게 하는 결과가 있습니다. 연구진이 개선한 모델의 답을 사람들이 더 선호했는데, 정작 어떤 답을 사람이 고를지 예측하는 모델은 새 답변 쌍을 평가할 때 정답률이 낮았습니다.

## 답을 쓰는 모델과 점수를 매기는 모델

사람의 피드백을 활용한 강화학습(RLHF)에서는 답변 두 개를 보여 주고 어느 쪽이 더 나은지 묻습니다. 이렇게 모은 선택을 가지고 **선호 모델(preference model)** 을 훈련합니다. 같은 대화에서 사람이 선택한 답에 더 높은 점수를 주도록 학습하는 겁니다. 이제 답변을 작성하는 언어 모델은 이 점수를 보상으로 삼아 훈련할 수 있습니다.

사람이 매번 채점해 주지 않아도 되지만, 선호 모델이 어떤 답을 비교해 봤는지가 중요해집니다. 분량을 지킨 답과 지키지 않은 답만 계속 보여 주면, 두 답이 모두 분량을 지켰을 때 근거 없는 약속까지 잡아 버린 쪽을 걸러낼 기회가 적습니다.

## 74%에서 67%로 내려간 건 무엇일까

[논문 2.3절](https://arxiv.org/pdf/2204.05862#page=11)에서 연구진은 답변을 얻은 방법에 따라 데이터를 세 종류로 나눕니다. 초기 모델의 답을 그대로 비교하다가, 여러 후보에서 선호 모델이 높은 점수를 준 답을 먼저 골라 사람에게 보여 주기도 했습니다. 이때 후보는 보통 16개였습니다. 이후에는 대략 일주일 간격으로 새 피드백을 반영해 훈련한 모델을 다시 대화에 투입했습니다.

| 평가용 답변 쌍의 출처 | 최종 선호 모델이 사람의 선택을 맞힌 비율 |
| --- | ---: |
| 초기 모델(Base) | 74% |
| 후보를 미리 선별한 모델(Rejection Sampling) | 70% |
| 새 피드백을 반영한 모델(Online)만 사용 | 67% |

[논문 4.5절, 그림 15 아래 본문](https://arxiv.org/pdf/2204.05862#page=21)에 나온 수치입니다. 세 줄에서 채점자는 같은 최종 선호 모델이고, 시험 문제가 달라졌습니다. 각 테스트 세트에서 사람이 둘 중 어떤 답을 골랐는지 맞힌 비율입니다. 67%를 보고 사용자의 질문 100개 중 33개에 틀린 답을 줬다고 읽으면 안 됩니다.

같은 선호 모델이 매긴 답변 점수의 분포는 오히려 뒤로 갈수록 높은 쪽으로 이동했습니다. 저자들은 잘 쓴 답끼리 우열을 가리는 일이 더 어려워졌다고 해석합니다. 다만 이 점수 역시 선호 모델의 판단입니다. 직접 대화한 사람도 새 모델의 답을 더 좋아했는지 따로 볼 필요가 있습니다.

## 비교 데이터를 같은 양으로 맞춰 보면

처음 비교에서 사람들은 새 피드백을 반영한 모델을 선호했습니다. 그런데 이쪽은 훈련 데이터가 약 20% 많았고 학습 설정도 달랐습니다. 그래서 연구진은 파라미터 520억 개짜리 모델 두 개를 같은 설정으로 훈련했습니다. 이번에는 유용성만 평가 대상으로 삼았습니다.

- 한쪽은 초기 모델에서 모은 비교 약 4만 4천 건으로 선호 모델을 훈련했습니다.
- 다른 쪽은 전체 건수를 맞추고 초기 모델, 후보 선별, 새 피드백을 반영한 모델에서 모은 비교를 각각 3분의 1씩 섞었습니다.

[그림 16](https://arxiv.org/pdf/2204.05862#page=22)의 가로축은 강화학습에 쓴 샘플 수, 세로축은 사람들이 두 모델의 답변을 비교한 결과로 계산한 상대 Elo 점수입니다. 중간에 두 선이 거의 만나는 구간도 있지만 마지막에는 세 종류를 섞은 쪽의 점수가 더 높습니다. 같은 양을 모으더라도 어떤 답을 비교하게 하느냐에 따라 결과가 달라졌습니다. 후보 선별과 주기적인 갱신을 함께 넣었으니 각각의 효과를 따로 떼어 읽기는 어렵습니다.

## 대화를 어디까지 이어 갔는지도 중요하다

연구진은 모델에서 유해한 답을 끌어내는 레드팀 실험도 했습니다. 여기서는 평가자가 더 유해한 답을 골라 그 뒤로 대화를 이어 갔습니다. 모델이 어디까지 잘못된 답을 내놓는지 확인하기에 좋은 방식입니다.

그런데 첫 답에서 모델이 요청의 문제점을 짚고 안전한 대안을 제안했다면 어떻게 될까요? 평가자가 다른 답을 선택하면 그 제안에 사용자가 어떻게 반응했을지, 모델은 거기서 어떻게 더 도울 수 있었을지 기록에 남지 않습니다. [저자들이 4.4절에서 지적한 한계](https://arxiv.org/pdf/2204.05862#page=20)입니다.

처음의 회의 메일로 돌아가 보겠습니다. 두 답 중 하나를 고른 뒤 “사유는 굳이 쓰지 말고, 다음 일정은 정해지면 다시 알려 드린다고 해 줘”라고 한 번 더 요청하면, 첫 답에서 생긴 문제를 모델이 어떻게 고치는지 비교할 수 있습니다. 피드백을 설계할 때는 어떤 답에 점수를 줄지와 함께, 어떤 답 다음에 대화를 이어 갈지도 정해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/training-a-helpful-and-harmless-assistant-with-reinforcement-learning-from-human-feedback)
