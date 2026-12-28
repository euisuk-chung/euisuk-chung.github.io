---
type: "Guide"
title: "[Anthropic][Best practices] (26.04.07) Claude Code에서 서브에이전트에 넘기기 좋은 작업"
description: "로그 수천 줄을 읽은 뒤 주 작업에서 필요한 답이 실패한 테스트 이름 두 개뿐인 경우가 있습니다."
date: "2026-04-07"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/subagents-in-claude-code"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-e7d23b0f3d47fe1d8c242934"
    resource: "https://claude.com/resources/articles/subagents-in-claude-code"
    title: "How and when to use subagents in Claude Code"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-subagents-in-claude-code/cover.jpg"
---

로그 수천 줄을 읽은 뒤 주 작업에서 필요한 답이 실패한 테스트 이름 두 개뿐인 경우가 있습니다.

Claude Code의 서브에이전트는 독립된 맥락에서 구체적인 지시와 제한된 도구로 조사하고 결과를 돌려줄 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/subagents-in-claude-code))

## 반환 형식부터 적어 보기

‘실패한 테스트 이름, 처음 실패한 줄, 해당 로그 위치만 반환’이라고 정할 수 있다면 맡기기 좋습니다. 매 단계마다 앞서 읽은 코드의 설계 의도를 다시 설명해야 한다면 같은 대화에서 이어 가는 편이 간단합니다.

**이어서 읽기** · [서브에이전트를 주 작업으로 다시 합칠 때 얻는 것](https://euisuk-chung.github.io/2026/10/22/anthropic-research-building-agents-when-to-fold-subagents-into-your-main-agent-loop/)
