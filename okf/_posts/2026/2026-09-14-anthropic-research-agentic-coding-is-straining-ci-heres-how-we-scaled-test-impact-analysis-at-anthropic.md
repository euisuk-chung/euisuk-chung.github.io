---
type: "Guide"
title: "[Anthropic][Best practices] (26.09.14) CI 작업이 반년 만에 25배 늘자 테스트 선별부터 바꾼 이유"
description: "변경과 관련된 테스트만 고르면 실행량을 줄일 수 있습니다."
date: "2026-09-14"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-e1329d0c05f9370456dd7a15"
    resource: "https://claude.com/resources/articles/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic"
    title: "Agentic coding is straining CI. Here’s how we scaled test impact analysis at Anthropic"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic/cover.jpg"
---

변경과 관련된 테스트만 고르면 실행량을 줄일 수 있습니다. 그런데 어떤 테스트를 돌릴지 정하는 서비스 자체가 느려지면 어떻게 될까요?

Anthropic은 6개월 동안 CI 작업량이 25배로 늘면서 영향 분석 서비스를 세 차례 손본 뒤 구조를 다시 설계한 경험을 공유합니다. (출처: [Claude 원문](https://claude.com/resources/articles/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic))

## 대기열에서 나눠 볼 두 구간

커밋 접수부터 대상 테스트 목록이 나올 때까지와 실제 테스트가 끝날 때까지를 따로 잽니다. 일부 변경에는 전체 테스트도 실행해 선별에서 빠진 실패가 있는지 대조합니다. 선별 속도와 누락을 함께 볼 수 있습니다.

**이어서 읽기** · [PR이 45일마다 두 배가 될 때 코드 리뷰를 따라잡은 방법](https://euisuk-chung.github.io/2026/12/08/anthropic-research-our-prs-doubled-every-45-days/)
