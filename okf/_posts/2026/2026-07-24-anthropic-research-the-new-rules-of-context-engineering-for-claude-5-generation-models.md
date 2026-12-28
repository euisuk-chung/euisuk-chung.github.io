---
type: "Guide"
title: "[Anthropic][Engineering] (26.07.24) Claude 5 세대에서 시스템 프롬프트를 80% 넘게 덜어낸 이유"
description: "이전 모델이 자주 틀려서 넣었던 지시가 새 모델에도 여전히 필요할까요?"
date: "2026-07-24"
tags:
  - "Anthropic"
  - "Claude"
  - "Prompt Engineering"
resource: "https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-cba45323be0d5ea13804083a"
    resource: "https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/"
    title: "The new rules of context engineering for Claude 5 generation models"
    last_modified: "2026-09-24"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-the-new-rules-of-context-engineering-for-claude-5-generation-models/cover.jpg"
---

이전 모델이 자주 틀려서 넣었던 지시가 새 모델에도 여전히 필요할까요?

Anthropic은 상위 모델용 Claude Code 시스템 프롬프트를 80% 넘게 줄인 경험을 소개합니다. 모델이 스스로 처리할 수 있는 일과 환경에서 제공해야 하는 정보를 다시 구분한 결과입니다. (출처: [Claude 원문](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/))

## 오래된 지시를 지우는 실험

과거에 자주 실패한 작업을 다시 모으고 보조 지시 한 묶음만 뺀 채 실행합니다. 성공률과 실행 단계를 비교하면 효용이 사라진 문구를 찾을 수 있습니다. 조직의 접근 규칙은 실험 내내 유지합니다.

**이어서 읽기** · [매번 같은 검증을 시키면 에이전트 비용은 얼마나 늘어날까](https://euisuk-chung.github.io/2026/12/08/anthropic-research-unhobbling-agent-harnesses/)
