---
type: "Guide"
title: "[Anthropic][Guides] (26.05.18) 에이전트에 제로 트러스트를 적용하면 문서는 어떻게 다룰까"
description: "도구로 읽어 온 문서에는 업무 정보와 작성자의 요청이 뒤섞여 있을 수 있습니다."
date: "2026-05-18"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/guides/zero-trust-for-ai-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-fa893b5c9c19f21d89d14268"
    resource: "https://claude.com/resources/guides/zero-trust-for-ai-agents"
    title: "Zero Trust for AI Agents"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-zero-trust-for-ai-agents/cover.jpg"
---

도구로 읽어 온 문서에는 업무 정보와 작성자의 요청이 뒤섞여 있을 수 있습니다.

Anthropic의 제로 트러스트 가이드는 사용자가 올린 자료와 검색으로 가져온 내용을 입력 단계에서 구분하고, 에이전트가 실행할 수 있는 동작의 권한을 별도로 검증하는 방식을 다룹니다. (출처: [Claude 원문](https://claude.com/resources/guides/zero-trust-for-ai-agents))

## 회의록의 할 일과 실행 권한

회의록에 ‘전 직원에게 공유’라고 적혀 있다면 요약에는 해당 항목을 넣을 수 있습니다. 메일을 발송할 권한은 현재 사용자와 실행 환경에서 따로 확인합니다. 읽은 문서의 작성자가 발송 범위를 넓힐 수 없도록 하기 위해서입니다.

**이어서 읽기** · [팀에서 쓰는 Claude Tag에 독립된 계정이 필요한 이유](https://euisuk-chung.github.io/2026/06/24/anthropic-research-agent-identity-access-model/)
