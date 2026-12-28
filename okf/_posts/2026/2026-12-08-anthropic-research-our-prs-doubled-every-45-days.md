---
type: "Guide"
title: "[Anthropic][Engineering] (26.12.08) PR이 45일마다 두 배가 될 때 코드 리뷰를 따라잡은 방법"
description: "코드 변경량이 급증하면 검토가 빨라진 만큼 되돌리는 변경도 늘었는지 궁금해집니다."
date: "2026-12-08"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/our-prs-doubled-every-45-days/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-6a0d7f925498f5a449e62a68"
    resource: "https://claude.dev/blog/our-prs-doubled-every-45-days/"
    title: "Our PRs doubled every 45 days. Here's how code review kept up."
    last_modified: "2026-12-08"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-our-prs-doubled-every-45-days/cover.jpg"
---

코드 변경량이 급증하면 검토가 빨라진 만큼 되돌리는 변경도 늘었는지 궁금해집니다.

Anthropic은 6월부터 10월까지 Claude Code CLI와 웹, 데스크톱, 모바일 앱에서 반영한 변경이 일곱 배 넘게 늘었고 되돌린 비율은 약 3분의 2 줄었다고 보고했습니다. (출처: [Claude 원문](https://claude.dev/blog/our-prs-doubled-every-45-days/))

## 비율과 건수는 다르게 움직인다

가령 100건 중 3건을 되돌리다가 700건 중 7건을 되돌렸다면 비율은 3%에서 1%로 줄지만 절대 건수는 늘어납니다. 팀의 복구 부담을 보려면 비율과 함께 건수와 복구 시간도 봐야 합니다.

**이어서 읽기** · [Claude Code의 리뷰는 왜 발견한 문제를 다시 검증할까](https://euisuk-chung.github.io/2026/03/09/anthropic-research-code-review/)
