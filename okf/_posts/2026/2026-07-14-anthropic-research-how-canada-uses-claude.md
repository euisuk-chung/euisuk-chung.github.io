---
type: "Blog Post"
title: "[Anthropic][Economics] (26.07.14) 캐나다의 Claude 사용은 어디에 집중됐나"
description: "Anthropic Economic Index를 바탕으로 캐나다의 대화량과 주별 인구 대비 사용, 산업 구성의 연관성을 정리합니다."
date: "2026-07-14"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/how-canada-uses-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-d49f3ae6-3d7a-4686-ab23-dcaeec62cc2e"
    resource: "https://www.anthropic.com/research/how-canada-uses-claude"
    title: "How Canada uses Claude: Findings from the Anthropic Economic Index"
    last_modified: "2026-10-23T20:56:32Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-canada/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-how-canada-uses-claude/"
---

캐나다에서 Claude를 가장 많이 쓴 주는 어디일까요? 대화 수를 세면 온타리오입니다. 그런데 주마다 인구가 다른 걸 감안하면 브리티시컬럼비아가 앞섭니다. 두 주 모두 업무에 쓴 대화가 40%였다는 점까지 보면 조금 더 재밌어집니다. 업무 비중은 똑같은데, 캐나다 전체에서 업무 대화가 더 많이 나온 곳은 어디일까요? (출처: [Anthropic Economic Index 캐나다 보고서](https://www.anthropic.com/research/how-canada-uses-claude))

## 전체 사용량과 인구 대비 사용량

앤스로픽이 2026년 2월 전 세계 Claude.ai 대화 100만 건을 뽑아 봤더니 캐나다의 몫이 2.6%였습니다. 반올림된 비중으로 환산하면 약 2만 6천 건입니다. 한 사람이 열 번 대화해도 열 건이니, 여기서 캐나다인 중 몇 퍼센트가 Claude를 쓰는지는 알아낼 수 없습니다. (출처: [그림 1의 표본과 국가별 대화 비중](https://www.anthropic.com/research/how-canada-uses-claude#canada-is-at-the-forefront-of-claude-adoption))

나라의 크기를 감안하려고 연구진은 **Anthropic AI Usage Index(AUI)**를 썼습니다. 세계 대화에서 그 나라가 차지한 비중을 세계 생산가능인구에서 그 나라가 차지한 비중으로 나눕니다. 예를 들어 어떤 나라에 세계 생산가능인구의 10%가 살고 있는데 대화의 15%가 그곳에서 나왔다면, 15를 10으로 나눈 1.5가 그 나라의 AUI입니다. 인구 비중대로 나눴을 때보다 대화가 50% 많다는 뜻이죠. (출처: [그림 1 오른쪽의 지수 정의](https://www.anthropic.com/research/how-canada-uses-claude#canada-is-at-the-forefront-of-claude-adoption))

![캐나다는 세계 대화량의 2.6%로 8위이며 대화량 상위 10개국에서 사용 지수 4.4로 미국에 이어 2위다](/img/reviews/2026/anthropic-research-canada/country.png)

원문의 두 그래프에서 미국, 인도, 한국, 캐나다의 값을 가져와 나란히 놓았습니다. (출처: [그림 1의 세계 대화량 상위 10개국 비교](https://www.anthropic.com/research/how-canada-uses-claude#canada-is-at-the-forefront-of-claude-adoption))
{: .caption}

한국과 캐나다를 비교하면 두 기준이 어떻게 다른지 잘 보입니다. 대화 비중은 한국 2.9%, 캐나다 2.6%로 한국이 더 큽니다. 인구를 감안한 지수는 한국 3.6, 캐나다 4.4로 순서가 뒤집힙니다. 캐나다가 이 지수로 미국 다음이라는 말에는 **대화량이 많은 열 나라 중에서**라는 조건이 붙습니다. (출처: [캐나다의 사용 지수와 비교 범위](https://www.anthropic.com/research/how-canada-uses-claude#canada-is-at-the-forefront-of-claude-adoption))

## 주별 차이와 산업 구성

캐나다 안으로 들어오면 지수의 기준도 바뀝니다. 세계 대화와 세계 생산가능인구를 놓고 계산하던 자리에 각각 캐나다의 대화와 생산가능인구를 넣습니다. 이제 지수 1은 캐나다 평균입니다. (출처: [그림 3의 주별 지수 정의](https://www.anthropic.com/research/how-canada-uses-claude#within-canada-adoption-is-concentrated-and-tracks-workforce-composition))

전체 대화에서 온타리오가 43.9%, 퀘벡이 20.8%, 브리티시컬럼비아가 18.9%, 앨버타가 10.2%였습니다. 표시된 값을 더하면 네 주에서만 93.8%가 나옵니다. 준주는 보고 기준에 못 미쳐 원문 지도에 개별 수치가 없습니다. (출처: [그림 3 왼쪽의 주별 대화 비중](https://www.anthropic.com/research/how-canada-uses-claude#within-canada-adoption-is-concentrated-and-tracks-workforce-composition))

![캐나다 평균을 1로 놓으면 온타리오 1.11, 퀘벡 0.99, 브리티시컬럼비아 1.36, 앨버타 0.82다](/img/reviews/2026/anthropic-research-canada/province.png)

대화량이 많은 순서대로 네 주를 놓고 막대 길이로 AUI를 표시했습니다. 주홍색 선이 캐나다 평균입니다. (출처: [그림 3 오른쪽의 주별 AUI](https://www.anthropic.com/research/how-canada-uses-claude#within-canada-adoption-is-concentrated-and-tracks-workforce-composition))
{: .caption}

대화량으로 세 번째였던 브리티시컬럼비아는 지수가 1.36입니다. 생산가능인구 비중으로 예상한 대화량을 36% 웃돈 셈입니다. 퀘벡은 대화량으로는 두 번째여도 지수가 0.99라 인구 비중으로 예상한 수준과 거의 같습니다.

소득이 높은 곳에서 더 많이 쓴 걸까요? 연구진이 대화가 200건 이상 잡힌 IMF 분류상 선진 경제권을 비교했을 때는 생산가능인구 1인당 GDP가 높은 나라일수록 대체로 지수도 높았습니다. 캐나다의 주끼리 비교하자 이 관계가 약해졌습니다. 오히려 **전문·과학·기술 서비스업이 전체 고용에서 차지하는 비중**이 높은 주에서 지수가 높았습니다. 주 단위로 집계한 자료여서 그 업종 종사자가 직접 대화를 얼마나 많이 했는지까지는 알 수 없습니다. (출처: [그림 2의 국가별 산점도](https://www.anthropic.com/research/how-canada-uses-claude#canada-is-at-the-forefront-of-claude-adoption) · [그림 4의 주별 경제 지표 비교](https://www.anthropic.com/research/how-canada-uses-claude#within-canada-adoption-is-concentrated-and-tracks-workforce-composition))

## 업무 비중이 같아도 대화 수는 다릅니다

![브리티시컬럼비아와 온타리오에서는 업무 비중이 모두 40%이고 학업 비중은 각각 13%와 16%, 개인 용도는 47%와 44%다](/img/reviews/2026/anthropic-research-canada/mix.png)

원문에 나온 여덟 주 중 세 곳을 골랐습니다. 막대 하나가 해당 주에서 오간 대화 전체입니다. (출처: [그림 5의 업무·학업·개인 용도 분류](https://www.anthropic.com/research/how-canada-uses-claude#understanding-the-distinctive-uses-of-claude-within-canada))
{: .caption}

처음 질문으로 돌아가면, 업무 대화가 더 많이 나온 곳은 온타리오입니다. 캐나다 전체 대화 중 온타리오의 업무 대화가 차지하는 비중은 43.9%에 0.40을 곱한 약 17.6%입니다. 브리티시컬럼비아는 18.9%에 같은 0.40을 곱해 약 7.6%가 됩니다. 원문에서 반올림한 두 비율을 곱한 근삿값입니다. (출처: [그림 3의 전국 대화 중 주별 비중](https://www.anthropic.com/research/how-canada-uses-claude#within-canada-adoption-is-concentrated-and-tracks-workforce-composition) · [그림 5의 주별 업무 비중](https://www.anthropic.com/research/how-canada-uses-claude#understanding-the-distinctive-uses-of-claude-within-canada))

## 번역 요청이 두드러진 곳

용도를 업무, 학업, 개인으로만 나누면 여덟 주의 업무 비중은 34~40% 안에 모입니다. 그런데 번역과 편집처럼 구체적으로 어떤 일을 맡겼는지 보면 지역별로 눈에 띄는 차이가 있습니다. (출처: [그림 5와 그림 6의 분류 기준](https://www.anthropic.com/research/how-canada-uses-claude#understanding-the-distinctive-uses-of-claude-within-canada))

![뉴브런즈윅과 노바스코샤의 번역·편집 대화 비중은 8.8%, 퀘벡은 8.5%, 브리티시컬럼비아는 5.8%다](/img/reviews/2026/anthropic-research-canada/translation.png)

가운데 열은 각 주 취업자 중 공공행정 종사자 비중이고, 오른쪽 열은 각 주 대화 중 번역·편집 요청의 비중입니다. (출처: [그림 6의 고용과 번역·편집 대화 비교](https://www.anthropic.com/research/how-canada-uses-claude#understanding-the-distinctive-uses-of-claude-within-canada))
{: .caption}

보고 기준을 충족한 일곱 주에서 공공행정 고용 비중이 높은 세 곳은 뉴브런즈윅, 노바스코샤, 퀘벡입니다. 번역·편집 대화 비중도 이 세 곳이 가장 높았습니다. 연구자는 캐나다 공공 부문에서 영어와 프랑스어를 함께 쓰는 환경이 영향을 줬을 가능성을 제시했습니다. 다만 두 열만으로는 번역을 부탁한 사람이 공공행정 종사자였는지 알 수 없습니다. (출처: [공공행정 고용과 번역 수요에 대한 해석](https://www.anthropic.com/research/how-canada-uses-claude#understanding-the-distinctive-uses-of-claude-within-canada))

마지막으로 보고서가 말하는 “캐나다에서 특히 두드러진 용도”를 읽을 때도 비교 기준이 중요합니다. 캐나다 대화의 1% 이상을 차지한 범주에서, 각 용도의 비중이 호주·영국·미국 평균을 얼마나 웃돌거나 밑도는지 봤습니다. 가장 큰 폭으로 웃돈 항목은 문서 번역이었습니다. 학업 과제, 코딩 도움, 이력서 작성도 비교국 평균보다 높았고 직장 이메일 작성은 낮았습니다. (출처: [그림 7의 대상 범주와 비중 차이](https://www.anthropic.com/research/how-canada-uses-claude#understanding-the-distinctive-uses-of-claude-within-canada))

가령 캐나다에서 어떤 요청이 10%, 비교국 평균이 9%라면 차이는 1%포인트입니다. 또 다른 요청이 캐나다에서 4%, 비교국에서 1%라면 차이는 3%포인트죠. 이 가상 예시에서 더 흔한 요청은 첫 번째지만 캐나다에서 유독 두드러지는 건 두 번째입니다. **문서 번역이 1위였던 기준은 비교국 평균과의 격차**입니다. 캐나다에서 가장 흔한 요청이 무엇인지는 이 순위만으로 알 수 없습니다. (출처: [보고서 결론의 국가 간 비교](https://www.anthropic.com/research/how-canada-uses-claude#conclusion))
