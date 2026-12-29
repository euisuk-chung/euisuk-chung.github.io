---
type: "Blog Post"
title: "[Anthropic][Product updates] (24.10.08) 응답을 내일까지 기다릴 수 있다면 API 비용은 어떻게 달라질까"
description: "상담 중에는 답이 바로 필요하지만 문의 유형을 정리한 통계는 다음 날 받아도 됩니다."
date: "2024-10-08"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/message-batches-api"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-c53461f874416374d13fd635"
    resource: "https://claude.com/resources/articles/message-batches-api"
    title: "Introducing the Message Batches API"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-message-batches-api/cover.jpg"
---

상담 중에는 답이 바로 필요하지만 문의 유형을 정리한 통계는 다음 날 받아도 됩니다. Anthropic은 이런 작업을 모아 비동기로 제출하는 Message Batches API를 내놨습니다.

![시계 뒤로 한 묶음의 편지가 날아가는 그림]({{site.baseurl}}/img/reviews/2024/anthropic-research-message-batches-api/cover.jpg)

2024년 10월 출시 당시 배치 처리 단가는 일반 호출의 절반이었습니다. (출처: [Claude 원문](https://claude.com/resources/articles/message-batches-api))
{: .caption}

출시 당시 한 묶음에 최대 1만 건을 담을 수 있었고 처리 기한은 24시간, 요금은 일반 요청의 절반이었습니다. 묶음 안의 요청마다 별도로 결과가 나옵니다. (출처: [Claude 원문](https://claude.com/resources/articles/message-batches-api))

## 실패한 상담만 골라 다시 보내기

상담 번호를 요청의 custom_id에 대응시키면 결과가 접수 순서와 달라도 원래 행을 찾을 수 있습니다. 성공한 행을 먼저 저장하고 오류가 난 번호만 다음 묶음으로 넘기면 이미 끝난 요약에 비용을 두 번 쓰지 않아도 됩니다.

**이어서 읽기** · [Claude 호출 비용을 줄이기 전에 도구 대기 시간을 재는 이유](https://euisuk-chung.github.io/2026/09/08/anthropic-research-reducing-cost-and-improving-performance-with-claude-platform/)
