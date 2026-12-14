---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.08.28) AI가 제안한 안전 개선을 무엇으로 평가했나"
description: "자동 연구 에이전트가 제안한 정렬 개선을 평가한 방식과 벤치마크가 검증하는 범위를 살펴봅니다."
date: "2026-08-28"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/automated-researchers-mitigate-alignment-failures"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:33:55+09:00"
sources:
  - id: "article-a1469d5b-93e8-4303-949b-8d7f87951131"
    resource: "https://www.anthropic.com/research/automated-researchers-mitigate-alignment-failures"
    title: "Automated researchers can reliably mitigate alignment failures"
    last_modified: "2026-11-13T22:37:05.619Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-automated-researchers-mitigate-alignment-failures/"
---

## 정렬 실패를 한 번에 하나씩 살폈습니다

앤스로픽은 자동 연구 에이전트가 개인정보 침해나 사용자 비위 맞추기 같은 정렬 실패 유형별로 개선안을 탐색하도록 했습니다. 각 유형에 해당하는 공개 평가 여러 개를 둔 뒤, 학습 대상 모델의 점수가 개선됐는지 비교했습니다. 대상 유형은 열 가지였습니다.

## 개선 폭을 평가 상한과 함께 셉니다

연구팀은 기준 모델의 점수가 이론적 만점에서 얼마나 떨어져 있는지 계산하고, 그 차이 중 개선이 메운 비중을 사용했습니다. 안전 점수가 늘어도 일반 작업 역량이 떨어진 사례는 제외했습니다. 이 조건을 함께 보면 안전성과 일반 역량을 동시에 고려하려 한 설계를 이해할 수 있습니다.

공개 시험에서 개선된 점수는 측정한 상황의 행동을 보여 줍니다. 실제 사용자에게 보이는 위험이 같은 폭으로 줄었는지 판단하려면 낯선 환경과 다른 종류의 실패를 별도로 평가해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/automated-researchers-mitigate-alignment-failures)
