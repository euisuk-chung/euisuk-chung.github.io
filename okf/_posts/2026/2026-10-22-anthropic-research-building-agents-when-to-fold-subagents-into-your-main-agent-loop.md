---
type: "Guide"
title: "[Anthropic][Best practices] (26.10.22) 서브에이전트를 주 작업으로 다시 합칠 때 얻는 것"
description: "조사 담당자가 넘겨준 요약을 읽고도 주 에이전트가 같은 문서를 다시 연다면 분업의 이점이 작아집니다."
date: "2026-10-22"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-13225fd2d357473473720764"
    resource: "https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop"
    title: "Building agents: When to fold subagents into your main agent loop"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-building-agents-when-to-fold-subagents-into-your-main-agent-loop/cover.jpg"
---

조사 담당자가 넘겨준 요약을 읽고도 주 에이전트가 같은 문서를 다시 연다면 분업의 이점이 작아집니다.

Anthropic은 필요한 맥락과 도구를 단계적으로 제공해 하나의 실행 흐름으로 합치는 방식을 다룹니다. 한 고객의 비교에서는 실행이 약 두 배 빨라졌습니다. (출처: [Claude 원문](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop))

## 겹쳐 읽은 파일 수부터 세기

위임한 작업과 주 작업에서 열어 본 파일의 교집합을 구합니다. 같은 파일을 반복해서 읽으며 같은 결정을 내리는 경우만 먼저 합쳐 봅니다. 서로 독립적인 조사는 남겨 둔 상태에서 시간을 비교할 수 있습니다.

**이어서 읽기** · [Claude Code에서 서브에이전트에 넘기기 좋은 작업](https://euisuk-chung.github.io/2026/04/07/anthropic-research-subagents-in-claude-code/)
