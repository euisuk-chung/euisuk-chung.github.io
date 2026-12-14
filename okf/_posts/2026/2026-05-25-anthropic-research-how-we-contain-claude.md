---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.05.25) Claude가 접근하고 바꿀 수 있는 범위를 어떻게 제한하나"
description: "앤스로픽이 공개한 에이전트 격리 사례에서 실행 환경과 모델, 외부 콘텐츠에 각각 방어를 두는 이유를 정리합니다."
date: "2026-05-25"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/how-we-contain-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-7f6eedf4-2585-4902-9502-a0088a99e984"
    resource: "https://www.anthropic.com/research/how-we-contain-claude"
    title: "How we contain Claude across products"
    last_modified: "2026-11-13T17:02:43.432Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-how-we-contain-claude/"
---

## 실수의 가능성과 실수 한 번이 미치는 영향

에이전트가 잘못된 동작을 하는 빈도는 훈련과 평가로 줄일 수 있습니다. 하지만 에이전트에 더 많은 파일과 서비스를 맡기면, 한 번의 잘못된 행동이 미치는 범위는 커질 수 있습니다. 앤스로픽은 실행 환경과 모델, 모델이 읽는 외부 내용을 각기 다른 방어 대상으로 다뤘습니다.

## 실행 권한은 모델의 판단 밖에서도 제한합니다

파일과 네트워크 접근을 실행 환경에서 제한할 수 있습니다. 모델에는 지시와 훈련으로 해로운 행동을 줄이는 장치를 둘 수 있습니다. 파일이나 도구에서 읽은 외부 문구는 신뢰할 수 있는 명령으로 다루기 어렵습니다. 예를 들어 읽기 전용 데이터베이스 도구는 문서 내용에 따라 모델이 수정하려 해도 직접 쓸 수 있는 범위를 줄입니다.

제품이 같은 모델을 쓰더라도 실행하는 환경과 권한은 다를 수 있습니다. 따라서 평가 결과를 볼 때 실제 업무의 데이터와 쓰기 권한, 사용자가 개입할 지점을 별도로 확인해야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/how-we-contain-claude)
