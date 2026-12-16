---
type: "Blog Post"
title: "[Anthropic][Uncategorized] (25.04.08) 대학생은 AI와 어떻게 공부할까"
description: "Anthropic이 대학 계정의 학업 대화 57만여 건을 분석해 학생들이 Claude에 맡기는 일과 과목별 차이를 살펴봤다."
date: "2025-04-08"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T12:02:12+09:00"
sources:
  - id: "article-ce13b53f-abd9-467c-90ba-e44b109d4fad"
    resource: "https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude"
    title: "Anthropic Education Report: How university students use Claude"
    last_modified: "2026-12-01T13:27:44.421Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-students/cover.jpg"
---

“이 함수가 왜 틀렸는지 알려 줘.” 프로그래밍 수업을 듣는 두 학생이 똑같은 질문을 보냈다. 한 사람은 밤새 코드를 고쳐도 테스트 하나가 계속 실패한다. 다른 한 사람은 집에서 치르는 시험을 막 시작했다. 수업 규정상 시험 중에는 AI를 쓸 수 없다. 질문만 읽어서 둘을 구별할 방법이 있을까?

Anthropic이 2025년 4월 공개한 교육 보고서에는 얼핏 이 질문에 답이 될 만한 숫자가 나온다. 학업 대화의 약 **47%**에서 학생은 원하는 답이나 결과물을 바로 요청했다. 이 비율을 부정행위의 규모로 읽으면 앞의 두 학생을 한데 묶게 된다. 연구진이 대화에서 읽어 낸 것은 학생이 Claude에 어떤 도움을 청했는지까지다. 과제 규정이나 제출물은 볼 수 없었다. (출처: [대화 방식과 부정행위의 구분](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#how-students-interact-with-ai))

## 대화 57만 건을 어떻게 골랐을까

출발점은 세계 각지의 대학 등 고등교육기관 이메일을 등록한 Claude.ai 무료·프로 계정이었다. 연구진은 익명화한 대화 약 100만 건에서 수업, 과제, 시험공부, 학술 연구 등과 관련해 학생이 도움을 구하는 것으로 보이는 대화 **574,740건**을 추렸다. 한 사람이 열 번 대화를 열었다면 열 건으로 잡힐 수 있다. 이 숫자로 몇 명이 AI를 썼는지 계산할 수는 없다. (출처: [계정 범위와 학업 관련성 필터](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#identifying-educational-ai-usage))

필터링과 주제 분류에는 Clio를 썼다. 이 도구는 여러 단계에 걸쳐 개인정보를 걸러 내고 다음 단계에 넘기는 정보를 줄인다. 예컨대 구체적인 코드와 오류 메시지가 오간 대화를 ‘코드 오류 찾기’라는 짧은 설명으로 요약한다. 비슷한 설명을 묶으면 연구진이 미리 정한 설문 문항에 없던 용도도 발견할 수 있다. (출처: [Clio의 요약과 분류 절차](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#identifying-educational-ai-usage))

학업 대화에서 가장 큰 비중을 차지한 일은 학습 자료를 만들거나 다듬는 일이었다. 여기에는 학생이 스스로 풀어 볼 연습문제를 만드는 일도 들어간다. 자료를 만들었다는 기록만으로 학생이 풀이까지 맡겼다고 짐작하기 어려운 이유다. (출처: [학생들이 요청한 작업](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#what-are-students-using-ai-for))

| 요청한 일 | 학업 대화 중 비중 | 예시 |
| --- | ---: | --- |
| 학습 자료 작성과 수정 | 39.3% | 연습문제 출제, 에세이 교정, 강의 자료 요약 |
| 기술적 설명과 풀이 | 33.5% | 코드 디버깅, 알고리즘 구현, 수학 문제 풀이 |
| 데이터 분석과 시각화 | 11.0% | 데이터에서 패턴을 찾고 그래프로 표현하기 |

위 표는 보고서에 실린 상위 세 항목을 발췌했다. 연구 설계와 도구 개발, 기술 도해 작성, 번역과 교정 같은 요청도 있었다. (출처: [작업별 비중](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#what-are-students-using-ai-for))

## 바로 답을 구할까, 함께 풀어 갈까

연구진은 학생이 도움을 받는 방식과 얻으려는 결과를 따로 분류했다. 첫 번째 기준은 원하는 것을 바로 요청하는지(Direct), 대화를 주고받으며 답을 찾아가는지(Collaborative)다. 두 번째 기준은 문제를 풀거나 설명을 듣고 싶은지(Problem Solving), 글이나 발표 자료처럼 쓸 수 있는 결과물을 만들고 싶은지(Output Creation)다. 두 기준을 교차하면 네 칸이 생긴다. (출처: [대화 유형의 두 축](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#how-students-interact-with-ai))

![문제 풀이와 결과물 작성을 각각 바로 요청하는 경우와 대화로 다듬는 경우]({{site.baseurl}}/img/reviews/2025/anthropic-research-students/modes.png)

네 유형의 비중은 각각 23~29%였다. 분류 기준에 맞춰 예시를 새로 썼다. (출처: [대화 분류표](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#how-students-interact-with-ai))
{: .caption}

처음에 나온 코드 질문을 조금 더 구체적으로 바꿔 보자. 빈 리스트를 넣었을 때만 실패하는 함수가 있다. “`[]`를 넣어도 돌아가도록 고쳐 줘”라고 하면 바로 문제를 풀어 달라는 요청이다. “실패하는 입력을 하나씩 줘. 출력이 어떻게 나올지 내가 먼저 맞혀 볼게”라고 하면 학생과 Claude가 주고받으며 같은 문제를 푼다. 목표는 그대로인데 풀이 과정에서 학생이 할 일이 달라진다.

거꾸로, 학생이 질문을 여러 번 해도 중요한 판단을 전부 AI에 맡길 수 있다. 확률 문제에서 어떤 공식을 쓸지, 주어진 숫자 중 무엇을 대입할지, 결과를 어떻게 해석할지 차례로 물으면 대화는 길어진다. 정작 학생이 혼자서 공식을 고를 수 있는지는 여전히 모른다. 보고서도 단계별 풀이를 함께 진행한 기록만으로 학습 효과를 판단하기 어렵다고 지적한다. (출처: [협업형 대화를 해석할 때의 주의점](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#how-students-interact-with-ai))

## 컴퓨터과학 대화가 많으면 전공자도 많을까

![컴퓨터과학은 학업 대화의 38.6%, 미국 학사 학위의 5.4%를 차지했고 경영 분야는 각각 8.9%, 18.6%였다]({{site.baseurl}}/img/reviews/2025/anthropic-research-students/subjects.png)

원문의 분야별 비교 그림에서 다섯 분야를 골라 같은 척도로 다시 그렸다. (출처: [Claude.ai 대화와 미국 학사 학위 분포](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#ai-usage-across-academic-disciplines))
{: .caption}

컴퓨터과학은 학업 대화의 **38.6%**를 차지했다. 미국에서 수여한 학사 학위 가운데 컴퓨터과학의 비중은 **5.4%**였다. 원문 첫 요약에는 대화 비중이 36.8%로 적혀 있지만, 분야별 분석 본문과 원본 그림이 모두 38.6%로 일치해 이 글에서는 그 값을 썼다. (출처: [보고서 첫 요약](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude) · [분야별 분석과 원본 그림](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#ai-usage-across-academic-disciplines))

두 막대를 나눠서 “컴퓨터과학 전공자가 AI를 일곱 배 자주 쓴다”고 말할 수 있을까? 첫 번째 막대는 세계 여러 나라 대학 계정으로 나눈 대화를 주제별로 센 값이고, 두 번째 막대는 미국에서 학위를 받은 사람들의 전공 분포다. 가령 경제학과 학생이 통계 과제를 하다 파이썬 오류를 물어도 대화 주제는 컴퓨터과학으로 잡힐 수 있다. 연구진은 코딩에 강한 Claude의 특성과 컴퓨터과학 분야에서의 인지도를 가능한 이유로 제시했다. 어느 쪽이 얼마나 작용했는지는 따로 측정하지 않았다. (출처: [분야별 차이에 대한 해석](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#ai-usage-across-academic-disciplines) · [표본과 분류의 한계](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#limitations))

과목에 따라 네 칸 중 자주 쓰는 칸도 달랐다. 자연과학·수학에서 문제 풀이를 바로 요청한 대화는 29.7%, 함께 풀어 간 대화는 32.5%였다. 둘을 더하면 62.2%다. 반면 교육학에서는 결과물 작성이 74.4%를 차지했다. 수업 계획안과 교재를 만들어 달라는 요청이 많아 교사의 대화가 필터를 통과했을 가능성도 있다. (출처: [분야별 대화 유형 분포와 교육학 사례](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#subject-specific-ai-usage-patterns))

## 누가 분석하고 누가 만들었을까

연구진은 교육학에서 학습자의 사고 과정을 분류할 때 쓰는 블룸의 교육목표분류학(Bloom’s Taxonomy) 개정판을 **Claude의 응답**에 적용했다. 모델이 정보를 조합해 새 결과물을 만드는 ‘창안’이 39.8%, 요소를 나누고 관계를 찾는 ‘분석’이 30.2%였다. 합치면 70%다. 이 수치에서 학생이 생각할 기회를 얼마나 잃었는지 알아내려면 대화가 끝난 뒤의 일까지 알아야 한다. (출처: [Claude의 응답에 나타난 인지 활동](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#cognitive-tasks-students-delegate-to-ai))

예를 들어 AI가 데이터 분석 코드를 짜 줬다고 하자. 한 학생은 그래프를 그대로 보고서에 붙인다. 다른 학생은 이상치 하나를 뺐더니 추세선의 방향이 바뀌는 걸 보고 원자료를 다시 확인한다. Claude가 만든 코드는 같다. 두 번째 학생이 그 뒤에 한 분석은 대화 기록에 남지 않는다.

이 조사에서 관찰한 기간은 18일이다. 학기 초와 기말고사 직전의 차이는 알기 어렵고, 개인 이메일로 가입한 학생이나 다른 AI 도구를 주로 쓰는 학생도 놓친다. 수업에서 어떤 도움을 허용했는지, 학생이 최종적으로 무엇을 제출했는지, 이후 비슷한 문제를 혼자 풀 수 있었는지도 조사 범위 밖이다. (출처: [관찰 기간과 학습 성과 측정의 한계](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#limitations))

처음의 프로그래밍 수업으로 돌아가 보자. 빈 리스트에서 생기는 오류를 고친 학생에게 이번에는 원소가 하나뿐인 리스트를 보여 준다. 코드를 실행하기 전에 어느 줄을 거쳐 어떤 값이 나올지 설명해 보라고 한다. 수업 목표가 코드의 실행 과정을 이해하는 것이라면, 이 짧은 설명에서 학생이 어디까지 이해했는지 확인할 수 있다. 보고서가 남긴 학습 평가의 질문을 수업에 옮겨 본 한 가지 예다. (출처: [AI를 쓰는 수업에서의 평가 문제](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude#conclusions-and-looking-ahead) · [Anthropic Research 원문](https://www.anthropic.com/research/anthropic-education-report-how-university-students-use-claude))
