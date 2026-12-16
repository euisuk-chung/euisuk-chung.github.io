---
type: "Blog Post"
title: "[Anthropic][Interpretability] (25.03.27) AI는 시를 쓸 때 마지막 단어부터 고를까"
description: "Anthropic이 Claude 3.5 Haiku의 시 쓰기, 덧셈, 지리 문제에서 중간 계산을 추적하고 내부 신호를 바꿔 가설을 검증한 과정을 살펴본다."
date: "2025-03-27"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/tracing-thoughts-language-model"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T09:37:02+09:00"
sources:
  - id: "article-90b997b2-a0bc-4f40-adfa-98343f1edbe3"
    resource: "https://www.anthropic.com/research/tracing-thoughts-language-model"
    title: "Tracing the thoughts of a large language model"
    last_modified: "2026-10-20T15:26:42Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-tracing/cover.jpg"
---

영어로 두 줄짜리 시를 쓴다고 해 보자. 첫 줄에서는 당근을 보고 얼른 집어 드는 장면을 그렸다. 마지막 두 단어는 `grab it`이다. 이제 둘째 줄을 어떻게 끝내면 좋을까?

토끼를 뜻하는 `rabbit`이 떠오른다면 그럴듯한 이유가 두 가지 있다. 당근과 잘 어울리고, 소리도 첫 줄 끝과 비슷하다. 그런데 토끼를 먼저 떠올리고 거기에 맞춰 문장을 만들었을까? 아니면 배고픈 동물 얘기를 쓰다 보니 마침 토끼가 떠올랐을까? 다 쓴 시만 읽어서는 알기 어렵다. (출처: [Anthropic의 두 줄 시 실험](https://www.anthropic.com/research/tracing-thoughts-language-model#does-claude-plan-its-rhymes))

Anthropic 연구진은 처음에 Claude가 둘째 줄 끝에 가서야 뜻과 운율을 함께 맞출 거라고 예상했다. 그런데 Claude 3.5 Haiku의 계산을 거슬러 올라가 보니 **둘째 줄을 시작하기 직전, 줄바꿈 위치에 이미 마지막 단어 후보와 관련된 신호가 있었다.** 더 흥미로운 건 그 신호를 바꾸자 마지막 단어에 이르는 문장까지 달라졌다는 점이다. (출처: [연구진의 초기 가설](https://www.anthropic.com/research/tracing-thoughts-language-model#does-claude-plan-its-rhymes) · [논문의 시 쓰기 분석](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-poems))

## 마지막 단어에서 줄바꿈까지 거슬러 가기

이 연구에서 특징(feature)은 특정 입력에 반응하는 모델 내부의 계산 패턴을 가리킨다. 연구진은 여러 문맥에서 어떤 특징이 강하게 반응하는지 보고 토끼, 운율 같은 이름을 붙였다. 모델에 처음부터 ‘토끼’라고 적힌 칸이 있는 셈은 아니다. 이름은 관찰한 패턴에 대한 연구진의 해석이다. (출처: [사례 논문의 분석 방법](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#method-overview) · [방법론 논문의 특징 해석](https://transformer-circuits.pub/2025/attribution-graphs/methods.html#graphs-tutorial-features))

연구진은 원래 모델의 신경망 중 일부가 하는 계산을 사람이 해석하기 쉬운 특징들의 조합으로 근사했다. 여러 층에 걸쳐 이 역할을 하는 구성 요소를 cross-layer transcoder라고 부른다. 특정 입력에서 최종 출력에 어떤 특징이 얼마나 기여했는지 연결해 그린 것이 기여도 그래프(attribution graph)다. 이 그래프에서 마지막 단어 쪽부터 출발해 앞선 위치에 있던 단서를 찾을 수 있다. (출처: [대체 모델의 구성](https://transformer-circuits.pub/2025/attribution-graphs/methods.html#building-replacement) · [그래프를 만드는 절차](https://transformer-circuits.pub/2025/attribution-graphs/methods.html#graphs-constructing))

첫 줄 마지막의 `it`과 비슷한 소리에 반응하는 특징에서 출발한 경로가 줄바꿈 위치에서 `rabbit`과 `habit` 같은 후보로 이어졌다. 여기서 ‘계획’이라는 말의 범위가 중요하다. **끝에 올 후보가 앞부분의 표현에 영향을 미쳤는지**가 이 실험의 질문이다. 여러 후보가 보였으니 한 단어가 이미 확정됐다고 보기엔 이르다. (출처: [운율과 마지막 단어 후보의 연결](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-planned-words))

## 토끼를 약하게 만들면 습관이 남는다

당근을 읽었으니 토끼 관련 신호가 나타나는 것 자체는 놀랍지 않다. 둘째 줄을 만드는 데 이 신호가 실제로 쓰였는지 알아보려면 신호를 바꿔 볼 필요가 있다. 연구진은 첫 줄을 고정하고 줄바꿈 위치에서 특정 특징의 활성값을 조절한 뒤 둘째 줄을 다시 생성했다. (출처: [원문의 개입 실험](https://www.anthropic.com/research/tracing-thoughts-language-model#does-claude-plan-its-rhymes) · [방법론 논문의 개입 절차](https://transformer-circuits.pub/2025/attribution-graphs/methods.html#graphs-interventions))

![개입이 없을 때는 rabbit, 토끼 특징을 억제하면 habit, 녹색 특징을 주입하면 green으로 끝난 세 가지 시 예시]({{site.baseurl}}/img/reviews/2025/anthropic-research-tracing/rhyme.png)

첫 줄 뒤의 신호를 바꿨을 때 나온 둘째 줄 세 개를 의미와 끝 단어로 나눠 표시했다. (출처: [Anthropic의 운율 실험 그림 재구성](https://www.anthropic.com/research/tracing-thoughts-language-model#does-claude-plan-its-rhymes))
{: .caption}

처음에는 굶주린 토끼에 허기를 빗댔다. 토끼 신호를 약하게 하자 허기를 떨치기 힘든 습관으로 표현했다. 둘 다 첫 줄과 운이 맞는다. 반면 다른 시에서 찾은 녹색 관련 특징을 주입한 예에서는 정원 얘기가 나오더니 `green`으로 끝났다. 당근을 정원에서 가져온다는 의미는 이어지지만 첫 줄과의 운은 깨졌다. (출처: [세 조건의 실제 출력](https://www.anthropic.com/research/tracing-thoughts-language-model#does-claude-plan-its-rhymes) · [녹색 특징을 찾은 방법](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-poem-location))

연구진은 문장 중간의 비교 표현인 `like`에 대해서도 같은 분석을 했다. 토끼 후보와 연결된 특징이 비유를 이끄는 표현에도 기여했다. 토끼 신호를 줄였을 때는 습관이라는 말에 어울리는 표현으로 바뀌었다. 마지막 단어만 바꿔 끼웠다면 설명하기 어려운 대목이다. (출처: [중간 단어에 미친 영향](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-planned-intermediate))

| 논문에서 확인한 질문 | 관찰한 결과 |
| --- | --- |
| 개입하는 위치를 옮기면 어떻게 될까? | 같은 시에서 위치를 바꿔 본 실험에서는 줄바꿈 위치에서 개입했을 때만 끝 단어에 영향이 나타났다. |
| 다른 시에서도 같은 효과가 나타날까? | 무작위로 뽑은 시 25편에 토끼와 녹색 관련 특징을 주입한 실험에서, 개입 사례의 70%가 주입한 단어로 끝났다. |

여기서 70%는 연구진이 특정 단어를 유도했을 때 그 단어로 끝난 비율이다. Claude가 평소에 쓰는 시 가운데 70%는 끝을 미리 정한다는 뜻으로 읽으면 분모가 달라진다. (출처: [개입 위치 비교](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-poem-location) · [25편을 대상으로 한 후속 실험](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-planned-structure))

## 덧셈을 푼 방법과 설명한 방법

이번에는 Claude에게 `36 + 59`의 답만 짧게 쓰게 했다. 답은 95였다. 나중에 어떻게 풀었냐고 물으니 일의 자리에서 6과 9를 더하고, 1을 십의 자리로 올렸다고 설명했다. 종이에 적어 보면 맞는 풀이다. 그런데 앞서 답을 만들 때도 이 순서로 계산했을까? (출처: [덧셈 질문과 후속 답변](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-addition))

![36과 59의 합을 대략 88에서 97 사이로 좁히는 경로와 일의 자리가 5라는 경로가 95에 기여하는 도식]({{site.baseurl}}/img/reviews/2025/anthropic-research-tracing/math.png)

덧셈 그래프에서 합의 대략적인 범위와 끝자리를 나타내는 두 경로를 추렸다. (출처: [Anthropic의 암산 그림 재구성](https://www.anthropic.com/research/tracing-thoughts-language-model#mental-math))
{: .caption}

한 경로는 대략적인 크기를 다뤘다. 원문 그림에는 합이 88에서 97 사이일 때 반응하는 특징이 표시돼 있다. 다른 경로는 두 수가 각각 6과 9로 끝난다는 사실을 이용해 합의 일의 자리가 5라는 정보를 전달했다. 88에서 97 사이의 정수 중 끝이 5인 수를 찾아보면 95 하나다. 이 계산은 두 단서가 어떻게 서로를 보완하는지 보여 준다. 모델이 직접 그 범위의 정수를 하나씩 훑었다고 해석할 근거는 없다. (출처: [암산 그래프의 두 경로](https://www.anthropic.com/research/tracing-thoughts-language-model#mental-math) · [논문의 두 자리 수 덧셈 분석](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-addition))

## 답에 쓰지 않은 중간 단계를 확인하는 법

댈러스가 있는 주의 주도를 물으면 Claude는 오스틴이라고 답한다. 이 짧은 답에는 텍사스라는 단어가 없다. 연구진은 댈러스와 오스틴 사이에서 텍사스 관련 특징을 찾은 뒤, 오클랜드를 넣은 별도 질문에서 캘리포니아 관련 특징을 찾았다. 원래 질문은 그대로 두고 텍사스 쪽을 약화하면서 캘리포니아 쪽을 강화하자 답이 새크라멘토로 바뀌었다. 질문 문구에 없는 중간 정보가 결과에 기여했다는 증거다. (출처: [두 단계 추론의 원문 도식](https://www.anthropic.com/research/tracing-thoughts-language-model#multi-step-reasoning) · [주 이름에 해당하는 특징을 바꾼 실험](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-tracing-swap))

이 방법에도 빈칸이 남는다. 연구진은 특정 입력에서 원래 모델이 보인 어텐션 패턴을 고정한 채 그래프를 만들었다. 대체 모델과 원래 모델의 계산이 어긋나는 부분은 오차 노드로 남겼다. 그래서 그래프에서 찾지 못한 경로까지 없다고 단정하기는 어렵다. (출처: [대체 모델의 오차](https://transformer-circuits.pub/2025/attribution-graphs/methods.html#building-local-replacement) · [어텐션을 고정한 분석의 한계](https://transformer-circuits.pub/2025/attribution-graphs/methods.html#limitations-attention))

처음의 두 줄 시로 돌아가면, 토끼가 일찍 떠올랐다는 관찰보다 더 많은 걸 알려 주는 건 중간의 비유가 달라진 장면이다. 줄바꿈에서 끝 단어 후보를 건드렸더니 그 단어를 쓰기도 전에 문장이 달라졌다. 적어도 이 시에서 Claude가 다음 단어를 하나씩 쓰는 동안, 몇 단어 뒤에 올 후보가 지금 쓸 표현에 영향을 주고 있었다. (출처: [논문의 시 쓰기 분석](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-poems) · [연구 개요](https://www.anthropic.com/research/tracing-thoughts-language-model) · [Anthropic Research 원문](https://www.anthropic.com/research/tracing-thoughts-language-model))
