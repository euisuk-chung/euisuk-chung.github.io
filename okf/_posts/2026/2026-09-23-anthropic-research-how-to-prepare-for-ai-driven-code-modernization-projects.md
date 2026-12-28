---
type: "Guide"
title: "[Anthropic][Best practices] (26.09.23) 레거시 이전을 시작하기 전에 통과 조건부터 문서화하기"
description: "기존 시스템에 테스트가 드물면 새 코드가 같은 일을 한다는 사실을 무엇으로 증명할 수 있을까요?"
date: "2026-09-23"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/how-to-prepare-for-ai-driven-code-modernization-projects"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-9d1a27ac9ae26cbd5dfdb505"
    resource: "https://claude.com/resources/articles/how-to-prepare-for-ai-driven-code-modernization-projects"
    title: "How to prepare for AI-driven code modernization projects"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-how-to-prepare-for-ai-driven-code-modernization-projects/cover.jpg"
---

기존 시스템에 테스트가 드물면 새 코드가 같은 일을 한다는 사실을 무엇으로 증명할 수 있을까요?

Anthropic은 현대화 작업의 모든 변경이 만족해야 할 조건과 테스트 묶음을 certificate라고 부릅니다. 이 조건을 정하면서 관측 자료나 테스트가 부족한 곳을 먼저 드러냅니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-to-prepare-for-ai-driven-code-modernization-projects))

## 청구서 생성 기능의 증거 묶음

기존 입력에 대한 합계 일치, 반올림 규칙, 취소 건 제외, 처리 기한을 한 목록에 둡니다. 과거 실행 시간이 남아 있지 않다면 먼저 기준을 측정합니다. 그래야 이전 뒤 성능이 바뀌었는지 비교할 수 있습니다.

**이어서 읽기** · [COBOL을 옮기기 전에 기존 동작부터 읽어야 하는 이유](https://euisuk-chung.github.io/2026/02/23/anthropic-research-how-ai-helps-break-cost-barrier-cobol-modernization/)
