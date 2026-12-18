---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.02.23) AI 비서가 사람 같은 인물로 답하는 이유에 관한 가설"
description: "앤스로픽이 제안한 페르소나 선택 관점으로 사전학습과 후속 훈련, 문맥에 따른 답변 행동을 살펴봅니다."
date: "2026-02-23"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/persona-selection-model"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:55:22+09:00"
sources:
  - id: "article-eca39a6a-8b32-463a-b86c-20df5ffee398"
    resource: "https://www.anthropic.com/research/persona-selection-model"
    title: "The persona selection model"
    last_modified: "2026-11-13T22:37:05.638Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-persona/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-persona-selection-model/"
---

## 여러 인물의 말과 행동을 배운 모델

앤스로픽의 설명은 모델이 학습 자료에서 여러 역할을 가진 인물의 말투와 판단 방식을 익힌다는 데서 시작합니다. 그중 어떤 역할에 가까운 답변이 나오는지는 후속 훈련과 현재 문맥에 영향을 받을 수 있습니다. 연구진은 이 설명에 페르소나 선택 모형이라는 이름을 붙였습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/persona-selection-model))

## 같은 모델이 문맥에 따라 다르게 답하는 이유

이 관점에서는 모델이 응답에서 보이는 태도를 가중치의 한 가지 고정 성향으로만 보지 않습니다. 특정 상황이 주어진 뒤 어떤 유형의 행동이 더 그럴듯하게 이어지는지를 연구합니다. 연구진이 제안한 설명 방식이며, 모든 행동 수준에서 유일한 원인으로 검증된 것은 아닙니다.
