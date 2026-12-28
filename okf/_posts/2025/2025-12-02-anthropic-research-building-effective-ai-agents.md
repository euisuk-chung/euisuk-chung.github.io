---
type: "Guide"
title: "[Anthropic][Guides] (25.12.02) 에이전트 아키텍처를 고를 때 먼저 그릴 갈림길"
description: "매 요청에 같은 단계를 밟는 서비스라면 실행 경로를 미리 그릴 수 있습니다."
date: "2025-12-02"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/guides/building-effective-ai-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-7f4448c84f0146c4240ba57f"
    resource: "https://claude.com/resources/guides/building-effective-ai-agents"
    title: "Building Effective AI Agents: Architecture Patterns and Implementation Frameworks"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-building-effective-ai-agents/cover.jpg"
---

매 요청에 같은 단계를 밟는 서비스라면 실행 경로를 미리 그릴 수 있습니다.

Anthropic의 에이전트 구축 가이드는 미리 정한 순서로 모델과 도구를 호출하는 워크플로와 상황에 따라 다음 행동을 고르는 에이전트의 설계 패턴을 다룹니다. (출처: [Claude 원문](https://claude.com/resources/guides/building-effective-ai-agents))

## 환불 문의 두 종류

주문 번호가 있으면 내역을 조회하고 접수 양식을 채울 수 있습니다. 여러 주문이 한 상자에 섞였다는 문의라면 어떤 자료를 더 볼지 달라집니다. 후자에서만 탐색 범위를 열어 두면 공통 절차의 테스트가 단순해집니다.

**이어서 읽기** · [순차 실행과 병렬 실행, 반복 검토를 구분하는 기준](https://euisuk-chung.github.io/2026/03/05/anthropic-research-common-workflow-patterns-for-ai-agents-and-when-to-use-them/)
