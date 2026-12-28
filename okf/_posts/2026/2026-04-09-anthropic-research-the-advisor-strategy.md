---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.04.09) Sonnet이 일하고 막힐 때 Opus에 물어보는 방식"
description: "긴 작업의 난도가 높은 순간이 몇 번뿐이라면 그때만 더 큰 모델의 도움을 받을 수 있습니다."
date: "2026-04-09"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/the-advisor-strategy"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-7d8133c610b515e009a4e180"
    resource: "https://claude.com/resources/articles/the-advisor-strategy"
    title: "The advisor strategy: Give agents an intelligence boost"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-the-advisor-strategy/cover.jpg"
---

긴 작업의 난도가 높은 순간이 몇 번뿐이라면 그때만 더 큰 모델의 도움을 받을 수 있습니다.

Anthropic의 advisor 방식에서는 Sonnet이나 Haiku가 실행을 맡고 Opus가 조언합니다. SWE-bench Multilingual에서 Sonnet 단독 대비 점수가 2.7%포인트 오르고 작업당 비용은 11.9% 줄었습니다. (출처: [Claude 원문](https://claude.com/resources/articles/the-advisor-strategy))

## 조언 비용이 있어도 전체 비용이 줄 수 있는 조건

한 번의 조언으로 같은 실패를 반복하는 호출이 여러 번 줄면 추가 비용을 상쇄할 수 있습니다. 실제 적용할 때는 조언을 요청한 횟수와 그 뒤에 남은 재시도 횟수를 함께 비교해야 합니다.

**이어서 읽기** · [Claude Code에서 모델과 effort를 따로 고르는 방법](https://euisuk-chung.github.io/2026/07/07/anthropic-research-claude-model-and-effort-level-in-claude-code/)
