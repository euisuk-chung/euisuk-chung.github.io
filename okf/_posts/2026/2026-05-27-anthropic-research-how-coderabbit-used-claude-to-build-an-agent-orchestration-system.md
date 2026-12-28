---
type: "Guide"
title: "[Anthropic][Best practices] (26.05.27) CodeRabbit이 구현을 시작하기 전에 계획을 만드는 이유"
description: "‘이 문제를 고쳐 줘’라는 이슈 한 줄에는 어디까지 바꿔도 되는지 빠져 있을 때가 많습니다."
date: "2026-05-27"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/how-coderabbit-used-claude-to-build-an-agent-orchestration-system"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-d815c121547046ce922df5d3"
    resource: "https://claude.com/resources/articles/how-coderabbit-used-claude-to-build-an-agent-orchestration-system"
    title: "How CodeRabbit used Claude to build an agent orchestration system"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-how-coderabbit-used-claude-to-build-an-agent-orchestration-system/cover.jpg"
---

‘이 문제를 고쳐 줘’라는 이슈 한 줄에는 어디까지 바꿔도 되는지 빠져 있을 때가 많습니다.

CodeRabbit은 요청과 코딩 에이전트 사이에서 저장소 맥락을 모아 구조화된 계획을 만드는 계층을 구축했습니다. 전략적인 판단과 세부 작업에 모델을 달리 쓰는 방식도 소개합니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-coderabbit-used-claude-to-build-an-agent-orchestration-system))

## 계획만 보고 검토할 수 있는가

날짜 형식 수정이라면 화면 표시와 저장 포맷 중 무엇을 바꿀지 먼저 적습니다. 담당자가 저장 포맷은 그대로 두라고 확인하면 구현 단계에서 불필요한 데이터 변경을 피할 수 있습니다.

**이어서 읽기** · [Sonnet이 일하고 막힐 때 Opus에 물어보는 방식](https://euisuk-chung.github.io/2026/04/09/anthropic-research-the-advisor-strategy/)
