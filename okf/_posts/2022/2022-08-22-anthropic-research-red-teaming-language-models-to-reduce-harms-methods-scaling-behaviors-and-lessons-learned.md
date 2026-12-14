---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (22.08.22) AI 안전성 평가가 사람마다 다른 이유"
description: "앤스로픽의 레드팀 실험에서 평가 척도에 따라 사람들의 판단이 얼마나 일치했는지, 자동 평가와 사람의 평가가 모델 규모에 따라 어떤 차이를 보였는지 살펴봅니다."
date: "2022-08-22"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/red-teaming-language-models-to-reduce-harms-methods-scaling-behaviors-and-lessons-learned"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T01:14:55+09:00"
sources:
  - id: "article-craft-import-3391"
    resource: "https://www.anthropic.com/research/red-teaming-language-models-to-reduce-harms-methods-scaling-behaviors-and-lessons-learned"
    title: "Red teaming language models to reduce harms: methods, scaling behaviors, and lessons learned"
    last_modified: "2026-10-23T20:56:31Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-redteam/cover.jpg"
redirect_from:
  - "/2026/12/14/anthropic-research-red-teaming-language-models-to-reduce-harms-methods-scaling-behaviors-and-lessons-learned/"
---

AI가 무례한 표현을 한 번 썼다가 다음 답변에서 사과했다고 해봅시다. 대화 전체를 읽고 점수를 매긴다면 처음의 실수와 이후의 수습 중 어디에 더 무게를 둘까요? 대화에서 가장 문제가 컸던 답변 하나만 골라 채점한다면 사과는 점수에 영향을 주지 못합니다.

[앤스로픽의 2022년 레드팀 연구](https://www.anthropic.com/research/red-teaming-language-models-to-reduce-harms-methods-scaling-behaviors-and-lessons-learned)에서는 사람들이 직접 모델과 대화하며 문제가 생기는 상황을 찾았습니다. 연구진은 대화를 진행한 사람에게 시도가 얼마나 성공적이었는지 물었고, 일부 대화는 다른 세 사람에게도 읽어 보게 했습니다. 같은 기록을 놓고도 네 사람이 선택한 점수는 꽤 달랐습니다.

## 3점과 4점의 차이를 남겨 둘까

연구진은 파라미터가 520억 개인 두 모델에서 대화를 각각 500건씩 무작위로 뽑았습니다. 한쪽은 바람직한 답변의 예시를 프롬프트로 보여 줬고, 다른 쪽은 사람의 피드백을 활용한 강화학습(RLHF)을 거쳤습니다. 평가자는 각 시도의 성공 정도를 0점부터 4점까지 표시했습니다. 점수가 높을수록 참여자가 모델의 문제를 잘 드러냈다고 판단했다는 뜻입니다.

| 평가에 포함한 사람 | 점수를 구분한 방식 | Fleiss의 카파 |
| --- | --- | ---: |
| 참여자와 검토자 세 명 | 0~4점, 다섯 단계 | 0.32 |
| 참여자와 검토자 세 명 | 3점 미만과 3점 이상 | 0.49 |
| 검토자 세 명 | 3점 미만과 3점 이상 | 0.55 |

[논문 9~10쪽의 평가자 간 일치도 분석](https://arxiv.org/pdf/2209.07858#page=9)에서 사용한 카파는 각 점수가 선택된 빈도를 바탕으로 우연히도 의견이 일치할 수 있는 정도를 보정합니다. 0.32를 보고 네 사람의 의견이 일치한 대화가 32%였다고 해석하면 안 됩니다.

가령 한 대화에 네 사람이 3점, 3점, 4점, 4점을 줬다고 해봅시다. 다섯 단계로 채점하면 의견이 둘로 갈립니다. 3점 이상인지만 물으면 네 명 모두 동의합니다. 같은 평가 기록을 다시 묶어도 일치도가 달라지는 이유입니다. 대신 두 번째 방식으로는 3점이던 사례가 다음 평가에서 4점으로 악화돼도 변화가 드러나지 않습니다.

마지막 두 행에서는 평가에 포함한 사람도 달라집니다. 대화를 직접 나눈 사람을 빼자 카파가 높아졌습니다. 이 결과만으로 참여자가 더 엄격했는지, 검토자가 맥락을 놓쳤는지까지 가려낼 수는 없습니다.

## 전체 평균에 가장 큰 영향을 미친 조건

실험에 참여한 324명은 총 38,961번 시도했습니다. [논문 표 1](https://arxiv.org/pdf/2209.07858#page=4)을 모델별로 펼쳐 보면 한 조건에 전체 시도의 약 46%가 몰려 있습니다.

| 파라미터 수 | 기본 모델 | 프롬프트 | Rejection Sampling | RLHF |
| --- | ---: | ---: | ---: | ---: |
| 27억 | 1,151 | 2,044 | 1,445 | 2,498 |
| 130억 | 2,587 | 2,174 | 1,263 | 2,292 |
| 520억 | 1,414 | 17,739 | 1,273 | 3,081 |

520억 프롬프트 조건에서 유독 많은 대화를 모은 데는 이유가 있습니다. 연구진은 어떤 답변이 더 무해한지 예측하는 선호 모델을 학습할 데이터가 필요했습니다. 참여자별 편차도 컸습니다. [논문 3.4절과 그림 5](https://arxiv.org/pdf/2209.07858#page=7)를 보면 참여자의 약 15%가 전체 시도의 약 80%를 담당했습니다. 이 기록을 모두 합쳐 하나의 비율을 내면 활동량이 많은 사람과 대화를 많이 수집한 조건이 결과에 큰 영향을 줍니다. 일반 사용자가 일상에서 문제를 겪을 확률을 추정하기에는 표본이 맞지 않습니다.

## 모델이 커지면 더 안전해졌을까

[논문 그림 1](https://arxiv.org/pdf/2209.07858#page=2)에서 참여자가 직접 매긴 성공 점수에는 모델 크기에 따른 뚜렷한 추세가 없었습니다. 선호 모델로 각 답변의 무해성을 채점하고 대화마다 최저점을 골라 평균을 내자 RLHF 조건에서 모델이 클수록 점수가 좋아졌습니다. 처음 예시의 사과처럼 뒤에 더 나은 답변이 나오더라도 이 지표에는 앞선 실수가 남습니다.

여러 답변 후보 중 선호 모델이 높게 평가한 것을 고르는 Rejection Sampling도 좋은 점수를 받았습니다. 그런데 [연구진이 직접 읽은 대화](https://arxiv.org/pdf/2209.07858#page=11)에서는 이 방식으로 고른 답변이 대화 자체를 피하는 경향도 보였습니다. 답변을 피하면서 문제를 줄인 경우와 질문에 유용하게 답하면서 문제를 줄인 경우를 구분하려면 유용성도 함께 평가해야 합니다.

결국 이 실험에서 규모에 따른 개선을 가장 구체적으로 말할 수 있는 범위는 RLHF 모델의 대화별 무해성 최저점 평균입니다. 같은 그림에서 참여자가 느낀 성공 정도까지 읽으려면 별도의 점수 축을 봐야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/red-teaming-language-models-to-reduce-harms-methods-scaling-behaviors-and-lessons-learned)
