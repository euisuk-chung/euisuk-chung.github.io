---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.06.13) 클로드는 조사를 어떻게 나눠 맡길까?"
description: "Claude Research가 질문을 여러 에이전트에 나눠 맡기는 과정을 살펴보고, 조사를 병렬로 진행할 때 드는 토큰과 결과 검증 비용을 짚어 본다."
date: "2025-06-13"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/multi-agent-research-system"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T17:35:47+09:00"
sources:
  - id: "article-4d839e4f-bbc6-46f3-acff-dbfb9feb47aa"
    resource: "https://www.anthropic.com/research/multi-agent-research-system"
    title: "How we built our multi-agent research system"
    last_modified: "2026-10-09T06:14:11Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-multiagent/cover.jpg"
---

“반도체 공급 부족을 조사해 줘.”

에이전트 세 개에 이 일을 맡겼다. 하나는 2021년 자동차용 반도체 부족 사태를 파고들었다. 나머지 둘은 2025년 공급망을 조사했다. 둘이 같은 일을 하는 동안 정작 어떤 시기의 어떤 반도체를 조사해야 하는지는 정해지지 않았다. Anthropic이 Claude의 Research 기능을 만들면서 겪은 일이다. (출처: [Anthropic이 소개한 업무 분담 실패 사례](https://www.anthropic.com/research/multi-agent-research-system#prompt-engineering-and-evaluations-for-research-agents))

질문을 바꿔 보자. S&P 500 정보기술 업종에 속한 기업들의 이사회 명단을 모두 구해야 한다. 이번에는 회사별로 조사를 나눌 수 있다. A사가 이사를 몇 명 두고 있는지 알아내야 B사의 이사 명단을 찾을 수 있는 건 아니기 때문이다. Anthropic의 내부 평가에서 단일 에이전트는 순서대로 검색하다 이 문제를 풀지 못했고, 여러 에이전트가 일을 나눴을 때는 정답을 찾았다. (출처: [내부 평가의 이사회 명단 과제](https://www.anthropic.com/research/multi-agent-research-system#benefits-of-a-multi-agent-system))

두 사례에서 눈에 띄는 차이는 **서로 기다리지 않고 끝낼 수 있는 일이 몇 개나 보이는가**다.

## 조사할 회사와 돌려받을 표를 먼저 정한다

이사회 과제를 직접 나눠 본다면, 일단 어느 날짜의 이사회를 기준으로 할지부터 정하겠다. 같은 기업의 자료를 찾아도 주주총회 전후로 이사진이 바뀔 수 있다. 한쪽은 이사 후보 명단을, 다른 쪽은 현직 이사 명단을 가져와도 합치는 시점에 문제가 생긴다.

예를 들어 담당자에게 아래처럼 일을 맡길 수 있다. 설명을 위해 만든 예시다.

| 정할 항목 | 한 에이전트에게 보낼 내용 |
| --- | --- |
| 목표 | 기준일에 재임 중인 이사의 이름을 확인한다. |
| 범위 | 넘겨받은 회사 목록만 확인한다. 선임 전 후보는 제외한다. |
| 자료 | 회사의 이사회 소개와 기준일을 확인할 수 있는 공시를 우선한다. |
| 결과 형식 | 회사, 이사 이름, 기준일, 근거 URL을 한 행에 적는다. 확인이 어려운 회사는 따로 표시한다. |

이렇게 받으면 명단을 합치기 전에 대상 회사 목록과 결과표부터 대조할 수 있다. 빠진 회사가 어디인지, 빠진 이유가 자료 부족인지 조사 누락인지 구별할 단서가 생긴다. 실제로 Anthropic은 일을 맡길 때 목표와 출력 형식, 사용할 도구와 출처, 담당 범위를 구체적으로 정하도록 했다. (출처: [리드 에이전트의 업무 분담 지침](https://www.anthropic.com/research/multi-agent-research-system#prompt-engineering-and-evaluations-for-research-agents))

## 리드 에이전트가 다시 검색을 맡기는 시점

Claude Research의 리드 에이전트는 먼저 조사 계획을 세우고 메모리에 저장한다. 서브에이전트는 각자의 컨텍스트에서 검색하고, 결과를 읽고, 다음에 찾을 내용을 정한다. 긴 문서를 전부 리드 에이전트에게 전달하는 대신 맡은 질문에 필요한 내용을 추려서 돌려준다. (출처: [Research 아키텍처](https://www.anthropic.com/research/multi-agent-research-system#architecture-overview-for-research) · [서브에이전트가 정보를 압축하는 방식](https://www.anthropic.com/research/multi-agent-research-system#benefits-of-a-multi-agent-system))

![리드 에이전트가 조사 계획을 세우고 병렬 검색 결과를 검토한 뒤 추가 조사 또는 인용 단계로 넘어가는 흐름]({{site.baseurl}}/img/reviews/2025/anthropic-research-multiagent/workflow.png)

자료가 부족하면 조사를 이어 간다. 충분하면 보고서와 자료를 인용 담당 에이전트에 넘긴다. (출처: [Anthropic의 Research 처리 순서도를 재구성](https://www.anthropic.com/research/multi-agent-research-system#architecture-overview-for-research))
{: .caption}

이사회 예시에서 한 회사만 기준일이 맞지 않는다고 해 보자. 다른 회사 명단까지 처음부터 다시 찾을 이유는 없다. 해당 회사의 당시 공시를 찾는 일만 따로 맡기면 된다. 리드 에이전트는 이런 식으로 추가 조사가 필요한지 판단한다. 조사를 마치면 CitationAgent가 보고서와 자료를 대조해 각 주장에 인용을 붙일 위치를 찾는다. (출처: [추가 조사와 인용 처리 단계](https://www.anthropic.com/research/multi-agent-research-system#architecture-overview-for-research))

## 성능 90.2%와 토큰 15배는 비교 대상이 다르다

Anthropic은 내부 리서치 평가에서 Claude Opus 4가 조사를 지휘하고 Claude Sonnet 4가 분담한 구성이 Claude Opus 4 단독보다 90.2% 높은 성과를 냈다고 보고했다. 90.2%는 두 구성의 성능을 비교한 수치다. 문제 100개 중 몇 개를 맞혔는지는 이 숫자만으로 알 수 없다. (출처: [내부 리서치 평가 결과](https://www.anthropic.com/research/multi-agent-research-system#benefits-of-a-multi-agent-system))

![일반 채팅을 1로 두었을 때 에이전트의 토큰 사용량은 약 4배, 멀티 에이전트는 약 15배다]({{site.baseurl}}/img/reviews/2025/anthropic-research-multiagent/tokens.png)

토큰 사용량은 두 경우 모두 일반 채팅과 비교했다. (출처: [Anthropic의 토큰 사용량 관측치를 바탕으로 작성](https://www.anthropic.com/research/multi-agent-research-system#benefits-of-a-multi-agent-system))
{: .caption}

15배의 기준은 **일반 채팅**이다. 단일 에이전트로 하던 이사회 조사를 여러 에이전트에 맡기자 비용이 15배가 됐다고 해석하면 두 가지가 달라진다. 비교 대상이 채팅에서 단일 에이전트로 바뀌고, 측정한 값도 토큰 수에서 청구 금액으로 바뀐다. (출처: [토큰 사용량과 작업 선택 기준](https://www.anthropic.com/research/multi-agent-research-system#benefits-of-a-multi-agent-system))

검색에 걸린 시간도 따로 살펴봐야 한다. 리드 에이전트가 여러 서브에이전트를 동시에 실행하고, 서브에이전트도 여러 도구를 동시에 호출하도록 바꿨다. 복잡한 질문에서 조사 시간이 최대 90% 줄었다. 여러 곳에서 한꺼번에 자료를 읽으면 기다리는 시간은 짧아져도 읽은 자료의 총량은 늘 수 있다. (출처: [두 단계의 병렬 처리와 시간 측정](https://www.anthropic.com/research/multi-agent-research-system#prompt-engineering-and-evaluations-for-research-agents))

## 명단을 다 채우면 조사가 끝날까?

이사 이름이 맞더라도 출처 링크를 열었을 때 해당 이름을 확인할 수 없다면 곤란하다. 반대로 출처가 정확해도 대상 회사가 통째로 빠질 수 있다. Anthropic은 사실과 인용의 정확성, 답변의 완전성, 출처의 질, 도구 사용 효율을 나눠 평가했다. 초기에는 실제 사용 패턴을 반영한 질문 약 20개로 시작했다. 사람이 답변을 살펴보다가 검색 순위가 높은 글을 신뢰도 높은 원자료보다 자주 고르는 문제도 발견했다. (출처: [자동 평가 항목과 사람이 찾은 사례](https://www.anthropic.com/research/multi-agent-research-system#effective-evaluation-of-agents))

한편 2025년 6월에 소개된 구현에서는 같은 묶음으로 출발한 서브에이전트가 모두 끝나야 리드 에이전트가 다음 단계로 넘어갔다. 한 곳에서 공시를 찾는 데 오래 걸리면 나머지가 일찍 끝나도 기다려야 한다. Anthropic은 비동기 방식으로 바꾸면 결과를 합치고 상태를 맞추는 일이 더 어려워진다고 설명한다. (출처: [동기 실행의 병목과 비동기 실행의 과제](https://www.anthropic.com/research/multi-agent-research-system#production-reliability-and-engineering-challenges))

그래서 처음의 반도체 질문이라면 먼저 어느 시기, 어느 산업 얘기인지 되묻고 싶다. 이사회 명단이라면 조사 기준일과 회사 목록, 결과표에 들어갈 항목을 먼저 적겠다. 그다음에야 동시에 시작해도 되는 일이 몇 개인지 보인다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/multi-agent-research-system))
