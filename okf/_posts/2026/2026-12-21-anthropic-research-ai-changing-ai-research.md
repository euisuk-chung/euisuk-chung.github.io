---
type: "Blog Post"
title: "[Anthropic][Uncategorized] (26.12.21) AI가 실험을 맡으면 연구자는 무엇을 결정할까"
description: "앤스로픽의 내부 업무 기록에서 에이전트가 주도하는 작업과 사람이 계속 맡는 의사결정을 구분하고 연구 활동량의 변화를 살펴봅니다."
date: "2026-12-21"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/ai-changing-ai-research"
generated:
  by: "process:anthropic-research"
  at: "2026-12-22T18:09:56+09:00"
sources:
  - id: "37dc7ccd-a9e8-4413-85b8-9f3bfcaa1a96"
    resource: "https://www.anthropic.com/research/ai-changing-ai-research"
    title: "How AI is changing AI research"
    last_modified: "2026-12-22T00:27:11.122Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-ai-changing-ai-research/cover.jpg"
---

실험 로그를 비교해 가장 빠른 설정을 찾았다. 이제 그 설정을 채택할까, 아니면 비용이 적게 드는 다른 설정도 더 시험해 볼까? 한 회의에서 이어지는 두 질문이지만, 앞쪽은 분석이고 뒤쪽은 결정이다. 앤스로픽의 2026년 10월 업무 기록에서 AI가 주도하거나 완전히 자동화한 비중은 분석 작업의 **78%**, 결정 작업의 **14%**였다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/ai-changing-ai-research) · [그림 5](https://www.anthropic.com/research/ai-changing-ai-research#automation-by-rd-task-type))

## 에이전트 사용액 100배의 계산법

앤스로픽은 연구·안전·추론 팀의 개인용 에이전트 사용량에 팀 공용 사용량 중 각자의 몫을 더했다. 여기에 API 정가를 적용해 연구자별 하루 사용액을 계산하고 28일 이동평균을 냈다. 11월 22일까지의 데이터를 보면 중앙값이 1월의 약 100배까지 올랐다. 사내 모델 중에는 공개 가격이 없어 비슷한 공개 모델의 단가를 적용한 경우도 있다. 가정에 따라 증가 폭은 약 60배에서 350배까지 달라졌다. (출처: [그림 1과 가격 가정](https://www.anthropic.com/research/ai-changing-ai-research#the-median-researchers-spend-on-ai-agents-grew-about-100-times-in-2026))

![개인 및 팀 공용 에이전트 사용 기록을 API 정가로 환산해 연구자별로 비교하는 과정](/img/reviews/2026/anthropic-research-ai-changing-ai-research/spend.png)

공개 단가를 기준으로 사용 규모를 비교하기 위한 환산액이다. 사내에서 실제 지출한 비용은 별도다. (출처: [그림 1 재구성](https://www.anthropic.com/research/ai-changing-ai-research#the-median-researchers-spend-on-ai-agents-grew-about-100-times-in-2026))
{: .caption}

사용량이 많은 사람과 중간에 있는 사람의 격차도 커졌다. 상반기에는 90백분위 연구자의 환산액이 중앙값의 약 4~5배였고, 11월 말에는 약 11배였다. 100배는 시간에 따른 중앙값의 변화이고 11배는 같은 시점의 두 위치를 비교한 값이다. (출처: [그림 2](https://www.anthropic.com/research/ai-changing-ai-research#usage-is-concentrated-in-power-users))

## 코드를 직접 쓰지 않아도 사람이 관여하는 경우

사람이 에이전트에게 한 단계씩 지시하면 AL3에 해당한다. 목표를 주고 중간에 진행을 점검하는 동안 에이전트가 작업을 주도하면 AL4다. AL5로 분류하려면 사람이 일상적으로 끼어들지 않아도 일이 처음부터 끝까지 돌아가야 한다. 앤스로픽의 기존 자동화 지수에서 이 조건을 충족한 업무 흐름은 542개 중 하나도 없었다. (출처: [자동화 수준과 그림 3](https://www.anthropic.com/research/ai-changing-ai-research#humans-are-increasingly-acting-as-managers-of-agents-and-no-area-is-fully-automated))

![AL3의 긴밀한 협업과 AL4의 관리 감독, AL5의 완전 자동화 비교](/img/reviews/2026/anthropic-research-ai-changing-ai-research/level.png)

사람이 코드를 얼마나 썼는지와 언제 개입했는지를 구분한다. (출처: [자동화 지수 설명 재구성](https://www.anthropic.com/research/ai-changing-ai-research#humans-are-increasingly-acting-as-managers-of-agents-and-no-area-is-fully-automated))
{: .caption}

가령 평가 도구를 꾸준히 유지하는 일은 업무 흐름(workstream)이다. 깨진 평가 하나를 고치는 건 개별 일감(unit of work)이고, 그 안에 코드 작성과 검토 같은 작업 단계(task)가 있다. 하나의 일감은 에이전트가 끝낼 수 있어도 어떤 검사를 새로 추가할지 사람이 계속 정한다면 전체 업무는 여전히 사람에게 의존한다. (출처: [업무 기록 분석 방법](https://www.anthropic.com/research/ai-changing-ai-research#measuring-automation-from-work-traces) · [작업 단계 구분](https://www.anthropic.com/research/ai-changing-ai-research#automation-by-rd-task-type))

![직원 주간 표본에서 업무 흐름을 분류하고 사람이 사용한 시간으로 가중치를 정하는 과정](/img/reviews/2026/anthropic-research-ai-changing-ai-research/trace.png)

확장 분석에서 찾아낸 업무 흐름 5,597개 중 약 2,200개가 AI 연구개발에 해당했다. (출처: [업무 기록 분석과 부록 D 재구성](https://www.anthropic.com/research/ai-changing-ai-research#measuring-automation-from-work-traces))
{: .caption}

확장 분석은 매주 약 200명의 업무를 표본으로 뽑았다. 에이전트 대화 외에 사내 소통 기록과 문서까지 보면 누가 일을 요청했고 누가 결과를 받아들였는지 추적할 수 있다. 연구팀은 1월, 4월, 7월, 10월을 비교하면서 1~10월에 사람이 쓴 총시간을 기준으로 업무별 가중치를 고정했다. Claude가 수집과 분류에 참여했고, 확장 분석의 수치는 별도 보정 전의 추정치다. 기존 542개 항목의 지수와 범위도 다르다. (출처: [표본과 가중치](https://www.anthropic.com/research/ai-changing-ai-research#measuring-automation-from-work-traces))

## 분석은 78%, 결정은 14%

![10월 작업 유형별 AL4 이상 비중은 분석 78%, 구현 74%, 소통 70%, 실행 64%, 설계 32%, 결정 14%다](/img/reviews/2026/anthropic-research-ai-changing-ai-research/task.png)

각 막대의 분모는 기록에서 확인한 해당 유형의 작업이다. (출처: [그림 5 왼쪽 패널 재구성](https://www.anthropic.com/research/ai-changing-ai-research#automation-by-rd-task-type))
{: .caption}

구현과 실행 사이에 소통이 들어간다. 상태 보고를 작성해 공유하는 일도 에이전트가 맡을 수 있기 때문이다. 반면 실험 설계와 다음 연구 주제를 고르는 일은 사람이 더 깊게 관여했다. 이 수치에서 분석 업무에 쓰던 시간의 78%가 절약됐다고 추론할 수는 없다. (출처: [작업 유형별 사례](https://www.anthropic.com/research/ai-changing-ai-research#automation-by-rd-task-type))

연구팀은 에이전트가 혼자 일하는 데 필요한 조건을 여섯 가지로 나눴다. 표본으로 뽑은 일감 5개 중 4개 이상에서 사람의 도움 없이 해당 조건을 만족하면 그 업무 흐름에 그 조건이 갖춰졌다고 보았다. 10월에는 에이전트가 그 일을 맡도록 허용된 비중이 96%였지만, 결과를 실제로 반영할 권한까지 가진 경우는 19%였다. (출처: [그림 8](https://www.anthropic.com/research/ai-changing-ai-research#agents-have-the-remit-for-most-work-but-humans-still-start-steer-and-hold-authority))

![업무 범위 96%, 접근 66%, 역량 42%, 맥락 29%, 착수 26%, 반영 권한 19%](/img/reviews/2026/anthropic-research-ai-changing-ai-research/power.png)

한 업무가 여러 조건을 만족할 수 있다. 비율을 더해 전체를 구하는 그래프가 아니다. (출처: [그림 8 재구성](https://www.anthropic.com/research/ai-changing-ai-research#agents-have-the-remit-for-most-work-but-humans-still-start-steer-and-hold-authority))
{: .caption}

확장 분석에서 10월 개별 일감의 약 14%는 사람이 끼어들지 않고 끝났다. 정기적인 상태 보고처럼 부담이 작은 일이 많았다. 이 수치와 기존 지수의 완전 자동화 0개는 함께 성립한다. 한 번의 수정이 혼자 끝났어도 평가 도구를 계속 관리하는 일까지 맡겼다는 뜻은 아니기 때문이다. (출처: [개별 일감과 업무 흐름의 차이](https://www.anthropic.com/research/ai-changing-ai-research#agents-have-the-remit-for-most-work-but-humans-still-start-steer-and-hold-authority))

## 코드가 150배 늘었을 때

![기여자당 변경한 코드 줄 수, 연구자당 훈련 실행 횟수, 업무 기록 기반 인당 산출량 비교](/img/reviews/2026/anthropic-research-ai-changing-ai-research/volume.png)

지표마다 기준 기간과 활동을 세는 방법이 다르다. (출처: [그림 6·7 재구성](https://www.anthropic.com/research/ai-changing-ai-research#volume-of-research-activity-is-growing))
{: .caption}

11월에 활동한 기여자 한 명이 하루에 추가하거나 삭제한 코드 줄 수는 2021~2024년 평균의 약 150배다. 핵심 훈련 팀의 연구자당 주간 훈련 실행 횟수는 2025년 평균의 약 6배였다. 두 수치 모두 시스템에 자동으로 남는다. 분석이나 운영처럼 이런 로그가 부족한 업무는 어떻게 셀까? (출처: [그림 6의 두 기준선](https://www.anthropic.com/research/ai-changing-ai-research#system-telemetry-shows-more-code-and-more-runs))

연구팀은 일을 끝냈고, 결과가 실제로 쓰였고, 사람이 요청하거나 참여하거나 승인했다는 증거가 있을 때만 완료로 집계했다. 이 기준으로 업무 흐름별 1인당 산출량을 비교하니 중앙값에 해당하는 연구개발 업무에서 1월부터 10월까지 약 9배로 늘었다. 기록에 드러나지 않는 일이 있어 코드 변경량보다 불확실성이 크다. 세 배율 중 어느 것도 모델의 역량이 향상되는 속도를 직접 재지는 않는다. (출처: [그림 7과 완료 기준](https://www.anthropic.com/research/ai-changing-ai-research#work-traces-show-more-completed-work))

## 사람이 더 많은 시간을 쓴 곳

![목표가 가장 명확한 그룹과 가장 모호한 그룹의 자동화 수준과 직원 시간 배분](/img/reviews/2026/anthropic-research-ai-changing-ai-research/goal.png)

목표의 명확성 순으로 다섯 그룹을 만든 뒤 양 끝을 비교했다. (출처: [그림 9 재구성](https://www.anthropic.com/research/ai-changing-ai-research#automation-starts-with-work-where-the-goals-are-clear))
{: .caption}

같은 입력을 더 빨리 처리하라는 목표는 시간을 재면 된다. 새로운 평가가 중요한 실패를 잘 잡는지 판단하려면 어떤 실패를 중요하게 볼지부터 합의해야 한다. 목표가 가장 명확한 그룹에 사람이 쓴 시간의 비중은 1월 24%에서 10월 13%로 줄었다. 가장 모호한 그룹은 19%에서 25%로 늘었다. (출처: [목표의 명확성과 시간 배분](https://www.anthropic.com/research/ai-changing-ai-research#automation-starts-with-work-where-the-goals-are-clear))

![10월 모델 개발의 AL4 이상 비율 58%와 위험 완화의 37% 비교](/img/reviews/2026/anthropic-research-ai-changing-ai-research/risk.png)

두 분야의 업무 범위를 어떻게 정하느냐에 따라 추정치가 달라진다. (출처: [그림 11 재구성](https://www.anthropic.com/research/ai-changing-ai-research#risk-mitigation-tends-to-be-less-automated-than-model-development))
{: .caption}

10월 모델 개발에서 AL4 이상인 비중은 58%, 위험 완화에서는 37%였다. 목표가 비슷하게 명확한 업무끼리 비교하자 이 차이는 대부분 사라졌다. 한편 사람이 투입한 총시간은 1월보다 모델 개발에서 37%, 위험 완화에서 191% 늘었다. 자동화 수준이 낮은 분야에 사람이 얼마나 더 참여했는지도 함께 봐야 하는 이유다. (출처: [그림 11과 부록 C](https://www.anthropic.com/research/ai-changing-ai-research#risk-mitigation-tends-to-be-less-automated-than-model-development) · [직원 투입 시간](https://www.anthropic.com/research/ai-changing-ai-research#staff-time-has-grown-fastest-in-risk-mitigation))

처음의 연구 회의에서 로그 비교를 마친 사람이 다음 실험을 고르려면, 어떤 성능을 얼마의 비용과 맞바꿀지 결정해야 한다. 연구 자동화를 보고할 때도 실행한 실험 수 옆에 누가 다음 실험을 선택했고 어떤 결과가 실제로 채택됐는지 적어 두면 사람이 맡은 일이 훨씬 잘 보인다.
