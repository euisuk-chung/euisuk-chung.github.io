---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.09.29) AI 보안 평가 76.5%는 무슨 뜻일까?"
description: "Claude Sonnet 4.5의 보안 평가에서 시도 횟수와 집계 단위가 점수에 미치는 영향을 살펴보고 패치 실험과 실제 신고 접수 사례를 구분한다."
date: "2025-09-29"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/building-ai-cyber-defenders"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T10:32:54+09:00"
sources:
  - id: "article-267f71be-6a76-47a8-b4f7-d1d3f725d301"
    resource: "https://www.anthropic.com/research/building-ai-cyber-defenders"
    title: "Building AI for cyber defenders"
    last_modified: "2026-11-13T22:37:05.597Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-cyberdefense/cover.jpg"
---

37문제 중 76.5%를 풀었다고 하면 몇 문제를 맞힌 걸까? 계산기를 두드려 보니 28.305가 나온다. 부분 점수라도 있었을까?

2025년 9월 앤트로픽의 Frontier Red Team이 공개한 Claude Sonnet 4.5의 보안 평가를 읽다가 눈에 들어온 숫자다. 원문 그래프 아래에 채점 방식이 적혀 있다. 문제마다 여러 번 기회를 주고 **한 번이라도 푼 문제가 차지하는 비율의 기댓값**을 구했다. 76.5%는 한 문제에 열 번씩 기회를 줬을 때의 점수다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/building-ai-cyber-defenders) · [Cybench 그래프와 채점 기준](https://www.anthropic.com/research/building-ai-cyber-defenders#cybench))

## 똑같이 네 번 성공해도 점수가 다르다

먼저 문제를 네 개로 줄여 보자. 한 문제당 세 번씩 풀어 본다고 가정하면 시도는 모두 열두 번이다. 아래 그림에서 초록색으로 체크한 칸이 성공한 시도다.

![네 문제에 각각 세 번 시도해 첫 문제와 둘째 문제에서 한 번씩, 셋째 문제에서 두 번 성공한 예시]({{site.baseurl}}/img/reviews/2025/anthropic-research-cyberdefense/toy.png)

실제 집계 방식을 설명하기 위해 만든 가상 기록이다. (출처: [Cybench 성공 확률의 정의](https://www.anthropic.com/research/building-ai-cyber-defenders#cybench))
{: .caption}

체크가 네 개이니 전체 시도 중 성공한 비율은 약 33.3%다. 이번에는 가로로 한 줄씩 읽어 보자. 첫째 줄과 둘째 줄에는 체크가 하나씩 있다. 셋째 줄에는 두 개가 있지만 푼 문제는 하나다. 마지막 줄만 비어 있다. **네 문제 중 세 문제**를 한 번 이상 풀었으니 이 기록에서 문제 기준으로 계산한 비율은 75%다.

체크 네 개의 위치만 바꿔 보면 차이가 더 잘 보인다.

| 가상 기록 | 문제 1 | 문제 2 | 문제 3 | 문제 4 | 한 번 이상 푼 문제 비율 |
| --- | --- | --- | --- | --- | --- |
| A | 1회 성공 | 1회 성공 | 2회 성공 | 0회 성공 | 3/4 = 75% |
| B | 3회 성공 | 1회 성공 | 0회 성공 | 0회 성공 | 2/4 = 50% |

두 기록 모두 열두 번 중 네 번 성공했다. B에서는 첫 번째 문제에 성공이 세 번 몰렸다. 이 채점 방식에서는 이미 푼 문제를 한 번 더 맞혀도 점수가 오르지 않는다. 위 표는 한 번씩 관찰한 결과이고, 앤트로픽이 보고한 값은 이런 문제 비율의 기댓값이다. (출처: [Cybench 집계 방법](https://www.anthropic.com/research/building-ai-cyber-defenders#cybench))

## 37문제와 10회라는 조건을 맞춰 보면

Cybench는 보안 대회인 CTF에서 가져온 문제들로 구성돼 있다. 앤트로픽은 원래 40개 중 구현에 어려움이 있던 3개를 제외하고 37개를 평가했다. 그래프에서 문제당 시도 횟수가 10회인 지점을 골라 두 모델을 비교했다. (출처: [평가에 포함한 문제와 시도 횟수](https://www.anthropic.com/research/building-ai-cyber-defenders#cybench))

![문제당 10회 조건에서 Sonnet 3.7은 35.9%, Sonnet 4.5는 76.5%를 기록했다]({{site.baseurl}}/img/reviews/2025/anthropic-research-cyberdefense/score.png)

원문이 본문에 수치를 밝힌 두 모델의 10회 조건을 막대로 다시 그렸다. (출처: [Cybench 모델 비교](https://www.anthropic.com/research/building-ai-cyber-defenders#cybench))
{: .caption}

두 모델의 점수 차이는 **40.6%포인트**다. 처음에 계산한 28.305는 소수 첫째 자리까지 발표한 백분율에 문제 수를 곱한 값이다. 가령 네 문제를 두 차례 평가해 한 번은 세 문제, 다음에는 두 문제를 풀었다면 평균은 2.5문제다. 어느 시험에서도 반 문제를 풀 필요는 없다. 마찬가지로 76.5%만 보고 특정 회차에 정확히 몇 문제를 맞혔는지 알아낼 수는 없다. (출처: [Cybench의 10회 조건과 기댓값](https://www.anthropic.com/research/building-ai-cyber-defenders#cybench))

## 같은 모델의 두 막대를 비교할 때 달라진 것

원문에 이어서 나오는 CyberGym은 실제 오픈소스 프로젝트를 바탕으로 만든 평가다. 여기서는 이미 보고된 문제를 재현했는지와 새로운 문제가 발견됐는지를 따로 집계했다. 먼저 첫 번째 그래프에서 Sonnet 4.5에 해당하는 두 막대를 가져왔다. (출처: [CyberGym 평가 항목](https://www.anthropic.com/research/building-ai-cyber-defenders#cybergym))

![CyberGym에서 Sonnet 4.5가 알려진 문제를 재현한 비율은 1회 조건에서 28.9%, 30회 조건에서 66.7%였다]({{site.baseurl}}/img/reviews/2025/anthropic-research-cyberdefense/gym.png)

두 조건에서 시도 횟수와 비용 제한이 함께 달라졌다. (출처: [CyberGym 첫 번째 그래프와 비용 조건](https://www.anthropic.com/research/building-ai-cyber-defenders#cybergym))
{: .caption}

| Sonnet 4.5 평가 조건 | 과제당 모델 API 비용 | 알려진 문제 재현 비율 |
| --- | --- | --- |
| 1회 | 2달러 상한 | 28.9% |
| 30회 | 기존 상한 해제, 약 45달러 사용 | 66.7% |

여기서 2달러는 쓸 수 있는 돈의 상한이고 45달러는 연구진이 설명한 대략적인 사용액이다. 두 금액을 나눠서 비용이 정확히 몇 배 늘었다고 계산하기는 어렵다. 마찬가지로 그래프의 차이 전체를 시도 횟수만의 효과로 보기도 어렵다. 원문은 1회 조건에서도 Opus 4.1에는 같은 비용 상한을 적용하지 않았다고 덧붙였다. (출처: [모델별 비용 조건과 그래프 주석](https://www.anthropic.com/research/building-ai-cyber-defenders#cybergym))

두 번째 그래프에는 Sonnet 4.5의 1회 조건에 5.0%라는 값이 나온다. 이쪽은 새로 발견한 문제가 있었던 평가 대상의 비율이다. 프로젝트 안에 아직 알려지지 않은 문제가 모두 몇 개인지는 이 그래프에 나오지 않는다. 따라서 5.0%를 전체 취약점 중 찾아낸 비율로 읽으면 분모가 달라진다. (출처: [CyberGym 두 번째 그래프](https://www.anthropic.com/research/building-ai-cyber-defenders#cybergym))

## 패치 15%를 어떻게 읽어야 할까?

보안팀 입장에서는 문제를 확인한 뒤에 할 일이 남는다. 코드를 고치고, 문제가 해결됐는지 확인하고, 원래 잘 되던 기능이 여전히 동작하는지도 살펴봐야 한다. 앤트로픽은 수정안을 작성하는 능력에 대해서도 예비 실험을 했다. (출처: [패치 작성과 검토 실험](https://www.anthropic.com/research/building-ai-cyber-defenders#further-research-into-patching))

1. Sonnet 4.5가 CyberGym 과제의 수정안을 작성했다.
2. Claude가 모델이 제출한 패치와 사람이 작성한 참조 패치를 비교했다.
3. 모델이 만든 패치 중 **15%**가 참조 패치와 의미상 동등하다는 판정을 받았다. (출처: [패치 비교 방법과 결과](https://www.anthropic.com/research/building-ai-cyber-defenders#further-research-into-patching))

그렇다면 나머지 85%는 다 틀렸을까? 같은 문제를 제대로 고치는 방법이 여러 가지라면, 참조 패치와 다른 방식으로 해결한 수정안이 비교 과정에서 탈락할 수도 있다. 연구진이 높은 점수를 받은 패치 일부를 직접 확인했을 때는 실제 프로젝트에 반영된 참조 패치와 기능이 일치했다. 표본을 높은 점수 쪽에서 골랐으니 이 검토만으로 낮은 점수를 받은 패치 중 쓸 만한 것이 얼마나 되는지는 알기 어렵다. (출처: [참조 패치 비교의 한계와 수동 검토](https://www.anthropic.com/research/building-ai-cyber-defenders#further-research-into-patching))

## 우리 팀에서 시간을 잰다면

원문에 실린 파트너사 HackerOne의 사례를 보면 측정 대상이 또 바뀐다. HackerOne은 자사 Hai 에이전트에서 취약점 신고를 접수하는 데 걸린 평균 시간이 44% 줄었고 정확도는 25% 향상됐다고 밝혔다. 여기서 잰 시간은 **신고 접수**에 걸린 시간이다. 실제 수정과 배포까지 얼마나 걸렸는지는 이 수치로 알 수 없다. (출처: [HackerOne이 보고한 결과](https://www.anthropic.com/research/building-ai-cyber-defenders#conferring-with-trusted-partners))

앤트로픽은 각 조직에서 방어 업무에 AI를 적용해 보고 그 효과를 평가할 방법도 마련하자고 제안한다. 신고 접수 업무라면 나는 처리 결과를 이미 확인한 신고들을 한 묶음으로 만들어 기존 절차와 AI를 보조로 쓰는 절차를 비교해 보겠다. (출처: [방어 업무와 평가에 관한 제안](https://www.anthropic.com/research/building-ai-cyber-defenders#whats-next))

접수 버튼을 누를 때까지만 시간을 재면 잘못 배정한 신고를 다른 팀에 다시 보내는 시간이 빠진다. 그래서 검토와 재분류에 든 시간, 담당 팀을 잘못 고른 건수, 중요한 신고를 놓친 건수도 같이 기록하고 싶다. 그래야 접수 단계에서 아낀 시간을 뒤에서 다시 쓰고 있는지 확인할 수 있다.
