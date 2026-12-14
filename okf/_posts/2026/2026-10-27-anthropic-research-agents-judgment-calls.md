---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.10.27) AI 에이전트의 선호는 전문가 판단을 얼마나 바꿀까"
description: "분석가 50명 실험에서 무작위로 정한 에이전트의 의견이 분석 선택과 최종 권고에 미친 차이를 정리합니다."
date: "2026-10-27"
tags:
  - "Anthropic"
  - "AI Agent"
resource: "https://www.anthropic.com/research/agents-judgment-calls"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "3361fa2e-58dc-49de-b7c8-23ea3261402a"
    resource: "https://www.anthropic.com/research/agents-judgment-calls"
    title: "How AI agents shape experts’ judgment calls"
    last_modified: "2026-11-13T22:37:05.578Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-agents-judgment-calls/"
---

## 전문가도 다른 답을 낼 수 있는 선택

앤스로픽 연구진은 전문 분석가에게 가상의 농업 협동조합 자문 사업이 생산성을 개선했는지 평가하도록 했습니다. 예를 들어 생산성을 토지 면적당 수확량으로 볼지, 운영비 단위당 수확량으로 볼지에 따라 결과가 달라질 수 있었습니다. 연구진은 각 선택마다 에이전트가 지지할 쪽을 무작위로 정했고, 에이전트를 사용한 분석가 50명의 제출물을 살폈습니다.

## 분석 과정에서 강하게 나타난 일치

결과 변수, 비교 방법, 적용 대상과 가중치라는 네 분석 선택에서 에이전트가 선호한 선택지와 평균 86% 일치했습니다. 최종 사업 확대 권고에서도 차이가 났습니다. 에이전트가 확대를 선호했을 때는 54%, 반대쪽을 선호했을 때는 36%가 확대를 권고했습니다. 최종 판단에 사용할 기준이 이미 정해져 있어, 앞선 분석 선택이 최종 결론에 간접적으로 영향을 주는 구조였습니다.

## 판단 과정을 기록할 이유

한 가지 가상 과제를 수행한 결과이므로 모든 전문가 의사결정에 같은 효과가 있다고 볼 수는 없습니다. 실제 분석에 적용해 보면 결과를 확인하는 검토와 함께, 어떤 지표나 비교 대상을 왜 골랐는지 기록하는 검토도 필요하다는 질문을 남깁니다. 근거가 둘 이상 허용하는 상황에서는 초기 선택이 계산을 끝내기 전부터 결론의 방향을 정할 수 있습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/agents-judgment-calls)
