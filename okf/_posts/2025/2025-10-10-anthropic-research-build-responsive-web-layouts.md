---
type: "Guide"
title: "[Anthropic][Best practices] (25.10.10) 반응형 화면이 태블릿에서만 깨질 때"
description: "데스크톱과 휴대폰 미리보기는 멀쩡해도 두 화면 사이에서 카드가 잘릴 수 있습니다."
date: "2025-10-10"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/build-responsive-web-layouts"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-244e12e5d87eb827cf1106b6"
    resource: "https://claude.com/resources/articles/build-responsive-web-layouts"
    title: "Build responsive web layouts"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-build-responsive-web-layouts/cover.jpg"
---

데스크톱과 휴대폰 미리보기는 멀쩡해도 두 화면 사이에서 카드가 잘릴 수 있습니다.

![태블릿 화면 오른쪽으로 카드가 튀어나온 모습]({{site.baseurl}}/img/reviews/2025/anthropic-research-build-responsive-web-layouts/cover.jpg)

원문 예제에서 화면 폭이 768픽셀에 이르면 카드가 두 열로 바뀌고 좌우 여백도 두 배로 늘어납니다. (출처: [Claude 원문](https://claude.com/resources/articles/build-responsive-web-layouts))
{: .caption}

Anthropic은 Grid와 Flexbox, 미디어 쿼리가 화면 폭에 따라 어떻게 조합되는지 Claude와 살펴보는 방법을 소개합니다. (출처: [Claude 원문](https://claude.com/resources/articles/build-responsive-web-layouts))

## 768픽셀 양쪽에서 비교하기

열 수가 바뀌는 지점이 768픽셀이라면 767, 768, 769에서 같은 긴 상품명을 표시해 봅니다. 열 수를 늘리는 순간 여백까지 커지면 카드에 남는 폭이 오히려 줄어듭니다. 이때 실제 카드 너비와 줄바꿈 위치를 함께 기록합니다.

**이어서 읽기** · [Claude가 만드는 웹 화면이 자꾸 비슷해지는 이유](https://euisuk-chung.github.io/2025/11/12/anthropic-research-improving-frontend-design-through-skills/)
