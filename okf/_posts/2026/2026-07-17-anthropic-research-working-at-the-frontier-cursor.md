---
type: "Guide"
title: "[Anthropic][Best practices] (26.07.17) Cursor가 실제 개발자의 불완전한 질문으로 Fable 5를 평가한 이유"
description: "오류 메시지만 붙인 요청에는 고칠 파일도 기대하는 동작도 명시돼 있지 않습니다."
date: "2026-07-17"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/working-at-the-frontier-cursor"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-65961389283dcb76bda2790f"
    resource: "https://claude.com/resources/articles/working-at-the-frontier-cursor"
    title: "Working at the frontier: How Cursor knew Claude Fable 5 was ready for the hardest 1% of problems"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-working-at-the-frontier-cursor/cover.jpg"
---

오류 메시지만 붙인 요청에는 고칠 파일도 기대하는 동작도 명시돼 있지 않습니다.

Cursor는 실제 개발자의 이런 요청을 반영한 CursorBench를 만들었습니다. Claude Fable 5가 Max effort에서 기록한 72.9%는 이 자체 평가에서 나온 값입니다. (출처: [Claude 원문](https://claude.com/resources/articles/working-at-the-frontier-cursor))

## 질문의 상세도가 점수에 주는 영향

같은 과제를 오류 로그만 준 경우와 수정할 위치까지 알려 준 경우로 나눕니다. 두 결과가 크게 다르면 구현에 앞서 원인을 찾아내는 단계가 어렵다는 단서가 됩니다. 실제 사용자가 주는 정보량에 가까운 조건을 남겨 둡니다.

**이어서 읽기** · [JetBrains가 비공개 저장소로 Fable 5를 평가한 결과](https://euisuk-chung.github.io/2026/08/13/anthropic-research-how-jetbrains-evaluates-and-deploys-claude-fable-5/)
