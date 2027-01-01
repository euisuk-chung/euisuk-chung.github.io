---
type: "Guide"
title: "[Anthropic][Best practices] (25.09.29) Claude Agent SDK로 첨부 파일까지 읽는 업무 만들기"
description: "메일 제목에 ‘청구서’가 있어도 정작 금액과 지급일은 첨부 PDF에 들어 있는 경우가 많습니다."
date: "2025-09-29"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-f30d1324bc3796457e6421b6"
    resource: "https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk"
    title: "Building agents with the Claude Agent SDK"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-building-agents-with-the-claude-agent-sdk/cover.jpg"
---

메일 제목에 ‘청구서’가 있어도 정작 금액과 지급일은 첨부 PDF에 들어 있는 경우가 많습니다.

![편지 봉투에서 꺼낸 첨부 문서의 표를 확대하는 돋보기]({{site.baseurl}}/img/reviews/2025/anthropic-research-building-agents-with-the-claude-agent-sdk/cover.jpg)

메일 에이전트는 첨부 PDF를 텍스트로 변환해 본문에 없는 정보를 찾을 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk))
{: .caption}

Claude Agent SDK 소개 글은 에이전트가 필요한 맥락을 모으고 도구로 작업한 뒤 결과를 확인하는 과정을 메일 처리 사례로 설명합니다. (출처: [Claude 원문](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk))

## 메일 한 통으로 끝까지 시험하기

본문에는 이전 견적, 첨부 파일에는 확정 금액을 넣습니다. 결과에 금액과 출처 파일명이 함께 있어야 어느 쪽을 읽었는지 알 수 있습니다. 첨부가 열리지 않을 때는 빈 값과 실패 이유를 남겨야 재처리할 수 있습니다.

**이어서 읽기** · [Claude Code 팀이 검증에 쓰는 세 종류의 테스트](https://euisuk-chung.github.io/2026/11/16/anthropic-research-how-the-claude-code-team-thinks-about-verification/)
