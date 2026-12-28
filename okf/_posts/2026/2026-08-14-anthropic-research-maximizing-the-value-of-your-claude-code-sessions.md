---
type: "Guide"
title: "[Anthropic][Best practices] (26.08.14) Claude Code 한 세션에서 입력과 출력을 따로 줄이는 방법"
description: "답변을 짧게 요청했는데도 오래 걸렸다면 모델이 읽은 자료와 호출한 도구를 확인해 볼 만합니다."
date: "2026-08-14"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/maximizing-the-value-of-your-claude-code-sessions"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-19a2c41ea49bcbe95d119ff2"
    resource: "https://claude.com/resources/articles/maximizing-the-value-of-your-claude-code-sessions"
    title: "Maximizing the value of your Claude Code sessions"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-maximizing-the-value-of-your-claude-code-sessions/cover.jpg"
---

답변을 짧게 요청했는데도 오래 걸렸다면 모델이 읽은 자료와 호출한 도구를 확인해 볼 만합니다.

Anthropic은 입력을 처리하는 prefill과 토큰을 순차적으로 만드는 decode를 구분합니다. 추론과 도구 호출도 출력 생성 과정에 들어갑니다. (출처: [Claude 원문](https://claude.com/resources/articles/maximizing-the-value-of-your-claude-code-sessions))

## 긴 로그를 읽고 한 줄로 답할 때

로그 전체를 전달한 경우와 첫 오류 주변만 추린 경우를 비교합니다. 입력은 줄었지만 빠진 맥락을 찾느라 도구를 여러 번 부른다면 전체 시간은 늘 수 있습니다. 한 번의 요청보다 세션 전체를 기준으로 봅니다.

**이어서 읽기** · [마지막 입력이 12만 토큰인데 누적 입력은 왜 280만일까](https://euisuk-chung.github.io/2026/09/25/anthropic-research-what-a-task-costs-on-opus-5-5/)
