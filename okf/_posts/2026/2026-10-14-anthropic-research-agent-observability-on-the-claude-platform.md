---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.10.14) OpenTelemetry로 에이전트의 긴 요청을 구간별로 읽기"
description: "사용자에게 보이는 한 번의 지연 뒤에는 모델 호출과 외부 조회, 실패 후 재시도가 함께 있을 수 있습니다."
date: "2026-10-14"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/agent-observability-on-the-claude-platform"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-32da3a7739a4e1014e3d0110"
    resource: "https://claude.com/resources/articles/agent-observability-on-the-claude-platform"
    title: "Agent observability on the Claude Platform"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-agent-observability-on-the-claude-platform/cover.jpg"
---

사용자에게 보이는 한 번의 지연 뒤에는 모델 호출과 외부 조회, 실패 후 재시도가 함께 있을 수 있습니다.

Anthropic은 Claude Managed Agents와 Messages API, SDK에서 OpenTelemetry 추적 정보를 제공한다고 발표했습니다. 관련 호출을 한 작업의 흐름으로 살펴볼 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/agent-observability-on-the-claude-platform))

## 가장 오래 걸린 구간이 둘이라면

검색 두 건이 동시에 각각 3초 걸렸다면 단순 합계 6초가 사용자의 대기 시간은 아닙니다. 시작과 종료가 겹치는 구간을 보고 어느 결과를 기다리느라 다음 단계가 늦어졌는지 확인합니다.

**이어서 읽기** · [커넥터를 어느 제품에서 호출했는지 나눠 봐야 하는 이유](https://euisuk-chung.github.io/2026/06/08/anthropic-research-observability-for-developers-building-connectors/)
