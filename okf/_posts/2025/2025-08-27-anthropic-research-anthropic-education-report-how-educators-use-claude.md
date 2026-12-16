---
type: "Blog Post"
title: "[Anthropic][Uncategorized] (25.08.27) 교수들은 채점을 AI에 얼마나 맡길까?"
description: "클로드 대화 약 7만 4천 건과 대학 교원 22명의 설문을 바탕으로 학생 평가에 AI를 쓴 비율과 최종 성적에 반영한 정도를 어디까지 알 수 있는지 살펴본다."
date: "2025-08-27"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T04:25:41+09:00"
sources:
  - id: "article-9b8064b1-d847-4cca-8008-71ec66d20026"
    resource: "https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude"
    title: "Anthropic Education Report: How educators use Claude"
    last_modified: "2026-12-01T13:29:32.658Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-educators/cover.jpg"
---

교수가 클로드에게 “이 보고서에서 근거가 약한 부분을 짚어 줘”라고 했다고 하자. 답변을 읽고 학생에게 돌려줄 코멘트를 직접 썼을 수도 있고, 클로드가 쓴 문장을 그대로 붙여 넣었을 수도 있다. 대화 기록만 보면 둘을 구분하기 어렵다.

앤트로픽이 2025년 8월 발표한 교육 보고서에는 꽤 신경 쓰이는 숫자가 하나 나온다. 학생 기록 관리와 학업 평가에 관한 대화에서 **자동화 비중이 48.9%**였다. 그럼 교수들이 채점의 절반쯤을 AI에 맡긴 걸까? 이 숫자가 나온 그래프까지 가려면 두 번에 걸쳐 분모를 좁혀야 한다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude) · [업무별 협업과 자동화 도표](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#the-augmentation-automation-spectrum))

## “이 개념을 설명해 줘”라고 한 사람은 교수일까, 학생일까?

연구진은 2025년 5월 22일부터 6월 2일 사이에 고등교육기관 이메일과 연결된 Claude.ai 무료 및 Pro 계정에서 오간 대화를 분석했다. 원문 각주에 따르면 분석 기간은 11일이다. 당시 클로드는 가입자에게 직업을 따로 묻지 않았다. 대학 이메일이 있다고 전부 교수로 셀 수는 없으니 대화에서 교육자가 하는 일을 찾았다. (출처: [연구 방법과 표본](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#identifying-educators-use-of-claude) · [분석 기간을 밝힌 각주 1](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#footnote-1))

![대학 이메일에 연결된 계정의 대화에서 교육자가 하는 업무를 골라 약 7만 4천 건을 남긴 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-educators/filter.png)

해당 계정에서 오간 대화의 약 1.5%가 선별 조건을 통과했다. (출처: [연구진이 밝힌 선별 방식의 한계](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#limitations-and-considerations))
{: .caption}

가령 “여기 있는 내용으로 다음 학기 강의계획서를 짜 줘”라는 요청은 수업을 준비하는 사람의 일로 볼 만하다. 그런데 “이 개념을 쉽게 설명해 줘”라고 했다면 어떨까? 과제를 하던 학생일 수도, 다음 학기에 새 과목을 맡은 교수일 수도 있다. 연구진은 교육자가 한 요청인지 확실하지 않으면 제외하도록 했다. 이렇게 선별한 **대화가 약 7만 4천 건**이다. 한 교수가 대화를 여러 번 했다면 그만큼 여러 건으로 잡힌다. (출처: [대화 선별 기준을 공개한 각주 2](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#footnote-2) · [분석 대상](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#identifying-educators-use-of-claude))

미국 노스이스턴대에서 AI를 일찍 도입한 교원 22명에게 따로 물어보니 AI를 쓰는 시간의 평균 29%를 자신의 공부에 쓴다고 답했다. 정작 앞의 대화 분석에서는 누가 공부하는지 가려내기 어려워 이 용도를 따로 조사하지 않았다. 설문에서 꽤 큰 비중을 차지한 일이 대화 통계에는 안 잡힌 셈이다. (출처: [설문 참여자](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#identifying-educators-use-of-claude) · [자기 학습에 쓴 시간과 분석 범위](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#common-uses-among-educators))

## 대화 100건 중 7건은 학생 평가에 관한 얘기였다

연구진은 미국 노동부의 직업 정보 데이터베이스 O\*NET에서 대학 교육·행정 업무 목록을 가져와 각 대화에 가장 잘 맞는 일을 골랐다. 가장 많이 나온 건 교육과정 개발이었다. (출처: [대화별 업무 분류 방법](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#identifying-educators-use-of-claude))

![선별한 전체 대화에서 교육과정 개발 57%, 학술 연구 13%, 학생 평가 7%를 차지한 막대그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-educators/uses.png)

약 7만 4천 건 중 비중이 가장 큰 용도 세 가지다. (출처: [교육자들이 클로드에 가장 많이 요청한 일](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#common-uses-among-educators))
{: .caption}

교육과정 개발에는 학생들이 풀 객관식 문제를 만드는 일도 들어간다. 여기서 한발 더 나가 클로드의 Artifacts로 학생이 답을 고르면 바로 설명이 뜨는 퀴즈를 만든 경우도 있었다. 교수 입장에서는 미리 문제와 해설을 준비한 셈이고, 학생 입장에서는 그 자리에서 자기 답을 확인할 수 있다. (출처: [상위 세 가지 용도 도표](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#common-uses-among-educators) · [교원들이 직접 만든 수업 도구](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#how-educators-are-building-custom-tools-with-ai))

## 48.9%는 어디서 나왔을까?

두 번째 그래프에서는 질문이 바뀐다. 이제 같은 업무를 놓고 사람이 AI와 함께 다듬어 갔는지(augmentation), AI에 일을 맡겼는지(automation)를 본다. 가령 교수가 수업 진도에 맞춰 클로드와 몇 차례 문제를 고쳐 가면 협업에 가깝다. 조건을 한꺼번에 주고 문항 작성을 맡기면 자동화에 가깝다. 연구진은 활용 방식을 분류할 수 없는 대화를 이 그래프에서 뺐다. (출처: [협업·자동화의 정의와 도표 주석](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#the-augmentation-automation-spectrum))

| 업무 | 원문에서 강조한 방식 | 해당 업무 안에서의 비중 |
| --- | --- | ---: |
| 대학 수업과 강의 | 협업 | 77.4% |
| 연구비 제안서 작성 | 협업 | 70.0% |
| 학업 상담과 학생 지도 | 협업 | 67.5% |
| 재무 관리와 모금 | 자동화 | 65.0% |
| 학생 기록 관리와 학업 평가 | 자동화 | 48.9% |
| 입학과 등록 관리 | 자동화 | 44.7% |

각 행의 분모는 그 업무에서 활용 방식을 분류한 대화 수다. 예를 들어 수업 중에 쓸 연습 문제를 만들 때는 학생들이 어디까지 배웠고 어느 수준까지 풀 수 있는지 교수가 알려 줘야 한다. 설문에 참여한 교수 한 명이 수업을 설계할 때 AI에 맥락을 계속 알려 주는 이유로 든 얘기다. (출처: [업무별 수치와 교원 응답](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#the-augmentation-automation-spectrum))

![학생 기록과 학업 평가 대화에서 피드백 루프 8.5%와 직접 지시 40.4%를 합한 자동화 비중 48.9%]({{site.baseurl}}/img/reviews/2025/anthropic-research-educators/zoom.png)

원문 그래프에서 학생 기록과 학업 평가 행의 자동화 구간 두 개를 더했다. (출처: [업무별 활용 방식 누적 막대그래프](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#the-augmentation-automation-spectrum))
{: .caption}

첫 그래프의 7%는 전체 대화 중에서 학생 평가가 얼마나 자주 등장했는지 알려 준다. 두 번째 그래프의 48.9%는 학생 기록 관리까지 묶은 업무 안에서 자동화가 차지한 비중이다. 업무를 묶은 범위가 다르고 두 번째 그래프에서 제외한 대화 수도 따로 알려 주지 않는다. 두 수치를 곱해서 AI가 채점한 과제 수를 구할 수는 없다. (출처: [용도별 비중](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#common-uses-among-educators) · [업무별 자동화 비중](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#the-augmentation-automation-spectrum))

## 교수가 점수를 매길 때 남는 일

노스이스턴대 설문에 참여한 교수들은 여러 업무 중 채점에서 AI의 효과를 가장 낮게 평가했다. 한 교수는 AI에 논문을 채점해 보게 했지만 결과를 그대로 쓰기에는 정확도가 부족했고, 학생의 작업을 직접 읽고 평가할 책임도 자신에게 있다고 답했다. 설문에 참여한 교원과 대화 기록을 남긴 사람이 같은 집단이라고 볼 근거는 없다. (출처: [평가에 관한 교원 응답](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#the-augmentation-automation-spectrum) · [설문 표본의 한계](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#limitations-and-considerations))

다른 수업 사례도 흥미롭다. 한 교수는 데이터 분석 수업에서 코드의 쉼표나 세미콜론을 고치는 데 쓰던 시간을 분석 결과를 실제 업무에 어떻게 적용할지 토론하는 데 썼다고 한다. 학생 입장에서 보면 코드를 실행해 보이는 것과 그 결과로 어떤 결정을 내릴지 설명하는 건 꽤 다른 과제다. (출처: [수업 내용과 평가를 바꾼 사례](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#how-educators-are-rethinking-what-to-teach))

처음의 보고서로 돌아가 보자. 클로드가 근거가 약한 문단을 찾아 피드백을 썼다면 대화에는 그 초안이 남는다. 교수는 그중 몇 문장을 고쳤을까? 그 지적 때문에 실제 점수도 바뀌었을까? 이 연구에서 확인한 건 초안을 만드는 과정까지다. 학생에게 최종적으로 돌아간 피드백과 성적에 클로드의 답이 얼마나 반영됐는지는 여전히 알 수 없다. (출처: [평가 관련 대화를 해석할 때의 한계](https://www.anthropic.com/research/anthropic-education-report-how-educators-use-claude#the-augmentation-automation-spectrum))
