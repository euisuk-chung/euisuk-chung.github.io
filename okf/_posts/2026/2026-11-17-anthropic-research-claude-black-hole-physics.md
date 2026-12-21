---
type: "Blog Post"
title: "[Anthropic][Science] (26.11.17) Claude가 푼 블랙홀 물리학의 두 문제"
description: "호킹–페이지 전이의 약한 결합 계산과 3차원 중력 모듈러 부트스트랩에서 보고된 두 결과를 설명합니다."
date: "2026-11-17"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/claude-black-hole-physics"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:17:15+09:00"
sources:
  - id: "fc4f2c2a-e2fe-420d-9794-dacb24bee3dc"
    resource: "https://www.anthropic.com/research/claude-black-hole-physics"
    title: "Claude solves two open problems in the physics of black holes"
    last_modified: "2026-11-18T21:42:44.116Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-blackholes/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-black-hole-physics/"
---

가장 가벼운 블랙홀은 얼마나 무거울 수 있을까? 얼핏 모순처럼 들리는 질문이다. 우주의 법칙을 다르게 정한 모형을 여러 개 만들어 보자. 각 모형에서 가장 가벼운 블랙홀을 하나씩 골라 나란히 놓으면, 모형마다 그 값이 다를 수 있다. 이 최솟값이 어디까지 커질 수 있는지 알면 물리 법칙의 후보를 일부 지울 수 있다. (출처: [앤스로픽의 두 모형 소개](https://www.anthropic.com/research/claude-black-hole-physics))

Claude가 다룬 다른 문제는 모형 우주의 온도를 높일 때 블랙홀이 지배하는 상태로 갑자기 넘어가는지를 묻는다. 두 질문에는 공통점이 있다. 중력을 직접 계산하기 어려울 때 **공간의 경계에 놓인 양자 이론**을 이용한다는 점이다. (출처: [홀로그래피 이중성과 두 질문](https://www.anthropic.com/research/claude-black-hole-physics#introduction))

## 경계에서 안쪽을 계산하는 법

홀로그래피 이중성에 따르면 특정 모형에서 중력이 있는 시공간 내부의 현상을 한 차원 낮은 경계에 있는 양자 이론으로도 기술할 수 있다. 경계 쪽 이론에는 중력이 없다. 한쪽에서 풀기 어려운 문제라도 다른 쪽에서는 이미 아는 계산법을 적용할 수 있다. (출처: [홀로그래피 이중성](https://www.anthropic.com/research/claude-black-hole-physics#introduction))

![안쪽의 중력이 있는 영역과 바깥 둘레의 양자 이론을 구분해 그린 개념도](/img/reviews/2026/anthropic-research-blackholes/dual.png)

그림 1. 청록색 경계에 놓인 이론으로 안쪽 물리를 기술한다. (출처: [앤스로픽의 내부와 경계 설명](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition))
{: .caption}

안쪽에서 무엇을 계산해야 하는지 이해하려면 이중 슬릿 실험이 도움이 된다. 전자 하나가 검출기에 남기는 흔적은 점 하나다. 그런데 어느 틈을 통과했는지 측정하지 않고 전자를 하나씩 계속 보내면 밝고 어두운 줄무늬가 나타난다. 두 경로를 거쳐 같은 지점에 도달할 확률진폭을 먼저 더해야 이 간섭무늬를 설명할 수 있다. (출처: [이중 슬릿 실험과 경로의 합](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition))

![위아래 틈을 지나는 두 경로가 오른쪽 검출기의 한 지점으로 이어진다.](/img/reviews/2026/anthropic-research-blackholes/paths.png)

그림 2. 같은 도착점으로 향하는 경로 두 개만 표시했다. (출처: [원문 이중 슬릿 도해를 바탕으로 재구성](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition))
{: .caption}

중력까지 양자적으로 다루면 입자가 움직이는 배경인 시공간의 모양 자체도 합산 대상이 된다. 가능한 모든 모양을 더하기는 어렵다. 호킹과 페이지가 살펴본 특별한 경우를 생각해 보자. 열이 빠져나가지 않는 그릇에 비유할 수 있는 AdS(anti-de Sitter) 시공간에서는 온도에 따라 어떤 상태의 기여가 가장 큰지 비교할 수 있다. (출처: [시공간의 합과 AdS 모형](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition))

## 첫 번째 질문, 온도를 올리면 한순간에 바뀔까

낮은 온도에서는 중력자를 포함한 입자 기체가, 높은 온도에서는 큰 블랙홀이 있는 상태가 열평형 계산을 지배한다. 1983년 호킹과 페이지는 이 우세가 특정 온도에서 갑자기 뒤집힌다는 사실을 보였다. 작은 블랙홀이 있는 경우도 계산에 등장하지만 이 조건에서는 지배적인 상태가 되지 않는다. (출처: [호킹–페이지 전이와 세 가지 상태](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition))

![저온의 기체와 고온의 큰 블랙홀이 우세한 영역을 호킹–페이지 온도로 나눈 그림](/img/reviews/2026/anthropic-research-blackholes/thermal.png)

그림 3. 가운데 선을 지나면 열평형에서 가장 크게 기여하는 상태가 바뀐다. (출처: [원문 온도 도표를 바탕으로 재구성](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition))
{: .caption}

여기서 두 가지를 구분해야 한다. **온도**는 올리면서 전이를 관찰하는 변수다. **결합 세기**는 경계 이론에서 입자들이 얼마나 강하게 상호작용하는지를 나타낸다. 호킹과 페이지의 고전 중력 계산은 경계 이론의 강한 결합에 대응한다. 결합이 약하면 시공간을 매끈한 모양 하나로 보는 근사가 잘 맞지 않는다. 경계 쪽에서는 이때도 온도에 따른 전이가 있다는 걸 알고 있었다. 남은 질문은 변화가 불연속적인지였다. (출처: [강한 결합과 약한 결합의 차이](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition))

### 20년 넘게 계산하지 못한 계수

연구진이 다룬 경계 이론은 초대칭이 있는 N=4 양–밀스 이론이다. 상호작용이 전혀 없는 경우에서 출발해 약한 상호작용의 효과를 조금씩 더한다. 2003년 연구에서 전이의 성격을 판별할 단서가 나왔다. 상태를 구분하는 양인 폴랴코프 루프의 유효 작용에서 **4차항 계수의 부호**를 구하면 된다. 이 계수를 계산하려면 세 루프 수준의 보정까지 가야 한다. (출처: [계산의 배경](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition) · [호킹–페이지 전이 프리프린트 초록](https://hexagonmath.org/2611.00175v1))

![상호작용이 없는 이론에 보정을 더해 세 루프에서 4차항 계수의 부호를 확인하는 순서](/img/reviews/2026/anthropic-research-blackholes/loop.png)

그림 4. 세 루프는 계산 단계이고 4차항은 유효 작용에서 살펴볼 항이다. (출처: [호킹–페이지 전이 프리프린트](https://hexagonmath.org/2611.00175v1))
{: .caption}

수천 개 항을 다뤄야 했고 그대로 더하면 무한대가 나오는 부분도 처리해야 했다. 앤스로픽에 따르면 Claude 에이전트들이 계산의 거의 모든 부분을 서로 독립적으로 두 번씩 구했다. 물리학자는 답을 아는 특수한 경우에 결과가 맞는지 확인했다. 별도로 다른 방법을 쓴 Claude의 계산도 같은 결론에 도달했다. 계수는 음수였고 약한 결합에서도 **1차 상전이**가 나타났다. (출처: [계산과 대조 과정](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition) · [첫 프리프린트의 결과와 검증 기록](https://hexagonmath.org/2611.00175v1))

![약한 결합과 강한 결합 양끝에는 1차 상전이를 표시하고 중간 영역은 미해결로 남긴 그림](/img/reviews/2026/anthropic-research-blackholes/limits.png)

그림 5. 가로축은 그림 3의 온도와 달리 결합 세기다. (출처: [전이의 성격이 확인된 두 영역](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition))
{: .caption}

## 두 번째 질문, 가장 가벼운 블랙홀의 질량을 어디까지 제한할까

이번에는 공간 두 차원에 시간 한 차원을 더한 3차원 중력 모형을 본다. 그림 6에서 후보 이론마다 블랙홀을 질량 순으로 늘어놓았다. A에서 가장 무거운 점이 B의 모든 점보다 오른쪽에 있지만, 맨 왼쪽의 붉은 점만 비교하면 B가 더 무겁다. 상한을 낮춰서 B의 붉은 점이 그 밖에 놓이면 B를 후보에서 제외할 수 있다. (출처: [가장 가벼운 블랙홀과 상한의 의미](https://www.anthropic.com/research/claude-black-hole-physics#the-modular-bootstrap))

![질량이 오른쪽으로 커지는 두 줄의 점에서 맨 왼쪽 점은 B가 A보다 오른쪽에 있다.](/img/reviews/2026/anthropic-research-blackholes/light.png)

그림 6. 질량의 순서를 설명하려고 만든 예시다. 점의 위치는 관측값이 아니다. (출처: [모듈러 부트스트랩의 목표](https://www.anthropic.com/research/claude-black-hole-physics#the-modular-bootstrap))
{: .caption}

### 도넛 표면에서 두 방향을 바꾸면

도넛 표면인 토러스에는 가운데 구멍을 크게 도는 고리와 튜브 둘레를 도는 고리가 있다. 둘 중 어느 방향을 시간으로 놓느냐에 따라 양자 이론의 계산이 달라진다. 열평형 계산에서 시간 방향의 고리가 짧을수록 온도는 높다. (출처: [토러스의 두 방향과 온도](https://www.anthropic.com/research/claude-black-hole-physics#the-modular-bootstrap))

![왼쪽 도넛은 긴 고리가 시간이고 오른쪽 도넛은 짧은 고리가 시간이다.](/img/reviews/2026/anthropic-research-blackholes/torus.png)

그림 7. 두 그림에서 주홍색은 시간, 청록색은 공간이다. (출처: [원문의 시간과 공간 교환 도해를 바탕으로 재구성](https://www.anthropic.com/research/claude-black-hole-physics#the-modular-bootstrap))
{: .caption}

어느 쪽을 시간으로 놓아도 같은 토러스의 분배함수는 일치해야 한다. 분배함수는 가능한 에너지 상태들을 온도에 따라 가중해 더한 양이다. 두 방향에서 구한 값이 도저히 같아질 수 없다면 가정한 이론을 버릴 수 있다. 이런 일관성 조건으로 후보를 좁히는 방법이 모듈러 부트스트랩이다. (출처: [두 계산이 맞아야 하는 이유](https://www.anthropic.com/research/claude-black-hole-physics#the-modular-bootstrap) · [두 번째 프리프린트의 가정](https://hexagonmath.org/2611.00174v1))

### 상한을 정하는 분모 9.1266의 의미

앤스로픽은 이 결과를 가장 가벼운 블랙홀의 질량으로 설명한다. 프리프린트에서 직접 다루는 양은 경계의 2차원 등각장론에서 진공을 제외한 가장 가벼운 일차 연산자(primary operator)의 스케일링 차원이다. 연구진은 유니터리이고 콤팩트하며 비라소로 대칭 이외의 보존 전류가 없는 이론을 가정했다. 회전을 구분하지 않는 방식에서 중심 전하가 매우 커질 때 상한이 어떻게 변하는지 구했다. 중심 전하는 이론의 자유도가 얼마나 많은지를 나타내는 척도다. (출처: [중력 쪽 해석](https://www.anthropic.com/research/claude-black-hole-physics#the-modular-bootstrap) · [상한을 구한 대상과 조건](https://hexagonmath.org/2611.00174v1))

중심 전하를 같은 값으로 두면 나누는 수가 커질수록 상한이 낮아진다. 기존에 증명한 분모는 약 8.503이었다. 수치 계산은 9.1 부근을 가리켰다. Claude는 중심 전하가 커질 때 숫자가 조금씩 달라지는 패턴에 주목해 스펙트럼 곡선을 도입했다. 프리프린트가 제시한 최적 분모의 근삿값은 **9.1266**이다. (출처: [수치 계산에서 찾은 패턴](https://www.anthropic.com/research/claude-black-hole-physics#the-modular-bootstrap) · [최적 분모와 보정항](https://hexagonmath.org/2611.00174v1))

![중심 전하에 대한 상한의 선도항 비율은 기존 11.76퍼센트, 새 결과 10.96퍼센트, 블랙홀 출현 기준 8.33퍼센트다.](/img/reviews/2026/anthropic-research-blackholes/bound.png)

그림 8. 각 분모의 역수를 백분율로 환산했다. 마지막 줄은 비교 기준이다. (출처: [모듈러 부트스트랩 프리프린트 초록](https://hexagonmath.org/2611.00174v1))
{: .caption}

중심 전하가 매우 클 때 가장 크게 기여하는 항만 보면, 이 방법으로 상한을 약 10.96%까지 낮출 수 있고 거기서 더 낮출 수 없다는 두 방향의 증명이 필요하다. 수치 계산이 9.1 근처에 모였다는 사실만으로는 두 번째 주장을 뒷받침할 수 없다. 두 방향을 모두 보였기에 블랙홀이 처음 나타나는 기준인 약 8.33%에 이르려면 추가 조건이 필요하다고 말할 수 있다. (출처: [상한의 최적성이 갖는 의미](https://www.anthropic.com/research/claude-black-hole-physics#the-modular-bootstrap) · [증명의 범위](https://hexagonmath.org/2611.00174v1))

## 에이전트들이 나눠서 한 일

앤스로픽 연구자 Hongbin Chen은 Claude가 제안한 후보 22개를 문제별 에이전트에 맡겼다. 에이전트들은 약 6주 동안 다른 에이전트의 진행 기록도 읽었다. 첫 문제에서는 같은 계산을 독립적으로 반복해 답이 일치하는지 확인했다. 두 번째 문제에서는 한 에이전트가 찾은 수치 패턴을 관련 문제를 풀던 다른 에이전트가 계산 방법으로 발전시켰다. (출처: [앤스로픽의 에이전트 연구 과정](https://www.anthropic.com/research/claude-black-hole-physics#a-note-about-claudes-methods))

첫 번째 결과를 보고 나면 약한 결합과 강한 결합 사이에서 전이가 달라지는지가 궁금해진다. 두 번째 결과는 회전을 구분하는 등 조건을 더했을 때 상한을 얼마나 낮출 수 있느냐는 질문을 남긴다. 이 두 모형에서 얻은 수치로 우리 우주의 블랙홀 질량을 정할 수는 없다. (출처: [약한 결합 결과의 범위](https://www.anthropic.com/research/claude-black-hole-physics#the-hawking-page-transition) · [두 결과에 대한 결론](https://www.anthropic.com/research/claude-black-hole-physics#conclusion))
