---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.09.17) AI 개발 속도를 살피는 세 가지 내부 지표"
description: "AI 연구 자동화, 에이전트 감독, 연산 자원 배분을 공개 지표로 제안한 앤스로픽의 접근을 살펴봅니다."
date: "2026-09-17"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/institute/measuring-pace-of-ai-development"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:33:55+09:00"
sources:
  - id: "dab55001-38a3-4678-936e-d97e21d91e17"
    resource: "https://www.anthropic.com/institute/measuring-pace-of-ai-development"
    title: "Illuminating the frontier"
    last_modified: "2026-11-18T17:12:33.285Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-pace/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-measuring-pace-of-ai-development/"
---

매일 밤 돌아가는 데이터 파이프라인이 멈췄습니다. Claude가 코드를 고치고 테스트까지 통과했는데, 이 일을 누가 주도했다고 봐야 할까요? 앤스로픽이 제시한 예시에서 결정적인 순간은 **수정 도중에 다른 오류가 하나 더 발견됐을 때**입니다. (출처: [앤스로픽, 개발 속도를 살피는 세 가지 지표](https://www.anthropic.com/institute/measuring-pace-of-ai-development) · [각주 1의 파이프라인 예시](https://www.anthropic.com/institute/measuring-pace-of-ai-development#footnote-1))

## 다른 오류가 나올 때마다 엔지니어를 불렀을까?

Claude가 작업을 멈추고 엔지니어에게 임시로 처리할지, 원인까지 찾아 고칠지 묻습니다. 엔지니어가 그때마다 방향을 정하고 수정한 코드를 한 줄씩 살핀다면 Epoch AI의 자동화 척도에서 협업(AL3)에 해당합니다. (출처: [1절, 자동화 단계](https://www.anthropic.com/institute/measuring-pace-of-ai-development#1-measuring-ai-led-ai-rd))

오류 알림만 넘겨받은 Claude가 추가 문제까지 해결하고 복사한 데이터로 파이프라인을 다시 돌렸다면 어떨까요? 마지막으로 성공한 실행과 결과를 대조한 뒤 변경 내역까지 정리합니다. 엔지니어는 그 내용을 읽고 오늘 배포할지 결정합니다. 이 예시에서 Claude는 작업을 주도(AL4)했고, 배포 권한은 사람에게 남아 있습니다. (출처: [각주 1, 협업과 주도의 차이](https://www.anthropic.com/institute/measuring-pace-of-ai-development#footnote-1))

![협업 단계에서는 추가 오류 해결 방향을, 주도 단계에서는 최종 배포를 사람이 결정하는 예시](/img/reviews/2026/anthropic-research-pace/choice.png)

파이프라인 복구 과정에서 사람이 판단을 내리는 시점을 비교했습니다. (출처: [각주 1 재구성](https://www.anthropic.com/institute/measuring-pace-of-ai-development#footnote-1))
{: .caption}

## 26%를 계산할 때 업무 한 건의 무게

앤스로픽은 2026년 8월 모델 연구·개발 업무 중 Claude가 주도한 비중을 26%로 추정했습니다. 협업 이상은 90%를 넘었습니다. 여기에는 주도 단계도 포함됩니다. 장애 감지부터 실제 배포까지 사람의 개입 없이 맡길 수 있는 완전 자율(AL5) 단계는 측정한 업무에서 나오지 않았습니다. (출처: [1절, 8월 측정 결과](https://www.anthropic.com/institute/measuring-pace-of-ai-development#1-measuring-ai-led-ai-rd))

먼저 기준이 될 업무 목록을 만들었습니다. 7월 매주 모델 연구·개발 관련 부서에서 직원의 20%씩을 무작위로 뽑았습니다. Claude가 이들의 사내 문서와 슬랙에서 파악한 작업은 약 1만 5천 건이었습니다. 이를 계층별로 분류하니 가장 세부적인 항목이 378개였습니다. 평가 플랫폼의 결함을 진단하고 수정하는 일이 그중 하나입니다. (출처: [부록, 업무 목록 구성](https://www.anthropic.com/institute/measuring-pace-of-ai-development#appendix))

![주당 업무 네 건이면 한 건에 0.25, 열 건이면 한 건에 0.10을 부여하는 예시](/img/reviews/2026/anthropic-research-pace/weight.png)

연구자 한 사람의 일주일을 1로 두고 그 주에 맡은 일에 똑같이 나눠 줍니다. (출처: [부록의 가중치 예시 재구성](https://www.anthropic.com/institute/measuring-pace-of-ai-development#appendix))
{: .caption}

이 방식이라면 같은 사람이 월요일에 잠깐 고친 버그와 나머지 나흘 동안 설계한 실험이 같은 무게를 갖습니다. 그 주에 두 가지만 했다면 각각 0.5입니다. 그래서 26%만 가지고 연구자가 일주일 중 얼마나 시간을 아꼈는지 계산할 수는 없습니다. (출처: [부록, 업무별 투입 시간 추정 방식](https://www.anthropic.com/institute/measuring-pace-of-ai-development#appendix))

## 7월에 만든 목록으로 3월의 일을 평가하는 방법

연구팀은 업무 목록을 고정하고 월별로 자동화 단계를 평가했습니다. 가령 3월을 평가할 때는 3월 말까지 나온 자료만 볼 수 있게 했습니다. Claude가 업무별 근거를 수집하고 별도의 Claude가 그 근거를 읽고 단계를 매겼습니다. (출처: [부록, 월별 평가 절차](https://www.anthropic.com/institute/measuring-pace-of-ai-development#appendix))

![2026년 3월부터 8월까지 Claude 주도 업무 비중의 월별 추정치 1, 3, 12, 14, 22, 26퍼센트](/img/reviews/2026/anthropic-research-pace/months.png)

원문 그래프에서 주도 단계의 월별 추정치만 옮겼습니다. 원문에는 90% 측정 구간도 표시돼 있습니다. (출처: [1절, 자동화 지수 그래프](https://www.anthropic.com/institute/measuring-pace-of-ai-development#1-measuring-ai-led-ai-rd))
{: .caption}

3월 1%였던 주도 단계의 비중은 8월 26%까지 올랐습니다. 다만 같은 업무를 두고 직원과 평가 모델이 정확히 같은 단계를 고른 비율은 59%였습니다. 한 단계 차이까지 허용하면 97%였는데, 앞의 파이프라인 예시에서 협업과 주도를 가르는 차이가 바로 한 단계입니다. 또 목록을 고정하면 사람이 새로 맡기 시작한 일은 지수에 곧바로 반영되지 않습니다. (출처: [부록, 직원 평가와의 비교 및 고정 목록의 한계](https://www.anthropic.com/institute/measuring-pace-of-ai-development#appendix))

## 결정 한 건과 대화 한 건은 어떻게 다를까?

8월에 앤스로픽이 가장 많이 쓰던 내부 플랫폼 한 곳에서는 연구와 엔지니어링을 맡은 에이전트 약 3만 개가 동시에 활동했습니다. 그 플랫폼에서 에이전트의 행동은 실행 전에 모두 온라인 모니터를 거쳤고, 실행 후에는 오프라인 모니터에 기록됐습니다. (출처: [2절, 감독 범위](https://www.anthropic.com/institute/measuring-pace-of-ai-development#2-measuring-oversight-of-ai-agents))

![온라인 모니터가 실행 전 행동을 검사하고 오프라인 모니터가 실행 뒤 기록을 검토하는 순서](/img/reviews/2026/anthropic-research-pace/guard.png)

실행 전에는 바로 막아야 할 행동을, 실행 후에는 시간에 걸쳐 드러나는 행동을 살핍니다. (출처: [2절, 모니터 비교표 재구성](https://www.anthropic.com/institute/measuring-pace-of-ai-development#2-measuring-oversight-of-ai-agents))
{: .caption}

온라인 모니터가 8월에 검사한 결정은 10억 건이 넘었습니다. 이 중 0.002%, 약 4만 7천 건에 한 건을 차단했습니다. 통과한 결정 중에도 놓친 위험이 있었는지 알아야 탐지 성능을 판단할 수 있습니다. 오프라인 모니터는 대화 기록 1천 건 중 한두 건에 추가 검토 표시를 했습니다. 한 대화에 여러 결정이 들어갈 수 있으니 두 비율의 크기를 바로 비교하기는 어렵습니다. (출처: [2절, 차단 및 추가 검토 비율](https://www.anthropic.com/institute/measuring-pace-of-ai-development#2-measuring-oversight-of-ai-agents))

## 안전 연구에 쓴 연산량이 6%이면서 12%인 이유

![AI 연구개발 전체의 약 6퍼센트와 AI가 수행한 연구개발의 약 12퍼센트가 안전 연구에 쓰였다는 비교](/img/reviews/2026/anthropic-research-pace/compute.png)

7월 13~20일 같은 기간에 집계한 수치입니다. 각 막대의 전체 길이는 해당 범위의 연산량을 뜻합니다. (출처: [3절, 연산 자원 배분 수치 재구성](https://www.anthropic.com/institute/measuring-pace-of-ai-development#3-measuring-compute-allocation))
{: .caption}

모델 연구·개발 전체에서 안전 연구에 쓴 연산량은 약 6%였습니다. 범위를 AI가 수행한 연구·개발로 좁히면 약 12%입니다. 두 번째 막대가 더 크다고 해서 안전 연구에 쓴 연산량이 두 배로 늘어난 건 아닙니다. 두 막대가 가리키는 기간은 같고 분모가 다릅니다. (출처: [3절, 측정 기간과 결과](https://www.anthropic.com/institute/measuring-pace-of-ai-development#3-measuring-compute-allocation))

안전성과 성능을 비슷하게 개선하는 실험은 안전 연구 집계에서 뺐습니다. 서비스 보호에 쓰는 분류기의 연산량도 제외했습니다. 실험 설계에 며칠이 걸려도 실제 실행이 짧으면 연산량은 적게 잡힙니다. 이 비율을 연구 인력이나 예산의 비중으로 읽기 어려운 이유입니다. (출처: [3절의 제외 항목](https://www.anthropic.com/institute/measuring-pace-of-ai-development#3-measuring-compute-allocation) · [부록, 연산량 분류 기준](https://www.anthropic.com/institute/measuring-pace-of-ai-development#appendix))

처음의 파이프라인으로 돌아가 보겠습니다. Claude가 추가 오류까지 해결했어도 배포 승인을 다음 날 아침에 받았다면 그날 밤 실행은 놓쳤을 겁니다. 자동화 지수에서 주도 단계로 넘어갔다는 사실과 복구 시간이 짧아졌다는 판단 사이에는 이 대기 시간이 있습니다. 개발 속도가 얼마나 달라졌는지 알고 싶다면 오류 알림부터 실제 배포까지 걸린 시간도 함께 봐야겠습니다.
