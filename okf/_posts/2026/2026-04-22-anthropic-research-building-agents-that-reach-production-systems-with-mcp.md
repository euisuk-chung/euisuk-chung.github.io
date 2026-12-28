---
type: "Guide"
title: "[Anthropic][Best practices] (26.04.22) 운영 시스템의 수백 가지 기능을 MCP에 어떻게 보여 줄까"
description: "서비스의 API를 하나씩 도구로 옮기면 에이전트가 고를 이름도 수백 개가 됩니다."
date: "2026-04-22"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "MCP"
resource: "https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-92140fd9b4c9af6917f3fa20"
    resource: "https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp"
    title: "Building agents that reach production systems with MCP"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-building-agents-that-reach-production-systems-with-mcp/cover.jpg"
---

서비스의 API를 하나씩 도구로 옮기면 에이전트가 고를 이름도 수백 개가 됩니다.

Anthropic은 사용자 의도에 맞춰 도구를 묶는 방법과 작업 종류가 매우 많을 때 작은 인터페이스를 통해 필요한 기능을 찾아 쓰는 접근을 비교합니다. (출처: [Claude 원문](https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp))

## 자주 묶이는 조회부터 확인하기

배송 상태를 물을 때 주문과 운송장 조회가 늘 이어진다면 한 번에 읽을 후보입니다. 반면 가끔 사용하는 보고서 옵션은 필요할 때 찾게 둡니다. 대표 질문에서 올바른 도구를 고른 비율과 호출 수를 비교합니다.

**이어서 읽기** · [MCP 서버가 스킬과 오래 걸리는 작업을 함께 제공하는 방식](https://euisuk-chung.github.io/2026/11/24/anthropic-research-skills-over-mcp-tasks-and-more/)
