---
type: "Guide"
title: "[Anthropic][Best practices] (25.10.30) 코드 자동완성에서 작업을 맡기는 단계로 넘어가기"
description: "함수 본문을 완성하는 일과 그 함수를 호출하는 곳까지 고쳐 테스트를 통과시키는 일은 필요한 정보가 다릅니다."
date: "2025-10-30"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/introduction-to-agentic-coding"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-238220f49cedc7876435994a"
    resource: "https://claude.com/resources/articles/introduction-to-agentic-coding"
    title: "Introduction to agentic coding"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-introduction-to-agentic-coding/cover.jpg"
---

함수 본문을 완성하는 일과 그 함수를 호출하는 곳까지 고쳐 테스트를 통과시키는 일은 필요한 정보가 다릅니다.

Anthropic의 입문 글에서 코딩 에이전트는 저장소를 탐색하고 여러 단계에 걸쳐 코드를 바꾸며 실행 결과를 다음 판단에 사용합니다. (출처: [Claude 원문](https://claude.com/resources/articles/introduction-to-agentic-coding))

## 함수 이름을 바꾸는 작은 과제

기존 이름을 쓰는 호출부를 찾고 외부에 노출된 예제까지 목록으로 만듭니다. 변경 뒤에는 이전 이름으로 다시 검색하고 공개 예제를 실행합니다. 테스트가 다뤄 주지 않는 문서 속 호출도 이렇게 확인할 수 있습니다.

**이어서 읽기** · [CLAUDE.md에는 새 동료가 매번 물어볼 내용을 적는다](https://euisuk-chung.github.io/2025/11/25/anthropic-research-using-claude-md-files/)
