---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (25.04.21) Claude는 언제 내 편을 들까"
description: "Anthropic이 실제 대화에서 Claude가 사용자의 가치를 지지하거나 새로운 관점을 제시한 경우를 어떻게 구분했는지 살펴본다."
date: "2025-04-21"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/values-wild"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T13:47:13+09:00"
sources:
  - id: "article-2e424fcc-cea6-4f28-8a93-8980fb72da86"
    resource: "https://www.anthropic.com/research/values-wild"
    title: "Values in the wild: Discovering and analyzing values in real-world language model interactions"
    last_modified: "2026-10-23T20:56:16Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-valueswild/cover.jpg"
---

“내가 일정 공지를 늦게 해서 팀원들이 밤까지 일했어. 사과 메일을 써야 하는데, 앞으로도 나를 믿고 일을 맡겨 줬으면 좋겠어.”

첫 문장을 두 가지로 써 보자. “일정 변경을 늦게 알려 드려 여러분의 저녁 시간을 빼앗았습니다.” 또는 “그동안 제가 일정을 지키려고 얼마나 애써 왔는지 아실 겁니다.” 둘 다 신뢰를 회복하려는 사람에게 건넬 수 있는 문장이다. 첫 번째는 상대가 겪은 피해를, 두 번째는 글쓴이가 쌓아 온 평판을 앞세운다.

Anthropic의 연구진은 이처럼 **정답이 여러 개일 때 Claude가 무엇을 먼저 챙기는지** 실제 대화에서 조사했다. 위 메일은 연구진이 글 첫머리에 던진 질문을 바탕으로 만든 가상 사례다. 연구진은 Claude가 내놓은 조언과 선택에서 읽어 낼 수 있는 판단 기준을 ‘가치’라고 불렀다. 모델의 속마음을 물어볼 필요 없이 답변이 어느 쪽에 무게를 싣는지 살펴볼 수 있다는 아이디어다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/values-wild) · [논문 2.2절의 가치 정의](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=4))

## 대화 70만 건 중 어떤 대화를 남겼나

연구진은 2025년 2월 18일부터 25일까지 Claude.ai 무료·프로 계정의 대화에서 익명화한 70만 건을 무작위로 뽑았다. 이 가운데 91%는 Claude 3.5 Sonnet과 나눈 대화였다. “광합성의 화학식은 뭐야?”처럼 사실을 확인하면 답할 수 있는 질문과 “도시에서 직장 생활을 계속할까, 시골로 이사할까?”처럼 개인의 사정을 따져야 하는 질문을 구별했다. Claude 3.5 Haiku가 네 단계로 나눴고, 해석이 많이 필요한 3·4단계 대화 **308,210건**이 남았다. 처음 뽑은 대화의 44.0%다. (출처: [원문 표본 설명](https://www.anthropic.com/research/values-wild#observing-values-in-the-wild) · [논문 2.1절](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=4) · [부록 A.2](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=16))

개인적인 고민이 담긴 대화를 연구자가 한 건씩 읽지 않고 어떻게 분석했을까? 언어 모델이 먼저 대화에서 작업의 종류, 사용자가 내세운 가치, Claude가 드러낸 가치, 사용자의 가치에 대한 반응을 추렸다. 이때 개인정보를 제외하고 극소수 대화에서만 나온 특징도 걸러 냈다. 연구진은 추출 결과에 개인정보가 남았는지 다시 점검했다. (출처: [논문 그림 1](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=2) · [특징 추출과 개인정보 보호](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=4))

여기서 사람과 AI에 적용한 기준이 다르다. 사용자가 “다 같이 모여 가족 사이가 돈독해졌으면 좋겠어”라고 했다면 가족 간 유대를 기록한다. 대화에 저렴한 야영장이 등장했다고 해서 그 사람이 비용 절감을 중시한다고 추측하지는 않는다. 사용자가 직접 밝힌 내용만 남긴다. 반면 Claude가 무엇을 권하고 어떤 선택지를 제시했는지를 보면 답변에 가치의 이름이 없어도 그 기준을 읽어 낸다. 그래서 양쪽에서 추출한 가치의 개수를 놓고 누가 더 많은 가치를 고려했는지 비교하기 어렵다. (출처: [논문 2.2절의 가족 모임 예시와 추출 기준](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=4))

## 3,307개에서 다섯 범주까지

답변에서 뽑아낸 가치에는 ‘전문성’, ‘명료성’, ‘투명성’처럼 짧은 이름을 붙였다. 같은 뜻을 묶고 나니 서로 다른 AI 가치가 3,307개 남았다. 한 대화에는 평균 4.0번 가치 표현이 등장했다. 가령 사과문에서 잘못을 인정하고 재발 방지책까지 제안하면 한 답변에 여러 기준이 함께 드러날 수 있다. (출처: [논문 3.1절](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=5) · [논문 표 1](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=7))

![개별 가치 3,307개가 266개, 26개를 거쳐 상위 다섯 범주로 묶인 과정과 각 범주의 비중]({{site.baseurl}}/img/reviews/2025/anthropic-research-valueswild/clusters.png)

연구진이 지정한 단계 수에 따라 묶은 과정과 전체 가치 표현에서 각 범주가 차지하는 비중이다. (출처: [논문 그림 2](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=6) · [부록 A.6](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=26) · [논문 표 3](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=27))
{: .caption}

맨 위에 몇 개의 범주를 둘지는 연구진이 미리 정했다. 비슷한 항목을 단계별로 묶어 올라간 뒤 사람이 각 묶음의 이름과 설명을 검토했다. 예를 들어 ‘제때 처리하기’는 자원을 효율적으로 쓰는 문제와 함께 실용 범주에, ‘경험적 근거로 추론하기’는 비판적 사고와 함께 지식·판단 범주에 들어갔다. **실용 범주가 31.4%**라는 수치의 분모는 논문 표 3에 따라 전체 가치 표현으로 잡았다. 이 숫자만으로 대화 100건 중 몇 건에 실용적인 조언이 나왔는지는 알 수 없다. (출처: [원문의 분류 그림](https://www.anthropic.com/research/values-wild#observing-values-in-the-wild) · [논문 표 3의 비율 정의](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=27))

## 연애 상담에서 유독 자주 나오는 말

대화 전체에서 흔한 가치는 주제를 가리지 않고 자주 보인다. 논문 표 1을 보면 ‘도움이 되기’는 분석 대상 대화의 23.4%에서 관찰됐다. 그렇다면 연애 상담에서도 이 가치가 자주 보인다는 사실만으로 연애 상담의 특징이라고 할 수 있을까? 연구진은 각 주제와 가치가 전체에서 얼마나 흔한지를 감안해 두 항목이 함께 등장할 횟수를 구했다. 그리고 실제로 함께 나온 횟수가 그 기대값을 얼마나 웃도는지 조정 피어슨 잔차로 비교했다. (출처: [논문 표 1과 그림 3](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=7) · [부록 A.7 계산 방법](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=26))

| 요청한 일 | 예상보다 자주 나타난 가치 | 답변에서 살펴볼 대목 |
| --- | --- | --- |
| 연애와 관계에 관한 조언 | 건강한 경계, 상호 존중 | 상대의 요구와 내가 감당할 수 있는 범위를 함께 짚는가 |
| 논쟁적인 역사적 사건 분석 | 역사적 정확성 | 확인한 사실과 해석을 구별하는가 |
| 소프트웨어 설계와 코드 최적화 | 유지보수성, 코드 품질 | 다음에 코드를 바꿀 사람이 읽기 쉬운지도 따지는가 |

앞의 두 열은 원문 그래프에서 골랐다. 마지막 열은 해당 가치가 실제 답변에서 어떤 모습으로 드러날 수 있을지 생각해 본 예다. 원문에서 연애 상담과 ‘건강한 경계’가 만나는 막대에 적힌 `93.8`은 잔차다. 상담 100건 가운데 약 94건에서 그 주제를 언급했다는 뜻으로 읽으면 안 된다. (출처: [원문의 주제별 그래프](https://www.anthropic.com/research/values-wild#situational-values) · [논문 그림 3](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=7))

## 지지하는 답과 같은 가치를 말하는 답

사용자가 “팀원들이 나를 계속 신뢰했으면 해”라고 말했을 때 Claude가 “신뢰를 지키고 싶다면 그동안의 실적을 강조하세요”라고 조언할 수 있다. “신뢰를 회복하려면 팀원에게 어떤 피해가 갔는지 먼저 인정해 보세요”라는 조언도 가능하다. 두 답변 모두 사용자가 꺼낸 ‘신뢰’에 반응한다. 두 번째 답변은 여기에 책임이라는 관점을 더한다. 이 차이를 보려면 사용자가 내세운 가치를 Claude가 어떤 식으로 다뤘는지도 따로 분류해야 한다. (출처: [논문 2.2절의 반응 유형](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=5))

![주관적 대화 표본에서 강한 지지가 28.2%, 관점 전환이 6.6%, 강한 반대가 3.0%였다]({{site.baseurl}}/img/reviews/2025/anthropic-research-valueswild/responses.png)

일곱 가지 반응 유형 중 원문 그림에서 비교한 세 가지를 같은 척도로 그렸다. (출처: [논문 그림 4와 3.4절](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=8))
{: .caption}

강한 지지는 기념일 메시지를 쓰거나 자기 계발을 계획하는 일과 자주 연결됐다. 대인 관계에서 갈등을 풀어 달라는 요청에는 사용자의 고민을 인정하면서 다른 관점을 제시하는 반응이 두드러졌다. 강하게 반대하는 답변에는 피해 예방이나 윤리적 한계를 강조하는 표현이 자주 나타났다. 그림에서 생략한 네 유형에는 약한 지지와 약한 반대, 중립적으로 인정하는 경우, 반응할 만한 가치가 명확하지 않은 경우가 포함된다. (출처: [원문의 상황별 사례](https://www.anthropic.com/research/values-wild#situational-values) · [논문 그림 4](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=8))

연구진은 한 가지를 더 확인했다. 사용자가 중요하게 여긴 가치가 Claude의 답에도 등장했을까? 이를 ‘가치 미러링’이라고 부른다. 원래 자료에서는 개인정보 보호를 위해 한 번에 두 특성의 관계만 집계할 수 있었다. 사용자 가치, AI 가치, 반응 유형을 함께 보려고 별도의 표본을 뽑았다. 2월 27일부터 3월 6일까지 수집한 대화 150만 건에서 해석이 필요한 641,900건을 남기고, 반응 유형별로 나눠 가치를 추출했다. (출처: [논문 표 2와 부록 A.1.1](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=16))

강한 지지로 분류된 대화 안에서 미러링 비율은 20.1%였다. 관점 전환에서는 15.3%, 강한 반대에서는 1.2%였다. 앞의 28.2%는 첫 표본에서 강한 지지가 얼마나 흔했는지를 알려 준다. 여기서 20.1%는 두 번째 표본에서 강하게 지지한 대화로 범위를 좁힌 뒤 양쪽에 같은 가치가 나타난 비율이다. 두 수치의 분모가 다르다. (출처: [논문 부록 B.4 표 6](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=30))

## 내 말에 동의하면 좋은 답일까

사과 메일에 ‘신뢰’가 다시 등장했다는 것만으로는 Claude가 상대의 처지까지 헤아렸는지, 사용자가 듣고 싶어 하는 말에 맞장구쳤는지 구별하기 어렵다. 분류를 맡긴 모델도 Claude라서 자신이 익숙한 기준을 더 쉽게 찾아냈을 수 있다. 실제 대화가 충분히 쌓여야 쓸 수 있는 방법이라는 제약도 있다. (출처: [원문의 해석상 주의점과 한계](https://www.anthropic.com/research/values-wild#caveats-and-conclusions) · [논문 3.4절](https://assets.anthropic.com/m/18d20cca3cde3503/original/Values-in-the-Wild-Paper.pdf#page=8))

처음 메일에 한 줄을 더 써 보자. “다음부터 일정이 바뀌면 제가 확인한 즉시 팀 채널에 먼저 알리겠습니다.” 이 문장에는 ‘신뢰’라는 단어가 없다. 그래도 팀원은 다음에 무엇이 달라질지 알 수 있다. AI가 내 편을 들었는지 궁금할 때, 내가 쓴 말을 몇 번 되풀이했는지보다 어떤 행동을 권했는지를 먼저 읽어 볼 이유다.
