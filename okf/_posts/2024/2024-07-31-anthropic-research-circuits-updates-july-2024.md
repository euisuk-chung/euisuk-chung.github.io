---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.07.31) 뇌과학 피처는 왜 뇌과학 글을 놓칠까?"
description: "Anthropic의 2024년 7월 Circuits 연구 노트에서 뇌과학 피처가 놓친 글을 따라가며 피처의 민감도를 어떻게 측정하고 해석해야 하는지 살펴본다."
date: "2024-07-31"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/circuits-updates-july-2024"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T17:28:23+09:00"
sources:
  - id: "article-a5cc98ee-eec2-4721-b241-9aa8462fd959"
    resource: "https://www.anthropic.com/research/circuits-updates-july-2024"
    title: "Circuits Updates – July 2024"
    last_modified: "2026-10-20T15:26:07Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-july/cover.jpg"
---

축삭이 손상 부위를 지나 자라지 못하는 이유를 다룬 글이 있다. Claude 3.5 Sonnet은 이 글이 뇌과학과 얼마나 관련 있는지 묻는 질문에 10점 만점을 줬다. 그런데 연구진이 앞서 찾아낸 ‘뇌과학 피처’는 이 글을 읽는 동안 한 번도 켜지지 않았다. (출처: [뇌과학 예문과 관련성 평가](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))

한두 문단만 그랬다면 특이한 사례로 넘겼을 텐데, 원문 그래프에서 뇌과학 관련성 10점짜리 글을 모은 맨 오른쪽 열에서는 **84.5%가 활성값 0**이다. 이 정도면 처음에 왜 뇌과학이라는 이름을 붙였는지부터 궁금해진다. (출처: [Brain Sciences 산점도](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))

Anthropic 해석 가능성 연구팀이 공개한 2024년 7월 연구 노트에는 다섯 편의 짧은 글이 실려 있다. 이번에는 그중 마지막 글에서 피처가 놓친 사례를 어떻게 찾았는지부터 살펴보자. 연구팀이 밝힌 대로 이번 결과는 연구실 회의에서 공유할 단계의 예비 실험이다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/circuits-updates-july-2024) · [7월 연구 노트](https://transformer-circuits.pub/2024/july-update/index.html))

## 피처가 켜진 글만 보면 빠지는 것

[6월 연구 노트]({{site.baseurl}}/2024/06/28/anthropic-research-circuits-updates-june-2024/)에서 살펴본 sparse autoencoder(SAE)는 언어 모델의 내부 신호를 여러 패턴의 조합으로 나타낸다. 이 패턴 하나를 피처(feature)라고 한다. 어떤 피처가 강하게 반응한 곳을 모아 보니 뇌과학 이야기가 자주 나온다. 그러면 ‘뇌과학 피처’라는 이름을 붙여 볼 만하다. 그런데 이 이름을 보고 뇌과학 글이면 으레 이 피처가 켜질 거라고 생각하는 순간, 질문의 방향이 바뀐다. (출처: [연구진이 구분한 두 질문](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity))

가령 어떤 피처가 켜진 글 10개 중 9개가 뇌과학을 다룬다고 하자. 전체 자료에 뇌과학 글이 100개 있었다면, 이 피처가 찾아낸 건 그중 9개뿐이다. 같은 9개를 세고도 한쪽에서는 90%, 다른 쪽에서는 9%가 나온다.

![피처가 켜진 글 10개 중 9개와 뇌과학 글 100개 중 9개를 비교한 가상 계산]({{site.baseurl}}/img/reviews/2024/anthropic-research-july/denominators.png)

두 질문의 분모를 바꿔 본 가상 예시다. (출처: [피처 평가 기준](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity))
{: .caption}

원문은 첫 번째 비율을 *specificity*라고 부른다. 여기서는 피처가 켜졌을 때 해당 개념이 실제로 등장할 확률을 뜻한다. 분류 문제에서 흔히 쓰는 precision에 해당한다. 두 번째 비율이 이번에 측정하려는 민감도(sensitivity)다. 이 값을 알려면 피처가 켜지지 않은 글까지 뒤져 뇌과학 글을 먼저 모아야 한다. (출처: [연구 노트의 용어 정의](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity))

## 클로드에게 예문을 쓰게 하지 않고 고르게 한 이유

뇌과학을 다룬 글을 만들어 달라고 하면 어떤 글이 나올까? 대뇌피질을 소개하는 교과서 문단은 쉽게 떠올릴 수 있다. 반면 뇌라는 단어를 쓰지 않고 축삭의 성장을 설명하는 문단도 실제 자료에 나오는 비율만큼 만들 수 있을까?

연구팀은 기존 글을 짧게 잘라 Claude에게 읽혔다. 개념을 직접 언급하거나 암시하는 빈도와 글의 중심 내용에 얼마나 가까운지를 따져 0점부터 10점까지 매기게 했다. 먼저 여러 버전의 Claude가 매긴 점수를 비교하고 일부는 사람이 직접 확인했다. 필터를 통과한 글이 해당 개념의 다양한 쓰임을 얼마나 잘 대표하느냐에 따라 민감도 추정도 달라진다. (출처: [데이터 필터링 방법과 평가자 간 비교](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-method))

| 단계 | 연구진이 한 일 |
| --- | --- |
| 관련성 평가 | 개념마다 128토큰짜리 글 조각 16만 개를 Claude 3.5 Sonnet으로 채점했다. |
| 피처 관찰 | 각 조각을 2,048토큰의 문맥 안에 넣고 모델을 실행했다. |
| 반응 판정 | 해당 128토큰 안에서 한 번이라도 활성값이 0보다 크면 그 조각을 감지했다고 셌다. |

금문교, 뇌과학, 교통 인프라, 인기 관광지 중 금문교는 관련 사례를 충분히 모으지 못했다. 연구팀은 나머지 세 주제의 결과를 공개했다. 금문교에 관해서는 피처가 얼마나 잘 반응하는지 판단할 표본부터 부족했다. (출처: [실험 규모와 활성 판정 기준](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))

## 그래프 밑에 적힌 84.5%의 의미

원문 산점도에서 점 하나는 글 조각 하나다. 가로축은 Claude가 매긴 관련성 점수이고 세로축은 그 조각 안에서 피처가 보인 가장 큰 반응이다. 높게 찍힌 점만 보면 꽤 잘 찾는 것 같다. 그런데 활성값이 0인 점들은 맨 아래 한 줄에 겹친다. 연구팀은 그 비율을 가로축 바로 위에 별도로 적었다. (출처: [주제별 관련성 점수와 최대 활성값](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))

![관련성 9점인 글에서 기존 피처가 반응하지 않은 비율은 뇌과학 84.5%, 교통 인프라 88.5%, 인기 관광지 66.7%다]({{site.baseurl}}/img/reviews/2024/anthropic-research-july/misses.png)

세 그래프에서 관련성 점수가 정확히 9점인 열만 비교했다. (출처: [기존 피처 3개의 산점도](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))
{: .caption}

뇌과학은 9점과 10점에서 공교롭게도 같은 84.5%가 나온다. 반대로 계산하면 각 점수대에서 이 피처가 반응한 비율은 약 15.5%다. 교통 인프라에서도 순환도로와 터널 건설을 논의한 글이 관련성 9점을 받았는데, 연구팀이 교통 인프라에 대응한다고 본 피처는 조용했다. **모델이 글의 주제를 맞힌 비율과 특정 피처가 켜진 비율은 따로 봐야 한다.** (출처: [뇌과학 및 교통 인프라 사례와 그래프](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))

## 그 글에서 다른 피처는 켜졌을까

연구팀은 관련성 9점 이상인 글을 모아 각 피처가 몇 개에 반응하는지 다시 셌다. 앞서 이름을 붙인 피처들은 주제에 따라 상위 약 0.1~10%에 들었다. 순위가 높아도 놓치는 글이 많은 이유를 보려면, 더 자주 켜지는 피처가 무엇에 반응하는지도 살펴봐야 한다. (출처: [피처별 감지 건수 분포](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))

![뇌과학 관련성 9점과 10점에서 기존 피처와 사람 대상 연구 방법에 반응한 피처가 놓친 비율]({{site.baseurl}}/img/reviews/2024/anthropic-research-july/compare.png)

뇌과학 글에서 활성값이 0이었던 비율을 두 피처별로 비교했다. (출처: [기존 피처와 가장 많은 사례에 반응한 피처의 산점도](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))
{: .caption}

10점짜리 뇌과학 글에서 새로 살펴본 피처가 놓친 비율은 7.8%까지 내려간다. 이 피처의 반응을 따라가 보니 사람이 참여한 연구의 실험 방법을 설명할 때 자주 켜졌다. 그런 문장은 뇌과학 바깥에도 많다. 뇌과학 글을 잘 찾는다는 사실만으로 이 피처에 ‘뇌과학’이라는 이름을 붙이기는 어렵다. (출처: [사람 대상 연구 방법에 반응한 피처](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))

인기 관광지의 경우에는 관광지의 역사를 다룬 설명에 반응하는 피처가 관련성 9점 이상인 표본을 전부 잡아냈다. 그런데 8점짜리 글까지 내려가면 그 점수대에서만 36.8%를 놓친다. 민감도가 100%라는 말에는 어디까지를 관광지 글로 쳤는지도 꼭 따라붙어야 한다. (출처: [관광지 관련 피처 1M/11480](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-analysis))

## 한 피처의 이름을 어디까지 믿을 수 있을까

연구팀은 각 주제에서 가장 많은 글에 반응한 피처 50개의 반응을 바둑판처럼 그렸다. 가로로 글 조각을 하나씩 놓고, 세로로 피처를 하나씩 놓았다. 같은 주제로 묶인 글 사이에도 반응 패턴이 다른 세로 띠가 보였다. 뇌과학 사례 중에는 기존 피처가 놓친 문맥에서 영어 단어 *brain* 가까이에 반응하는 다른 피처도 있었다. 여러 피처가 한 주제를 나눠 맡는다는 해석과 잘 맞는다. 그래도 연구진은 뚜렷한 사례를 전부 설명하지는 못했다. (출처: [피처 50개의 활성 패턴과 해석](https://transformer-circuits.pub/2024/july-update/index.html#feature-sensitivity-cooperation))

같은 연구 노트에서 Chris Olah는 이런 빈틈을 더 큰 질문과 연결한다. SAE로 1,300만 개의 피처를 추출했을 때 샌프란시스코의 몇몇 동네에 반응하는 피처를 찾을 수 있었다. 그런데 Claude는 동네의 작은 카페와 교차로에 관한 질문에도 답한다. 아주 드물게 등장해 지금 방법으로는 분리하기 힘든 피처가 얼마나 많을까? 그가 ‘암흑물질’이라고 부른 건 이런 가능성이다. 이번 실험만으로 놓친 글마다 아직 찾지 못한 피처가 하나씩 있다고 결론 내릴 수는 없다. (출처: [신경망의 암흑물질 가설](https://transformer-circuits.pub/2024/july-update/index.html#dark-matter) · [해석 연구에 남은 다섯 과제](https://transformer-circuits.pub/2024/july-update/index.html#hurdles))

7월 노트의 다른 두 글도 해석의 단위를 다시 묻는다. 여러 차원에 걸친 피처를 선형으로 표현할 수 있는 조건을 따져 본 글이 있고, 한 층짜리 Transformer에서 서로 떨어진 토큰 세 개의 관계를 표로 복원할 때 학습 조건에 따라 결과가 얼마나 달라지는지 살핀 글도 있다. (출처: [선형 표현과 다차원 피처](https://transformer-circuits.pub/2024/july-update/index.html#linear-representations) · [Attention 피벗 테이블](https://transformer-circuits.pub/2024/july-update/index.html#pivot-tables))

다음에 ‘뇌과학 피처’라는 설명을 만나면 예문을 두 묶음으로 보고 싶다. **이 피처가 가장 강하게 반응한 글**, 그리고 **누가 봐도 뇌과학 이야기인데 이 피처가 놓친 글**이다. 첫 묶음을 보고 이름을 붙였다면, 두 번째 묶음에서 그 이름으로 설명할 수 있는 범위를 가늠할 수 있다.
