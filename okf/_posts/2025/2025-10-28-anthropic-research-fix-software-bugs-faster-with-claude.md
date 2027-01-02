---
type: "Guide"
title: "[Anthropic][Best practices] (25.10.28) 페이지를 넘길 때 사라지는 항목으로 버그 재현하기"
description: "목록의 마지막 항목이 가끔 사라진다는 신고만으로는 수정할 줄을 고르기 어렵습니다."
date: "2025-10-28"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/fix-software-bugs-faster-with-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-459f1ec0b0e370be6f20f3fa"
    resource: "https://claude.com/resources/articles/fix-software-bugs-faster-with-claude"
    title: "Fix software bugs faster with Claude"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-fix-software-bugs-faster-with-claude/cover.jpg"
---

목록의 마지막 항목이 가끔 사라진다는 신고만으로는 수정할 줄을 고르기 어렵습니다.

![두 번째 페이지에서 비어 있는 행을 비추는 돋보기]({{site.baseurl}}/img/reviews/2025/anthropic-research-fix-software-bugs-faster-with-claude/cover.jpg)

페이지 경계에서 빠진 항목을 찾으려면 다음 페이지의 시작 위치를 정하는 조건부터 확인합니다. (출처: [Claude 원문](https://claude.com/resources/articles/fix-software-bugs-faster-with-claude))
{: .caption}

Anthropic은 Claude에 증상과 기대 동작을 함께 주고 가능한 원인을 좁힌 뒤 수정 효과를 확인하는 디버깅 과정을 소개합니다. (출처: [Claude 원문](https://claude.com/resources/articles/fix-software-bugs-faster-with-claude))

## 경계에 같은 시각을 넣어 보기

정렬 기준이 생성 시각이라면 첫 페이지 끝과 다음 페이지 처음에 같은 시각을 가진 행을 둡니다. 두 페이지의 ID를 합쳐 빠진 값과 중복을 확인합니다. 고유 ID까지 정렬에 사용했을 때만 문제가 사라진다면 회귀 테스트로 남길 사례가 생깁니다.

**이어서 읽기** · [목록 화면이 느릴 때 쿼리 횟수부터 세어 보기](https://euisuk-chung.github.io/2025/10/06/anthropic-research-optimize-code-performance-quickly/)
