---
type: "Guide"
title: "[Anthropic][Best practices] (26.07.16) 대규모 코드 이전을 여러 작업으로 나누는 순서"
description: "언어를 바꾸는 프로젝트에서는 서로 다른 사람이 만든 모듈이 마지막에 같은 자료형을 기대해야 합니다."
date: "2026-07-16"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/ai-code-migration"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-b71fcb6a0f8678ed7ee79a67"
    resource: "https://claude.com/resources/articles/ai-code-migration"
    title: "How Anthropic runs large-scale code migrations with Claude Code"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-ai-code-migration/cover.jpg"
---

언어를 바꾸는 프로젝트에서는 서로 다른 사람이 만든 모듈이 마지막에 같은 자료형을 기대해야 합니다.

Anthropic은 Bun 이전 경험을 바탕으로 기존 동작을 파악하고 작업 단위를 나누며 결과를 계속 비교하는 과정을 설명합니다. (출처: [Claude 원문](https://claude.com/resources/articles/ai-code-migration))

## 경계에서 쓸 예제를 먼저 만들기

파서와 출력기를 나눠 옮긴다면 두 모듈이 주고받을 입력과 기대 출력을 먼저 저장합니다. 새 파서와 기존 출력기를 조합한 결과도 확인하면 양쪽이 동시에 바뀌었을 때 원인을 좁힐 수 있습니다.

**이어서 읽기** · [Bun을 Zig에서 Rust로 옮기며 동적 워크플로를 쓴 사례](https://euisuk-chung.github.io/2026/05/28/anthropic-research-introducing-dynamic-workflows-in-claude-code/)
