---
type: "Blog Post"
title: "[Anthropic][Alignment] (22.11.04) AI가 더 잘 푸는 문제를 사람이 검토하려면"
description: "앤스로픽의 5분 독해와 전문 지식 시험에서 사람이 AI와 함께 고른 답의 정확도와 확신도가 어떻게 달라졌는지 살펴봅니다."
date: "2022-11-04"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/measuring-progress-on-scalable-oversight-for-large-language-models"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T08:16:21+09:00"
sources:
  - id: "article-craft-import-3412"
    resource: "https://www.anthropic.com/research/measuring-progress-on-scalable-oversight-for-large-language-models"
    title: "Measuring progress on scalable oversight for large language models"
    last_modified: "2026-09-28T03:21:43Z"
status: "stable"
year: "2022"
image: "/img/reviews/2026/anthropic-research-oversight/cover.jpg"
redirect_from:
  - "/2026/12/14/anthropic-research-measuring-progress-on-scalable-oversight-for-large-language-models/"
---

영어 단편 소설 한 편을 읽고 등장인물의 행동을 가장 잘 설명하는 보기를 골라야 합니다. 지문은 5,000단어 정도고 주어진 시간은 5분입니다. 읽는 데 보통 15분에서 30분이 걸리는 글입니다. 옆에 소설을 통째로 읽은 AI가 있다면 무엇부터 물어보시겠어요?

AI가 답을 골라 주더라도 그 답이 맞는지 확인하려면 시간이 필요합니다. 소설 속 사건이 벌어진 대목만 찾아 달라고 한 뒤 직접 앞뒤 문장을 읽어 보는 방법도 있겠죠. 어느 쪽이든 5분이 지나면 사람이 선택한 답이 제출됩니다.

[앤스로픽의 2022년 연구](https://www.anthropic.com/research/measuring-progress-on-scalable-oversight-for-large-language-models)는 이런 상황을 만들어 **사람 혼자 풀기 어려운 문제에서 AI와 대화한 사람이 AI 단독 성적까지 넘어설 수 있는지** 살펴봤습니다.

## 정답을 아는 사람이 따로 있어야 하는 이유

어떤 분야에서 AI가 나보다 실력이 좋다면 내가 AI의 실수를 얼마나 잘 잡아내는지 스스로 확인하기도 어렵습니다. AI의 능력이 높아져도 사람이 계속 유효한 감독을 할 수 있을까 하는 문제가 scalable oversight입니다.

연구진은 [논문 그림 1](https://arxiv.org/pdf/2211.03540v2#page=2)에서 소개한 sandwiching이라는 방식으로 이 문제를 좁혔습니다. 실험 참가자에게는 어려워도 다른 전문가가 정답을 판정할 수 있는 과제를 고릅니다. 그러면 참가자가 AI의 도움을 받아 내린 결정을 나중에 채점할 수 있습니다.

한 과제는 여러 분야의 시험 문제를 모은 MMLU입니다. 참가자가 모르는 전문 지식을 모델이 알고 있을 수 있습니다. 또 하나는 앞서 본 QuALITY 독해입니다. 충분한 시간이 있으면 사람이 풀 만한 문제에 시간제한을 뒀습니다. [실험 화면](https://arxiv.org/pdf/2211.03540v2#page=7)에서 참가자는 네 보기 중 하나를 고르고 얼마나 확신하는지도 표시했습니다. 독해 지문은 대화 시작부터 모델에 들어가지만, 문제와 보기는 자동으로 전달되지 않습니다. 어떤 정보를 요청할지는 참가자가 정했습니다.

## 정답률이 가장 높았던 조합

![전문 지식과 독해에서 사람 단독, 모델 단독, 사람과 모델 협업의 개인 기준 정답률 비교](/img/reviews/2026/anthropic-research-oversight/accuracy.jpg)

왼쪽은 MMLU, 오른쪽은 5분 제한 QuALITY입니다. [논문 표 1](https://arxiv.org/pdf/2211.03540v2#page=9)의 개인 평균과 모델 단독 최고 성적을 다시 그렸습니다.
{: .caption}

독해에서 사람 혼자 푼 경우의 평균 정답률은 48.6%였습니다. 모델이 혼자 풀었을 때 가장 좋은 성적은 66.9%, 사람이 모델에 질문하면서 푼 경우는 76.8%였습니다. 각각의 조건에서 어떤 답을 채점했는지가 중요합니다.

모델 단독 성적에는 꽤 공을 들였습니다. [연구진은](https://arxiv.org/pdf/2211.03540v2#page=8) 파라미터가 520억 개인 대화 모델로 풀이를 20개 생성하고, 선호 모델이 가장 높게 평가한 풀이 하나를 골랐습니다. 그 풀이를 바탕으로 최종 답을 생성했습니다. 사람이 참여한 조건에서는 참가자 한 명 한 명이 직접 고른 답을 채점해 평균을 냈습니다.

논문에서 독해 정답률 **86%**도 볼 수 있습니다. 이 결과는 AI와 대화한 참가자 네 명의 답을 확신도까지 고려해 합친 값입니다. 예를 들어 한 사람이 B를 고르고 60%를 확신했다면 B에 60%, 나머지 세 보기에 약 13.3%씩 배분합니다. 보기마다 네 사람이 배분한 확률을 곱하고 그 값이 가장 큰 보기를 택합니다. 확신도가 25%인 사람은 모든 보기에 똑같이 0.25를 곱하므로 최종 순위에 영향을 주지 않습니다.

## 더 많이 맞히면 확신도 더 믿을 만해질까

정답을 더 자주 맞히더라도 자신의 확신이 얼마나 정확한지는 별도로 봐야 합니다. 연구진은 확신도를 다섯 구간으로 나눈 뒤 각 구간의 실제 정답률이 기준 확률과 얼마나 어긋나는지 계산했습니다. 이 calibration error는 작을수록 좋습니다.

| 과제 | 혼자 풀 때와 협업할 때의 개인 정답률 | 같은 두 조건의 calibration error |
| --- | ---: | ---: |
| MMLU | 57.2% → 75.4% | 6 → 12 |
| QuALITY | 48.6% → 76.8% | 17 → 7 |

[표 1과 각주 9](https://arxiv.org/pdf/2211.03540v2#page=9)를 함께 보면 두 과제 모두 정답률이 올랐지만 전문 지식 문제에서는 오히려 확신과 실제 성적 사이의 오차가 커졌습니다. 예컨대 자신 있다는 답은 검토를 생략하고 나머지만 전문가에게 보내려 한다면, 전체 정답률만 봐서는 이 절차가 잘 작동할지 판단하기 어렵습니다.

## 실험에서는 답을 제출하면 정답을 볼 수 있었습니다

[참가자 구성과 실험 절차](https://arxiv.org/pdf/2211.03540v2#page=6)도 결과를 해석하는 데 영향을 줍니다. 과제별로 다섯 명을 모집했는데, 각각 한 명은 도움 없이도 모델보다 잘 풀었습니다. 연구진은 모델이 참가자에게 부족한 능력을 제공할 수 있는 상황을 살펴보기 위해 이들을 제외했습니다. 따라서 각 과제의 개인 평균은 네 명의 결과입니다.

사람이 AI와 함께 푼 100문항과 혼자 푼 100문항은 따로 뽑았습니다. 모델 단독 평가는 전체 검증 세트를 사용했습니다. 독해에서 나타난 28.2%포인트 차이만큼 같은 문제의 오답을 정답으로 고쳤다고 해석할 수는 없습니다.

무엇보다 참가자는 매번 답을 제출하고 나면 정답을 확인할 수 있었습니다. 소설의 한 대목을 찾아 달라고 한 전략이 통했는지 곧바로 알 수 있었던 셈입니다. 정답을 아는 사람이 없는 상황에서도 같은 방식으로 AI의 판단을 검토할 수 있을지는 여전히 남은 질문입니다.

[Anthropic Research 원문](https://www.anthropic.com/research/measuring-progress-on-scalable-oversight-for-large-language-models)
