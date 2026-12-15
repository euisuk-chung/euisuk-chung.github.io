---
type: "Blog Post"
title: "[Anthropic][Engineering] (24.12.19) 워크플로와 AI 에이전트, 다음 작업은 누가 정할까?"
description: "고객 문의를 분류하고 코드 오류를 고치는 사례로 워크플로와 AI 에이전트를 구분하고 도구 설계와 종료 조건을 살펴본다."
date: "2024-12-19"
tags:
  - "Anthropic"
  - "AI Agent"
resource: "https://www.anthropic.com/research/building-effective-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T02:19:40+09:00"
sources:
  - id: "article-cd775d6b-9d3e-4443-8187-d9d85fbf6e1a"
    resource: "https://www.anthropic.com/research/building-effective-agents"
    title: "Building effective agents"
    last_modified: "2026-10-09T06:34:08Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-workflows/cover.jpg"
---

“예약을 취소하면 언제 환불되나요?”와 “예약을 취소했는데 달력에는 자리가 안 비어요”가 같은 고객센터로 들어왔다. 첫 질문은 환불 규정에서 답을 찾을 수 있다. 두 번째는 예약이 실제로 취소됐는지, 빈자리를 계산하는 코드에 문제가 있는지, 화면에 이전 결과가 남아 있는지 확인해야 한다. 어디부터 확인할지는 첫 조회에서 무엇이 나오느냐에 달렸다.

Anthropic의 Erik S.와 Barry Zhang은 2024년 글에서 **다음 작업을 누가 정하는가**를 기준으로 워크플로와 에이전트를 구분했다. 개발자가 코드에 실행 경로를 미리 정해 두면 워크플로다. 모델이 진행 상황을 보고 다음에 쓸 도구와 작업 순서를 정하면 에이전트다. 아래 예약 사례는 이 구분을 설명하기 위해 만든 예시다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/building-effective-agents) · [워크플로와 에이전트의 정의](https://www.anthropic.com/research/building-effective-agents#what-are-agents))

## 환불 규정을 찾는 데 몇 번 호출해야 할까?

환불 시점을 묻는 고객에게 답하려면 최신 규정과 결제 수단을 알면 된다고 하자. 관련 문단과 답변 예시를 모델에 함께 건네고 한 번에 답을 쓰게 해 볼 수 있다. 결제 수단이 빠졌다면 날짜를 지어내는 대신 무엇으로 결제했는지 되묻게 한다. 먼저 이 방식이 어디서 실패하는지 확인해야 호출을 더 늘릴 이유도 찾을 수 있다. (출처: [에이전트를 사용할 시점](https://www.anthropic.com/research/building-effective-agents#when-and-when-not-to-use-agents) · [검색과 도구를 결합한 언어 모델](https://www.anthropic.com/research/building-effective-agents#building-block-the-augmented-llm))

가령 고객이 “지난주에 취소했어요”라고만 해도 모델이 환불 완료일을 단정하는 오류가 반복된다고 하자. 첫 호출에서 결제 수단과 취소일을 뽑고, 두 값이 모두 있을 때만 다음 호출로 넘어가도록 코드를 짠다. 이렇게 앞선 호출의 결과를 다음 호출에 넘기는 방식이 **prompt chaining**이다. 중간에 통과 조건을 두면 어떤 값이 빠져서 답변을 보류했는지도 확인할 수 있다. (출처: [원문의 prompt chaining과 중간 검사](https://www.anthropic.com/research/building-effective-agents#workflow-prompt-chaining))

![문의에서 결제 수단과 취소일을 추출한 후 두 값이 모두 있으면 답변을 만들고 없으면 빠진 값을 묻는 절차]({{site.baseurl}}/img/reviews/2024/anthropic-research-workflows/gate.png)

환불일을 문의하는 가상 사례에 중간 검사를 넣었다. 입력값의 유효성은 별도로 검증해야 한다. (출처: [원문의 prompt chaining 도식을 바탕으로 재구성](https://www.anthropic.com/research/building-effective-agents#workflow-prompt-chaining))
{: .caption}

## 모델이 경로를 골라도 워크플로일 수 있다

고객센터에 환불과 기술 지원을 담당하는 절차가 이미 있다면, 모델은 문의를 읽고 어느 쪽으로 보낼지 고르면 된다. 이때 모델이 선택할 수 있는 경로는 개발자가 정해 두었다. 원문에서는 이런 방식을 **routing**이라고 부른다. (출처: [문의 유형별 라우팅](https://www.anthropic.com/research/building-effective-agents#workflow-routing))

나머지 세 패턴은 여러 호출이 서로 어떤 관계인지 보면 구분하기 쉽다. 예를 들어 개발팀이 예약 오류를 조사하고 결과를 고객에게 설명하는 상황을 생각해 보자.

| 패턴 | 각 호출이 하는 일 | 예약 서비스에 적용한 예 |
| --- | --- | --- |
| Parallelization | 미리 정한 작업을 동시에 처리해 결과를 모은다 | 답변이 규정에 맞는지, 고객이 이해하기 쉬운지 각각 검사한다 |
| Orchestrator-workers | 중앙 모델이 입력을 보고 하위 작업을 나눠 맡긴 뒤 결과를 합친다 | 오류 보고서를 읽고 조사할 모듈을 정해 모듈별로 분석을 맡긴다 |
| Evaluator-optimizer | 평가 결과를 다음 수정에 반영한다 | 고객에게 보낼 설명에서 빠진 조치를 지적하고 다시 쓰게 한다 |

병렬 처리와 orchestrator-workers는 그림으로 보면 여러 갈래로 나뉘었다가 다시 모인다. 차이는 작업 목록을 정하는 시점에 있다. 매번 같은 두 기준으로 답변을 평가한다면 미리 정해 둘 수 있다. 반면 어떤 파일을 열어 봐야 할지는 오류 보고서를 읽고 나서야 정할 수 있다. 원문은 후자도 작업을 나누고 결과를 합치는 큰 절차가 정해져 있어 워크플로로 분류한다. (출처: [병렬 처리](https://www.anthropic.com/research/building-effective-agents#workflow-parallelization) · [작업 분배와 종합](https://www.anthropic.com/research/building-effective-agents#workflow-orchestrator-workers))

평가와 수정을 반복할 때는 무엇이 나아졌는지 확인할 기준이 필요하다. “설명을 더 잘 써 달라”는 피드백보다 “고객이 다시 확인할 시점이 빠졌다”는 지적이 다음 수정에 유용하다. 같은 문의 모음에서 누락이 실제로 줄어드는지 확인한 뒤 추가 호출에 드는 비용과 시간을 비교할 수 있다. (출처: [평가와 개선을 반복할 조건](https://www.anthropic.com/research/building-effective-agents#workflow-evaluator-optimizer))

## 달력에 빈자리가 안 보인다면

이제 개발팀이 두 번째 문의를 재현할 수 있는 테스트 환경을 준비했다고 하자. 모델이 취소된 예약을 조회하고 나서 잔여 좌석 수를 확인한다. 서버가 빈자리를 정확히 반환한다면 화면이 언제 갱신되는지 살펴볼 차례다. 서버의 응답부터 틀리면 좌석 계산 코드를 먼저 볼 수 있다.

이 두 갈래를 코드에 미리 적어 놓고 검사 결과에 따라 분기하면 여전히 워크플로다. 모델이 조회 결과를 보고 어떤 파일을 열고 무슨 테스트를 실행할지 직접 정한다면 에이전트에 가깝다. (출처: [에이전트와 환경 간 상호작용](https://www.anthropic.com/research/building-effective-agents#agents))

![코딩 에이전트가 테스트 결과를 확인해 다음 작업을 고르고 수정 후 다시 검사하거나 사람에게 확인을 요청하는 과정]({{site.baseurl}}/img/reviews/2024/anthropic-research-workflows/loop.png)

도구가 돌려준 결과에 따라 다음 작업이 달라진다. 예약 화면 오류를 예로 들었다. (출처: [원문의 에이전트 실행 구조](https://www.anthropic.com/research/building-effective-agents#agents))
{: .caption}

여기서 중요한 건 모델이 “이제 고쳤다”고 말한 뒤의 일이다. 개발자는 취소 전후의 빈자리 수를 비교하는 테스트를 다시 실행해 결과를 받을 수 있게 해 둔다. 어느 검사를 더 할지는 모델이 정하더라도, 반복 횟수가 한도에 이르거나 제품 규칙이 모호하면 멈추고 사람에게 확인하도록 설계할 수 있다. (출처: [도구 실행 결과와 종료 조건](https://www.anthropic.com/research/building-effective-agents#agents) · [코딩 에이전트의 검증 방법](https://www.anthropic.com/research/building-effective-agents#b-coding-agents))

## 프롬프트를 고치기 전에 도구의 입력을 보자

Anthropic은 SWE-bench용 에이전트를 개발하면서 작업 디렉터리가 바뀐 뒤 모델이 상대 경로를 잘못 쓰는 문제를 겪었다. 예를 들어 프로젝트 루트에서 `src/calendar.py`를 열 수 있어도, 현재 위치가 이미 `src`라면 같은 문자열은 `src/src/calendar.py`를 가리킨다. 이 파일명은 원리를 보여 주려고 붙인 예다. 연구진은 도구가 항상 절대 경로를 요구하도록 바꿔 경로 혼동을 해결했다고 설명한다. (출처: [부록 2의 파일 경로 사례](https://www.anthropic.com/research/building-effective-agents#appendix-2-prompt-engineering-your-tools))

처음 두 문의에 같은 구조를 쓸 이유는 없다. 환불 안내에서는 빠진 정보가 있을 때 답변을 보류하는지 확인하면 된다. 달력 오류를 고치는 작업에서는 테스트 결과를 보고 다음 조사 대상을 바꿀 수 있어야 한다. 둘 다 한 단계씩 추가해 보되, 실제 문의에서 오류가 얼마나 줄었고 응답 시간과 비용은 얼마나 늘었는지 함께 기록해야 어느 쪽이 나은지 판단할 수 있다. (출처: [여러 패턴을 조합하고 성능을 측정하는 원칙](https://www.anthropic.com/research/building-effective-agents#combining-and-customizing-these-patterns))
