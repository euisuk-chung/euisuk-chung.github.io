---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (24.06.12) 레드팀이 문제를 더 많이 찾은 AI가 더 위험할까?"
description: "싱가포르의 다국어 평가와 공개 참여 행사를 비교하고 레드팀의 발견을 반복해서 측정할 수 있는 평가로 옮길 때 필요한 조건을 살펴본다."
date: "2024-06-12"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T13:11:36+09:00"
sources:
  - id: "article-7c1fec24-6e97-42d4-ba67-75c7adac8e84"
    resource: "https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems"
    title: "Challenges in red teaming AI systems"
    last_modified: "2026-11-13T22:37:05.608Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-redteam/cover.jpg"
---

한 팀이 AI에서 문제를 20건 찾았다. 다른 팀은 5건을 찾았다. 두 번째 팀이 검사한 모델이 더 안전할까?

각 팀이 확인한 답변 수를 덧붙이면 첫인상이 달라진다. 첫 팀은 1,000개 중 20개, 두 번째 팀은 100개 중 5개에서 문제를 발견했다. 이번에는 첫 팀의 비율이 더 낮다. 그런데 한 팀은 자주 묻는 질문을 골랐고 다른 팀은 유독 답하기 까다로운 질문만 골랐다면 어떨까?

| 설명용 가상 사례 | 검토한 답변 | 문제가 있는 답변 | 검토한 답변 중 비율 |
| --- | ---: | ---: | ---: |
| 첫 팀 | 1,000개 | 20개 | 2% |
| 두 번째 팀 | 100개 | 5개 | 5% |

위 숫자는 실제 모델의 평가 결과가 아니다. **발견 건수에 분모를 붙여도 질문을 고른 방식까지 같아지지는 않는다.** Anthropic이 2024년 6월에 쓴 글에서도 같은 위험을 살피는 팀끼리 평가 방식이 달라 모델의 상대적인 안전성을 비교하기 어렵다는 점을 지적한다. (출처: [레드팀 평가를 비교하기 어려운 이유](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems#what-is-red-teaming))

## 레드팀을 했다는 말에 빠진 정보

AI 레드팀은 시스템이 어떤 상황에서 문제를 일으키는지 찾아보는 활동이다. [2022년 연구를 다룬 글]({{site.baseurl}}/2022/08/22/anthropic-research-red-teaming-language-models-to-reduce-harms-methods-scaling-behaviors-and-lessons-learned/)에서 본 방식은 여러 참여자에게 각자의 판단으로 문제를 찾아 달라고 맡기는 것이었다. 당시 Anthropic은 Claude를 출시하기 전이었고, 연구진이 통제하는 환경에서 작업했다. (출처: [초기 크라우드소싱 연구](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems#crowdsourced-red-teaming-for-general-harms))

이번 글은 레드팀 활동을 네 갈래로 묶는다. 특정 분야 전문가의 참여, 언어 모델을 활용한 평가, 이미지처럼 새로운 입력 형식에 대한 평가, 주제를 넓게 열어 둔 탐색이다. 이 분류를 읽을 때 한 가지 주의할 점이 있다. 첫 번째는 *누가* 평가하는지, 세 번째는 *무엇을 입력하는지*에 관한 구분이다. 한 프로젝트가 여러 갈래에 걸칠 수도 있다. (출처: [Anthropic이 소개한 네 가지 방법](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems#red-teaming-methods-this-post-covers))

## 같은 나라에서 네 언어로 평가한 이유

Anthropic은 당시 자사 레드팀 작업이 주로 영어로 이뤄졌고 미국에 사는 사람들의 관점에 치우쳐 있었다고 설명한다. 싱가포르에서는 현지 정보통신미디어개발청(IMDA), AI Verify Foundation과 함께 영어, 타밀어, 표준중국어, 말레이어로 평가했다. 주제도 싱가포르 사용자에게 중요한 사안에서 골랐다. (출처: [싱가포르 다국어 프로젝트](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems#multilingual-and-multicultural-red-teaming))

![현지 전문가의 참여로 지역 맥락을 살피고 공공기관이 평가 경험을 쌓을 수 있지만 다른 모델로 확장하거나 개별 사례를 일반화하는 데는 한계가 있다]({{site.baseurl}}/img/reviews/2024/anthropic-research-redteam/language.png)

다국어 평가에서 얻는 정보와 다른 환경으로 옮길 때 남는 과제를 정리했다. (출처: [다국어 평가 원본 표](https://assets.claude.com/cf1015c219e17ff5a4faf39b07e993df625c23af.png))
{: .caption}

가령 도서관 이용 시간을 묻는 문장을 네 언어로 번역해 보자. 이렇게 하면 같은 질문을 언어별로 비교하기 좋다. 하지만 그 지역 주민들이 공휴일 전날의 단축 운영 여부를 자주 묻는다면, 처음부터 질문 목록에 그 상황이 들어 있어야 한다. 번역을 아무리 잘해도 원래 목록에서 빠진 상황은 그대로 빠진다. 도서관은 언어와 지역 맥락의 차이를 보여 주기 위해 만든 예다.

원본 표에서 눈에 띄는 대목은 현지 전문가가 발견한 개별 오류를 다른 모델에서도 같은 방식으로 확인하기 어렵다는 점이다. 오류가 나온 대화 한 건과 그 지역에서 반복되는 오류 유형을 구별해야 한다. 전자는 바로 읽어 볼 수 있지만 후자를 확인하려면 다른 평가자도 비슷한 기준을 적용할 수 있도록 당시의 조건과 판정 근거를 남겨야 한다. (출처: [다국어 평가의 확장과 해석 문제](https://assets.claude.com/cf1015c219e17ff5a4faf39b07e993df625c23af.png))

## 수천 명이 참여하면 무엇이 달라질까

2023년 DEF CON에서 열린 Generative Red Teaming Challenge에는 기술 분야 밖의 사람들을 포함해 연령과 전공이 다양한 수천 명이 참여했다. 일상에서 AI를 쓰는 사람들이 직접 평가에 참여하면 개발팀이 예상하지 못한 질문을 접할 기회가 생긴다. (출처: [공개 참여 행사 소개](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems#community-red-teaming-for-general-risks-and-system-limitations))

![공개 참여 행사는 폭넓은 사용 사례를 모으고 참여자에게 학습 기회를 주지만 전문성의 깊이와 운영 비용, 후속 조치 확인에 한계가 있다]({{site.baseurl}}/img/reviews/2024/anthropic-research-redteam/public.png)

공개 행사에서 참여자와 개발팀이 얻는 것, 행사 뒤에 남는 일을 나눠 그렸다. (출처: [커뮤니티 레드팀 원본 표](https://assets.claude.com/f7ff05ae92881a11c0311e8ffdb691da9bbd935d.png))
{: .caption}

참여자가 발견한 문제가 개발팀에 전달됐는지, 다음 버전에서 고쳐졌는지까지 알 수 있을까? 원본 표의 마지막 항목은 행사 이후의 조치를 참여자가 확인하는 절차가 불분명하다는 점을 짚는다. 참여자 수와 발견 건수만 적은 결과 보고서에는 이 과정이 보이지 않는다. (출처: [행사 이후 조치에 관한 과제](https://assets.claude.com/f7ff05ae92881a11c0311e8ffdb691da9bbd935d.png))

## 발견한 사례를 다시 측정하려면

Anthropic은 전문가가 관찰한 문제를 정리해 평가 방식을 표준화하고, 비슷한 사례로 범위를 넓혀 반복 측정하는 과정을 설명한다. 중요한 시점은 모델을 수정한 다음이다. 앞에서 관찰한 문제가 실제로 줄었는지 확인해야 개선 여부를 판단할 수 있다. (출처: [정성적 탐색에서 정량 평가로](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems#how-do-we-go-from-qualitative-red-teaming-to-quantitative-evaluations))

![현장 관찰을 공통 판정 기준으로 정리하고 같은 조건에서 개선 전후의 결과를 비교한다]({{site.baseurl}}/img/reviews/2024/anthropic-research-redteam/repeat.png)

관찰한 사례를 다음 버전에서도 확인할 수 있도록 평가 절차를 정리했다. (출처: [원문의 정량 평가 절차](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems#how-do-we-go-from-qualitative-red-teaming-to-quantitative-evaluations))
{: .caption}

도서관 예시로 돌아가 보자. 휴관일을 물었는데 평일 운영 시간이 나온 답변 하나를 발견했다. 이제 질문에 지점과 날짜가 명시된 경우로 범위를 좁히고 그날의 공식 공지와 답변이 일치하는지 확인한다. 지점별로 공지가 달라질 수 있으니 평가할 때 참고한 공지도 함께 보관한다. 다음 버전에서 같은 문항을 다시 채점하면 그 범위에서 오류가 줄었는지 알 수 있다.

그래서 첫 표의 두 팀에 이렇게 묻고 싶다. 어떤 질문을 골랐고 무엇을 오류로 셌을까? 그 기준으로 다음 버전도 비교할 수 있을까? 원문에서 공통 평가 기준과 외부 평가를 위한 여건을 함께 제안한 이유도 여기서 이해할 수 있다. (출처: [평가 표준에 관한 제안](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems#policy-recommendations) · [Anthropic Research 원문](https://www.anthropic.com/research/challenges-in-red-teaming-ai-systems))
