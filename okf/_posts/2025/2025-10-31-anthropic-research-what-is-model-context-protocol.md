---
type: "Guide"
title: "[Anthropic][Best practices] (25.10.31) MCP가 연결하는 두 쪽은 각각 무엇을 맡을까"
description: "문서 검색 서비스를 여러 AI 앱에 붙일 때마다 같은 검색 기능을 새로 설명해야 한다면 연결을 유지하기 어렵습니다."
date: "2025-10-31"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/what-is-model-context-protocol"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-01f58308c8dd4615161a16a1"
    resource: "https://claude.com/resources/articles/what-is-model-context-protocol"
    title: "What is Model Context Protocol? Connect AI to your world"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-what-is-model-context-protocol/cover.jpg"
---

문서 검색 서비스를 여러 AI 앱에 붙일 때마다 같은 검색 기능을 새로 설명해야 한다면 연결을 유지하기 어렵습니다.

Model Context Protocol은 앱 쪽 클라이언트와 기능을 제공하는 서버가 도구와 데이터를 주고받는 규약입니다. 서버는 검색에 필요한 인자와 가능한 동작을 알리고 앱은 이를 이용해 요청합니다. (출처: [Claude 원문](https://claude.com/resources/articles/what-is-model-context-protocol))

## 검색 결과가 비어 있는 경우

앱이 보낸 검색어, 서버가 조회한 공간, 사용자에게 허용된 문서를 순서대로 봅니다. 연결이 성립해도 사용자가 볼 수 있는 문서가 없으면 결과는 비어 있습니다. 연결 성공과 조회 성공을 구분할 이유입니다.

**이어서 읽기** · [스킬에 적을 업무 절차와 MCP에 맡길 데이터 조회](https://euisuk-chung.github.io/2025/12/19/anthropic-research-extending-claude-capabilities-with-skills-mcp-servers/)
