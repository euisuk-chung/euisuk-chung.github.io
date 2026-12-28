---
type: "Guide"
title: "[Anthropic][Best practices] (26.04.02) 에이전트 실행 환경에서 덜어낼 것과 남겨 둘 것"
description: "모델이 좋아졌는데 과거에 추가했던 보조 절차가 매번 그대로 실행되면 오히려 시간이 늘 수 있습니다."
date: "2026-04-02"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/harnessing-claudes-intelligence"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-4bd4f467e5f14f910cc4c15e"
    resource: "https://claude.com/resources/articles/harnessing-claudes-intelligence"
    title: "Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-harnessing-claudes-intelligence/cover.jpg"
---

모델이 좋아졌는데 과거에 추가했던 보조 절차가 매번 그대로 실행되면 오히려 시간이 늘 수 있습니다.

Anthropic은 모델에 익숙한 도구를 쓰고, 모델이 직접 조정할 수 있는 절차를 줄여 나가며, 비용과 권한 같은 제약은 실행 환경에서 관리하라고 제안합니다. (출처: [Claude 원문](https://claude.com/resources/articles/harnessing-claudes-intelligence))

## 검색 순서를 고정한 코드를 빼 본다면

같은 질문 묶음에 고정 순서와 자유 탐색을 적용합니다. 정답률과 호출 수가 유지되면 순서를 강제하는 코드를 덜어낼 근거가 생깁니다. 최대 비용과 접근 가능한 자료의 범위는 두 실험 모두 동일하게 둡니다.

**이어서 읽기** · [매번 같은 검증을 시키면 에이전트 비용은 얼마나 늘어날까](https://euisuk-chung.github.io/2026/12/08/anthropic-research-unhobbling-agent-harnesses/)
