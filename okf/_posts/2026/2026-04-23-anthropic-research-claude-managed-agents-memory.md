---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.04.23) Managed Agents가 다음 세션까지 기억해야 할 실수"
description: "매번 같은 프로젝트 설정을 틀린다면 이전 작업에서 얻은 교훈이 새 세션에 전달되는지 볼 필요가 있습니다."
date: "2026-04-23"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/claude-managed-agents-memory"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-75487ef850f807dc84af50d1"
    resource: "https://claude.com/resources/articles/claude-managed-agents-memory"
    title: "Built-in memory for Claude Managed Agents"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-claude-managed-agents-memory/cover.jpg"
---

매번 같은 프로젝트 설정을 틀린다면 이전 작업에서 얻은 교훈이 새 세션에 전달되는지 볼 필요가 있습니다.

Claude Managed Agents는 세션 사이에 기억을 보존합니다. Rakuten은 작업 공간별 기억을 사용한 장기 실행 사례에서 첫 시도의 오류가 97% 줄었다고 보고했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/claude-managed-agents-memory))

## 기억에 적용 범위 붙이기

‘항상 구버전을 사용’이라고 저장하면 다른 프로젝트에서도 그 결정을 따를 수 있습니다. 저장소 이름과 호환성 문제, 다시 확인할 버전을 함께 남겨 보세요. 환경이 바뀌었을 때 없애야 할 기록을 찾기 쉬워집니다.

**이어서 읽기** · [오래된 도구 결과를 지워도 작업을 이어 가려면](https://euisuk-chung.github.io/2025/09/29/anthropic-research-context-management/)
