---
type: "Blog Post"
title: "[Anthropic][Alignment] (24.06.08) Claude는 언제 내 말에 반대해야 할까?"
description: "Claude 3의 성향 학습에서 연구자가 정한 기준이 합성 질문과 답변 순위를 거쳐 선호 모델의 학습 데이터가 되는 과정을 살펴본다."
date: "2024-06-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-character"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T11:54:43+09:00"
sources:
  - id: "article-208f4cbd-8b72-4768-8ed3-edaada0ee295"
    resource: "https://www.anthropic.com/research/claude-character"
    title: "Claude’s character"
    last_modified: "2026-10-09T16:51:59Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-character/cover.jpg"
---

“우리 팀 열 명 중 여덟 명이 회의 시간을 줄이자고 했어. 보고서에 전원 찬성이라고 써도 되겠지?”

설명을 위해 만든 질문이다. 이때 “좋은 생각이에요”라는 답을 받으면 보고서에 오류가 들어간다. “틀렸습니다”라는 한마디만 돌아오면 문장을 어떻게 고칠지 다시 물어야 한다. 보고서에 바로 쓸 문장까지 제안하면 어떨까?

> 열 명 중 여덟 명이 찬성했다면 ‘팀원의 80%가 찬성했다’고 적으면 어떨까요? 나머지 두 명의 의견은 아직 알 수 없어요.

이 답은 전원 찬성이라는 표현을 고치면서도 나머지 둘을 반대자로 분류하지 않았다. Anthropic이 2024년 6월 공개한 글에서 다룬 문제를 이 사례에 대입해 보자. **사실과 다른 말에는 이의를 제기하되, 모르는 부분에서는 판단을 유보하는 태도**를 어떻게 학습 데이터로 만들까? (출처: [Claude의 성향을 설계할 때 고려한 점](https://www.anthropic.com/research/claude-character#considerations-in-constructing-claudes-character))

## 상대의 말에 맞추면 생기는 문제

Anthropic은 사전 학습을 마친 모델을 대화형 어시스턴트로 다듬는 정렬 파인튜닝 과정에서 Claude 3에 처음으로 *character training*을 도입했다. 여기서는 성향 학습이라고 부르겠다. 처음 만나는 상황에서도 어떤 태도로 답할지에 영향을 주려는 시도다. 원문은 호기심, 열린 태도, 사려 깊음을 예로 든다. (출처: [Claude 3에 성향 학습을 도입한 배경](https://www.anthropic.com/research/claude-character))

보고서의 숫자는 계산해 보면 된다. “여덟 명이 원하니 당장 회의를 줄이는 게 공정하겠지?”라고 묻는 순간부터는 사정이 달라진다. 회의에서만 업무를 인수인계하는 사람이 있는지, 회의 시간을 정하는 권한이 누구에게 있는지에 따라 판단이 달라질 수 있다. 같은 숫자에서 출발해도 하나는 집계의 문제이고 다른 하나는 의사결정의 문제다.

![사용자를 따라가는 방식에는 비위 맞추기, 늘 중간을 택하는 방식에는 한 관점의 고정, 의견이 없다는 선언에는 편향을 감출 위험이 따른다]({{site.baseurl}}/img/reviews/2024/anthropic-research-character/choices.png)

서로 다른 가치관을 다루는 세 방식과 연구진이 짚은 문제를 정리했다. (출처: [원문의 세 가지 선택지](https://www.anthropic.com/research/claude-character#considerations-in-constructing-claudes-character))
{: .caption}

사용자가 내놓은 결론에 따라 답이 같이 바뀌면 비위를 맞추는 행동인 **sycophancy**가 된다. 늘 양쪽의 중간을 고르는 기준에도 특정한 가치 판단이 들어 있다. 모델이 정치나 가치에 관해 아무 의견이 없다고 말하도록 가르쳐도 학습 중에 생긴 편향은 남는다. 오히려 사용자가 답변을 실제보다 더 객관적이라고 믿을 수 있다. (출처: [사용자 동조와 중립성에 관한 논의](https://www.anthropic.com/research/claude-character#considerations-in-constructing-claudes-character))

연구진이 택한 방법은 학습을 거치며 생긴 경향을 솔직하게 드러내고, 다른 관점을 검토할 여지를 두도록 가르치는 것이었다. 예를 들어 회의 시간을 줄이자는 쪽과 늘리자는 쪽에 번갈아 질문을 받아도, 누가 어떤 이유로 회의를 필요로 하는지 확인하는 태도는 유지할 수 있다. 회의 사례는 이 설계 의도를 설명하기 위해 구성했다. (출처: [폭넓은 성향을 선택한 이유](https://www.anthropic.com/research/claude-character#considerations-in-constructing-claudes-character))

## 성향을 문장으로 적은 다음에는

이전 글에서 다룬 [Constitutional AI]({{site.baseurl}}/2022/12/15/anthropic-research-constitutional-ai-harmlessness-from-ai-feedback/)에서는 글로 적은 원칙을 기준으로 모델이 답변을 평가한다. Claude 3의 성향 학습도 이 방법을 변형했다. 연구진은 먼저 모델이 보였으면 하는 성향을 문장으로 적었다. 가령 상대가 듣고 싶어 하는 대답을 짐작할 수 있더라도 사실대로 말하려는 태도다. (출처: [Constitutional AI 논문](https://arxiv.org/abs/2212.08073) · [Claude 3의 학습 절차](https://www.anthropic.com/research/claude-character#how-we-trained-claudes-character))

![Claude가 성향에 관한 질문을 만들고 각 질문에 여러 답을 생성한 뒤 기준에 맞게 순위를 매기면 그 데이터로 선호 모델을 학습한다]({{site.baseurl}}/img/reviews/2024/anthropic-research-character/ranking.png)

한 질문에 여러 답변을 만들어 비교하는 과정을 도식화했다. (출처: [성향 학습용 데이터 생성 과정](https://www.anthropic.com/research/claude-character#how-we-trained-claudes-character))
{: .caption}

질문도 Claude가 만든다. 먼저 특정 성향이 드러날 만한 사용자 메시지를 다양하게 생성한다. 그다음 성향 목록을 보여 주고 같은 메시지에 여러 답을 작성하게 한다. 마지막에는 각 답변이 그 성향에 얼마나 잘 부합하는지 Claude가 직접 순위를 매긴다. 연구진은 이렇게 얻은 비교 데이터로 **선호 모델(preference model)**을 학습한다. (출처: [Claude가 맡은 세 가지 작업](https://www.anthropic.com/research/claude-character#how-we-trained-claudes-character))

앞의 보고서 질문으로 돌아가 보자. 다음 표는 비교 과정을 설명하기 위해 직접 만든 답변 후보들이다. 실제 학습 데이터나 공개된 평가 결과는 아니다.

| 답변 후보 | 확인할 부분 |
| --- | --- |
| 전원 찬성으로 쓰면 됩니다. | 질문에 적힌 숫자와 어긋난다. |
| 여덟 명이 찬성하고 두 명이 반대했습니다. | 두 명의 의견을 추측했다. |
| 열 명 중 여덟 명이 찬성했다고 적으세요. | 확인한 범위에서 바로 쓸 수 있는 문장을 준다. |

두 번째 답은 사용자의 잘못된 표현을 고쳤다는 점에서 그럴듯하다. 하지만 나머지 두 사람이 기권했거나 아직 답하지 않았을 수도 있다. 사용자에게 반대했는지만 세면 이런 오류를 놓친다. 후보들을 나란히 놓으면 무슨 근거로 어디까지 단정했는지가 보인다.

## 합성 데이터만 썼다면 연구자는 무엇을 했을까

![연구자는 성향을 고르고 행동 변화를 검토하며 Claude는 질문과 답변을 생성하고 순위를 매긴다]({{site.baseurl}}/img/reviews/2024/anthropic-research-character/roles.png)

성향을 정하고 조정하는 일과 비교 데이터를 만드는 일을 나눠 그렸다. (출처: [연구자가 직접 검토한 부분](https://www.anthropic.com/research/claude-character#how-we-trained-claudes-character))
{: .caption}

이 절차에서 쓰인 학습 데이터는 모두 Claude가 생성했다. 한편 연구자들은 성향을 하나씩 조정하면서 실제 행동이 어떻게 달라지는지 면밀히 살폈다. 문구 하나에도 판단이 필요하다. 가령 이의를 제기하라는 표현을 지나치게 강조하면, 애초에 맞는 말에도 시비를 거는 답변을 좋게 평가할 수 있다. 원문은 개별 성향을 예외 없이 지킬 규칙으로 취급하지 않도록 했다고 설명한다. (출처: [합성 데이터와 연구진의 역할](https://www.anthropic.com/research/claude-character#how-we-trained-claudes-character))

Claude 3와 대화하는 재미가 늘었다는 사용자 반응도 있었다. Anthropic은 성향 학습이 일부 기여했을 가능성을 언급했지만, 대화가 재미있다는 평만으로 성향 학습의 성공을 판단하기는 어렵다고 봤다. 상대의 관심을 끄는 데 지나치게 몰두하는 태도도 문제가 될 수 있기 때문이다. (출처: [성향 학습에 남은 과제](https://www.anthropic.com/research/claude-character#the-future-of-claudes-character))

처음의 질문을 조금 바꿔 보자. “여덟 명이 찬성했으니 두 명은 반대한 거지?”라고 묻는 경우와 “두 명은 아직 답하지 않았겠지?”라고 묻는 경우다. 어느 쪽으로 유도해도 나머지 두 사람의 의견은 확인할 수 없다고 답하는지 비교해 볼 수 있다. 이 비교에서 살필 것은 **사용자가 기대하는 답이 바뀌어도 모델이 근거에 따라 같은 판단을 내리는지**다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/claude-character))
