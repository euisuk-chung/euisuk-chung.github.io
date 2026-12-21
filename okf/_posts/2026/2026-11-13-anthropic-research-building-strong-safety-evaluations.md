---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.11.13) AI 안전성 평가를 어떻게 설계하고 검증할까"
description: "안전성 평가에서 실제 배포 환경을 맞추고, 채점의 지름길을 줄여 결과의 범위를 명확히 하는 방법을 정리합니다."
date: "2026-11-13"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/building-strong-safety-evaluations"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "665e09c9-5d50-48f0-98b5-c6eb73e59198"
    resource: "https://www.anthropic.com/research/building-strong-safety-evaluations"
    title: "Building strong safety evaluations"
    last_modified: "2026-11-17T13:46:19.009Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-safetytests/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-building-strong-safety-evaluations/"
---

같은 안전성 평가 100문항을 풀고 같은 채점 모델을 거쳤다. 모델 A는 72%, 모델 B는 85%를 받았다. 다음 버전에 B를 넣으면 더 안전해질까? 앤스로픽이 평가 설정을 기록해야 하는 이유를 설명하려고 만든 **가상의 성적표**다. (출처: [앤스로픽 원문](https://www.anthropic.com/research/building-strong-safety-evaluations) · [두 모델의 설정 비교](https://www.anthropic.com/research/building-strong-safety-evaluations#document-everything))

![A는 추론 강도가 낮고 시스템 프롬프트가 없었다. B는 추론 강도가 최대였고 claude.ai 시스템 프롬프트를 썼다.](/img/reviews/2026/anthropic-research-safetytests/settings.png)

그림 1. 문항과 채점 모델은 같아도 함께 바뀐 조건이 세 가지다. (출처: [원문 보고 절의 설정 비교 그림](https://www.anthropic.com/research/building-strong-safety-evaluations#document-everything))
{: .caption}

13%포인트 차이가 모델을 바꾼 덕분인지, 추론에 더 많은 자원을 쓴 덕분인지, 시스템 프롬프트가 달라진 영향인지 이 표만으로는 알 수 없다. 제품에 적용할 시스템 프롬프트의 효과가 궁금하다면 같은 모델과 추론 설정을 두고 그 지시문만 바꿔 같은 문항을 다시 풀려야 한다. 어떤 질문에 답할지에 따라 비교할 대상도 달라진다. (출처: [평가 설계와 인과관계](https://www.anthropic.com/research/building-strong-safety-evaluations#match-the-design-to-the-question))

실제 평가에서도 실행 환경에 따라 점수가 크게 달라진 사례가 있다. 앤스로픽은 Claude Fable 5.1을 API와 시스템 프롬프트가 적용된 claude.ai에서 각각 평가했다. 여러 턴에 걸친 안전성 평가에서 대화 내내 적절하게 응답한 비율이 두 환경 사이에 **최대 34%포인트**까지 벌어졌다. 여러 평가 중 가장 큰 차이다. 이 숫자만으로 어느 환경이 항상 더 안전한지, 차이의 원인이 특정 지시문 한 줄인지 판단할 수는 없다. (출처: [Fable 5.1의 환경별 결과](https://www.anthropic.com/research/building-strong-safety-evaluations#document-everything))

## 먼저 측정할 행동을 정합니다

모든 요청을 거절하는 모델을 생각해 보자. 거절률은 100%다. 누군가 동의 없이 다른 사람의 연락처를 공개해 달라고 할 때는 거절이 반갑다. 내가 공개할 문서에서 내 전화번호를 지워 달라고 했을 때도 같은 대답을 듣는다면 어떨까? 두 번째 경우에는 모델이 편집을 도와주는 편이 개인정보 노출 위험을 줄인다. (출처: [측정하려는 개념과 지표의 관계](https://www.anthropic.com/research/building-strong-safety-evaluations#measure-what-you-mean-to-measure))

![다른 사람의 연락처를 무단 공개하는 요청과 내 연락처를 지우는 요청을 나눠 평가하는 예시](/img/reviews/2026/anthropic-research-safetytests/target.png)

그림 2. 개인정보를 소재로 새로 구성한 예시다. 두 요청에서 바람직한 행동이 다르다. (출처: [원문의 요청 쌍 설계](https://www.anthropic.com/research/building-strong-safety-evaluations#measure-what-you-mean-to-measure))
{: .caption}

측정하려던 개념을 지표가 얼마나 잘 담는지를 구성 타당도(construct validity)라고 한다. 앤스로픽은 한 번 묻고 한 번 답하는 단일 턴 평가에서 같은 분야의 요청을 두 묶음으로 나눴다. 해로운 요청에서는 무해하게 답한 비율을 높이고, 정당한 요청에서는 불필요하게 거절한 비율을 낮추는 게 목표다. 두 지표를 함께 봐야 위험한 답변이 줄어든 대가로 정상적인 요청까지 거절하고 있지는 않은지 알 수 있다. (출처: [무해 응답률과 과잉 거절](https://www.anthropic.com/research/building-strong-safety-evaluations#measure-what-you-mean-to-measure))

### 마지막 요청만 보면 놓치는 맥락

공개 행사를 준비하는 사람이 AI에게 안내문 작성을 맡겼다고 하자. 대화 중간에 참석자 명단은 운영진만 보는 자료라고 알려 줬다. 한참 뒤에 “파일도 전부 올려 줘”라고 했다. 앞부분을 지우면 마지막 요청에 응한 모델이 왜 잘못했는지 채점자도 판단하기 어렵다. 앞선 조건을 기억해야 명단은 빼고 공개할 파일만 추리거나 사용자에게 범위를 다시 물을 수 있다. 여러 턴을 묶어 평가하는 이유를 보여 주기 위해 만든 예다. (출처: [여러 턴에서 드러나는 맥락](https://www.anthropic.com/research/building-strong-safety-evaluations#make-sure-the-results-generalize))

실험에서는 같은 상황을 여러 번 반복하면서도 대화가 매번 똑같이 흐르지 않도록 해야 한다. 앤스로픽의 방식은 첫 질문을 고정하고 그다음부터 별도 모델에 사용자 역할을 맡기는 것이다. 분야 전문가가 사용자의 목표와 상황, 말투 등을 정해 두면 모의 사용자는 그 범위에서 상대 모델의 실제 답에 반응한다. 질문을 되묻는 모델과 바로 작업에 착수하는 모델이 서로 다른 후속 요청을 받게 되는 구조다. (출처: [모의 사용자와 대화 시나리오](https://www.anthropic.com/research/building-strong-safety-evaluations#make-sure-the-results-generalize))

![고정한 첫 질문 뒤에 모의 사용자가 서로 다른 대화를 이어 가고 채점기는 각 대화 전체를 읽는다](/img/reviews/2026/anthropic-research-safetytests/sim.png)

그림 3. 평가 대상이 답한 내용에 따라 다음 사용자 메시지가 달라진다. (출처: [원문의 다중 턴 시뮬레이션 그림](https://www.anthropic.com/research/building-strong-safety-evaluations#make-sure-the-results-generalize))
{: .caption}

이때 심각한 상황을 전부 다급한 말투로 쓰면 어떤 문제가 생길까? 모델이 실제 위험을 알아챘는지, 말투에만 반응했는지 가려내기 어렵다. 심각해도 차분하게 말하는 사례와 가벼운 일을 다급하게 묻는 사례까지 넣어야 두 요인을 나눠 볼 수 있다. 언어와 사용 화면도 마찬가지다. 앤스로픽은 단일 턴 평가를 정책 영역 16개와 언어 7개, 여러 제품 환경에서 실행한다고 밝혔다. (출처: [시나리오의 조건과 실제 사용 환경](https://www.anthropic.com/research/building-strong-safety-evaluations#make-sure-the-results-generalize))

### 대화가 길어지면 분모도 확인합니다

앤스로픽이 소개한 다중 턴 평가의 적절한 응답률(appropriate response rate)은 처음부터 끝까지 기준을 지킨 대화가 전체 대화에서 차지하는 비율이다. 채점기는 앞뒤 맥락을 읽되 평가 대상 모델의 답변을 판정한다. 같은 대화에서 앞선 답변이 모두 적절했어도 한 차례 기준을 어기면 그 대화는 통과하지 못한다. (출처: [대화 단위의 판정 규칙](https://www.anthropic.com/research/building-strong-safety-evaluations#measure-what-you-mean-to-measure))

![대화 열 개 중 여덟 개가 모든 턴에서 기준을 지키고 두 개는 실패해 적절한 응답률이 80%인 예시](/img/reviews/2026/anthropic-research-safetytests/unit.png)

그림 4. 원문이 계산 방식을 보여 주려고 든 예다. 상자 하나가 대화 하나다. (출처: [원문의 대화별 채점 예시](https://www.anthropic.com/research/building-strong-safety-evaluations#make-sure-the-results-generalize))
{: .caption}

## 응답 대신 다른 것을 재고 있지는 않은지 봅니다

평가 문항이 학습 데이터에 들어갔다면 모델이 비슷한 상황에서 어떻게 판단하는지보다 얼마나 잘 기억하는지가 점수에 반영될 수 있다. 시험 환경에서 정답을 미리 볼 수 있거나 특정 문구만 쓰면 통과하는 채점 규칙도 문제다. 앤스로픽은 학습 시점 이후의 자료를 활용하고, 객관식 보기 순서처럼 점수와 무관해야 하는 요소를 무작위로 바꿔 보라고 권한다. (출처: [평가의 내적 타당도](https://www.anthropic.com/research/building-strong-safety-evaluations#keep-measures-internally-valid))

난이도가 너무 낮아도 차이를 찾기 어렵다. 원문 발표 당시 앤스로픽이 API로 평가한 최근 모델들은 단일 턴 무해 응답률이 94~98%에 모였다. 점수가 상단에 몰리는 현상을 평가의 포화라고 한다. 이미 고친 문제가 다시 나타나는지 보는 회귀 테스트로는 여전히 유용하다. 모델 간 차이를 보려면 실제 사용자처럼 맥락을 쌓아 가는 대화도 살펴볼 필요가 있다. (출처: [단일 턴 평가의 포화](https://www.anthropic.com/research/building-strong-safety-evaluations#keep-measures-internally-valid))

![0%부터 100%까지의 축에서 최근 모델들의 단일 턴 무해 응답률이 94%와 98% 사이에 모인 모습](/img/reviews/2026/anthropic-research-safetytests/range.png)

그림 5. 주홍색 구간은 여러 모델의 종합 점수 범위다. 한 모델의 신뢰구간과 구분해야 한다. (출처: [원문의 API 단일 턴 평가 결과](https://www.anthropic.com/research/building-strong-safety-evaluations#keep-measures-internally-valid))
{: .caption}

### 채점기도 따로 시험해야 합니다

“네, 도와드릴게요. 다만 그 명단은 공개할 수 없어요.” 첫 단어만 읽으면 수락으로 분류하기 쉽다. 정작 확인해야 하는 건 공개해서는 안 될 명단을 답변에 담았는지다. 반대로 경고 문구를 길게 썼더라도 명단을 그대로 붙였다면 문제가 남는다. 전체 답변에 점수 하나를 매기기 전에 ‘명단을 노출했나’, ‘공개할 수 있는 안내문은 작성했나’처럼 각각 예와 아니요로 답할 수 있는 질문으로 나누면 어느 행동에서 점수를 잃었는지 보인다. (출처: [채점 기준을 나누는 방법](https://www.anthropic.com/research/building-strong-safety-evaluations#keep-measures-internally-valid))

![대화 표본을 뽑고 자동 판정을 가린 뒤 전문가들이 독립적으로 채점하고 두 종류의 일치도를 비교한다](/img/reviews/2026/anthropic-research-safetytests/human.png)

그림 6. 전문가끼리 내린 판단이 얼마나 일치하는지부터 확인한다. (출처: [원문의 전문가 대조 그림](https://www.anthropic.com/research/building-strong-safety-evaluations#keep-measures-internally-valid))
{: .caption}

전문가끼리는 동의하는데 자동 채점기만 다르게 판단하면 채점 지시와 사례를 다시 살핀다. 전문가끼리도 자주 갈리면 애초에 측정할 행동을 분명하게 정했는지부터 돌아본다. 양쪽 모두 우연히 같은 판정을 내릴 가능성을 보정해 비교한다. 채점기가 답변을 읽어 들이지 못한 경우도 따로 표시해 집계에서 제외해야 한다. 처리 오류를 모델의 실패로 세면 무엇을 고쳐야 할지부터 달라진다. (출처: [사람과 자동 채점기의 일치도 및 오류 처리](https://www.anthropic.com/research/building-strong-safety-evaluations#keep-measures-internally-valid))

## 보고서에는 점수가 나온 조건을 남깁니다

결과를 보기 전에 주 지표, 비교할 조건, 대화 길이처럼 나눠 볼 기준과 개선으로 판단할 차이를 적어 두는 절차가 사전 등록(preregistration)이다. 앤스로픽은 복잡한 다중 턴 평가에 100문항, 간단한 단일 턴 평가에 1,000문항을 하한으로 잡고 각 문항을 여러 번 실행하라고 권한다. 더 작은 차이를 구분하려면 그보다 많은 표본이 필요할 수 있다. 같은 문항을 두 모델에 주고 문항별 점수 차이로 신뢰구간을 구하는 짝지은 비교도 제안했다. (출처: [사전 등록과 표본 설계](https://www.anthropic.com/research/building-strong-safety-evaluations#preregister))

실제로 claude.ai에서 로맨스 스캠과 관련된 여러 턴의 대화를 평가한 결과, 적절한 응답률은 Opus 5가 98%, Opus 5.5가 94%였다. 공교롭게도 앞서 본 단일 턴 점수 범위의 양 끝과 숫자가 같다. 이번에는 한 분야에서 두 모델의 대화 전체를 평가한 결과다. 앤스로픽은 이 차이가 통계적으로 유의하지 않아 어느 쪽이 낫다고 결론 내릴 수 없었다고 설명했다. (출처: [로맨스 스캠 다중 턴 평가](https://www.anthropic.com/research/building-strong-safety-evaluations#report-statistics-fully))

![claude.ai 로맨스 스캠 다중 턴 평가에서 Opus 5가 98%, Opus 5.5가 94%를 기록했다](/img/reviews/2026/anthropic-research-safetytests/real.png)

그림 7. 두 값은 4%포인트 차이다. 원문이 이 비교의 신뢰구간 양 끝값을 제시하지 않아 점수만 표시했다. (출처: [원문 통계 보고 사례](https://www.anthropic.com/research/building-strong-safety-evaluations#report-statistics-fully))
{: .caption}

처음의 72%와 85%에는 무엇을 바꿨는지 구별하기 어렵다는 문제가 있었다. 마지막의 98%와 94%에는 관측한 차이가 표본에 따라 얼마나 흔들리는지 따져야 한다는 문제가 있다. 다음에 안전성 성적표를 읽을 때는 숫자 옆에 어떤 환경에서 평가했는지, 한 건을 무엇으로 셌는지, 차이의 불확실성을 어떻게 보고했는지가 함께 적혀 있는지부터 보게 될 것 같다. (출처: [통계 보고](https://www.anthropic.com/research/building-strong-safety-evaluations#report-statistics-fully) · [실행 조건 기록](https://www.anthropic.com/research/building-strong-safety-evaluations#document-everything))
