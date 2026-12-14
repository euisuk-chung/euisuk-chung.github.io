---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.04.08) Managed Agents는 모델 세션과 실행 환경을 어떻게 분리했나"
description: "장시간 에이전트에 필요한 세션 기록과 도구 실행 환경을 분리한 설계와 지연 시간의 변화를 설명합니다."
date: "2026-04-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/managed-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-fd0a9c33-8c7b-493e-ba72-af53b29b576d"
    resource: "https://www.anthropic.com/research/managed-agents"
    title: "Scaling Managed Agents: Decoupling the brain from the hands"
    last_modified: "2026-10-30T15:51:07Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-managed-agents/"
---

## 작업 이력은 실행 프로세스 밖에 보관합니다

모델과 모든 도구를 한 실행 환경에 묶으면 환경이 사라졌을 때 작업 상태도 함께 잃기 쉽습니다. Managed Agents는 작업 이벤트를 세션에 따로 보관합니다. 실행 프로세스를 다시 띄워도 마지막으로 기록한 이벤트를 바탕으로 같은 일을 이어갈 수 있습니다. 세션 전체를 저장하는 일과 지금 모델에 어떤 이벤트를 보여 줄지 고르는 일도 분리합니다.

## 도구가 필요할 때만 환경을 만듭니다

처음부터 실행 환경을 모두 준비하면 도구 없이 답할 수 있는 세션도 대기합니다. 환경을 도구 요청 시에 준비하도록 바꾼 뒤 첫 토큰까지 걸린 시간이 중앙값 기준 약 60%, 95번째 백분위 기준 90% 넘게 줄었다고 앤스로픽은 보고했습니다. 실행 환경 밖에서 인증 정보를 관리하고, 세션 기록과 도구를 안정된 인터페이스로 연결하는 방식이 이 구조의 핵심입니다.

[Anthropic Research 원문](https://www.anthropic.com/research/managed-agents)
