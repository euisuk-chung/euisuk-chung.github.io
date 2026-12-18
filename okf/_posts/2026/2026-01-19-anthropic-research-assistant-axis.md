---
type: "Blog Post"
title: "[Anthropic][Interpretability] (26.01.19) AI 비서의 말투와 행동이 흔들릴 때 내부에서 무엇이 바뀌나"
description: "공개 가중치 모델 세 종에서 비서 역할을 나타내는 활성 방향과 그 안정화 실험을 살펴봅니다."
date: "2026-01-19"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/assistant-axis"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:01:26+09:00"
sources:
  - id: "article-0129d4fa-9536-4253-91a7-e939655b03bb"
    resource: "https://www.anthropic.com/research/assistant-axis"
    title: "The assistant axis: situating and stabilizing the character of large language models"
    last_modified: "2026-10-09T16:59:08Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-axis/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-assistant-axis/"
---

모델이 비서처럼 응답할 때 내부의 활성 패턴에서 그 역할을 구별할 수 있을까요? 연구진은 Gemma 2 27B, Qwen 3 32B, Llama 3.3 70B에 275가지 인물 유형을 부여하고, 각 역할로 응답할 때 내부 활성값이 어떻게 달라지는지 비교했습니다.

## 가장 크게 달라지는 방향

연구진은 역할마다 응답 중인 모델의 활성을 모아 벡터로 나타냈습니다. 비서와 다른 역할 간 평균 활성 차이를 나타내는 방향은 이 역할 공간의 첫 번째 주성분과 가까웠습니다. 분석가, 평가자, 컨설턴트 같은 유형은 비서 쪽에 가까웠습니다. 세 모델에서 비슷한 구조가 관측됐고, 연구진은 이 방향을 Assistant Axis라고 불렀습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/assistant-axis))

## 대화 중의 변화를 읽는 방법

이 방향으로 현재 활성 상태를 투영하면 대화가 이어지면서 모델이 비서 역할에서 멀어지는 양상을 볼 수 있습니다. 연구진은 역할이 크게 흔들리는 방향을 제한하는 방어적 개입도 시험했고, 일부 조건에서 행동을 안정화할 수 있었다고 보고했습니다. 관측 대상은 세 공개 모델과 연구에서 구성한 역할들입니다. 이 축 하나로 비서 역할의 모든 차이를 설명할 수 있는지는 추가 검증이 필요합니다.
