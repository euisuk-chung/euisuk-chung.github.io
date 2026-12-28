---
type: "Guide"
title: "[Anthropic][Playbooks] (26.12.08) 매번 같은 검증을 시키면 에이전트 비용은 얼마나 늘어날까"
description: "결과를 확인하는 도구가 이미 처리 상태를 돌려줘도 한 번 더 조회하라고 지시하면 호출이 늘어납니다."
date: "2026-12-08"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.dev/blog/unhobbling-agent-harnesses/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-f00e832cfc9d97418dc9a2b7"
    resource: "https://claude.dev/blog/unhobbling-agent-harnesses/"
    title: "Unhobbling agent harnesses"
    last_modified: "2026-12-08"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-unhobbling-agent-harnesses/cover.jpg"
---

결과를 확인하는 도구가 이미 처리 상태를 돌려줘도 한 번 더 조회하라고 지시하면 호출이 늘어납니다.

Anthropic은 모의 고객 지원 평가에서 환불이나 상위 담당자 이관 뒤 주문을 다시 조회하도록 Opus 5.5에 지시했습니다. 이 조건에서 비용이 약 23% 늘었습니다. (출처: [Claude 원문](https://claude.dev/blog/unhobbling-agent-harnesses/))

## 어떤 재조회가 실제로 필요한가

처리 결과에 확정 상태가 있는 경우와 접수 번호만 돌아오는 경우를 나눕니다. 후자에는 별도 확인이 필요할 수 있습니다. 중복 조회를 줄일 때는 미완료 건을 성공으로 잘못 기록한 수가 늘지 않는지 같이 봐야 합니다.

**이어서 읽기** · [에이전트 실행 환경에서 덜어낼 것과 남겨 둘 것](https://euisuk-chung.github.io/2026/04/02/anthropic-research-harnessing-claudes-intelligence/)
