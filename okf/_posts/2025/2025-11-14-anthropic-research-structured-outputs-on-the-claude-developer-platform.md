---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.11.14) 구조화 출력이 보장하는 것과 따로 검사할 값"
description: "JSON이 정상적으로 열려도 수량이 음수인 주문은 그대로 처리하기 어렵습니다."
date: "2025-11-14"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/structured-outputs-on-the-claude-developer-platform"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-4a9ba9aac85f84125c12898a"
    resource: "https://claude.com/resources/articles/structured-outputs-on-the-claude-developer-platform"
    title: "Structured outputs on the Claude Developer Platform"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-structured-outputs-on-the-claude-developer-platform/cover.jpg"
---

JSON이 정상적으로 열려도 수량이 음수인 주문은 그대로 처리하기 어렵습니다.

Claude의 구조화 출력은 JSON Schema에 맞춰 응답 형태를 제한합니다. 도구 호출에도 정해진 입력 형식을 적용할 수 있어 다음 프로그램이 예상하는 구조를 유지하기 쉽습니다. (출처: [Claude 원문](https://claude.com/resources/articles/structured-outputs-on-the-claude-developer-platform))

## 영수증 합계 검사는 어디서 할까

품목 배열과 총액 필드를 받고 각 수량과 단가를 곱해 더합니다. 필드가 모두 정수여도 합계가 다를 수 있죠. 형식 검사에서 걸린 요청과 금액 대조에서 걸린 요청을 따로 기록하면 어느 단계를 보완할지 보입니다.

**이어서 읽기** · [Claude의 답변을 원문 문장까지 거슬러 올라가는 법](https://euisuk-chung.github.io/2025/06/23/anthropic-research-introducing-citations-api/)
