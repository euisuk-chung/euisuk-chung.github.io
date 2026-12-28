---
type: "Guide"
title: "[Anthropic][Best practices] (26.07.13) Hebbia의 금융 문서 평가에서 답과 인용을 따로 보는 이유"
description: "질문에 맞는 문단을 찾고도 분기 수치를 연간 실적으로 잘못 옮길 수 있습니다."
date: "2026-07-13"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/working-at-the-frontier-how-hebbia-builds-ai-for-financial-diligence-that-cant-miss-a-detail"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-588f05fe7372e30a7964a193"
    resource: "https://claude.com/resources/articles/working-at-the-frontier-how-hebbia-builds-ai-for-financial-diligence-that-cant-miss-a-detail"
    title: "Working at the frontier: How Hebbia builds AI for financial diligence that can't miss a detail"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-working-at-the-frontier-how-hebbia-builds-ai-for-financial-diligence-that-cant-miss-a-detail/cover.jpg"
---

질문에 맞는 문단을 찾고도 분기 수치를 연간 실적으로 잘못 옮길 수 있습니다.

Hebbia가 금융 문서로 진행한 질의응답과 인용 평가에서 Fable 5의 답변 정확도는 상대적으로 약 20% 개선됐고 인용 일치도는 대체로 유지됐습니다. (출처: [Claude 원문](https://claude.com/resources/articles/working-at-the-frontier-how-hebbia-builds-ai-for-financial-diligence-that-cant-miss-a-detail))

## 틀린 답을 두 묶음으로 나누기

인용된 표에 원하는 행이 없다면 자료 선택 과정을 먼저 봅니다. 행은 맞는데 단위가 다르다면 숫자를 읽고 계산하는 과정을 확인합니다. 두 오류를 한 점수로 합치면 모델이 어느 부분에서 나아졌는지 놓치기 쉽습니다.

**이어서 읽기** · [Kepler가 수천만 건의 공시에서 답의 근거를 남기는 법](https://euisuk-chung.github.io/2026/04/30/anthropic-research-how-kepler-built-verifiable-ai-for-financial-services-with-claude/)
