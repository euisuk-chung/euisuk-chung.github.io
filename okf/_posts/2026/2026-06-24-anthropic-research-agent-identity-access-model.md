---
type: "Guide"
title: "[Anthropic][Best practices] (26.06.24) 팀에서 쓰는 Claude Tag에 독립된 계정이 필요한 이유"
description: "여러 사람이 함께 쓰는 에이전트가 누구의 권한으로 문서를 읽었는지 알아야 인사 이동 때 접근 범위를 정리할 수 있습니다."
date: "2026-06-24"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/agent-identity-access-model"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-949148a30fd49af53f3255bd"
    resource: "https://claude.com/resources/articles/agent-identity-access-model"
    title: "Agent identity in Claude Tag: a new access model for autonomous, team-wide AI"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-agent-identity-access-model/cover.jpg"
---

여러 사람이 함께 쓰는 에이전트가 누구의 권한으로 문서를 읽었는지 알아야 인사 이동 때 접근 범위를 정리할 수 있습니다.

Claude Tag는 별도 에이전트 신원을 사용해 연결한 서비스의 접근을 관리합니다. 해당 신원을 회수하면 그 신원으로 부여한 접근도 함께 종료할 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/agent-identity-access-model))

## 팀 개편 때 살펴볼 목록

팀원이 볼 수 있는 폴더와 에이전트가 볼 수 있는 폴더를 따로 적습니다. 팀에서 빠진 사용자의 권한만 바꿨을 때 공유 공간에서 에이전트가 여전히 이전 문서를 보여 줄 수 있는지 확인합니다.

**이어서 읽기** · [에이전트에 제로 트러스트를 적용하면 문서는 어떻게 다룰까](https://euisuk-chung.github.io/2026/05/18/anthropic-research-zero-trust-for-ai-agents/)
