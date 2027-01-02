---
type: "Guide"
title: "[Anthropic][Best practices] (25.10.27) API 호출이 시간 초과로 끝났을 때 다시 보내도 될까"
description: "요청을 보낸 쪽에서 답을 못 받았다고 서버의 작업까지 취소된 것은 아닙니다."
date: "2025-10-27"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/integrate-apis-seamlessly"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-e4a152387816ce8351283abf"
    resource: "https://claude.com/resources/articles/integrate-apis-seamlessly"
    title: "How to integrate APIs seamlessly"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-integrate-apis-seamlessly/cover.jpg"
---

요청을 보낸 쪽에서 답을 못 받았다고 서버의 작업까지 취소된 것은 아닙니다.

![시계 앞에 똑같은 주문 상자 두 개가 놓인 모습]({{site.baseurl}}/img/reviews/2025/anthropic-research-integrate-apis-seamlessly/cover.jpg)

시간 초과 뒤에 주문 요청을 다시 보낼 때는 서버가 같은 주문을 어떻게 구별하는지 확인해야 합니다. (출처: [Claude 원문](https://claude.com/resources/articles/integrate-apis-seamlessly))
{: .caption}

Anthropic의 API 연동 가이드는 정상 응답을 구현하는 단계에서 인증 만료와 요청 제한, 시간 초과에 대한 동작도 함께 설계하라고 제안합니다. (출처: [Claude 원문](https://claude.com/resources/articles/integrate-apis-seamlessly))

## 주문이 두 번 생기지 않게 하려면

테스트 서버에서 주문은 저장하되 응답만 늦춰 봅니다. 재시도 전에 기존 주문을 조회하거나 API가 지원하는 멱등 키를 재사용합니다. 화면에 성공이 뜬 뒤 저장된 주문이 정확히 한 건인지까지 세어야 합니다.

**이어서 읽기** · [도구의 답을 기다리는 동안 에이전트가 할 수 있는 일](https://euisuk-chung.github.io/2026/12/09/anthropic-research-async-tools/)
