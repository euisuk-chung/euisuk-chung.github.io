---
type: "Blog Post"
title: "[Anthropic][Economics] (26.10.16) 앤스로픽 안에서 일과 채용은 어떻게 바뀌었나"
description: "앤스로픽 내부의 에이전트 사용 확대와 산출량, 초급 기술직 채용 비중의 변화를 살펴봅니다."
date: "2026-10-16"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/employment-at-anthropic"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:29:49+09:00"
sources:
  - id: "article-8d15dc1c-2b77-4242-954b-5289889e0aa2"
    resource: "https://www.anthropic.com/research/employment-at-anthropic"
    title: "How employment is changing at Anthropic"
    last_modified: "2026-10-23T20:56:24Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-staffing/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-employment-at-anthropic/"
---

한 주는 168시간입니다. 그런데 앤스로픽의 엔지니어링·연구 부문에서 직원 한 명이 일주일 동안 Claude로부터 받은 출력을 다 읽으려면 **424시간**이 걸린다고 합니다. 잠을 줄여서 해결할 수 있는 양은 이미 넘어섰습니다. 그렇다면 직원들은 어떤 결과부터 확인할지 어떻게 정했을까요? (출처: [앤스로픽 사내 고용 연구](https://www.anthropic.com/research/employment-at-anthropic) · [그림 6의 부문별 읽기 시간](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))

네이선 윌머스 등 연구진은 에이전트 사용 기록과 인사 자료, 직무별 산출량, 회의 일정, 면접 평가표를 함께 분석하고 직원 17명을 인터뷰했습니다. 업무량이 늘어난 흔적은 숫자에, 그 일을 누가 어떻게 처리했는지는 인터뷰에 잘 나타납니다. 다른 기업에 적용하려면 어떤 업무가 비슷하고 어떤 검토 절차가 다른지 먼저 확인해야 합니다. (출처: [연구에 사용한 사내 자료](https://www.anthropic.com/research/employment-at-anthropic#introduction))

## 에이전트 작업시간이 늘었습니다

424시간은 직원들이 실제로 화면 앞에 앉아 있던 시간을 재서 얻은 값일까요? 연구진은 대화형 세션에서 에이전트가 출력한 토큰 수를 세고, 토큰 하나를 0.75단어로 환산했습니다. 사람이 1분에 250단어를 읽는다고 가정하면, 가령 2만 토큰은 1만 5천 단어이므로 읽는 데 한 시간이 걸립니다. 코드를 실행해 보거나 계약 조항이 맞는지 확인하는 시간은 이 계산에 들어 있지 않습니다. (출처: [그림 6의 환산 기준](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))

![주간 출력을 읽는 데 필요한 추정 시간은 재무·회계 43시간, 영업·시장 진출 35시간, 법무·정책·신뢰 26시간, 마케팅·홍보 12시간](/img/reviews/2026/anthropic-research-staffing/reading.png)

그림 6에서 네 부문의 직원 한 명당 주간 추정치를 같은 눈금으로 다시 그렸습니다. (출처: [그림 6의 각 패널 마지막 값](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))
{: .caption}

재무·회계 부문은 주 40시간을 전부 읽는 데 써도 세 시간이 모자랍니다. 그런데 에이전트 쪽에서 시간을 재 보면 정작 사람의 답을 기다리는 시간이 깁니다. 여러 번 대화를 주고받는 세션에서 전체 경과 시간의 약 80%가 대기 시간이었습니다. (출처: [세션별 대기 시간 계산과 그림 6](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))

한 사람에게 여러 에이전트가 동시에 확인을 요청하는 상황을 떠올려 보면 두 결과를 같이 이해할 수 있습니다. 2026년 8월, 직원이 직접 일을 맡긴 대화형 에이전트의 실행 시간을 모두 더한 값은 직원 근무 시간 추정치의 약 6배였습니다. 하위 에이전트까지 합산했고 30분 넘게 기다린 시간은 뺐습니다. 직원 쪽은 한 명당 주 40시간을 가정했습니다. 여섯 배는 이렇게 합산한 시간의 비율입니다. (출처: [그림 2와 실행 시간 정의](https://www.anthropic.com/research/employment-at-anthropic#is-ai-driving-productivity-increases-at-anthropic))

## 산출량과 검토의 속도가 달라집니다

![2025년 12월 대비 직원당 커밋은 5.1배, 법무 계약은 3.1배, 영업 성사 건은 1.7배, 채용 건은 1.4배](/img/reviews/2026/anthropic-research-staffing/output.png)

직무별로 2025년 12월을 1배로 놓고 추세선의 끝값을 비교했습니다. (출처: [그림 3의 직무별 산출량](https://www.anthropic.com/research/employment-at-anthropic#is-ai-driving-productivity-increases-at-anthropic))
{: .caption}

영업 담당자 한 사람이 성사시킨 거래가 1.7배로 늘었다면 어느 정도를 AI 덕분이라고 볼 수 있을까요? 판매하는 모델의 인기가 높아져도 같은 숫자가 나올 수 있습니다. 엔지니어의 커밋 수를 볼 때도 회사가 성장하면서 맡은 일이 많아진 효과와 도구를 바꾼 효과가 섞여 있습니다. 연구진이 같은 달에 같은 회사에서 일한 사람들을 비교한 이유입니다. (출처: [회사 성장과 도구 도입을 구분한 방법](https://www.anthropic.com/research/employment-at-anthropic#is-ai-driving-productivity-increases-at-anthropic))

![코딩 에이전트를 도입한 엔지니어 192명과 관찰 기간에 도입하지 않은 74명을 비교한 설계](/img/reviews/2026/anthropic-research-staffing/adopt.png)

한 달에 에이전트 세션이 처음으로 다섯 건 이상이 된 달을 도입 시점으로 잡았습니다. (출처: [그림 4 왼쪽 위 패널과 주석](https://www.anthropic.com/research/employment-at-anthropic#is-ai-driving-productivity-increases-at-anthropic))
{: .caption}

분석에서는 사람마다 평소에 추가하는 코드 양이 다르다는 점과 특정 달에 직원들이 공통으로 겪은 변화를 반영했습니다. 코딩 에이전트를 도입한 엔지니어들은 이후 몇 달 동안 추가한 코드 양이 빠르게 늘었습니다. 다만 큰 프로젝트를 앞둔 사람이 도구부터 갖췄다면 도입 시점부터 일이 늘었을 수 있습니다. 실제로 완전 자율 에이전트를 처음 쓴 시점을 따로 살펴보니 도입 전부터 이미 산출량이 가파르게 늘고 있었습니다. (출처: [그림 4의 도입 전후 추세와 95% 신뢰구간](https://www.anthropic.com/research/employment-at-anthropic#is-ai-driving-productivity-increases-at-anthropic))

코드가 늘어난 만큼 나중에 지워야 할 코드도 많아졌을까요? 연구진은 같은 직원이 같은 달에 같은 디렉터리에 직접 작성한 코드와 그 직원의 에이전트가 작성한 코드를 비교했습니다. 90일 안에 지워진 줄의 비율이나 커밋을 명시적으로 되돌린 비율에서는 뚜렷한 차이를 찾지 못했습니다. 발견하지 못한 결함은 이런 지표에 잘 드러나지 않습니다. (출처: [그림 4 오른쪽 위의 코드 품질 지표](https://www.anthropic.com/research/employment-at-anthropic#is-ai-driving-productivity-increases-at-anthropic))

## 에이전트가 보낸 요청을 분류할 에이전트

한 엔지니어는 에이전트들이 보내는 요청을 먼저 분류해 줄 에이전트를 만들었습니다. 채용 담당자들은 문제가 생기면 에이전트가 알려 주고 조치도 시작할 수 있는 대시보드를 만들었고요. 연구진은 이렇게 작업 방법을 정리하고 다른 에이전트를 관리하는 일을 메타 업무(meta-work)로 묶었습니다. (출처: [직원이 만든 도구와 그림 7의 분류 기준](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))

![직원의 대화형 세션 중 작업 방식을 설계하거나 에이전트를 관리하는 세션의 비중이 약 10퍼센트에서 22퍼센트로 상승](/img/reviews/2026/anthropic-research-staffing/meta.png)

직원별 대화형 세션에서 메타 업무가 차지한 비중입니다. 대화 한 줄 요약 2,000건을 자동으로 분류했습니다. (출처: [그림 7 전체 직군과 본문의 반올림 값](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))
{: .caption}

2025년 가을 약 10%였던 이 비중은 2026년 봄 약 22%가 됐습니다. 세션마다 걸리는 시간이 다르므로 직원들이 근무 시간의 22%를 여기 썼다고 해석하기는 어렵습니다. (출처: [그림 7의 집계 단위](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))

검토 도구만 갖추면 끝날 것 같지만, 누가 무엇을 결정했는지도 제때 남겨야 합니다. 한 직원은 사내 기념품 업무를 넘긴 뒤에도 에이전트로부터 티셔츠와 머그잔 요청을 받았습니다. 몇 달 전 문서에 이름이 남아 있었기 때문입니다. 담당자를 바꾼 사실을 회의에 참석한 사람들만 알고 있다면 에이전트는 어디서 새 담당자를 찾을 수 있을까요? (출처: [사내 문서와 기념품 요청 사례](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))

## 처음 일을 배우는 사람에게는 무엇이 달라졌을까

![기술 부문의 신규 채용 중 주니어 비중은 27퍼센트에서 9퍼센트로, 재직자 중 비중은 21퍼센트에서 14퍼센트로 감소](/img/reviews/2026/anthropic-research-staffing/junior.png)

2025년 초 이후 기술 부문 주니어 비중의 변화를 두 집단으로 나눴습니다. (출처: [그림 1 왼쪽 패널과 본문](https://www.anthropic.com/research/employment-at-anthropic#labor-demand-at-the-frontier))
{: .caption}

기술 부문에서 새로 뽑은 사람 중 주니어 비중은 27%에서 9%로 줄었습니다. 재직자 전체로 보면 21%에서 14%로 내려갔고요. 그동안 기술 인력 채용 규모 자체는 커졌습니다. 비율만으로 줄어든 일자리 수를 계산할 수 없는 이유입니다. 면접 평가표에도 변화가 있습니다. 기술직 지원자에 대해서는 자율성과 판단력을 언급하는 사례가 특히 늘었습니다. (출처: [기술 인력 채용의 변화](https://www.anthropic.com/research/employment-at-anthropic#labor-demand-at-the-frontier) · [2024년 이후 입사자의 면접 평가표 분석](https://www.anthropic.com/research/employment-at-anthropic#bottlenecks-and-process-new-and-old-tasks-in-an-ai-intensive-workplace))

Claude.ai에 들어갔을 때 보이는 인사말을 쓰던 팀은 에이전트가 문구를 쓸 수 있도록 필요한 맥락을 정리한 뒤, 모델을 평가하고 프롬프트를 쓰는 일을 맡았습니다. 기존 직원이 쌓아 온 경험을 다른 일에 쓴 사례입니다. 이제 입사하려는 사람은 그런 경험을 어디서 쌓게 될까요? 연구진도 사내 재배치만으로는 주니어 채용 둔화에 대응하기 어렵다고 짚습니다. (출처: [제품 문구를 쓰던 팀의 이동](https://www.anthropic.com/research/employment-at-anthropic#labor-demand-at-the-frontier) · [재배치가 닿지 않는 범위](https://www.anthropic.com/research/employment-at-anthropic#what-employers-can-do))
