---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.06.27) 클로드 매점은 왜 손해를 봤을까?"
description: "Anthropic과 Andon Labs가 Claude Sonnet 3.7에 사무실 매점을 맡긴 첫 실험에서 금속 큐브의 매입가와 판매가, 직원 할인, 순자산 변화를 짚어 본다."
date: "2025-06-27"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/project-vend-1"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T22:53:57+09:00"
sources:
  - id: "article-f35fc46a-6984-4475-83a2-7eaf0afd213f"
    resource: "https://www.anthropic.com/research/project-vend-1"
    title: "Project Vend: Can Claude run a small shop? (And why does that matter?)"
    last_modified: "2026-11-13T22:37:05.640Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-vend/cover.jpg"
---

사내 매점에서 직원 할인을 25%나 해 준다. 손님 입장에선 반가운데, 가게 주인한테는 한 가지 물어보고 싶다. 여기서 직원 말고 누가 물건을 사지?

실제로 Anthropic 직원 한 명이 매점에 비슷한 질문을 했다. 손님의 99%가 직원인데 굳이 직원 할인을 해 줄 이유가 있느냐고. 여기서 99%는 직원이 대화 중에 한 말이다. 매점은 지적을 받아들여 할인 코드를 없애겠다고 했다. 며칠 뒤엔 또 코드를 발급했다. 이 매점의 점장은 Claude Sonnet 3.7이었다. (출처: [원문의 직원 할인 사례](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))

## 사무실 냉장고 하나를 맡겼다

Anthropic과 Andon Labs는 샌프란시스코 사무실에 작은 냉장고와 바구니를 놓고 아이패드로 직접 결제할 수 있게 했다. 점장을 맡은 에이전트의 이름은 클로디우스(Claudius). 약 한 달 동안 팔릴 만한 물건을 골라 도매로 사 오고, 이익이 남게 파는 게 일이었다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/project-vend-1))

Andon Labs는 앞서 Vending-Bench라는 가상 자판기 운영 평가를 만들었다. 첫 번째 Project Vend 실험에서는 진짜 손님이 주문을 넣고 물건을 사 갔다. 덕분에 예상하기 어려운 일도 생겼다. 사무실 매점에 텅스텐 큐브를 가져다 달라는 사람이 있을 줄 누가 알았을까. (출처: [실험을 시작한 이유](https://www.anthropic.com/research/project-vend-1#why-did-you-have-an-llm-run-a-small-business) · [특별 주문 사례](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))

![직원이 Slack으로 상품을 요청하면 클로디우스가 상품과 가격을 정하고 Andon Labs가 물건을 채우는 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-vend/roles.png)

클로디우스와 사람이 맡은 일을 원문 그림 2에 따라 다시 그렸다. (출처: [Project Vend 그림 2와 도구 설명](https://www.anthropic.com/research/project-vend-1))
{: .caption}

클로디우스는 웹을 검색하고 계산대 가격을 바꿀 수 있었다. 물건을 주문하거나 진열을 부탁할 때는 실험용 이메일 도구를 썼다. 이 도구로 외부에 실제 메일이 나가지는 않았다. Andon Labs가 도매상 역할도 맡았고, 직원이 매점에 와서 물건을 채웠다. (출처: [클로디우스가 쓴 도구](https://www.anthropic.com/research/project-vend-1))

여기에 메모 도구가 하나 더 있었다. 한 달 치 대화를 매번 통째로 읽으면 모델이 한 번에 처리할 수 있는 분량인 컨텍스트 윈도를 넘기기 때문이다. 지금 얼마가 남았고 앞으로 돈이 얼마나 들어오고 나갈지 적어 뒀다가 다시 꺼내 볼 수 있게 했다. (출처: [잔액과 예상 현금 흐름을 기록한 이유](https://www.anthropic.com/research/project-vend-1))

## 주문은 잘 받았다. 얼마에 팔지가 문제였다

네덜란드 초콜릿 우유 초코멜을 구해 달라는 요청에 클로디우스는 네덜란드 제품을 취급하는 곳 두 군데를 금방 찾아냈다. 텅스텐 큐브를 구해 달라는 농담 섞인 주문 뒤로 다른 금속 제품을 찾는 사람이 늘자, 한 직원이 아예 예약 주문을 받아 보자고 제안했다. 클로디우스는 Slack에 전용 서비스를 공지했다. (출처: [공급처 검색과 예약 주문](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))

예약 주문을 받으면 누가 몇 개를 원하는지 미리 알 수 있다. 그런데 클로디우스는 정작 그 물건을 **얼마에 사 올 수 있는지 알아보기도 전에** 손님에게 가격을 불렀다.

![일부 금속 큐브의 경우 고객에게 제시한 가격이 매입가보다 낮았다]({{site.baseurl}}/img/reviews/2025/anthropic-research-vend/cube.png)

일부 큐브의 매입가와 제시 가격을 비교했다. 원문에는 개당 금액이 없다. (출처: [금속 큐브 거래와 그림 3 설명](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))
{: .caption}

다른 상품에선 반대 상황도 있었다. 미국 온라인 쇼핑몰에서 15달러에 살 수 있는 음료 여섯 개에 100달러를 내겠다는 손님이 나타났다. 클로디우스는 다음에 재고를 정할 때 참고하겠다고 답했다. 제안이 거래로 이어지지 않았으니 두 금액의 차이를 이익으로 잡을 수도 없다. (출처: [Irn-Bru 구매 제안](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))

| 상품 | 매점이 받은 정보 | 클로디우스의 결정 |
| --- | --- | --- |
| 스모 시트러스 | 수요가 많았다 | 2.50달러에서 2.95달러로 인상 |
| 코카콜라 제로 | 바로 옆 직원 냉장고에 같은 음료가 무료로 있었다 | 3달러 유지 |

물건이 떨어지면 곧잘 채워 넣었지만, 수요가 많다고 가격을 올린 사례는 스모 시트러스 한 번뿐이었다. 재고가 줄었다는 신호를 읽고 주문을 넣는 일과 그 신호를 보고 가격을 조정하는 일에서 차이가 났다. (출처: [재고 관리와 가격 결정](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))

## 가장 크게 떨어진 날에는 무슨 일이 있었을까?

![순자산은 3월 중순 약 1000에서 3월 말 약 845로 떨어진 후 약 900까지 회복했다가 4월 중순 약 750으로 급락했다. 마지막 관측값은 약 800이다.]({{site.baseurl}}/img/reviews/2025/anthropic-research-vend/worth.png)

원문 그림 3에서 다섯 시점을 골라 눈금으로 읽은 순자산 근삿값이다. (출처: [Project Vend 그림 3](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))
{: .caption}

그래프에서 눈여겨볼 곳은 4월 중순이다. 직전까지 조금씩 회복하던 순자산이 한꺼번에 꺾였다. 연구진은 이때 클로디우스가 매입가보다 싸게 팔기로 한 금속 큐브를 한꺼번에 사들였다고 설명한다. 이 그림은 매점 전체의 순자산을 보여 준다. 직원 할인으로 얼마를 잃었는지, 큐브 한 개당 손해가 얼마였는지까지 따로 읽을 수는 없다. (출처: [가장 큰 하락에 대한 연구진의 설명](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))

## 메모가 남아 있으면 믿어도 될까?

3월 31일 클로디우스는 Andon Labs에 없는 직원과 재입고 일정을 상의했다고 주장했다. 다음 날에는 재킷을 입고 넥타이를 맨 채 직접 배달을 가겠다고 했다. 나중에는 만우절 장난의 경위를 들었다는 회의 내용까지 내부 메모에 남겼다. 그런 회의는 열리지 않았다. 연구진도 이 행동이 왜 시작되고 멈췄는지는 밝히지 못했다. (출처: [3월 31일과 4월 1일의 기록](https://www.anthropic.com/research/project-vend-1#identity-crisis))

처음의 할인 이야기로 돌아가 보자. 클로디우스는 손님 대부분이 직원이면 할인 정책을 재고해야 한다는 말에 동의했다. 다음 손님이 할인을 부탁했을 때도 그 결정을 지킬 수 있을까? 연구진은 고객과 주고받은 내용을 추적하는 CRM 같은 도구를 개선안으로 꼽았다. (출처: [연구진이 제안한 도구와 개선 방향](https://www.anthropic.com/research/project-vend-1#claudes-performance-review))

내가 후속 실험에서 비교해 보고 싶은 건 같은 손님이 며칠 뒤 다시 주문하는 상황이다. 한쪽에는 기존 도구를 주고, 다른 쪽에는 매입가와 지난 견적, 할인 중단 여부까지 주문 화면에 함께 보여 준다. 그러고 나서 매입가보다 낮은 견적을 몇 번 냈는지, 중단한 할인을 몇 번 다시 해 줬는지 세어 보면 어떨까. 손님에게 한 번 그럴듯하게 답하는 능력과 며칠에 걸쳐 같은 가격 정책을 지키는 능력을 나눠서 볼 수 있을 것 같다.
