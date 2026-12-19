---
type: "Blog Post"
title: "[Anthropic][Science] (26.04.29) 실제 생명과학 자료에서 정답을 검증하는 벤치마크"
description: "BioMysteryBench가 복잡한 자료에서 객관적으로 확인할 수 있는 질문을 만들고 평가하는 방식을 살펴봅니다."
date: "2026-04-29"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-17e97146-9326-41c2-aa0f-0337cc365727"
    resource: "https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench"
    title: "Evaluating Claude’s bioinformatics research capabilities with BioMysteryBench"
    last_modified: "2026-10-09T01:23:04Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-mystery/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-evaluating-claude-for-bioinformatics-with-biomysterybench/"
---

두 AI 모델에 같은 문제 두 개를 다섯 번씩 풀어 달라고 했다고 가정해 보죠. 첫 번째 모델은 한 문제를 매번 맞히고 다른 문제는 매번 틀렸습니다. 두 번째 모델은 각각 세 번과 두 번 맞혔습니다. 둘 다 정답률은 50%입니다. 그런데 내일 첫 번째 문제를 다시 맡겨야 한다면 두 모델의 기록이 꽤 다르게 보입니다.

앤스로픽이 2026년 4월 29일 공개한 **BioMysteryBench** 결과에는 이렇게 같은 문항을 다섯 번씩 풀어 본 기록이 있습니다. 실제 생명과학 자료에서 답을 확인할 수 있는 99문항을 모아, 모델이 몇 번 맞혔는지 문항별로 셌습니다. 이 기록을 따라가면 “맞혔다”는 말이 가리키는 세 가지 수치를 구별할 수 있습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench))

## 답을 아는 것과 문제를 풀 수 있는 것

새로운 가설이 맞는지는 연구자들 사이에서도 의견이 갈릴 수 있습니다. 이런 질문으로 모델을 평가하려면 채점자부터 답을 정해야 합니다. BioMysteryBench는 출제자가 별도로 확인해 둔 사실을 정답으로 삼았습니다. 출제자가 답을 알고 있어도, 다른 사람이 주어진 자료만 보고 그 답을 찾아내기란 어려울 수 있습니다. (출처: [검증할 수 있는 문항을 고른 기준](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#benchmarking-models-on-verifiable-biological-tasks-with-biomysterybench))

연구진은 문항마다 최대 다섯 명의 분야 전문가에게 처음부터 풀어 보도록 했습니다. 한 명이라도 맞힌 문항은 76개였습니다. 아무도 맞히지 못한 문항 중 질문 자체에 문제가 있는 네 개를 검토 후 제외하자 23개가 남았습니다. 이 23개를 원문에서는 *human-difficult*라고 부릅니다. 이때의 기준은 평가에 참여한 전문가들의 기록입니다. 다른 전문가가 풀 가능성도, 주어진 자료에 답을 찾을 단서가 부족할 가능성도 남아 있습니다. (출처: [전문가 평가와 문항 검토](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#human-baselining))

## 정답률 23.5%의 분모는 115번의 시도

![전문가가 맞힌 76문항과 맞히지 못한 23문항에서 Claude 다섯 모델의 평균 정답률](/img/reviews/2026/anthropic-research-mystery/scores.png)

왼쪽은 전문가가 한 명 이상 맞힌 문항, 오른쪽은 아무도 맞히지 못한 문항입니다. 주황색 오차 막대는 원문 그래프의 눈금을 읽어 다시 그렸습니다. (출처: [두 문항 집단의 평균 정답률과 부트스트랩 오차 막대](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#human-baselining))
{: .caption}

세 번째 줄의 Opus 4.6을 보죠. 왼쪽 평균 정답률은 77.4%, 오른쪽은 23.5%입니다. 오른쪽에서는 23문항을 다섯 번씩 풀었으니 총 115번 답했습니다. 그중 정답은 27번입니다. 같은 문제를 다섯 번 맞히면 이 계산에 정답 다섯 번이 들어갑니다. 원문은 각 문항 안에서 시도 결과를 다시 뽑는 부트스트랩으로 오차 막대를 구했습니다. (출처: [시도 횟수와 평균 정답률](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#human-baselining) · [문항별 정답 횟수](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#claudes-take-on-ai-for-science))

## 한 번이라도 정답을 낸 문항은 몇 개일까

원문 후반에는 앤스로픽이 Claude Mythos Preview에 맡긴 추가 분석이 나옵니다. 여기서는 같은 문항에서 나온 정답을 한데 모읍니다. 아래 표의 열은 Opus 4.6이 다섯 번 중 몇 번 맞혔는지, 각 칸은 그 횟수에 해당하는 문항 수를 나타냅니다. (출처: [Mythos Preview의 추가 분석](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#claudes-take-on-ai-for-science))

![Opus 4.6이 다섯 번 모두 틀린 문항은 두 집단에서 각각 11개와 14개, 모두 맞힌 문항은 52개와 3개](/img/reviews/2026/anthropic-research-mystery/dist.png)

원문 그림에서 Opus 4.6의 두 막대를 표로 옮겼습니다. 청록색 두 열은 다섯 번 중 네 번 이상 정답을 낸 문항입니다. (출처: [문항별 정답 횟수 분포](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#claudes-take-on-ai-for-science))
{: .caption}

아래 행을 보면 23문항 중 14개는 다섯 번을 풀어도 답을 못 맞혔습니다. 나머지 **9문항**은 한 번 이상 맞혔습니다. 이 중 세 문항은 한 번씩만, 다른 세 문항은 다섯 번 모두 맞혔습니다. 두 번, 세 번, 네 번 맞힌 문항도 하나씩 있습니다. 횟수를 더하면 앞에서 본 정답 수인 27번이 나옵니다. (출처: [전문가 패널이 풀지 못한 문항의 분포](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#claudes-take-on-ai-for-science))

## 44%는 어떤 질문에 대한 답인가

한 번이라도 맞힌 아홉 문항만 남겨 보죠. 그중 네 번 맞힌 문항이 하나, 다섯 번 맞힌 문항이 세 개입니다. 자주 맞힌 문항의 비율은 9개 중 4개, 약 44%입니다. 전문가가 한 명 이상 맞힌 쪽에서는 같은 기준으로 65개 중 56개, 약 86%입니다. (출처: [반복 성공 비율 비교](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#claudes-take-on-ai-for-science))

| Opus 4.6에 대해 묻는 질문 | 전문가가 맞힌 76문항 | 전문가가 못 맞힌 23문항 |
| --- | --- | --- |
| 전체 시도 중 정답은 몇 번인가? | 294 / 380회 | 27 / 115회 |
| 한 번이라도 맞힌 문항은 몇 개인가? | 65 / 76개 | 9 / 23개 |
| 그중 네 번 이상 맞힌 문항은 몇 개인가? | 56 / 65개 | 4 / 9개 |

첫 사례에서 두 모델 모두 열 번 중 다섯 번 정답을 냈습니다. 하지만 다섯 번 내내 정답을 낸 문항이 있는 쪽은 첫 번째 모델뿐이었습니다. 한 번에 답을 받아야 하는지, 후보를 여러 개 받아 따로 확인할 수 있는지에 따라 눈여겨볼 숫자가 달라집니다. 다섯 번의 시도만으로 다음번 성공을 보장할 수는 없습니다. 또 정답을 미리 확인한 문항을 채점해 얻은 수치라서 아직 답을 모르는 연구 문제의 성공률로 옮겨 쓰기도 어렵습니다. (출처: [벤치마크 설계](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#benchmarking-models-on-verifiable-biological-tasks-with-biomysterybench) · [반복 시도 기록](https://www.anthropic.com/research/Evaluating-Claude-For-Bioinformatics-With-BioMysteryBench#claudes-take-on-ai-for-science))
