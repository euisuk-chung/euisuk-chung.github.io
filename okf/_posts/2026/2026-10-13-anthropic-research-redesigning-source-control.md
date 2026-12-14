---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.10.13) 하루 3만 건의 변경을 처리한 소스 관리 설계"
description: "앤스로픽이 대규모 모노레포에서 Scion을 만든 이유와 필요한 객체만 가져오는 방식의 효과를 살펴봅니다."
date: "2026-10-13"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/redesigning-source-control"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:29:49+09:00"
sources:
  - id: "article-668809e8-22cc-422e-b29a-e02790f7e697"
    resource: "https://www.anthropic.com/research/redesigning-source-control"
    title: " Redesigning source control at Anthropic"
    last_modified: "2026-10-20T03:28:40Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-redesigning-source-control/"
---

## 코드 작성보다 저장소 접근이 느려질 때

앤스로픽은 하루에 병합한 변경이 2026년 5월 약 2,500건에서 9월 30,000건 이상으로 증가했다고 보고했습니다. CI와 여러 에이전트에서 큰 모노레포의 파일을 가져오고 이력을 조회하면서 소스 관리 구간이 비용을 차지했습니다. 팀은 내부 시스템 Scion으로 모노레포를 이전했습니다.

## 필요한 객체를 가리키면 캐시가 답합니다

클라이언트는 필요한 파일 트리부터 살피고, 로컬에 없는 트리나 파일 객체만 요청합니다. 같은 객체의 내용은 변하지 않으므로 가까운 캐시가 먼저 응답할 수 있습니다. 작업 노드와 지역 캐시에 이미 필요한 객체가 있으면 중앙 서버에 큰 묶음을 만들어 달라고 할 필요가 줄어듭니다.

이 구성이 적용된 내부 환경에서 앤스로픽은 CI 및 연구 작업의 체크아웃이 수분에서 수초로 줄었고 CI CPU 용량에서 개선이 있었다고 보고했습니다. 기존 저장소 크기와 병합 빈도, 캐시를 공유하는 방식이 다른 환경에서는 효과가 달라질 수 있습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/redesigning-source-control)
