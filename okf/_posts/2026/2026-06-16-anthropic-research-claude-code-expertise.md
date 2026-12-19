---
type: "Blog Post"
title: "[Anthropic][Economics] (26.06.16) 코딩 에이전트와 사람은 어떤 결정을 나눠 했나"
description: "Claude Code 세션 약 40만 건에서 발견한 계획과 실행의 분담, 사용자 전문성과 성공 여부의 관계를 살펴봅니다."
date: "2026-06-16"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-code-expertise"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-d5b69e0e-5780-482c-af53-7bc1734734b7"
    resource: "https://www.anthropic.com/research/claude-code-expertise"
    title: "Agentic coding and persistent returns to expertise "
    last_modified: "2026-11-13T17:02:43.442Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-expertise/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-code-expertise/"
---

“강연 신청 명단에서 취소한 사람을 빼고 몇 명인지 세어 줘.”

오전 강연에 유진과 민호가 신청했다가 민호가 취소했습니다. 오후에는 유진과 소라가 신청했습니다. 유효한 신청은 세 건인데, 행사장에 올 사람은 두 명입니다. 코딩 에이전트가 어느 쪽을 답해야 할까요?

좌석을 배치하려면 오전 한 자리, 오후 두 자리가 필요합니다. 반면 종일 쓰는 명찰을 인쇄하는 거라면 유진에게 두 장을 줄 이유가 없죠. 몇 명인지 세라는 말에 빠져 있던 건 계산 결과를 어디에 쓸지였습니다.

![강연별 좌석은 시간대별로 세고 명찰은 하루에 신청자 번호당 한 장만 센다](/img/reviews/2026/anthropic-research-expertise/rule.png)

계획과 실행을 구분하려고 만든 강연 신청 예시입니다. (출처: [앤스로픽의 결정 분류 기준](https://www.anthropic.com/research/claude-code-expertise#who-decides-what))
{: .caption}

## 사용자가 방향을 잡고 모델이 세부 실행을 맡습니다

앤스로픽은 2025년 10월부터 2026년 4월까지 사용자 234,751명이 Claude Code와 주고받은 대화형 세션 398,198건을 분석했습니다. 같은 사람이 여러 번 등장할 수 있습니다. 사람이 참여하지 않은 자동 실행과 앤스로픽 내부 사용 기록은 이 표본에서 뺐습니다. 연구진은 개별 대화를 직접 읽지 않고 모델이 분류한 결과를 집계해 분석했습니다. (출처: [연구 개요](https://www.anthropic.com/research/claude-code-expertise) · [부록 2쪽 표본 구성](https://assets.claude.com/a94728142a45694292336165947f8d6e3e1a357e.pdf#page=2))

연구팀은 대화에서 중요한 결정을 추려 **무엇을 할지 정하는 계획**과 **어떻게 구현할지 정하는 실행**으로 나눴습니다. 명찰은 하루에 한 사람당 한 장만 만든다고 정하는 게 계획입니다. 어느 파일을 읽을지, 중복을 제거할 때 어떤 함수를 쓸지 고르는 게 실행이고요. 각 세션에서 사람이 내린 결정의 비중을 구해 평균을 냈더니 계획에서는 약 70%, 실행에서는 약 20%였습니다.

![계획 결정은 사람 약 70%와 Claude 약 30%, 실행 결정은 사람 약 20%와 Claude 약 80%](/img/reviews/2026/anthropic-research-expertise/parts.png)

원문 그림 2에 나온 분포를 본문의 평균값으로 요약했습니다. 막대마다 분모가 다릅니다. (출처: [그림 2와 결정 주체 분석](https://www.anthropic.com/research/claude-code-expertise#who-decides-what))
{: .caption}

두 비율의 평균을 내서 ‘전체 결정의 45%는 사람이 했다’고 하면 어떨까요? 예를 들어 계획 10건 중 7건, 실행 40건 중 8건을 사람이 결정했다면 비율은 각각 70%, 20%입니다. 하지만 합치면 총 50건 중 15건, 즉 30%입니다. 이 숫자는 분모를 설명하기 위해 가정한 값입니다. 원문에 나온 두 평균만으로는 전체 결정에서 사람이 맡은 몫을 계산할 수 없습니다.

## 직업과 분야 지식은 같은 분류가 아닙니다

강연 운영 담당자는 파이썬을 몰라도 “동명이인이 있으니 이름으로 묶지 말고 신청자 번호로 확인해 주세요”라고 지적할 수 있습니다. 반대로 코드를 잘 짜도 행사에서 명찰을 언제 새로 주는지 모르면 필요한 테스트를 놓칠 수 있습니다.

연구진은 사용자가 요구 사항을 얼마나 구체적으로 말하는지, 무엇을 검증해 달라고 하는지, 잘못된 내용을 주로 누가 바로잡는지에 따라 **해당 과제에서 드러난 전문성**을 다섯 단계로 평가했습니다. 직업은 파일의 구성이나 업무 용어 같은 단서로 별도 추정했고, 약 30%의 세션은 직업을 알 수 없어 직군 비교에서 제외했습니다. (출처: [전문성 평가 기준](https://www.anthropic.com/research/claude-code-expertise#level-of-expertise) · [직군을 추정한 방법](https://www.anthropic.com/research/claude-code-expertise#the-users))

입문 단계로 분류된 세션에서 사용자 지시 한 번당 Claude의 행동 횟수는 기하평균 4.9회였습니다. 전문가 단계에서는 11.7회였습니다. 명단을 열고, 취소한 신청을 걸러 내고, 중복을 없애는 건 모두 같은 요구 사항에서 이어질 수 있는 행동입니다. 이 횟수만으로 명찰이 제대로 나왔는지는 알 수 없습니다. (출처: [그림 3의 지시당 행동 횟수와 출력량](https://www.anthropic.com/research/claude-code-expertise#level-of-expertise))

## 테스트가 통과하면 성공일까요

연구에서 ‘검증된 성공’(verified success)으로 분류하려면 두 조건을 충족해야 합니다. 우선 대화 기록을 읽은 모델이 사용자의 목표를 달성했다고 판단해야 합니다. 여기에 관련 커밋, 테스트 통과, 사용자의 명시적인 확인처럼 결과를 뒷받침하는 뚜렷한 근거가 하나 이상 필요합니다. 목표가 분명하지 않은 약 7.7%의 세션은 성공률 분석에서 제외했습니다. (출처: [성공 판정 방식](https://www.anthropic.com/research/claude-code-expertise#success-depends-on-what-the-user-brings) · [부록 20쪽 판정 기준](https://assets.claude.com/a94728142a45694292336165947f8d6e3e1a357e.pdf#page=20))

업무 유형과 추정 가치 구간, 작업한 달, 과제 주제, 직군을 고려해 비교한 결과, 검증된 성공률은 입문 14.5%, 중급 28.3%, 전문가 32.9%였습니다. 입문과 중급의 차이는 13.8%포인트로, 중급과 전문가의 차이인 4.6%포인트보다 컸습니다.

![부록 표 A2의 조정 성공률은 입문부터 전문가까지 순서대로 14.5%, 20.9%, 28.3%, 29.5%, 32.9%](/img/reviews/2026/anthropic-research-expertise/rates.png)

부록 표 A2의 조정 성공률을 다시 그렸습니다. 막대의 오른쪽 끝은 40%입니다. (출처: [부록 27쪽 표 A2](https://assets.claude.com/a94728142a45694292336165947f8d6e3e1a357e.pdf#page=27) · [전문성별 결과 해석](https://www.anthropic.com/research/claude-code-expertise#the-returns-to-expertise))
{: .caption}

여기서 13.8%포인트는 서로 다른 세션을 비교한 값입니다. 같은 사람을 입문 때부터 중급이 될 때까지 추적해 얻은 향상 폭으로 읽을 수는 없습니다. 과제의 난이도를 완전히 맞춘 실험도 아닙니다. 전문성과 성공을 모두 같은 대화에서 추정한 만큼, 사용자가 확인한 내용을 대화에 남겼는지에 따라서도 평가가 달라질 수 있습니다. (출처: [부록 25쪽 비교 조건](https://assets.claude.com/a94728142a45694292336165947f8d6e3e1a357e.pdf#page=25) · [분류와 실제 성과에 관한 한계](https://www.anthropic.com/research/claude-code-expertise#looking-ahead))

## 작업이 중간에 막힌 경우

오류나 테스트 실패, 반복 시도 등으로 도중에 문제가 드러난 세션만 추리면 입문과 전문가의 검증된 성공률은 각각 4%, 15%였습니다. 반면 중단으로 분류된 비율은 각각 19%, 7%였습니다. 여기서 중단은 목표 달성에 실패했다고 판정했고 추가한 코드도 0줄인 경우입니다. 사용자가 왜 대화를 끝냈는지 직접 물은 결과는 아닙니다.

![문제가 생긴 세션에서 검증된 성공은 입문 4%와 전문가 15%, 중단은 입문 19%와 전문가 7%](/img/reviews/2026/anthropic-research-expertise/trouble.png)

그림 5 가운데와 오른쪽 패널에서 양 끝 단계의 조정 추정치만 옮겼습니다. 신뢰구간은 생략했습니다. (출처: [그림 5의 세션 결과](https://www.anthropic.com/research/claude-code-expertise#the-returns-to-expertise) · [부록 20쪽 중단의 정의](https://assets.claude.com/a94728142a45694292336165947f8d6e3e1a357e.pdf#page=20))
{: .caption}

직군별 비교에서는 코드를 작성한 세션으로 범위를 좁혔습니다. 검증된 성공률은 컴퓨터·수학 직군에서 34%, 직업을 추정할 수 있었던 다른 직군을 합치면 29%였습니다. 두 집단에서 각자 선택한 일을 비교한 수치라서 같은 과제를 맡겼을 때의 실력 차이까지 설명하지는 못합니다. (출처: [직군별 코딩 세션 비교](https://www.anthropic.com/research/claude-code-expertise#occupation-may-matter-less-than-expertise))

처음 명단으로 돌아가 보겠습니다. 테스트용 명단에서 모두가 강연을 하나씩만 신청했다면 신청 건수를 세는 코드도 명찰 수를 맞힙니다. 유진처럼 두 강연에 모두 오는 사람이 있어야 잘못된 계산이 드러납니다. 이때 운영 담당자가 건넬 수 있는 가장 구체적인 검증 요청은 이겁니다.

“유진은 오전에도 오후에도 자리가 있어야 해요. 그런데 명찰은 한 장만 나오는지 확인해 주세요.”
