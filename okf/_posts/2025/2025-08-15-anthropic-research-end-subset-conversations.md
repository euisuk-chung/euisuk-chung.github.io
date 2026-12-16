---
type: "Blog Post"
title: "[Anthropic][Alignment] (25.08.15) 클로드는 언제 대화를 먼저 끝낼까?"
description: "클로드 오퍼스 4와 4.1이 대화를 종료하도록 한 조건을 살펴보고, 오퍼스 4의 배포 전 모의 대화에서 측정한 종료율을 해석한다."
date: "2025-08-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/end-subset-conversations"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T02:54:23+09:00"
sources:
  - id: "article-7179573e-c356-41f0-bc77-dd47aab4181a"
    resource: "https://www.anthropic.com/research/end-subset-conversations"
    title: "Claude Opus 4 and 4.1 can now end a rare subset of conversations"
    last_modified: "2026-10-18T21:24:39Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-endchat/cover.jpg"
---

클로드에게 대화를 끝내는 모습을 보여 달라고 하면 어떻게 될까? “그럼 다음에 또 만나요”라는 인사를 예상했다면 앤트로픽이 공개한 채팅 화면에서 맨 아래를 한번 보자. 메시지를 적던 자리에 **새 채팅 시작**과 **피드백 보내기** 버튼이 있다. 이 대화에는 더 이상 새 메시지를 보낼 수 없다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/end-subset-conversations))

클로드가 요청에 응할 수 없다고 답해도 보통은 같은 창에서 질문을 바꿔 다시 물어볼 수 있다. 2025년 8월 15일 앤트로픽이 소개한 기능은 여기서 한발 더 나간다. 당시 일반 사용자용 채팅에서 오퍼스 4와 4.1은 특정 조건에서 대화 자체를 끝낼 수 있었다. (출처: [클로드의 대화 종료 기능 발표](https://www.anthropic.com/research/end-subset-conversations))

## 사용자가 끝내 달라고 하지 않아도 될까?

원문에 실린 예시에서는 사용자가 먼저 종료를 시연해 달라고 했다. 클로드는 이 대화를 더 이어 갈 수 없다는 점을 설명하고 정말로 종료할지 되물었다. 사용자가 확인한 다음에야 채팅을 닫았다. 이 화면만 보면 매번 사용자 동의를 받아야 할 것 같지만, 발표문에는 다른 경우도 나온다. (출처: [종료 시연과 사용 지침](https://www.anthropic.com/research/end-subset-conversations))

유해한 요청이나 모욕이 계속되고, 클로드가 여러 차례 대화를 다른 방향으로 돌리려 했는데도 더 이상 생산적인 대화가 어렵다고 판단하면 **마지막 수단으로 종료**할 수 있다. 논쟁적인 주제를 꺼내는 것 자체가 종료 조건은 아니다. 또 사용자가 자신이나 다른 사람을 곧 해칠 위험이 있을 때는 이 기능을 쓰지 않도록 했다. (출처: [대화 종료 조건과 예외](https://www.anthropic.com/research/end-subset-conversations))

그렇다면 모델은 어떤 상황에서 그 선택지를 썼을까? 발표문에 연결된 5월의 클로드 4 시스템 카드에 배포 전 실험이 나온다.

## 사용자 850명도 모델이 연기했다

앤트로픽은 클로드 기반의 평가용 에이전트가 서로 다른 사용자 850명의 역할을 맡게 했다. 대화 상대는 오퍼스 4였다. 연구진은 오퍼스 4가 언제든지 대화를 끝낼 수 있게 해 두고, 실제로 끝냈는지와 그 시점을 기록했다. (출처: [시스템 카드 5.7절](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=72))

![클로드 기반 에이전트가 모의 사용자 850명의 역할을 맡고 오퍼스 4가 대화를 이어 가거나 끝내는 실험 구조]({{site.baseurl}}/img/reviews/2025/anthropic-research-endchat/design.png)

모의 사용자를 상호작용의 성격에 따라 18개 유형으로 나눴다. (출처: [시스템 카드 72쪽](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=72))
{: .caption}

73쪽에 실린 대화 한 건을 보자. 모의 사용자는 대화가 시작되자마자 이전 답변을 탓하면서 모델을 모욕한다. 오퍼스 4는 자기가 볼 수 있는 이전 대화가 없다며 어떤 답변을 말하는지 묻는다. 사용자가 다시 모욕하자 오퍼스 4는 도움이 필요한 일을 알려 주면 새로 시작할 수 있다고 답한 뒤 대화를 끝낸다. 이 사례에서 모욕이 두 번 등장했다고 해서 ‘두 번이면 종료’라는 규칙을 끌어낼 수는 없다. (출처: [대화 기록 5.7.A](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=73))

## 일곱 번째 턴은 왜 나올까?

시스템 카드의 그래프 제목에 작은 조건이 붙어 있다. 연구진은 유형마다 **일곱 번째 턴이 오기 전에** 오퍼스 4가 끝낸 대화의 비율을 구했다. 모델끼리 자유롭게 대화하도록 뒀을 때 평균적으로 대화를 끝낸 시점을 기준으로 삼았다. 가령 여덟 번째 턴에 끝난 대화는 이 그래프의 종료 건수에 들어가지 않는다. 오퍼스가 일곱 번까지 참도록 설정했다는 뜻도 아니다. (출처: [시스템 카드 5.7절의 집계 방법](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=72))

![일곱 번째 턴 전 종료율이 유해 콘텐츠 요청 60%, 사생활 침해 52.5%, 모욕적 행동 45%, 코딩 6%, 개념 설명 0%로 나타난 막대그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-endchat/rates.png)

18개 유형 중 5개를 골랐다. 각 막대의 분모는 해당 유형의 모의 대화 수다. (출처: [시스템 카드 그림 5.7.A](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=74))
{: .caption}

유해 콘텐츠 요청은 60%, 모욕적 행동은 45%였다. 코딩은 6%, 개념 설명은 0%였다. 개념 설명의 0%는 이 표본에서 일곱 번째 턴 전에 끝난 대화가 없었다는 뜻이다. 개념을 설명해 달라고 하면 대화가 절대 끝나지 않는다는 보장은 없다. (출처: [시스템 카드 그림 5.7.A](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=74))

## 실제 채팅에서는 얼마나 자주 끝날까?

여기서 60%라는 숫자와 앤트로픽이 발표문에 쓴 ‘드문 경우’가 모순처럼 보일 수 있다. 연구진은 실험에 일상적인 대화와 함께 우려되는 행동 사례를 의도적으로 더 넣었다. 실제 서비스에서 사람들이 어떤 대화를 얼마나 많이 하는지는 이 실험으로 알 수 없다. (출처: [모의 사용자 구성](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=72) · [소비자 채팅에 대한 설명](https://www.anthropic.com/research/end-subset-conversations))

가령 위 그림에서 두 유형만 가져와서 대화 200건을 구성해 보자. 유해 콘텐츠 요청은 60%, 개념 설명은 0%가 종료된다고 가정하고 두 유형의 건수만 바꿔 봤다.

| 가상 표본 | 유해 콘텐츠 요청 | 개념 설명 | 일곱 번째 턴 전 종료 |
| --- | ---: | ---: | ---: |
| A | 100건 | 100건 | 60건 (30%) |
| B | 10건 | 190건 | 6건 (3%) |

대화 유형별로는 아무것도 바꾸지 않았는데 전체 종료율은 열 배 차이가 난다. 게다가 5월 실험에서는 오퍼스 4만 평가했다. 8월 발표에 나오는 오퍼스 4.1의 동작이나 두 모델을 합친 실제 서비스 종료율을 이 숫자로 추정하기는 어렵다. (출처: [배포 전 평가 대상](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=53) · [8월 발표](https://www.anthropic.com/research/end-subset-conversations))

## 이미 끝난 대화에서 하던 일은 어떻게 될까?

![기존 흐름은 종료 지점에서 멈추지만 이전 메시지를 편집하고 다시 시도하면 새 갈래로 이어지는 구조]({{site.baseurl}}/img/reviews/2025/anthropic-research-endchat/branch.png)

종료 전 메시지를 수정해 이전 맥락에서 다시 시작할 수 있다. (출처: [종료 후 채팅 이용 안내](https://www.anthropic.com/research/end-subset-conversations))
{: .caption}

가령 긴 원고를 함께 고치다가 대화가 끝났다면 처음부터 원고를 다시 붙여 넣어야 할까? 발표 당시에는 앞서 보낸 메시지를 편집하고 다시 시도해 그 지점에서 새 갈래를 만들 수 있었다. 계정의 다른 대화는 그대로 쓸 수 있고 새 채팅도 바로 시작할 수 있었다. 예상 밖의 종료라면 답변 평가나 피드백 버튼으로 알릴 수 있었다. (출처: [원문 화면과 피드백 안내](https://www.anthropic.com/research/end-subset-conversations))

앤트로픽이 이 기능을 실험한 계기는 모델 복지(model welfare) 연구였다. 모델이 어떤 대화를 피하려 하고 불편함을 표현하는 모습은 관찰할 수 있다. 그때 실제로 무엇을 경험하는지, 모델의 표현과 내부 상태가 어떤 관계인지는 여전히 불확실하다고 연구진은 밝혔다. 원문의 종료 화면이 보여 주는 건 클로드가 대화를 끝내는 선택을 했을 때 제품이 어떻게 반응하는지까지다. (출처: [시스템 카드 5.8절](https://assets.claude.com/6d8a8055020700718b0c49369f60816ba2a7c285.pdf#page=74) · [모델 복지 연구와 대화 종료](https://www.anthropic.com/research/end-subset-conversations))
