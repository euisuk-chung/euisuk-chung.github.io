---
type: "Blog Post"
title: "[Anthropic][Economics] (26.09.09) AI가 만드는 경제 시나리오에서 무엇을 바꿔 볼까"
description: "앤스로픽의 경제 시나리오 탐색기가 AI 역량과 도입 속도 가정에 따라 노동과 성장의 변화를 그리는 방식을 살펴봅니다."
date: "2026-09-09"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/institute/econ-scenarios"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:33:55+09:00"
sources:
  - id: "b7d3d957-1831-4140-932e-41dc8c211c55"
    resource: "https://www.anthropic.com/institute/econ-scenarios"
    title: "Scenarios for our economic future"
    last_modified: "2026-10-23T20:56:39Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-scenarios/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-econ-scenarios/"
---

2030년 초 미국의 평균임금이 AI가 없는 경우보다 2.1% 높아진다고 해 보겠습니다. 사무직으로 일하는 사람도 그만큼 더 벌게 될까요? 앤스로픽의 경제 시나리오 가운데 이 숫자가 나오는 열을 따라 내려가 보면, 사무직이 속한 직군의 임금은 오히려 0.3% 낮습니다. 같은 모형에서 두 결과가 함께 나옵니다. (출처: [기술 보고서 표 3, 중간 시나리오의 임금](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=31))

## 발전 속도와 도입 속도를 따로 놓습니다

[앤스로픽의 경제 시나리오 탐색기](https://www.anthropic.com/institute/econ-scenarios)는 간호사의 하루로 시작합니다. 환자가 목욕하는 걸 돕고, 퇴원 안내문을 쓰고, 병동에 필요한 물품을 주문합니다. AI가 안내문 초안을 써 주면 간호사가 읽고 고칠 수 있습니다. 물품 주문은 아예 자동화할 수도 있습니다. 그러는 사이 AI가 제안한 환자 관리 계획을 검토하는 일이 새로 생길 수 있습니다. 같은 직업 안에서도 AI가 맡는 역할은 업무마다 다릅니다. (출처: [원문의 간호사 사례](https://www.anthropic.com/institute/econ-scenarios))

간호사가 안내문을 하루에 열 번 쓴다고 가정해 보겠습니다. AI가 열 번 모두 초안을 쓸 수 있어도 실제로 두 번만 썼다면 이 업무의 도입 비율은 20%입니다. 연구진은 이처럼 **AI를 쓸 수 있는 업무의 범위**와 **그 일을 할 때 실제로 AI를 쓰는 비율**을 따로 둡니다. 탐색기에서는 여기에 AI가 혼자 처리하는 비율, 생산성 향상 폭, 직업을 바꾸는 사람이 새 일자리를 구하는 데 걸리는 기간까지 바꿔 볼 수 있습니다. (출처: [탐색기의 다섯 가지 질문](https://www.anthropic.com/institute/econ-scenarios) · [보고서 2.1.2절, 업무와 수행 횟수](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=10))

### 100칸 중 몇 칸에 AI를 쓸까

보고서의 중간 시나리오(Substantial)를 따라가 보겠습니다. 모형이 다루는 업무 전체를 비중에 따라 100칸에 나누면 2030년 초에 AI를 적용할 수 있는 범위는 30칸입니다. 그중 40%에 AI를 쓰니 전체로 보면 12칸입니다. 직장인 100명 중 12명을 가리키는 수치는 아닙니다. (출처: [보고서 표 1의 적용 범위](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=23) · [도입 비율](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=24) · [4.2절의 계산](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=32))

![전체 100칸에서 남색과 청록 30칸은 AI 적용 가능 범위이고 그중 청록 12칸은 실제 사용분](/img/reviews/2026/anthropic-research-scenarios/reach.png)

남색 18칸은 AI를 쓸 수 있어도 쓰지 않는 몫입니다. (출처: [보고서 4.2절의 가정을 100칸으로 환산](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=32))
{: .caption}

12칸을 한 번 더 나눕니다. 이 시나리오에서는 AI를 쓰는 일의 75%를 자동화하고 나머지 25%에서는 사람이 AI의 도움을 받습니다. 전체 100칸 중 자동화하는 몫은 9칸이고, 사람이 계속 맡되 AI가 돕는 몫은 3칸입니다. 같은 업무를 처리할 때 생산성이 약 57% 높아진다는 가정도 AI를 쓰는 업무에만 적용합니다. (출처: [보고서 4.2절, 생산성과 자동화 비중](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=32))

![AI를 사용하는 12칸을 자동화 9칸과 사람의 일을 보조하는 3칸으로 나눈 도식](/img/reviews/2026/anthropic-research-scenarios/split.png)

연구진은 자동화한 업무 네 개당 사람이 맡을 새 업무가 하나 생긴다고 가정했습니다. (출처: [보고서 표 1의 새 업무 비율](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=24) · [중간 시나리오](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=32))
{: .caption}

## 성장률과 노동시장 결과는 같은 방향을 보장하지 않습니다

보고서에서 비교 기준으로 삼은 미국 경제는 AI를 도입하지 않아도 매년 2%씩 성장합니다. 중간 시나리오에서 **2030년 초 GDP가 8.3% 높다**고 할 때 비교 대상은 이렇게 성장한 같은 시점의 미국 경제입니다. 반면 **5.4%**는 중간 시나리오에서 2030년 초까지 직전 12개월 동안의 GDP 성장률입니다. 보고서는 성장률을 로그 변화율로 계산했습니다. (출처: [보고서 10쪽, AI가 없는 경로](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=10) · [표 3의 수치와 주석](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=31) · [그림 2](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=32))

![2030년 초 미국 GDP가 AI 없는 경로보다 높은 비율은 완만한 변화 1.6%, 중간 시나리오 8.3%, 극단적 변화 32.4%](/img/reviews/2026/anthropic-research-scenarios/gdp.png)

그림 2의 마지막 시점에서 GDP 수준만 비교했습니다. 세 막대는 각각 다른 가정으로 계산한 결과입니다. (출처: [보고서 그림 2](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=32) · [표 3 A](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=31))
{: .caption}

처음 질문으로 돌아가 보겠습니다. 연구진은 관리·전문·판매·사무직 등을 인지 직군(cognitive occupations)으로 묶었습니다. 모형에서 AI가 직접 바꾸는 업무는 이 직군에 한정됩니다. 다른 직군도 수요가 달라지면 영향을 받습니다. 원문에선 설계와 인허가가 빨라지면 더 많은 공사를 시작하게 돼 현장에서 일할 사람이 더 필요해질 수 있다는 예를 듭니다. (출처: [보고서 10쪽, 두 직군의 구분](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=10) · [탐색기의 건설 사례](https://www.anthropic.com/institute/econ-scenarios))

![중간 시나리오에서 전체 평균임금은 2.1% 높고 인지 직군 임금은 0.3% 낮으며 기타 직군 임금은 5.9% 높다](/img/reviews/2026/anthropic-research-scenarios/pay.png)

세 막대 모두 2030년 초 AI가 없는 경로의 해당 임금과 비교했습니다. (출처: [보고서 표 3 B](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=31) · [그림 3과 직군별 설명](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=33))
{: .caption}

다른 직군에서 채용이 늘어도 당장 그 자리로 옮겨 갈 수 있는 건 아닙니다. 중간 시나리오에서 인지 직군의 고용은 2026년 중반보다 3.9% 줄고 기타 직군의 고용은 4.6% 늘어납니다. 그런데 2030년 초의 전체 실업률도 4.6%입니다. 마침 숫자가 같지만 앞의 4.6%는 한 직군의 고용 변화율이고 뒤의 4.6%는 전체 노동력 중 실업자의 비율입니다. (출처: [보고서 그림 4와 4.2절](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=34) · [표 3 C](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=31))

![인지 직군 실업률은 기준 2.9%와 중간 시나리오 4.5%, 전체 실업률은 기준 3.8%와 중간 시나리오 4.6%](/img/reviews/2026/anthropic-research-scenarios/jobs.png)

왼쪽은 인지 직군, 오른쪽은 전체 노동력을 기준으로 한 2030년 초 실업률입니다. (출처: [보고서 그림 4의 가운데와 오른쪽 패널](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=34))
{: .caption}

## 같은 AI를 두고 조건을 하나씩 바꾸면

세 시나리오를 한꺼번에 비교하면 어떤 가정 때문에 결과가 달라졌는지 가려내기 어렵습니다. 예를 들어 극단적 변화(Extreme)에서는 전체 업무 중 AI를 쓰는 비중을 30%까지 올리고, 그 안에서 90%를 자동화하며, 자동화로 새로 생기는 인지 업무는 없다고 둡니다. 이때 전체 실업률은 11.9%이고 인지 직군 실업률은 17.9%입니다. (출처: [보고서 4.3절, 극단적 변화의 가정](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=34) · [표 3 C](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=31))

보고서 뒤쪽에는 한 번에 조건 하나만 바꿔 본 표가 두 개 있습니다.

- **자본 공급**을 바꾼 표 5를 보겠습니다. 중간 시나리오에서 수익률이 높아져도 설비 같은 자본을 늘리기 어렵다고 가정해 공급 탄력성을 3에서 1로 낮춥니다. GDP는 여전히 AI가 없는 경로보다 6.4% 높지만, 평균임금은 2.1% 높았던 데서 1.6% 낮은 쪽으로 바뀝니다. (출처: [보고서 표 5, 중간 시나리오](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=37))
- **임금 조정 속도**를 바꾼 표 6은 극단적 변화의 인지 직군을 보겠습니다. 임금이 더 천천히 조정되도록 경직성 계수를 0.5에서 0.9로 올리면 임금이 AI 없는 경로보다 11.5% 낮은 수준에서 2.8% 높은 수준으로 바뀝니다. 그 대신 이 직군의 실업률은 17.9%에서 24.0%로 올라갑니다. (출처: [보고서 4.6절](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=37) · [표 6](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=38))

직접 탐색기를 열었다면 AI 역량과 도입 비율은 그대로 둔 채 새 일자리를 구하는 데 걸리는 시간만 바꿔 보세요. GDP와 실업률을 나란히 놓고 보면 기술이 할 수 있는 일과 사람이 일자리를 옮기는 데 걸리는 시간이 결과에 각각 어떻게 반영되는지 비교하기 좋습니다. 세 경로에 발생 확률이 붙어 있는 건 아닙니다. 고성능 로봇이 물리적인 업무까지 광범위하게 맡는 상황도 이번 모형의 범위에서 빠져 있습니다. (출처: [탐색기와 모형의 한계](https://www.anthropic.com/institute/econ-scenarios) · [보고서의 모형 개요](https://www.anthropic.com/research/working-papers/2026-02/economic-scenarios-for-transformative-ai.pdf#page=7))
