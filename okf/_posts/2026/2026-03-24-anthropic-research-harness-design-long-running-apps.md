---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.03.24) 오래 실행되는 앱 제작 에이전트를 어떻게 검증할까"
description: "계획·구현·평가의 역할을 나눈 하네스가 긴 앱 제작에서 기준과 진행 상황을 보존하는 방식을 정리합니다."
date: "2026-03-24"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/harness-design-long-running-apps"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-d247b270-f917-40ca-8d67-d5ae517e117d"
    resource: "https://www.anthropic.com/research/harness-design-long-running-apps"
    title: "Harness design for long-running application development"
    last_modified: "2026-10-18T19:57:16Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-harness/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-harness-design-long-running-apps/"
---

## 생성자가 자기 결과를 확인할 때 놓치는 것

긴 작업에서 구현자는 자신의 해석을 기준으로 완료 여부를 판단하기 쉽습니다. 앤스로픽의 실험은 생성과 평가를 별도 역할로 두고, 화면의 인상이나 사용성을 점검할 때도 평가 기준을 구체적으로 적었습니다. 사용자 흐름을 실행해 보는 검사는 코드가 있다는 사실과 그 코드가 원하는 일을 하는지를 구분합니다.

## 다음 세션에 무엇을 넘길지 정합니다

전체 앱을 작은 기능으로 나누고, 계획과 다음 구현 항목, 검사 결과를 세션 바깥의 자료에 남겼습니다. 계획 역할이 범위를 정하고 생성 역할이 구현하며 평가 역할이 결과를 확인하는 구조입니다. 모델이 달라지면 어떤 보조 절차가 필요한지도 바뀔 수 있으므로, 하네스의 구성은 같은 과제로 비교하며 조정하는 편이 타당합니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/harness-design-long-running-apps))
