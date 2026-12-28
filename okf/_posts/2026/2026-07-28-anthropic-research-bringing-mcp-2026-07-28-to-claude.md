---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.07.28) MCP 2026년 7월 규격에서 달라진 상태 관리와 확장 방식"
description: "연속된 요청을 같은 서버가 받아야 한다면 사용자가 늘 때 작업을 나누기 어렵습니다."
date: "2026-07-28"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "MCP"
resource: "https://claude.com/resources/articles/bringing-mcp-2026-07-28-to-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-4a6e257967afa4175b6bd474"
    resource: "https://claude.com/resources/articles/bringing-mcp-2026-07-28-to-claude"
    title: "Bringing MCP 2026-07-28 to Claude"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-bringing-mcp-2026-07-28-to-claude/cover.jpg"
---

연속된 요청을 같은 서버가 받아야 한다면 사용자가 늘 때 작업을 나누기 어렵습니다.

MCP 2026-07-28 규격은 핵심 통신 방식을 무상태로 바꾸고 Apps와 Tasks 등을 버전이 있는 확장 체계에 담았습니다. (출처: [Claude 원문](https://claude.com/resources/articles/bringing-mcp-2026-07-28-to-claude))

## 다음 요청이 다른 서버에 도착한다면

첫 요청이 만든 보고서를 두 번째 요청에서 읽어야 한다면 보고서 식별자와 보관 위치가 필요합니다. 통신 규약이 무상태여도 업무 결과는 남아야 하죠. 기존 연결을 옮길 때는 서버 메모리에만 의존한 값부터 확인합니다.

**이어서 읽기** · [MCP 서버가 스킬과 오래 걸리는 작업을 함께 제공하는 방식](https://euisuk-chung.github.io/2026/11/24/anthropic-research-skills-over-mcp-tasks-and-more/)
