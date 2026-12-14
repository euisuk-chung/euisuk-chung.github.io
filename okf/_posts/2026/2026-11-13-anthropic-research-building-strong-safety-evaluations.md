---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.11.13) AI 안전성 평가를 어떻게 설계하고 검증할까"
description: "안전성 평가에서 실제 배포 환경을 맞추고, 채점의 지름길을 줄여 결과의 범위를 명확히 하는 방법을 정리합니다."
date: "2026-11-13"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/building-strong-safety-evaluations"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "665e09c9-5d50-48f0-98b5-c6eb73e59198"
    resource: "https://www.anthropic.com/research/building-strong-safety-evaluations"
    title: "Building strong safety evaluations"
    last_modified: "2026-11-17T13:46:19.009Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-building-strong-safety-evaluations/"
---

## 먼저 측정할 행동을 정합니다

안전성 평가는 모델이 어떤 작업을 해낼 수 있는지와 함께, 주어진 맥락에서 응답이 피해에 기여할지를 묻습니다. 보고서는 같은 모델이라도 언어, 제품 화면, 도구 접근 권한, 여러 차례 이어지는 대화에 따라 결과가 달라질 수 있다고 설명합니다. 실제 배포할 환경에서 우려하는 행동을 좁힌 다음, 그 환경을 닮은 문항을 만드는 게 출발점입니다.

## 응답 대신 다른 것을 재고 있지는 않은지 봅니다

정답이 훈련 자료에 들어 있었거나 평가 환경 어딘가에 노출돼 있으면, 높은 점수는 안전 행동 대신 기억이나 채점 방식의 허점을 반영할 수 있습니다. 앤스로픽이 예로 든 API 단일 턴 평가에서는 최근 모델들의 무해한 응답률이 94~98% 사이에 모였습니다. 모델을 구분하기에는 점수가 몰리지만, 기존에 발견한 실패가 되돌아오는지 시험하는 데는 여전히 쓸 수 있습니다. 여러 턴 평가에서는 더 큰 폭의 차이가 나타났습니다.

## 보고서에는 점수가 나온 조건을 남깁니다

언어, 대화 길이, 사용할 수 있는 도구와 채점자 검증 방법을 함께 공개하면 독자가 자기 배포 환경에 결과를 적용할 수 있는지 판단할 수 있습니다. 더 어려운 평가를 만들 때도 함정 질문을 추가하기보다, 원래 보려던 행동을 유지하면서 현실의 요청과 맥락을 더 잘 담는 것이 연구진이 강조한 방향입니다.

[Anthropic Research 원문](https://www.anthropic.com/research/building-strong-safety-evaluations)
