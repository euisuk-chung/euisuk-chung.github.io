---
type: "Guide"
title: "[Anthropic][Agents] (26.11.09) 에이전트 1천 개가 페르마의 마지막 정리 증명을 재현한 환경"
description: "한꺼번에 수많은 에이전트가 같은 프로젝트에 참여하면 각자 어디까지 바꿀 수 있는지부터 정해야 합니다."
date: "2026-11-09"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-329d2b046e0b85f79ce84be7"
    resource: "https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/"
    title: "Safely scaling multi-agent teams with Claude Fable 5.2"
    last_modified: "2026-11-09"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-safely-scaling-multi-agent-teams-with-fable-5-2/cover.jpg"
---

한꺼번에 수많은 에이전트가 같은 프로젝트에 참여하면 각자 어디까지 바꿀 수 있는지부터 정해야 합니다.

Anthropic은 Fable 5.2 초기 버전의 에이전트 1천 개로 기존 형식 증명을 재현했습니다. 개별 샌드박스에 Lean과 Mathlib을 준비하고 각자 별도 Git 브랜치에서 작업하도록 했습니다. (출처: [Claude 원문](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/))

## 동시에 끝난 결과를 합칠 때

두 작업이 각각 검사를 통과해도 같은 정의를 다르게 바꿨다면 함께 쓸 수 없습니다. 병합한 버전에서 다시 검사하고 확인에 사용한 라이브러리 버전을 남기는 일이 개별 성공 횟수보다 중요해집니다.

**이어서 읽기** · [여러 에이전트가 협업하는 다섯 가지 구조](https://euisuk-chung.github.io/2026/04/10/anthropic-research-multi-agent-coordination-patterns/)
