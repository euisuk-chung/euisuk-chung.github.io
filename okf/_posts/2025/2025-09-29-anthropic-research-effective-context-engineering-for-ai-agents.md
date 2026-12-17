---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.09.29) AI 에이전트에 어떤 정보를 남길까?"
description: "케이크 수령 시간을 문의하는 가상 사례로 AI 에이전트가 도구를 쓸 때 필요한 정보를 고르고 긴 대화에서 고객의 요청을 보존하는 방법을 살펴본다."
date: "2025-09-29"
tags:
  - "Anthropic"
  - "AI Agent"
  - "Claude"
resource: "https://www.anthropic.com/research/effective-context-engineering-for-ai-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T09:35:30+09:00"
sources:
  - id: "article-de6d63b0-1525-4a0c-9f26-14f4e355eb86"
    resource: "https://www.anthropic.com/research/effective-context-engineering-for-ai-agents"
    title: "Effective context engineering for AI agents"
    last_modified: "2026-10-18T21:28:08Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-contexteng/cover.jpg"
---

“오늘 네 시에 케이크 찾기로 했는데, 혹시 여섯 시에도 될까요? 가능한지만 봐 주세요. 예약은 아직 바꾸지 마시고요.”

빵집 상담을 맡은 AI 에이전트가 매장에 확인해 보니 여섯 시에도 수령할 수 있다. 그런데 고객에게 “여섯 시로 변경해 드렸습니다”라고 답했다면 어디부터 확인해야 할까?

우선 실제로 예약이 바뀌었는지 확인해 보자. 조회만 해 놓고 답변을 잘못 썼을 수도 있고, 예약 시간을 바꾸는 도구까지 호출했을 수도 있다. 그다음으로 궁금한 건 **도구를 고르기 직전에 모델이 어떤 정보를 보고 있었느냐**다. 고객이 마지막에 덧붙인 한마디가 그때도 남아 있었을까?

앤트로픽의 Applied AI 팀은 2025년 9월에 공개한 글에서 모델을 호출할 때마다 어떤 정보를 넣고 유지할지 결정하는 일을 컨텍스트 엔지니어링이라고 설명한다. 이 글에서는 원문에 등장하는 빵집 상담 예시를 빌려 케이크 수령 시간을 문의하는 상황을 가정했다. 주문 내역과 도구, 조회 결과는 설명을 위해 만들었다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [빵집 상담 프롬프트 예시](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#the-anatomy-of-effective-context))

## 도구를 한 번 쓰고 나면 입력이 달라진다

짧은 문장을 분류하는 작업이라면 분류 기준과 문장을 어떻게 전달할지부터 고민하게 된다. 빵집 상담에서는 주문을 한 번 조회하고 나면 새로운 정보가 생긴다. 주문 번호로 수령 지점을 알아냈고, 그 지점의 예약 현황을 조회했더니 시간대별로 가능한 수량이 나왔다. 이제 어느 정보를 다음 모델 호출에 넣을지도 정해야 한다. (출처: [프롬프트와 컨텍스트의 관계](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#context-engineering-vs-prompt-engineering))

![한 번의 요청에서는 지침과 질문으로 답을 만들고 에이전트는 도구에서 받은 결과를 다음 입력에 반영한다]({{site.baseurl}}/img/reviews/2025/anthropic-research-contexteng/loop.png)

원문 첫 그림에서 도구를 호출한 뒤 다시 입력을 구성하는 흐름을 옮겼다. (출처: [프롬프트와 컨텍스트 비교 그림](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#context-engineering-vs-prompt-engineering))
{: .caption}

여기서 컨텍스트는 모델이 다음 토큰을 생성할 때 입력으로 받는 정보 전체를 뜻한다. 시스템 지침과 사용자 메시지에 도구 설명, 이전 대화, 조회 결과도 들어갈 수 있다. 고객이 방금 한 말을 데이터베이스에 저장해 뒀어도 이번 호출에 전달하지 않았다면 모델은 그 내용을 볼 수 없다. (출처: [컨텍스트의 정의와 구성 요소](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#context-engineering-vs-prompt-engineering))

그렇다면 대화 내역과 도구 출력을 매번 통째로 넘기면 어떨까? 원문은 입력이 길어지면서 그 안에서 필요한 정보를 정확히 찾아내는 능력이 떨어질 수 있는 현상을 **context rot**이라고 소개한다. 모델마다 저하 폭이 다르고 특정 토큰 수를 넘는 순간 일제히 성능이 떨어지는 것도 아니다. 입력에 고객의 말이 들어갔는지와 에이전트가 그 말에 맞게 행동했는지는 따로 확인해야 한다. (출처: [컨텍스트 길이와 정보 검색 정확도](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#why-context-engineering-is-important-to-building-capable-agents))

## 지침의 어느 부분까지 정해 둘까?

“고객이 원하는 대로 처리하세요”라고 적으면 한 가지가 모호하다. 고객이 수령 시간을 바꿀 수 있는지 알아보려는 건지, 지금 바로 바꿔 달라는 건지 어떻게 구분할까? 반대로 모든 문의에 주문 번호부터 받도록 절차를 고정해 놓으면 영업시간만 물어보는 고객에게도 주문 번호를 요구할 수 있다.

![모든 대화 순서를 고정한 지침과 판단 기준을 제시한 지침, 고객 뜻대로 처리하라는 막연한 지침을 비교했다]({{site.baseurl}}/img/reviews/2025/anthropic-research-contexteng/prompt.png)

원문 두 번째 그림의 세 조건에 수령 시간 문의를 적용했다. (출처: [시스템 프롬프트의 구체성 비교](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#the-anatomy-of-effective-context))
{: .caption}

이 사례라면 “가능 여부를 묻는 고객에게는 가능한 시간을 알려 주고, 기존 예약은 그대로 둔다”부터 적어 보겠다. 그다음 비슷한 표현을 넣어 실제로 어떤 도구를 고르는지 살펴본다. 아래 표는 이때 쓸 수 있는 테스트 예시다. (출처: [실패 사례를 바탕으로 지침과 예시를 다듬는 방법](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#the-anatomy-of-effective-context))

| 고객의 말 | 기대하는 동작 | 확인할 기록 |
| --- | --- | --- |
| 여섯 시도 되나요? | 가능한 시간만 조회한다 | 변경 도구를 호출하지 않았는가 |
| 여섯 시로 바꿔 주세요 | 해당 매장의 변경 절차를 시작한다 | 변경 가능 여부와 처리 결과를 확인했는가 |
| 그럼 여섯 시는요? | 직전 대화를 확인하고 뜻이 불분명하면 되묻는다 | 어떤 대화를 근거로 판단했는가 |

도구 이름을 `예약 관리`와 `주문 처리`로 정해 두면 사람도 둘 중 무엇을 써야 할지 헷갈린다. `수령 가능 시간 조회`와 `수령 시간 변경`으로 나누고 각각 어떤 값을 받아 무엇을 돌려주는지, 실제 예약에 어떤 영향을 주는지 적어 두면 잘못된 선택을 찾기도 쉽다. (출처: [도구의 역할과 입력 설계](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#the-anatomy-of-effective-context))

## 주문 내역을 전부 읽어야 할까?

고객의 주문 번호가 있으면 수령 지점과 날짜를 찾을 수 있다. 지점을 확인한 다음에 그 매장의 여섯 시 예약 현황을 조회하면 된다. 지난달에 같은 고객이 산 빵 목록까지 미리 읽어 둘 필요는 없어 보인다.

이렇게 파일 경로나 저장해 둔 쿼리처럼 원래 자료를 찾아갈 단서를 쥐고 있다가 필요할 때 읽어 오는 방식을 원문에서는 *just-in-time retrieval*이라고 부른다. 물론 조회를 한 번 더 할 때마다 시간이 든다. 어떤 도구로 어디를 찾아야 할지 불분명하면 관계없는 자료만 잔뜩 읽고 돌아올 수도 있다. (출처: [실행 중에 자료를 찾는 방식과 비용](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#context-retrieval-and-agentic-search))

원문이 소개한 당시 Claude Code는 두 방식을 섞었다. 프로젝트 공통 지침인 `CLAUDE.md`는 시작할 때 읽고, 작업에 필요한 파일은 `glob`이나 `grep`으로 찾아갔다. 빵집이라면 문의와 변경을 구분하는 원칙은 처음부터 알려 주고, 시시각각 달라지는 지점별 예약 현황은 문의가 들어올 때 조회할 수 있겠다. (출처: [Claude Code의 혼합 방식](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#context-retrieval-and-agentic-search))

## 긴 작업을 이어 갈 때 남겨 둘 것

### 대화를 압축하더라도 고객의 조건은 남긴다

컨텍스트 한도에 가까워졌을 때 지금까지의 대화를 요약하고 그 요약으로 새 대화를 이어 가는 방법이 `compaction`이다. 이때 “수령 시간 변경 문의”라고만 남겨 두면 지금 무엇을 해도 되는지 알기 어렵다. (출처: [대화 압축과 정보 손실](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#compaction))

![수령 시간 변경 문의라고만 쓴 요약과 가능한지만 조회하고 기존 예약을 유지하라는 조건을 보존한 요약을 비교했다]({{site.baseurl}}/img/reviews/2025/anthropic-research-contexteng/compact.png)

왼쪽 요약에서 빠진 조건을 오른쪽에 되살렸다. (출처: [압축할 때 보존할 정보](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#compaction))
{: .caption}

앤트로픽은 복잡한 작업 기록으로 요약을 시험할 때 중요한 내용을 얼마나 남겼는지부터 확인하고, 그다음 불필요한 내용을 걷어내라고 권한다. 당시 Claude Code 사례에서는 설계 결정, 해결하지 못한 버그, 구현 세부 사항을 남기고 중복된 도구 출력을 줄였다. 작업을 다시 시작할 때는 요약과 함께 최근에 열어 본 파일 5개를 제공했다. (출처: [Claude Code의 요약과 작업 재개](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#compaction))

### 나중에 다시 쓸 내용은 밖에 적어 둔다

매장에 조회 요청을 보냈는데 응답이 늦어지고 있다면 다음과 같은 메모를 남겨 둘 수 있다. 원문에 나온 `NOTES.md` 방식으로 작성한 가상의 작업 기록이다. (출처: [구조화된 메모](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#structured-note-taking))

```text
기존 예약  오늘 오후 네 시
고객 요청  여섯 시 수령 가능 여부만 확인. 예약은 유지
확인 결과  수령 지점 확인 완료. 해당 지점에서 아직 응답을 받지 못함
다음 작업  같은 지점에 다시 조회
```

메모의 마지막 두 줄을 보면 “응답이 없었다”와 “여섯 시에는 자리가 없다”를 구분할 수 있다. 작업을 다시 맡은 에이전트는 고객에게 불가능하다고 답하기 전에 매장에 한 번 더 확인하면 된다.

### 따로 조사할 수 있는 일은 나눠서 맡긴다

여러 지점의 운영 시간과 예약 정책을 비교하는 일이라면 서브 에이전트가 각각 자료를 조사하고, 메인 에이전트는 결과를 모아 비교할 수도 있다. 이렇게 하면 검색 과정에서 읽은 자료가 각자의 컨텍스트에 남는다. 원문은 서브 에이전트가 수만 토큰 이상을 탐색한 뒤 흔히 1,000~2,000토큰 정도로 결과를 요약해 돌려주는 사례를 든다. 작업마다 맞춰야 하는 분량은 아니다. (출처: [서브 에이전트의 조사와 결과 전달](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents#sub-agent-architectures))

처음 질문으로 돌아가 보자. 지점에서 여섯 시에도 수령할 수 있다고 알려 왔다. 고객에게는 “여섯 시에도 찾으실 수 있어요. 예약은 네 시 그대로입니다”라고 답하면 된다.

이 상담을 테스트한다면 답변 문구와 함께 주문 기록도 열어 보겠다. 에이전트가 고객의 조건을 끝까지 지켰는지 확인하려면 **원래 예약이 오후 네 시로 남아 있는지**까지 봐야 하니까.
