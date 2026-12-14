---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.11.06) 에이전트의 메모리에서 무엇을 남기고 무엇을 고칠까"
description: "작업 중 쓰는 기록과 세션 사이의 정리 과정이 에이전트의 판단에 어떻게 관여하는지 살펴봅니다."
date: "2026-11-06"
tags:
  - "Anthropic"
  - "AI Agent"
resource: "https://www.anthropic.com/research/components-of-agent-memory"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "ba3684bf-77fe-4b71-8830-ef97e9f4dc7a"
    resource: "https://www.anthropic.com/research/components-of-agent-memory"
    title: "The components of agent memory"
    last_modified: "2026-11-06T21:15:32Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-components-of-agent-memory/"
---

## 기록과 메모리는 역할이 다릅니다

작업 로그는 무슨 일이 있었는지 자세히 보존합니다. 메모리에는 다음 작업에서 찾기 어려운 목표나 검증한 전략을 남길 수 있습니다. 앤스로픽이 소개한 게임 사례에서 Sonnet 3.7은 메모리 파일 413개를 쓰고 배지 1개를 얻었고, Fable 5는 10개를 남기고 배지 4개를 얻었습니다. 모델 자체가 다른 비교이므로 파일 수의 효과만 따로 측정한 실험으로 해석할 수는 없습니다.

## 세션 사이의 정리 과정

글에서 드리밍이라고 부르는 작업은 에이전트가 사용자를 응대하지 않는 사이 기록을 되짚고 메모를 교정하는 과정입니다. 한 탐색 실험에서 에이전트는 지도상의 기준점이 어느 쪽에 있는지 틀리게 기록해 이전 경로로 되돌아갔습니다. 메모를 원래 기록과 대조한 뒤에는 위치 관계를 수정해 다음 지역으로 진행했습니다. 잘못된 기록을 새 세션마다 불러오면 같은 실패가 반복될 수 있습니다.

## 모든 정보를 위키로 만들 필요는 있을까

여러 문서에서 근거를 모아야 하는 과제에서는 내용이 정리된 위키가 도움이 됐습니다. 한 문서에서 바로 답을 찾을 수 있는 과제에서는 검색 대비 뚜렷한 이점이 없었고, 한 실험에서는 위키가 원문보다 커졌습니다. 새 세션마다 읽을 요약에는 현재 목표와 꼭 필요한 메모, 자세한 근거를 찾을 위치를 남기는 것이 이 설계가 풀려는 문제입니다.

[Anthropic Research 원문](https://www.anthropic.com/research/components-of-agent-memory)
