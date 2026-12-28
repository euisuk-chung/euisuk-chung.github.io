---
type: "Guide"
title: "[Anthropic][Best practices] (26.08.26) Warp가 이슈 분류 결과로 스킬을 개선하는 방법"
description: "사용자가 이슈 분류를 바로잡아도 다음 요청에서 같은 실수가 되풀이되면 교정한 정보가 남지 않은 셈입니다."
date: "2026-08-26"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/how-warp-builds-self-improving-agents-on-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-65e29c30cd4014db34e00a4f"
    resource: "https://claude.com/resources/articles/how-warp-builds-self-improving-agents-on-claude"
    title: "How Warp builds self-improving agents on Claude"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-how-warp-builds-self-improving-agents-on-claude/cover.jpg"
---

사용자가 이슈 분류를 바로잡아도 다음 요청에서 같은 실수가 되풀이되면 교정한 정보가 남지 않은 셈입니다.

Warp는 이슈 분류 에이전트를 예로 들어 작업 중 얻은 피드백을 스킬 개선으로 연결하고 다음 실행에서 활용하는 과정을 소개합니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-warp-builds-self-improving-agents-on-claude))

## 한 번의 예외가 공통 규칙이 되지 않게

‘모바일 화면’ 이슈 하나를 결제팀으로 옮겼다면 그 이유가 결제 기능 때문인지 임시 담당자 때문인지 확인합니다. 이전에 올바르게 분류한 이슈에도 변경을 적용해 본 뒤 공통 지침에 넣습니다.

**이어서 읽기** · [스킬을 고친 뒤 이전보다 나아졌는지 재는 법](https://euisuk-chung.github.io/2026/03/03/anthropic-research-improving-skill-creator-test-measure-and-refine-agent-skills/)
