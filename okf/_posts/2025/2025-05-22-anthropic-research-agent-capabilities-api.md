---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.05.22) 긴 작업을 이어 가는 에이전트에 파일과 캐시가 필요한 이유"
description: "보고서 한 건을 완성하려면 원본 파일을 여러 번 읽고 중간에 계산도 해야 합니다."
date: "2025-05-22"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/agent-capabilities-api"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-6cce8a7839de26da65281b4d"
    resource: "https://claude.com/resources/articles/agent-capabilities-api"
    title: "New capabilities for building agents on the Anthropic API"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-agent-capabilities-api/cover.jpg"
---

보고서 한 건을 완성하려면 원본 파일을 여러 번 읽고 중간에 계산도 해야 합니다. 매번 같은 자료를 어떻게 전달할까요?

![파일을 담은 폴더와 유효 시간을 나타내는 시계]({{site.baseurl}}/img/reviews/2025/anthropic-research-agent-capabilities-api/cover.jpg)

Files API로 원본을 다시 참조할 수 있고, 프롬프트 캐시로 반복되는 입력을 재사용할 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/agent-capabilities-api))
{: .caption}

Anthropic은 Files API로 파일을 다시 참조하고, 코드 실행 도구로 계산하며, MCP 커넥터로 외부 도구를 호출하는 방식을 소개했습니다. 프롬프트 캐시에는 기존 5분 외에 1시간 옵션도 추가했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/agent-capabilities-api))

## 파일을 보관하는 시간과 입력을 재사용하는 시간

오전에 올린 설문 파일로 오후에 다른 표를 만들면 파일 식별자는 다시 쓸 수 있어도 캐시 유효 시간은 지났을 수 있습니다. 같은 입력을 얼마나 자주 읽는지 계산한 뒤 긴 캐시의 추가 쓰기 비용을 감수할지 결정하는 편이 좋습니다.

**이어서 읽기** · [Claude Code가 도구 목록을 바꿀 때 캐시를 신경 쓰는 이유](https://euisuk-chung.github.io/2026/04/30/anthropic-research-lessons-from-building-claude-code-prompt-caching-is-everything/)
