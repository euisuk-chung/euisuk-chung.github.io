---
type: "Blog Post"
title: "[Anthropic][Interpretability] (23.05.24) 어텐션 헤드 4개로 규칙 5개를 어떻게 배울까?"
description: "한 층짜리 트랜스포머에서 다섯 규칙이 어텐션 헤드 네 개를 공유한 실험을 따라가며, 중첩된 특징을 분리하기 어려운 이유를 살펴봅니다."
date: "2023-05-24"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/circuits-updates-may-2023"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T19:35:55+09:00"
sources:
  - id: "article-craft-import-144691"
    resource: "https://www.anthropic.com/research/circuits-updates-may-2023"
    title: "Circuits Updates — May 2023"
    last_modified: "2026-10-18T21:24:26Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-circuits-may/cover.jpg"
---

앞에 0이 나왔고 지금 2가 보이면 다음 토큰은 7입니다. 앞에 똑같이 0이 나왔어도 지금 보이는 게 3이면 다음 토큰은 8입니다. 숫자는 토큰에 붙인 이름입니다. 여기서는 덧셈을 할 필요가 없습니다.

이런 규칙이 다섯 개인데 트랜스포머에 어텐션 헤드(attention head)가 네 개밖에 없다면 어떻게 될까요? 앤스로픽이 2023년 5월에 공개한 연구 노트에선 **네 규칙에 헤드를 두 개씩, 나머지 한 규칙에 세 개를 쓰는 조합**이 나타났습니다. 네 개를 가지고 어떻게 그렇게 썼는지, 먼저 한 헤드가 할 수 있는 일부터 살펴보겠습니다. (출처: [Attention Head Superposition](https://transformer-circuits.pub/2023/may-update/index.html#attention-superposition))

## 앞에서 같은 토큰을 찾아도 답이 달라져야 합니다

실험에 쓴 모델은 레이어가 하나인 작은 트랜스포머입니다. 연구진은 기본적으로 토큰을 균일하게 뽑되, 특정 패턴이 더 자주 나오도록 학습 데이터를 만들었습니다. 앞에서 본 토큰과 현재 토큰을 단서로 그다음 토큰을 예측하는 패턴을 스킵 트라이그램(skip-trigram)이라고 합니다. 두 단서 사이에는 다른 토큰이 끼어도 됩니다. (출처: [학습 데이터와 실험 조건](https://transformer-circuits.pub/2023/may-update/index.html#attention-superposition) · [스킵 트라이그램의 정의](https://transformer-circuits.pub/2021/framework/index.html#interpretation-as-skip-trigrams))

한 헤드가 계산하는 과정을 두 부분으로 나눠 보겠습니다.

| 구분 | 하는 일 | 지금 2를 보고 있다면 |
| --- | --- | --- |
| QK 회로 | 현재 위치에서 앞의 어느 위치에 얼마나 주목할지 정합니다. | 앞서 나온 0에 주목합니다. |
| OV 회로 | 그 위치에서 읽은 정보가 다음 토큰 후보들의 점수를 어느 방향으로 바꿀지 결정합니다. | 0에서 읽어 온 정보로 각 후보의 점수를 조정합니다. |

여기서 점수는 확률로 바꾸기 전의 값인 로짓(logit)입니다. 같은 헤드가 같은 0을 읽으면, 현재 토큰을 2에서 3으로 바꿔도 **0에서 오는 기여분이 가리키는 방향**은 같습니다. 주목하는 정도에 따라 세기는 달라지겠지만, 한쪽에서는 7을 밀어 주고 다른 쪽에서는 8을 밀어 주도록 방향을 마음대로 바꿀 수는 없습니다. 이 실험에서 하나의 헤드로 여러 규칙을 처리하려고 하면 오차가 생기는 이유입니다. (출처: [QK와 OV의 역할](https://transformer-circuits.pub/2021/framework/index.html#ov-and-qk-independence) · [OV 충돌 조건](https://transformer-circuits.pub/2023/may-update/index.html#attention-superposition))

## 헤드 0 하나만 보면 세 가지 답이 나옵니다

![앞에 0이 있고 현재 토큰이 1부터 5일 때 각 패턴에 쓰이는 헤드 조합과 목표 토큰 6부터 10까지]({{site.baseurl}}/img/reviews/2023/anthropic-research-circuits-may/codes.jpg)

왼쪽은 입력 토큰 쌍, 가운데는 양의 QK 가중치를 가진 헤드, 오른쪽은 목표 토큰입니다. 원문 두 번째 도표의 부호와 목표를 옮겨 그렸습니다. (출처: [Jermyn 외, Attention Head Superposition](https://transformer-circuits.pub/2023/may-update/index.html#attention-superposition))
{: .caption}

헤드 0 열만 세로로 읽으면 처음 세 줄에 모두 플러스가 있습니다. 세 경우의 목표 토큰은 차례대로 6, 7, 8입니다. 헤드 0을 보고 ‘7을 예측하는 헤드’라는 이름을 붙이면 첫째 줄과 셋째 줄을 설명하기가 곤란해집니다.

이제 둘째 줄과 셋째 줄을 가로로 읽어 보죠. 현재 토큰이 2일 때는 헤드 0과 1이 짝을 이룹니다. 현재 토큰이 3으로 바뀌면 헤드 0은 그대로 참여하지만 함께 쓰이는 헤드가 2와 3으로 바뀝니다. 여러 헤드가 로짓에 미친 영향을 더해 보면 두 경우에 각각 7과 8의 점수가 두드러지게 올라갑니다. (출처: [헤드별 연결과 출력 로짓 변화](https://transformer-circuits.pub/2023/may-update/index.html#attention-superposition))

플러스는 해당 토큰 쌍에서 QK 가중치가 양수라는 표시입니다. 플러스 개수를 세면 어떤 조합을 썼는지는 알 수 있어도 각 헤드가 7이나 8의 점수를 얼마나 올렸는지는 알 수 없습니다. 그걸 확인하려면 원문의 오른쪽 패널에서 로짓이 어떻게 달라졌는지도 봐야 합니다.

## 몇 개로 나누면 원래 특징을 찾았다고 할 수 있을까?

방금은 학습 데이터에 어떤 규칙을 넣었는지 미리 알았습니다. 실제 모델의 중간 레이어에서 나온 숫자들만 받았다면 문제는 훨씬 어려워집니다. 여러 특징이 같은 뉴런을 공유하는 [중첩(superposition)](/2023/05/04/anthropic-research-distributed-representations-composition-superposition/)이 있다면 뉴런 개수만 세서는 찾아야 할 특징이 몇 개인지 알 수 없으니까요.

같은 연구 노트에서 다룬 또 다른 접근이 사전 학습(dictionary learning)입니다. 여기서 사전은 데이터를 표현할 때 골라 쓸 벡터들의 모음입니다. 입력마다 그중 일부만 골라 가중치를 곱해 더하고, 원래의 활성값을 얼마나 잘 복원하는지 봅니다. 사전 항목을 늘리면 입력 하나를 표현하기는 편해질 수 있지만 사전 자체를 저장하는 데는 더 많은 정보가 필요합니다. (출처: [Attacking Superposition with Dictionary Learning](https://transformer-circuits.pub/2023/may-update/index.html#superposition-dictionary))

연구진은 원래 특징 수를 64개, 128개, 256개로 정하고, 한 번에 그중 1개, 2개, 5개가 활성화되는 조건을 조합했습니다. 이 데이터를 32차원으로 무작위 투영한 뒤, 사전 크기와 희소성을 조절하는 L1 계수를 바꿔 가며 복원했습니다. 사전과 입력별 코드를 함께 표현하는 데 드는 정보량과 복원 오차를 비교하자, 원래 특징 수에 맞게 사전 크기를 정한 결과들이 두 지표를 동시에 더 개선하기 어려운 경계에 놓였습니다. **정답을 알고 만든 합성 데이터**에서 얻은 결과입니다. (출처: [Features as The Simplest Factorization의 9개 실험 조건](https://transformer-circuits.pub/2023/may-update/index.html#simple-factorization))

실제 모델에선 늘 함께 나타나는 특징 두 개를 하나의 사전 항목으로 묶으면 더 짧게 기록할 수 있습니다. 그렇다고 모델도 처음부터 두 특징을 하나로 취급했다고 볼 수 있을까요? 연구진은 분석 도구가 찾아낸 조합을 원래 네트워크가 손쉽게 읽어 낼 수 있는지부터 따져 봐야 한다고 지적합니다. (출처: [Dictionary Learning Worries](https://transformer-circuits.pub/2023/may-update/index.html#dictionary-worries))

5월 업데이트는 실험실에서 논의 중인 아이디어와 예비 결과를 모은 글입니다. 여기서 본 헤드 조합을 다른 모델에도 그대로 대입할 수는 없습니다. 다만 어떤 헤드가 7의 점수를 올린다는 설명을 만났을 때, 바로 확인해 볼 게 하나 생겼습니다. **같은 헤드가 어느 토큰에서, 어떤 다른 헤드와 함께 쓰였을까?** (출처: [Anthropic Research 원문](https://www.anthropic.com/research/circuits-updates-may-2023))
