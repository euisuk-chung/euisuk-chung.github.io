---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.05.07) 개방형 정렬 평가 도구 Petri의 운영 주체가 바뀌다"
description: "앤스로픽이 Petri의 개발을 Meridian Labs에 이관하며 소개한 평가 구조와 세 번째 버전의 변경을 살펴봅니다."
date: "2026-05-07"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/donating-open-source-petri"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-874b9ebd-0904-4fac-a07f-d62d8943484e"
    resource: "https://www.anthropic.com/research/donating-open-source-petri"
    title: "Donating our open-source alignment tool"
    last_modified: "2026-10-13T17:54:11Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-donating-open-source-petri/"
---

## 평가 대화와 채점을 분리했습니다

Petri는 모델에 가상의 상황을 제시해 행동을 평가하는 공개 도구입니다. 한 모델이 감사자 역할로 상황을 진행하고, 평가 대상 모델이 대답합니다. 별도의 채점 모델이 대화에서 과도한 동조나 해로운 요청에 대한 협조처럼 정해 둔 행동이 나타났는지 평가합니다.

## 더 현실적인 구성과 독립 운영

Petri 3.0은 감사자와 대상 모델을 별도 구성 요소로 바꾸고, 실제 배포에서 쓰는 시스템 지시와 주변 프로그램에 가까운 환경에서 시험할 수 있도록 했습니다. 특정 행동을 자세히 비교할 때는 Bloom과 연결할 수 있습니다. 앤스로픽은 도구 개발을 비영리 AI 평가 기관 Meridian Labs로 이관했습니다. 외부에서 다시 실행하기 쉬워지는 것과 채점 자체가 얼마나 신뢰할 만한지는 별도로 평가해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/donating-open-source-petri)
