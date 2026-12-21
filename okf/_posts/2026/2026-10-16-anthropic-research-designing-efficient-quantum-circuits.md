---
type: "Blog Post"
title: "[Anthropic][Science] (26.10.16) Claude는 양자 회로의 비용을 어떻게 줄였나"
description: "정답을 검사할 수 있는 양자 회로 과제에서 설계를 비교한 방법과 결과의 범위를 설명합니다."
date: "2026-10-16"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/designing-efficient-quantum-circuits"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:29:49+09:00"
sources:
  - id: "article-1a31dab5-1fa2-44b2-99c2-c58441acc85b"
    resource: "https://www.anthropic.com/research/designing-efficient-quantum-circuits"
    title: "Designing more efficient quantum circuits with Claude"
    last_modified: "2026-10-20T03:29:32Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-qcost/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-designing-efficient-quantum-circuits/"
---

같은 계산을 하는 양자 회로가 두 개 있습니다. 회로 A는 게이트를 100개 쓰고, 회로 B는 60개만 씁니다. 둘 다 정답을 낸다면 B를 고르면 될까요?

한 가지 조건을 더 붙여 보겠습니다. A를 실행하려면 큐비트가 최대 10개 필요하고 B는 20개가 필요합니다. 지금 쓸 수 있는 큐비트가 15개라면 B는 실행조차 할 수 없습니다. 앤스로픽이 Claude가 설계한 회로를 평가할 때 연산 횟수와 함께 살펴본 게 바로 이 **최대 큐비트 수**입니다. (출처: [앤스로픽의 양자 회로 설계 연구](https://www.anthropic.com/research/designing-efficient-quantum-circuits))

## 양자 회로에서는 어떤 설계가 더 싼가

양자 회로에서 정보를 담는 단위가 큐비트이고, 큐비트의 상태를 바꾸는 기본 연산을 게이트라고 합니다. 게이트마다 실행 비용이 다릅니다. 원문 그림 2에서는 실행 비용이 큰 Toffoli 게이트의 수를 세로축에, 동시에 필요한 큐비트 수의 최댓값을 가로축에 놓았습니다. (출처: [회로의 비용을 설명한 도입부와 그림 2](https://www.anthropic.com/research/designing-efficient-quantum-circuits))

![설명용 회로 A의 비용 점수는 10 곱하기 100으로 1,000이고 회로 B는 20 곱하기 60으로 1,200](/img/reviews/2026/anthropic-research-qcost/score.png)

같은 종류의 게이트를 쓴다고 가정하고 처음의 두 회로에 연구진의 평가 방식을 적용했습니다. (출처: [그림 1의 비용 지표](https://www.anthropic.com/research/designing-efficient-quantum-circuits))
{: .caption}

큐비트 수와 게이트 수를 곱해 보니 A가 1,000, B가 1,200입니다. B는 게이트를 40% 덜 쓰지만 큐비트를 두 배로 쓰기 때문에 점수가 더 높습니다. 이 점수는 설계안을 비교할 때 씁니다. 예를 들어 두 점수의 차이가 20%라고 해서 실제 장치에서 B를 실행하는 데 20% 더 걸린다고 단정하기는 어렵습니다. (출처: [회로 평가 방법과 실제 장치의 조건](https://www.anthropic.com/research/designing-efficient-quantum-circuits#what-we-learned) · [비용 지표 정의](https://www.anthropic.com/research/designing-efficient-quantum-circuits))

## Claude가 제안한 회로를 어떻게 검사했을까

앤스로픽 연구진은 화학, 최적화, 물리 시뮬레이션, 수론에서 뽑은 양자 회로 과제 8개를 제시했습니다. 회로가 어떤 입력을 받아 무엇을 계산해야 하는지 글로 설명하고 Claude가 Python으로 설계안을 작성하게 했습니다. 여기서 중요한 조건은 이번에 고른 회로의 경우 입력마다 기대하는 출력이 정해져 있어 일반 컴퓨터로 결과를 검사할 수 있었다는 겁니다. (출처: [과제 선정과 검사 방법](https://www.anthropic.com/research/designing-efficient-quantum-circuits))

![과제 설명을 받은 Claude가 Python으로 회로를 작성하면 평가기가 정답과 자원 사용량을 확인한 뒤 결과를 다음 설계에 전달하는 과정](/img/reviews/2026/anthropic-research-qcost/loop.png)

먼저 결과를 검사하고, 통과한 설계에 필요한 자원을 셉니다. (출처: [그림 1의 회로 설계와 평가 과정](https://www.anthropic.com/research/designing-efficient-quantum-circuits))
{: .caption}

원문에 나오는 큰 수치 하나는 이번 실험과 구분해서 읽을 필요가 있습니다. 질소를 암모니아로 바꾸는 효소에는 FeMoco라는 금속 복합체가 있습니다. 같은 54궤도 모형으로 이 복합체의 바닥상태 에너지를 계산할 때 필요한 Toffoli 게이트 추정치가 2017년 약 50조 개에서 후속 연구를 거쳐 약 3억 4천만 개까지 줄었습니다. **여러 연구팀이 앞서 이룬 개선**으로, 연구진은 회로를 다시 설계하는 일이 왜 중요한지 설명하려고 이 사례를 들었습니다. (출처: [도입부의 FeMoco 사례](https://www.anthropic.com/research/designing-efficient-quantum-circuits) · [각주 1의 비교 조건과 연구 목록](https://www.anthropic.com/research/designing-efficient-quantum-circuits#footnote-1))

이번에 Claude가 맡은 화학 과제에서는 철과 황을 포함한 분자의 대칭성과 반복 구조를 활용했습니다. 분자의 여러 부분에서 같은 계산이 필요하다면 한 번 구한 결과를 다시 쓸 수 있습니다. (출처: [철과 황을 포함한 분자 시뮬레이션 사례](https://www.anthropic.com/research/designing-efficient-quantum-circuits))

![여러 곳에서 반복되는 계산을 묶어 결과를 재사용하는 원리](/img/reviews/2026/anthropic-research-qcost/reuse.png)

그림 2의 Fe₂S₂ 관련 회로에서 중복 계산을 줄인 원리를 도식으로 옮겼습니다. 반복 횟수는 설명용입니다. (출처: [그림 2의 Fe₂S₂ alias–Select 패널과 본문](https://www.anthropic.com/research/designing-efficient-quantum-circuits))
{: .caption}

원문 그래프에서 기존 설계는 회색 ×, Claude의 설계는 주황색 점입니다. Fe₂S₂ 패널에서 주황색 점은 회색 ×보다 왼쪽 아래에 있습니다. 처음 예시에서는 게이트 수를 줄이면서 큐비트를 더 써야 했는데, 이 사례에서는 두 지표가 모두 줄었습니다. (출처: [그림 2의 두 축과 설계별 표시](https://www.anthropic.com/research/designing-efficient-quantum-circuits))

## 정해진 순서로 실행하기 좋은 계산을 골랐습니다

최적화 과제 하나는 격자 위에 선을 그리는 문제로 이해할 수 있습니다. 각 열에서 지나가도 되는 칸을 몇 개씩 정해 두고, 가능한 한 많은 열에서 그 칸을 통과하는 낮은 차수의 다항식을 찾습니다. 원문에서는 이 문제를 OPI(Optimal Polynomial Intersection)라고 부릅니다. (출처: [그림 3과 격자 위의 최적화 문제](https://www.anthropic.com/research/designing-efficient-quantum-circuits#optimizing-a-quantum-optimizer))

![설명용 격자에서 수평선이 첫째, 둘째, 셋째, 다섯째, 여섯째 열의 허용된 칸을 지나는 모습](/img/reviews/2026/anthropic-research-qcost/curve.png)

주홍색 선은 일곱 열 중 다섯 열을 맞힌 후보입니다. 넷째와 일곱째 열에서는 청록색 칸을 지나지 않습니다. (출처: [그림 3의 문제를 단순화한 예시](https://www.anthropic.com/research/designing-efficient-quantum-circuits#optimizing-a-quantum-optimizer))
{: .caption}

이 문제를 푸는 양자 알고리즘 DQI에서 계산 비용이 큰 부분이 Reed–Solomon 디코더였습니다. 기존 디코더는 입력에 따라 계산 순서와 단계 수가 달라졌습니다. 일반 프로그램이라면 입력에 맞는 경로만 따라가면 되지만 이 연구의 양자 회로는 여러 입력을 하나의 고정된 게이트 순서로 처리해야 했습니다. Claude가 택한 디코더는 정해진 횟수만큼 같은 형태의 계산을 반복하는 방식이었습니다. (출처: [회로가 처리해야 하는 분기](https://www.anthropic.com/research/designing-efficient-quantum-circuits#a-new-reversible-algorithm) · [디코더 선택과 계산 순서](https://www.anthropic.com/research/designing-efficient-quantum-circuits#a-more-efficient-quantum-decoder))

다음 문제는 중간 결과를 보관할 공간입니다. 이 연구에서 다룬 가역 회로에서는 다 쓴 임시 값을 그냥 지울 수 없습니다. 계산을 마친 뒤 보조 큐비트를 원래 상태로 돌려놓으려면 그 과정에 필요한 정보가 있어야 합니다. (출처: [가역 회로의 제약](https://www.anthropic.com/research/designing-efficient-quantum-circuits#a-new-reversible-algorithm) · [디코더의 중간 기록](https://www.anthropic.com/research/designing-efficient-quantum-circuits#a-simplified-approach-to-storage))

![오류 위치 계산 단계에서 같은 약 14만 1천 개의 Toffoli 게이트를 쓰는 두 설계가 기록 저장에 각각 840큐비트와 19큐비트를 사용](/img/reviews/2026/anthropic-research-qcost/bars.png)

그림 4에서 오류 위치를 찾는 부분만 비교했습니다. 오른쪽은 중간 기록을 남기는 데 필요한 큐비트 수입니다. (출처: [그림 4의 세 가지 설계](https://www.anthropic.com/research/designing-efficient-quantum-circuits#a-simplified-approach-to-storage))
{: .caption}

아래 두 줄을 보면 Toffoli 게이트 수는 둘 다 약 14만 1천 개입니다. 그런데 매번 기록을 남기면 840큐비트가 필요하고, 대부분의 정보를 다시 얻을 수 있게 만든 Claude의 설계는 기록 하나를 저장할 19큐비트만 확보했습니다. 회로 전체가 19큐비트로 동작한다는 뜻으로 읽으면 안 되는 이유입니다. (출처: [그림 4의 두 번째와 세 번째 설계](https://www.anthropic.com/research/designing-efficient-quantum-circuits#a-simplified-approach-to-storage))

이렇게 공간을 줄인 데는 조건이 있습니다. 표본 디코딩 4억 300만 회를 시뮬레이션한 결과, 약 1만 회에 한 번은 기록 하나를 보관할 공간으로 부족했습니다. 그 경우에는 계산이 실패하지만 이 과제에서 허용하는 범위 안이었습니다. 한 번도 실패해서는 안 되는 작업이라면 이 선택을 그대로 적용할 수 없습니다. (출처: [기록 공간을 정한 근거와 허용 오차](https://www.anthropic.com/research/designing-efficient-quantum-circuits#a-simplified-approach-to-storage))

연구진이 본문에서 게이트 수를 기존의 약 12분의 1로 줄였다고 설명한 대상은 **디코더 전체**입니다. 그림 4는 그중 오류 위치를 찾는 부분이고, 디코더는 다시 DQI의 한 단계입니다. 실제 장치에서 계산을 마칠 때까지 얼마나 걸릴지는 오류 정정과 하드웨어 제어 비용까지 고려해야 합니다. 처음 두 회로를 비교할 때처럼 무엇을 세었는지, 그 수치가 전체 계산 중 어디에 해당하는지부터 확인해야 합니다. (출처: [디코더 전체의 비교 결과](https://www.anthropic.com/research/designing-efficient-quantum-circuits#a-simplified-approach-to-storage) · [실제 하드웨어에서 추가로 고려할 조건](https://www.anthropic.com/research/designing-efficient-quantum-circuits#what-we-learned))
