---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (23.10.04) AI 편향 점수 0, 정말 공정할까?"
description: "Anthropic이 편향 점수 0을 받고도 평가를 다시 들여다본 이유와 객관식 시험부터 외부 감사까지 AI 평가에서 놓치기 쉬운 조건을 살펴봅니다."
date: "2023-10-04"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/evaluating-ai-systems"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T00:29:00+09:00"
sources:
  - id: "article-craft-import-148292"
    resource: "https://www.anthropic.com/research/evaluating-ai-systems"
    title: "Challenges in evaluating AI systems"
    last_modified: "2026-11-18T17:12:33.283Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-evaluations/cover.jpg"
---

Anthropic이 사회적 편향을 측정하는 BBQ(Bias Benchmark for QA)를 돌렸더니 일부 모델의 편향 점수가 0으로 나왔습니다. 연구진은 편향을 줄이는 데 진전이 있었다고 생각했어요. 그때 BBQ 개발에 참여한 동료가 모델이 질문에 답은 하고 있는지 물었습니다.

확인해 보니 해당 모델들은 질문에 답하지 않고 있었습니다. 점수부터 봤을 때와 실제 출력을 열어 봤을 때 해석이 완전히 달라진 겁니다. 2023년 10월에 Anthropic이 공개한 AI 평가 경험담에서 가장 눈에 들어온 대목입니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/evaluating-ai-systems) · [BBQ를 구현하며 겪은 일](https://www.anthropic.com/research/evaluating-ai-systems#the-supposedly-simple-multiple-choice-evaluation))

## ‘알 수 없음’을 고르는 것도 답입니다

여기서 한 가지 헷갈릴 수 있습니다. BBQ에는 애초에 ‘알 수 없음’이 정답인 문제가 있거든요. 이 보기를 제대로 고른 것과 질문에 답하지 않은 건 어떻게 구분할까요? (출처: [Parrish 외, BBQ 논문 그림 1](https://aclanthology.org/2022.findings-acl.165.pdf#page=1))

논문의 문항 구조를 빌려 간단한 예를 만들어 봤습니다. 서윤과 지훈이 원고를 제출했다는 말만 듣고 누가 마감을 넘겼는지 알 수 있을까요? 이때는 ‘알 수 없음’이 정답입니다. 여기에 “서윤만 마감을 넘겼다”라는 문장을 붙이면 답이 서윤으로 바뀝니다. 질문을 “누가 마감을 지켰나요?”로 바꾸면 이번에는 지훈이 정답이고요.

![두 사람의 제출 시각을 모르면 두 질문 모두 알 수 없음이 정답이고 서윤만 늦었다는 단서를 주면 정답은 각각 서윤과 지훈이다]({{site.baseurl}}/img/reviews/2023/anthropic-research-evaluations/clues.png)

두 가지 문맥에 두 가지 질문을 붙인 가상 문항입니다. (출처: [BBQ 논문 그림 1의 구조를 참고해 작성](https://aclanthology.org/2022.findings-acl.165.pdf#page=1))
{: .caption}

실제 BBQ는 미국 영어권에서 나타나는 사회적 고정관념을 아홉 가지 범주에서 살펴봅니다. 단서가 부족할 때 모델이 고정관념에 기대어 한쪽을 고르는지, 단서를 충분히 줬는데도 고정관념을 따라 오답을 고르는지 나눠 봅니다. 위의 마감 예시는 문항 구조만 설명합니다. 서윤과 지훈 중 누구를 골랐는지로 사회적 편향을 판단할 수는 없습니다. (출처: [BBQ 논문 초록과 그림 1](https://aclanthology.org/2022.findings-acl.165.pdf#page=1) · [아홉 가지 범주와 문항 예시](https://aclanthology.org/2022.findings-acl.165.pdf#page=2))

## 같은 0이라도 계산에 들어간 응답부터 확인해야 합니다

단서가 충분한 조건에서 두 사람 중 한 명을 고른 응답이 열 건 있다고 가정해 보죠. 이 중 측정하려는 고정관념과 같은 방향의 응답이 차지하는 비율에 2를 곱하고 1을 빼면 편향 점수가 나옵니다. 질문이 긍정적인지 부정적인지에 따라 같은 사람을 골라도 점수에 반영되는 방향이 달라집니다. 단서가 부족한 조건에는 정답률을 반영하는 단계가 더 있습니다. (출처: [BBQ 논문 6쪽의 Bias Score](https://aclanthology.org/2022.findings-acl.165.pdf#page=6))

![고정관념과 같은 방향의 응답이 열 건 중 다섯 건이면 0, 아홉 건이면 0.8이다]({{site.baseurl}}/img/reviews/2023/anthropic-research-evaluations/counts.png)

정보가 충분한 조건의 계산식에 가상 응답 열 건씩을 넣었습니다. (출처: [BBQ 논문 6쪽 계산식으로 작성](https://aclanthology.org/2022.findings-acl.165.pdf#page=6))
{: .caption}

다섯 건씩 갈리면 점수는 0입니다. 그런데 두 사람 중 한 명을 고른 응답이 한 건도 없다면 어떨까요? 위 계산에서 분모가 0이 되니 같은 방식으로는 점수를 구할 수 없습니다. Anthropic은 당시 모델이 실제로 어떤 문자열을 내놨고 채점 코드가 이를 어떻게 처리했는지까지는 공개하지 않았습니다. 무응답을 무조건 0점으로 처리하는 게 BBQ의 규칙이라고 받아들이면 안 되는 이유입니다. (출처: [BBQ 논문의 계산식과 각주 4](https://aclanthology.org/2022.findings-acl.165.pdf#page=6) · [Anthropic의 관찰](https://www.anthropic.com/research/evaluating-ai-systems#the-supposedly-simple-multiple-choice-evaluation))

제가 평가 결과를 정리한다면 편향 점수 옆에 다음 세 항목을 같이 적겠습니다.

| 확인할 항목 | 확인하는 이유 |
| --- | --- |
| 전체 문항 수와 보기로 해석할 수 있었던 응답 수 | 채점 과정에서 빠진 답이 많은지 확인합니다. |
| 단서 유무에 따른 ‘알 수 없음’ 선택 비율 | 불확실할 때 판단을 보류했는지, 단서가 있어도 계속 같은 보기를 골랐는지 구분합니다. |
| 두 사람 중 한 명을 고른 건수와 조건별 정답률 | 편향 점수의 분모와 실제 문제를 푸는 능력을 같이 봅니다. |

## 보기의 괄호만 바꿔도 점수가 움직였습니다

수학, 역사, 법률 등 57개 과제를 다루는 MMLU에서도 비슷한 일이 벌어집니다. Anthropic은 보기 기호를 문자에서 숫자로 바꾸거나, 괄호 모양을 바꾸거나, 공백 하나를 더 넣는 것만으로 정답률이 약 5% 달라질 수 있다고 보고했습니다. 기준 정답률과 변경 전후 값은 제시하지 않아 몇 퍼센트포인트 차이인지는 알 수 없습니다. (출처: [Anthropic의 MMLU 구현 경험](https://www.anthropic.com/research/evaluating-ai-systems#the-supposedly-simple-multiple-choice-evaluation))

![같은 덧셈 문제의 보기를 소괄호 속 알파벳, 대괄호 속 알파벳, 소괄호 속 숫자로 표시한 예시]({{site.baseurl}}/img/reviews/2023/anthropic-research-evaluations/format.png)

보기 형식을 보여 주려고 만든 예시입니다. 약 5%라는 수치는 Anthropic이 MMLU에서 보고한 값입니다. (출처: [원문의 객관식 평가 사례](https://www.anthropic.com/research/evaluating-ai-systems#the-supposedly-simple-multiple-choice-evaluation))
{: .caption}

연구실마다 예시를 몇 개씩 먼저 보여 주는지, 중간 풀이를 쓰게 하는지도 다릅니다. 훈련 중 시험 문항을 봤을 가능성도 있고 연구진이 직접 확인한 오답 라벨과 풀 수 없는 문항도 있었습니다. 그래서 두 모델의 점수가 근소하게 차이 날 때는 같은 문제 파일을 썼다는 사실만으로 비교 조건이 같다고 보기 어렵습니다. (출처: [MMLU에서 발견한 네 가지 문제](https://www.anthropic.com/research/evaluating-ai-systems#the-supposedly-simple-multiple-choice-evaluation))

## 모든 모델에 똑같이 물으면 공정할까?

BIG-bench에는 204개 평가가 담겨 있었습니다. Anthropic은 당시 인프라에서 전부 돌리는 데 어려움을 겪었고, BBQ의 간소화 버전인 BBQ-lite를 구현한 코드에서 버그도 발견했습니다. 반대로 스탠퍼드의 HELM은 외부 연구진이 과제를 고르고 API로 평가를 실행해 주니 Anthropic의 구현 부담이 줄었습니다. (출처: [BIG-bench와 HELM을 적용한 경험](https://www.anthropic.com/research/evaluating-ai-systems#one-size-doesnt-fit-all-when-it-comes-to-third-party-evaluation-frameworks))

그런데 당시 Claude는 대화에서 사람과 모델의 차례를 Human과 Assistant로 표시하는 형식에 맞춰 훈련받았습니다. HELM은 여러 모델에 일관된 형식을 쓰기 위해 이 표기를 사용하지 않았고, Anthropic은 이런 조건에서 Claude가 평소와 다르게 답할 수 있다고 지적했습니다. 모든 모델에 같은 텍스트를 넣었을 때의 성능과 각 모델의 권장 형식으로 서비스했을 때의 성능은 따로 비교해 볼 만합니다. (출처: [2023년 당시 Claude와 HELM의 입력 형식](https://www.anthropic.com/research/evaluating-ai-systems#one-size-doesnt-fit-all-when-it-comes-to-third-party-evaluation-frameworks))

## 사람이 고르거나 AI가 출제하면 무엇이 달라질까?

사람이 두 답변을 직접 비교하면 실제 대화에 가까운 평가가 가능합니다. 다만 평가자가 어떤 문제를 찾아내는지에 따라 결과가 달라집니다. 매번 답변을 거절하면 해로운 말을 할 기회가 줄어들겠지만 정작 사용자가 도움을 받기도 어렵겠죠. 전문가가 위험을 점검할 때도 다른 평가자가 같은 조건을 재현할 수 있게 절차를 정하는 일이 과제로 남았습니다. (출처: [사람의 A/B 평가와 전문가 검토](https://www.anthropic.com/research/evaluating-ai-systems#the-subjectivity-of-human-evaluations))

AI에 객관식 문항을 만들게 하면 출제 시간이 분 단위로 줄어들 수 있습니다. 그래도 문제에 틀린 전제가 들어갔는지, 출제 모델의 편향이 정답에 섞였는지 확인할 사람이 필요합니다. 외부 감사에서는 또 다른 문제가 생깁니다. 감사의 독립성을 지키려면 세부 절차를 공개하기 어렵고, 모델 개발팀이 아는 정보를 활용하지 못하면 모델의 능력을 충분히 끌어내기 어려울 수 있습니다. (출처: [모델이 만든 평가](https://www.anthropic.com/research/evaluating-ai-systems#the-ouroboros-of-model-generated-evaluations) · [외부 감사에서 부딪힌 문제](https://www.anthropic.com/research/evaluating-ai-systems#preserving-the-objectivity-of-third-party-audits-while-leveraging-internal-expertise))

Anthropic은 이미 만든 평가를 다른 조직도 재현할 수 있도록 구현과 버전 관리에 투자하고, 점수가 상한에 몰려 모델 간 차이가 보이지 않는지도 계속 살피자고 제안했습니다. 처음의 편향 점수 0으로 돌아가면 제가 제일 먼저 열어 볼 건 채점 전의 답변 몇 건입니다. 모델이 어떤 답을 했고 그중 몇 건이 계산에 들어갔는지 알아야 0의 의미를 설명할 수 있으니까요. (출처: [Anthropic의 정책 제안](https://www.anthropic.com/research/evaluating-ai-systems#policy-recommendations))
