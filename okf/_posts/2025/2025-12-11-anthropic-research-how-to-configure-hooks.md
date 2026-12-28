---
type: "Guide"
title: "[Anthropic][Best practices] (25.12.11) Claude Code 훅으로 매번 같은 시점에 실행할 일 정하기"
description: "매번 대화를 시작하면서 이번 스프린트의 목표를 복사해 넣다 보면 하루쯤은 지난주 목표를 그대로 넣기 쉽습니다."
date: "2025-12-11"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/how-to-configure-hooks"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-b26e424f8812827c34940d69"
    resource: "https://claude.com/resources/articles/how-to-configure-hooks"
    title: "Claude Code power user customization: How to configure hooks"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-how-to-configure-hooks/cover.jpg"
---

매번 대화를 시작하면서 이번 스프린트의 목표를 복사해 넣다 보면 하루쯤은 지난주 목표를 그대로 넣기 쉽습니다.

Claude Code의 훅은 특정 이벤트에 맞춰 명령을 실행합니다. 원문에서는 UserPromptSubmit 시점에 현재 스프린트 문서를 읽는 예를 보여 줍니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-to-configure-hooks))

## 매번 읽어도 되는 분량일까

요청 하나를 제출할 때마다 긴 계획서가 들어오면 작업과 무관한 정보도 반복됩니다. 변경된 목표 세 줄과 문서 위치만 반환한 뒤, 상세 일정이 필요할 때 원문을 읽도록 나눠 볼 수 있습니다.

**이어서 읽기** · [CLAUDE.md와 스킬, 훅, 서브에이전트의 역할 구분](https://euisuk-chung.github.io/2026/06/18/anthropic-research-steering-claude-code-skills-hooks-rules-subagents-and-more/)
