---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.04.29) 개발 도구 안에서 Claude API 스킬을 쓰는 이유"
description: "예전 예제의 매개변수를 그대로 옮기면 지금 쓰는 SDK의 호출 형태와 맞지 않을 수 있습니다."
date: "2026-04-29"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/claude-api-skill"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-536268ff23b7665458457844"
    resource: "https://claude.com/resources/articles/claude-api-skill"
    title: "Claude API skill now in CodeRabbit, JetBrains, Resolve AI, and Warp"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-claude-api-skill/cover.jpg"
---

예전 예제의 매개변수를 그대로 옮기면 지금 쓰는 SDK의 호출 형태와 맞지 않을 수 있습니다.

Anthropic은 CodeRabbit, JetBrains, Resolve AI, Warp에 Claude API 스킬을 제공했습니다. 개발 중에 호출 인자와 캐시 규칙 같은 정보를 참고할 수 있게 한 것입니다. (출처: [Claude 원문](https://claude.com/resources/articles/claude-api-skill))

## 예제 하나로 확인하는 호환성

프로젝트에 설치된 SDK 버전을 먼저 확인하고 해당 버전으로 가장 작은 요청을 구성합니다. 응답에서 사용량을 읽는 부분까지 실행하면 요청 형식만 맞고 응답 처리는 잘못된 경우도 발견할 수 있습니다.

**이어서 읽기** · [전문 지식을 스킬 폴더에 나눠 담는 순서](https://euisuk-chung.github.io/2026/01/22/anthropic-research-building-agents-with-skills-equipping-agents-for-specialized-work/)
