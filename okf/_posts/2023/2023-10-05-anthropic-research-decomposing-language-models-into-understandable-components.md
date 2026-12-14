---
type: "Blog Post"
title: "[Anthropic][Interpretability] (23.10.05) 숫자 뒤에 갑자기 영어 대문자가?"
description: "같은 숫자열을 입력하고 모델 내부의 특징 하나를 강하게 만들었을 때 출력이 어떻게 달라졌는지 살펴보고, 특징에 붙인 설명을 검증하는 방법을 정리합니다."
date: "2023-10-05"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/decomposing-language-models-into-understandable-components"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T02:00:27+09:00"
sources:
  - id: "article-craft-import-148329"
    resource: "https://www.anthropic.com/research/decomposing-language-models-into-understandable-components"
    title: "Decomposing language models into understandable components"
    last_modified: "2026-10-09T16:58:02Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-features/cover.jpg"
---

`1,2,3,4,5,6,7,8,9,10` 뒤에 뭐가 올까요? 저는 자연스럽게 11을 떠올렸습니다. Anthropic이 공개한 작은 언어 모델의 출력은 조금 달랐습니다. 8, 30, 20 같은 숫자가 이어졌어요. 그런데 똑같은 입력으로 다시 실험했더니 이번에는 영어 대문자로 쓴 짧은 구절이 튀어나왔습니다. (출처: [Anthropic 연구 해설](https://www.anthropic.com/research/decomposing-language-models-into-understandable-components) · [입력과 출력 비교 그림](https://assets.claude.com/918f94cf845a0cf2adf4cce5cd42d4314568d7aa.png))

## 입력은 그대로 두고 모델 안에서 바꾼 것

연구진은 모델이 다음 토큰을 생성할 때 특정 특징(feature)의 활성값을 높은 값으로 고정했습니다. 어떤 특징을 골랐느냐에 따라 숫자 뒤에 붙는 글의 모양이 달라졌습니다. 아래 그림은 원문에 실린 사례 중 세 가지를 골라 다시 그린 겁니다. 오른쪽에는 모델이 새로 생성한 부분만 적었습니다. (출처: [Anthropic의 특징 개입 실험](https://assets.claude.com/918f94cf845a0cf2adf4cce5cd42d4314568d7aa.png))

![같은 숫자열 다음에 개입하지 않으면 숫자가 이어지고 3405번을 높이면 대문자 구절, 3817번을 높이면 16진수 문자열이 나온 예시]({{site.baseurl}}/img/reviews/2023/anthropic-research-features/change.png)

샘플링 온도 0.5에서 세 조건의 출력을 한 건씩 비교했습니다. (출처: [Anthropic의 생성 예시 중 세 행을 발췌해 재구성](https://assets.claude.com/918f94cf845a0cf2adf4cce5cd42d4314568d7aa.png))
{: .caption}

3405번을 높였을 때 나온 구절을 보고 알 수 있는 건 영어 대문자가 이어졌다는 사실입니다. 연구자가 원하는 문구를 미리 정해 놓고 그대로 쓰게 할 수 있었는지는 이 그림으로 알 수 없습니다. 저는 여기서 같은 조건으로 백 번 더 생성하면 대문자로 시작하는 비율이 얼마나 달라질지 궁금했습니다. 원문 그림에는 조건별로 한 건씩만 나와 있습니다. (출처: [실험 조건과 생성 결과](https://assets.claude.com/918f94cf845a0cf2adf4cce5cd42d4314568d7aa.png))

## 한국어와 논문 인용에 같은 뉴런이 반응한다면

그런데 어떻게 ‘대문자’ 같은 이름을 모델 안의 숫자 하나에 붙일 수 있었을까요? 우선 뉴런 하나를 골라 어떤 글에서 반응이 커지는지 봅시다. 연구진이 소개한 83번 뉴런은 한국어를 읽을 때도, 영어 대화를 읽을 때도, 논문 인용이나 HTTP 요청을 만났을 때도 반응했습니다. 한국어 예시만 먼저 봤다면 이름을 너무 일찍 붙일 뻔했죠. (출처: [원문의 83번 뉴런 사례](https://assets.claude.com/d7df7cb9e3c40cda2ce47926f856ec557974b48d.png) · [83번 뉴런의 활성 예시 탐색기](https://transformer-circuits.pub/2023/monosemantic-features/vis/a-neurons.html#feature-83))

연구진은 한 층짜리 트랜스포머의 MLP 뉴런 512개가 보이는 반응을 함께 기록했습니다. 이 반응을 소수의 패턴을 조합해 복원하도록 별도의 희소 오토인코더(Sparse Autoencoder)를 훈련했습니다. 여기서 패턴 하나가 특징이고, 특정 입력을 복원할 때 그 패턴을 얼마나 강하게 쓰는지가 특징의 활성값입니다. 대표 실험의 사전에는 이런 패턴이 4,096개 들어갑니다. (출처: [희소 오토인코더 학습 방법](https://transformer-circuits.pub/2023/monosemantic-features/index.html#setup-autoencoder) · [Anthropic 연구 해설](https://www.anthropic.com/research/decomposing-language-models-into-understandable-components))

![83번 뉴런에 반응한 여러 문맥과 HTTP 요청 및 응답, 쉼표로 구분한 숫자, 법률 문구에 반응한 특징의 비교]({{site.baseurl}}/img/reviews/2023/anthropic-research-features/units.png)

위 한 줄은 뉴런의 예시이고 아래 세 줄은 같은 층 전체에서 찾은 특징입니다. (출처: [83번 뉴런 비교 그림](https://assets.claude.com/d7df7cb9e3c40cda2ce47926f856ec557974b48d.png) · [특징 분포 그림](https://assets.claude.com/b196fc6e188a5e87d3f04e0853d3d546152be4c6.png))
{: .caption}

28번 특징은 HTTP 요청과 응답, 818번은 쉼표로 구분한 숫자, 3647번은 법률 문구와 관련이 있었습니다. 83번 뉴런을 쪼개서 아래 세 특징을 얻었다고 읽으면 곤란합니다. 세 번호는 각각 여러 뉴런의 활성값을 조합해 찾은 패턴을 가리킵니다. 처음에 본 3405번 역시 이런 특징의 번호입니다. (출처: [주요 특징과 입력 사례](https://assets.claude.com/b196fc6e188a5e87d3f04e0853d3d546152be4c6.png) · [대문자 특징의 번호](https://assets.claude.com/918f94cf845a0cf2adf4cce5cd42d4314568d7aa.png))

## 이름을 잘 붙였는지 누가 판단할까?

법률 문구라는 설명이 그럴듯해 보여도, 연구자가 예시를 잘 골라서 그렇게 보일 수 있습니다. 그래서 연구진은 저자 중 한 명에게 지금 보고 있는 대상이 뉴런인지 특징인지 알려 주지 않고 해석을 맡겼습니다. 반응이 가장 컸던 사례에만 집중하면 서로 다른 맥락에서 반응하는 뉴런도 한 가지 의미로 설명되는 것처럼 보일 수 있어, 0부터 최대 활성값까지를 11개 구간으로 나눠 사례를 뽑았습니다. (출처: [사람이 평가할 때의 표본 추출 방식](https://transformer-circuits.pub/2023/monosemantic-features/index.html#global-analysis-interp-manual))

평가자는 자신이 세운 설명에 얼마나 확신이 있는지, 실제로 강하게 반응한 토큰이 설명에 들어맞는지, 모델이 다음에 어떤 토큰을 더 선호하도록 만드는지도 그 설명과 일치하는지 등을 채점했습니다. 만점은 14점입니다. (출처: [논문 부록의 채점 기준](https://transformer-circuits.pub/2023/monosemantic-features/index.html#appendix-rubric))

![해석 점수의 중앙값은 뉴런 0점과 특징 12점이며 평균은 뉴런 3.2점과 특징 11.2점이다]({{site.baseurl}}/img/reviews/2023/anthropic-research-features/scores.png)

왼쪽은 해석 점수의 중앙값, 오른쪽은 평균입니다. (출처: [Anthropic의 사람 평가 분포에서 요약 통계를 뽑아 재구성](https://assets.claude.com/239d6abb3e81ee271836238fda27010d550b4f91.png))
{: .caption}

중앙값이 0점에서 12점으로 벌어집니다. 다만 평가자는 한 명이었고 뉴런과 특징을 합쳐 162개, 이들에서 뽑은 활성 구간은 412개였습니다. 이 결과를 4,096개 특징 전부에 대한 성적표로 읽을 수는 없습니다. (출처: [표본 규모와 평가 결과](https://transformer-circuits.pub/2023/monosemantic-features/index.html#global-analysis-interp-manual))

## 설명만 읽고 처음 보는 글에서 반응을 맞혀 보기

이번에는 818번 특징을 예로 들어 보겠습니다. 누군가 이 특징을 ‘숫자에 반응한다’고 설명했고 다른 사람은 ‘쉼표로 구분한 숫자에 반응한다’고 적었습니다. 두 설명을 가려내려면 어떤 글을 더 보여 주면 좋을까요? 아래는 제가 만든 확인용 예시입니다.

| 새로 보여 줄 글 | 확인할 차이 |
| --- | --- |
| `12,34,56` | 두 설명이 모두 들어맞을 만한 경우입니다. |
| `12 34 56` | 숫자는 같고 구분 기호만 공백으로 바꿨습니다. |
| `봄,여름,가을` | 쉼표는 남기고 숫자를 없앴습니다. |

이 표에는 모델의 실제 응답을 적지 않았습니다. 세 경우의 활성값을 얻으면 설명을 수정할 근거가 생깁니다. 예를 들어 두 번째 줄에서도 첫 번째 줄만큼 강하게 반응한다면 쉼표가 꼭 필요하다고 설명하기 어려워집니다. (출처: [예시를 만드는 데 참고한 818번 특징](https://assets.claude.com/b196fc6e188a5e87d3f04e0853d3d546152be4c6.png))

논문에서는 이 작업을 더 큰 규모로 진행했습니다. Claude가 활성 예시를 보고 설명을 작성하면, 예측 단계에서는 그 설명과 새로운 글을 주고 실제 활성값은 숨겼습니다. 특징 하나당 아홉 토큰짜리 예시 60개로 총 540번 예측했습니다. 예측한 값과 실제 값의 순서가 얼마나 잘 맞는지 스피어만 순위 상관계수로 비교했더니 이번에도 특징 쪽이 뉴런보다 높았습니다. (출처: [자동 해석 평가 절차와 결과](https://transformer-circuits.pub/2023/monosemantic-features/index.html#global-analysis-interp-auto-acts))

## 사전 크기를 바꾸면 설명도 달라집니다

같은 모델에서도 사전을 얼마나 크게 잡았는지에 따라 구분해 볼 수 있는 패턴이 달라졌습니다. Base64 문맥에 특화된 특징은 사전 크기가 512개일 때 하나, 4,096개일 때 세 개였고, 16,384개로 늘리자 더 많이 나타났습니다. 논문에서는 이렇게 더 세부적인 특징으로 나뉘는 현상을 특징 분할(feature splitting)이라고 부릅니다. (출처: [사전 크기와 특징 분할](https://transformer-circuits.pub/2023/monosemantic-features/index.html#phenomenology-feature-splitting))

연구진은 따로 훈련한 모델끼리도 비슷한 특징을 찾았습니다. 이때는 같은 번호를 찾는 대신 같은 입력에서 비슷하게 반응하는지, 다음 토큰 예측에 미치는 영향도 비슷한지를 비교했습니다. 한 모델의 3405번을 다른 모델에서도 그대로 높이면 대문자가 나오리라고 기대할 근거는 없습니다. (출처: [모델 간 특징 비교 방법](https://transformer-circuits.pub/2023/monosemantic-features/index.html#phenomenology-universality))

처음의 숫자열로 돌아가면, 대문자라는 이름을 검토하는 방법이 두 가지 생겼습니다. 처음 보는 글에서 언제 그 특징이 켜질지 맞혀 보고, 그 특징을 직접 켜서 뒤에 나오는 글이 어떻게 달라지는지 관찰하는 겁니다. 두 결과가 같은 설명을 지지한다면 숫자 뒤에 영어가 나온 사례 한 건보다 훨씬 설득력이 있겠죠. (출처: [Anthropic의 해석 평가와 생성 실험](https://www.anthropic.com/research/decomposing-language-models-into-understandable-components))
