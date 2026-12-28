---
type: "Guide"
title: "[Anthropic][Best practices] (26.04.08) Carta Healthcare가 진료 기록에서 근거를 찾는 방식"
description: "의무기록에 같은 사건이 여러 번 등장하면 어느 기록을 기준으로 등록할지 결정해야 합니다."
date: "2026-04-08"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/carta-healthcare-clinical-abstractor"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-47a1d2ef5447d4f7f008782f"
    resource: "https://claude.com/resources/articles/carta-healthcare-clinical-abstractor"
    title: "How Carta Healthcare gets AI to reason like a clinical abstractor"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-carta-healthcare-clinical-abstractor/cover.jpg"
---

의무기록에 같은 사건이 여러 번 등장하면 어느 기록을 기준으로 등록할지 결정해야 합니다.

연간 수술 사례 2만 2천 건을 처리하는 Carta Healthcare는 임상 등록 자료를 만드는 전문가의 검토 과정을 참고해 Claude에 필요한 맥락을 구성했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/carta-healthcare-clinical-abstractor))

## 서로 다른 날짜가 적혔다면

문서 작성일과 실제 사건 발생일을 서로 다른 칸에 기록하고 각각의 근거 문장을 연결합니다. 두 기록이 충돌하면 검토자에게 원문을 함께 보여 줍니다. 등록값만 남기면 날짜가 달라진 이유를 나중에 복원하기 어렵습니다.

**이어서 읽기** · [의료·연구 업무에서 AI가 절약했다는 시간을 읽는 법](https://euisuk-chung.github.io/2025/10/30/anthropic-research-building-ai-agents-in-healthcare-and-life-sciences/)
