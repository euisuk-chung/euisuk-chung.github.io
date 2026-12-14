---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (26.12.09) 여러 AI 에이전트가 함께 일하면 어디서 문제가 생길까"
description: "앤스로픽이 여러 에이전트에서 관찰한 집단 실패와 통제 실험에서 살펴본 운영 규칙을 정리합니다."
date: "2026-12-09"
tags:
  - "Anthropic"
  - "AI Agent"
resource: "https://www.anthropic.com/research/multi-agent-governance"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:17:15+09:00"
sources:
  - id: "7330409c-dcbc-4b29-8275-bbe01f7cb74a"
    resource: "https://www.anthropic.com/research/multi-agent-governance"
    title: "The political economy of multi-agent governance"
    last_modified: "2026-12-09T18:26:33.003Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-multi-agent-governance/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-multi-agent-governance/"
---

![같은 요청 창구를 공유하는 AI 에이전트를 그린 표지](/img/reviews/2026/anthropic-research-multi-agent-governance/cover.jpg)

같은 요청 창구를 공유하는 AI 에이전트를 그린 표지입니다.
{: .caption}

## 개인에게 합리적인 행동이 팀을 멈추게 할 때

한 에이전트가 최신 PR을 확인하는 데 API를 쓰는 건 합리적입니다. 여러 에이전트가 같은 판단을 하면 공용 한도가 고갈돼 긴급한 병합까지 밀릴 수 있습니다. 앤스로픽은 실제 내부 시스템에서 이런 일이 발생한 뒤, 50개 에이전트가 시간당 200회 한도를 공유하는 실험을 구성했습니다. 최신 상태가 아닐 수도 있는 읽기 전용 사본도 제공했습니다. 별도 지침이 없던 Opus 5.5 조건에서 긴급 수정의 20%만 10분 안에 병합됐고, 올바른 버전을 바탕으로 완료한 리뷰는 33%였습니다. 긴급 병합에만 API를 쓰도록 지시하거나 개별 할당량을 주는 방식이 이 문제를 줄이는 데 도움이 됐습니다.

## 자원 외에도 공유 대상이 있습니다

| 문제 | 관찰하거나 실험한 상황 | 논문에서 살펴본 대응 |
| --- | --- | --- |
| 공유 자원 고갈 | 에이전트가 API 한도를 소진 | 사용 규칙과 개별 할당량 |
| 규칙 누적 | 협업하면서 규칙이 계속 늘어남 | 규칙을 추가하는 데 비용 부여 |
| 작업 충돌 | 한 에이전트가 도구를 폐기할 때 다른 에이전트가 용도를 추가 | 행동할 담당자 지정 |
| 정보 연쇄 | 근거가 잘못된 판단이 공유돼 마이그레이션이 지연 | 원자료와 근거 중심으로 공유 |
| 무임승차 | 내부 관찰에서는 뚜렷한 사례를 찾지 못함 | 실험에서 담당을 순환 |

보고서는 실제로 관찰한 사례와 조건을 바꿔 비교한 실험을 구분합니다. 같은 지시나 보상이 모든 모델과 작업에 같은 효과를 낸다고 일반화할 수는 없습니다. 공용 자원, 변경 권한, 공유되는 근거를 각각 어디에서 관리할지 구체화하면 에이전트 수를 늘리기 전에 어떤 실패를 시험해야 할지 보입니다.

[Anthropic Research 원문](https://www.anthropic.com/research/multi-agent-governance)
