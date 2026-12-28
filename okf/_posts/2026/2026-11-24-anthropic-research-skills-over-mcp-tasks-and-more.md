---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.11.24) MCP 서버가 스킬과 오래 걸리는 작업을 함께 제공하는 방식"
description: "도구를 연결한 뒤에도 그 서비스에서 일을 처리하는 순서를 매번 설명해야 할 수 있습니다."
date: "2026-11-24"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "MCP"
resource: "https://claude.com/resources/articles/skills-over-mcp-tasks-and-more"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-8befc30ac765ba8adae65db9"
    resource: "https://claude.com/resources/articles/skills-over-mcp-tasks-and-more"
    title: "MCP servers can now ship skills, run tasks, and more with Claude"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-skills-over-mcp-tasks-and-more/cover.jpg"
---

도구를 연결한 뒤에도 그 서비스에서 일을 처리하는 순서를 매번 설명해야 할 수 있습니다.

Anthropic은 MCP 서버가 도구와 함께 스킬을 제공하고 오래 걸리는 작업을 Tasks로 다룰 수 있게 된 변화를 소개했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more))

## 보고서 생성 요청으로 구분하기

스킬에는 어떤 필터를 쓰고 결과를 어떻게 읽는지 담습니다. 보고서 준비에 시간이 걸리면 작업 식별자를 보관하고 완료 후 결과를 확인합니다. 같은 보고서를 요청할 때마다 새로 생성을 시작하는 일을 피할 수 있습니다.

**이어서 읽기** · [MCP 2026년 7월 규격에서 달라진 상태 관리와 확장 방식](https://euisuk-chung.github.io/2026/07/28/anthropic-research-bringing-mcp-2026-07-28-to-claude/)
