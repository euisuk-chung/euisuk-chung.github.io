---
type: "Blog Post"
title: "[Anthropic][Science] (26.10.16) Claude는 양자 회로의 비용을 어떻게 줄였나"
description: "정답을 검사할 수 있는 양자 회로 과제에서 설계를 비교한 방법과 결과의 범위를 설명합니다."
date: "2026-10-16"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/designing-efficient-quantum-circuits"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:29:49+09:00"
sources:
  - id: "article-1a31dab5-1fa2-44b2-99c2-c58441acc85b"
    resource: "https://www.anthropic.com/research/designing-efficient-quantum-circuits"
    title: "Designing more efficient quantum circuits with Claude"
    last_modified: "2026-10-20T03:29:32Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-designing-efficient-quantum-circuits/"
---

## 양자 회로에서는 어떤 설계가 더 싼가

앤스로픽 연구진은 화학, 최적화, 물리 시뮬레이션, 수론에서 뽑은 양자 회로 과제 8개를 제공하고 정확성과 비용을 자동 평가했습니다. 같은 계산을 하는 회로도 쓰는 큐비트의 수와 실행할 게이트의 수, 임시 정보를 정리하는 방법에 따라 하드웨어 요구가 달라집니다.

## 정해진 순서로 실행하기 좋은 계산을 골랐습니다

연구 중 한 최적화 과제에서는 입력에 따라 계산 순서가 바뀌는 디코더를 쓰면 같은 회로에서 경우마다 달라질 수 있는 경로를 다뤄야 했습니다. Claude는 각 단계가 일정한 형태로 반복되는 다른 디코딩 방식을 적용해 회로를 단순하게 만들었습니다. 정답을 검사하고 여러 후보의 비용을 비교할 수 있었기 때문에 설계 변경이 가져온 이득을 확인할 수 있었습니다.

일부 과제에서 앞서 공개된 설계보다 큰 자원 절감이 보고됐습니다. 물리 장치에서 실제로 얼마나 빠르게 실행할지는 오류율과 제어에 드는 비용을 포함한 별도의 문제입니다.

[Anthropic Research 원문](https://www.anthropic.com/research/designing-efficient-quantum-circuits)
