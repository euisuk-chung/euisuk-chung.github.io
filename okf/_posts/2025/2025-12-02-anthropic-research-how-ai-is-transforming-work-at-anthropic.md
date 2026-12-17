---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (25.12.02) 클로드가 없었어도 이 일을 했을까?"
description: "앤트로픽 직원 132명의 설문과 인터뷰, Claude Code 대화 기록을 바탕으로 AI와 함께 새로 시작한 일과 여전히 사람이 맡는 판단을 살펴본다."
date: "2025-12-02"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic"
generated:
  by: "process:anthropic-research"
  at: "2026-12-18T02:35:29+09:00"
sources:
  - id: "article-994b15ed-ff90-4bce-88c4-5ee70c1113a0"
    resource: "https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic"
    title: "How AI is transforming work at Anthropic"
    last_modified: "2026-10-23T20:56:26Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-workstudy/cover.jpg"
---

금요일마다 실험 결과를 표로 정리해서 팀에 공유한다고 하자. 실험 조건을 바꿔 가며 그래프를 비교할 수 있는 대시보드가 있으면 좋겠다. 그런데 그걸 만들려면 다음 실험을 미뤄야 한다. 이번 주도 표를 보낸다.

이러던 팀이 Claude와 함께 대시보드를 만들었다면 몇 시간을 아낀 걸까? 원래 계획대로라면 대시보드 개발에 쓸 시간은 0시간이었다. **새로 할 수 있게 된 일은 절약한 시간만 세면 빠진다.**

앤트로픽 연구진은 직원들에게 Claude의 도움을 받은 일 중에 Claude가 없었으면 아예 하지 않았을 일이 얼마나 되는지 물었다. 응답자들의 추정치는 **27%**였다. 앞의 금요일 이야기는 설문에 나온 대시보드 사례를 바탕으로 구성한 예다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) · [설문에서 나온 새 업무 사례](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#survey-data))

## 27%의 분모는 무엇일까

2025년 8월, 앤트로픽은 사내 엔지니어와 연구자 132명을 설문 조사했다. 먼저 응답한 53명과는 심층 인터뷰도 했다. 여기에 2025년 2월과 8월의 사내 Claude Code 대화 기록 총 20만 건을 분석한 결과를 더했다. (출처: [연구 개요](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#key-findings) · [참여자 모집 방법](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#appendix) · [Claude Code 사용 기록](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#claude-code-usage-trends))

설문에 등장하는 비율 세 가지를 나란히 놓으면 왜 질문을 따로 했는지 보인다. (출처: [설문 문항별 결과](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#survey-data))

| 질문 | 응답 결과 | 해석할 때 유의할 점 |
| --- | --- | --- |
| 평소 업무 중 Claude를 얼마나 쓰나 | 평균 59% | 개요에서는 약 60%로 반올림했다 |
| Claude로 처리한 일 중 Claude 없이는 안 했을 일은 | 27% | 전체 근무 시간에서 차지하는 비율은 알 수 없다 |
| 업무를 어느 정도까지 완전히 맡길 수 있나 | 절반 넘는 응답자가 0~20%를 선택 | 완전히 맡겼다고 보는 기준은 사람마다 달랐다 |

![전체 업무와 Claude가 도운 업무를 구분하고 그 안에서 새로 시작한 일 27%를 표시한 그림]({{site.baseurl}}/img/reviews/2025/anthropic-research-workstudy/scope.png)

27%는 Claude를 사용한 업무 안에서 응답자가 추정한 비중이다. (출처: [Anthropic 설문 결과 재구성](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#survey-data))
{: .caption}

59%에 27%를 곱해서 전체 업무의 약 16%가 새로 생겼다고 봐도 될까? 두 사람만 있다고 가정해 보자. 첫 번째 사람은 업무 열 건에 모두 Claude를 쓰지만 원래 할 일만 한다. 두 번째 사람은 열 건 중 두 건에 Claude를 쓰고, 그 두 건은 모두 새로 시작한 일이다. 두 사람의 평균 사용 비중은 60%, Claude를 쓴 일 중 새로 시작한 비중의 개인별 평균은 50%다. 둘을 곱하면 30%가 나온다. 그런데 실제로 새로 시작한 건 스무 건 중 두 건, 10%다. 개인별로 두 비율이 어떻게 짝을 이루는지 모르면 평균 두 개로 전체 비중을 구할 수 없다.

## 디버깅에 쓴 시간과 고친 버그 수

응답자들은 Claude 덕분에 생산성이 평균 50% 높아졌다고 추정했다. 연구진은 업무 종류별로 들인 시간과 처리한 일의 양도 따로 물었다. 원문 그림 2에서 디버깅에 쓴 시간의 평균 응답은 ‘변화 없음’에서 감소 쪽으로 조금 이동했고, 처리한 양은 증가 쪽으로 더 멀리 이동했다. 여기서 한 사람이 비교한 대상은 디버깅 업무 전반이다. 버그 하나를 고치는 데 걸린 시간을 재지는 않았다. (출처: [설문 결과와 그림 2](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#survey-data))

시간이 오히려 늘었다는 사람들도 있었다. Claude가 만든 코드를 이해하고 고치는 데 시간을 쓴 사람도 있고, 예전 같으면 중간에 포기했을 문제를 더 오래 붙들고 있었다는 사람도 있다. 둘 다 시간표에는 한 시간 더 일했다고 기록될 수 있다. 다음번에 줄이고 싶은 시간이 어느 쪽인지는 이야기를 들어 봐야 안다. (출처: [시간이 늘었다는 응답과 이유](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#survey-data))

## 기능 구현이 두 배 넘게 늘었다는 말에서 빠진 것

Claude Code 대화 기록에는 어떤 종류의 일이 등장했을까? 연구진이 두 시기의 기록에서 새 기능 구현과 설계·계획이 차지하는 비중을 비교했다. (출처: [Claude Code 사용 추이와 그림 4](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#claude-code-usage-trends))

![새 기능 구현의 비중은 14.3%에서 36.9%로, 설계와 계획은 1.0%에서 9.9%로 높아졌다]({{site.baseurl}}/img/reviews/2025/anthropic-research-workstudy/mix.png)

2025년 2월과 8월의 Claude Code 표본에서 두 업무가 각각 등장한 비율. (출처: [Anthropic 그림 4의 두 항목 재구성](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#claude-code-usage-trends))
{: .caption}

가령 한 달에 기능 구현 대화가 30건으로 똑같아도 전체 대화가 200건에서 100건으로 줄면 비중은 15%에서 30%로 뛴다. 연구진도 시기별로 표본을 뽑아 분석했기 때문에 실제로 구현한 기능 수가 얼마나 바뀌었는지까지는 알 수 없다고 설명한다. (출처: [부록의 표본 추출과 해석 한계](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#appendix))

## 사람의 입력이 줄면 검토도 줄었을까

대화 하나에서 Claude Code가 파일 수정이나 명령 실행 같은 도구 호출을 세 번 연속으로 하고, 사용자 입력을 받은 뒤 다섯 번 더 했다고 하자. 이 대화에서 가장 길게 이어진 호출은 다섯 번이다. 연구진은 이렇게 **대화마다 가장 길었던 구간을 하나씩 고른 다음 평균**을 냈다. (출처: [그림 3의 연속 도구 호출 지표](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#claude-code-usage-trends))

![대화별 최장 연속 도구 호출의 평균은 9.8회에서 21.2회로, 사람의 입력은 평균 6.2회에서 4.1회로 변했다]({{site.baseurl}}/img/reviews/2025/anthropic-research-workstudy/turns.png)

대화 기록당 평균 두 가지를 비교했다. 원문 그림 3에는 95% 신뢰구간도 표시돼 있다. (출처: [Anthropic 그림 3 가운데와 오른쪽 패널 재구성](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#claude-code-usage-trends))
{: .caption}

사용자가 대화에 끼어드는 횟수는 줄었다. 그래도 마지막에 코드 변경 내역을 읽고 테스트 결과를 확인하는 데 얼마나 걸렸는지는 대화 횟수로 알 수 없다. 인터뷰에서도 팀의 과거 설계 결정처럼 맥락을 설명하는 비용이 큰 일은 직접 처리한다는 답이 나왔다. 동료에게 하던 질문을 Claude에 먼저 물어보면서 사람과 이야기하는 기회가 줄었다고 아쉬워하는 직원도 있었다. (출처: [업무 위임과 협업에 관한 인터뷰](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#qualitative-interviews))

이 설문은 Claude를 만드는 회사 안에서 익명으로 진행하지 않았다. 응답자는 자발적으로 참여했고 1년 전의 업무 방식도 기억에 의존해 답했다. 다른 회사의 개발팀에 같은 도구를 주면 생산성이 50% 올라갈 거라고 예측하기에는 근거가 부족하다. (출처: [연구진이 밝힌 조사 한계](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic#appendix))

처음의 대시보드로 돌아가 보자. 다음 금요일 회의에서 팀원이 직접 필터를 바꿔 가며 이상한 결과를 찾아냈다면 그게 대시보드를 만든 이유일 수 있다. 반대로 아무도 열어 보지 않고 만든 사람만 매주 데이터를 갱신한다면 유지할 이유를 다시 따져 봐야 한다. 그래서 이 팀의 회고라면 “몇 시간을 아꼈나요?” 다음에 한 가지를 더 묻고 싶다. **“예전에는 못 하던 일 중에 다음 주에도 계속 쓸 게 뭐였나요?”**
