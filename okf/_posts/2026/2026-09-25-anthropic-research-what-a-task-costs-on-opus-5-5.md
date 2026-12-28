---
type: "Guide"
title: "[Anthropic][Playbooks] (26.09.25) 마지막 입력이 12만 토큰인데 누적 입력은 왜 280만일까"
description: "세션 끝에 표시된 컨텍스트 크기는 대화 내내 모델이 처리한 입력의 합계와 다릅니다."
date: "2026-09-25"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/what-a-task-costs-on-opus-5-5/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-155f49d4486d95880da14f7a"
    resource: "https://claude.dev/blog/what-a-task-costs-on-opus-5-5/"
    title: "What a task costs on Opus 5.5"
    last_modified: "2026-09-25"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-what-a-task-costs-on-opus-5-5/cover.jpg"
---

세션 끝에 표시된 컨텍스트 크기는 대화 내내 모델이 처리한 입력의 합계와 다릅니다.

Anthropic의 Opus 5.5 비용 예시는 2만 토큰에서 시작해 12만 토큰까지 커지는 40턴 작업입니다. 턴당 입력을 평균 7만으로 보면 누적 입력은 약 280만 토큰입니다. (출처: [Claude 원문](https://claude.dev/blog/what-a-task-costs-on-opus-5-5/))

## 280만에 단일 요금을 곱할 수 없는 이유

여러 차례에 걸쳐 앞부분을 다시 읽기 때문에 재사용한 토큰도 합계에 들어갑니다. 실제 청구액을 구하려면 새로 읽은 입력과 캐시 쓰기, 캐시 읽기를 나누고 모델이 생성한 출력까지 더해야 합니다.

**이어서 읽기** · [Claude 호출 비용을 줄이기 전에 도구 대기 시간을 재는 이유](https://euisuk-chung.github.io/2026/09/08/anthropic-research-reducing-cost-and-improving-performance-with-claude-platform/)
