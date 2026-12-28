---
type: "Guide"
title: "[Anthropic][Best practices] (26.03.05) 순차 실행과 병렬 실행, 반복 검토를 구분하는 기준"
description: "제품 소개문을 여러 언어로 옮길 때 번역은 동시에 해도 되지만 용어를 확정하는 일은 먼저 끝나야 합니다."
date: "2026-03-05"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/common-workflow-patterns-for-ai-agents-and-when-to-use-them"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-4a5a40eb8a3fb4af66e2047f"
    resource: "https://claude.com/resources/articles/common-workflow-patterns-for-ai-agents-and-when-to-use-them"
    title: "Common agentic design patterns for AI agent workflows—and when to use them"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-common-workflow-patterns-for-ai-agents-and-when-to-use-them/cover.jpg"
---

제품 소개문을 여러 언어로 옮길 때 번역은 동시에 해도 되지만 용어를 확정하는 일은 먼저 끝나야 합니다.

Anthropic은 앞 단계의 출력이 필요한 순차 처리, 독립적인 병렬 처리, 결과를 평가해 다시 고치는 방식과 요청별 분기를 비교합니다. (출처: [Claude 원문](https://claude.com/resources/articles/common-workflow-patterns-for-ai-agents-and-when-to-use-them))

## 반복 검토를 언제 끝낼까

공식 제품명과 금지 표현 목록으로 검사하고 어긋난 문장만 다시 요청합니다. 수정 횟수에 상한을 두고 같은 표현이 계속 지적되면 용어집의 두 규칙이 충돌하는지 확인합니다.

**이어서 읽기** · [여러 에이전트가 협업하는 다섯 가지 구조](https://euisuk-chung.github.io/2026/04/10/anthropic-research-multi-agent-coordination-patterns/)
