---
type: "Guide"
title: "[Anthropic][Best practices] (26.07.17) 에이전트 도입 때 보안 책임자가 먼저 물어볼 질문"
description: "같은 분석 도구라도 샘플 데이터만 읽을 때와 실제 고객 기록을 바꿀 수 있을 때 영향은 크게 다릅니다."
date: "2026-07-17"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/ciso-guide-to-agentic-ai"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-996aebf5d6a273c6294f6889"
    resource: "https://claude.com/resources/articles/ciso-guide-to-agentic-ai"
    title: "Zero risk isn't the job: a CISO's guide to agentic AI"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-ciso-guide-to-agentic-ai/cover.jpg"
---

같은 분석 도구라도 샘플 데이터만 읽을 때와 실제 고객 기록을 바꿀 수 있을 때 영향은 크게 다릅니다.

Anthropic의 보안 책임자 Jason Clinton은 업무별 위험을 평가하고 에이전트 실행 공간과 운영 자격 증명을 분리하는 원칙을 소개합니다. (출처: [Claude 원문](https://claude.com/resources/articles/ciso-guide-to-agentic-ai))

## 실수 한 번이 닿는 범위

어떤 데이터를 읽고 어떤 변경을 남기며 누가 복원할 수 있는지 한 줄씩 적습니다. 초안을 만드는 단계에 발송 권한까지 붙어 있다면 먼저 분리합니다. 업무를 끝내는 데 필요한 접근 범위를 기준으로 점검할 수 있습니다.

**이어서 읽기** · [에이전트에 제로 트러스트를 적용하면 문서는 어떻게 다룰까](https://euisuk-chung.github.io/2026/05/18/anthropic-research-zero-trust-for-ai-agents/)
