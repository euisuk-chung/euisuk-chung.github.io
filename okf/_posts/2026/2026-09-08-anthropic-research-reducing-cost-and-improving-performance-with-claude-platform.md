---
type: "Guide"
title: "[Anthropic][Best practices] (26.09.08) Claude 호출 비용을 줄이기 전에 도구 대기 시간을 재는 이유"
description: "오래 걸리는 외부 조회가 끝나고 돌아왔더니 조금 전까지 읽던 캐시가 만료될 수 있습니다."
date: "2026-09-08"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-0b59bf56664fec1a5b88867b"
    resource: "https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform"
    title: "Reducing cost and improving performance with Claude Platform"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-reducing-cost-and-improving-performance-with-claude-platform/cover.jpg"
---

오래 걸리는 외부 조회가 끝나고 돌아왔더니 조금 전까지 읽던 캐시가 만료될 수 있습니다.

Anthropic은 Claude Platform 비용을 조정할 때 캐시 유효 시간과 동기식 도구 호출, 지시문 길이와 effort를 함께 살펴보도록 안내합니다. (출처: [Claude 원문](https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform))

## 요청 사이의 간격 그리기

한 작업에서 캐시를 쓴 시각과 다음에 읽으려 한 시각을 기록합니다. 두 시점 사이의 대부분이 도구 대기라면 긴 캐시와 작업 분리의 비용을 비교합니다. 모델 출력만 줄여서는 달라지지 않는 구간입니다.

**이어서 읽기** · [마지막 입력이 12만 토큰인데 누적 입력은 왜 280만일까](https://euisuk-chung.github.io/2026/09/25/anthropic-research-what-a-task-costs-on-opus-5-5/)
