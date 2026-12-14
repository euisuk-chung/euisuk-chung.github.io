---
type: "Blog Post"
title: "[Anthropic][Science] (26.06.08) 생명과학 데이터 수집에서 재현성이 중요한 이유"
description: "생명과학 데이터 연구에서 에이전트가 수집 조건과 결과를 일관되게 검증하기 어려웠던 사례를 정리합니다."
date: "2026-06-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/agents-in-biology"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-426ad506-d080-451f-bf4c-ea273d33731f"
    resource: "https://www.anthropic.com/research/agents-in-biology"
    title: "Paving the way for agents in biology"
    last_modified: "2026-10-09T00:31:39Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-agents-in-biology/"
---

## 검색 기록과 분석용 데이터는 다릅니다

공공 데이터베이스에서 검색 결과를 찾았더라도, 연구에 쓰려면 무엇을 포함하고 무엇을 제외했는지 확인할 수 있어야 합니다. 연구팀은 생명과학 데이터 수집 과제에서 에이전트가 요청 조건을 끝까지 동일하게 유지하는지, 반환 자료가 예상 범위와 일치하는지 비교했습니다. 모델이 도구를 자유롭게 탐색한 조건에서는 데이터 구성에 필요한 정밀도를 꾸준히 내기 어려웠다고 보고했습니다.

## 조건이 같은 작업은 결과도 비교할 수 있어야 합니다

연구팀은 정해진 입력에 대해 같은 자료를 돌려주는 방식으로 검색 과정을 고정했을 때 정확도가 높아졌다고 설명했습니다. 과학적 해석을 반복할 수 있으려면 자료의 버전과 조회 조건, 누락 여부가 뒤에서도 확인돼야 합니다. 이 사례에서 다루는 범위는 검색 정확도와 재현성 평가입니다.

[Anthropic Research 원문](https://www.anthropic.com/research/agents-in-biology)
