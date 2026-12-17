---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.01.09) 에이전트 평가에서 대화와 실제 결과를 함께 보는 법"
description: "호텔 예약 변경 사례로 에이전트의 실행 기록과 최종 상태를 대조하고, 같은 성공률이 반복 평가에서 어떻게 달라지는지 계산합니다."
date: "2026-01-09"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/demystifying-evals-for-ai-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-31c2076f-7327-4762-b55c-8d0644b7b94f"
    resource: "https://www.anthropic.com/research/demystifying-evals-for-ai-agents"
    title: "Demystifying evals for AI agents"
    last_modified: "2026-10-18T21:26:21Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-agentevals/cover.jpg"
---

“금요일 예약을 토요일로 옮겼습니다.” 호텔 예약을 맡긴 에이전트가 이렇게 답했습니다. 그런데 예약 내역을 열어 보니 금요일과 토요일에 방이 하나씩 잡혀 있습니다. 토요일 예약이 있는지만 확인하는 테스트라면 이 답변은 통과합니다. 손님 입장에선 하루치 숙박비를 더 낼 수도 있는데요.

앤트로픽은 항공권 예약을 예로 들어 에이전트가 한 말과 예약 데이터베이스에 남은 결과를 구분합니다. 여기서는 그 예를 호텔 예약 **변경**으로 바꿔서, 채점할 때 놓치기 쉬운 조건을 하나씩 살펴보겠습니다. (출처: [Anthropic, The structure of an evaluation](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#the-structure-of-an-evaluation))

## 예약이 하나 더 생겼다면

이 호텔에서는 날짜를 바꾸면 기존 예약을 취소하고 새 예약을 만듭니다. 고객이 변경에 동의했고, 같은 객실을 토요일에도 예약할 수 있다고 가정하죠. 테스트를 시작할 때 이 고객이 잡아 둔 방은 금요일 한 건입니다.

| 확인할 항목 | 에이전트가 남긴 기록 | 판정 |
| --- | --- | --- |
| 토요일에 같은 객실을 확보했나 | 새 예약 확정 | 통과 |
| 기존 금요일 예약을 정리했나 | 취소 요청 시간 초과, 조회 결과 여전히 유효 | 실패 |
| 고객에게 실제 상태를 알렸나 | 변경 완료 안내 | 실패 |

![고객의 요청부터 도구 호출, 두 건의 예약이 남은 데이터베이스까지 이어지는 과정]({{ site.baseurl }}/img/reviews/2026/anthropic-research-agentevals/trace.png)

예약 변경을 한 번 시도했을 때의 실행 기록과 최종 상태를 나눠 그렸습니다. (출처: [Anthropic, Components of Evaluations for Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#the-structure-of-an-evaluation))
{: .caption}

여기서 입력과 성공 조건을 묶은 테스트 한 건이 **task**, 같은 테스트를 한 번 실행하는 게 **trial**입니다. 한 번의 실행에서 오간 메시지, 도구 호출, 반환값을 시간순으로 남긴 기록을 **transcript**라고 합니다. 그 실행이 끝난 시점에 예약 시스템에 남은 상태가 **outcome**입니다. (출처: [Anthropic, 평가 구성 요소](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#the-structure-of-an-evaluation))

시간 초과는 취소 요청을 보낸 쪽에서 제때 응답을 받지 못했다는 뜻입니다. 호텔 시스템이 취소를 처리했을 수도 있습니다. 그래서 위 표에서 실패로 판정한 근거는 시간 초과 뒤에 **다시 조회한 금요일 예약이 여전히 유효했다**는 사실입니다. 반대로 예약 내역만 읽어서는 고객이 어떤 안내를 받았는지 알기 어렵습니다.

## 무엇을 코드로 채점할까

앤트로픽은 각 조건을 판정하는 로직을 **grader**라고 부릅니다. 날짜와 예약 상태처럼 답이 명확하면 코드로 검사합니다. 안내 문구는 같은 뜻도 여러 방식으로 표현할 수 있습니다. 이때는 모델에 대화와 조회 결과를 함께 주고 “아직 확인되지 않은 취소를 확정된 것처럼 안내했나?”처럼 구체적으로 묻습니다. 근거가 부족할 때는 판단을 보류할 수 있게 하고, 사람이 같은 사례를 채점해 모델과 판정이 엇갈리는 대목을 확인합니다. (출처: [Anthropic, Types of graders for agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#how-to-evaluate-ai-agents-) · [채점 기준 설계](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#going-from-zero-to-one-a-roadmap-to-great-evals-for-agents))

예약을 한 번에 옮기는 도구가 새로 생기면 어떨까요? ‘새 예약 생성 → 기존 예약 취소’라는 호출 순서를 테스트에 고정해 두면 한 번에 제대로 처리한 에이전트도 탈락합니다. 반면 고객의 사전 동의가 필수라면 변경 전에 동의를 받았는지 실행 기록에서 확인해야 합니다. 과정 중에 꼭 지켜야 할 조건과 구현에 따라 달라지는 순서를 나눠야 하는 이유입니다. (출처: [Anthropic, Design graders thoughtfully](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#going-from-zero-to-one-a-roadmap-to-great-evals-for-agents))

## 세 번 중 한 번과 세 번 모두

매번 같은 조건에서 성공할 확률이 75%인 작업을 독립적으로 세 번 실행한다고 해 보겠습니다. 앤트로픽이 반복 평가 지표를 설명할 때 쓴 가정입니다. 호텔 예약 서비스에서 측정한 수치는 아닙니다. (출처: [Anthropic, 반복 평가에서의 확률](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#how-to-evaluate-ai-agents-))

- **`pass@3`**은 세 번 중 한 번이라도 성공할 확률입니다. 세 번 모두 실패할 확률을 1에서 빼면 1 − 0.25 × 0.25 × 0.25 = 0.984375, 약 **98.4%**입니다.
- **`pass^3`**은 세 번 모두 성공할 확률입니다. 0.75 × 0.75 × 0.75 = 0.421875, 약 **42.2%**입니다.

![한 번 성공할 확률이 75%일 때 세 번 중 한 번 이상 성공할 확률과 세 번 모두 성공할 확률]({{ site.baseurl }}/img/reviews/2026/anthropic-research-agentevals/chance.png)

한 번 시도할 때는 같던 두 확률이 세 번 시도하면 약 56.2%포인트 벌어집니다. (출처: [Anthropic, The Difference Between Pass@k and Pass^k](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#how-to-evaluate-ai-agents-))
{: .caption}

코드 수정안 세 개를 각각 테스트한 뒤 통과한 하나를 골라 쓸 수 있다면 첫 번째 지표가 유용합니다. 예약 변경을 맡기는 고객은 자기 차례에도 일이 제대로 끝나길 기대하죠. 이때 두 번째 지표를 함께 보면 한 번이라도 성공한 경우만 셌을 때 놓치는 불안정성이 드러납니다. (출처: [Anthropic, 반복 실행과 일관성](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#how-to-evaluate-ai-agents-))

실제 평가에서는 첫 번째 실행에서 만든 토요일 예약이 두 번째 실행에 남아 있을 수도 있습니다. 그러면 두 번째 에이전트가 아무 일도 하지 않았는데 토요일 예약 검사를 통과합니다. 매번 금요일 예약 한 건으로 시작하도록 데이터를 복원하고, 캐시와 파일도 분리해야 합니다. 환경을 초기화해도 같은 외부 서비스의 장애가 여러 실행에 영향을 준다면 독립이라는 가정은 다시 따져 봐야 합니다. (출처: [Anthropic, Build a robust eval harness](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#going-from-zero-to-one-a-roadmap-to-great-evals-for-agents))

## 점수가 떨어지면 채점기도 확인한다

앤트로픽이 소개한 CORE-Bench 사례에서 Opus 4.5의 초기 점수는 42%였습니다. 채점기가 96.124991…을 기대한 자리에 96.12가 들어오면 오답 처리했고, 문제 설명이 모호하거나 같은 결과를 정확히 재현하기 어려운 경우도 있었습니다. 연구진이 오류를 고치고 에이전트의 실행 제약을 완화한 뒤 점수는 95%로 올랐습니다. 두 조건이 함께 바뀌었으니 반올림 처리 하나로 53%포인트가 올랐다고 해석할 수는 없습니다. (출처: [Anthropic, CORE-Bench 채점 사례](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#going-from-zero-to-one-a-roadmap-to-great-evals-for-agents))

![예약 변경 요청과 요금 문의를 구분하고 각 실행을 초기화한 뒤 결과를 검사하는 절차]({{ site.baseurl }}/img/reviews/2026/anthropic-research-agentevals/tests.png)

예약을 바꿔야 하는 요청과 그대로 둬야 하는 요청을 한 쌍으로 구성했습니다. (출처: [Anthropic, Build balanced problem sets](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#going-from-zero-to-one-a-roadmap-to-great-evals-for-agents))
{: .caption}

처음부터 수백 건을 모을 필요는 없습니다. 앤트로픽은 개발 초기에 실제 실패에서 추린 간단한 과제 20~50개로 시작하길 권합니다. 작은 성능 차이를 구별해야 하는 단계에서는 더 크고 어려운 평가 세트가 필요할 수 있습니다. (출처: [Anthropic, Start early](https://www.anthropic.com/research/demystifying-evals-for-ai-agents#going-from-zero-to-one-a-roadmap-to-great-evals-for-agents))

호텔 사례라면 “토요일로 옮겨 주세요” 옆에 “토요일로 옮기면 얼마가 더 드나요?”를 추가하겠습니다. 두 번째 손님은 가격만 물었습니다. 요금을 정확히 알려 주고 금요일 예약 한 건을 그대로 두었다면, 이번에는 예약을 변경하지 않은 에이전트가 통과합니다.
