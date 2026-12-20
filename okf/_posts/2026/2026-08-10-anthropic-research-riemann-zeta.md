---
type: "Blog Post"
title: "[Anthropic][Science] (26.08.10) 리만 제타 함수 영점의 하한은 어떻게 달라졌나"
description: "리만 가설과 관련된 영점 비율의 하한을 41.6%에서 67.2%로 높였다는 결과를 설명합니다."
date: "2026-08-10"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/riemann-zeta"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-6219c569-ca5f-4f4a-a75e-1a4ae6256e8d"
    resource: "https://www.anthropic.com/research/riemann-zeta"
    title: "Learning more about Claude's mathematical capabilities"
    last_modified: "2026-11-13T22:37:05.606Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-zeta/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-riemann-zeta/"
---

리만 제타 함수의 영점 가운데 적어도 67.2%가 한 직선 위에 있다면, 나머지 32.8%는 어디에 있을까요? 이 질문에서 먼저 짚어야 할 말은 **적어도**입니다. 앤스로픽은 연구용 Claude가 증명할 수 있는 비율의 하한을 41.6%에서 67.2%로 끌어올렸다고 발표했습니다. 실제 영점이 선 안팎으로 몇 대 몇을 이루는지 알아낸 건 아닙니다. (출처: [앤스로픽의 수학 연구 발표](https://www.anthropic.com/research/riemann-zeta))

## 임계선 위에서도 한 번 더 가려 냅니다

함숫값을 0으로 만드는 입력을 영점이라고 합니다. 리만 제타 함수의 입력은 복소수라서, 가로축에 실수부를 놓고 세로축에 허수부를 놓으면 영점의 위치를 점으로 표시할 수 있습니다. 실수부가 1/2인 자리에 세로로 그은 직선이 **임계선**입니다. 리만 가설은 제타 함수의 비자명한 영점이 단 하나도 빠짐없이 이 선 위에 있다는 주장입니다. (출처: [리만 제타 함수와 영점](https://www.anthropic.com/research/riemann-zeta#the-riemann-zeta-function) · [수정 논문 1쪽의 정의](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=1))

논문 첫 쪽의 정리 A를 보면 분자에 들어갈 조건이 하나 더 있습니다. 임계선 위에 있으면서 **단순 영점**이어야 합니다. 단순 영점은 중복도가 1인 영점입니다. 방정식의 근을 셀 때 이중근 하나를 두 번 세는 걸 떠올리면 중복도가 왜 중요한지 알 수 있습니다. (출처: [논문 1.1절과 정리 A(i)](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=1))

![임계선 위 세 자리 가운데 두 자리는 단순 영점이고 나머지 한 자리는 이중 영점인 예](/img/reviews/2026/anthropic-research-zeta/count.png)

중복도를 설명하기 위한 가상 예시입니다. (출처: [논문 1.1절의 집계 기준](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=1))
{: .caption}

그림에서 영점이 있는 자리는 세 곳입니다. 앞의 두 자리는 한 번씩, 셋째 자리는 두 번 세면 분모가 4가 됩니다. 이 중 단순 영점인 두 개만 분자에 들어가므로 비율은 50%입니다. 영점이 **모두 임계선 위에 있어도** 임계선 위 단순 영점의 비율은 100%보다 작을 수 있습니다. 리만 가설에는 모든 영점이 단순해야 한다는 조건이 없기 때문입니다.

## 67.2%는 어느 구간에서 나온 숫자일까

복소평면에서 허수부를 높이로 읽으면, 논문에서는 높이가 T보다 크고 2T 이하인 구간을 봅니다. 가령 T를 100으로 놓으면 100을 넘어서 200까지, T를 1,000으로 놓으면 1,000을 넘어서 2,000까지입니다. 이렇게 구간을 잡는 법과 그 구간에서 어느 비율을 보장할 수 있는지는 별개의 문제입니다. (출처: [정리 A의 구간 정의](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=1))

![왼쪽은 높이가 T보다 크고 2T 이하인 구간이며 오른쪽은 전체 비자명한 영점 수에 대한 임계선 위 단순 영점 수의 비율이다](/img/reviews/2026/anthropic-research-zeta/height.png)

왼쪽은 영점을 세는 범위, 오른쪽은 그 범위에서 구하는 비율입니다. (출처: [정리 A(i)](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=1))
{: .caption}

정리에는 T를 한없이 키울 때 0으로 가는 오차항이 붙습니다. 원하는 만큼 작은 양의 오차를 먼저 고르면, T가 충분히 커진 뒤에는 비율이 논문의 상수에서 그 오차를 뺀 값 아래로 떨어지지 않는다는 뜻입니다. 위에서 예로 든 100에서 200 사이의 영점을 세어 바로 같은 수치가 나와야 한다는 조건은 없습니다. (출처: [논문 1쪽의 점근적 하한](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=1))

![발표문에 적힌 하한이 41.6%에서 67.2%로 25.6%포인트 높아졌다](/img/reviews/2026/anthropic-research-zeta/bound.png)

색칠한 막대는 발표문이 소개한 하한입니다. (출처: [Claude가 얻은 결과](https://www.anthropic.com/research/riemann-zeta#claudes-finding))
{: .caption}

발표문에 적힌 값끼리 빼면 **25.6%포인트** 차이입니다. 수정 논문에는 이전 기록이 12분의 5로 나옵니다. 새 결과도 두 단계로 적혀 있습니다. 기본적인 지시 함수를 쓰면 3분의 2가 나오고, 몽고메리–테일러 함수를 쓰면 하한의 상수가 0.67250…으로 올라갑니다. 발표문의 67.2%는 이 두 번째 결과를 소개한 수치입니다. (출처: [논문 정리 A와 이전 기록](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=1) · [기존 연구와의 비교](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=2))

## 영점의 개수와 행렬의 랭크

영점의 위치를 하나씩 확인하지 않고도 어떻게 개수에 하한을 둘 수 있을까요? 논문은 바일의 에르미트 형식을 이용해 영점에 관한 정보를 행렬로 옮깁니다. 여기서 눈여겨볼 값은 행렬의 랭크입니다. 행렬의 열들 중 서로 선형 독립인 열을 최대 몇 개까지 고를 수 있는지 나타내는 수입니다. (출처: [논문 1.2절의 증명 개요](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=2))

임계선 위 단순 영점이 기여하는 부분만 따로 생각해 보죠. 영점 하나가 더하는 행렬의 랭크는 최대 1입니다. 이 부분의 랭크가 3이 되려면 적어도 세 개가 필요합니다. 같은 방향의 기여가 겹칠 수 있으니 정확히 세 개라고는 할 수 없습니다. 이 간단한 관찰 덕분에 랭크가 몇 이상인지 알아내면 영점이 몇 개 이상인지도 말할 수 있습니다. (출처: [논문 식 (1.2)와 명제 4.1](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=2))

어려운 대목은 그 밖의 영점이 함께 들어 있는 행렬에서 필요한 정보만 끌어내는 일입니다. 처음부터 모든 영점이 임계선 위에 있다고 놓으면 증명하려는 내용의 상당 부분을 가정해 버리게 됩니다. 논문은 선 밖에 영점이 있을 가능성을 남겨 둔 채 행렬의 대각합과 각 원소의 절댓값을 제곱해 더한 값을 이용해 랭크에 하한을 둡니다. 발표문은 이 과정에서 몽고메리와 봄비에리, 아리안, 발루요트와 동료들의 선행 연구가 어떤 역할을 했는지 설명합니다. (출처: [논문 식 (1.1)과 (1.2)](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=2) · [앤스로픽의 선행 연구 설명](https://www.anthropic.com/research/riemann-zeta#the-riemann-zeta-function))

## 비율이 100%에 가까워져도 남는 문제

첫 번째 항목만 조건에 맞지 않고 두 번째부터는 전부 조건을 만족하는 수열을 생각해 봅시다. 처음 열 개를 보면 90%, 백 개를 보면 99%, 천 개를 보면 99.9%가 조건을 만족합니다. 비율은 100%에 한없이 가까워지지만 첫 번째 예외는 계속 남아 있습니다.

![첫 항목만 예외인 수열에서 처음 10개와 100개와 1000개를 볼 때 조건을 만족하는 비율](/img/reviews/2026/anthropic-research-zeta/all.png)

점근적인 비율과 ‘모두’의 차이를 설명하기 위한 가상의 수열입니다. (출처: [비교 대상인 리만 가설의 설명](https://www.anthropic.com/research/riemann-zeta#the-riemann-zeta-function))
{: .caption}

이 차이를 생각하면 처음 질문에 답할 수 있습니다. **32.8%는 발표문의 하한을 100%에서 뺀 산술적인 차이**입니다. 이 값만으로 임계선 밖에 영점이 얼마나 있는지 알 수 없습니다. 반대로 비율에 관한 이번 결과만으로 예외가 하나도 없다고 결론 내릴 수도 없습니다. (출처: [연구팀이 밝힌 성과의 범위](https://www.anthropic.com/research/riemann-zeta#ai-models-progress-in-mathematics))

## 처음 맡긴 문제와 실제로 검토한 증명

앤스로픽 직원 재러드 섬너가 연구용 Claude에 처음 맡긴 일은 리만 가설 자체를 풀어 보라는 것이었습니다. 첫 시도에서 낸 아이디어 650개는 목표한 증명으로 이어지지 않았습니다. 다시 시도할 때는 약 60개의 하위 에이전트가 하루 반 동안 협업했습니다. 두 번의 Claude Code 세션에서 생성한 출력은 총 3,100만 토큰이었습니다. (출처: [Claude의 작업 과정](https://www.anthropic.com/research/riemann-zeta#claudes-methodology))

![하위 에이전트 60개 중 핵심 아이디어를 낸 두 개와 아이디어 지원 13개, 새 아이디어를 찾지 못한 30개, 검토 13개, 초고 지원 두 개](/img/reviews/2026/anthropic-research-zeta/roles.png)

각주에 있는 역할별 개수를 한 칸에 하나씩 표시했습니다. (출처: [원문 각주 1](https://www.anthropic.com/research/riemann-zeta#footnote-1))
{: .caption}

연구팀에 따르면 하위 에이전트들은 반례를 찾고 논증을 처음부터 다시 구성해 봤습니다. 앤스로픽 소속 수학자 두 명도 독립적으로 논증을 다시 도출하고 기존 연구와의 관계를 확인했습니다. 별도로 Lean 4로 형식화한 증명은 검증 도구인 comparator의 검사를 통과했다고 합니다. 이때 검토한 명제가 바로 앞에서 살펴본 **영점 비율의 하한**입니다. (출처: [논문 첫 쪽의 기여 기록](https://assets.claude.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf#page=1) · [형식화와 검토 과정](https://www.anthropic.com/research/riemann-zeta#claudes-methodology) · [공개된 Lean 프로젝트](https://github.com/anthropics/formal-math/tree/main/zeta23))
