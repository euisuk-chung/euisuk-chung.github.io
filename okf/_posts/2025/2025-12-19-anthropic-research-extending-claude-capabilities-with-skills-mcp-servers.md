---
type: "Guide"
title: "[Anthropic][Best practices] (25.12.19) 스킬에 적을 업무 절차와 MCP에 맡길 데이터 조회"
description: "비교 기업 분석을 매번 같은 방식으로 하려면 최신 숫자와 일관된 계산 기준이 모두 필요합니다."
date: "2025-12-19"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "MCP"
resource: "https://claude.com/resources/articles/extending-claude-capabilities-with-skills-mcp-servers"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-e1b7339769bbfb797c91b266"
    resource: "https://claude.com/resources/articles/extending-claude-capabilities-with-skills-mcp-servers"
    title: "Extending Claude’s capabilities with skills and MCP servers"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-extending-claude-capabilities-with-skills-mcp-servers/cover.jpg"
---

비교 기업 분석을 매번 같은 방식으로 하려면 최신 숫자와 일관된 계산 기준이 모두 필요합니다.

Anthropic은 MCP 서버로 여러 출처의 자료를 가져오고 스킬에 비교 대상 선정법과 결과 형식을 담는 조합을 예로 듭니다. (출처: [Claude 원문](https://claude.com/resources/articles/extending-claude-capabilities-with-skills-mcp-servers))

## 어디를 고쳐야 할까

지난 분기 숫자가 그대로라면 먼저 조회 시점과 연결된 데이터 원본을 봅니다. 숫자는 맞는데 회사마다 다른 기준으로 표가 만들어졌다면 비교 절차를 살핍니다. 문제를 재현할 때 조회 결과를 고정하면 두 원인을 분리하기 쉽습니다.

**이어서 읽기** · [프롬프트와 프로젝트, 스킬, MCP를 고르는 질문](https://euisuk-chung.github.io/2026/03/05/anthropic-research-skills-explained/)
