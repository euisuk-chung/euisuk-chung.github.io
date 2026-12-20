---
type: "Blog Post"
title: "[Anthropic][Economics] (26.09.30) 로봇이 할 수 있는 일과 당장 맡길 수 있는 일"
description: "미국 노동시간을 기준으로 로봇이 수행할 수 있는 물리 작업의 비중과 도입 비용의 차이를 살펴봅니다."
date: "2026-09-30"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/what-work-can-robots-do"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:33:55+09:00"
sources:
  - id: "article-762ab1c0-19a5-4632-b0ab-c2d47a440298"
    resource: "https://www.anthropic.com/research/what-work-can-robots-do"
    title: "What work can robots do?"
    last_modified: "2026-11-13T17:02:43.430Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-robots/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-what-work-can-robots-do/"
---

상자를 펼치고, 물건을 담고, 송장을 붙여서 내보내는 창고를 생각해 보겠습니다. 포장 로봇이 이 일을 척척 해내는 영상을 봤습니다. 그럼 우리 창고에도 들여놓는 게 나을까요?

앤스로픽 연구진은 미국 전체 노동시간 가운데 로봇이 환경을 갖춰 주면 수행할 수 있는 일이 약 **34%**, 사람에게 같은 양의 일을 맡길 때보다 비용이 적게 드는 일이 **0.3%**라고 추정했습니다. 두 숫자 사이의 차이를 이해하려면 먼저 로봇이 일을 할 수 있다고 판단한 기준부터 살펴봐야 합니다. (출처: [앤스로픽 연구 요약](https://www.anthropic.com/research/what-work-can-robots-do) · [그림 8, 비용 경쟁력](https://www.anthropic.com/research/what-work-can-robots-do#robot-costs-and-adoption))

## 직업을 여러 과업으로 나눴습니다

연구팀은 미국 직업 정보 데이터베이스 O*NET에 있는 약 900개 직업과 1만 9천 개 과업에서 출발했습니다. 이 가운데 자동화하려면 물리적인 동작이 필요하다고 분류한 과업은 7,594개였습니다. 사람이 손으로 계산기를 두드리는 일은 계산 자체를 소프트웨어에 맡길 수 있어 빠졌습니다. 반대로 차 모양을 감지해 분사 장치를 스스로 조절하는 세차기는 이 연구에서 로봇으로 봤습니다. (출처: [물리 과업과 로봇의 정의](https://www.anthropic.com/research/what-work-can-robots-do#measuring-exposure))

![E0 수행 불가부터 E3 비정형 환경까지 네 등급의 기준과 과업 예시](/img/reviews/2026/anthropic-research-robots/tiers.png)

로봇이 어떤 환경에서 그 일을 해낼 수 있는지에 따라 등급이 달라집니다. (출처: [그림 1과 2 재구성](https://www.anthropic.com/research/what-work-can-robots-do#measuring-exposure))
{: .caption}

병원 안에서도 두 가지 환경을 떠올릴 수 있습니다. 로봇에 맞춰 설계한 컨베이어에서 환자 식단에 맞게 음식을 담는 일은 E1입니다. 사람이 일하는 병원 복도를 따라 약품을 운반하는 일은 E2입니다. 복도 배치와 출입 규칙이 있어 어느 정도 예측할 수 있는 환경입니다. 택시가 승객을 태우고 도로를 달리는 일은 E3에 들어갑니다. (출처: [그림 2, 등급별 사례](https://www.anthropic.com/research/what-work-can-robots-do#measuring-exposure))

## 도랑을 파는 로봇이 있는데 왜 E0일까?

도랑을 파는 일도 현장마다 다릅니다. 탁 트인 땅에 도랑을 곧게 팔 때는 자율 굴착 장비를 쓸 수 있습니다. 그런데 땅속에 배관이 묻혀 있어 주변 흙을 손으로 조심스럽게 걷어 내야 한다면 어떨까요? 연구진이 조사한 장비로는 이 작업이 어려웠습니다. (출처: [도랑 파기 사례](https://www.anthropic.com/research/what-work-can-robots-do#measuring-exposure))

![개활지 직선 굴착은 E3, 매설 배관 주변의 세밀한 굴착은 E0인 도랑 파기 사례](/img/reviews/2026/anthropic-research-robots/dig.png)

도랑을 파는 여러 방식 중 두 가지입니다. 시간 비중은 Claude가 추정했습니다. (출처: [작업별 시간 추정](https://www.anthropic.com/research/what-work-can-robots-do#measuring-exposure))
{: .caption}

연구팀은 Claude가 실제 배치나 판매, 시연 자료를 찾아 속도와 오류율, 신뢰성 등을 고려해 사례별로 등급을 매기게 했습니다. 이어서 **추정 작업 시간의 절반 이상**을 처리할 수 있는 환경 중 제약이 가장 적은 쪽을 택했습니다. 다른 사례까지 합치면 도랑 파기에는 배관 주변 작업처럼 까다로운 일이 더 많아 과업 전체가 E0로 분류됐습니다. (출처: [노출 등급 판정 절차](https://www.anthropic.com/research/what-work-can-robots-do#measuring-exposure))

## 물리 작업에서 74%, 전체 노동시간에서 34%

![물리 작업 시간 중 E0 26.3%, E1 49.8%, E2 22.0%, E3 1.9%를 가로 막대로 비교](/img/reviews/2026/anthropic-research-robots/physical.png)

직업별 취업자 수와 각 과업에 쓰는 시간을 반영한 비중입니다. (출처: [그림 2 재구성](https://www.anthropic.com/research/what-work-can-robots-do#measuring-exposure))
{: .caption}

물리 작업에 드는 시간 중 로봇이 할 수 있다고 분류한 E1부터 E3까지를 더하면 73.7%입니다. 이때 가장 큰 몫을 차지한 49.8%는 로봇 전용 환경이 필요한 E1입니다. 사람의 일터를 그대로 두고 어디서나 일하는 로봇을 떠올리면 이 수치가 지나치게 커 보이는 이유입니다. (출처: [그림 2, 물리 과업의 분포](https://www.anthropic.com/research/what-work-can-robots-do#measuring-exposure))

![미국 전체 노동시간 100시간 중 인지 및 대인 업무 54시간, E0 12시간, E1에서 E3까지 34시간](/img/reviews/2026/anthropic-research-robots/hours.png)

미국 전체 노동시간을 100시간으로 환산하면 물리 작업은 약 46시간입니다. (출처: [그림 3 재구성](https://www.anthropic.com/research/what-work-can-robots-do#what-work-can-robots-do))
{: .caption}

이번엔 인지 업무와 사람을 상대하는 업무까지 포함해 보겠습니다. 전체 100시간 가운데 로봇 전용 환경에서 가능한 일이 약 23시간, 구조화된 일터에서 가능한 일이 10시간, 비정형 환경에서도 가능한 일이 1시간입니다. 이 셋을 더하면 처음의 34시간이 나옵니다. (출처: [그림 3, 전체 노동시간 기준](https://www.anthropic.com/research/what-work-can-robots-do#what-work-can-robots-do))

## 수행 가능성과 비용 경쟁력

다시 창고로 돌아가 보겠습니다. 연구팀이 계산한 포장 설비의 구매·설치 비용은 200만 달러를 넘습니다. 하지만 한 해에 처리할 수 있는 물량도 약 14명분입니다. 연구팀은 설비 수명 약 10년과 자본 비용 8%를 적용해 연간 고정비를 구하고 전기료, 유지보수비, 사람이 감독하는 데 드는 비용도 반영했습니다. (출처: [그림 7, 포장 설비 비용 산정](https://www.anthropic.com/research/what-work-can-robots-do#robot-costs-and-adoption))

![포장 담당자의 총보상에서 해당 작업에 쓰는 97%를 반영한 금액과 로봇의 연간 비용 비교](/img/reviews/2026/anthropic-research-robots/annual.png)

사람 한 명이 1년 동안 처리하는 물량을 기준으로 그림 7에 표시된 반올림 값을 사용했습니다. (출처: [그림 7과 과업별 비용 계산](https://www.anthropic.com/research/what-work-can-robots-do#robot-costs-and-adoption))
{: .caption}

포장 담당자의 연간 총보상 중간값은 49,000달러입니다. 이 중 로봇이 맡을 수 있는 작업에 쓰는 시간은 97%라서 비교 기준은 약 47,530달러가 됩니다. 로봇으로 같은 양을 처리하는 데는 연간 45,400달러가 듭니다. 반면 식기 세척은 작업 시간의 100%를 로봇이 맡을 수 있다고 평가했는데도 사람은 45,000달러, 로봇은 172,000달러로 추정됐습니다. (출처: [그림 7, 포장과 식기 세척 비교](https://www.anthropic.com/research/what-work-can-robots-do#robot-costs-and-adoption))

전체 노동시간 중 로봇 쪽이 더 저렴한 비중을 구할 때는 직업별 보상 분포에서 여섯 지점을 비교했습니다. 이때 나온 값이 0.3%입니다. 지금과 같은 작업을 할 수 있다고 놓고 모든 로봇의 비용을 일률적으로 약 70% 낮추면 이 비중은 약 10%로 올라갑니다. 해마다 3%씩 낮아지면 약 40년이 걸린다는 계산도 이 가정에서 나온 시나리오입니다. (출처: [그림 8, 비용 하락 가정과 계산 방법](https://www.anthropic.com/research/what-work-can-robots-do#robot-costs-and-adoption))

우리 창고에서는 설비를 얼마나 자주 돌릴 수 있을까요? 포장할 물건이 적으면 같은 설비를 들여놔도 상자 하나당 고정비가 올라갑니다. 규격을 벗어난 물건을 처리하고 고장 난 설비를 수리할 사람도 필요합니다. 로봇이 상자를 잘 옮기는 모습을 봤다면, 다음에는 그 설비가 1년에 처리한 물량과 중간에 사람이 개입한 기록을 같이 보고 싶습니다. (출처: [예외 처리와 남은 작업](https://www.anthropic.com/research/what-work-can-robots-do#robot-costs-and-adoption) · [연구 논의](https://www.anthropic.com/research/what-work-can-robots-do#discussion))
