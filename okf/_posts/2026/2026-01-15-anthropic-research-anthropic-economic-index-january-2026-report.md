---
type: "Blog Post"
title: "[Anthropic][Economics] (26.01.15) 대화 데이터를 경제 지표로 읽기 위해 무엇을 더 물었나"
description: "Claude.ai에서 소프트웨어 개발과 일상 관리 대화의 성공률을 각각 61%와 78%로 추정한 과정을 보고서의 다섯 가지 지표로 살펴봅니다."
date: "2026-01-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/anthropic-economic-index-january-2026-report"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-c145e653-b75a-42f2-b6ce-3e18d3c836d0"
    resource: "https://www.anthropic.com/research/anthropic-economic-index-january-2026-report"
    title: "Anthropic Economic Index report: Economic primitives"
    last_modified: "2026-11-13T22:37:05.630Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-indexjan/cover.jpg"
---

“냉장고에 남은 재료로 저녁 메뉴를 짜 줘.” “이 코드에서 합계가 두 번 더해지는 이유를 찾아 줘.” 두 요청 모두 Claude가 그럴듯한 답을 내놓고 대화가 끝났다고 해 보죠. 사용자가 그 메뉴로 저녁을 해 먹었는지, 수정한 코드가 테스트를 통과했는지는 대화에 남지 않을 수 있습니다.

그런데 앤트로픽은 2026년 1월 경제 지표 보고서에서 소프트웨어 개발 요청의 성공률을 **61%**, 일상 관리 요청의 성공률을 **78%**로 제시했습니다. 대화를 읽어서 어디까지 알 수 있었을까요? (출처: [Anthropic Economic Index, 그림 2.2](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=25))

## 대화 한 건에 붙인 다섯 가지 정보

분석 대상은 Opus 4.5 출시 직전인 2025년 11월의 Claude.ai 대화와 앤트로픽이 직접 제공하는 API의 기록입니다. 연구진은 익명화한 기록을 Claude에 보여 주고 정해진 질문에 답하게 했습니다. 이렇게 얻은 기초 지표를 보고서에서는 *economic primitives*라고 부릅니다. (출처: [보고서 서문](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report#introduction))

보고서 1장에는 Claude.ai에서 자주 등장한 업무 상위 10개가 표본 대화의 24%를 차지한다고 나옵니다. 가장 흔한 일은 소프트웨어 오류 수정이었습니다. 그런데 변수 하나를 고치는 일과 코드 구조를 전반적으로 손보는 일은 같은 항목에 들어가도 필요한 시간이 꽤 다르죠. 2장에서는 이 차이를 보려고 대화 한 건에 다음 질문을 덧붙였습니다. (출처: [보고서 1장, 과업별 이용 비중](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report#chapter-1-what-has-changed-since-our-last-report) · [보고서 2장, 과업 복잡도](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report#chapter-2-introducing-economic-primitives))

| 구분 | Claude가 대화에서 추정한 내용 |
| --- | --- |
| 과업 복잡도 | 전문가가 혼자 일할 때 걸릴 시간, 사용자가 AI와 함께 일할 때 걸린 시간, 한 대화에서 여러 일을 했는지 |
| 사람과 AI에 필요한 숙련도 | 사용자가 혼자서도 해낼 수 있었는지, 질문과 답변을 각각 이해하는 데 필요한 교육 연수 |
| 사용 목적 | 업무, 학업, 개인 용도 중 어디에 해당하는지 |
| AI 자율성 | 일하는 방법을 Claude가 얼마나 재량껏 정할 수 있었는지 |
| 과업 성공 여부 | 대화에 비춰 볼 때 Claude가 요청을 성공적으로 마쳤는지 |

다섯 항목 중 앞의 두 항목에는 각각 세 가지 질문이 들어갑니다. 그래서 연구진이 최종적으로 사용한 분류기는 모두 아홉 개입니다. 이 중 성공 여부는 대화를 읽고 ‘예’ 또는 ‘아니요’로 답하는 질문입니다. (출처: [보고서 표 2.1, 실제 분류 질문](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=20) · [보고서 2장, 분류기 선정과 검증](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report#chapter-2-introducing-economic-primitives))

## 자율성이 같아도 성공률은 달랐다

![Claude.ai의 소프트웨어 개발 대화와 일상 관리 대화에서 자율성은 각각 3.5점, 성공률은 각각 61%와 78%로 추정됐다]({{ site.baseurl }}/img/reviews/2026/anthropic-research-indexjan/success.png)

그림 2.2의 두 요청 집단을 비교했습니다. 자율성은 5점 척도의 평균이고 성공률은 성공으로 분류한 대화의 비율입니다. (출처: [보고서 그림 2.2](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=25))
{: .caption}

그림 2.2에서 Claude.ai 전체 표본은 999,875건입니다. 그중 소프트웨어를 개발하거나 오류를 고치고 성능을 개선하는 대화는 147,984건, 일상 관리 대화는 26,460건입니다. 두 집단 모두 평균 자율성이 3.5점으로 표시됐는데, 성공으로 판정한 비율은 일상 관리 쪽이 17%포인트 높았습니다. (출처: [보고서 그림 2.2, 집단별 대화 건수와 평균](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=25))

여기서 자율성은 **어떻게 할지 결정할 재량**입니다. 예를 들어 사용자가 “이 재료로 예산 안에서 알아서 짜 줘”라고 하면 메뉴 구성은 Claude에 맡긴 셈입니다. 그렇다고 결과가 예산을 지켰다는 보장까지 생기지는 않습니다. 두 집단의 평균이 같아도 개별 대화에서 맡긴 판단의 종류와 과업 난이도는 다를 수 있습니다. (출처: [보고서 표 2.1, AI autonomy와 Task success](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=20))

## 비슷한 15분에 담긴 차이

![AI 없이 전문가가 일하는 경우와 AI를 쓰는 경우의 추정 시간을 개발과 일상 관리로 나누어 비교한 표]({{ site.baseurl }}/img/reviews/2026/anthropic-research-indexjan/time.png)

전문가 혼자 일할 때의 추정 시간은 시간 단위로, AI를 쓴 사람의 추정 시간은 분 단위로 표시했습니다. (출처: [보고서 그림 2.2, Human time과 Human and AI time](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=25))
{: .caption}

AI를 쓴 사람에게 걸렸을 것으로 추정한 시간은 개발 15.8분, 일상 관리 14.7분이었습니다. 반면 필요한 지식과 자료를 갖춘 전문가가 AI 없이 처리한다고 가정하면 각각 3.3시간, 1.8시간으로 벌어집니다. 앞뒤 수치를 빼서 한 개발자가 실제로 아낀 시간이라고 하면 곤란합니다. 같은 사람이 두 조건에서 일하는 모습을 재서 비교한 실험이 아니기 때문입니다. (출처: [표 2.1, 두 시간 추정의 조건](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=20) · [그림 2.2, 집단별 추정 시간](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=25))

개발 대화의 질문을 이해하는 데 필요한 교육 연수는 평균 13.8년, 일상 관리 질문은 9.1년으로 추정했습니다. **누가 질문했는지와 질문을 이해하는 데 무엇이 필요한지는 다릅니다.** 같은 개발자도 저녁 메뉴를 물을 수 있죠. 또 일상 관리 대화의 17%는 업무 용도로 분류됐습니다. 대화 주제만으로 사용 목적을 정할 수 없다는 얘기입니다. (출처: [보고서 그림 2.2, Human education과 Work use](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=25))

## API 요청 뒤의 대화는 어디까지 보였을까

![Claude.ai에서는 여러 차례 주고받은 대화를 볼 수 있지만 API에서는 요청과 응답 한 쌍씩만 분석한 차이]({{ site.baseurl }}/img/reviews/2026/anthropic-research-indexjan/channel.png)

추가 질문을 주고받는 가상 사례로 두 채널에서 연구진이 관찰할 수 있는 범위를 표시했습니다. (출처: [보고서 26쪽, Claude.ai와 API의 기록 단위](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=26))
{: .caption}

처음 코드 예시에서 사용자가 “여전히 합계가 두 배예요”라고 다시 묻고, 다음 수정안에서 “이제 맞네요”라고 답하면 성공을 판단할 단서가 생깁니다. Claude.ai에서는 이런 후속 대화를 볼 수 있습니다. 반면 연구진이 분석한 API 기록에는 앞뒤 요청을 연결할 정보가 없어 입력과 응답 한 쌍씩만 볼 수 있었습니다. (출처: [보고서 2장, 플랫폼별 분석 단위](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report#chapter-2-introducing-economic-primitives))

전체 성공률 추정치는 Claude.ai 67%, API 49%였습니다. 업무용으로 분류된 비중부터 각각 46%와 74%로 달랐습니다. 같은 일을 두 채널에 나눠 맡긴 실험이 아니어서 추가 대화 덕분에 성공률이 18%포인트 올랐다고 해석할 근거는 부족합니다. (출처: [보고서 26쪽, 채널별 과업 구성과 성공률](https://assets.claude.com/096d94c1a91c6480806d8f24b2344c7e2a4bc666.pdf#page=26))

연구진은 Claude.ai에서 사용자가 피드백을 남겨 열람이 허용된 소수의 대화를 사람이 읽고 분류 결과와 대조했습니다. API 쪽은 내부 자료와 합성 데이터를 사용했습니다. 보고서도 이 검증 자료가 실제 이용 전체를 대표하지는 않는다고 밝힙니다. (출처: [보고서 2장, Selecting and validating the new measures](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report#chapter-2-introducing-economic-primitives))

처음의 코드 요청으로 돌아가 보죠. “합계가 왜 두 번 더해지나”라는 질문에 원인을 제대로 설명했다면 대화에서 맡긴 일은 끝났을 수 있습니다. 그 코드가 실제 서비스에서 고쳐졌는지까지 묻는다면 테스트 결과나 배포 기록이 더 필요합니다. 61%를 읽을 때 먼저 확인할 건 연구진이 어디까지를 한 건의 성공으로 셌느냐입니다.
