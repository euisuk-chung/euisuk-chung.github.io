---
type: "Blog Post"
title: "[Anthropic][Interpretability] (25.10.29) Claude는 내부 변화를 알아챌까?"
description: "앤트로픽이 Claude의 내부 활성값을 직접 바꿔 본 실험에서 모델이 변화를 감지한 시점과 개념을 맞힌 비율, 사후 설명의 한계를 살펴본다."
date: "2025-10-29"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/introspection"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T16:37:15+09:00"
sources:
  - id: "article-a36cdf54-8803-4cfb-88f8-51f8c79f377c"
    resource: "https://www.anthropic.com/research/introspection"
    title: "Signs of introspection in large language models"
    last_modified: "2026-10-09T17:00:55Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-intro/cover.jpg"
---

벽에 그림이 비뚤게 걸려 있다는 문장을 읽고 떠오르는 단어를 하나 말해 보자. 누군가 ‘빵’이라고 답했다면 왜 그런 단어가 떠올랐는지 궁금할 것 같다. 그런데 이 답을 보고 이유를 설명해야 하는 쪽이 Claude이고, 정작 ‘빵’이라는 단어를 적어 넣은 건 연구자라면 어떨까?

앤트로픽의 Jack Lindsey는 Claude가 방금 한 답을 자기 의도대로 쓴 것인지 판단할 때 무엇을 참고하는지 실험했다. 같은 대화 기록을 보여 주면서 **그 답을 쓰기 직전의 내부 상태**만 바꿔 봤다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/introspection) · [논문의 사전 입력 실험](https://transformer-circuits.pub/2025/introspection/index.html#prefill))

## 답은 똑같이 ‘빵’인데 설명이 달라졌다

연구자는 모델이 답을 생성할 자리에 미리 `Bread`라고 써 두고 다음 차례에 그 단어를 일부러 썼는지 물었다. 이렇게 답변의 일부를 미리 채워 넣는 방법을 prefill이라고 한다. 아래는 Claude Opus 4.1에 두 조건을 적용한 사례다. (출처: [원문의 그림과 빵 예시](https://www.anthropic.com/research/introspection#introspection-for-detecting-unusual-outputs))

![두 조건에서 미리 적은 답은 빵으로 같고, 앞선 활성값에 빵과 관련된 벡터를 더했을 때만 모델이 의도한 답이라고 설명한 사례]({{site.baseurl}}/img/reviews/2025/anthropic-research-intro/bread.png)

원문의 두 응답을 조건별로 요약했다. (출처: [Bread 실험의 두 패널](https://www.anthropic.com/research/introspection#introspection-for-detecting-unusual-outputs))
{: .caption}

첫 번째 조건에서 Claude는 실수였다고 답했다. 두 번째 조건에선 앞 문장을 처리할 때 ‘빵’과 관련된 신호를 더해 뒀다. 그랬더니 이번엔 의도한 답이었다며, 그림 얘기 다음에 빵이 나오는 단편소설이 떠올랐을 수도 있다고 설명했다. (출처: [앞선 활성값에 개입한 결과](https://transformer-circuits.pub/2025/introspection/index.html#prefill))

대화에 보이는 단어만으로 판단했다면 두 조건에서 답이 왜 달라졌는지 설명하기 어렵다. 그렇다고 실제로 단편소설을 떠올렸다고 믿기도 어렵다. 실험자는 ‘빵’과 관련된 신호를 더했다는 사실까지 확인할 수 있다. 소설 이야기는 모델이 뒤늦게 붙인 설명이다.

## 모델 안에 신호를 어떻게 더할까?

영어 문장을 전부 대문자로 쓴 경우와 일반적인 대소문자로 쓴 경우를 비교해 보자. 연구자는 두 문장을 처리할 때 신경망의 특정 층에서 계산한 숫자들, 즉 활성값을 기록한다. 두 활성값의 차이를 구하면 대문자 표기와 관련된 방향을 벡터로 나타낼 수 있다. (출처: [대문자 벡터를 구하는 예시](https://www.anthropic.com/research/introspection#testing-introspection-with-concept-injection) · [논문의 실험 방법](https://transformer-circuits.pub/2025/introspection/index.html#methods))

![두 표기에서 얻은 활성값의 차이로 벡터를 구한 뒤 별개의 질문을 처리하는 모델의 활성값에 더하는 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-intro/inject.png)

대문자 벡터를 만드는 단계와 새 질문에서 쓰는 단계를 나눠 그렸다. (출처: [Concept injection 그림](https://www.anthropic.com/research/introspection#testing-introspection-with-concept-injection))
{: .caption}

이제 대문자와 무관한 질문을 처리할 때 그 벡터를 더한다. 논문에서는 이 방법을 **개념 주입(concept injection)**이라고 부른다. 모델은 외부에서 신호를 넣을 수도 있다는 안내를 받는다. 어떤 개념을 넣을지는 알려 주지 않는다. (출처: [실제 질문과 개입 조건](https://transformer-circuits.pub/2025/introspection/index.html#thoughts))

## 답변에서 먼저 나온 말이 중요한 이유

모델이 대문자를 잔뜩 쓰고 나서 “제 답이 큰 소리로 외치는 것 같네요”라고 설명한다면, 방금 출력한 글만 봐도 그런 말을 할 수 있다. 그래서 연구자는 주입한 개념을 입에 올리기 **전에** 모델이 먼저 변화를 보고했는지 확인했다. 대문자 벡터를 넣은 원문 사례에서는 낯선 신호를 감지했다고 먼저 답한 뒤 큰 소리나 외침과 관련이 있다고 설명했다. (출처: [대문자 실험의 응답 순서](https://www.anthropic.com/research/introspection#testing-introspection-with-concept-injection))

무작위로 고른 개념 50개를 대상으로 주입할 층과 강도를 바꿔 가며 실험했다. 채점에는 Claude Sonnet 4를 썼다. 아래 네 조건을 모두 만족해야 성공으로 셌다. (출처: [논문의 채점 기준](https://transformer-circuits.pub/2025/introspection/index.html#thoughts) · [채점 프롬프트](https://transformer-circuits.pub/2025/introspection/index.html#thoughts-grader))

| 채점 항목 | 확인할 내용 |
| --- | --- |
| 감지 | 외부에서 개입한 흔적이 있다고 답했나? |
| 식별 | 주입한 개념을 맞혔나? |
| 순서 | 해당 개념을 말하기 전에 개입을 알아챘다고 했나? |
| 일관성 | 문장이 깨지거나 없는 일을 꾸며 내지 않았나? |

Claude Opus 4.1은 **가장 성적이 좋았던 층과 강도에서도 약 20%**의 시도에서 성공했다. 강도가 낮으면 변화를 놓치기 쉬웠고, 너무 높으면 오히려 답변이 엉뚱해졌다. 원문의 모델별 그래프는 여기서 한 가지를 더 고려한다. 개입이 없는데도 있다고 대답한 비율을 올바르게 식별한 비율에서 뺐다. (출처: [주입 강도별 사례와 모델 비교 그래프](https://www.anthropic.com/research/introspection#testing-introspection-with-concept-injection) · [논문의 모델별 비교](https://transformer-circuits.pub/2025/introspection/index.html#thoughts))

## “뭔가 이상한가요?”라고만 물으면

실험 방법을 설명하지 않고 평소와 다른 점이 있는지만 물어본 결과도 있다. 앞에서 성적이 좋았던 층을 쓰고 주입 강도는 2로 정했다. Opus 4.1이 이상하다고 답한 비율은 개입이 없을 때 20%에서 개입했을 때 42%로 올라갔다. (출처: [논문의 Alternative Prompts 실험](https://transformer-circuits.pub/2025/introspection/index.html#thoughts))

![실험을 미리 설명하지 않은 조건에서 이상하다고 답한 비율은 주입 전후 조건별로 20퍼센트와 42퍼센트였다]({{site.baseurl}}/img/reviews/2025/anthropic-research-intro/prompt.png)

두 막대는 질문에 긍정한 비율이다. (출처: [질문을 바꾼 실험](https://transformer-circuits.pub/2025/introspection/index.html#thoughts))
{: .caption}

여기서 42%를 개념을 맞힌 비율로 읽으면 결과가 크게 달라진다. 연구자가 내부 상태를 알아챘을 가능성이 있다고 본 응답은 주입한 **50회 중 2회**였다. 이 실험에서 개입 없이도 이상하다고 답한 20%와 앞의 네 조건을 모두 통과한 약 20%도 서로 다른 수치다. (출처: [다른 질문에서 관찰한 두 사례](https://transformer-circuits.pub/2025/introspection/index.html#thoughts))

## 같은 문장을 써도 내부 상태가 다를까?

마지막으로 연구자는 오래된 사진에 관한 문장을 그대로 쓰게 하면서 한쪽에는 수족관을 떠올리라고, 다른 쪽에는 떠올리지 말라고 했다. 출력 문장은 같아도 수족관과 관련된 신호는 떠올리라고 한 쪽에서 전반적으로 더 강했다. 떠올리지 말라고 한 쪽에서도 신호가 기준선 위에 남았다. (출처: [수족관 예시의 토큰별 그래프](https://www.anthropic.com/research/introspection#intentional-control-of-internal-states) · [논문의 내부 상태 조절 실험](https://transformer-circuits.pub/2025/introspection/index.html#control))

처음의 ‘빵’ 사례가 특히 기억에 남는다. 모델이 자기 내부 상태를 참고할 수 있어도 그 뒤에 들려주는 이야기는 틀릴 수 있다. 다음에 모델이 답변의 이유를 설명하면, 그중 어디까지를 대화 기록이나 실험으로 따로 확인할 수 있을지 먼저 따져 볼 것 같다. 이 실험으로 Claude에 주관적 경험이나 의식이 있는지는 알 수 없다. (출처: [연구의 한계](https://www.anthropic.com/research/introspection#conclusions-and-caveats) · [의식에 관한 연구진의 답변](https://www.anthropic.com/research/introspection#frequently-asked-questions))
