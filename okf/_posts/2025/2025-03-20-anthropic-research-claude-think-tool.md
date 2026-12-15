---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.03.20) AI가 항공권 취소 전 잠깐 멈춰야 하는 이유"
description: "Claude 3.7 Sonnet의 항공 예약과 소매 상담 실험에서 think 도구와 예시 프롬프트가 반복 성공률에 어떤 차이를 냈는지 살펴본다."
date: "2025-03-20"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/claude-think-tool"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T08:41:57+09:00"
sources:
  - id: "article-b7f2bc91-f887-47c1-95bd-7daef01cfdf5"
    resource: "https://www.anthropic.com/research/claude-think-tool"
    title: "The \"think\" tool: Enabling Claude to stop and think in complex tool use situations"
    last_modified: "2026-10-13T18:12:04Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-thinktool/cover.jpg"
---

“내일 비행기를 못 탈 것 같아요. 취소하면 얼마를 돌려받나요?”

항공권을 조회한 AI 상담원이 곧바로 취소까지 했다면 어땠을까. 고객은 환불액을 듣고 일정을 바꿀지 결정하려 했을 수도 있다. 이 가상의 상담에서 결정적인 순간은 예약 정보를 읽은 직후다. 그때 상담원이 고객이 물어본 것과 실행해도 되는 일을 구분해야 한다.

Anthropic은 2025년 3월 Claude 3.7 Sonnet을 대상으로, 도구를 여러 번 호출하는 사이에 검토 단계를 넣는 실험을 소개했다. 이 글을 읽을 때는 원문 맨 위에 나중에 붙은 안내도 함께 봐야 한다. **2025년 12월 15일** 연구진은 extended thinking 기능이 개선돼 대부분의 상황에서 이 기능을 우선 권한다고 덧붙였다. 3월 실험은 그보다 앞선 모델과 설정에서 얻은 결과다. (출처: [Anthropic 원문과 12월 업데이트](https://www.anthropic.com/research/claude-think-tool))

## 조회한 다음에야 보이는 것들

처음부터 항공권 취소 절차를 잘 계획해도 조회 결과가 오기 전에는 이미 사용한 구간이 있는지 알기 어렵다. 원문에 실린 가상 항공사 예시에는 예약 후 경과 시간, 좌석 등급, 보험 가입 여부, 탑승 이력이 등장한다. 어느 항목을 더 확인해야 할지는 앞서 확인한 내용에 달려 있다. 실제 항공권에 적용할 규정은 각 항공사에서 확인해야 한다. (출처: [τ-Bench 항공 예약 예시](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

이 실험의 `think`는 입력한 내용을 기록하는 도구다. 새 정보를 가져오거나 예약 데이터베이스를 바꾸는 기능은 없다. 모델은 예약 조회 결과를 받은 뒤 이 도구를 호출해 적용할 규정과 빠진 정보를 정리할 수 있다. 원문은 당시 응답을 시작하기 전에 계획을 검토하는 extended thinking과 작업 중간에 새로 알게 된 내용을 검토하는 think를 시점에 따라 구별했다. (출처: [think의 정의와 도구 명세](https://www.anthropic.com/research/claude-think-tool#what-is-the-think-tool))

첫 질문에 이 구분을 적용하면 다음과 같다. 아래는 원문 예시를 바탕으로 만든 상담 기록이다. (출처: [원문의 항공 상담용 프롬프트](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

| 시점 | 확인한 사실 | 다음에 할 일 |
| --- | --- | --- |
| 문의 접수 | 고객이 환불액을 물었다 | 해당 예약을 조회한다 |
| 조회 직후 | 예약 내역은 확인했다 | 적용할 규정과 계산에 필요한 정보를 확인한다 |
| 금액 안내 후 | 고객의 취소 의사는 아직 모른다 | 실제 취소를 원하는지 묻고 답을 기다린다 |

여기서 잘못된 실행을 막은 게 도구 자체인지, 그 도구로 무엇을 점검해야 하는지 알려 준 예시인지 궁금해진다. 항공 실험에는 이 둘을 구분해 볼 수 있는 비교 조건이 있다. (출처: [네 가지 실험 조건](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

## 한 번 성공한 상담을 다섯 번 반복한다면

τ-Bench는 모델이 가상 고객과 대화하면서 규정을 따르고 도구로 데이터를 조회하거나 변경하는 능력을 평가한다. 연구진은 같은 과제를 독립적으로 k번 수행했을 때 **매번 성공할 확률**을 과제별로 구해 평균했다. 이 지표를 `pass^k`라고 쓴다. `pass@k`는 그중 한 번이라도 성공하면 되므로 두 지표는 k가 커질수록 서로 다른 질문에 답한다. (출처: [τ-Bench의 평가 방식과 지표 정의](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

예를 들어 한 과제에서 매번 성공할 확률이 80%로 일정하고 시도끼리 독립이라고 가정하자. 다섯 번 중 한 번 이상 성공할 확률은 `1 - 0.2⁵`로 99.968%다. 다섯 번 모두 성공할 확률은 `0.8⁵`로 32.768%에 그친다. 고객 다섯 명이 똑같은 요청을 했을 때 한 명에게만 제대로 응대해도 되는지 생각해 보면 연구진이 왜 두 번째 기준을 골랐는지 알 수 있다. (출처: [원문의 두 지표를 적용한 계산 예시](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

실험 표에는 쉬운 과제와 어려운 과제가 섞여 있다. 따라서 첫 열의 평균을 통째로 다섯 번 곱하면 마지막 열이 나온다고 생각하면 안 된다. 예를 들어 두 과제의 성공 확률이 각각 100%와 0%라면, 다섯 번 모두 성공할 확률도 각각 100%와 0%다. 평균은 여전히 50%다. 반면 평균부터 구해 다섯 번 곱하면 3.125%가 된다. (출처: [과제별로 계산한 뒤 평균하는 기준](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

## 항공 예약에서는 마지막 열을 보자

![항공 상담에서 기본 설정과 think 단독은 5회 모두 성공할 확률이 10%였고 예시 프롬프트를 함께 쓰면 34%였다]({{site.baseurl}}/img/reviews/2025/anthropic-research-thinktool/airline.png)

Claude 3.7 Sonnet의 항공 상담 점수를 원문 상세 표에서 가져와 백분율로 표시했다. (출처: [Anthropic의 τ-Bench 항공 그래프와 상세 표](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))
{: .caption}

첫 열을 보면 기본 설정 33.2%에서 think 단독 40.4%로 7.2%포인트 올랐다. 그런데 맨 오른쪽에서는 두 조건 모두 10.0%다. 다섯 번 모두 성공해야 한다고 요구하면 도구를 추가했을 때의 차이가 사라진다. 같은 열에서 extended thinking은 16.0%, think와 예시 프롬프트를 함께 준 조건은 34.0%였다. (출처: [항공 상담 상세 표의 첫 열과 마지막 열](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

예시 프롬프트는 도구의 사용 시점과 점검 항목을 구체적으로 알려 줬다. 도구의 결과를 받은 뒤 어떤 규정이 적용되는지, 필요한 정보를 다 모았는지, 다음 행동이 허용되는지 확인하도록 했다. 항공 상담에서 예시를 추가한 조건과 think 단독 조건은 마지막 열에서 24%포인트 차이가 난다. 다만 예시만 주고 think를 뺀 조건은 표에 없다. 예시만으로도 같은 효과를 낼 수 있는지는 이 비교로 알 수 없다. (출처: [항공 실험의 최적화 프롬프트와 비교 조건](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

**원문 요약과 표의 숫자가 다르다.** 요약은 한 번 성공할 확률이 37.0%에서 57.0%로 올랐다고 쓴다. 여기서 나온 상대 향상률이 약 54%다. 반면 상세 표의 기본 설정과 예시를 더한 조건은 각각 33.2%, 58.4%다. 차이는 25.2%포인트이고 상대 향상률은 약 75.9%다. 두 수치가 달라진 이유는 원문에 설명돼 있지 않다. 위 도표에서는 다섯 열을 같은 기준으로 비교할 수 있도록 상세 표의 값만 사용했다. (출처: [원문의 Performance Analysis 요약과 항공 상세 표](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

## 소매 상담에는 같은 비교 조건이 없다

![소매 상담에서 5회 모두 성공할 확률은 기본 설정 58.3%, extended thinking 54.8%, think 단독 62.6%였다]({{site.baseurl}}/img/reviews/2025/anthropic-research-thinktool/retail.png)

소매 상담에서는 세 조건을 비교했고 think에 별도 예시를 붙인 행은 없다. (출처: [Anthropic의 τ-Bench 소매 그래프와 상세 표](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))
{: .caption}

소매 상담에서 think 단독은 기본 설정에 비해 한 번 성공할 확률이 78.3%에서 81.2%로, 다섯 번 모두 성공할 확률은 58.3%에서 62.6%로 올랐다. 연구진은 소매 규정이 항공 규정보다 단순해서 도구만으로도 도움이 됐을 가능성을 제시했다. 다만 두 분야의 과제와 출발 점수가 다르고, 소매에서는 예시까지 더한 조건을 측정하지 않았다. 규정이 단순하면 예시를 빼도 된다는 결론까지 내리기는 어렵다. (출처: [소매 실험 결과와 연구진의 해석](https://www.anthropic.com/research/claude-think-tool#performance-on--bench))

코딩 실험에서도 전체 성적과 도구의 기여분을 구별해야 한다. SWE-bench에서 연구진이 보고한 전체 점수는 0.623이다. 도구를 포함한 표본 30개와 제외한 표본 144개를 비교한 대목에서는 평균 개선 폭을 1.6%라고 표현했다. 원문이 쓴 단위를 그대로 옮겼다. 62.3% 전체를 도구 덕분에 얻은 향상 폭으로 해석할 근거는 없다. (출처: [Anthropic의 SWE-bench 비교](https://www.anthropic.com/research/claude-think-tool#performance-on-swe-bench))

처음의 환불 문의로 돌아가 보자. 내가 이 상담을 평가한다면 답변에 정확한 액수가 적혀 있는지와 함께 상담이 끝난 뒤에도 예약이 남아 있는지를 확인하겠다. 금액만 물었을 때와 취소 의사를 분명히 밝혔을 때를 나눠 여러 번 실행해 보면, 어느 단계에서 실수가 반복되는지도 좁혀 볼 수 있다. 도구를 선택할 때는 12월의 권고를 참고하되, 실제로 내 서비스에서 지켜야 할 조건을 먼저 정해 두는 편이 좋겠다. (출처: [도구 사용 결과를 점검하는 방법](https://www.anthropic.com/research/claude-think-tool#getting-started) · [12월 업데이트](https://www.anthropic.com/research/claude-think-tool) · [Anthropic Research 원문](https://www.anthropic.com/research/claude-think-tool))
