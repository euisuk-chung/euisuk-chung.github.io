---
type: "Guide"
title: "[Anthropic][Best practices] (26.07.21) Datadog은 왜 Claude Code에 명세부터 쓰게 했을까"
description: "같은 종류의 처리기를 여러 개 만들 때 구현을 매번 새로 생성하면 공통 규칙이 조금씩 어긋날 수 있습니다."
date: "2026-07-21"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/how-datadog-built-a-universal-machine-tool-for-claude-code"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-5249d44c69737ef136b3d524"
    resource: "https://claude.com/resources/articles/how-datadog-built-a-universal-machine-tool-for-claude-code"
    title: "How Datadog built a “universal machine tool” for Claude Code"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-how-datadog-built-a-universal-machine-tool-for-claude-code/cover.jpg"
---

같은 종류의 처리기를 여러 개 만들 때 구현을 매번 새로 생성하면 공통 규칙이 조금씩 어긋날 수 있습니다.

Datadog은 에이전트가 명세를 작성하고 결정적인 규칙을 따르는 프로그램이 그 명세에서 애플리케이션 코드를 생성하는 구조를 소개합니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-datadog-built-a-universal-machine-tool-for-claude-code))

## 명세가 바뀌면 어디까지 달라질까

이벤트에 선택 필드 하나를 추가한 명세를 넣고 변경된 코드를 비교합니다. 동일한 명세를 두 번 넣어 출력이 같은지도 봅니다. 의도한 변경과 생성 과정의 편차를 구분할 수 있는 시험입니다.

**이어서 읽기** · [구조화 출력이 보장하는 것과 따로 검사할 값](https://euisuk-chung.github.io/2025/11/14/anthropic-research-structured-outputs-on-the-claude-developer-platform/)
