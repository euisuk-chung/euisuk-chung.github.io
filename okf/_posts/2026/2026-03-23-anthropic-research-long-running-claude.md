---
type: "Blog Post"
title: "[Anthropic][Science] (26.03.23) 여러 세션에 걸친 과학 계산을 무엇으로 검증할까"
description: "과학 계산 코드에서 기준 구현과 비교하고 작업 기록을 보존하는 장시간 에이전트 방법을 살펴봅니다."
date: "2026-03-23"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/long-running-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:55:22+09:00"
sources:
  - id: "article-post-science-long-running-tasks"
    resource: "https://www.anthropic.com/research/long-running-claude"
    title: "Long-running Claude for scientific computing"
    last_modified: "2026-10-09T17:03:29Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-longrun/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-long-running-claude/"
---

## 결과를 대조할 기준을 먼저 준비합니다

앤스로픽 연구자는 우주론 계산에 쓰이는 볼츠만 방정식 풀이 도구를 새로 구현하는 사례를 소개했습니다. 새 솔버가 맞는지 판단할 때 기존에 신뢰하던 구현과 같은 입력의 결과를 비교할 수 있습니다. 문제의 범위와 허용 오차를 구체화해 두면 구현자가 여러 시도를 하면서도 같은 기준으로 진행 여부를 검사할 수 있습니다.

## 세션이 바뀌어도 진행 상황을 다시 읽을 수 있게 합니다

작업 계획과 해결되지 않은 오류, 테스트 결과를 대화 밖의 파일과 Git 기록에 남겼습니다. 다음 세션은 이 기록에서 무엇을 바꿨고 어떤 비교를 더 해야 하는지 확인합니다. 이 접근은 기준 결과가 있는 코드 재구현에서 적합성이 높습니다. 실제 물리 모형 자체가 맞는지 판단하는 일에는 관측 데이터와 분야 지식이 따로 필요합니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/long-running-claude))
