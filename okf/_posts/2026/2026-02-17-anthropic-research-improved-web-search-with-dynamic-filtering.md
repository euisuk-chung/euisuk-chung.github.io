---
type: "Blog Post"
title: "[Anthropic][Product updates] (26.02.17) 웹 검색 결과를 먼저 걸러 내자 입력 토큰이 24% 줄었다"
description: "웹페이지에서 필요한 값은 날짜 하나인데 메뉴와 전체 표까지 읽는 경우가 많습니다."
date: "2026-02-17"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/improved-web-search-with-dynamic-filtering"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-c186d7c806c72690c257071c"
    resource: "https://claude.com/resources/articles/improved-web-search-with-dynamic-filtering"
    title: "Increase web search accuracy and efficiency with dynamic filtering"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-improved-web-search-with-dynamic-filtering/cover.jpg"
---

웹페이지에서 필요한 값은 날짜 하나인데 메뉴와 전체 표까지 읽는 경우가 많습니다.

동적 필터링은 Claude가 코드로 검색 결과를 추려 필요한 부분을 컨텍스트에 넣게 합니다. 다른 도구를 끈 Sonnet 4.6과 Opus 4.6의 두 벤치마크에서 평균 성능은 11% 개선됐고 입력 토큰은 24% 줄었습니다. (출처: [Claude 원문](https://claude.com/resources/articles/improved-web-search-with-dynamic-filtering))

## 정답을 하나 찾는 과제와 여럿 찾는 과제

BrowseComp에서는 Sonnet 4.6의 정확도가 33.3%에서 46.6%로 올랐습니다. 여러 항목을 모으는 DeepsearchQA에서는 F1을 봤습니다. 팀 검색을 평가할 때도 결과 한 건의 정확성과 목록 전체의 누락을 구분해야 합니다. (출처: [평가 조건과 결과](https://claude.com/resources/articles/improved-web-search-with-dynamic-filtering))

**이어서 읽기** · [웹 검색 API를 쓸 때 질문 수와 검색 횟수가 달라지는 이유](https://euisuk-chung.github.io/2025/05/07/anthropic-research-web-search-api/)
