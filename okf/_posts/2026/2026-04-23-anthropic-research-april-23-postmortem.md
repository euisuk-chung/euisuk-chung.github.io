---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.04.23) 4월 Claude Code 품질 문제를 일으킨 세 가지 변경"
description: "Claude Code 품질 보고를 계기로 기본 추론 설정, 캐시 처리, 시스템 지시를 조사한 앤스로픽의 회고를 정리합니다."
date: "2026-04-23"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/april-23-postmortem"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-d99b3e41-18b4-45ac-b09c-fc7796568d86"
    resource: "https://www.anthropic.com/research/april-23-postmortem"
    title: "An update on recent Claude Code quality reports"
    last_modified: "2026-10-18T21:26:26Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-april-23-postmortem/"
---

## 하나의 증상에 여러 제품 변경이 겹쳤습니다

앤스로픽에 따르면 3월 4일 기본 추론 강도를 높음에서 중간으로 낮추자 일부 작업의 품질이 낮아졌습니다. 이어서 일정 시간 쓰지 않은 세션에서 과거 추론을 한 번만 정리하려던 캐시 변경에 오류가 생겨, 이후 모든 턴에서 이전 추론이 제거되는 문제가 발생했습니다. 다른 배포에서는 답을 짧게 하려는 시스템 지시가 다른 변경과 결합해 코딩 품질에 영향을 줬습니다.

## 기본 설정과 제품 수준의 처리도 평가합니다

세 변경은 다른 시점과 모델에 영향을 주었고, 회사는 4월 20일 버전 2.1.116까지 해결했다고 발표했습니다. 보고서에서 직접 API와 추론 시스템은 영향을 받지 않았습니다. 세션을 재개한 뒤 여러 차례 편집하는 식으로 실제 사용자 경로를 반복해야 단일 요청 시험에서 드러나지 않는 오류를 확인할 수 있습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/april-23-postmortem)
