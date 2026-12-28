---
type: "Guide"
title: "[Anthropic][Best practices] (26.07.10) Cognition이 테스트를 통과한 코드도 다시 평가하는 이유"
description: "테스트가 요구한 값만 맞춘 코드가 실제 저장소에서 오래 유지될 수 있을까요?"
date: "2026-07-10"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/working-at-the-frontier-how-cognition-trusts-claude-fable-5-to-work-through-the-night"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-9d9eb0009e1efdb9e4feb7e3"
    resource: "https://claude.com/resources/articles/working-at-the-frontier-how-cognition-trusts-claude-fable-5-to-work-through-the-night"
    title: "Working at the frontier: How Cognition trusts Claude Fable 5 to work through the night"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-working-at-the-frontier-how-cognition-trusts-claude-fable-5-to-work-through-the-night/cover.jpg"
---

테스트가 요구한 값만 맞춘 코드가 실제 저장소에서 오래 유지될 수 있을까요?

Devin을 만드는 Cognition은 기존 평가가 실무 코드에 받아들이기 어려운 해법에도 점수를 준다고 보고 Frontier Code를 만들었습니다. Fable 5도 이런 관점에서 검토했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/working-at-the-frontier-how-cognition-trusts-claude-fable-5-to-work-through-the-night))

## 패치가 남기는 다음 작업

입력 형식을 하나 추가했는데 기존 공용 변환기와 별도 구현이 생겼다면 다음 형식 변경 때 두 곳을 고쳐야 합니다. 테스트 통과 여부와 함께 기존 추상화를 활용했는지도 기록하면 유지 비용 차이가 보입니다.

**이어서 읽기** · [Cursor가 실제 개발자의 불완전한 질문으로 Fable 5를 평가한 이유](https://euisuk-chung.github.io/2026/07/17/anthropic-research-working-at-the-frontier-cursor/)
