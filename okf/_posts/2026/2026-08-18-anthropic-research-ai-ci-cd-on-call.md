---
type: "Guide"
title: "[Anthropic][Best practices] (26.08.18) Anthropic CI 온콜에서 Claude Tag가 사람을 깨우는 기준"
description: "한밤중에 빌드가 실패할 때마다 담당자를 호출하면 실제로 급한 장애도 수많은 알림 사이에 섞입니다."
date: "2026-08-18"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/ai-ci-cd-on-call"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-6eea4a089f0fab4bc7d61164"
    resource: "https://claude.com/resources/articles/ai-ci-cd-on-call"
    title: "Claude on call: How Claude Tag serves as Anthropic’s first responder for CI/CD failures"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-ai-ci-cd-on-call/cover.jpg"
---

한밤중에 빌드가 실패할 때마다 담당자를 호출하면 실제로 급한 장애도 수많은 알림 사이에 섞입니다.

Anthropic의 CI 팀은 Claude Tag가 경보 채널을 살피고 oncall.md의 기준에 따라 아침까지 기다릴지 당직자에게 알릴지 판단하게 했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/ai-ci-cd-on-call))

## 기준을 바꾸기 전 과거 경보 다시 보기

한 브랜치에서만 실패했던 경우와 전체 팀의 배포가 막혔던 경우를 골라 새 기준을 적용합니다. 실제 당직자의 판단과 다른 사례에 이유를 적어 두면 모호한 표현을 찾아낼 수 있습니다.

**이어서 읽기** · [Anthropic 팀들은 장애 조사에 Claude Code를 어떻게 쓸까](https://euisuk-chung.github.io/2025/07/24/anthropic-research-how-anthropic-teams-use-claude-code/)
