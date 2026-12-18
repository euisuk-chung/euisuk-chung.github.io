---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.01.21) 모델이 채용 과제를 잘 풀면 어떤 능력을 다시 측정해야 할까"
description: "앤스로픽의 성능 최적화 과제를 통해 AI 사용이 허용된 기술 평가 설계를 살펴봅니다."
date: "2026-01-21"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/AI-resistant-technical-evaluations"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:01:26+09:00"
sources:
  - id: "article-e1ff5bb9-f493-4907-b4d1-2599e096f074"
    resource: "https://www.anthropic.com/research/AI-resistant-technical-evaluations"
    title: "Designing AI-resistant technical evaluations"
    last_modified: "2026-10-18T19:58:11Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-hiring/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-ai-resistant-technical-evaluations/"
---

앤스로픽은 가상 가속기에서 실행되는 프로그램의 성능을 개선하는 재택 과제를 성능 엔지니어 채용에 사용했습니다. 후보자가 평소 쓰는 편집기에서 몇 시간 동안 코드를 읽고, 병목을 추적하고, 여러 개선을 적용해 볼 수 있도록 설계한 과제였습니다. 이 특정 과제에서는 AI 사용도 허용했습니다.

## 시간 제한이 바꾼 순위

같은 제한 시간을 줬을 때 Claude Opus 4의 성과는 대다수 지원자를 앞섰고, Opus 4.5는 최고 성과를 낸 지원자 수준에 도달했습니다. 시간 제한을 풀었을 때 사람의 최고 기록이 여전히 앞섰다는 관측도 소개됩니다. 점수에서 모델의 도움과 지원자 본인의 역량을 어느 정도 분리할 수 있는지는 평가 시간과 과제 구조의 영향을 받았습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/AI-resistant-technical-evaluations))

## 새 평가로 옮겨 가져갈 질문

이 사례의 과제는 지원자가 여러 층의 최적화를 탐색하도록 만들어졌지만, 모델의 역량이 변하면서 원래 구간에서 지원자 간 차이를 읽기 어려워졌습니다. 채점 대상이 실행 시간 하나라면 그 점수로는 어떤 가설을 세우고 어디서 막혔는지 알기 어렵습니다. 지원자가 발견한 병목, 수정의 근거, 측정 결과를 설명할 수 있는지까지 보면 점수와는 다른 정보를 얻을 수 있습니다.
