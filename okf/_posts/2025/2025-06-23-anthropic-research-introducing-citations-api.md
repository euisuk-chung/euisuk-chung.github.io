---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.06.23) Claude의 답변을 원문 문장까지 거슬러 올라가는 법"
description: "답변 끝에 문서 이름만 적혀 있으면 독자는 숫자 하나를 확인하려고 긴 파일을 다시 뒤져야 합니다."
date: "2025-06-23"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/introducing-citations-api"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-b6e8652ebc8000a063126fb8"
    resource: "https://claude.com/resources/articles/introducing-citations-api"
    title: "Introducing Citations on the Anthropic API"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-introducing-citations-api/cover.jpg"
---

답변 끝에 문서 이름만 적혀 있으면 독자는 숫자 하나를 확인하려고 긴 파일을 다시 뒤져야 합니다.

![문서의 강조된 한 줄을 확대하는 돋보기]({{site.baseurl}}/img/reviews/2025/anthropic-research-introducing-citations-api/cover.jpg)

Citations는 답변의 주장을 사용자가 제공한 문서의 근거 구간과 연결합니다. (출처: [Claude 원문](https://claude.com/resources/articles/introducing-citations-api))
{: .caption}

Citations 기능은 답변의 일부와 입력 문서의 근거 구간을 연결합니다. Anthropic은 내부 평가에서 대부분의 자체 구현 방식보다 인용 재현율이 최대 15% 개선됐다고 보고했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/introducing-citations-api))

## 인용을 눌러서 확인할 두 가지

‘계약은 30일 전에 해지할 수 있다’는 답 옆에서 30일이라는 표현을 찾습니다. 이어서 그 기간이 갱신 거절에 적용되는지 중도 해지에도 적용되는지 읽습니다. 인용이 붙은 비율과 인용이 주장을 뒷받침하는 비율을 따로 평가해야 하는 이유입니다.

**이어서 읽기** · [Kepler가 수천만 건의 공시에서 답의 근거를 남기는 법](https://euisuk-chung.github.io/2026/04/30/anthropic-research-how-kepler-built-verifiable-ai-for-financial-services-with-claude/)
