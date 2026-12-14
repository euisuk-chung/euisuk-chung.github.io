---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.04.07) Mythos Preview 보안 평가가 배포 판단에 반영된 이유"
description: "모델의 강화된 보안 역량을 관찰한 앤스로픽이 제한적 배포와 방어 협력을 선택한 배경을 정리합니다."
date: "2026-04-07"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/mythos-preview"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-f9f6d83a-2b65-4cb5-a290-35b880724595"
    resource: "https://www.anthropic.com/research/mythos-preview"
    title: "Assessing Claude Mythos Preview’s cybersecurity capabilities"
    last_modified: "2026-10-23T20:56:35Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-mythos-preview/"
---

## 측정 결과가 배포 결정으로 이어졌습니다

앤스로픽은 Claude Mythos Preview가 여러 보안 관련 시험에서 이전 평가 모델보다 높은 능력을 보였다고 발표했습니다. 이 능력으로 소프트웨어를 더 빨리 고칠 수도 있지만, 제공 대상과 도구 권한에 따라 위험이 커질 수 있습니다. 발표 당시에는 일반 출시 대신 Project Glasswing을 통한 제한적 방어 협력을 택했다고 설명했습니다.

## 어떤 환경에서 어떤 행동을 허용할지

실험의 결과는 특정 모델과 평가 조건에서 관찰한 능력입니다. 실제 위험을 평가할 때는 해당 모델을 받는 주체, 외부 연결, 작업 기록을 확인할 수 있는지 등이 중요합니다. 모델 평가와 방어팀의 패치·공개 조율, 배포 권한을 함께 논의한 사례로 읽을 수 있습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/mythos-preview)
