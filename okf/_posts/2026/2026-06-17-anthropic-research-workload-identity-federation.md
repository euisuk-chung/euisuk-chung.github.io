---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.06.17) 공용 API 키에서 워크로드별 신원으로 옮기는 이유"
description: "야간 보고서와 온라인 서비스가 같은 키를 쓰면 사용 기록만 보고 어느 쪽에서 요청이 늘었는지 알기 어렵습니다."
date: "2026-06-17"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/workload-identity-federation"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-6cb38313411a649d5ba962be"
    resource: "https://claude.com/resources/articles/workload-identity-federation"
    title: "Secure access to the Claude Platform with Workload Identity Federation"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-workload-identity-federation/cover.jpg"
---

야간 보고서와 온라인 서비스가 같은 키를 쓰면 사용 기록만 보고 어느 쪽에서 요청이 늘었는지 알기 어렵습니다.

Claude Platform은 서비스 계정과 Workload Identity Federation으로 각 워크로드에 신원과 역할을 부여하고 감사 기록을 분리할 수 있게 했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/workload-identity-federation))

## 한 작업만 중지할 수 있는가

보고서 작업과 고객 응답 서비스가 각자 필요한 범위만 갖도록 구분합니다. 테스트 환경에서 보고서 계정의 접근을 종료한 뒤 응답 서비스가 계속 작동하고 두 이력이 구별되는지 확인합니다.

**이어서 읽기** · [에이전트의 접근 권한을 설명하는 공개 표준 WAG](https://euisuk-chung.github.io/2026/12/08/anthropic-research-workload-authorization-grant/)
