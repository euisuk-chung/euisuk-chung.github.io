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
image: "/img/reviews/2026/anthropic-research-mythos/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-mythos-preview/"
---

보안팀이 받은 보고서에 ‘심각도 높음’이라고 적혀 있습니다. 전문가도 같은 등급을 매겼다면 사용자 입장에서는 얼마나 더 안전해졌을까요? 아직은 알기 어렵습니다. 소프트웨어를 관리하는 쪽에서 문제를 확인하고 수정 버전을 내놓아야 하고, 사용자에게는 그 버전이 실제로 설치돼야 합니다.

앤스로픽은 2026년 4월 7일 Claude Mythos Preview의 보안 평가 결과를 발표하면서 모델을 일반에 제공할 계획이 없다고 밝혔습니다. 코드를 이해하고 여러 단계에 걸쳐 작업하는 능력이 좋아지자 소프트웨어를 고치는 데도, 결함을 악용하는 데도 능숙해졌기 때문입니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/mythos-preview))

## 보고서 198건에서 무엇이 일치했나

앤스로픽이 의뢰한 외부 보안 전문가들은 보고서 198건을 직접 검토했습니다. 전문가와 모델이 문제의 심각도를 얼마나 비슷하게 평가했는지 두 가지 기준으로 비교했습니다. (출처: [전문가 검토 결과](https://www.anthropic.com/research/mythos-preview#and-several-thousand-more))

| 같은 보고서 198건에 적용한 기준 | 해당 비율 |
| --- | ---: |
| 심각도 등급이 정확히 일치 | 89% |
| 심각도 등급 차이가 한 단계 이내 | 98% |

가령 모델이 ‘높음’, 전문가가 그 바로 아래인 ‘중간’을 골랐다면 두 번째 기준에만 들어갑니다. 둘 다 ‘높음’을 고른 보고서는 두 기준에 모두 들어갑니다. 따라서 98%에는 89%가 포함됩니다. 이 수치만으로는 모델이 전체 결함 가운데 몇 퍼센트를 찾아냈는지, 보고를 받은 팀이 몇 건을 고쳤는지 알 수 없습니다.

## 수정이 끝난 비율은 왜 따로 봐야 할까

연구진은 후보를 분류하고, 심각도가 가장 높은 건은 전문가가 확인한 뒤 소프트웨어 관리자에게 전달했습니다. 관리자가 검증되지 않은 제보를 일일이 확인하는 부담을 덜 수 있지만, 검토와 전달에도 시간이 듭니다. 발표 당시 연구진이 파악한 잠재적 취약점 전체에서 관리자가 수정을 끝낸 비율은 1% 미만이었습니다. 앞의 198건보다 범위가 넓고, 발표 시점에 진행 중이던 작업도 포함합니다. (출처: [제보와 공개를 조율한 과정](https://www.anthropic.com/research/mythos-preview#our-approach-to-responsible-disclosure))

## 방어팀에 먼저 접근권을 준 이유

앤스로픽은 같은 날 Project Glasswing을 발표했습니다. 출범 파트너 외에도 핵심 소프트웨어 인프라를 만들거나 유지하는 40곳 넘는 기관과 기업에 모델 접근권을 줬습니다. 문제가 널리 알려지기 전에 직접 고칠 수 있는 팀이 먼저 모델을 쓰도록 한 겁니다. (출처: [Project Glasswing 4월 7일 발표](https://www.anthropic.com/glasswing))

연구진은 제보가 늘어날 때를 대비해 기존 처리 절차를 점검하라고 권합니다. 어디서부터 살펴보면 좋을까요? 최근 제보 한 건을 골라 접수일, 수정 버전 배포일, 실제 업데이트를 마친 날을 나란히 적어 보세요. 수정 버전이 나온 뒤에도 설치까지 오래 걸렸다면 그 이유부터 확인할 수 있습니다. (출처: [방어팀을 위한 제안](https://www.anthropic.com/research/mythos-preview#suggestions-for-defenders-today))
