---
type: "Guide"
title: "[Anthropic][Tutorials] (26.10.01) Claude Code 입력창 위에 컨텍스트 사용량 표시하기"
description: "작업 중에 남은 컨텍스트를 확인하려고 매번 대화 흐름을 끊을 필요가 있을까요?"
date: "2026-10-01"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/getting-started-with-claude-code-mods/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-4a6aa459c4c33d53a23af538"
    resource: "https://claude.dev/blog/getting-started-with-claude-code-mods/"
    title: "Getting started with Claude Code mods"
    last_modified: "2026-10-01"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-getting-started-with-claude-code-mods/cover.jpg"
---

작업 중에 남은 컨텍스트를 확인하려고 매번 대화 흐름을 끊을 필요가 있을까요?

Anthropic의 Claude Code 모드 입문 글은 빈 폴더에서 시작해 컨텍스트 상태를 일기예보처럼 입력창 위에 표시하는 token-weather 예제를 다룹니다. (출처: [Claude 원문](https://claude.dev/blog/getting-started-with-claude-code-mods/))

## 한 줄에 어떤 정보를 남길까

평소에는 남은 비율을 숫자로 표시하고 임계점에 가까워지면 짧은 설명을 추가합니다. 좁은 터미널에서도 수치가 잘리지 않는지, 세션 압축 직후 표시가 갱신되는지 확인하면 화면과 실제 상태의 차이를 찾기 쉽습니다.

**이어서 읽기** · [100만 토큰 세션을 압축할 때 잃기 쉬운 결정](https://euisuk-chung.github.io/2026/04/15/anthropic-research-using-claude-code-session-management-and-1m-context/)
