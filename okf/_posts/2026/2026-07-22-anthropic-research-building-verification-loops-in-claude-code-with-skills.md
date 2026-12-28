---
type: "Guide"
title: "[Anthropic][Best practices] (26.07.22) 매번 손으로 확인하던 작업을 Claude Code 스킬로 바꾸기"
description: "수정을 마칠 때마다 같은 화면을 열어 같은 버튼을 눌러 본다면 검증 절차를 이미 알고 있는 셈입니다."
date: "2026-07-22"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-ed5239f1d327f67dcc18cc2a"
    resource: "https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills"
    title: "Building verification loops in Claude Code with skills"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-building-verification-loops-in-claude-code-with-skills/cover.jpg"
---

수정을 마칠 때마다 같은 화면을 열어 같은 버튼을 눌러 본다면 검증 절차를 이미 알고 있는 셈입니다.

Anthropic은 수동 검사를 스킬로 옮기고 실행 결과를 다음 수정에 활용하는 방법을 설명합니다. 매번 호출하는 검사라면 실행 시점까지 자동화할 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills))

## 실패하는 경우를 먼저 넣어 보기

저장 후 새로고침해도 값이 유지되는지 검사한다고 해보죠. 실제로 저장되지 않는 테스트 버전에서 검사도 실패해야 합니다. 실패 메시지에는 입력한 값과 다시 읽은 값을 함께 남기면 다음 수정에 도움이 됩니다.

**이어서 읽기** · [Claude Code 팀이 검증에 쓰는 세 종류의 테스트](https://euisuk-chung.github.io/2026/11/16/anthropic-research-how-the-claude-code-team-thinks-about-verification/)
