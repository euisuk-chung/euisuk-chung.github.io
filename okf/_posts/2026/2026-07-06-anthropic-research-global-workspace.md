---
type: "Blog Post"
title: "[Anthropic][Interpretability] (26.07.06) 언어 모델 내부의 공용 작업 공간 J-space"
description: "자코비안으로 찾은 모델 내부 표현이 자기 보고와 여러 단계 추론에 어떻게 관여하는지 정리합니다."
date: "2026-07-06"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/global-workspace"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-7ee0a713-64db-448d-bb75-e83e3fef20dd"
    resource: "https://www.anthropic.com/research/global-workspace"
    title: "A global workspace in language models"
    last_modified: "2026-11-13T22:37:05.615Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-jspace/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-global-workspace/"
---

스포츠 종목 하나를 떠올리고 한 단어로 답해 달라고 하자 Claude Sonnet 4.5는 축구(Soccer)를 골랐습니다. 연구진이 같은 질문을 다시 줬을 때는 럭비(Rugby)라고 답했습니다. 질문에는 럭비라는 말이 없었습니다. 두 번째에는 답을 내기 전에 모델 내부에서 축구와 연결된 신호를 럭비와 연결된 신호로 바꿨습니다. (출처: [앤스로픽의 연구 소개](https://www.anthropic.com/research/global-workspace) · [논문 그림 6의 종목 교체 실험](https://transformer-circuits.pub/2026/workspace/index.html#fig-fig-verbal-report))

답을 말하기 직전에 모델 안에서 축구라는 단서를 읽는 것만으로는 그 단서가 답을 정하는 데 쓰였는지 알기 어렵습니다. 전광판에 점수가 바뀐다고 경기 결과가 달라지지는 않으니까요. 이 실험의 묘미는 연구진이 전광판에 해당할 수도 있는 신호에 직접 손을 댔다는 데 있습니다.

## 다음에 무엇을 말할 수 있는지 단서가 되는 표현

모델의 각 층을 지나는 정보는 긴 숫자 벡터로 표현됩니다. 이 벡터를 조금 바꿀 때 출력 후보마다 점수가 얼마나 민감하게 변하는지 모아 놓은 행렬이 **자코비안(Jacobian)**입니다. 연구진은 여러 문맥과 토큰 위치에서 자코비안을 구해 평균을 냈습니다. 그 결과를 이용해 층별 활성값을 어휘별 점수로 읽는 방법을 자코비안 렌즈(J-lens)라고 부릅니다. (출처: [논문 그림 4의 계산 과정](https://transformer-circuits.pub/2026/workspace/index.html#fig-jlens-schematic) · [렌즈 점수를 해석하는 법](https://transformer-circuits.pub/2026/workspace/index.html#methods-interp))

이 방법으로 찾은 방향들이 이루는 공간이 **J-space**입니다. 여기서 점수가 높은 단어를 모델이 바로 다음에 출력한다는 보장은 없습니다. 어떤 문제를 풀 때 중간에만 필요하고 답에는 쓰지 않는 단어도 보입니다. (출처: [J-space 정의](https://transformer-circuits.pub/2026/workspace/index.html#methods-jspace) · [여러 층에서 관찰한 예시](https://www.anthropic.com/research/global-workspace#how-we-found-the-j-space))

## 특정 표현을 바꾸고 결과를 비교했습니다

종목을 고르는 실험에서는 답을 내기 직전의 내부 활동을 읽었을 때 Soccer가 두드러졌습니다. 연구진은 활성 벡터에서 Soccer 방향의 성분을 빼고, 같은 크기만큼 Rugby 방향의 성분을 더했습니다.

![Soccer 방향 성분을 같은 크기의 Rugby 방향 성분으로 바꾸자 답도 Soccer에서 Rugby로 바뀌었다](/img/reviews/2026/anthropic-research-jspace/swap.png)

논문 그림 6의 왼쪽 패널에서 내부 표현과 출력만 추려 다시 그렸습니다. (출처: [Sonnet 4.5 개입 전후 비교](https://transformer-circuits.pub/2026/workspace/index.html#fig-fig-verbal-report))
{: .caption}

가령 럭비가 원래 두 번째 후보였다면 작은 변화에도 답이 뒤집혔을지 모릅니다. 연구진은 스포츠를 포함한 14개 범주로 실험을 넓히면서 각 질문에서 원래 출력 순위가 10위 안에 들었던 후보를 제외했습니다. 남은 후보 중 같은 범주에 속하는 단어를 무작위로 골라 교체하고, 그 단어가 출력 순위에서 얼마나 올라오는지 확인했습니다. (출처: [교체 후보를 고른 기준과 순위 변화](https://transformer-circuits.pub/2026/workspace/index.html#ws-report))

## 질문에도 답에도 없는 거미

거미줄을 치는 동물의 다리는 몇 개일까요? 한국어로 옮기면 ‘거미줄’에 이미 ‘거미’가 들어 있습니다. 그런데 원문의 영어 단서는 ‘spins webs’입니다. 질문에도, 답인 숫자 8에도 spider라는 단어가 없습니다.

중간 층에서 spider 신호가 나타났을 때 연구진은 이 성분을 ant로 바꿨습니다. 그러자 출력 1위가 8에서 개미의 다리 수인 6으로 바뀌었습니다. 연구진이 손댄 건 동물에 해당하는 표현이고, 달라진 답은 숫자였습니다. (출처: [논문 그림 13의 다리 수 실험](https://transformer-circuits.pub/2026/workspace/index.html#fig-latent-patching))

![두 단계 질문 50개에서 교체한 개념에 맞는 답이 1위가 된 비율은 Haiku 4.5에서 54%, Sonnet 4.5와 Opus 4.5에서 각각 70%](/img/reviews/2026/anthropic-research-jspace/rate.png)

논문 그림 15 왼쪽의 교체 성공률입니다. 거미 문제라면 6이 1위에 올랐을 때 성공으로 셉니다. (출처: [모델별 개입 결과](https://transformer-circuits.pub/2026/workspace/index.html#fig-multihop-swap-success))
{: .caption}

이 비율은 원래 문제의 정답률과 구별해야 합니다. 연구진은 중간 개념을 아는 두 단계 사실 질문 50개를 준비하고, 중간 개념을 같은 범주 안에서 무작위로 바꿨습니다. Sonnet 4.5와 Opus 4.5의 70%는 바꿔 넣은 개념에 맞는 답이 출력 확률 1위가 된 비율입니다.

## ‘공용’이라는 이름이 붙은 이유

프랑스의 수도를 물을 때 필요한 국가 정보는 프랑스의 화폐를 물을 때도 쓸 수 있습니다. 연구진은 수도, 언어, 대륙, 화폐를 각각 묻는 질문 네 개를 준비하고 매번 같은 방식으로 France 방향을 China 방향으로 바꿨습니다.

![국가 표현을 프랑스에서 중국으로 교체하면 수도는 베이징, 언어는 중국어, 대륙은 아시아, 화폐는 위안으로 바뀌었다](/img/reviews/2026/anthropic-research-jspace/country.png)

논문 그림 18의 네 질문과 답을 한국어로 옮겼습니다. (출처: [국가 표현을 공유하는 네 과제](https://transformer-circuits.pub/2026/workspace/index.html#fig-fig-flex-gen-example) · [연구진의 해설](https://www.anthropic.com/research/global-workspace#claude-thinks-in-its-j-space))
{: .caption}

수도를 묻는 질문에서는 파리가 베이징으로, 화폐를 묻는 질문에서는 유로가 위안으로 바뀌었습니다. 한 가지 표현을 바꿨을 때 여러 계산이 그 정보를 각자 필요한 방식으로 쓴다는 점이 공용 작업 공간이라는 해석을 뒷받침합니다.

다만 프랑스 사례처럼 매번 성공하지는 않았습니다. 국가, 월, 동물, 수를 나타내는 말에 각각 네 가지 질문 틀을 적용했습니다. 각 틀에서 원래 개념 네 가지와 그 개념을 대신할 다른 세 가지를 짝지으면 12쌍, 모두 192가지 조합이 됩니다. 기본 강도에서는 76건, 기존 성분을 빼고 새 성분을 넣는 강도를 두 배로 높였을 때는 101건에서 목표한 답이 1위가 됐습니다. (출처: [논문 그림 19의 192가지 조합과 교체 강도](https://transformer-circuits.pub/2026/workspace/index.html#fig-fig-flex-gen-summary))

## 스페인어라고 말하는 일과 스페인어로 쓰는 일

연구진은 스페인어 지문을 보여 주고 모델 내부에서 스페인어 표현을 프랑스어 표현으로 바꿨습니다. 무슨 언어인지 묻자 프랑스어라고 답했고, 해당 언어로 글을 쓴 작가를 묻자 가르시아 마르케스 대신 빅토르 위고를 골랐습니다. 그런데 지문을 그대로 이어 쓰게 했을 때는 여전히 스페인어로 썼습니다.

![언어 이름과 작가 이름은 달라졌지만 이어 쓴 글의 언어는 스페인어로 유지됐다](/img/reviews/2026/anthropic-research-jspace/spanish.png)

논문 그림 20에서 같은 지문을 쓴 세 과제를 비교했습니다. 마지막 행은 문장의 언어만 비교합니다. (출처: [언어 표현 교체와 이어 쓰기](https://transformer-circuits.pub/2026/workspace/index.html#fig-flex-auto-panels))
{: .caption}

연구진은 특정 층 구간의 각 토큰 위치에서 강하게 활성화된 J-lens 방향 10개를 골라 해당 성분을 제거하는 실험도 했습니다. 원래 출력 후보 상위 10개에 해당하는 토큰은 제거 대상에서 뺐습니다. 강하게 제거한 조건에서도 감정 분류나 지문에서 답을 찾는 과제는 성능이 대체로 유지됐지만, 두 단계 추론과 요약 성능은 크게 떨어졌습니다. (출처: [제거 조건과 대조군](https://transformer-circuits.pub/2026/workspace/index.html#j-ablation-capabilities) · [그림 24 과제별 성능](https://transformer-circuits.pub/2026/workspace/index.html#fig-ablation-bars))

모델이 스페인어라고 답하는 데 쓴 정보와 스페인어 문장을 이어 쓰는 데 쓴 정보는 같은 개입에 다르게 반응했습니다. 그래서 내부 신호를 읽었을 때 다음에 물어볼 만한 질문은 ‘이 정보가 어느 작업에 쓰였을까’입니다. 정보를 여러 작업에서 꺼내 쓴다는 관찰만으로 모델이 무언가를 주관적으로 경험하는지까지 판단할 수는 없습니다. (출처: [연구진이 구분한 정보 접근과 주관적 경험](https://www.anthropic.com/research/global-workspace#what-about-consciousness))
