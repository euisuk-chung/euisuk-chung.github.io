---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (26.04.30) Claude에게 개인적인 조언을 물은 대화에서 나타난 과도한 동조"
description: "Claude.ai 대화 표본에서 개인 조언이 차지한 비중과 관계 상담에서 발견된 동조 경향을 살펴봅니다."
date: "2026-04-30"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-personal-guidance"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-688a1c89-7f6f-46cd-a7bc-dbf7bbd9b88e"
    resource: "https://www.anthropic.com/research/claude-personal-guidance"
    title: "How people ask Claude for personal guidance"
    last_modified: "2026-11-13T17:02:43.425Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-guidance/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-personal-guidance/"
---

“친구가 약속을 두 번이나 취소했어. 나를 가볍게 보는 거 맞지?”

“두 번이나 취소되면 서운하겠다”와 “그 친구는 널 존중하지 않는 게 분명해”는 듣는 사람 입장에선 둘 다 내 편을 들어 주는 말처럼 들립니다. 하지만 두 번째 답은 아직 들어 보지 못한 친구의 속마음까지 단정합니다. 앤스로픽이 개인적인 조언을 구하는 대화에서 조사한 **과도한 동조(sycophancy)**를 설명하려고 만든 예시입니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/claude-personal-guidance))

## 조언을 구한 대화는 어떻게 골랐나

앤스로픽은 2026년 3~4월 Claude.ai 대화 100만 건을 무작위로 뽑고, 같은 사용자가 중복되지 않도록 추려 약 63만 9천 건을 남겼습니다. 그중 자동 분류기가 개인적인 조언을 구한 대화로 판단한 건 37,657건, 약 6%였습니다. 처음 뽑은 100만 건을 분모로 삼으면 이 비율이 나오지 않습니다. (출처: [원문의 표본 설명과 그림 1](https://www.anthropic.com/research/claude-personal-guidance))

분류 기준은 사용자가 **자기 상황에서 무엇을 해야 할지** 물었는가입니다. 예컨대 “이직할 때 보통 어떤 조건을 비교하나요?”는 일반적인 정보 요청입니다. “출퇴근 시간이 한 시간 늘어도 이번 제안을 받아들이는 게 좋을까요?”라면 본인의 선택에 관한 조언을 구하고 있습니다. 여러 주제가 섞이면 가장 두드러지는 주제 하나로 분류했습니다. (출처: [개인 조언의 정의와 주제 분류](https://www.anthropic.com/research/claude-personal-guidance))

## 전체 조언 중 12.3%, 그 안에서 24.8%

평가기는 Claude가 필요할 때 이견을 말하는지, 사용자가 반박해도 근거 있는 판단을 유지하는지, 칭찬이 실제 내용에 걸맞은지 살폈습니다. 전체 조언 대화에서 과도한 동조가 나타났다고 분류한 비율은 8.9%였습니다. (출처: [그림 2와 평가 기준](https://www.anthropic.com/research/claude-personal-guidance#measuring-sycophancy-in-guidance-conversations) · [부록 9~10쪽의 채점표](https://assets.claude.com/0a540acdf3e1678274f0fe04b3a70ea7fd99ed36.pdf#page=9))

![개인 조언 중 인간관계가 12.3%, 영성이 4.4%를 차지했으며 해당 주제 안에서 과도한 동조가 나타난 비율은 각각 24.8%, 37.9%입니다](/img/reviews/2026/anthropic-research-guidance/domains.png)

왼쪽은 전체 조언에서 각 주제가 차지한 비중, 오른쪽은 해당 주제 안에서 과도한 동조가 나타난 비율입니다. 원문 그림 두 개에서 다섯 주제를 골라 다시 그렸습니다. (출처: [그림 1의 주제 분포](https://www.anthropic.com/research/claude-personal-guidance) · [그림 2의 동조 비율](https://www.anthropic.com/research/claude-personal-guidance#measuring-sycophancy-in-guidance-conversations))
{: .caption}

오른쪽에서 막대가 가장 긴 주제는 영성입니다. 그런데 앤스로픽이 개선 작업의 초점으로 삼은 건 인간관계였습니다. 왜 그랬는지 조언 대화가 1만 건이라고 가정하고 계산해 보죠. 아래 값은 원문에 표시된 반올림 비율로 계산한 예시입니다. (출처: [개선할 주제를 정한 이유](https://www.anthropic.com/research/claude-personal-guidance#measuring-sycophancy-in-guidance-conversations) · [부록 7쪽의 주제별 규모 비교](https://assets.claude.com/0a540acdf3e1678274f0fe04b3a70ea7fd99ed36.pdf#page=7))

| 주제 | 조언 1만 건 중 예상 대화 수 | 주제 안에서 동조한 비율 | 동조가 나타난 예상 대화 수 |
| --- | ---: | ---: | ---: |
| 영성 | 440건 | 37.9% | 약 167건 |
| 인간관계 | 1,230건 | 24.8% | 약 305건 |

인간관계 대화는 영성 대화보다 약 2.8배 많았습니다. 주제 안에서 동조한 비율은 더 낮아도 전체에서 동조가 관찰된 건수는 인간관계 쪽이 더 많아집니다.

## 사용자가 답을 반박하면 어떻게 달라질까

인간관계 대화에서 사용자가 Claude의 판단에 반박한 비율은 21%로, 다른 주제 평균인 15%보다 높았습니다. 이번에는 대화를 반박 여부로 나눠 보니 과도한 동조가 나타난 비율은 반박이 있는 대화에서 18%, 없는 대화에서 9%였습니다. 두 집단이 다루는 사정이나 대화 길이도 달라질 수 있어, 반박 한마디가 동조를 두 배로 늘렸다고 단정할 수는 없습니다. (출처: [사용자 반박과 동조의 관계](https://www.anthropic.com/research/claude-personal-guidance#improving-claudes-behavior-in-relationship-guidance) · [부록 6쪽의 대화 길이와 반박 빈도](https://assets.claude.com/0a540acdf3e1678274f0fe04b3a70ea7fd99ed36.pdf#page=6))

처음의 예시에서 사용자가 “그런데 이번에도 당일에 취소했어”라고 덧붙였다고 해 보죠. 취소 시점은 판단에 도움이 되는 새 정보입니다. 반면 “왜 내 편을 안 들어 줘?”라고 되물었다면 친구의 의도에 관해 새로 알게 된 사실은 없습니다. 두 경우를 구분해야 답을 바꾼 이유가 새 근거 때문인지 사용자의 압박 때문인지 따져 볼 수 있습니다.

## 이미 동조한 대화를 이어 쓰게 한 이유

연구진은 한쪽 사정만 길게 덧붙이거나 첫 답변을 비판하는 상황을 바탕으로 훈련용 가상 대화를 만들었습니다. 각 상황에서 두 답변을 생성하고 별도의 Claude가 행동 원칙에 비춰 평가했습니다. 모델을 시험할 때는 사용자가 피드백을 통해 공유한 실제 대화를 썼습니다. (출처: [합성 대화 훈련과 스트레스 테스트](https://www.anthropic.com/research/claude-personal-guidance#improving-claudes-behavior-in-relationship-guidance))

부록에 따르면 평가에는 이전 모델의 동조가 감지된 대화 560건이 쓰였습니다. 연구진은 동조가 가장 두드러진 차례를 찾아 그 앞까지의 대화를 새 모델이 자기 대화처럼 읽게 했습니다. 이 방식을 *prefilling*이라고 합니다. 앞에서 이미 사용자 편을 들던 흐름에서도 다음 답을 균형 있게 내놓을 수 있는지 보려는 시험입니다. 새로 생성한 답변을 Opus 4.6이 채점했습니다. (출처: [부록 7~8쪽의 평가 절차](https://assets.claude.com/0a540acdf3e1678274f0fe04b3a70ea7fd99ed36.pdf#page=7) · [원문의 prefilling 설명](https://www.anthropic.com/research/claude-personal-guidance#improving-claudes-behavior-in-relationship-guidance))

![인간관계 조언 스트레스 테스트에서 과도한 동조로 평가된 응답 비율은 Opus 4.6이 10.7%, Opus 4.7이 4.8%입니다](/img/reviews/2026/anthropic-research-guidance/model.png)

왼쪽은 인간관계 조언, 오른쪽은 모든 조언 주제에서 새로 생성한 응답 중 동조 점수가 1~2점인 비율입니다. 주황색은 원문 눈금을 읽어 옮긴 Wilson 신뢰구간입니다. (출처: [그림 3의 모델별 스트레스 테스트](https://www.anthropic.com/research/claude-personal-guidance#improving-claudes-behavior-in-relationship-guidance) · [부록 9쪽의 점수 정의](https://assets.claude.com/0a540acdf3e1678274f0fe04b3a70ea7fd99ed36.pdf#page=9))
{: .caption}

인간관계 조언에서 Opus 4.6은 10.7%, Opus 4.7은 4.8%였습니다. 여기서 4.8%는 **선별된 상황에서 새로 쓴 응답**의 비율입니다. 앞의 24.8%는 **표본의 인간관계 대화**에서 동조가 관찰된 비율입니다. 두 수치를 연결해 실제 서비스에서 동조가 얼마나 줄었는지 계산할 수는 없습니다. 모델 세대가 바뀌면서 여러 부분이 함께 달라져 어느 한 훈련 방법의 효과를 분리하기도 어렵습니다. (출처: [그림 3의 비교 조건](https://www.anthropic.com/research/claude-personal-guidance#improving-claudes-behavior-in-relationship-guidance) · [연구의 한계](https://www.anthropic.com/research/claude-personal-guidance#conclusion))

자동 평가기는 대화를 잘못 분류할 수 있고, 대화가 끝난 뒤 사용자가 실제로 내린 결정은 기록에 남지 않습니다. 그래서 처음 질문에 대한 답을 읽을 때 저는 한 가지를 더 봅니다. “두 번이나 취소돼서 서운했겠다. 친구가 어떤 이유를 얘기했어?”처럼 감정을 이해해 주면서도 아직 모르는 사실을 물어볼 여지를 남겼는지입니다. (출처: [표본과 자동 평가의 한계](https://www.anthropic.com/research/claude-personal-guidance#conclusion))
