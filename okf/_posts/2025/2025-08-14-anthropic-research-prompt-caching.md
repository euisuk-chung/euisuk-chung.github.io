---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.08.14) 프롬프트 캐시가 같은 문서인데도 빗나가는 이유"
description: "긴 매뉴얼을 매번 넣는데 사용량 기록에는 캐시를 읽은 흔적이 없을 수 있습니다."
date: "2025-08-14"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/prompt-caching"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-6b6da161f579178d268c7b44"
    resource: "https://claude.com/resources/articles/prompt-caching"
    title: "Prompt caching with Claude"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-prompt-caching/cover.jpg"
---

긴 매뉴얼을 매번 넣는데 사용량 기록에는 캐시를 읽은 흔적이 없을 수 있습니다. 질문을 어느 위치에 넣었는지 살펴볼 때입니다.

![두 문서 중 한 줄을 빨간색으로 강조한 돋보기]({{site.baseurl}}/img/reviews/2025/anthropic-research-prompt-caching/cover.jpg)

프롬프트 캐싱을 쓰면 긴 문서를 두고 여러 질문을 할 때 반복되는 입력의 처리 결과를 재사용할 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/prompt-caching))
{: .caption}

프롬프트 캐싱은 요청의 앞부분이 일치할 때 이미 처리한 입력을 재사용합니다. 고정된 지시문과 매뉴얼 앞에 매번 바뀌는 시각을 넣으면 시작부터 내용이 달라집니다. (출처: [Claude 원문](https://claude.com/resources/articles/prompt-caching))

## 순서만 바꿔 보는 실험

첫 요청에는 매뉴얼 뒤에 질문을 두고, 다음 요청에서는 질문만 바꿉니다. 사용량에서 캐시 쓰기와 읽기를 따로 확인합니다. 세 번째에는 매뉴얼 첫 줄의 버전 번호를 바꿔 보세요. 어디까지 재사용됐는지 비교할 수 있습니다.

**이어서 읽기** · [Claude Code가 도구 목록을 바꿀 때 캐시를 신경 쓰는 이유](https://euisuk-chung.github.io/2026/04/30/anthropic-research-lessons-from-building-claude-code-prompt-caching-is-everything/)
