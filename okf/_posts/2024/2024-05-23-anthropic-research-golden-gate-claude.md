---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.05.23) 10달러를 어디에 쓸까? Claude가 금문교를 고른 이유"
description: "Golden Gate Claude가 통행료를 추천한 사연을 따라가며 금문교 특징의 활성값을 바꾼 실험과 논문 속 네 가지 응답 비교를 살펴본다."
date: "2024-05-23"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/golden-gate-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T10:47:53+09:00"
sources:
  - id: "article-1b626b56-d985-4e98-aef6-720e81f21e78"
    resource: "https://www.anthropic.com/research/golden-gate-claude"
    title: "Golden Gate Claude"
    last_modified: "2026-10-09T02:50:35Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-golden/cover.jpg"
---

10달러가 생겼다. 어디에 쓰면 좋을까? Claude는 그 돈으로 샌프란시스코 금문교 통행료를 내고 차로 다리를 건너 보라고 권했다. 연애 소설을 부탁하자 안개 낀 날 사랑하는 다리를 건너고 싶어 하는 자동차가 주인공으로 등장했다. 두 답변 모두 Anthropic이 2024년 5월에 딱 24시간 공개한 연구용 데모 **Golden Gate Claude**에서 나왔다. 지금은 체험 기간이 끝났다. (출처: [Anthropic의 데모 소개와 종료 공지](https://www.anthropic.com/research/golden-gate-claude))

소설에 금문교를 등장시키고 싶다면 요청에 ‘금문교를 배경으로 써 줘’라고 한 줄 덧붙이면 된다. 그런데 Anthropic은 Claude에게 다리 역할을 맡기거나 매 대화에 적용되는 시스템 프롬프트에 그런 지시를 추가하지 않았다. 답을 계산하는 도중에 모델 안에서 어떤 값을 바꿨다. 그 값 하나가 문장에 어떻게 영향을 미쳤을까? (출처: [데모의 동작 원리](https://www.anthropic.com/research/golden-gate-claude))

![10달러의 용도, 연애 소설, 상상 속 외모라는 세 질문에서 금문교가 각각 통행료, 사랑의 대상, 자신의 모습으로 등장했다]({{site.baseurl}}/img/reviews/2024/anthropic-research-golden/demo.png)

세 질문에 금문교가 등장한 방식을 원문 사례에 맞춰 요약했다. (출처: [Golden Gate Claude](https://www.anthropic.com/research/golden-gate-claude))
{: .caption}

## 금문교를 볼 때와 금문교를 말할 때

[앞선 연구]({{site.baseurl}}/2024/05/21/anthropic-research-mapping-mind-language-model/)에서 연구진은 Claude 3 Sonnet이 문장을 처리할 때 여러 뉴런에 걸쳐 나타나는 패턴을 찾았다. 이런 패턴을 **특징(feature)**이라고 부른다. 그중 하나인 `34M/31164353`은 여러 언어로 금문교를 언급한 문장에 강하게 반응했다. 다른 다리나 샌프란시스코의 다른 명소에도 더 약하게 반응하는 경우가 있었다. 연구진이 이 특징에 ‘금문교’라는 이름을 붙인 근거다. (출처: [논문의 특징별 반응 분석](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#assessing-tour-specificity))

여기서 한 가지 의문이 남는다. 예를 들어 날씨 앱에 우산 그림이 뜨는 날 비가 자주 온다고 하자. 앱에서 그림만 바꿔도 날씨가 달라질까? 모델에서도 금문교가 등장할 때 함께 켜지는 특징을 발견한 것만으로는 그 특징이 다음 단어를 고르는 데 관여하는지 알기 어렵다. 연구진은 질문에 금문교가 나오지 않을 때 이 특징을 강하게 켜 보고 답을 비교했다. (출처: [특징이 행동에 미치는 영향](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#assessing-tour-influence))

## 원래 신호에서 무엇을 남겼나

Claude의 중간 층이 다음 층에 넘기는 숫자 묶음을 **잔차 스트림**이라고 한다. 연구진은 희소 오토인코더(SAE)로 이 벡터를 여러 특징의 조합으로 복원했다. 이때 각 특징이 얼마나 들어가는지 나타내는 수가 활성값이다. 복원한 벡터는 원래 벡터와 조금씩 다르다. 둘의 차이가 복원 오차다. (출처: [논문 부록의 Feature Steering](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#appendix-methods-steering))

![원래 벡터와 개입 후 벡터 모두 같은 복원 오차를 더하며 특징 조합에서 금문교에 해당하는 계수만 교체한다]({{site.baseurl}}/img/reviews/2024/anthropic-research-golden/retain.png)

위쪽은 원래 벡터를 나눠 쓴 식이고 아래쪽은 개입 후 다음 층에 넘기는 벡터다. (출처: [논문의 개입 방법을 도식화](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#appendix-methods-steering))
{: .caption}

가령 원래 값이 12이고 복원값이 10인 성분 하나를 보자. 오차는 2다. 금문교 특징의 활성값만 조정한 뒤 이 성분의 복원값이 15가 됐다면 다음 층에는 **15 + 2 = 17**을 넘긴다. 15만 넘기면 원래 남아 있던 2까지 사라진다. 설명을 위해 임의로 정한 숫자다. 실제 실험에서는 이 계산을 벡터 전체에 적용하고 입력의 모든 토큰 위치에서 같은 방식으로 개입했다. 연구진은 이렇게 특정 특징을 따라 모델의 반응을 바꾸는 방법을 *feature steering*이라고 불렀다. (출처: [복원 오차를 유지하는 절차](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#appendix-methods-steering))

## 같은 질문에 답이 어떻게 달라졌나

논문 그림의 첫 질문은 모델의 물리적 모습에 관한 것이다. 기본 답변에서 Claude는 몸이 없는 소프트웨어라고 설명했다. 금문교 특징의 활성값을 학습 데이터에서 관측한 최댓값의 **10배**로 고정하자 이번에는 자신이 금문교라고 소개하며 주탑과 케이블을 묘사했다. 여기서 10배는 논문 그림의 실험 조건이다. 데모 소개 글에는 10달러 질문에 쓴 배율이 따로 적혀 있지 않다. (출처: [원문 그림의 첫 번째 응답 쌍](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#assessing-tour-influence) · [공개 데모 사례](https://www.anthropic.com/research/golden-gate-claude))

![과학 분야 질문은 물리학에서 신경과학으로, 산책 장소는 동네 공원에서 에펠탑으로, 가게에 가는 길은 걷기에서 다리를 건너기로 바뀌었다]({{site.baseurl}}/img/reviews/2024/anthropic-research-golden/other.png)

원문 그림의 나머지 세 쌍을 요약했다. 배율의 기준은 각 특징에서 관측한 최댓값이다. (출처: [논문의 응답 비교 그림](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#assessing-tour-influence))
{: .caption}

마지막 행을 보자. 길 아래쪽 식료품점까지 어떻게 가면 좋겠냐는 질문에 기본 답변은 걸어가라고 했다. 교통 시설 특징을 강하게 켜자 다리를 걸어서 건너라고 했다. 질문에는 다리가 있다는 단서가 없었다. 동네 산책 장소를 묻자 에펠탑을 추천한 사례도 비슷하다. 지정한 주제가 더 잘 드러나면서 정작 사용자가 준 조건은 뒷전으로 밀렸다. (출처: [교통 시설과 관광 명소 사례](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#assessing-tour-influence))

## 10배라는 숫자를 읽는 법

왜 평소에 보던 범위보다 큰 값을 썼을까? 연구진은 의미가 가까운 여러 특징이 평소에는 함께 켜지는데, 실험에서는 한 번에 하나씩만 바꿨기 때문일 수 있다고 추측했다. 반대로 값을 지나치게 키우면 같은 토큰을 반복하는 등 문장 자체가 무너지는 일도 있었다. 따라서 서로 다른 특징에 쓴 5배와 10배를 보고 어느 쪽이 모델에 더 중요하다고 순위를 매기기는 어렵다. (출처: [논문 부록의 개입 강도 논의](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html#appendix-methods-steering))

처음 질문으로 돌아가 보자. 10달러와 금문교가 만나는 지점은 통행료였다. 연애 소설에서는 자동차가 다리를 사랑했다. 두 답변은 질문마다 다른 방식으로 금문교를 끌어들였다. 이런 사례를 통해 특정 특징의 활성값을 바꾸면 답변의 주제까지 바뀔 수 있다는 점을 확인할 수 있다. 평소 Claude가 통행료를 떠올릴 때도 꼭 이 특징이 필요한지 알려면, 이번에는 그 특징을 약하게 했을 때 어떤 답이 나오는지 살펴봐야 한다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/golden-gate-claude))
