---
type: "Guide"
title: "[Anthropic][Best practices] (25.10.06) 목록 화면이 느릴 때 쿼리 횟수부터 세어 보기"
description: "주문 한 건을 볼 때는 빠른데 목록을 열면 느려지는 서비스가 있습니다."
date: "2025-10-06"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/optimize-code-performance-quickly"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-83fd5cedb93eca78df727695"
    resource: "https://claude.com/resources/articles/optimize-code-performance-quickly"
    title: "Optimize code performance quickly"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-optimize-code-performance-quickly/cover.jpg"
---

주문 한 건을 볼 때는 빠른데 목록을 열면 느려지는 서비스가 있습니다.

![목록의 각 행에서 데이터베이스로 향하는 화살표]({{site.baseurl}}/img/reviews/2025/anthropic-research-optimize-code-performance-quickly/cover.jpg)

주문 100건을 한 번에 읽고 주문마다 고객을 한 번씩 더 조회하면 쿼리는 총 101회입니다. (출처: [Claude 원문](https://claude.com/resources/articles/optimize-code-performance-quickly))
{: .caption}

Anthropic의 성능 개선 가이드는 프로파일러 출력과 코드를 함께 살펴보도록 권합니다. 대표적인 N+1 문제는 목록을 한 번 조회한 뒤 각 행의 연관 데이터를 다시 조회할 때 생깁니다. (출처: [Claude 원문](https://claude.com/resources/articles/optimize-code-performance-quickly))

## 20개에서 100개로 늘려 보기

주문마다 고객을 한 번 더 읽는다면 쿼리는 21회에서 101회로 늘어납니다. 고객을 묶어 읽도록 바꾼 뒤 같은 데이터로 쿼리 수와 응답 시간을 재고, 고객이 없는 주문도 여전히 표시되는지 확인합니다.

**이어서 읽기** · [페이지를 넘길 때 사라지는 항목으로 버그 재현하기](https://euisuk-chung.github.io/2025/10/28/anthropic-research-fix-software-bugs-faster-with-claude/)
