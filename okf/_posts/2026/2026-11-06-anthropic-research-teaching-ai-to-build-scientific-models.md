---
type: "Blog Post"
title: "[Anthropic][Science] (26.11.06) 데이터를 설명하는 과학 모형을 AI와 어떻게 만들까"
description: "신경세포 모형을 예로 과학 모형의 구조 선택, 매개변수 추정, 결과 해석에 AI를 쓰는 차이를 살펴봅니다."
date: "2026-11-06"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/teaching-ai-to-build-scientific-models"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "f054fe5d-6c88-4d05-8742-94921ebef9f3"
    resource: "https://www.anthropic.com/research/teaching-ai-to-build-scientific-models"
    title: "Teaching AI to build scientific models"
    last_modified: "2026-11-07T23:12:43Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-teaching-ai-to-build-scientific-models/"
---

## 파라미터 하나로 설명이 끝나지는 않습니다

측정된 신경세포의 전압을 모형이 잘 따라간다고 해서, 그 데이터를 설명하는 설정이 하나로 정해지는 것은 아닙니다. 나트륨과 칼륨 이온 통로에 관한 설정을 다르게 조합해도 비슷한 전압 곡선이 나올 수 있습니다. 글은 모형이 관측값에 맞는지와 어떤 설명이 맞는지를 구분하는 데서 시작합니다.

## 여러 설명을 함께 남기는 방법

베이즈 추론은 관측값에 잘 맞고 기존 지식과 들어맞는 매개변수 설정에 더 높은 가능성을 줍니다. 복잡한 모형에서 매번 계산하기 어렵다면, 여러 설정으로 시뮬레이션해 설정과 출력의 쌍을 먼저 만든 뒤, 출력이 주어졌을 때 어떤 설정들이 가능했는지를 추정하는 신경망을 학습할 수 있습니다. 이것이 글에서 든 시뮬레이션 기반 추론의 핵심입니다. 시뮬레이터가 표현한 가정 안에서의 답이라는 점도 함께 읽어야 합니다.

## 구조를 짜는 일과 해석하는 일

연구자는 무엇을 포함할지 정한 뒤 데이터를 바탕으로 설정을 좁히고, 마지막으로 모형이 왜 그렇게 움직이는지 해석합니다. 해석이 관측이나 기초 지식과 맞지 않으면 앞 단계로 돌아갑니다. AI가 계산을 빠르게 하더라도 선택한 모형의 구조, 관측하지 않은 상황에서의 예측, 실험으로 확인할 수 있는 설명은 따로 검토해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models)
