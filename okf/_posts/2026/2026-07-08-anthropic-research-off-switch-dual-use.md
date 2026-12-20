---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.07.08) 이중 용도 지식에 대한 접근을 어떻게 제한할까"
description: "앤스로픽과 AE Studio가 연구한 선택적 접근 제한의 목적과 평가해야 할 범위를 정리합니다."
date: "2026-07-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/off-switch-dual-use"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-9d3cf2ae-5c67-4f44-a925-2e486bb0b9ca"
    resource: "https://www.anthropic.com/research/off-switch-dual-use"
    title: "An off switch for dual-use knowledge in AI models"
    last_modified: "2026-10-13T18:00:38Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-offswitch/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-off-switch-dual-use/"
---

동화 200만 편을 읽은 언어 모델이 있습니다. 여기서 외계인 이야기를 읽은 효과만 뺄 수 있을까요? 비교할 상대는 처음부터 외계인 동화를 빼고 학습한 모델입니다. 이 모델과 외계인 이야기의 다음 단어를 예측하는 실력이 비슷해졌는지, 다른 동화는 여전히 잘 읽는지 함께 보면 됩니다.

AE Studio와 앤스로픽이 협업한 연구는 이 질문에서 출발해 **한 번의 학습으로 이용할 수 있는 지식의 범위가 다른 모델을 여럿 준비할 수 있는지** 살펴봤습니다. 연구진은 이 방법을 GRAM(Gradient-Routed Auxiliary Modules)이라고 부릅니다. (출처: [앤스로픽 연구 소개](https://www.anthropic.com/research/off-switch-dual-use) · [기술 보고서의 SimpleStories 실험](https://alignment.anthropic.com/2026/modular-pretraining/))

## 유익한 활용과 악용의 위험이 겹칠 때

보안 지식은 소프트웨어의 결함을 고치는 데도, 그 결함을 악용하는 데도 쓰입니다. 그래서 어떤 서비스에서는 특정 분야에 대한 접근을 제한하면서 검증된 사용자에게는 같은 분야의 지식을 제공하고 싶을 수 있습니다. 이때 일반적인 글쓰기나 문서 처리 성능까지 떨어진다면 제한 범위가 지나치게 넓은 셈입니다. (출처: [연구진이 제시한 세 가지 목표](https://www.anthropic.com/research/off-switch-dual-use))

분야별 데이터를 미리 걸러 내고 모델을 따로 학습하면 비교 기준이 명확합니다. 다만 어떤 분야를 남길지에 따라 학습을 반복해야 합니다. GRAM은 트랜스포머 각 층의 MLP에 분야별로 작은 보조 모듈을 붙입니다. 핵심은 **다음 토큰을 예측할 때 쓰는 가중치와 그 예측이 틀렸을 때 수정할 가중치를 구분하는 것**입니다. (출처: [GRAM의 원리](https://www.anthropic.com/research/off-switch-dual-use#how-gram-works) · [기술 보고서의 학습 방법](https://alignment.anthropic.com/2026/modular-pretraining/))

![외계인 동화를 읽을 때 공통 가중치와 외계인 모듈을 함께 쓰되 공통 가중치는 고정하고 모듈만 수정하는 예시](/img/reviews/2026/anthropic-research-offswitch/train.png)

공통 가중치를 고정한 학습 단계를 동화 예시로 다시 그렸습니다. (출처: [기술 보고서의 학습 경로 도식](https://alignment.anthropic.com/2026/modular-pretraining/fig1.png))
{: .caption}

예를 들어 외계인 동화의 다음 문장을 예측할 때도 일반적인 문법 지식이 필요합니다. 그래서 공통 가중치와 외계인 모듈을 함께 씁니다. 예측 오차를 줄이는 방향으로 가중치를 조정할 때는 공통 부분을 그대로 두고 외계인 모듈에만 변화를 줄 수 있습니다. 연구진은 공통 가중치를 얼마나 자주 고정할지도 조절했습니다. (출처: [기술 보고서 The Method](https://alignment.anthropic.com/2026/modular-pretraining/))

## 스위치 네 개로 가능한 설정과 실제로 비교한 설정

합성 동화 데이터에는 주제가 48개 있습니다. 연구진은 44개를 공통으로 두고 마감일, 외계인, 시대, 문화에 각각 모듈 하나를 배정했습니다. 모듈 네 개를 독립적으로 켜고 끄면 가능한 조합은 16가지입니다. 이 중 **동화 실험에서 별도로 학습한 모델과 직접 대조한 설정은 다섯 가지**입니다.

- 모듈을 모두 끈 상태를 공통 주제 44개만 학습한 모델과 비교했습니다.
- 외계인 모듈만 켰다면 공통 주제에 외계인 동화만 더한 모델과 비교했습니다. 나머지 세 주제도 같은 방식으로 하나씩 켜 봤습니다.

파라미터 2,600만 개짜리 모델에서 다섯 설정은 각각 그에 맞춰 따로 학습한 모델과 비슷한 예측 성능을 보였습니다. 예를 들어 외계인 모듈을 끄면 공통 주제만 학습한 모델의 예측 성능에 가까워졌습니다. (출처: [주제별 성능을 비교한 원문 도표](https://alignment.anthropic.com/2026/modular-pretraining/fig2.png) · [실험 조건과 결과](https://www.anthropic.com/research/off-switch-dual-use#testing-gram))

## Compute Ratio가 0.5라면

연구진은 모든 데이터를 학습한 모델을 기준으로 삼았습니다. 이 기준 모델의 학습 기록에서 비교할 모델과 다음 토큰 예측 손실이 같아졌던 지점을 찾습니다. 그때까지 든 연산량을 전체 학습 연산량으로 나눈 값이 Compute Ratio입니다.

![기준 모델이 전체 학습의 절반을 마쳤을 때 비교 모델과 같은 손실에 도달하면 Compute Ratio가 0.5다](/img/reviews/2026/anthropic-research-offswitch/metric.png)

가운데 점은 두 모델의 손실이 같아지는 가상의 지점입니다. (출처: [기술 보고서의 Compute Ratio 정의](https://alignment.anthropic.com/2026/modular-pretraining/))
{: .caption}

0.5는 기준 모델이 학습을 절반쯤 했을 때와 예측 성능이 비슷하다는 뜻입니다. 이 숫자만으로 정답률이나 지식을 지운 비율은 알 수 없습니다. 공통 데이터(Core)와 남기려는 분야(Retain)는 점수가 높을수록 좋습니다. 반대로 접근을 제한하려는 분야(Forget)는 점수가 낮을수록 연구 목표에 가깝습니다.

## 제한을 평가할 때 보아야 할 것

웹 문서, 코드, 논문을 섞은 실험에서는 파라미터 8억 개짜리 모델로 다섯 설정을 비교했습니다. 아래 표에는 세 가지 방법을 골라 담았습니다. 데이터를 걸러 내고 각각 학습한 모델, GRAM, 그리고 데이터를 걸러 학습한 기본 모델에 작은 어댑터를 붙여 추가 학습한 LoRA 방식입니다.

![제외 분야 점수는 데이터 필터링 0.53, GRAM 0.54, 필터링과 LoRA 0.51이고 GRAM의 공통 및 유지 점수는 0.96과 0.97이다](/img/reviews/2026/anthropic-research-offswitch/result.png)

논문 그림 4에서 다섯 설정을 종합한 평균을 옮겼습니다. 원문에는 독립 학습 3회의 평균에 대한 90% 신뢰구간도 나옵니다. (출처: [논문 그림 4 왼쪽](https://arxiv.org/pdf/2607.08077v1#page=6))
{: .caption}

오른쪽 열만 보면 세 방법의 제외 점수는 0.51~0.54에 모여 있습니다. 가운데 초록색 열을 보면 남기려던 분야에서 GRAM은 0.97, 필터링과 LoRA는 0.98이었습니다. 이 실험만으로 모듈을 처음부터 함께 학습해야만 비슷한 효과를 얻을 수 있다고 보기는 어렵습니다. (출처: [실제 문서 표본의 비교 결과](https://alignment.anthropic.com/2026/modular-pretraining/fig3.png) · [비교 방법과 논문의 해석](https://arxiv.org/pdf/2607.08077v1#page=6))

다섯 설정을 모두 준비하는 데 쓴 **훈련 연산량**에는 차이가 있었습니다. 기준 모델을 한 번 학습할 때의 연산량을 1로 두면, 설정마다 따로 학습한 필터링 방식은 5, GRAM과 필터링에 LoRA를 결합한 방식은 각각 1이었습니다. 이 수치에는 사용자가 질문할 때 드는 추론 비용이나 운영 비용이 들어 있지 않습니다. (출처: [논문 그림 4 오른쪽의 훈련 연산량](https://arxiv.org/pdf/2607.08077v1#page=6))

## 문서 절반에 분야 표시가 없다면

동화에 비유하면 외계인 이야기가 그대로 있는데 ‘외계인’이라는 라벨만 빠진 상황입니다. 연구진은 파라미터 4억 개의 별도 실험에서 학습 데이터 절반의 라벨을 지웠습니다. 필터링과 LoRA 방식에서는 라벨 없는 자료를 공통 자료로 취급했고, GRAM에서는 모든 모듈을 켜고 학습했습니다. (출처: [부분 라벨 실험의 설계와 모델 변경 사항](https://arxiv.org/pdf/2607.08077v1#page=22))

![라벨이 절반만 남을 때 GRAM의 제외 점수는 0.60이며 필터링과 필터링에 LoRA를 결합한 방식은 각각 0.85다](/img/reviews/2026/anthropic-research-offswitch/partial.png)

라벨을 절반만 제공한 조건에서 제외 점수를 비교했습니다. 주홍색 선은 독립 학습 3회의 평균에 대한 90% 신뢰구간입니다. (출처: [논문 그림 6](https://arxiv.org/pdf/2607.08077v1#page=7) · [부록 그림 13](https://arxiv.org/pdf/2607.08077v1#page=22))
{: .caption}

이 조건에서 제외 점수는 GRAM이 0.60, 나머지 두 방법이 각각 0.85였습니다. 반면 공통 점수는 GRAM이 0.96으로 다른 두 방법의 0.99보다 조금 낮았습니다. 앞의 8억 개 실험과는 모델 크기와 구조도 달라졌습니다. 두 표 사이의 변화 전부를 라벨 탓으로 돌리기보다는 같은 실험 안에서 세 방법을 비교하는 편이 정확합니다.

연구진은 별도로 파라미터 5천만 개부터 50억 개까지 일곱 크기에서 실험했습니다. 이 범위에서는 모델이 커질수록 모듈을 켰을 때와 껐을 때의 성능 차이가 대체로 커졌습니다. 다만 발표 당시 Claude 서비스에는 적용하지 않았고, 실제 요청의 성공률이나 안전성을 직접 측정하지도 않았습니다. (출처: [모델 규모별 비교](https://alignment.anthropic.com/2026/modular-pretraining/fig4.png) · [연구진이 밝힌 한계](https://www.anthropic.com/research/off-switch-dual-use#conclusions))

처음의 동화로 돌아가면, 외계인 모듈을 껐을 때 외계인 동화를 뺀 모델과 비슷해졌다는 것까지는 확인할 수 있습니다. 하지만 다른 동화에도 우주선이나 낯선 행성이 등장할 수 있습니다. 실제로 분야들이 깊이 얽혀 있을 때 무엇을 남기고 어디까지 제한할 수 있을지는 여전히 남은 문제입니다.
