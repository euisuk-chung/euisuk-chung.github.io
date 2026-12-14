---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.04.14) 더 약한 모델이 강한 모델을 가르치는 방법을 자동으로 찾다"
description: "앤스로픽의 자동 정렬 연구에서 약한 교사 모델의 감독을 개선한 실험과 배포 규모에서 남은 차이를 살펴봅니다."
date: "2026-04-14"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/automated-alignment-researchers"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-ad54d5ba-dc4f-441e-b1a7-6575c9600235"
    resource: "https://www.anthropic.com/research/automated-alignment-researchers"
    title: "Automated Alignment Researchers: Using large language models to scale scalable oversight"
    last_modified: "2026-10-09T16:50:19Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-automated-alignment-researchers/"
---

## 작은 교사의 감독으로 어디까지 나아갈 수 있나

연구진은 능력이 더 강한 모델을 약한 교사 모델이 제공하는 답변으로 학습시키는 문제를 선택했습니다. 성공은 강한 모델이 얻을 수 있는 기준 성능과 약한 교사의 기준 성능 사이에서, 새 방법이 차이를 얼마나 회복하는지로 측정했습니다. 이 구조를 사용하면 자동 연구 에이전트가 제안한 방법을 같은 점수로 비교할 수 있습니다.

## 새로운 자료와 큰 모델에서도 되는지 시험합니다

일부 방법은 처음 보지 못한 수학·코드 평가에서도 효과가 있었지만, 두 분야에서 결과가 다르게 나온 방법도 있었습니다. 연구진은 가장 성과가 좋았던 한 방법을 Sonnet 4와 운영 훈련 인프라에 적용했을 때 통계적으로 뚜렷한 개선을 확인하지 못했다고 보고했습니다. 점수로 정의하기 쉬운 좁은 연구와 감독 자체가 어려운 대규모 배포는 별도 평가가 필요합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/automated-alignment-researchers)
