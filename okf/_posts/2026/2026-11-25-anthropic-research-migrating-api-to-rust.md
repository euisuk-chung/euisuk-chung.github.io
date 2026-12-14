---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.11.25) Messages API를 Rust로 옮길 때 무엇으로 동작을 검증했나"
description: "Messages API의 Rust 전환에서 운영 시스템을 기준으로 동작 차이를 찾고 수정한 과정을 정리합니다."
date: "2026-11-25"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/migrating-api-to-rust"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:17:15+09:00"
sources:
  - id: "6ab063ed-0956-403d-ae0e-cc1316bb6b91"
    resource: "https://www.anthropic.com/research/migrating-api-to-rust"
    title: "Migrating our Messages API to Rust"
    last_modified: "2026-11-25T16:27:43.869Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-migrating-api-to-rust/"
---

## 언어 경계가 부분 전환의 비용이 됐습니다

앤스로픽은 모델 스트림을 파싱하는 부분을 Rust로 옮겨 API의 CPU 사용량을 약 8~10% 낮췄습니다. 하지만 토큰마다 Python과 Rust의 경계를 세 번 건너게 되면서 추가 복잡성이 생겼습니다. 전체 경로를 새로 만드는 과정에서는 구현 속도보다 운영 중인 API와 같은 동작을 하는지 판단하는 일이 더 어려웠습니다.

## 실제 서비스에 대조해 비교 기준을 만들었습니다

기존 통합 테스트 약 700개는 출발점이었지만 일부는 Python 구현에 의존했습니다. 포팅한 테스트를 감사했을 때 약해진 단언문을 100개 넘게 발견하기도 했습니다. 팀은 기존 API를 비교 기준으로 삼아 실제 요청을 새 구현에서도 따라가며, 응답을 만드는 중간 단계가 어디에서 달라지는지 확인했습니다. 모델 출력은 같은 요청에서도 달라질 수 있어, 운영 결과의 문자열을 단순 비교하는 것으로는 차이의 원인을 알아내기 어렵습니다.

## 같은 오류를 한 번에 고칠 수 있도록 묶었습니다

차이가 발생한 처리 단계와 프롬프트 부분, 최초 차이 위치와 길이 차를 조합하면 비슷한 오류에 공통 표식을 붙일 수 있습니다. 에이전트는 샌드박스에서 빠르게 수정안을 확인하고, 운영 요청을 따라가는 더 느린 비교로 그 오류가 다시 나타나는지 확인했습니다. 고객 요청을 직접 볼 수 없는 환경에서 어디가 달라졌는지 재현 가능한 단서로 바꾼 것이 이 전환에서 중요한 작업이었습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/migrating-api-to-rust)
