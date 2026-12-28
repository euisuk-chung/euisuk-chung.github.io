---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.05.28) Bun을 Zig에서 Rust로 옮기며 동적 워크플로를 쓴 사례"
description: "큰 코드베이스를 한 번에 옮길 때 무엇을 기준으로 이전이 끝났다고 할 수 있을까요?"
date: "2026-05-28"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-4a73174658fec6c86628d447"
    resource: "https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code"
    title: "Introducing dynamic workflows in Claude Code"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-introducing-dynamic-workflows-in-claude-code/cover.jpg"
---

큰 코드베이스를 한 번에 옮길 때 무엇을 기준으로 이전이 끝났다고 할 수 있을까요?

Anthropic은 Jarred Sumner가 동적 워크플로로 Bun을 Zig에서 Rust로 옮긴 사례를 소개합니다. 약 75만 줄의 Rust 코드에서 기존 테스트의 99.8%가 통과했다는 결과입니다. (출처: [Claude 원문](https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code))

## 남은 0.2%에서 볼 것

실패한 테스트를 기능별로 묶으면 여러 실패가 같은 원인에서 나왔는지 볼 수 있습니다. 한 건뿐이어도 핵심 경로에 몰렸다면 영향은 큽니다. 기존 테스트가 다루지 않는 동작은 별도 비교가 필요합니다.

**이어서 읽기** · [Claude Code가 작업마다 실행 절차를 새로 짜는 방식](https://euisuk-chung.github.io/2026/06/02/anthropic-research-a-harness-for-every-task-dynamic-workflows-in-claude-code/)
