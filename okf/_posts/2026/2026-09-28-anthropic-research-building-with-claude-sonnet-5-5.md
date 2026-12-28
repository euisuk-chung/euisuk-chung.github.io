---
type: "Guide"
title: "[Anthropic][Playbooks] (26.09.28) Sonnet 5.5와 Opus를 비교할 때 속도 외에 볼 값"
description: "응답 생성이 빨라져도 외부 도구를 기다리는 시간이 길면 사용자가 체감하는 차이는 작을 수 있습니다."
date: "2026-09-28"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/building-with-claude-sonnet-5-5/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-09e1fe5d7a6f40d90def69aa"
    resource: "https://claude.dev/blog/building-with-claude-sonnet-5-5/"
    title: "Building with Claude Sonnet 5.5"
    last_modified: "2026-09-28"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-building-with-claude-sonnet-5-5/cover.jpg"
---

응답 생성이 빨라져도 외부 도구를 기다리는 시간이 길면 사용자가 체감하는 차이는 작을 수 있습니다.

Anthropic은 Sonnet 5.5가 Sonnet 5보다 30% 빠르다고 소개하며 Opus와의 선택 기준과 비용 조정 방법을 설명합니다. 비교 수치의 기준 모델은 Sonnet 5입니다. (출처: [Claude 원문](https://claude.dev/blog/building-with-claude-sonnet-5-5/))

## 한 요청을 구간별로 나누기

문의 접수부터 검색 완료까지와 검색 뒤 답변이 완성될 때까지를 따로 잽니다. 검색 시간이 대부분이라면 모델별로 정답률과 재시도 횟수가 어떻게 달라지는지도 같이 봐야 전체 효율을 판단할 수 있습니다.

**이어서 읽기** · [Fable과 Opus, Sonnet, Haiku를 업무별로 고르는 기준](https://euisuk-chung.github.io/2026/11/09/anthropic-research-which-claude-model-should-you-build-with/)
