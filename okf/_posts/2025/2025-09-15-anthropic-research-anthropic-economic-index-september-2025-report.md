---
type: "Blog Post"
title: "[Anthropic][Economics] (25.09.15) 클로드 API의 자동화 비중 77%, 무엇을 센 걸까?"
description: "앤트로픽의 2025년 9월 경제 지수 보고서에서 클로드 API 기록과 업무 유형을 각각 어떻게 집계했는지 확인하고, 자동화 비중과 사용 비용을 해석한다."
date: "2025-09-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/anthropic-economic-index-september-2025-report"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T07:29:01+09:00"
sources:
  - id: "article-1e5214f7-2c87-4d05-9cc4-c4470969d12e"
    resource: "https://www.anthropic.com/research/anthropic-economic-index-september-2025-report"
    title: "Anthropic Economic Index report: Uneven geographic and enterprise AI adoption"
    last_modified: "2026-10-23T20:56:15Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-enterprise/cover.jpg"
---

쇼핑몰에 “어제 받은 신발을 반품하고 싶어요”라는 문의가 들어왔다고 해 보자. 쇼핑몰은 클로드 API로 문의 내용을 분류한다. 클로드가 `반품`이라고 답하면 담당자가 주문 내역을 확인하고 수거와 환불을 처리한다.

이 과정에서 클로드가 맡은 분류는 한 번에 끝났다. 고객 입장에서는 이제 반품 절차를 시작한 참이다. 이때 어디까지 자동화했다고 얘기할 수 있을까?

앤트로픽이 2025년 9월에 발표한 경제 지수 보고서에는 **API 기록의 77%에서 자동화 패턴이 나타났다**고 적혀 있다. 같은 절에 있는 산점도를 보면 자동화가 우세한 비율이 97.9%로 나온다. 두 숫자가 왜 다른지 알려면 먼저 보고서에서 무엇을 한 건으로 셌는지 봐야 한다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report) · [API의 자동화와 협업](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#automation-vs-augmentation-among-api-transcripts))

## API 기록 한 건에 어디까지 담길까?

보고서 3장 각주 2에 따르면 앤트로픽은 2025년 8월에 자사가 직접 제공하는 API(1P API)의 사용 기록 100만 건을 무작위로 뽑았다. 표본을 추출한 고객사 집단은 이 API 사용량의 절반가량을 차지한다. 여기서 절반은 고객사 수를 기준으로 계산한 값이 아니다. (출처: [보고서 3장과 각주 2](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#chapter-3-api-enterprise-deployment-of-claude))

기록 한 건은 요청과 응답 한 쌍이다. 여러 차례 주고받은 대화 중간의 한 쌍일 수도 있다. 맨 앞의 예시라면 고객의 문의를 담은 요청과 `반품`이라는 응답이 한 쌍이다. 담당자가 다음 화면에서 분류를 수정했는지, 고객이 환불까지 며칠을 기다렸는지는 이 한 쌍에 나오지 않는다. (출처: [API 표본의 관측 단위](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#chapter-3-api-enterprise-deployment-of-claude))

연구진은 사용자가 클로드에 일을 맡기는 경우와 클로드와 함께 결과물을 다듬거나 설명을 듣는 경우를 구분했다. 보고서에서 말하는 자동화(automation)와 협업(augmentation)이다. (출처: [1장 상호작용 유형 정의](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#directive-automation-is-accelerating))

| 분류 | 사용 방식 | 고객 문의에 적용한 가상 예시 |
| --- | --- | --- |
| 자동화 | 직접 지시 | 문의를 읽고 분류값 하나를 반환해 달라고 한다. |
| 자동화 | 피드백 루프 | 분류값을 시스템에 넣은 뒤 오류가 나면 그 결과를 돌려주고 다시 분류하게 한다. |
| 협업 | 학습 | 교환과 반품의 기준이 어떻게 다른지 물어본다. |
| 협업 | 함께 수정하기 | 답변 초안을 놓고 고객에게 안내할 순서를 같이 다듬는다. |
| 협업 | 검토 | 담당자가 쓴 답변에 빠진 안내가 있는지 확인을 부탁한다. |

![API 표본에서 자동화 패턴을 보인 기록은 77%, 협업 패턴을 보인 기록은 12%다]({{site.baseurl}}/img/reviews/2025/anthropic-research-enterprise/rate.png)

두 막대는 각각 전체 API 표본을 기준으로 했다. (출처: [3장의 API 기록별 분석](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#automation-vs-augmentation-among-api-transcripts))
{: .caption}

두 수치를 더하면 89%다. 나머지 11%를 전부 협업에 넣거나, 두 수치의 합을 100%로 놓고 다시 비율을 구하면 보고서와 다른 질문에 답하게 된다. 또 피드백 루프도 자동화에 들어가므로 자동화 비중을 사람이 한 번도 관여하지 않은 비율로 읽기 어렵다. (출처: [기록별 비중](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#automation-vs-augmentation-among-api-transcripts) · [자동화의 세부 유형](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#directive-automation-is-accelerating))

## 기록을 세다가 업무 유형을 세면 생기는 차이

이번엔 기록을 업무별로 묶어 보자. 설명을 위해 문의 분류와 문서 요약 두 종류의 업무만 있고, 기록은 모두 자동화 또는 협업으로 구분된다고 가정했다.

![문의 분류 10건 중 6건과 문서 요약 5건 중 3건이 자동화인 가상 사례]({{site.baseurl}}/img/reviews/2025/anthropic-research-enterprise/toy.png)

남색 점은 자동화, 초록색 점은 협업이다. 숫자는 집계 방식을 설명하려고 만든 예시다. (출처: [업무 유형별 집계 기준](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#automation-vs-augmentation-among-api-transcripts))
{: .caption}

기록을 하나씩 세면 총 15건 중 자동화가 9건이다. 비율은 60%다. 이번엔 각 줄에서 남색 점이 초록색 점보다 많은지만 보면 된다. 문의 분류는 6대 4, 문서 요약은 3대 2로 둘 다 남색 점이 많다. **자동화 비중이 더 큰 업무 유형은 두 개 중 두 개, 즉 100%**다. 이 경우에도 사람이 클로드와 함께 일한 기록은 여섯 건이나 남아 있다.

실제 분석에서는 미국의 직업 정보 데이터베이스인 O*NET의 업무 유형을 썼다. 산점도에서 점 하나가 업무 유형 하나다. 가로축은 해당 유형에서 자동화가 차지한 비중이고 세로축은 협업 비중이다. 대각선 아래에 있는 점은 가로축 값이 더 크다. 개인정보 보호를 위해 특정 사용 방식의 비중이 제공되지 않은 경우에는 이 그림에서 해당 값을 0으로 처리했다. (출처: [업무 유형별 산점도와 설명](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#automation-vs-augmentation-among-api-transcripts))

![자동화가 우세한 업무 유형의 비율은 직접 제공 API에서 97.9%, Claude.ai에서 47.0%다]({{site.baseurl}}/img/reviews/2025/anthropic-research-enterprise/dominant.png)

원문 본문에는 API 쪽이 97%로 적혀 있다. 여기서는 두 패널 모두 산점도 범례에 적힌 값을 옮겼다. (출처: [API와 Claude.ai의 산점도](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#automation-vs-augmentation-among-api-transcripts))
{: .caption}

업무 유형을 하나씩 세면 하루에도 수없이 반복하는 일이나 가끔 하는 일이나 한 표씩 갖는다. 실제로 사용량이 적은 순으로 업무 유형을 늘어놓고 아래쪽 80%를 전부 합쳐도 API에서는 사용량의 10.5%, Claude.ai에서는 12.7%밖에 되지 않았다. 어떤 단위로 집계하는지에 따라 자주 하는 일이 결과에 미치는 영향이 달라진다. (출처: [그림 3.4의 로렌츠 곡선](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#occupational-segmentation-vs-task-specialization))

## 많이 쓰는 일은 비용도 낮았을까?

API 사용량의 44%가 컴퓨터·수학 직군에 해당하는 업무였다. 보고서에 따르면 이 직군의 업무당 평균 API 비용은 영업 직군보다 50% 넘게 높았다. 많이 쓰는 일이 꼭 저렴한 건 아니라는 얘기다. (출처: [직종별 사용량 그래프](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#specialized-use-among-anthropic-api-customers) · [직종별 비용 비교와 각주 12](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#cost-per-task-and-substitution-patterns-across-tasks))

여기서 비용은 업무별로 요청과 응답에 들어간 토큰에 따라 달라진다. 연구진은 각 업무의 평균 API 비용을 전체 업무 유형의 평균 비용으로 나눠 지수를 만들었다. 이때 전체 평균은 호출이 많은 업무에 더 큰 가중치를 주지 않고 계산했다. (출처: [API 비용 지수 산식](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#cost-per-task-and-substitution-patterns-across-tasks))

- 직종별로 묶어서 보면 평균 비용 지수가 1% 높을 때 사용 비중도 약 3% 높은 경향이 있었다.
- API와 Claude.ai에 모두 등장한 업무만 놓고 직종과 Claude.ai에서의 상호작용 유형별 비중, 해당 비중의 누락 여부를 반영하니 비용 지수가 1% 높을 때 사용 빈도는 0.29% 낮은 경향이 있었다. (출처: [두 비용 그래프와 각주 11~13](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#cost-per-task-and-substitution-patterns-across-tasks))

두 번째 분석에서는 비교 대상도 바뀌고 통계적으로 고려한 조건도 늘었다. 앤트로픽은 이 결과를 예비 분석으로 소개한다. 같은 업무를 하던 고객에게 실제로 요금을 올려 받고 호출이 얼마나 줄었는지 살펴본 실험과는 차이가 있다. (출처: [업무별 비용과 사용 빈도 분석](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#cost-per-task-and-substitution-patterns-across-tasks))

비용만 보고는 알기 어려운 조건도 있다. 예를 들어 거래처별 영업 전략을 짜려면 고객 관리 시스템에 남은 정보 외에 담당자만 아는 사정이 필요할 수 있다. 지난 미팅에서 고객이 어떤 조건에 특히 민감했는지 아무 데도 남기지 않았다면, 모델을 호출하기 전에 그 정보를 모으는 일부터 해야 한다. (출처: [영업 전략과 맥락 정보 사례](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report#the-more-claude-does-the-more-claude-needs-to-know))

다시 반품 문의로 돌아가 보자. 자동 분류가 상담팀에 얼마나 도움이 됐는지 궁금하다면, 분류를 마친 뒤의 기록을 더 보고 싶다. 담당자가 잘못 배정된 문의를 몇 건이나 옮겼는지, 고객이 환불받기까지 걸린 시간이 얼마나 달라졌는지 말이다. API 기록에서 자동화가 관측된 비율과 고객의 일이 끝나는 데 걸린 시간은 이렇게 서로 다른 곳에서 확인해야 한다.
