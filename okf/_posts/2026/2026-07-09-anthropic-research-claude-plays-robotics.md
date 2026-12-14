---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.07.09) 언어 모델이 로봇을 어느 층에서 제어할 때 잘 작동할까"
description: "앤스로픽의 로봇 평가에서 관절 직접 제어와 학습된 제어기를 사용하는 방식의 차이를 살펴봅니다."
date: "2026-07-09"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-plays-robotics"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-ee18f994-1ff7-4275-abb6-459121e24375"
    resource: "https://www.anthropic.com/research/claude-plays-robotics"
    title: "Claude plays robotics"
    last_modified: "2026-10-23T20:56:34Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-plays-robotics/"
---

## 판단을 어느 층에 맡기는지가 중요합니다

연구진은 균형을 잡는 고전 제어, 이동과 방향 잡기, 로봇 팔로 물건을 옮기는 과제를 비교했습니다. 모델이 관절 동작을 직접 지정하는 방식과, 이미 학습된 제어기가 몸의 움직임을 처리하고 모델은 상위 지시를 하는 방식을 평가했습니다.

## 언어 모델과 제어기의 역할을 나눴을 때

직접 제어에서는 실패가 많았지만 낮은 층의 동작을 전용 제어기에 맡기면 모델이 일부 탐색이나 조작 작업을 수행했습니다. 이 결과는 로봇 몸체와 입력, 제어 도구가 달라지면 모델 역량도 다르게 드러남을 보여 줍니다. 물리 공간에 적용할 때는 움직임에 대한 책임과 개입 시점을 각각 정해 검증해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/claude-plays-robotics)
