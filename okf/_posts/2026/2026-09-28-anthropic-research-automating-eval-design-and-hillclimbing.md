---
type: "Guide"
title: "[Anthropic][Playbooks] (26.09.28) 평가를 자동으로 만들 때 점수만 높아지는 함정 피하기"
description: "모든 모델이 만점을 받는 문제로는 다음 변경이 도움이 됐는지 알기 어렵습니다."
date: "2026-09-28"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/automating-eval-design-and-hillclimbing/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-5f38f7da2d8e299dcd0c59a4"
    resource: "https://claude.dev/blog/automating-eval-design-and-hillclimbing/"
    title: "Automating eval design and hillclimbing with Claude"
    last_modified: "2026-09-28"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-automating-eval-design-and-hillclimbing/cover.jpg"
---

모든 모델이 만점을 받는 문제로는 다음 변경이 도움이 됐는지 알기 어렵습니다.

Anthropic은 평가 과제를 만들고 반복적으로 성능을 개선할 때 상위 모델도 더 나아질 여지가 있는 난도와 신뢰할 수 있는 채점 기준을 확보하라고 설명합니다. (출처: [Claude 원문](https://claude.dev/blog/automating-eval-design-and-hillclimbing/))

## 낯선 사례를 따로 보관하기

반복해서 볼 개발용 문제와 마지막에 확인할 문제를 나눕니다. 개발용 표에서는 누락이 줄었는데 새 표에서 그대로라면 특정 열 이름에만 맞춘 것은 아닌지 봅니다. 실제 오류의 다양성도 평가 대상입니다.

**이어서 읽기** · [여섯 팀이 새 모델을 평가할 때 지키는 네 가지 원칙](https://euisuk-chung.github.io/2026/12/17/anthropic-research-how-teams-evaluate-new-models/)
