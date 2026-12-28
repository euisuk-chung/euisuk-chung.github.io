---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.12.09) 도구의 답을 기다리는 동안 에이전트가 할 수 있는 일"
description: "테스트가 5분 걸린다면 그동안 바뀐 함수의 문서를 읽어 둘 수 있습니다."
date: "2026-12-09"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/async-tools"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-1d9e9ff7a36c0f55144c4998"
    resource: "https://claude.com/resources/articles/async-tools"
    title: "Keep agents working while they wait for tools"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-async-tools/cover.jpg"
---

테스트가 5분 걸린다면 그동안 바뀐 함수의 문서를 읽어 둘 수 있습니다.

Anthropic은 테스트 실행이나 큰 데이터 분석처럼 오래 걸리는 호출을 비동기로 처리하는 기능을 소개합니다. 먼저 요청한 도구의 결과가 없어도 진행할 일이 있어야 시간을 아낄 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/async-tools))

## 먼저 해도 되는 일 구분하기

실행 중인 테스트와 무관한 변경 목록은 미리 정리할 수 있습니다. 성공 여부를 담은 배포 공지는 결과가 돌아온 뒤에 확정해야 합니다. 기다리는 구간과 결과에 의존하는 구간을 분리하면 병렬 실행의 한계가 보입니다.

**이어서 읽기** · [Claude Code가 작업마다 실행 절차를 새로 짜는 방식](https://euisuk-chung.github.io/2026/06/02/anthropic-research-a-harness-for-every-task-dynamic-workflows-in-claude-code/)
