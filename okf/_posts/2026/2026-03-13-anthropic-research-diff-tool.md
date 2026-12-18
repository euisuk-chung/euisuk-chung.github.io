---
type: "Blog Post"
title: "[Anthropic][Interpretability] (26.03.13) 새 모델의 행동 차이를 내부 표현에서 먼저 찾을 수 있을까"
description: "기존 문항으로 찾기 어려운 변화의 후보를 좁히기 위해 두 모델의 내부 표현을 비교한 해석 연구를 정리합니다."
date: "2026-03-13"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/diff-tool"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:55:22+09:00"
sources:
  - id: "article-cfaccb37-c485-41f0-8b49-80ae595584b3"
    resource: "https://www.anthropic.com/research/diff-tool"
    title: "A “diff” tool for AI: Finding behavioral differences in new models "
    last_modified: "2026-10-09T17:00:17Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-diff/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-diff-tool/"
---

## 이미 예상한 행동만 시험하는 데서 생기는 빈칸

버전이 바뀌면 이전에 문제로 알려진 행동은 같은 문항으로 다시 시험할 수 있습니다. 예상하지 못했던 변화는 미리 만든 문항에 없을 수 있습니다. 연구진은 모델의 내부 표현을 비교해 두 버전에서 공통으로 쓰이는 특징과 상대적으로 한쪽에 집중된 특징을 찾아냈습니다.

## 차이의 목록은 새로운 시험을 만드는 단서입니다

모델의 숫자 표현을 맞춰 볼 때는 같은 개념을 서로 다른 좌표에서 나타낼 수 있다는 문제를 해결해야 합니다. 비교로 발견한 내부 차이는 어느 질문에서 어떤 출력 차이가 생길지 조사하는 출발점입니다. 발견한 패턴이 실제 배포에서 달라진 행동을 설명하는지는 별도로 시험해야 합니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/diff-tool))
