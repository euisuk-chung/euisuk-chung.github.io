---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.07.08) 이중 용도 지식에 대한 접근을 어떻게 제한할까"
description: "앤스로픽과 AE Studio가 연구한 선택적 접근 제한의 목적과 평가해야 할 범위를 정리합니다."
date: "2026-07-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/off-switch-dual-use"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-9d3cf2ae-5c67-4f44-a925-2e486bb0b9ca"
    resource: "https://www.anthropic.com/research/off-switch-dual-use"
    title: "An off switch for dual-use knowledge in AI models"
    last_modified: "2026-10-13T18:00:38Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-off-switch-dual-use/"
---

## 유익한 활용과 악용의 위험이 겹칠 때

같은 분야의 지식이 방어나 공익 연구에 쓰이면서 악용에도 기여할 수 있습니다. 앤스로픽과 AE Studio의 연구는 이중 용도 지식과 관련된 모델의 능력을 필요한 범위에서 제한하고, 그 바깥의 일반 작업 수행은 유지하는 접근을 소개했습니다.

## 제한을 평가할 때 보아야 할 것

어떤 위험을 줄이는지와 함께 적용한 제한이 정상 요청을 얼마나 가로막는지 살펴야 합니다. 제한이 있는 한 모델의 실험에서 좋은 결과가 나오더라도, 다른 모델이나 배포 환경에서도 같은 효과가 나오는지는 별도로 검증해야 합니다. 글은 제한의 실험적 가능성을 살핀 것으로, 운영 환경에서 접근 권한과 감독을 설계하는 데 참고할 수 있습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/off-switch-dual-use)
