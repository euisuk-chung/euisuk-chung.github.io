---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.08.12) Claude Sonnet 4의 100만 토큰에 어떤 자료를 넣을까"
description: "여러 모듈을 함께 바꿀 때 한 파일씩 보여주면 모듈 사이의 약속이 빠지기 쉽습니다."
date: "2025-08-12"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/1m-context"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-49b2d715a3af2e36f2e6b1cd"
    resource: "https://claude.com/resources/articles/1m-context"
    title: "Claude Sonnet 4 now supports 1M tokens of context"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-1m-context/cover.jpg"
---

여러 모듈을 함께 바꿀 때 한 파일씩 보여주면 모듈 사이의 약속이 빠지기 쉽습니다.

![여러 장의 자료를 한곳에 모으는 파일 상자]({{site.baseurl}}/img/reviews/2025/anthropic-research-1m-context/cover.jpg)

Claude Sonnet 4의 100만 토큰 컨텍스트에는 소스 파일과 테스트, 설계 문서를 함께 담아 의존 관계를 살펴볼 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/1m-context))
{: .caption}

Claude Sonnet 4의 100만 토큰 컨텍스트는 기존 20만 토큰의 다섯 배입니다. 긴 코드나 문서 묶음을 한 요청에 포함할 여지가 늘었습니다. (출처: [Claude 원문](https://claude.com/resources/articles/1m-context))

## 오래된 명세도 함께 넣었다면

반품 기한이 14일에서 30일로 바뀐 서비스라면 예전 명세와 새 테스트가 모두 입력에 들어갈 수 있습니다. 문서마다 적용 기간을 표시하고 변경 전후 동작을 따로 물어보세요. 입력에 담긴 양과 유효한 규칙을 고르는 능력은 따로 확인해야 합니다.

**이어서 읽기** · [100만 토큰 세션을 압축할 때 잃기 쉬운 결정](https://euisuk-chung.github.io/2026/04/15/anthropic-research-using-claude-code-session-management-and-1m-context/)
