---
type: "Guide"
title: "[Anthropic][Engineering] (26.04.30) Claude Code가 도구 목록을 바꿀 때 캐시를 신경 쓰는 이유"
description: "한참 대화를 이어 가다 도구 하나를 추가했을 뿐인데 긴 입력을 다시 처리할 수 있습니다."
date: "2026-04-30"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-0354adfa0ff9923ff8f813f4"
    resource: "https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/"
    title: "Lessons from building Claude Code: Prompt caching is everything"
    last_modified: "2026-09-24"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-lessons-from-building-claude-code-prompt-caching-is-everything/cover.jpg"
---

한참 대화를 이어 가다 도구 하나를 추가했을 뿐인데 긴 입력을 다시 처리할 수 있습니다.

Claude Code 팀은 요청 앞부분에 놓이는 도구 정의가 바뀌면 캐시 재사용에 영향을 준다고 설명합니다. 여러 MCP 도구 중 필요한 기능을 찾아 불러오는 설계도 이 제약과 관련됩니다. (출처: [Claude 원문](https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/))

## 차이를 찾으려면 첫 줄부터

연속한 두 요청에서 도구 목록의 순서, 설명, 시스템 지시를 차례로 비교합니다. 사용자가 쓴 문장이 같아도 앞쪽 정의가 달라질 수 있습니다. 변경 직후 캐시 읽기 토큰이 어떻게 달라졌는지 함께 살펴봅니다.

**이어서 읽기** · [프롬프트 캐시가 같은 문서인데도 빗나가는 이유](https://euisuk-chung.github.io/2025/08/14/anthropic-research-prompt-caching/)
