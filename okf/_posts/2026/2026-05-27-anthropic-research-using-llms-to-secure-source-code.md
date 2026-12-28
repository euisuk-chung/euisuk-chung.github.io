---
type: "Guide"
title: "[Anthropic][Best practices] (26.05.27) 소스 코드 보안 검토에서 사람이 확인할 근거"
description: "자동 검토가 남긴 후보를 모두 같은 무게로 받아들이면 정작 중요한 수정의 담당자를 정하기 어렵습니다."
date: "2026-05-27"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/using-llms-to-secure-source-code"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-41a7ee23dd72b0a200ec895f"
    resource: "https://claude.com/resources/articles/using-llms-to-secure-source-code"
    title: "Using LLMs to secure source code"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-using-llms-to-secure-source-code/cover.jpg"
---

자동 검토가 남긴 후보를 모두 같은 무게로 받아들이면 정작 중요한 수정의 담당자를 정하기 어렵습니다.

Anthropic은 소스 코드 검토에서 보호할 자산과 신뢰 경계를 먼저 정리하고 모델이 제시한 결과를 확인해 수정과 검토로 연결하는 과정을 설명합니다. (출처: [Claude 원문](https://claude.com/resources/articles/using-llms-to-secure-source-code))

## 검토 기록에 남길 항목

대상 기능과 데이터 소유자, 적용 정책, 담당자의 확인 결과를 함께 기록합니다. 수정한 항목에는 회귀 테스트와 재검토 날짜를 붙입니다. 같은 지적이 다음 검토에서 다시 나왔을 때 이전 결정을 확인할 수 있습니다.

**이어서 읽기** · [풀 리퀘스트에 보안 검토 의견을 남기는 Claude Code](https://euisuk-chung.github.io/2025/08/06/anthropic-research-automate-security-reviews-with-claude-code/)
