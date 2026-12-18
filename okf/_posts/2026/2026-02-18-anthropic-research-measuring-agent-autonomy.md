---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (26.02.18) Claude Code의 자율성은 세션에서 어떻게 달라졌나"
description: "Claude Code 세션과 API 도구 호출로 실행 시간과 사용자의 개입 방식을 살펴봅니다."
date: "2026-02-18"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/measuring-agent-autonomy"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:01:26+09:00"
sources:
  - id: "article-f395acd2-a2d8-4a05-85cc-b50a16eaa7d3"
    resource: "https://www.anthropic.com/research/measuring-agent-autonomy"
    title: "Measuring AI agent autonomy in practice"
    last_modified: "2026-11-13T17:02:43.445Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-autonomy/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-measuring-agent-autonomy/"
---

Claude Code가 중간에 멈추지 않고 진행한 시간은 얼마나 될까요? 앤스로픽은 Claude Code 세션과 공개 API의 도구 호출을 나누어 수백만 건의 상호작용을 분석했습니다. 전자에서는 시작부터 종료까지 이어지는 작업을, 후자에서는 더 다양한 사용처에서 이뤄진 개별 행동을 관찰했습니다.

## 길어진 실행과 달라진 개입

연구진은 Claude Code가 작업을 시작해 멈출 때까지를 한 턴으로 잡았습니다. 한 세션에는 여러 턴이 들어갈 수 있습니다. 한 턴의 실행 시간 중앙값은 약 45초로 큰 변화가 없었습니다. 반면 긴 순서로 상위 0.1%에 해당하는 경계값은 세 달 사이 25분 미만에서 45분 이상으로 늘었습니다. 변화가 모델 출시 시점마다 계단식으로 나타나지 않았다는 점은, 어떤 작업을 맡기고 언제 기다릴지를 사용자가 배우는 과정도 함께 보아야 한다는 근거입니다.

완전 자동 승인은 신규 사용자의 세션에서 약 20%였고 경험이 쌓이면 40%를 넘었습니다. 숙련 사용자는 개별 행동을 일일이 승인하는 일은 줄였지만 세션 도중 개입은 더 자주 했습니다. 가장 복잡한 작업에서는 Claude Code가 스스로 멈추어 확인한 빈도가 사용자가 실행을 끊은 빈도의 두 배 이상이었습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/measuring-agent-autonomy))

## 두 데이터로 답할 수 있는 질문

API 데이터에서는 개별 호출을 볼 수 있어 소프트웨어 개발이 에이전트 활동의 약 절반이라는 추정이 가능했습니다. 서로 독립적인 API 요청을 하나의 세션으로 안정적으로 묶기는 어려웠습니다. 개입 시점이나 무인 실행 시간을 해석할 때에는 세션을 연결할 수 있는 Claude Code 관측치를 사용해야 합니다.
