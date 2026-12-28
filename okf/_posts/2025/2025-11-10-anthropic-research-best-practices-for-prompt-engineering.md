---
type: "Guide"
title: "[Anthropic][Best practices] (25.11.10) 원하는 답을 알아볼 수 있게 프롬프트 쓰기"
description: "‘회의록을 잘 정리해 줘’라는 요청에는 다음 회의 전에 누가 무엇을 해야 하는지가 빠져 있습니다."
date: "2025-11-10"
tags:
  - "Anthropic"
  - "Claude"
  - "Prompt Engineering"
resource: "https://claude.com/resources/articles/best-practices-for-prompt-engineering"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-c5462a0900ecdc48a67cb77c"
    resource: "https://claude.com/resources/articles/best-practices-for-prompt-engineering"
    title: "Best practices for prompt engineering for 2026"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-best-practices-for-prompt-engineering/cover.jpg"
---

‘회의록을 잘 정리해 줘’라는 요청에는 다음 회의 전에 누가 무엇을 해야 하는지가 빠져 있습니다.

Anthropic의 프롬프트 가이드는 목표와 맥락, 출력 형식, 구체적인 예시를 사용해 결과를 판단할 기준을 전달하는 방법을 다룹니다. (출처: [Claude 원문](https://claude.com/resources/articles/best-practices-for-prompt-engineering))

## 빈 항목의 처리까지 알려주기

‘확정된 할 일만 담당자와 기한 순으로 써 줘. 날짜를 정하지 않았으면 미정으로 남겨 줘.’ 이렇게 요청하고 제안만 나온 회의를 넣어 보세요. 표가 비어 있어야 맞는 사례를 통해 모델이 빈칸을 임의로 채우는지 알 수 있습니다.

**이어서 읽기** · [프롬프트 개선으로 정확도가 30% 올랐다는 실험의 조건](https://euisuk-chung.github.io/2024/10/14/anthropic-research-prompt-improver/)
