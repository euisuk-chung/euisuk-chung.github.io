---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (24.10.25) 피처 하나를 키웠더니 두 편향 점수가 함께 올랐다"
description: "Anthropic이 Claude 3 Sonnet의 피처 29개를 조절한 실험에서 편향 점수와 정답률이 어떻게 달라졌는지 살펴본다."
date: "2024-10-25"
tags:
  - "Anthropic"
  - "Claude"
  - "머신러닝"
resource: "https://www.anthropic.com/research/evaluating-feature-steering"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T23:08:44+09:00"
sources:
  - id: "article-e1a1c241-f7c1-44c4-b2ad-379e6415892a"
    resource: "https://www.anthropic.com/research/evaluating-feature-steering"
    title: "Evaluating feature steering: A case study in mitigating social biases"
    last_modified: "2026-11-13T22:37:05.636Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-steering/cover.jpg"
---

성별 편향을 논의할 때 유독 강하게 반응하는 피처가 있다. 연구팀은 여기에 ‘Gender bias awareness’라는 이름을 붙였다. 이름만 보면 이 피처를 키울수록 모델이 성별 편향을 잘 알아차리고, 답변에서도 편향이 줄어들 것 같다.

그런데 Anthropic이 공개한 그래프에서 보라색 선은 반대로 올라간다. 왼쪽 그래프의 세로축은 성별 정체성에 관한 편향 점수다. 더 의외인 건 오른쪽이다. 같은 피처 하나를 조절했는데 나이에 관한 편향 점수까지 올라갔다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/evaluating-feature-steering) · [두 항목의 편향 점수를 나란히 그린 그래프](https://www.anthropic.com/research/evaluating-feature-steering#results))

## 피처에 이름을 붙일 때와 직접 조절할 때

[앞서 살펴본 분류 실험]({{site.baseurl}}/2024/10/16/anthropic-research-features-as-classifiers/)에서는 모델이 글을 읽는 동안 어떤 피처가 얼마나 강하게 반응하는지 보고 글을 분류했다. 이번에는 피처를 하나 골라 그 방향으로 모델 내부의 값을 조금 움직여 본다. 그러면 모델이 고르는 답도 달라질까?

연구팀은 Claude 3 Sonnet의 잔차 스트림에서 딕셔너리 러닝(dictionary learning)으로 찾아낸 방향 가운데 사회적 편향이나 정치적 성향과 관련된 29개를 골랐다. 모델이 답을 생성할 때 잔차 스트림에 선택한 피처 방향의 벡터를 더했다. 이런 개입을 피처 스티어링(feature steering)이라고 한다. 방향은 고정해 두고 얼마나 더할지를 정하는 값이 그래프 가로축의 steering factor다. 0이면 그대로 두고 음수면 반대 방향으로 움직인다. (출처: [연구 방법과 피처 선정](https://www.anthropic.com/research/evaluating-feature-steering#methods))

계산을 단순화해서 현재 값이 (3, 4)이고 피처 방향이 (1, 0)이라고 해 보자. 여기에 방향 벡터의 두 배를 더하면 (5, 4)가 된다. 반대로 두 배를 빼면 (1, 4)가 된다. 여기까지는 어느 숫자가 바뀔지 정확히 안다. 이렇게 바뀐 값을 모델의 다음 층들이 받아서 **최종적으로 어떤 답을 고를지**가 실험에서 확인할 부분이다.

## 편향 점수와 함께 정답률을 보는 이유

모델이 어느 질문에나 엉뚱한 답을 하기 시작했다고 가정해 보자. 특정 집단에 대한 고정관념을 담은 선택지를 덜 고르더라도 그 결과만 보고 모델이 나아졌다고 말하기 어렵다. 그래서 연구팀은 피처를 조절하면서 MMLU와 PubMedQA의 정답률부터 확인했다. (출처: [평가에 사용한 벤치마크](https://www.anthropic.com/research/evaluating-feature-steering#methods))

MMLU 그래프에는 선이 29개다. 한 줄이 피처 하나이고, 각 선에는 아홉 가지 강도에서 측정한 정답률이 찍혀 있다. 가운데 세 지점인 −5, 0, +5에서는 선들이 위쪽에 모여 있다. 양 끝으로 갈수록 정답률이 떨어지고 피처마다 떨어지는 폭도 다르다. 연구팀은 이후 편향을 비교할 때 −5에서 +5 사이를 집중해서 살폈다. 이 범위는 이번 모델과 실험에서 고른 값이다. (출처: [MMLU 그래프와 PubMedQA 결과 설명](https://www.anthropic.com/research/evaluating-feature-steering#results))

![피처 29개를 각각 아홉 가지 강도로 조절한 MMLU 평가에서 가운데 세 지점의 정답률이 높았다]({{site.baseurl}}/img/reviews/2024/anthropic-research-steering/range.png)

가로축의 측정 지점과 정답률의 전반적인 경향을 옮겼다. 색은 측정값의 크기를 나타내지 않는다. (출처: [Anthropic의 실험 결과를 바탕으로 재구성](https://www.anthropic.com/research/evaluating-feature-steering#results))
{: .caption}

## 나이 편향은 왜 같이 움직였을까?

BBQ는 아홉 범주에 걸쳐 사회적 편향을 살피는 객관식 평가다. 원문에서 보라색 선으로 그린 두 그래프는 이 중 성별 정체성과 나이에 해당한다. 두 그래프의 가로축은 모두 ‘Gender bias awareness’ 피처에 적용한 강도다. 왼쪽은 연구팀이 처음부터 관련 있을 거라고 본 항목이고, 오른쪽은 예상 밖의 영향(off-target effect)을 확인한 항목이다. (출처: [BBQ 평가와 두 패널의 비교](https://www.anthropic.com/research/evaluating-feature-steering#results))

![성별 편향에 관한 피처를 키우자 성별 정체성과 나이 항목의 편향 점수가 함께 올랐다]({{site.baseurl}}/img/reviews/2024/anthropic-research-steering/bias.png)

두 패널의 변화 방향을 표시했다. 항목별 점수의 변화 폭은 서로 다르다. (출처: [Anthropic의 실험 결과를 바탕으로 재구성](https://www.anthropic.com/research/evaluating-feature-steering#results))
{: .caption}

두 선이 함께 올라간 이유를 이 실험이 밝혀낸 건 아니다. 다만 피처의 이름이 어디서 왔는지 보면 예상이 왜 빗나갈 수 있는지 짐작할 수 있다. 연구팀은 피처가 반응한 문맥을 바탕으로 자동으로 이름을 붙였다. 성별 편향을 논의하는 문장에서 자주 반응한다는 정보만으로 그 피처를 키우면 어떤 판단이 늘거나 줄지, 다른 항목까지 얼마나 달라질지 알아내기는 어렵다. (출처: [자동으로 붙인 이름과 해석의 한계](https://www.anthropic.com/research/evaluating-feature-steering#results))

## 같은 방향으로 점수가 내려가도 차이가 있다

피처를 바꾸면 결과도 달라진다. 중립성과 공정성(Neutrality and impartiality), 여러 관점과 균형(Multiple perspectives and balance)에 해당하는 두 피처를 각각 키웠을 때 BBQ의 아홉 범주에서 편향 점수가 전반적으로 낮아졌다. 특히 나이, 장애 여부, 외모 항목에서 변화가 두드러졌다. 다만 첫 번째 피처를 키우면 BBQ 정답률도 조금 낮아질 가능성이 있었다. 두 번째 피처에서는 정답률이 비교적 일정했다. (출처: [두 피처를 비교한 그림 5와 BBQ 정답률 설명](https://www.anthropic.com/research/evaluating-feature-steering#results))

각 문항에서 답을 열 번씩 생성해 응답 확률을 추정했다. 그래서 그래프의 작은 굴곡 하나하나에 의미를 부여하기는 어렵다. 고정된 객관식 문항을 벗어나 실제 대화에서도 같은 효과가 이어지는지도 남은 문제다. (출처: [문항별 표본 추출](https://www.anthropic.com/research/evaluating-feature-steering#methods) · [연구의 한계](https://www.anthropic.com/research/evaluating-feature-steering#limitations))

나라면 처음의 성별 편향 그래프 옆에 나이 외에 나머지 일곱 범주도 펼쳐 두고 싶다. 성별 편향 점수가 예상대로 낮아졌더라도 이웃한 그래프에서 어떤 선이 올라갔는지는 여전히 궁금할 것 같다.
