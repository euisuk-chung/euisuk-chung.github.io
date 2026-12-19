---
type: "Blog Post"
title: "[Anthropic][Economics] (26.04.22) AI로 시간을 아낀 사람들은 일자리도 더 걱정했나"
description: "Claude 사용자 약 8만 1천 명의 응답에서 생산성 체감과 일자리 우려가 함께 나타난 결과를 설명합니다."
date: "2026-04-22"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/81k-economics"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-e1d31f17-9f7f-4630-960d-02f5d9d135e4"
    resource: "https://www.anthropic.com/research/81k-economics"
    title: "What 81,000 people told us about the economics of AI"
    last_modified: "2026-11-18T17:12:33.284Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-jobs/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-81k-economics/"
---

회계 업무를 하던 한 응답자는 두 시간 걸리던 일을 15분 만에 끝내는 도구를 만들었습니다. 다른 응답자인 시장조사 담당자는 AI 덕분에 실력이 늘었다면서도, 나중에는 AI가 자기 일을 대신할지 모른다고 했습니다. 도움을 받았다는 말과 일자리가 걱정된다는 이야기가 한 인터뷰 안에서도 나왔습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/81k-economics))

## 같은 사람이 도움과 불안을 함께 말합니다

앤스로픽은 Claude 개인 계정으로 인터뷰에 자원한 80,508명의 답변을 다시 분석했습니다. 이때 **AI가 일자리 전반에 미칠 영향**과 **내 일자리가 이미 줄고 있거나 곧 줄어들 것이라는 걱정**을 구분해야 합니다. 응답자의 약 5분의 1이 경제적 대체에 대한 우려를 언급했지만, 여기에는 신입 채용이 줄까 봐 걱정하는 사람처럼 본인 이외의 일자리를 이야기한 경우도 들어갑니다. (출처: [우려를 분류한 기준](https://www.anthropic.com/research/81k-economics#who-worries-about-job-displacement) · [참여 인원과 분석팀, 보고서 12쪽](https://assets.claude.com/3a8d990bc90098038eabd77b0d12ff636ed58d50.pdf#page=12))

그림 6에서는 본인의 일자리를 언급한 경우로 범위를 좁혔습니다. 연구진은 인터뷰에서 드러난 업무 속도 변화를 1점부터 7점까지로 분류했습니다. 1점은 일이 훨씬 느려졌다는 뜻이고, 4점은 변화가 없는 경우, 7점은 훨씬 빨라진 경우입니다. 각 그룹에서 자기 일자리가 이미 대체되거나 크게 줄고 있다거나, 가까운 시일 안에 그럴 것이라고 말한 사람이 얼마나 되는지 봤습니다. (출처: [업무 속도와 일자리 우려](https://www.anthropic.com/research/81k-economics#scope-and-speed) · [분류 기준, 보고서 4쪽](https://assets.claude.com/3a8d990bc90098038eabd77b0d12ff636ed58d50.pdf#page=4))

![업무 속도 변화 1점과 7점에서 본인의 일자리를 걱정한 비율이 모두 4%를 넘고 2점에서 가장 낮은 그래프](/img/reviews/2026/anthropic-research-jobs/speed.png)

속도 변화에 따른 일자리 대체 우려. 원문 그림 6의 눈금과 막대 높이에서 읽은 근삿값으로 다시 그렸습니다. (출처: [그림 6, 보고서 10쪽](https://assets.claude.com/3a8d990bc90098038eabd77b0d12ff636ed58d50.pdf#page=10))
{: .caption}

두 번째 막대부터 읽으면 일의 속도가 빨라질수록 우려를 언급하는 비율이 높아집니다. 그런데 **맨 왼쪽 막대도 4%를 넘습니다.** 일을 더디게 만든 도구를 왜 걱정했을까요? 일부 작가와 미술가는 AI의 표현 방식이 경직돼 있어 본인 작업에는 도움이 되지 않는다고 했습니다. 그래도 업계에 AI가 널리 쓰이면 일거리를 구하기가 더 어려워질 수 있다고 봤습니다. (출처: [창작자 인터뷰와 그림 6 해설](https://www.anthropic.com/research/81k-economics#scope-and-speed))

## 직업을 밝힌 사람은 얼마나 됐을까

연구진은 각 직업에 속한 업무 중 실제로 Claude가 쓰이는 비중을 나타내는 지표인 **관측 노출도(Observed Exposure)**를 인터뷰와 연결했습니다. 직업별로 보면 노출도가 10%포인트 높을 때 본인의 일자리 대체 우려를 언급한 비율은 평균 1.3%포인트 높았습니다. 노출도 상위 25%에서는 하위 25%보다 우려를 세 배 자주 언급했습니다. 여기서 세 배는 응답에 나타난 빈도의 차이입니다. 이 자료로 실제 실직 확률을 계산할 수는 없습니다. (출처: [직업별 노출도와 우려, 그림 1](https://www.anthropic.com/research/81k-economics#who-worries-about-job-displacement))

이 결과를 읽을 때는 직업을 어떻게 알아냈는지도 살펴볼 만합니다. 아래 비율은 전체 응답자를 기준으로 합니다. (출처: [직업 분류 절차, 보고서 14쪽](https://assets.claude.com/3a8d990bc90098038eabd77b0d12ff636ed58d50.pdf#page=14))

| 인터뷰에서 얻은 정보 | 비율 | 처리 방식 |
| --- | ---: | --- |
| 직업을 직접 언급 | 약 11% | 본인이 밝힌 직업 사용 |
| 업무 맥락에서 추정 가능 | 약 28% | Claude가 답변 속 단서로 분류 |
| 판단하기 어려움 | 약 61% | 직업을 미상으로 둠 |

예를 들어 환자와 대화할 때 도움을 받고 싶다는 말만으로 그 사람이 의사인지 확신하기는 어렵습니다. 연구진은 이런 추정이 결과를 좌우했는지 알아보려고 직접 직업을 밝힌 약 11%만 따로 분석했습니다. 그때도 직업 노출도와 우려 사이의 관계는 같은 방향으로 나타났습니다. 경력 단계는 전체의 절반 정도에서 파악할 수 있었고, 그중 경력 초반 응답자가 고경력자보다 일자리 걱정을 더 자주 언급했습니다. (출처: [직업 분류 재검증](https://assets.claude.com/3a8d990bc90098038eabd77b0d12ff636ed58d50.pdf#page=14) · [경력 단계별 비교, 그림 2](https://www.anthropic.com/research/81k-economics#who-worries-about-job-displacement))

## 생산성을 신규 과업까지 넓혀 읽습니다

인터뷰에서 생산성 효과를 분명히 언급한 사람 중 48%는 **전에 못 하던 일을 하게 된 것**을, 40%는 **하던 일을 빨리 끝낸 것**을 주된 이점으로 꼽았습니다. 비개발자가 직접 웹 서비스를 만들게 된 경험은 앞쪽에, 처음에 나온 회계 업무 사례는 뒤쪽에 들어갑니다. 여러 효과를 이야기한 경우에는 분류기가 가장 강조한 한 가지를 골랐습니다. (출처: [생산성 변화 유형, 그림 5](https://www.anthropic.com/research/81k-economics#scope-and-speed) · [분류 프롬프트, 보고서 15쪽](https://assets.claude.com/3a8d990bc90098038eabd77b0d12ff636ed58d50.pdf#page=15))

속도와 생산성을 모두 7단계로 평가했지만 **변화가 없다**는 답은 속도에서 4점, 생산성에서 2점입니다. 생산성을 판단할 만한 언급이 없는 응답도 42%였습니다. 이 조사에서 나온 생산성 평균 5.1점을 속도 그래프 위에 그대로 올려놓거나, 시간 단축률로 바꿔 읽으면 안 되는 이유입니다. (출처: [생산성 평가 기준](https://www.anthropic.com/research/81k-economics#who-benefits-from-ai) · [업무 속도 평가 기준](https://www.anthropic.com/research/81k-economics#scope-and-speed))

처음의 회계 업무 사례로 돌아가면 두 시간과 15분의 차이는 105분입니다. 그 시간이 본인에게 돌아갔는지, 다른 일로 채워졌는지는 별개의 질문입니다. 누가 이득을 봤는지 언급한 인터뷰는 전체의 4분의 1 정도였고, 그중 10%는 고용주나 고객이 더 많은 일을 요구해 실제로 더 많은 결과물을 받았다고 답했습니다. 개인 계정 사용자들이 자발적으로 나눈 이야기인 만큼, 기업 계정 사용자에게 같은 질문을 직접 던졌을 때도 이 비율이 유지될지는 확인이 필요합니다. (출처: [이익이 돌아간 곳, 그림 4](https://www.anthropic.com/research/81k-economics#who-benefits-from-ai) · [표본과 해석의 한계](https://www.anthropic.com/research/81k-economics#discussion))
