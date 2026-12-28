---
type: "Guide"
title: "[Anthropic][Agents] (26.06.02) Claude Code가 작업마다 실행 절차를 새로 짜는 방식"
description: "처음에는 파일이 몇 개나 바뀔지 몰라 반복 횟수를 정하기 어려운 작업이 있습니다."
date: "2026-06-02"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-9e0e781f7a66e30fcb684dff"
    resource: "https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/"
    title: "A harness for every task: dynamic workflows in Claude Code"
    last_modified: "2026-09-24"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-a-harness-for-every-task-dynamic-workflows-in-claude-code/cover.jpg"
---

처음에는 파일이 몇 개나 바뀔지 몰라 반복 횟수를 정하기 어려운 작업이 있습니다.

동적 워크플로에서는 Claude Code가 일을 분해하고 여러 에이전트의 실행과 결과 수집을 조정하는 코드를 작성합니다. 남은 오류에 따라 다음 작업을 만들 수도 있습니다. (출처: [Claude 원문](https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/))

## 끝나는 조건은 먼저 정하기

문서의 깨진 링크를 정리한다면 새 오류가 없는 경우와 같은 오류만 계속 남는 경우를 구별합니다. 전자는 완료로, 후자는 검토 대기로 기록하고 최대 반복 횟수도 둡니다. 같은 링크를 끝없이 확인하는 일을 피할 수 있습니다.

**이어서 읽기** · [목표를 달성할 때까지 돌릴까, 일정마다 실행할까](https://euisuk-chung.github.io/2026/06/30/anthropic-research-getting-started-with-loops/)
