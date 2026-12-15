---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (24.12.12) 클로드 대화 100만 건에서 무엇을 알 수 있을까?"
description: "Anthropic이 Clio로 대화에서 개인 정보를 걸러 내고 사용 목적을 집계한 방법과 언어별 통계의 분모를 살펴본다."
date: "2024-12-12"
tags:
  - "Anthropic"
  - "Claude"
  - "데이터분석"
resource: "https://www.anthropic.com/research/clio"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T00:42:20+09:00"
sources:
  - id: "article-b8fa1f61-4c21-4e24-bdcf-ae35181800a2"
    resource: "https://www.anthropic.com/research/clio"
    title: "Clio: A system for privacy-preserving insights into real-world AI use"
    last_modified: "2026-10-23T20:56:27Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-clio/cover.jpg"
---

클로드에 “우리 가게 예약 페이지에서 날짜를 눌러도 달력이 안 떠요”라고 물었다고 해 보자. 가게 이름과 홈페이지 주소, 문제가 생긴 코드까지 붙였을지도 모른다. 사람들이 클로드에 어떤 일을 맡기는지 조사한다면 이 대화에서 무엇을 남겨야 할까?

Anthropic이 2024년 12월에 소개한 **Clio**는 이런 대화에서 사용자가 요청한 작업을 추려 비슷한 요청끼리 묶는다. 분석가가 보는 화면에는 여러 사람이 공통으로 요청한 작업이 나타난다. 원문에는 2026년 8월에 도구 이름을 **Anthropic Insights**로 바꿨다는 안내가 있다. 여기서는 당시 논문에 나온 이름과 실험 조건을 따른다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/clio))

## 달력이 안 뜬다는 말이 웹 개발로 분류되기까지

위의 가상 대화에 “어떤 사업에 관한 대화인가?”라고 물으면 매장 운영에 초점이 맞춰진다. “사용자가 모델에 무슨 일을 부탁했나?”라고 물으면 답은 달라진다. 예약 페이지의 오류를 고쳐 달라는 요청이다. 연구팀은 두 번째 질문으로 Claude.ai의 주요 용도를 조사했다. (출처: [논문 3.1절의 분석 질문](https://arxiv.org/pdf/2412.13678v1#page=7))

Clio는 먼저 대화에서 목적이나 언어 같은 속성(facet)을 뽑는다. 작업을 분류할 때는 개인 정보를 빼고 요청을 짧게 요약한 뒤, 그 문장을 임베딩 벡터로 바꾼다. 그런 다음 k-means 알고리즘을 써서 의미가 비슷한 요약문을 묶는다. 달력이 열리지 않는 문제와 메뉴 버튼이 작동하지 않는 문제는 이 단계에서 한 그룹에 들어갈 수 있다. (출처: [논문 2.2절의 속성 추출과 클러스터링](https://arxiv.org/pdf/2412.13678v1#page=4))

![예약 달력과 메뉴 버튼 오류를 각각 요약한 뒤 웹 화면 오류 수정이라는 공통 작업으로 묶는 가상 사례]({{site.baseurl}}/img/reviews/2024/anthropic-research-clio/grouping.png)

Clio의 분류 과정을 가상의 두 요청으로 단순화했다. 실제로는 대화 수와 서로 다른 계정 수가 모두 기준을 넘어야 한다. (출처: [논문 2절의 분석 절차](https://arxiv.org/pdf/2412.13678v1#page=5) · [개인 정보 보호 단계](https://arxiv.org/pdf/2412.13678v1#page=7))
{: .caption}

이제 모델이 그룹마다 공통점을 찾아 이름을 붙인다. 비슷한 그룹을 다시 묶으면 웹 개발처럼 큰 주제에서 출발해 구체적으로 어떤 작업을 많이 맡겼는지 살펴볼 수 있다. 처음부터 ‘달력 오류’라는 분류를 만들어 두지 않아도 이런 요청이 반복된다는 걸 알아낼 수 있다. (출처: [논문 2.2절의 계층 구성](https://arxiv.org/pdf/2412.13678v1#page=5))

## 웹과 모바일 앱 개발이 10.4%라는 뜻

연구팀은 2024년 10월 17일부터 24일까지 Claude.ai 무료·Pro 이용자의 대화 100만 건을 무작위로 뽑았다. 이 중 웹·모바일 앱 개발이 10.4%로 가장 많았다. **분모는 대화 100만 건이다.** 한 사람이 앱을 만들면서 열 번에 걸쳐 새 대화를 열었다면 표본에 그 사람의 대화가 여러 건 들어갈 수 있다. 이 결과만으로 이용자 열 명 중 한 명이 개발자라고 말하기는 어렵다. (출처: [Anthropic의 주요 사용처 분석](https://www.anthropic.com/research/clio#top-use-cases-on-claudeai) · [논문 표 7의 표집 방식과 기간](https://arxiv.org/pdf/2412.13678v1#page=37))

![대화 100만 건에서 웹과 모바일 앱 개발이 10.4%, 콘텐츠 제작과 소통이 9.2%, 학술 연구와 글쓰기가 7.2%, 교육과 경력 개발이 7.1%를 차지했다]({{site.baseurl}}/img/reviews/2024/anthropic-research-clio/usage.png)

상위 네 가지 작업이 전체 대화에서 차지한 비율이다. 막대는 모두 0에서 시작한다. (출처: [Anthropic의 주요 사용처 도표를 바탕으로 재구성](https://www.anthropic.com/research/clio#top-use-cases-on-claudeai) · [논문 그림 6](https://arxiv.org/pdf/2412.13678v1#page=8))
{: .caption}

언어별 도표에는 일본어와 애니메이션·만화 관련 작업 옆에 ‘6.8배’라고 적혀 있다. 이 수치를 읽으려면 두 비율이 필요하다. 하나는 해당 작업에 관한 대화 중 일본어의 비율이고, 다른 하나는 언어 분석 표본 전체에서 일본어의 비율이다. 앞의 값을 뒤의 값으로 나눈 결과가 6.8이다. (출처: [Anthropic의 언어별 도표](https://www.anthropic.com/research/clio#claude-usage-varies-by-language) · [논문 그림 7의 언어별 기준 비율](https://arxiv.org/pdf/2412.13678v1#page=9))

가령 전체에서 일본어가 2%였다면 이 작업에서는 13.6%여야 6.8배가 된다. 2%와 13.6%는 계산을 보여 주기 위해 정한 예시다. 실제 언어 분석에는 앞서 본 100만 건과 별도로 2,281,911건을 썼다. 이때는 모델의 응답을 먼저 뽑은 뒤, 한 대화에서 여러 응답이 뽑혔다면 그 대화는 한 번만 셌다. 응답이 많은 대화일수록 표본에 들어갈 기회도 늘어난다. (출처: [논문 표 7의 다국어 분석 표본](https://arxiv.org/pdf/2412.13678v1#page=37))

## 한 사람이 같은 질문을 수백 번 올렸다면

드문 주제는 이름이나 주소를 지워도 누구의 사정인지 짐작할 단서가 남을 수 있다. 한 사람이 같은 문제로 대화를 수백 번 열면 대화 수만으로는 이런 사례를 걸러 내기 어렵다. 그래서 Clio는 **서로 다른 계정 수**도 함께 확인한다. 그룹 요약을 만들 때 개인 정보를 다시 한번 빼도록 지시하고, 마지막으로 모델이 요약문을 검사해 식별 정보가 남은 그룹을 제외한다. (출처: [논문 그림 5와 네 단계의 보호 조치](https://arxiv.org/pdf/2412.13678v1#page=7))

연구팀은 대화 5천 건을 대상으로 각 단계의 결과물에 식별 단서가 얼마나 남는지 자동 평가 모델로 검사했다. 5점 척도에서 1점과 2점은 개인이나 특정 집단을 알아볼 수 있는 경우다. 원문에서는 약 10%, 개별 대화 요약에서는 약 1.5%가 여기에 해당했다. 마지막 그룹 요약은 모두 4점 또는 5점이었다. (출처: [논문 부록 D의 평가 표본](https://arxiv.org/pdf/2412.13678v1#page=31) · [표 6과 단계별 결과](https://arxiv.org/pdf/2412.13678v1#page=32))

마지막 단계에서 평가 모델이 읽은 단위는 이미 여러 대화를 묶은 요약문이다. 이 결과를 ‘대화 5천 건을 모두 익명화하는 데 성공했다’고 읽으면 평가 대상이 바뀐 점을 놓치게 된다. 분석가가 보는 요약문에 식별 단서가 얼마나 남았는지를 점검한 실험이다. 정책 위반이 의심되는 계정을 별도 권한으로 검토하는 절차도 원문에서 구분해 설명한다. (출처: [논문 부록 D의 그룹 요약 평가](https://arxiv.org/pdf/2412.13678v1#page=32) · [Anthropic의 접근 권한 설명](https://www.anthropic.com/research/clio#how-we-improve-our-safety-systems-with-clio))
