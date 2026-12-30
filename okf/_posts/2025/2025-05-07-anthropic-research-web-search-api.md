---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.05.07) 웹 검색 API를 쓸 때 질문 수와 검색 횟수가 달라지는 이유"
description: "최근에 바뀐 제품 사양을 비교해 달라고 하면 한 번의 질문에서 여러 번의 검색이 일어날 수 있습니다."
date: "2025-05-07"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/web-search-api"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-e53b3f5e7a93011c6d702f51"
    resource: "https://claude.com/resources/articles/web-search-api"
    title: "Introducing web search on the Anthropic API"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-web-search-api/cover.jpg"
---

최근에 바뀐 제품 사양을 비교해 달라고 하면 한 번의 질문에서 여러 번의 검색이 일어날 수 있습니다.

![지구본 위 돋보기에서 검색창 세 개로 뻗어 나가는 화살표]({{site.baseurl}}/img/reviews/2025/anthropic-research-web-search-api/cover.jpg)

첫 검색에서 찾은 정보로 다음 검색어를 정할 수 있어 한 질문에 여러 번 검색하기도 합니다. (출처: [Claude 원문](https://claude.com/resources/articles/web-search-api))
{: .caption}

Anthropic의 웹 검색 도구는 Claude가 검색 필요성을 판단하고 결과를 읽어 출처가 붙은 답을 만들도록 합니다. 출시 당시 검색 1천 회당 10달러에 검색 결과 등을 처리한 토큰 요금이 더해졌습니다. (출처: [Claude 원문](https://claude.com/resources/articles/web-search-api))

## 검색 예산을 정하는 단위

한 요청에 제품 세 개가 들어가면 각 제품의 변경 이력을 따로 찾아볼 수 있습니다. 요청마다 검색 횟수 상한을 두고, 한도 안에서 확인하지 못한 사양에는 ‘미확인’을 남기도록 합니다. 빈칸을 추정치로 채우면 자료의 기준일도 검증하기 어렵습니다.

**이어서 읽기** · [웹 검색 결과를 먼저 걸러 내자 입력 토큰이 24% 줄었다](https://euisuk-chung.github.io/2026/02/17/anthropic-research-improved-web-search-with-dynamic-filtering/)
