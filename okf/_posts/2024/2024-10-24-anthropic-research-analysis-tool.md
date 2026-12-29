---
type: "Blog Post"
title: "[Anthropic][Product updates] (24.10.24) Claude가 CSV를 읽고 직접 계산하면 무엇을 확인할 수 있을까"
description: "평균 구매액을 물었을 때 답이 달라지는 흔한 이유는 분모에 있습니다."
date: "2024-10-24"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/analysis-tool"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-b49539bc06e4ed1ff5988a82"
    resource: "https://claude.com/resources/articles/analysis-tool"
    title: "Introducing the analysis tool in Claude.ai"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-analysis-tool/cover.jpg"
---

평균 구매액을 물었을 때 답이 달라지는 흔한 이유는 분모에 있습니다. 같은 사람이 세 번 결제했다면 주문은 세 건이고 고객은 한 명입니다.

![계산기에서 나온 표의 숫자가 막대그래프로 이어지는 그림]({{site.baseurl}}/img/reviews/2024/anthropic-research-analysis-tool/cover.jpg)

분석 도구는 CSV를 읽고 계산에 쓸 코드를 대화 안에서 실행했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/analysis-tool))
{: .caption}

Claude.ai의 분석 도구는 대화 중에 JavaScript를 작성하고 실행합니다. CSV를 읽어 데이터를 정리하고 계산한 뒤 결과를 차트로 표현할 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/analysis-tool))

## 평균값 옆에 두 숫자 남기기

두 고객이 각각 1만 원씩 세 번, 3만 원을 한 번 결제했다면 총액은 6만 원입니다. 주문당 평균은 1만 5천 원, 고객당 평균은 3만 원이죠. 계산 코드에서 어떤 열을 기준으로 묶었는지 보고 총액과 고유 고객 수도 함께 출력해 보세요.

**이어서 읽기** · [Anthropic 데이터 분석 사례에 나오는 두 개의 95%](https://euisuk-chung.github.io/2026/06/03/anthropic-research-how-anthropic-enables-self-service-data-analytics-with-claude/)
