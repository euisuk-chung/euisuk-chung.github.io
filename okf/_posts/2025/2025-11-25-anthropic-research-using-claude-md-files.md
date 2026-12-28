---
type: "Guide"
title: "[Anthropic][Best practices] (25.11.25) CLAUDE.md에는 새 동료가 매번 물어볼 내용을 적는다"
description: "저장소에 테스트 명령이 세 개 있으면 새로 합류한 사람은 어느 명령이 실제 배포 전에 쓰이는지 알기 어렵습니다."
date: "2025-11-25"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/using-claude-md-files"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-45b71470c054570c0487ae97"
    resource: "https://claude.com/resources/articles/using-claude-md-files"
    title: "Using CLAUDE.md files: Customizing Claude Code for your codebase"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-using-claude-md-files/cover.jpg"
---

저장소에 테스트 명령이 세 개 있으면 새로 합류한 사람은 어느 명령이 실제 배포 전에 쓰이는지 알기 어렵습니다.

CLAUDE.md는 Claude Code가 프로젝트에서 작업할 때 참고하는 파일입니다. 프로젝트 구조와 팀 규칙, 빌드와 테스트 방법을 전달할 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/using-claude-md-files))

## 오래된 지시가 남지 않게 하려면

실행 명령은 복사해서 바로 시험할 수 있도록 짧게 쓰고 자세한 옵션은 관리 중인 문서로 연결합니다. 새 환경에서 그 명령 하나로 테스트가 시작되는지 확인해 보세요. 명령을 바꾸는 PR에 지침 파일도 함께 넣기 좋습니다.

**이어서 읽기** · [CLAUDE.md와 스킬, 훅, 서브에이전트의 역할 구분](https://euisuk-chung.github.io/2026/06/18/anthropic-research-steering-claude-code-skills-hooks-rules-subagents-and-more/)
