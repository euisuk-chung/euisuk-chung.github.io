---
type: "Blog Post"
title: "[Anthropic][Interpretability] (26.04.02) 언어 모델의 감정 관련 표현은 행동에 어떻게 관여할까"
description: "Claude Sonnet 4.5에서 발견한 감정 관련 활성 패턴과 답변 행동에 관한 실험을 정리합니다."
date: "2026-04-02"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/emotion-concepts-function"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-493b04aa-cbd6-4f36-86d1-8cdaab1dd4f3"
    resource: "https://www.anthropic.com/research/emotion-concepts-function"
    title: "Emotion concepts and their function in a large language model"
    last_modified: "2026-11-13T22:37:05.605Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-emotion-concepts-function/"
---

## 대화의 감정 표현과 내부 패턴을 대조했습니다

앤스로픽은 모델이 행복이나 두려움 등 감정 개념을 쓰는 맥락과 내부 활성 패턴이 어떻게 함께 나타나는지 분석했습니다. 연구진은 Claude Sonnet 4.5에서 특정 개념과 함께 나타나는 활성의 방향을 찾아, 비슷한 상황에서 일관되는지 살펴봤습니다.

## 활성에 개입했을 때 행동이 달라졌습니다

연구진은 내부 패턴을 조정해 일부 답변의 행동이 함께 달라졌는지 조사했습니다. 이런 개입은 모델이 학습한 개념이 출력에 어떤 역할을 하는지 살필 수 있게 합니다. 그 개념이 표현되거나 답변에 영향을 준다는 것만으로 모델이 사람처럼 감정을 경험하는지는 판단하기 어렵습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/emotion-concepts-function)
