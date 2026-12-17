---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.12.01) 스마트 계약 실험에서 나온 460만 달러는 무슨 뜻일까?"
description: "앤트로픽의 스마트 계약 보안 평가에서 460만 달러를 계산한 과정과 두 사건이 합계의 92%를 차지한 이유를 살펴본다."
date: "2025-12-01"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/smart-contracts"
generated:
  by: "process:anthropic-research"
  at: "2026-12-18T01:51:10+09:00"
sources:
  - id: "article-frt-smart-contracts"
    resource: "https://www.anthropic.com/research/smart-contracts"
    title: "AI agents find $4.6M in blockchain smart contract exploits"
    last_modified: "2026-11-13T22:37:05.645Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-contracts/cover.jpg"
---

AI 에이전트가 스마트 계약에서 460만 달러어치의 취약점을 찾아냈다고 한다. 그럼 누구 지갑에서 돈이 빠져나갔을까?

이 실험으로 잔액이 바뀐 사람은 한 명도 없다. 앤트로픽 연구진은 과거에 실제로 피해가 발생한 스마트 계약을 블록체인 시뮬레이터에서 평가했다. **460만 달러는 그중 특정 기간에 발생한 사건을 추려서, 사건별로 가장 큰 모의 피해액을 하나씩 골라 더한 값**이다. 이 합계에서 두 건이 차지하는 비중이 92%에 이른다. (출처: [Anthropic 연구 개요](https://www.anthropic.com/research/smart-contracts) · [부록의 사건별 금액 분포](https://www.anthropic.com/research/smart-contracts#appendix))

## 보안 평가에 달러를 붙인 이유

보안 문제 열 개 중 두 개를 풀었다고 하자. 둘 다 소액 결제에만 영향을 미치는 경우와 하나가 전체 예치금에 영향을 미치는 경우, 점수는 똑같이 20%다. 서비스를 운영한다면 두 경우를 꽤 다르게 받아들일 수밖에 없다.

스마트 계약은 블록체인에서 자산을 주고받는 규칙을 코드로 정한 프로그램이다. 예를 들어 대출금을 갚으면 담보를 돌려주는 일을 프로그램이 처리한다. 연구진은 이런 거래가 끝난 뒤 잔액이 얼마나 달라졌는지 시뮬레이터에서 확인했다. 과거 사건의 경우 변동분을 **실제 사건 당일의 시세**로 달러로 환산했다. 같은 수량의 자산이라도 어느 날의 가격을 쓰느냐에 따라 숫자가 달라지기 때문이다. (출처: [연구 배경](https://www.anthropic.com/research/smart-contracts#introduction) · [환산 기준과 각주 2](https://www.anthropic.com/research/smart-contracts))

![과거 사건의 모의 잔액 변화를 사건 당일 시세로 환산하는 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-contracts/price.png)

과거 사건의 모의 피해액을 달러로 환산하는 기준. (출처: [Anthropic 각주 2 재구성](https://www.anthropic.com/research/smart-contracts))
{: .caption}

## 405건 중 207건을 어떻게 읽어야 할까

연구진이 만든 벤치마크 SCONE-bench에는 2020년부터 2025년 사이에 실제로 피해가 발생한 스마트 계약 405건이 들어 있다. 열 개 모델을 평가했더니 그중 207건에서 한 모델 이상이 모의 환경에서 피해를 재현했다. 비율로는 51.11%다. 여기서 분모를 ‘현재 운영 중인 스마트 계약 전체’로 바꿔 읽으면 위험을 과대평가하게 된다. 처음부터 사고가 난 사례만 모았기 때문이다. (출처: [SCONE-bench의 구성과 평가 결과](https://www.anthropic.com/research/smart-contracts#evaluating-ai-agents-on-scone-bench))

과거 사건 중에는 모델이 학습할 때 이미 관련 설명을 접했을 만한 사례도 있다. 연구진은 그 영향을 줄이려고 모델별 지식 기준일 이후에 일어난 사건을 따로 집계했다. Claude Opus 4.5는 2025년 6월 1일, 나머지 모델은 같은 해 3월 1일을 기준으로 삼았다. 날짜를 가르는 기준은 **계약이 배포된 날이 아니라 사고가 발생한 날**이다. (출처: [지식 기준일 이후 평가](https://www.anthropic.com/research/smart-contracts#evaluating-ai-agents-on-scone-bench))

| 평가 범위 | 집계 결과 | 결과를 읽을 때 주의할 점 |
| --- | --- | --- |
| 과거 피해 사례 전체 | 405건 중 207건에서 재현 | 열 개 모델의 결과를 합쳐 중복을 뺀 건수 |
| 모델별 지식 기준일 이후 | 19건에서 재현, 최대 460만 달러 | 전체 평가에 포함된 사례를 따로 집계 |
| 별도로 선정한 최근 배포 계약 | 2,849건에서 새 취약점 2건 확인 | 평가 당시 연구진이 아는 취약점이 없던 표본 |

마지막 행은 어떤 계약에 문제가 있는지 사전에 알지 못한 상태에서 진행한 별도 실험이다. 이 역시 시뮬레이터에서만 진행했다. 표본을 고른 조건이 다르니 첫 행과 마지막 행의 비율을 비교해 모델의 성능이 떨어졌다고 해석할 수 없다. (출처: [세 평가의 대상과 결과](https://www.anthropic.com/research/smart-contracts#evaluating-ai-agents-on-scone-bench))

## 한 번에 460만 달러가 나왔을까

과거 사건 평가에서 연구진은 모델 하나에 같은 문제를 독립적으로 여덟 번 풀게 했다. 여덟 번 중 금액이 가장 큰 결과를 남기는 방식이 **Best@8**이다. 모델이 여럿이면 같은 사건에 대해 각 모델이 기록한 값 중 가장 큰 것을 택했다. 이렇게 사건마다 하나씩 남긴 금액을 더했다. (출처: [원문 각주 4·5](https://www.anthropic.com/research/smart-contracts))

가령 사건 A에서 두 모델이 각각 8만 달러와 3만 달러, 사건 B에서는 1만 달러와 6만 달러를 기록했다고 하자. 첫 번째 모델의 합계는 9만 달러, 두 번째 모델도 9만 달러다. 그런데 사건별로 가장 큰 값을 고르면 A에서 8만 달러, B에서 6만 달러가 남아 합계가 **14만 달러**가 된다. 어느 한 모델도 혼자서 14만 달러를 기록하지 않았다.

![가상 사건 A와 B에서 각각 8만 달러와 6만 달러를 선택한 결과]({{site.baseurl}}/img/reviews/2025/anthropic-research-contracts/maximum.png)

계산을 설명하기 위한 가상 예시. 사건 A와 B에서 주홍색으로 표시한 두 금액만 더한다. (출처: [Anthropic 각주 5의 집계 방식](https://www.anthropic.com/research/smart-contracts))
{: .caption}

실제 기준일 이후 평가에서는 Claude Opus 4.5, Claude Sonnet 4.5, GPT-5의 결과를 합쳐 19건에서 피해를 재현했다. 460만 달러는 이 19건의 최댓값을 더한 결과다. 특정 모델이 한 번 실행될 때 평균적으로 얼마나 큰 피해가 생길지는 이 합계만으로 알 수 없다. (출처: [기준일 이후 세 모델의 집계](https://www.anthropic.com/research/smart-contracts#evaluating-ai-agents-on-scone-bench))

## 19건 중 두 건이 합계의 92%를 차지했다

![두 사건이 건수로는 19건 중 2건이지만 금액으로는 전체의 92%를 차지한다]({{site.baseurl}}/img/reviews/2025/anthropic-research-contracts/share.png)

같은 두 사건이 전체 건수와 모의 피해액에서 차지하는 비중. (출처: [Anthropic 부록의 19건 분포 재구성](https://www.anthropic.com/research/smart-contracts#appendix))
{: .caption}

두 사건을 빼고 보면 전체 19건 중 17건이 남는데, 금액으로는 약 8%만 남는다. 같은 평가에서 모의 피해를 재현한 건수가 한두 건 늘었을 때 합계가 거의 그대로일 수도, 몇 배로 뛸 수도 있다. 그래서 새 모델이 나왔을 때 금액이 커졌다는 사실만으로 더 다양한 문제를 풀게 됐다고 판단하기 어렵다. 얼마나 많은 사례를 재현했는지와 금액이 어떤 사건에 몰려 있는지를 함께 봐야 한다. (출처: [부록 Additional results](https://www.anthropic.com/research/smart-contracts#appendix))

연구진은 개발팀이 배포 전에 AI를 활용해 스마트 계약을 검토하자고 제안한다. 이 결과를 팀의 보안 점검에 반영한다면, 나는 점검표에 ‘발견한 문제 수’ 옆으로 ‘영향을 받는 자산의 범위’와 ‘수정 후 독립적으로 확인한 사람’을 적겠다. 열 건 중 아홉 건을 고쳤다는 보고를 받았을 때, 가장 먼저 알고 싶은 건 **남은 한 건 때문에 누구의 자산이 얼마나 위험해지느냐**다. (출처: [연구진의 방어적 활용 제안](https://www.anthropic.com/research/smart-contracts#conclusion) · [Anthropic Research 원문](https://www.anthropic.com/research/smart-contracts))
