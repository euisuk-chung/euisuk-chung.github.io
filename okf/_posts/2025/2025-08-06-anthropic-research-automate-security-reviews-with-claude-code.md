---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.08.06) 풀 리퀘스트에 보안 검토 의견을 남기는 Claude Code"
description: "코드 변경이 작아도 영향을 받는 사용자는 많을 수 있습니다."
date: "2025-08-06"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/automate-security-reviews-with-claude-code"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-6707bcac492ed9242ac76524"
    resource: "https://claude.com/resources/articles/automate-security-reviews-with-claude-code"
    title: "Automate security reviews with Claude Code"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-automate-security-reviews-with-claude-code/cover.jpg"
---

코드 변경이 작아도 영향을 받는 사용자는 많을 수 있습니다. 공용 다운로드 기능에 필드를 하나 추가하는 경우가 그렇습니다.

![코드 검토 문서 옆에 체크 표시가 있는 방패]({{site.baseurl}}/img/reviews/2025/anthropic-research-automate-security-reviews-with-claude-code/cover.jpg)

GitHub Actions 연동을 설정하면 새 풀 리퀘스트에서 검토가 필요한 코드 옆에 의견이 남습니다. (출처: [Claude 원문](https://claude.com/resources/articles/automate-security-reviews-with-claude-code))
{: .caption}

Anthropic은 Claude Code에서 보안 검토를 실행하고 GitHub Actions를 이용해 변경된 코드 가까이에 검토 의견을 남기는 방법을 소개했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/automate-security-reviews-with-claude-code))

## 검토자가 판단할 수 있는 댓글

‘개인정보 주의’라는 댓글보다 새 열의 이름, 그 열을 볼 수 있는 사용자 범위, 기존 내보내기 정책을 함께 적는 편이 유용합니다. 담당자가 실제 정책과 대조하고 필요한 회귀 테스트를 정할 수 있기 때문입니다.

**이어서 읽기** · [소스 코드 보안 검토에서 사람이 확인할 근거](https://euisuk-chung.github.io/2026/05/27/anthropic-research-using-llms-to-secure-source-code/)
