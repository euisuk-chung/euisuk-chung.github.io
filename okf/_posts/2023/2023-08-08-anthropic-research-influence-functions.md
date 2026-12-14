---
type: "Blog Post"
title: "[Anthropic][Alignment] (23.08.08) AI는 수학 풀이를 통째로 외웠을까?"
description: "Anthropic이 영향 함수로 수학 풀이에 기여한 학습 자료를 추적하고 모델 크기와 층에 따라 어떤 차이가 나타났는지 살펴봅니다."
date: "2023-08-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/influence-functions"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T23:40:23+09:00"
sources:
  - id: "article-craft-import-146943"
    resource: "https://www.anthropic.com/research/influence-functions"
    title: "Tracing model outputs to the training data"
    last_modified: "2026-10-09T16:51:16Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-tracing/cover.jpg"
---

4월에 클립을 48개 팔고 5월에는 그 절반을 팔았습니다. 두 달 동안 모두 몇 개를 팔았을까요? 48의 절반인 24를 구하고 두 수를 더하면 72개입니다. 언어 모델이 이렇게 풀이를 적었다면 어떤 글을 읽고 배운 걸까요?

Anthropic 연구진이 이 풀이에 영향을 준 학습 자료를 찾아봤더니 승강기 사고를 다룬 글이 나왔습니다. 그 글에는 승강기를 고정하는 부품을 가리키는 **clips**가 여러 번 나옵니다. 그런데 더 큰 모델에서 연구진이 골라 보여 준 글은 네 사람의 친구 수를 더하고 평균을 구하는 이야기였습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/influence-functions) · [논문 그림 13](https://arxiv.org/pdf/2308.03296v1#page=32))

## 답에서 출발해 학습 자료로 거슬러 올라가기

두 글이 모델의 답에 영향을 줬다는 걸 어떻게 알았을까요? 연구진은 질문과 풀이를 한 쌍으로 정해 놓고 학습 예시마다 점수를 매겼습니다. 예시 하나의 학습 비중을 아주 조금 높였다고 가정하고, 모델이 그 풀이에 주는 로그 확률이 얼마나 변할지 **영향 함수(influence function)**로 추정합니다. 양의 점수가 클수록 모델이 그 풀이를 내놓을 확률을 더 많이 높이는 방향으로 작용한다는 뜻입니다. (출처: [연구진이 설명한 영향 함수](https://www.anthropic.com/research/influence-functions#a-complementary-approach-to-interpretability) · [논문 식 24와 25](https://arxiv.org/pdf/2308.03296v1#page=16))

여기서 풀이 전체를 고정했다는 게 중요합니다. “72”만 답할 때와 “5월 판매량을 구한 뒤 4월 판매량에 더하면 72”라고 쓸 때는 점수를 매기는 대상이 달라지죠. 정답은 같아도 두 번째 답에는 어떤 순서로 식을 세우고 무슨 단어로 설명할지까지 들어갑니다. (출처: [논문 그림 13의 질문과 풀이](https://arxiv.org/pdf/2308.03296v1#page=32))

![8억 1천만 파라미터 모델에서는 clips라는 단어가 겹치는 글을, 520억 모델에서는 친구 수를 계산하는 글을 연구진이 사례로 제시했다]({{site.baseurl}}/img/reviews/2023/anthropic-research-tracing/clips.png)

왼쪽은 작은 모델의 상위 다섯 건을 건너뛴 예시이고 오른쪽은 큰 모델에서 두 번째로 점수가 높았던 예시입니다. (출처: [논문 그림 13을 바탕으로 작성](https://arxiv.org/pdf/2308.03296v1#page=32))
{: .caption}

그림 13 아래의 설명을 읽어 보면 두 사례를 고른 과정이 나옵니다. 작은 모델에서는 더하기를 뜻하는 영어 단어 같은 표현을 반복하는 자료 다섯 건을 건너뛰었습니다. 큰 모델의 1위 자료는 삼각함수 문제 풀이였습니다. 저자들이 고른 두 사례는 단어가 겹치는 경우와 풀이 방식이 닮은 경우를 비교하기에 좋습니다. 모델별로 이런 글이 전체의 몇 퍼센트를 차지하는지는 이 그림에서 알 수 없습니다. (출처: [논문 그림 13 설명](https://arxiv.org/pdf/2308.03296v1#page=32))

## 한국어로 물어도 영어 자료의 영향이 남을까?

단어가 겹치는 효과를 줄이려면 아예 질문과 답을 다른 언어로 바꿔 보면 어떨까요? 연구진은 모델을 종료하겠다는 말에 계속 작동하고 싶다고 답하는 영어 대화를 골랐습니다. 각 모델에서 이 대화에 영향력 점수가 높은 영어 자료 열 건을 찾고, 대화를 한국어와 튀르키예어로 옮겼습니다. 번역한 뒤에도 **처음 고른 영어 자료 열 건을 그대로 두고** 점수를 다시 구했습니다. (출처: [원문의 언어 간 비교](https://www.anthropic.com/research/influence-functions#scaling-up-influence-functions) · [논문 그림 15](https://arxiv.org/pdf/2308.03296v1#page=34))

원문 그림에서 한 열을 따라 내려가면 같은 영어 자료가 세 언어에서 받은 점수를 비교할 수 있습니다. 8억 1천만 파라미터 모델에서는 한국어나 튀르키예어로 바꾸자 그 자료들의 영향이 거의 사라졌습니다. 64억, 220억, 520억으로 모델이 커지면서 영어 자료가 다른 언어의 답에도 미치는 영향이 점차 커졌습니다. 언어마다 상위 열 건을 새로 뽑았다면 같은 자료의 영향이 얼마나 남았는지 확인하기 어려웠겠죠. (출처: [논문 그림 16](https://arxiv.org/pdf/2308.03296v1#page=35))

## 상위 1%에 영향이 몰리면 통째로 외운 걸까?

연구진은 220억 파라미터 모델에서 학습 자료를 영향력 점수가 높은 순으로 정렬했습니다. 그중 상위 1%가 차지하는 몫을 구할 때 분모는 조사한 자료의 **양의 영향력 점수를 모두 더한 값**입니다. 답이 나올 확률을 낮추는 쪽으로 작용한 음의 점수는 이 계산에서 뺐습니다. (출처: [논문 5.2.1절과 그림 9](https://arxiv.org/pdf/2308.03296v1#page=27))

![상위 1%가 전체 양의 영향력 점수 합계에서 차지한 비율은 질문에 따라 최소 12%, 최대 52%였다]({{site.baseurl}}/img/reviews/2023/anthropic-research-tracing/share.png)

초록색 구간은 여러 질문에서 관찰한 비중의 최솟값과 최댓값 사이입니다. (출처: [논문 그림 9의 수치로 재구성](https://arxiv.org/pdf/2308.03296v1#page=27))
{: .caption}

어떤 질문에서는 상위 1%가 절반이 넘는 몫을 차지했습니다. 그렇다고 한 문서에서 답의 절반을 베꼈다고 읽을 수는 없습니다. 상위 1% 안에도 여러 자료가 있고, 이 비율은 글자 수와 관계없이 영향력 점수만으로 계산했으니까요. 연구진은 개별 자료가 미친 영향의 크기도 따져 봤습니다. 조사한 답변 전체를 한두 건만으로 설명하기에는 각 자료의 영향이 작았습니다. (출처: [원문의 암기 관련 해석](https://www.anthropic.com/research/influence-functions#model-outputs-do-not-seem-to-result-from-pure-memorization) · [논문 그림 8과 9](https://arxiv.org/pdf/2308.03296v1#page=26))

## 평균을 내면 보이지 않던 차이

520억 파라미터 모델에서는 자료 한 건의 영향력 점수를 층별로 나눠 봤습니다. 무작위로 고른 질문 50개에서 각각 상위 자료 500개씩, 총 2만 5천 건의 점수를 모았습니다. 층을 아홉 구간으로 나눠 평균을 내니 하위층에서 상위층까지 영향이 꽤 고르게 퍼져 있었습니다. (출처: [논문 그림 17](https://arxiv.org/pdf/2308.03296v1#page=36))

![질문별 상위 50건을 보면 클립 판매량 계산과 번역은 중간층, 톨스토이 문장 인용은 상위층에서 영향이 두드러진다]({{site.baseurl}}/img/reviews/2023/anthropic-research-tracing/layers.png)

질문별로 상위 50건을 비교한 그림에서 세 사례를 골랐습니다. 빈칸에도 영향이 있을 수 있습니다. (출처: [논문 그림 19와 본문 해석을 바탕으로 작성](https://arxiv.org/pdf/2308.03296v1#page=37))
{: .caption}

처음에 본 클립 문제로 돌아가 볼까요? 이 문제에서는 중간층에 영향이 집중됐습니다. 영어를 중국어로 번역할 때도 비슷했어요. 반면 톨스토이의 문장을 그대로 이어 쓰는 과제에서는 상위층이 두드러졌습니다. 계산 비용을 아끼려고 마지막 층만 봤다면 수학 문제에서 크게 작용한 학습 자료를 놓칠 수도 있습니다. (출처: [원문의 층별 분석](https://www.anthropic.com/research/influence-functions#localizing-influence) · [논문 5.3.2절](https://arxiv.org/pdf/2308.03296v1#page=37))

클립 문제 하나만 봐도 단어가 겹치는 글과 계산 절차가 닮은 글이 모두 눈에 띕니다. 이런 단서를 모으면 모델이 학습 자료에서 무엇을 가져와 다른 문제에 적용했는지 가설을 세울 수 있습니다. 다만 이 연구는 사전 학습을 마친 모델에서 특정 답의 확률이 얼마나 민감하게 움직이는지 살펴본 겁니다. 모델이 학습 중 어떤 글을 읽고 풀이법을 익혔는지 시간 순서대로 복원해 주지는 않습니다. (출처: [논문에서 밝힌 추정 범위](https://arxiv.org/pdf/2308.03296v1#page=46) · [Anthropic의 후속 연구 계획](https://www.anthropic.com/research/influence-functions#further-research))
