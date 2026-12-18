---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.02.05) 코딩 에이전트 점수는 실행 환경에 얼마나 민감할까"
description: "Terminal-Bench 2.0에서 자원 상한에 따라 인프라 오류율과 성공률이 달라진 이유를 살펴봅니다."
date: "2026-02-05"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/infrastructure-noise"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:01:26+09:00"
sources:
  - id: "article-15c5f0b4-11a3-4226-91a9-2d29fe681924"
    resource: "https://www.anthropic.com/research/infrastructure-noise"
    title: "Quantifying infrastructure noise in agentic coding evals"
    last_modified: "2026-10-18T21:26:37Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-infranoise/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-infrastructure-noise/"
---

코딩 에이전트 평가는 제출된 답안을 채점하는 데서 끝나지 않습니다. 에이전트가 코드를 쓰고 테스트를 실제로 실행하므로 CPU와 메모리 정책도 결과에 들어갑니다. 앤스로픽은 같은 모델, 실행 구성, 과업으로 Terminal-Bench 2.0을 반복하면서 자원 제한만 바꿨습니다.

## 오류를 줄이는 구간과 풀이가 바뀌는 구간

권장 자원을 엄격하게 상한으로 적용했을 때 인프라 오류율은 5.8%였습니다. 상한을 권장치의 세 배로 올리자 2.1%로 낮아졌지만 이 구간에서 과제 성공률 변화는 통계적 잡음 범위 안이었습니다. 제한을 없애자 인프라 오류율은 0.5%까지 떨어졌고, 가장 엄격한 조건에 비해 성공률은 6%포인트 높았습니다.

세 배 이후에는 오류율 감소보다 성공률 상승이 더 컸습니다. 일시적인 자원 급증으로 작업이 중단되는 경우를 줄이는 것에 더해, 큰 의존성을 받아 설치하거나 비용이 큰 테스트를 끝내는 풀이 자체가 가능해졌습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/infrastructure-noise))

## 리더보드 수치를 비교할 때

권장 자원량을 맞췄더라도 순간 초과를 어떻게 처리하는지에 따라 결과가 달라집니다. 같은 벤치마크 이름 아래에서도 CPU·메모리 제한 방식과 인프라 실패 분류를 같이 기록해야 모델의 차이와 실행 환경의 차이를 해석할 수 있습니다.
