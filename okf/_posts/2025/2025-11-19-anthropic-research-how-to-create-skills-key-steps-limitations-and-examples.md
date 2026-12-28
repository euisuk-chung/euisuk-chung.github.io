---
type: "Guide"
title: "[Anthropic][Best practices] (25.11.19) 스킬이 엉뚱한 요청에서 실행될 때 고칠 곳"
description: "스킬 본문에 절차를 꼼꼼하게 적어도 Claude가 그 스킬을 고르지 않으면 절차를 읽을 기회가 없습니다."
date: "2025-11-19"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/how-to-create-skills-key-steps-limitations-and-examples"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-441c60b2d154befcfa011b63"
    resource: "https://claude.com/resources/articles/how-to-create-skills-key-steps-limitations-and-examples"
    title: "How to create Skills: Key steps, limitations, and examples"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-how-to-create-skills-key-steps-limitations-and-examples/cover.jpg"
---

스킬 본문에 절차를 꼼꼼하게 적어도 Claude가 그 스킬을 고르지 않으면 절차를 읽을 기회가 없습니다.

Anthropic은 SKILL.md에 작업 내용과 사용할 상황을 구체적으로 설명하고 실제 요청으로 선택 여부를 시험하도록 권합니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-to-create-skills-key-steps-limitations-and-examples))

## 비슷한 두 요청으로 경계 찾기

‘보고서에서 표를 추출해 줘’와 ‘보고서의 표 모양을 다듬어 줘’를 짝으로 둡니다. 추출 스킬이 두 번째에도 실행된다면 설명에서 ‘표 작업’이라는 넓은 표현을 ‘행과 열을 CSV로 추출’로 좁혀 봅니다.

**이어서 읽기** · [스킬을 고친 뒤 이전보다 나아졌는지 재는 법](https://euisuk-chung.github.io/2026/03/03/anthropic-research-improving-skill-creator-test-measure-and-refine-agent-skills/)
