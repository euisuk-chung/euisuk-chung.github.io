---
type: "Blog Post"
title: "[Anthropic][Science] (26.06.05) NMR 스펙트럼에서 분자 구조를 거꾸로 추정할 수 있을까"
description: "분자 구조에서 스펙트럼을 예측하는 것과 스펙트럼에서 구조를 찾는 실험의 차이를 설명합니다."
date: "2026-06-05"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/making-claude-a-chemist"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-ed5216ce-4c7a-4756-a0a4-63e8bb25d50b"
    resource: "https://www.anthropic.com/research/making-claude-a-chemist"
    title: "Making Claude a chemist"
    last_modified: "2026-11-13T22:37:05.639Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-making-claude-a-chemist/"
---

## 두 방향을 따로 시험했습니다

NMR 스펙트럼에는 분자 안 원자들이 놓인 환경에 관한 정보가 담깁니다. 구조를 보고 신호가 어디에 나타날지 예상하는 과제와, 관측된 신호와 분자식에서 가능한 구조를 찾는 과제는 방향이 반대입니다. 앤스로픽은 예측에는 20개 분자, 역추정에는 15개 과제를 사용했습니다.

## 쉬운 문제와 어려운 문제에 주어진 정보가 달랐습니다

비교적 단순한 여덟 문제에서 Opus 4.7은 반복 평가마다 올바른 구조를 찾아냈다고 보고했습니다. 어려운 일곱 문제에는 출발 물질에 관한 단서도 주었습니다. 따라서 두 점수를 비교할 때 과제의 난이도와 추가 정보의 효과가 함께 반영됩니다. 시험에 포함되지 않은 입체화학과 복잡한 분자에도 같은 결과가 나오는지는 별도로 확인해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/making-claude-a-chemist)
