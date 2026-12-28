---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.11.12) 자체 환경에서 Managed Agents를 실행한다는 의미"
description: "조직 내부에서만 열리는 도구를 써야 하는 업무에는 에이전트가 어디에서 실행되는지가 중요합니다."
date: "2026-11-12"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/self-hosted-claude-managed-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-c3d1bbdfab443c53739439f2"
    resource: "https://claude.com/resources/articles/self-hosted-claude-managed-agents"
    title: "Operate Claude Managed Agents inside your security perimeter"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-self-hosted-claude-managed-agents/cover.jpg"
---

조직 내부에서만 열리는 도구를 써야 하는 업무에는 에이전트가 어디에서 실행되는지가 중요합니다.

Anthropic은 고객이 관리하는 클라우드나 자체 환경에서 실행할 수 있는 Managed Agents 구성을 소개했습니다. 사람이 지켜보지 않는 동안에도 실행 범위가 유지되도록 환경에 제약을 두는 방식입니다. (출처: [Claude 원문](https://claude.com/resources/articles/self-hosted-claude-managed-agents))

## 배치도에 따로 그릴 경로

실행 프로그램이 파일을 읽는 위치와 모델 호출에 전달하는 내용, 로그가 남는 위치를 표시합니다. 작업 공간을 내부에 뒀다는 사실만으로 세 경로가 모두 내부에 머무는지 알 수 없기 때문입니다.

**이어서 읽기** · [공용 API 키에서 워크로드별 신원으로 옮기는 이유](https://euisuk-chung.github.io/2026/06/17/anthropic-research-workload-identity-federation/)
