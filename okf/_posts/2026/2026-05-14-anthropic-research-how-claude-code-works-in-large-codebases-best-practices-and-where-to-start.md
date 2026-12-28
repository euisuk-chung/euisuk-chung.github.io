---
type: "Guide"
title: "[Anthropic][Best practices] (26.05.14) 큰 저장소에서 Claude Code가 길을 찾도록 돕는 설정"
description: "저장소 전체를 읽는 데 오래 걸린다면 실제 작업에 필요한 파일을 어떤 단서로 찾는지 살펴볼 만합니다."
date: "2026-05-14"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-e6440ed4df51ca0e64486ad2"
    resource: "https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start"
    title: "How Claude Code works in large codebases: Best practices and where to start"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-how-claude-code-works-in-large-codebases-best-practices-and-where-to-start/cover.jpg"
---

저장소 전체를 읽는 데 오래 걸린다면 실제 작업에 필요한 파일을 어떤 단서로 찾는지 살펴볼 만합니다.

Anthropic은 대형 코드베이스에서 검색 도구와 프로젝트 안내, 조직별 설정이 Claude Code의 탐색을 어떻게 바꾸는지 정리합니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start))

## 주문 취소 기능으로 경로 시험하기

진입점에서 상태 변경 코드와 관련 테스트까지 찾아 달라고 합니다. 매번 생성된 파일에서 시간을 쓴다면 원본 정의의 위치를 알려 줍니다. 다른 기능을 찾을 때도 잘못 연 파일이 줄어드는지 확인해야 쓸모 있는 안내인지 알 수 있습니다.

**이어서 읽기** · [70만 줄 코드에 합류한 Claude Code를 온보딩하는 법](https://euisuk-chung.github.io/2026/04/28/anthropic-research-onboarding-claude-code-like-a-new-developer-lessons-from-17-years-of-development/)
