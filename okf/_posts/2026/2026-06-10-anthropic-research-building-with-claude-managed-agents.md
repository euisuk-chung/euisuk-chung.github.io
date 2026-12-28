---
type: "Guide"
title: "[Anthropic][Best practices] (26.06.10) 에이전트 실행 환경을 어디까지 직접 관리해야 할까"
description: "사용자가 답을 기다리는 동안 모델이 일하는 시간 외에도 실행 공간을 준비하는 시간이 듭니다."
date: "2026-06-10"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/building-with-claude-managed-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-11719dc84035b5480ae7a01a"
    resource: "https://claude.com/resources/articles/building-with-claude-managed-agents"
    title: "The evolution of agentic surfaces: building with Claude Managed Agents"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-building-with-claude-managed-agents/cover.jpg"
---

사용자가 답을 기다리는 동안 모델이 일하는 시간 외에도 실행 공간을 준비하는 시간이 듭니다.

Anthropic은 에이전트의 실행 구조가 바뀌어 온 과정을 설명하고 Managed Agents에서 샌드박스 준비 부담과 지연을 줄이는 방식을 소개합니다. (출처: [Claude 원문](https://claude.com/resources/articles/building-with-claude-managed-agents))

## 첫 실행과 두 번째 실행을 나누기

빈 환경과 이미 자료가 준비된 환경에서 같은 분석을 실행합니다. 요청 접수, 첫 도구 호출, 결과 저장 시각을 남기면 모델을 바꿔야 할지 실행 준비 과정을 먼저 손봐야 할지 판단하기 쉽습니다.

**이어서 읽기** · [Managed Agents가 줄여 주는 배포 준비 작업](https://euisuk-chung.github.io/2026/04/08/anthropic-research-claude-managed-agents/)
