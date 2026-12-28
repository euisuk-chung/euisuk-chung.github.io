---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.12.08) 에이전트의 접근 권한을 설명하는 공개 표준 WAG"
description: "여러 서비스에 걸쳐 일하는 에이전트는 어떤 자격으로 접근했는지 한 곳에서 설명하기 어려울 수 있습니다."
date: "2026-12-08"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://claude.com/resources/articles/workload-authorization-grant"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-407ecc61b0307a0a6098a575"
    resource: "https://claude.com/resources/articles/workload-authorization-grant"
    title: "Workload Authorization Grant: an open standard for secure agent access"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-workload-authorization-grant/cover.jpg"
---

여러 서비스에 걸쳐 일하는 에이전트는 어떤 자격으로 접근했는지 한 곳에서 설명하기 어려울 수 있습니다.

Workload Authorization Grant는 에이전트와 같은 워크로드가 조직의 시스템에 접근할 때 권한을 부여하고 관리하기 위한 공개 표준입니다. Anthropic은 Claude Tag와 Managed Agents의 지원을 소개했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/workload-authorization-grant))

## 접근 기록에서 확인할 질문

어떤 에이전트가 어느 작업을 위해 어떤 서비스에 접근했는지 기록을 따라가 봅니다. 해당 업무를 종료한 뒤 더 이상 권한을 사용할 수 없는지도 봅니다. 계정 이름만으로는 알기 어려운 작업별 경계를 확인할 수 있습니다.

**이어서 읽기** · [공용 API 키에서 워크로드별 신원으로 옮기는 이유](https://euisuk-chung.github.io/2026/06/17/anthropic-research-workload-identity-federation/)
