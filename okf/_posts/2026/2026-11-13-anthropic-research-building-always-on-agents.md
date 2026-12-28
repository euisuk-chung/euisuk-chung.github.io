---
type: "Guide"
title: "[Anthropic][Best practices] (26.11.13) 계속 실행되는 에이전트가 다음 세션에 넘길 정보"
description: "매일 새로 도착하는 요청을 처리하는 서비스에서는 대화 한 번이 끝나도 업무가 이어집니다."
date: "2026-11-13"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/building-always-on-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-2fce942bef9f44eb17ef098e"
    resource: "https://claude.com/resources/articles/building-always-on-agents"
    title: "Building always-on agents"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-building-always-on-agents/cover.jpg"
---

매일 새로 도착하는 요청을 처리하는 서비스에서는 대화 한 번이 끝나도 업무가 이어집니다.

Anthropic은 여러 세션에 걸쳐 동작하는 에이전트가 상태를 보존하고 언제 다시 깨어나 어떤 행동을 할지 결정하는 구조를 설명합니다. (출처: [Claude 원문](https://claude.com/resources/articles/building-always-on-agents))

## 기다리는 이유도 저장하기

자료 제출을 기다린다면 마지막 요청 시각과 받을 자료, 다음 확인 기한을 기록합니다. 자료가 먼저 오면 바로 이어서 처리하고 기한까지 없으면 한 번만 알립니다. 같은 독촉을 매 세션마다 반복할 필요가 없습니다.

**이어서 읽기** · [매일 실행하는 에이전트가 어제 한 일을 반복하지 않으려면](https://euisuk-chung.github.io/2026/10/08/anthropic-research-building-effective-agent-automations/)
