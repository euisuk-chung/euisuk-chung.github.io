---
type: "Guide"
title: "[Anthropic][Best practices] (26.11.23) 조직에서 코딩 에이전트의 권한을 정할 때 나눠 볼 단계"
description: "코드를 읽는 일과 수정한 코드를 실행하는 일, 실제 서비스에 배포하는 일은 영향 범위가 다릅니다."
date: "2026-11-23"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-1dca5df4b44d8aa728c797be"
    resource: "https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents"
    title: "The enterprise guide to securing coding agents"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-enterprise-guide-to-securing-coding-agents/cover.jpg"
---

코드를 읽는 일과 수정한 코드를 실행하는 일, 실제 서비스에 배포하는 일은 영향 범위가 다릅니다.

Anthropic의 기업용 가이드는 에이전트 특유의 위험과 모델의 판단, 실행을 제한하는 기술적 장치를 구분해 검토합니다. (출처: [Claude 원문](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents))

## 개발 환경의 권한표 만들기

각 단계에 필요한 저장소와 파일, 승인 담당자를 적습니다. 테스트 실행에는 샘플 설정만 필요한데 배포 권한까지 따라온다면 두 환경을 분리할 근거가 생깁니다. 권한을 회수했을 때 실제로 중단되는지도 확인합니다.

**이어서 읽기** · [에이전트 도입 때 보안 책임자가 먼저 물어볼 질문](https://euisuk-chung.github.io/2026/07/17/anthropic-research-ciso-guide-to-agentic-ai/)
