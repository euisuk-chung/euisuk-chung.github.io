---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.03.25) Claude Code 자동 모드에서 실행 전 검사는 어떻게 작동하나"
description: "실행 전 행동을 심사하는 Claude Code 자동 모드의 구조와 정상 행동 차단·위험 행동 통과 비율을 비교합니다."
date: "2026-03-25"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-code-auto-mode"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-0ec4d93d-4448-4c63-a754-c98f04b900da"
    resource: "https://www.anthropic.com/research/claude-code-auto-mode"
    title: "How we built Claude Code auto mode: a safer way to skip permissions"
    last_modified: "2026-11-13T22:37:05.589Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-code-auto-mode/"
---

## 모든 행동을 묻는 방식에서 생기는 피로

명령을 실행하고 파일을 바꿀 때마다 사용자가 승인하면 권한을 직접 확인할 수 있습니다. 반복 확인이 늘면 요청의 차이를 살피지 않고 누르기 쉬워집니다. 자동 모드는 일상적인 도구 호출을 분류기가 먼저 심사하고, 위임 범위를 벗어난 위험 행동을 실행 전에 차단하는 방식입니다.

## 차단율과 놓친 위험을 같이 봅니다

빠른 첫 단계 검사에 더 세밀한 두 번째 판단을 붙였습니다. 내부 일반 호출 10,000건에서 정상 행동을 막는 비율이 첫 단계의 8.5%에서 전체 방식의 0.4%로 낮아졌습니다. 실제 위험 제안 사례 52건에서는 전체 방식이 약 17%를 통과시켰습니다. 정상 작업의 마찰을 줄이는 효과와 위험을 걸러내지 못한 비율이 함께 존재합니다. 중요한 인프라에서는 실행 환경의 접근 한계와 사용자가 개입할 절차를 별도로 검토해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/claude-code-auto-mode)
