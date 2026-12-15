---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.10.01) 수요일 다음에 목요일을 떠올리는 헤드는 어디에 있을까?"
description: "18층 트랜스포머에서 다음 순서의 토큰을 밀어주는 어텐션 헤드를 네 가지 방법으로 찾고, 실제로 헤드의 출력을 바꿨을 때 순위가 어떻게 달라졌는지 살펴본다."
date: "2024-10-01"
tags:
  - "Anthropic"
  - "Transformer"
  - "딥러닝"
resource: "https://www.anthropic.com/research/circuits-updates-sept-2024"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T20:47:11+09:00"
sources:
  - id: "article-10cdb679-c323-43cf-9321-9941e17b46ba"
    resource: "https://www.anthropic.com/research/circuits-updates-sept-2024"
    title: "Circuits Updates – September 2024"
    last_modified: "2026-10-20T15:26:16Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-september/cover.jpg"
---

숫자 2 다음에는 3, 알파벳 G 다음에는 H가 온다. 영어로 요일을 나열하면 Wednesday 다음은 Thursday다. 언어 모델 안에 이 세 가지 일을 두루 맡는 부품이 있을까?

Anthropic 연구팀은 18층 트랜스포머에서 그런 어텐션 헤드를 여럿 찾았다. 순서가 있는 목록에서 바로 다음 항목의 점수를 높여 주는 헤드를 **successor head**라고 부른다. 그런데 이 헤드들을 찾는 방법을 바꾸자 1등은 그대로인데 2등이 달라졌다. 10월 1일에 공개된 9월 Circuits 연구 노트에서 내 눈에 들어온 대목이다. 연구팀은 아직 예비 실험 단계라고 밝힌다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/circuits-updates-sept-2024) · [Successor head 재현 실험](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

## Wednesday를 읽으면 어떤 단어의 점수가 오를까?

어텐션 헤드 하나가 앞에서 읽은 Wednesday에 주목한다고 해 보자. 그 위치에서 가져온 정보가 Thursday의 점수를 올리는 데 쓰일까? 이 질문에 답하려고 연구팀은 우선 헤드가 **어디에 주목할지**를 정하는 과정을 잠시 빼고, **가져온 정보로 무엇을 할지**를 결정하는 부분만 살폈다. 이때 살펴본 두 가중치 행렬이 Value와 Output이고, 이 둘을 거치는 경로를 OV 회로라고 한다. (출처: [OV 회로의 가중치 분석](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

연구팀은 숫자, 알파벳, 요일, 월 이름처럼 순서가 있는 목록을 만들었다. 항목 하나가 토큰 하나로 읽히는 사례를 골랐고, 숫자는 아라비아 숫자와 로마 숫자, 영어 단어까지 포함했다. Wednesday를 예로 들어 점수표에서 한 행을 어떻게 채웠는지 살펴보자. (출처: [토큰 선정과 점수 계산](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

1. 요일을 순서대로 모델에 넣는다. 첫 번째 다층 퍼셉트론(MLP)을 통과한 직후 Wednesday 위치에서 지금까지의 정보가 쌓인 잔차 스트림의 벡터를 꺼낸다.
2. 이 벡터를 검사할 헤드의 OV 회로에 통과시킨다. 결과를 출력 어휘의 점수인 로짓으로 바꾼다.
3. 실험에 포함한 순서 토큰끼리만 점수를 비교한다. Thursday가 가장 높으면 이 행은 맞힌 것으로 센다.

![Wednesday의 벡터를 OV 회로에 통과시켜 Thursday의 순위를 확인하는 과정]({{site.baseurl}}/img/reviews/2024/anthropic-research-september/ordinal.png)

요일 예시로 그린 OV 검사 절차다. 아래 수치는 전체 순서 토큰을 기준으로 집계했다. (출처: [Weight inspection의 절차와 결과](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))
{: .caption}

가장 점수가 높은 헤드는 이렇게 검사한 항목의 약 80%에서 바로 다음 토큰을 1위로 올렸다. 두 번째 헤드는 약 60%였다. 여기서 분모는 연구팀이 고른 순서 토큰의 수다. **일상 대화에서 모델이 다음 단어를 맞힐 확률**을 이 숫자로 짐작할 수는 없다. (출처: [상위 두 헤드의 OV 점수와 행렬](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

## 숫자 1을 넣었는데 2월도 떠오른다

가장 점수가 높은 헤드의 행렬에서 숫자 1이 있는 행을 옆으로 훑어 보자. 2 뒤로 영어 단어 two와 second, 심지어 February도 높은 점수를 받는다. 달력에서 두 번째 칸에 들어가는 달이다. 한편 같은 숫자 목록 안의 3과 4도 점수가 오른다. 이 행 하나에 ‘다음 순서’와 ‘같은 종류’라는 두 단서가 섞여 있다. (출처: [첫 번째 헤드의 행렬과 블록 패턴](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

연구팀은 헤드마다 얻은 점수표를 한 줄씩 펼쳐 쌓은 뒤 독립 성분 분석(ICA)을 적용했다. 여러 헤드에서 되풀이되는 패턴을 따로 꺼내 보기 위해서다. 한 성분은 1에서 2, two, second 쪽으로 점수를 올렸다. 다른 성분은 Monday에서 Monday나 Mon 쪽으로 점수를 올렸다. 숫자가 들어오면 여러 숫자에 점수를 두루 나눠 주는 성분도 있었다. 이 중 첫 번째 성분의 비중이 특히 큰 헤드들이 앞에서 본 OV 점수에서도 상위에 올랐다. (출처: [ICA로 분리한 세 가지 패턴](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

## 헤드의 출력을 바꾸면 2등은 왜 3등으로 내려갈까?

처음 실험에서는 연구자가 Wednesday의 벡터를 헤드에 직접 넣어 줬다. 실제로 모델이 요일을 이어 쓸 때 그 헤드가 엉뚱한 곳만 바라본다면 어떻게 될까? 아무리 Thursday의 점수를 잘 올릴 수 있어도 그 능력을 쓸 기회가 없다.

이번에는 모델에 실제 수열이나 요일 목록을 읽혔다. 헤드 하나의 출력을 평균값으로 바꿔 놓고 정답 토큰의 로짓이 얼마나 달라지는지 쟀다. 이 실험을 **mean ablation**이라고 한다. 여러 목록과 위치에서 측정한 효과를 평균 내고 헤드들을 다시 줄 세웠다. (출처: [Ablation Studies의 개입 방식과 순위](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

![OV와 ICA에서 상위 세 헤드가 평균값 대체 실험에서 각각 1위, 3위, 5위에 놓인 모습]({{site.baseurl}}/img/reviews/2024/anthropic-research-september/ranks.png)

같은 헤드의 순위를 선으로 이었다. 오른쪽 2위와 4위에는 더 이른 층의 헤드가 들어왔다. (출처: [연구팀의 순위 비교를 바탕으로 재구성](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))
{: .caption}

새로 눈에 띈 두 헤드는 3층과 5층에 있었다. 앞서 찾은 세 헤드는 10층, 11층, 13층에 있었다. 앞쪽 헤드가 뒤쪽 헤드의 주의를 이끌거나 후속 MLP의 계산에 영향을 줬을 가능성이 있다. 어느 경로를 거쳤는지는 이 순위만으로 알 수 없다. (출처: [연구팀이 제안한 간접 경로](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

헤드를 하나씩 바꾸는 실험은 계산이 많이 든다. 더 빠르게 기여도를 추정하는 attribution patching도 같은 헤드를 1위로 골랐다. 그런데 원문의 첫 번째 산점도를 보면 오른쪽 위에 혼자 떨어진 점이 하나 있다. 두 방식 모두에서 1위인 헤드다. 그 왼쪽에는 출력을 바꿨을 때 효과가 두 번째로 큰데도 기여도 추정치는 낮은 헤드가 보인다. 전체 헤드를 놓고 두 점수의 관계를 직선으로 설명할 때 결정계수는 0.35였다. 이 숫자는 순위가 일치한 헤드의 비율과는 의미가 다르다. (출처: [Attribution analysis의 세 산점도](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))

![기여도 추정치와 평균값 대체 효과, OV 점수, ICA 성분 계수의 결정계수가 각각 0.35, 0.21, 0.28인 막대그래프]({{site.baseurl}}/img/reviews/2024/anthropic-research-september/agreement.png)

원문 산점도 세 개에 표시된 결정계수를 같은 눈금에 옮겼다. (출처: [Attribution analysis의 결정계수](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))
{: .caption}

## 어떤 신호를 놓치고 있을까?

[지난 연구 노트](/2024/09/06/anthropic-research-circuits-updates-august-2024/)에서는 모델 안의 신호를 희소 오토인코더(SAE)로 분해해 얻은 패턴 하나하나를 피처라고 불렀다. 이번 노트의 두 번째 실험은 이 피처 목록에서 관심 있는 주제가 잘 보이지 않는 경우를 다룬다. Claude 3 Sonnet을 분석한 SAE에는 피처가 3,400만 개나 있었지만, 연구팀이 찾던 특정 안전 관련 주제를 세밀하게 구분하는 피처는 드물었다. SAE 학습 자료에서 그 주제의 비중을 높이자 더 구체적인 피처가 나타났다. 피처 목록을 해석할 때 어떤 예문을 얼마나 자주 보여 줬는지도 살펴봐야 하는 이유다. (출처: [SAE 학습 자료의 구성과 피처의 세분화](https://transformer-circuits.pub/2024/september-update/index.html#oversampling))

처음 질문으로 돌아가 보자. 영어로 요일을 나열하다 Wednesday 다음에 Thursday를 쓰는 경우를 생각해 보자. 내가 만든 예문 ‘We left on Wednesday and arrived the next day, …’의 빈칸을 채울 때도 같은 헤드가 관여할까? 연구팀도 자연스러운 문장 안에서 이 헤드들이 언제 쓰이는지를 후속 질문으로 남겼다. 나라면 두 문맥에서 같은 헤드의 출력을 바꿔 보고, Thursday의 점수가 어느 쪽에서 더 크게 떨어지는지부터 비교해 보고 싶다. (출처: [Successor head 연구의 후속 질문](https://transformer-circuits.pub/2024/september-update/index.html#successor-heads))
