---
type: "Guide"
title: "[Anthropic][Best practices] (26.06.18) CLAUDE.md와 스킬, 훅, 서브에이전트의 역할 구분"
description: "코드 리뷰 규칙을 어디에 적을지 정하려면 언제 누가 그 규칙을 사용할지부터 알아야 합니다."
date: "2026-06-18"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-d308875118d709352919628d"
    resource: "https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more"
    title: "Steering Claude Code: when to use CLAUDE.md, skills, hooks, and subagents"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-steering-claude-code-skills-hooks-rules-subagents-and-more/cover.jpg"
---

코드 리뷰 규칙을 어디에 적을지 정하려면 언제 누가 그 규칙을 사용할지부터 알아야 합니다.

Claude Code에서는 상시 참고할 프로젝트 정보는 CLAUDE.md에, 특정 업무 절차는 스킬에 둡니다. 이벤트에 맞춰 실행할 동작은 훅으로, 독립된 조사는 서브에이전트로 나눌 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more))

## 한 팀의 리뷰 절차로 구분하기

공용 테스트 명령은 프로젝트 안내에 두고 리뷰 순서는 스킬에 적습니다. 파일을 고친 직후의 포맷 정리는 훅이 맡고 방대한 로그 조사는 필요한 결과만 돌려받습니다. 같은 지시를 여러 곳에 복사할 일이 줄어듭니다.

**이어서 읽기** · [Claude Code 훅으로 매번 같은 시점에 실행할 일 정하기](https://euisuk-chung.github.io/2025/12/11/anthropic-research-how-to-configure-hooks/)
