---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.03.13) 도구를 부를 때마다 쌓이는 토큰 줄이기"
description: "도구를 자주 쓰는 대화에서는 사용자에게 보이는 마지막 한 줄이 전체 사용량의 작은 부분일 수 있습니다."
date: "2025-03-13"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/token-saving-updates"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-03121c8057d1d79f1af1a91a"
    resource: "https://claude.com/resources/articles/token-saving-updates"
    title: "Token-saving updates on the Anthropic API"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-token-saving-updates/cover.jpg"
---

도구를 자주 쓰는 대화에서는 사용자에게 보이는 마지막 한 줄이 전체 사용량의 작은 부분일 수 있습니다.

![렌치로 쌓인 토큰을 조정하는 그림]({{site.baseurl}}/img/reviews/2025/anthropic-research-token-saving-updates/cover.jpg)

도구 호출에 쓰인 출력 토큰의 감소율은 초기 사용자 평균 14%, 최대 70%였습니다. (출처: [Claude 원문](https://claude.com/resources/articles/token-saving-updates))
{: .caption}

Anthropic은 반복해서 읽는 입력을 재사용하는 프롬프트 캐싱과 도구 호출에 필요한 출력 토큰을 줄이는 방식을 함께 소개했습니다. 두 기능이 줄이는 비용은 각각 입력과 출력에서 발생합니다. (출처: [Claude 원문](https://claude.com/resources/articles/token-saving-updates))

## 사용량을 두 줄로 나눠 기록하기

상품 조회를 열 번 수행하는 대화에서 카탈로그 설명은 고정하고 검색어만 바꿔 봅니다. 캐시에서 읽은 입력량과 호출 인자를 생성한 출력량을 나눠 보면 설명을 줄여야 할지, 호출 횟수를 살펴야 할지 드러납니다.

**이어서 읽기** · [프롬프트 캐시가 같은 문서인데도 빗나가는 이유](https://euisuk-chung.github.io/2025/08/14/anthropic-research-prompt-caching/)
