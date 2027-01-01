---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.09.29) 오래된 도구 결과를 지워도 작업을 이어 가려면"
description: "검색을 반복하면 이미 읽은 페이지와 긴 로그가 대화의 대부분을 차지합니다."
date: "2025-09-29"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/context-management"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-d0bbc94fc1629c62ebf7774a"
    resource: "https://claude.com/resources/articles/context-management"
    title: "Managing context on the Claude Developer Platform"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-context-management/cover.jpg"
---

검색을 반복하면 이미 읽은 페이지와 긴 로그가 대화의 대부분을 차지합니다.

![긴 출력 기록을 지우는 지우개와 따로 남겨 둔 메모]({{site.baseurl}}/img/reviews/2025/anthropic-research-context-management/cover.jpg)

컨텍스트에서 오래된 도구 결과를 걷어 내고 다음 작업에 필요한 단서는 메모리에 보관할 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/context-management))
{: .caption}

Anthropic은 오래된 도구 결과를 컨텍스트에서 걷어 내는 context editing과 다음 대화에서도 필요한 내용을 기록하는 memory 도구를 함께 소개했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/context-management))

## 지우기 전에 남길 한 줄

오류 로그 500줄을 다시 읽는 대신 ‘버전 2에서 빈 파일일 때만 재현, 테스트 이름은 empty_input’이라고 남겨 봅니다. 다음 세션에서 이 기록으로 같은 실패를 재현할 수 있다면 원본 로그는 필요할 때 다시 불러와도 됩니다.

**이어서 읽기** · [Managed Agents가 다음 세션까지 기억해야 할 실수](https://euisuk-chung.github.io/2026/04/23/anthropic-research-claude-managed-agents-memory/)
