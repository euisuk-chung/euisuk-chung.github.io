---
type: "Guide"
title: "[Anthropic][Best practices] (26.04.10) 여러 에이전트가 협업하는 다섯 가지 구조"
description: "한 사람이 초안을 쓰고 한 사람이 확인하는 일과 여러 사람이 같은 문서를 계속 갱신하는 일은 조율 방법이 다릅니다."
date: "2026-04-10"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/multi-agent-coordination-patterns"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-fb121103dc704c8c78248e5f"
    resource: "https://claude.com/resources/articles/multi-agent-coordination-patterns"
    title: "Multi-agent coordination patterns: Five approaches and when to use them"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-multi-agent-coordination-patterns/cover.jpg"
---

한 사람이 초안을 쓰고 한 사람이 확인하는 일과 여러 사람이 같은 문서를 계속 갱신하는 일은 조율 방법이 다릅니다.

Anthropic은 생성자와 검증자, 중앙 조정자와 하위 에이전트, 동료 팀, 메시지 버스, 공유 상태라는 다섯 가지 패턴을 정리합니다. (출처: [Claude 원문](https://claude.com/resources/articles/multi-agent-coordination-patterns))

## 상태를 어디서 읽을까

초안을 승인하면 번역과 배포 준비가 각각 시작되는 업무에는 승인 이벤트가 유용합니다. 여러 번 수정하는 재고표는 모두가 최신 수량을 볼 수 있는 공용 기록이 필요합니다. 어떤 정보가 오래 남아야 하는지 먼저 정해 봅니다.

**이어서 읽기** · [한 에이전트의 일을 여러 개로 나누기 전에](https://euisuk-chung.github.io/2026/01/23/anthropic-research-building-multi-agent-systems-when-and-how-to-use-them/)
