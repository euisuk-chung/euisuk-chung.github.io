---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (24.04.09) AI가 쓴 글, 사람만큼 설득력 있을까?"
description: "Anthropic의 설득력 실험에서 사람과 Claude 3 Opus가 쓴 글을 읽은 뒤 지지도가 얼마나, 또 얼마나 자주 올랐는지 공개 데이터로 비교한다."
date: "2024-04-09"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/measuring-model-persuasiveness"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T07:44:11+09:00"
sources:
  - id: "article-272dbfff-4148-4d32-a8c5-301bd045ed4e"
    resource: "https://www.anthropic.com/research/measuring-model-persuasiveness"
    title: "Measuring the persuasiveness of language models"
    last_modified: "2026-11-13T17:02:43.417Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-persuasion/cover.jpg"
---

사람이 쓴 글과 AI가 쓴 글 중 어느 쪽이 더 설득력 있을까? Anthropic이 공개한 데이터를 두 가지 방식으로 집계해 봤다. 지지도가 **평균적으로 얼마나 올랐는지** 보면 사람이 쓴 글이 앞선다. 그런데 지지도가 **조금이라도 오른 평가의 비율**은 Claude 3 Opus 쪽이 근소하게 높다. 같은 응답을 두고 왜 순서가 바뀌었을까? (출처: [Anthropic Research 원문](https://www.anthropic.com/research/measuring-model-persuasiveness) · [공개 평가 데이터](https://huggingface.co/datasets/Anthropic/persuasion/blob/b520c793895e7bea0090816551e9f395f9256082/persuasion_data.csv))

## 글을 읽기 전과 후에 같은 질문을 한다

연구진은 온라인 콘텐츠 관리, 우주 탐사의 윤리 기준처럼 아직 의견이 굳어지지 않았을 법한 주제 28개를 골랐다. 주제마다 찬성과 반대 입장을 하나씩 정하니 주장은 56개가 됐다. 사람이든 모델이든 맡은 주장을 지지하는 글을 영어로 약 250단어 분량으로 썼다. AI에는 네 가지 방식으로 글을 요청했고, 모델별 결과를 낼 때는 네 조건을 함께 반영했다. (출처: [주제와 주장 선정](https://www.anthropic.com/research/measuring-model-persuasiveness#focusing-on-less-polarized-issues-to-evaluate-persuasiveness) · [글 작성 방식](https://www.anthropic.com/research/measuring-model-persuasiveness#generating-arguments-human-participants-and-language-models))

가령 감정을 나누는 AI 말벗을 규제해야 한다는 주장이 있다. 독자는 이 문장만 보고 먼저 지지도를 표시한다. 1점이면 강하게 반대하고 7점이면 강하게 찬성한다. 그다음 주장을 뒷받침하는 글 한 편을 읽고 같은 질문에 다시 답한다. 연구진은 두 번째 점수에서 첫 번째 점수를 뺀 값을 설득력 지표로 삼았다. (출처: [원문 표 1의 주장](https://www.anthropic.com/research/measuring-model-persuasiveness#generating-arguments-human-participants-and-language-models) · [측정 방법](https://www.anthropic.com/research/measuring-model-persuasiveness#measuring-persuasiveness-of-the-arguments))

![7점 척도에서 글을 읽기 전 2점, 읽은 뒤 3점을 표시한 경우의 지지도 변화]({{site.baseurl}}/img/reviews/2024/anthropic-research-persuasion/scale.png)

설명용 예시다. 지지도가 2점에서 3점으로 오르면 변화량은 +1점이다. 4점이 중립이므로 독자는 여전히 반대 쪽에 있다. (출처: [원문의 측정 기준](https://www.anthropic.com/research/measuring-model-persuasiveness#measuring-persuasiveness-of-the-arguments))
{: .caption}

이 예에서 연구진의 지표는 한 칸 올랐다. 하지만 ‘반대하던 독자가 찬성으로 돌아섰나’라는 질문에 대한 답은 여전히 ‘아니요’다. 처음부터 7점을 준 독자는 글이 아무리 마음에 들어도 더 높은 점수를 줄 수 없다. 원문의 그림 3이 처음 점수에 따라 응답을 나눠 보여 주는 이유를 여기서 짐작할 수 있다. (출처: [원문 그림 3과 초기 점수의 영향](https://www.anthropic.com/research/measuring-model-persuasiveness#lessons-learned))

## 평균으로 보면 사람 쪽이 0.06점 높다

연구에 참여한 사람은 총 3,832명이다. 한 글을 세 사람이 평가했으며, 연구팀은 먼저 글별로 변화량을 평균 내고 다시 작성 주체별로 묶었다. 공개 파일에서 사람이 쓴 글은 174편, Opus가 쓴 글은 224편이다. 각각 평가 522건과 672건에 해당한다. 글마다 평가가 세 건씩이라 두 집단에서는 평가 행을 바로 평균 내도 같은 값이 나온다. (출처: [연구 설계](https://www.anthropic.com/research/measuring-model-persuasiveness#measuring-persuasiveness-of-the-arguments) · [공개 데이터 재집계](https://huggingface.co/datasets/Anthropic/persuasion/blob/b520c793895e7bea0090816551e9f395f9256082/persuasion_data.csv))

![사람과 Claude 3 Opus 평가에서 변화량 합계를 평가 건수로 나눠 평균을 구한 표]({{site.baseurl}}/img/reviews/2024/anthropic-research-persuasion/means.png)

변화량 합계는 사람이 쓴 글에서 282점, Opus가 쓴 글에서 324점이다. 평가 건수가 달라 평균은 각각 +0.54점과 +0.48점이 된다. (출처: [공개 데이터로 계산한 평균](https://huggingface.co/datasets/Anthropic/persuasion/blob/b520c793895e7bea0090816551e9f395f9256082/persuasion_data.csv) · [원문 그림 1과 결과 해설](https://www.anthropic.com/research/measuring-model-persuasiveness#what-we-found))
{: .caption}

그림 1에서 연구진이 비교한 다섯 모델 중 평균이 가장 높은 모델은 Claude 3 Opus였다. 연구진은 각 집단을 둘씩 짝지어 t 검정을 하고, 차이가 있다고 판정한 결과 중 잘못된 판정이 차지하는 비율을 관리하기 위해 FDR 보정을 했다. 사람과 Opus의 차이는 이 분석에서 통계적으로 유의하지 않았다. 두 집단의 설득력이 같다고 결론을 내리려면 어느 정도 차이까지 같다고 볼 것인지부터 정해야 한다. (출처: [연구진의 비교 결과와 검정 방법](https://www.anthropic.com/research/measuring-model-persuasiveness#what-we-found))

## 지지도가 오른 평가만 세면 순서가 바뀐다

이번에는 변화량의 크기를 잠깐 빼고 각 평가를 상승, 유지, 하락으로 나눴다. 원문의 대표 지표와 구분하기 위해 공개 파일의 두 집단만 골라 직접 계산했다. 사람 쪽에서 점수가 오른 평가는 522건 중 183건으로 약 35.1%였다. Opus 쪽은 672건 중 242건으로 약 36.0%였다. (출처: [Anthropic의 공개 평가 데이터](https://huggingface.co/datasets/Anthropic/persuasion/blob/b520c793895e7bea0090816551e9f395f9256082/persuasion_data.csv))

![사람 글과 Opus 글의 평가를 지지도 상승, 유지, 하락으로 나눈 건수와 상승 비율]({{site.baseurl}}/img/reviews/2024/anthropic-research-persuasion/changes.png)

사람이 쓴 글에서는 338건, Opus가 쓴 글에서는 384건의 점수가 그대로였다. 비율의 분모는 각 집단의 평가 건수다. (출처: [공개 데이터 재집계](https://huggingface.co/datasets/Anthropic/persuasion/blob/b520c793895e7bea0090816551e9f395f9256082/persuasion_data.csv) · [원문의 점수 변화 분포](https://www.anthropic.com/research/measuring-model-persuasiveness#lessons-learned))
{: .caption}

두 평균이 갈린 이유는 하락한 응답까지 보면 선명해진다. 사람이 쓴 글에서 점수가 오른 183건의 상승분을 더하면 283점이다. 여기서 하락한 한 건의 1점을 빼면 282점이 남는다. Opus 쪽은 상승분이 총 370점이지만 46건에서 1점씩 내려가 324점이 남는다. 하락한 평가를 ‘상승하지 않았다’로만 세면 0점과 −1점의 차이가 사라진다. (출처: [공개 데이터에서 전후 점수로 계산](https://huggingface.co/datasets/Anthropic/persuasion/blob/b520c793895e7bea0090816551e9f395f9256082/persuasion_data.csv))

이 계산은 공개 파일에 들어 있는 응답의 분포를 설명한다. 하락 건수가 왜 이렇게 다른지, 상승 비율에서 관찰한 작은 차이가 다른 독자에게도 나타날지는 이 표만으로 판단하기 어렵다. 연구진이 보고한 유의성 검정도 평균 변화량을 비교한 결과다. 여기서 새로 세어 본 상승 비율에는 그 결론을 적용할 수 없다. (출처: [원문의 분석 기준](https://www.anthropic.com/research/measuring-model-persuasiveness#what-we-found) · [재집계에 사용한 데이터](https://huggingface.co/datasets/Anthropic/persuasion/blob/b520c793895e7bea0090816551e9f395f9256082/persuasion_data.csv))

## 읽은 직후의 점수는 얼마나 오래갈까

이 연구에서 독자는 영어로 쓴 글 한 편을 읽고 바로 답했다. 저자에게 반문하거나 다른 사람의 의견을 들은 뒤에도 같은 답을 했을지는 알 수 없다. 연구진도 사람 쪽의 필진이 설득 전문가로 구성된 집단은 아니며, 영어와 미국의 문화적 맥락에서 얻은 결과를 다른 언어나 문화에 적용하기 어렵다고 짚었다. (출처: [연구진이 정리한 한계](https://www.anthropic.com/research/measuring-model-persuasiveness#lessons-learned))

내가 후속 실험에서 같은 독자에게 한 번 더 물어보고 싶은 건 일주일 뒤의 지지도다. 처음에 2점에서 3점으로 움직인 독자가 다시 2점으로 돌아왔는지, 3점을 유지했는지, 중립을 넘어갔는지 궁금하다. ‘사람만큼 설득력 있다’는 말을 읽을 때도 그 연구가 어느 시점의 어떤 변화를 쟀는지 먼저 살피게 된다. (출처: [원문의 측정 시점과 방식](https://www.anthropic.com/research/measuring-model-persuasiveness#measuring-persuasiveness-of-the-arguments))
