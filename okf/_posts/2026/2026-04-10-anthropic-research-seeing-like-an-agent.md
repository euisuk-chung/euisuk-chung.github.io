---
type: "Guide"
title: "[Anthropic][Agents] (26.04.10) Claude Code 팀이 할 일 목록을 Task 도구로 바꾼 이유"
description: "혼자 일할 때는 무엇을 마쳤는지만 알아도 되지만 여럿이 일할 때는 누가 다음 일을 시작할 수 있는지도 알아야 합니다."
date: "2026-04-10"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.dev/blog/seeing-like-an-agent/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-2b654ab1722c364faca85b6e"
    resource: "https://claude.dev/blog/seeing-like-an-agent/"
    title: "Seeing like an agent: how we design tools in Claude Code"
    last_modified: "2026-09-24"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-seeing-like-an-agent/cover.jpg"
---

혼자 일할 때는 무엇을 마쳤는지만 알아도 되지만 여럿이 일할 때는 누가 다음 일을 시작할 수 있는지도 알아야 합니다.

Claude Code 팀은 모델이 진행 상황을 놓치지 않게 하던 TodoWrite에서 에이전트끼리 작업을 조율하는 Task 도구로 옮긴 과정을 설명합니다. (출처: [Claude 원문](https://claude.dev/blog/seeing-like-an-agent/))

## 완료 표시만으로 부족한 순간

API 응답 형식이 확정될 때까지 화면 구현이 기다려야 한다면 두 작업의 의존 관계를 표시합니다. 새로 들어온 에이전트가 목록만 읽고 지금 착수할 수 있는 일을 찾는지 보면 도구가 제공할 정보가 분명해집니다.

**이어서 읽기** · [여러 에이전트가 협업하는 다섯 가지 구조](https://euisuk-chung.github.io/2026/04/10/anthropic-research-multi-agent-coordination-patterns/)
