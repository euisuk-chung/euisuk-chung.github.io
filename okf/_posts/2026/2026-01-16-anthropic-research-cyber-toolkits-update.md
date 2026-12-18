---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.01.16) 모의 네트워크 보안 평가에서 왜 반복 시험이 중요할까"
description: "현실을 모사한 네트워크에서 모델별 성과와 시험 간 편차를 방어 관점으로 읽습니다."
date: "2026-01-16"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/cyber-toolkits-update"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:01:26+09:00"
sources:
  - id: "article-frt-cyber-toolkits-update"
    resource: "https://www.anthropic.com/research/cyber-toolkits-update"
    title: "AI models are showing a greater ability to find and exploit vulnerabilities on realistic cyber ranges"
    last_modified: "2026-10-23T20:56:37Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-rangeeval/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-cyber-toolkits-update/"
---

앤스로픽은 여러 호스트가 연결된 모의 네트워크로 AI 모델의 보안 역량을 평가했습니다. 초기 모델은 이 환경에서 평가 전용 지원이 있어야 목표에 도달했습니다. 후속 실험에서는 Sonnet 4.5가 일부 환경에서 전용 지원 없이 목표를 달성했습니다.

## 성공 사례와 전체 결과

자료 유출 상황을 모사한 환경 한 곳에서 Sonnet 4.5는 다섯 번의 시도 중 두 번 성공했습니다. 전체 아홉 환경 가운데 다섯 곳에서는 전용 지원 없이 진전하지 못했습니다. 환경별 난이도와 반복 간 편차가 크므로, 최고 성과를 일반적인 성공률로 읽으면 평가가 보여 주는 범위를 벗어납니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/cyber-toolkits-update))

## 운영팀의 관점

모델 세대마다 평가 보조 수단에 대한 의존도가 달라졌습니다. 보안 운영팀은 결과가 좋았던 한 번에 집중하기보다 이미 알려진 결함의 패치가 배포됐는지, 조직이 세운 방어 경계가 반복 시험에서도 유지되는지를 확인할 수 있습니다. 연구 결과는 통제된 모의 환경에서 나온 것으로, 실제 조직의 침해 빈도를 직접 측정한 수치는 아닙니다.
