---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.06.08) 커넥터를 어느 제품에서 호출했는지 나눠 봐야 하는 이유"
description: "커넥터 사용량이 늘면서 실패율도 올랐다면 어떤 환경에서 호출이 늘었는지부터 볼 수 있습니다."
date: "2026-06-08"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/observability-for-developers-building-connectors"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-8b06cf47c8014bda20cb53a2"
    resource: "https://claude.com/resources/articles/observability-for-developers-building-connectors"
    title: "Observability for developers building connectors"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-observability-for-developers-building-connectors/cover.jpg"
---

커넥터 사용량이 늘면서 실패율도 올랐다면 어떤 환경에서 호출이 늘었는지부터 볼 수 있습니다.

Anthropic은 커넥터 개발자가 Claude와 Claude Code, Cowork 등의 제품별로 도구 호출과 성능을 살펴볼 수 있는 기능을 소개했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/observability-for-developers-building-connectors))

## 전체 평균에 가려지는 변화

각 제품에서 호출 수와 실패 수를 나란히 적습니다. 기존에 실패율이 높던 제품의 사용 비중만 늘어도 전체 실패율은 오릅니다. 같은 제품 안에서 배포 전후를 비교해야 변경의 영향을 좁힐 수 있습니다.

**이어서 읽기** · [OpenTelemetry로 에이전트의 긴 요청을 구간별로 읽기](https://euisuk-chung.github.io/2026/10/14/anthropic-research-agent-observability-on-the-claude-platform/)
