---
type: "Guide"
title: "[Anthropic][Best practices] (26.04.15) 100만 토큰 세션을 압축할 때 잃기 쉬운 결정"
description: "긴 대화 끝에 처음 버린 설계가 다시 후보로 등장하면 그 안을 왜 포기했는지부터 찾아야 합니다."
date: "2026-04-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/using-claude-code-session-management-and-1m-context"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-f9f61bb291c6103ba55c722a"
    resource: "https://claude.com/resources/articles/using-claude-code-session-management-and-1m-context"
    title: "Using Claude Code: session management and 1M context"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-using-claude-code-session-management-and-1m-context/cover.jpg"
---

긴 대화 끝에 처음 버린 설계가 다시 후보로 등장하면 그 안을 왜 포기했는지부터 찾아야 합니다.

Claude Code의 압축은 이전 대화를 요약으로 교체합니다. 맥락을 줄이는 과정에서 처음 합의한 예외나 기각 이유가 빠질 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/using-claude-code-session-management-and-1m-context))

## 압축 직전 세 줄

선택한 방식과 이유, 버린 방식과 이유, 아직 실패하는 테스트를 적어 둡니다. 압축 뒤 다음 변경을 요청하기 전에 이 세 가지를 다시 물으면 이어서 작업할 수 있는지 판단하기 쉽습니다.

**이어서 읽기** · [오래된 도구 결과를 지워도 작업을 이어 가려면](https://euisuk-chung.github.io/2025/09/29/anthropic-research-context-management/)
