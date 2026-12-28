---
type: "Guide"
title: "[Anthropic][Playbooks] (26.12.21) Opus 5.6에 큰 작업을 맡길 때 스케치와 검증 기준을 함께 주는 법"
description: "화면 배치를 글로 길게 설명해도 ‘오른쪽 카드 아래’가 어느 영역인지 서로 다르게 해석할 수 있습니다."
date: "2026-12-21"
tags:
  - "Anthropic"
  - "Claude"
  - "Prompt Engineering"
resource: "https://claude.dev/blog/getting-the-most-out-of-opus-5-6/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-9eb53f07b39bb8fc0a4da076"
    resource: "https://claude.dev/blog/getting-the-most-out-of-opus-5-6/"
    title: "Getting the most out of Opus 5.6"
    last_modified: "2026-12-21"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-getting-the-most-out-of-opus-5-6/cover.jpg"
---

화면 배치를 글로 길게 설명해도 ‘오른쪽 카드 아래’가 어느 영역인지 서로 다르게 해석할 수 있습니다.

Anthropic은 Opus 5.6에 문제 전체와 스케치나 화면 캡처를 직접 제공하고 첫 결과를 본 뒤 한 차례 더 조정할 여지를 두라고 권합니다. 기본적으로 검사를 더 많이 수행하므로 원하는 테스트 범위도 알려 주는 편이 좋습니다. (출처: [Claude 원문](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/))

## 손그림 한 장을 구현 요청으로 바꾸기

모바일 주문 화면을 그려 주고 ‘합계는 스크롤해도 보이고 긴 상품명은 두 줄까지 표시해 줘’라고 덧붙입니다. 첫 결과는 좁은 화면과 긴 상품명으로 확인합니다. 그림은 위치 관계를 전달하고 문장은 그림만으로 알 수 없는 동작을 정합니다.

색상만 바꾸는 후속 요청에는 바뀐 화면 비교를, 주문 수량까지 바꾸는 요청에는 합계 계산 테스트를 포함합니다. 변경 범위에 따라 확인 방법도 달라집니다.

**이어서 읽기** · [Opus 5.5에 긴 작업을 맡길 때 중간에 방향을 잡는 법](https://euisuk-chung.github.io/2026/09/22/anthropic-research-getting-the-most-out-of-opus-5-5/)
