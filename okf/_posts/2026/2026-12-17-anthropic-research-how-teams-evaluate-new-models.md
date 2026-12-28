---
type: "Guide"
title: "[Anthropic][Best practices] (26.12.17) 여섯 팀이 새 모델을 평가할 때 지키는 네 가지 원칙"
description: "새 모델이 예전보다 낮은 점수를 받았다면 가장 먼저 어떤 설정과 채점 기준을 썼는지 확인할 필요가 있습니다."
date: "2026-12-17"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/how-teams-evaluate-new-models"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-c8d2eaccbab4873387da9b63"
    resource: "https://claude.com/resources/articles/how-teams-evaluate-new-models"
    title: "How to evaluate new models: four best practices from six teams"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-how-teams-evaluate-new-models/cover.jpg"
---

새 모델이 예전보다 낮은 점수를 받았다면 가장 먼저 어떤 설정과 채점 기준을 썼는지 확인할 필요가 있습니다.

Anthropic은 Optiver와 Rogo, Deloitte 등 여섯 팀의 경험에서 실제 과제 사용, effort 재시험, 다면 채점, 평가 자체의 점검을 공통 원칙으로 정리했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-teams-evaluate-new-models))

## 평가기가 틀릴 때

정답을 원 단위로 저장했는데 모델은 같은 값을 만 원 단위로 답할 수 있습니다. 오답 표본에서 단위 변환과 반올림을 확인하고 사람이 다시 채점합니다. 모델을 교체할 때 평가 코드도 검토해야 하는 이유입니다.

**이어서 읽기** · [평가를 자동으로 만들 때 점수만 높아지는 함정 피하기](https://euisuk-chung.github.io/2026/09/28/anthropic-research-automating-eval-design-and-hillclimbing/)
