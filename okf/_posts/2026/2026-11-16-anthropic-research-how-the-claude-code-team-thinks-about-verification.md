---
type: "Guide"
title: "[Anthropic][Engineering] (26.11.16) Claude Code 팀이 검증에 쓰는 세 종류의 테스트"
description: "변경한 함수의 예제 하나가 통과해도 사용자 화면에서 제대로 작동하는지는 모를 수 있습니다."
date: "2026-11-16"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-9a0aa0e71b450c03e243f76a"
    resource: "https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/"
    title: "How the Claude Code team thinks about verification"
    last_modified: "2026-11-16"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-how-the-claude-code-team-thinks-about-verification/cover.jpg"
---

변경한 함수의 예제 하나가 통과해도 사용자 화면에서 제대로 작동하는지는 모를 수 있습니다.

Claude Code 팀은 전체 흐름을 확인하는 종단 간 테스트, 항상 유지돼야 할 성질을 확인하는 속성 테스트, 두 구현의 결과를 비교하는 차등 테스트를 소개합니다. (출처: [Claude 원문](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/))

## 정렬 기능 하나를 세 관점으로

화면에서 가격순을 눌러 상품이 바뀌는지 봅니다. 임의의 목록을 정렬해도 원래 상품이 빠지지 않는지 확인합니다. 마지막으로 이전 구현과 결과를 비교해 가격이 같은 상품의 순서까지 바뀌었는지 살핍니다.

**이어서 읽기** · [매번 손으로 확인하던 작업을 Claude Code 스킬로 바꾸기](https://euisuk-chung.github.io/2026/07/22/anthropic-research-building-verification-loops-in-claude-code-with-skills/)
