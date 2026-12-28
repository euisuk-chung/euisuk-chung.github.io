---
type: "Guide"
title: "[Anthropic][Playbooks] (26.11.24) PR을 연 뒤 Claude Code에 맡길 후속 작업 고르기"
description: "코드를 올린 다음에는 CI 결과를 기다리고 의견을 반영하고 다시 검사를 확인하는 일이 이어집니다."
date: "2026-11-24"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/the-work-after-you-open-a-pr/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-44c8626624ee5ac8a8fe7727"
    resource: "https://claude.dev/blog/the-work-after-you-open-a-pr/"
    title: "A practical guide to shipping with Claude Code"
    last_modified: "2026-11-24"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-the-work-after-you-open-a-pr/cover.jpg"
---

코드를 올린 다음에는 CI 결과를 기다리고 의견을 반영하고 다시 검사를 확인하는 일이 이어집니다.

Claude Code의 /ship은 PR 이후 작업을 이어서 처리하는 기능입니다. 원문은 사전 리뷰부터 이미 열어 둔 PR의 후속 처리까지 선호하는 방식으로 조정하는 법을 설명합니다. (출처: [Claude 원문](https://claude.dev/blog/the-work-after-you-open-a-pr/))

## 의견의 중요도를 먼저 정하기

금액 계산 오류와 변수 이름 제안이 동시에 달리면 먼저 고쳐야 할 항목은 명확합니다. 병합을 막을 조건을 적고 마지막 수정 커밋에 대한 검사 결과를 확인하도록 하면 자동 처리 뒤에 남은 판단이 잘 보입니다.

**이어서 읽기** · [Claude Code 데스크톱에서 미리보기부터 병합까지 이어 보기](https://euisuk-chung.github.io/2026/02/20/anthropic-research-preview-review-and-merge-with-claude-code/)
