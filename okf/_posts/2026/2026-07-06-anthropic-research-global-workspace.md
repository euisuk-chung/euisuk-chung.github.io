---
type: "Blog Post"
title: "[Anthropic][Interpretability] (26.07.06) 언어 모델 내부의 공용 작업 공간 J-space"
description: "자코비안으로 찾은 모델 내부 표현이 자기 보고와 여러 단계 추론에 어떻게 관여하는지 정리합니다."
date: "2026-07-06"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/global-workspace"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-7ee0a713-64db-448d-bb75-e83e3fef20dd"
    resource: "https://www.anthropic.com/research/global-workspace"
    title: "A global workspace in language models"
    last_modified: "2026-11-13T22:37:05.615Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-global-workspace/"
---

## 다음에 무엇을 말할 수 있는지 단서가 되는 표현

앤스로픽은 모델의 어느 내부 활성 패턴이 특정 단어를 나중에 말할 가능성에 영향을 주는지 조사했습니다. 연구진은 이 방법에 자코비안 렌즈라는 이름을 붙이고, 이렇게 관찰한 표현의 공간을 J-space라고 불렀습니다. 이 표현은 답변 텍스트로 출력되는 중간 풀이와 다릅니다.

## 특정 표현을 바꾸고 결과를 비교했습니다

연구진은 모델에게 어떤 개념을 말하지 않고 고려하라고 요청했을 때 해당 표현이 두드러지는지 확인했습니다. 여러 단계가 필요한 과제에서는 이 표현을 제한한 조건에서 해당 과제 수행이 약해졌지만, 일반적인 문법과 단순 사실 회상 등은 일부 유지됐다고 보고했습니다. 어떤 내부 처리가 답변에 영향을 주는지 보여 주는 기능적 실험입니다. 이 결과를 주관적 경험이나 의식의 유무를 판단하는 증거로 해석하려면 다른 논의와 검증이 필요합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/global-workspace)
