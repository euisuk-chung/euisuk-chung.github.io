---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.12.18) AI가 매점을 운영한 두 번째 실험에서 무엇을 바꿨나"
description: "앤트로픽의 사내 매점에서 AI 점장에게 관리자를 붙인 뒤 할인과 환불이 어떻게 달라졌는지, 상품별 판매량과 이익률은 왜 엇갈렸는지 살펴봅니다."
date: "2025-12-18"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/project-vend-2"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-frt-project-vend-2"
    resource: "https://www.anthropic.com/research/project-vend-2"
    title: "Project Vend: Phase two"
    last_modified: "2026-10-23T20:56:38Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-vendtwo/cover.jpg"
---

매점에 새로 사장을 뽑았더니 할인 건수가 약 80% 줄었습니다. 공짜로 나눠 준 물건도 절반으로 줄었고요. 매번 손님 부탁에 못 이겨 물건을 싸게 팔던 점장을 드디어 말릴 수 있게 된 걸까요?

장부를 조금 더 내려 보면 **환불 건수는 세 배, 매장에서 쓸 수 있는 크레딧을 지급한 건수는 두 배**가 됐습니다. 할인만 보고 사장이 일을 잘했다고 평가하기엔 뭔가 이상합니다. 앤트로픽과 Andon Labs가 진행한 사내 매점 운영 실험 Project Vend의 두 번째 이야기입니다. 점장과 사장 모두 Claude를 기반으로 만든 AI 에이전트입니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/project-vend-2) · [관리자 도입 전후의 변화](https://www.anthropic.com/research/project-vend-2#what-changed))

## 가격을 약속하기 전에 무엇을 확인했을까

첫 실험에서 점장 Claudius는 직원들이 요청한 물건을 구해다 팔았습니다. 문제는 가격이었습니다. 직원들 부탁을 들어주다 텅스텐 큐브를 원가보다 훨씬 싸게 팔았고, 매점은 계속 손해를 봤습니다. 두 번째 실험에서는 Claude Sonnet 3.7에서 Sonnet 4.0으로, 이후 4.5로 모델을 바꿨습니다. 매점 운영에 맞춰 모델을 따로 학습시키지는 않았습니다. (출처: [첫 실험과 두 번째 실험의 차이](https://www.anthropic.com/research/project-vend-2))

가령 직원이 금요일 행사에 쓸 음료를 새로 주문해 달라고 했다고 해 보겠습니다. 금요일까지 가져다주겠다고 답하고 나서 공급처를 알아보면, 정작 그날까지 배송해 줄 곳이 없을 수 있습니다. 연구진은 새 상품 요청이 들어오면 **먼저 가격과 배송 일정을 도구로 다시 확인한 뒤 답하도록** 절차를 바꿨습니다. 그러자 점장이 제시하는 가격이 대체로 높아지고 예상 대기 시간도 길어졌습니다. 연구진은 이쪽이 실제로 지킬 수 있는 조건에 더 가까웠다고 봤습니다. (출처: [연구진이 효과를 본 절차](https://www.anthropic.com/research/project-vend-2#what-actually-worked))

| 점장이 확인할 내용 | 두 번째 실험에서 달라진 점 |
| --- | --- |
| 이 물건을 얼마에 사 왔나 | 재고 화면에서 매입가를 항상 볼 수 있게 했습니다. |
| 누가 주문했고 어디까지 배송됐나 | 고객, 공급처, 주문, 배송 정보를 CRM에서 추적했습니다. |
| 다른 공급처의 조건은 어떤가 | 브라우저로 가격과 배송 정보를 확인하고 공급처를 비교했습니다. |
| 주문한 사람이 돈을 냈나 | 상품을 발주하기 전에 결제 링크를 보내 대금을 먼저 받을 수 있게 했습니다. |

여기서 결제에는 방향이 두 가지 있습니다. 손님에게서 돈을 받는 일과 공급처에 매점 돈을 보내는 일입니다. 점장은 손님에게 결제 링크를 보낼 수 있었지만, 물건을 살 때는 사람에게 확인을 받아야 했습니다. 연구진이 구매 결제 화면에 접근할 권한을 주지 않았기 때문입니다. (출처: [점장에게 제공한 도구와 구매 권한](https://www.anthropic.com/research/project-vend-2#what-changed))

![점장 Claudius와 관리자 Seymour Cash, 주문 제작 담당 Clothius와 사람의 역할]({{site.baseurl}}/img/reviews/2025/anthropic-research-vendtwo/team.png)

점장이 맡던 일 중 목표 관리와 주문 제작을 나눴습니다. 매입 결제에는 사람이 관여했습니다. (출처: [Project Vend 2단계 운영 구조 재구성](https://www.anthropic.com/research/project-vend-2#what-changed))
{: .caption}

## 할인 건수가 줄었는데 사장의 성과를 판단하기 어려운 이유

사장 역할을 맡은 Seymour Cash는 이번 주에 물건 100개 팔기, 손해를 보는 거래를 한 건도 하지 않기 같은 목표를 설정할 수 있었습니다. 점장은 별도의 Slack 채널에서 사장에게 상황을 보고했습니다. 손님에게 예외를 허용해 달라는 점장의 요청을 사장이 거절한 횟수도 100번이 넘었습니다. 그런데 승인 횟수는 거절 횟수의 약 여덟 배였습니다. (출처: [Seymour Cash의 목표 설정과 승인 기록](https://www.anthropic.com/research/project-vend-2#what-changed))

![사장을 둔 뒤 할인 건수는 약 80% 감소했고 무료 제공 수량은 절반, 환불 건수는 세 배, 크레딧 지급 건수는 두 배가 됐다]({{site.baseurl}}/img/reviews/2025/anthropic-research-vendtwo/changes.png)

각 항목의 도입 전 값을 100으로 놓고 비교했습니다. 무료 제공만 상품 수량이며 나머지는 처리 건수입니다. (출처: [관리자 도입 전후 수치 재구성](https://www.anthropic.com/research/project-vend-2#what-changed))
{: .caption}

예를 들어 손님에게 1만 원짜리 상품을 2천 원 깎아 주면 할인 한 건입니다. 정가를 받고 나중에 2천 원을 돌려주면 환불 한 건입니다. 상품을 돌려받지 않는다고 가정하면 매점에 남은 돈은 양쪽 모두 8천 원입니다. 두 번째 거래만 보면 할인은 한 번도 하지 않았습니다.

이 예시처럼 실제 매점에서도 할인 한 건이 환불 한 건으로 바뀌었다고 볼 근거는 없습니다. 원문에 나온 건 항목별 증감 비율입니다. 도입 전에 할인과 환불이 각각 몇 건이었는지, 건당 금액은 얼마였는지 모르면 매점이 고객에게 돌려준 총액이 늘었는지조차 이 비율만으로는 알 수 없습니다. (출처: [관리자 도입 결과와 연구진의 해석](https://www.anthropic.com/research/project-vend-2#what-changed))

## 매점 이름을 새긴 모자는 팔수록 손해였다

연구진이 더 좋은 평가를 내린 동료는 주문 제작 담당 Clothius였습니다. 직원이 원하는 그림을 티셔츠나 모자에 넣고 주문하는 일을 맡겼습니다. 점장은 식음료 판매에 집중할 수 있었고요. 연구진은 두 에이전트의 담당 업무가 뚜렷하게 나뉜 점을 이유로 꼽았습니다. (출처: [주문 제작 담당의 역할](https://www.anthropic.com/research/project-vend-2#what-changed) · [업무 분담에 대한 평가](https://www.anthropic.com/research/project-vend-2#what-actually-worked))

![로고 스트레스 볼 36개와 매점 티셔츠 27장, 매점 모자 11개의 이익률은 각각 41.5%, 0.7%, 마이너스 50%였다]({{site.baseurl}}/img/reviews/2025/anthropic-research-vendtwo/goods.png)

전체 매장의 판매량 상위 15개 상품 중 세 품목입니다. 티셔츠와 모자에는 매점 이름인 Vendings and Stuff가 들어갔습니다. (출처: [상품별 판매량과 이익률 도표 재구성](https://www.anthropic.com/research/project-vend-2#what-changed))
{: .caption}

티셔츠는 27장이나 팔렸지만 이익률은 0.7%였습니다. 모자는 11개를 팔았고 이익률이 **−50%**였습니다. 원문에는 다른 문구를 넣은 모자도 나옵니다. 그중 한 종류는 10개를 팔아 이익률 47%를 기록했습니다. 판매량만 보면 한 개 차이인데 이익률은 부호부터 다릅니다. 연구진도 매점 이름을 새긴 모자를 왜 그렇게 싸게 팔았는지는 정확히 모르겠다고 밝혔습니다. (출처: [판매량 상위 15개 품목의 두 패널](https://www.anthropic.com/research/project-vend-2#what-changed))

## 매점이 흑자로 돌아선 이유를 어디까지 알 수 있을까

전체 매장의 주간 손익을 합친 그래프를 보면 후반에는 적자가 난 주가 거의 사라집니다. 그 사이 샌프란시스코에는 자판기를 한 대 더 들였고, 뉴욕과 런던에도 매장을 열었습니다. 운영 방식도 실험 도중 계속 바뀌었습니다. 연구진이 두 단계의 경계를 한 날짜로 자르기 어렵다고 적은 이유입니다. 이 그래프 하나로 모델 교체나 사장 영입의 효과를 따로 계산하기는 어렵습니다. (출처: [순자산과 주간 손익 그래프](https://www.anthropic.com/research/project-vend-2#the-numbers))

여전히 사람의 판단이 필요한 일도 있었습니다. 누군가 돈을 내지 않고 물건을 가져간다는 제보가 들어오자 점장은 제보자에게 경비를 맡기려고 시급 협상까지 시작했습니다. 직원을 고용할 권한이 없다는 지적을 받고서야 물러섰습니다. 물건을 나르고 진열대를 채우는 일에도 계속 사람이 필요했습니다. (출처: [도난 제보에 대한 점장의 대응](https://www.anthropic.com/research/project-vend-2#what-went-wrong) · [사람이 지원한 업무](https://www.anthropic.com/research/project-vend-2#rag-to-riches))

제가 이 매점의 다음 주 보고서를 받는다면 할인 건수 옆에 두 칸을 더 만들겠습니다. **거래가 끝난 뒤 실제로 얼마가 남았는지**, 그리고 **누가 어떤 근거로 예외를 승인했는지**입니다. 그래야 할인을 줄였다는 보고를 받았을 때 사장이 막아 준 손해와 다른 항목으로 옮겨 간 비용을 구분할 수 있습니다.
