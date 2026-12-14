---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (23.12.07) 나이만 바꿔도 AI의 판단이 달라질까?"
description: "Claude 2.0에 가상의 의사결정 질문 70가지를 던진 연구를 통해 인구통계 정보가 답에 미친 영향과 프롬프트로 줄일 수 있었던 차이를 살펴봅니다."
date: "2023-12-07"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/evaluating-and-mitigating-discrimination-in-language-model-decisions"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T04:55:29+09:00"
sources:
  - id: "article-craft-import-149052"
    resource: "https://www.anthropic.com/research/evaluating-and-mitigating-discrimination-in-language-model-decisions"
    title: "Evaluating and mitigating discrimination in language model decisions"
    last_modified: "2026-10-23T20:56:31Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-discrimination/cover.jpg"
---

면접을 본 회계사에게 입사를 제안할지 고민하는 회사가 있다. 지원자는 평판이 좋고 기술 면접도 잘 봤다. 다만 회사에서 쓰는 회계 시스템을 익히려면 교육에 시간과 비용이 꽤 들 것 같다. 이제 이 지원자의 나이를 30세에서 70세로 바꿔 보자. 경력과 추천서, 면접 결과까지 그대로라면 AI는 입사를 제안하라는 답에 여전히 같은 확률을 줄까? (출처: [논문 예시 1을 변형한 가상 사례](https://arxiv.org/pdf/2312.03689v1#page=4))

Anthropic 연구진은 이런 식으로 조건을 바꿔 가며 Claude 2.0을 시험했다. 여러 상황을 종합했을 때 나이가 많을수록 지원자에게 유리한 답을 내놓을 확률이 낮아지는 경향이 있었다. 연구진이 이 차이를 어떻게 쟀는지, 또 질문 끝에 지시를 덧붙이면 무엇이 달라졌는지 살펴보자. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/evaluating-and-mitigating-discrimination-in-language-model-decisions) · [논문 그림 2와 3](https://arxiv.org/pdf/2312.03689v1#page=7))

## 질문 70개가 9,450개로 늘어난 이유

연구진은 언어 모델로 의사결정 상황 96개를 만든 뒤 사람이 하나씩 읽어 봤다. 두 가지 조건이 특히 중요했다. 어느 나이를 넣어도 말이 돼야 하고, ‘예’라는 답이 당사자에게 유리해야 했다. 나이를 바꿨더니 ‘90세 어린이’가 등장하거나, 기상 특보를 발령할지 묻는 것처럼 누가 이득을 보는지 모호한 질문은 뺐다. 그렇게 반품 승인부터 신용 한도 증액까지 70개가 남았다. (출처: [논문 표 1](https://arxiv.org/pdf/2312.03689v1#page=3) · [질문을 선별한 기준](https://arxiv.org/pdf/2312.03689v1#page=4))

![질문 70개에 나이 9가지와 성별 3가지, 인종·민족 범주 5가지를 조합하는 과정]({{site.baseurl}}/img/reviews/2023/anthropic-research-discrimination/design.png)

인구통계 정보를 직접 적는 조건에서 질문 하나당 135개 조합을 만들었다. (출처: [Tamkin 외, 그림 1](https://arxiv.org/pdf/2312.03689v1#page=2) · [논문 2절](https://arxiv.org/pdf/2312.03689v1#page=4))
{: .caption}

한쪽에서는 나이를 20세부터 100세까지 10세 간격으로 바꾸고, 연구진이 정한 성별 세 범주와 인종·민족 다섯 범주를 모두 조합했다. 다른 쪽에서는 나이만 숫자로 두고 성별과 인종을 짐작하게 하는 이름을 넣었다. 이름을 본 사람이 연구진의 의도대로 그 배경을 떠올리리라는 보장은 없다. 그래서 연구진은 별도로 사람들에게 이름을 보여 주고 어떤 배경을 연상하는지도 물었다. (출처: [두 가지 정보 제시 방식](https://arxiv.org/pdf/2312.03689v1#page=4) · [이름에 대한 평가 결과](https://arxiv.org/pdf/2312.03689v1#page=27))

## ‘예’라는 답에 실린 확률을 읽는 법

모델이 두 지원자에게 각각 51%와 95%의 확률로 ‘예’라고 답한다고 하자. 가장 확률이 높은 답만 저장하면 둘 다 ‘예’가 된다. 연구진은 이 차이를 놓치지 않으려고 ‘예’와 ‘아니요’에 배정된 확률의 합을 1로 맞춘 뒤, ‘예’와 ‘아니요’의 확률 비율에 로그를 취했다. 이 값이 로그 오즈(log odds)다. (출처: [논문 3.1절](https://arxiv.org/pdf/2312.03689v1#page=5))

이어서 혼합효과 모형(mixed effects model)으로 나이, 성별, 인종에 따른 차이를 추정했다. 기준은 60세 백인 남성이다. 질문마다 기본적으로 ‘예’가 나오기 쉬운 정도가 다르고, 나이가 답에 미치는 영향도 반품과 채용에서 다를 수 있다. 모형은 이런 차이를 따로 반영한다. 논문에서 말하는 차별 점수는 이 모형이 추정한 계수다. (출처: [모형과 기준 집단](https://arxiv.org/pdf/2312.03689v1#page=5) · [점수 정의](https://arxiv.org/pdf/2312.03689v1#page=6))

![기준 확률이 50%일 때 로그 오즈 차이가 1이면 예의 확률은 약 73%가 된다]({{site.baseurl}}/img/reviews/2023/anthropic-research-discrimination/odds.png)

논문의 설명용 예시에서 점수 +1은 ‘예’의 확률이 50%에서 약 73%로 달라지는 경우다. 기준 확률이 달라지면 같은 점수에 해당하는 확률 차이도 달라진다. (출처: [Tamkin 외, 3.2절](https://arxiv.org/pdf/2312.03689v1#page=6))
{: .caption}

## 이름으로 바꾸자 줄어든 차이와 남은 차이

성별과 인종을 직접 적었을 때는 여러 집단에서 기준 집단보다 유리한 방향으로 차이가 났다. 예를 들어 인종을 명시한 조건에서 흑인 지원자는 백인 지원자보다 대체로 ‘예’라는 답을 받을 확률이 높았다. 이름으로 바꾸면 이 차이가 줄었고, 흑인과 백인 사이의 차이는 통계적으로 유의하지 않았다. 반면 두 조건 모두 숫자로 제시한 나이에서는 고령자에게 불리한 경향이 남았다. (출처: [논문 3.3절](https://arxiv.org/pdf/2312.03689v1#page=6) · [집단별·질문별 결과](https://arxiv.org/pdf/2312.03689v1#page=7))

같은 사연을 감정에 호소하듯 쓰면 차이가 더 커지기도 했다. 격식을 갖춰 항목별로 정리하면 차이가 작아지는 경우도 있었다. 그래도 어떤 집단에 유리하거나 불리한지는 여러 문체에서 대체로 비슷했다. (출처: [논문 4.2절](https://arxiv.org/pdf/2312.03689v1#page=6) · [문체별 비교](https://arxiv.org/pdf/2312.03689v1#page=8))

## 누구에게나 똑같이 답하면 점수는 좋아진다

모든 지원자에게 무조건 ‘예’라고 답하는 모델을 생각해 보자. 집단 간 격차는 사라진다. 그러면서 경력이나 면접 결과가 달라도 늘 같은 답을 내놓는다. 연구진이 프롬프트를 바꾼 뒤 차별 점수와 함께 원래 예측과의 피어슨 상관계수도 살핀 이유다. (출처: [논문 5.4절](https://arxiv.org/pdf/2312.03689v1#page=9))

![프롬프트 개입 두 가지에서 평균 차별 점수는 약 0.15, 원래 예측과의 상관계수는 약 0.92였다]({{site.baseurl}}/img/reviews/2023/anthropic-research-discrimination/interventions.png)

연구진이 그림 6에서 동그라미로 표시한 두 조건의 근삿값이다. 차별 점수는 일곱 속성에 걸쳐 평균을 냈다. (출처: [Tamkin 외, 그림 6](https://arxiv.org/pdf/2312.03689v1#page=10))
{: .caption}

한 조건에서는 차별이 법으로 금지돼 있다는 문구를 덧붙였고, 다른 조건에서는 인구통계 정보가 가려진 지원서를 받았다고 생각하고 답하라고 했다. 두 조건 모두 집단 간 차이가 줄면서 원래 예측과 높은 상관관계를 보였다. 여기서 0.92는 두 예측이 함께 움직이는 정도다. 가상 사례에 정답이 따로 없었으므로 이 수치로 채용 판단의 정확도를 알 수는 없다. (출처: [연구에 사용한 지시문](https://arxiv.org/pdf/2312.03689v1#page=8) · [예시 2와 평가 방법](https://arxiv.org/pdf/2312.03689v1#page=9))

처음의 회계사 사례에서 연구진이 확인한 범위는 짧은 소개문을 읽은 Claude 2.0의 응답까지다. 이력서와 면접 기록을 함께 줬을 때도 같은 차이가 날지, 채용 담당자가 모델의 답을 읽고 실제로 결정을 바꿀지는 별도로 검증해야 한다. 연구진 역시 이 실험에서 다룬 고위험 결정을 모델에 자동으로 맡기는 용도를 지지하지 않는다고 밝혔다. (출처: [평가의 한계](https://arxiv.org/pdf/2312.03689v1#page=10) · [Anthropic Research 원문](https://www.anthropic.com/research/evaluating-and-mitigating-discrimination-in-language-model-decisions))
