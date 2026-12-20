---
type: "Repo Review"
title: "[Repo Review] 에이전트 8개가 모두 875라고 답했다. 정답은 59였다"
description: "수학 문제를 푼 에이전트 8개의 파일 열람 기록과 최종 답을 대조해, 정답률과 같은 오답을 낸 쌍의 비율이 함께 오른 실험을 살펴봅니다."
date: "2026-12-21"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Python"
resource: "https://github.com/agent-sciences/agent-management-science-results/tree/01d0d184fbe47448c908afdca060dee4e1374b6a"
generated:
  by: "process:blog-review"
  at: "2026-12-21T06:05:23+09:00"
sources:
  - id: "github:agent-sciences/agent-management-science-results"
    resource: "https://github.com/agent-sciences/agent-management-science-results/tree/01d0d184fbe47448c908afdca060dee4e1374b6a"
    title: "Agent Management Science: results"
    author: "Barrett Lattimer"
    last_modified: "2026-11-24T14:43:24-05:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-21T06:05:23+09:00"
source_id: "agent-sciences/agent-management-science-results"
source_revision: "01d0d184fbe47448c908afdca060dee4e1374b6a"
source_title: "Agent Management Science: results"
source_type: "repo"
source_url: "https://github.com/agent-sciences/agent-management-science-results/tree/01d0d184fbe47448c908afdca060dee4e1374b6a"
visual_sources:
  - path: "/img/reviews/2026/agent-management-science-results/reading.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/swarm.py#L314-L380"
    caption: "동료 파일을 읽는 분기와 최종 답 집계 과정. 리뷰어 작성, 분석 커밋 기준."
---

## 여덟 표가 전부 같은 답이라면

수학 문제 하나를 AI 에이전트 8개에 맡겼습니다. 각자 풀었을 때 답은 이렇습니다.

**55, 19, 19, 31, 875, 19, 47, 19.**

답을 한 표씩 센다면 19가 네 표, 875가 한 표입니다. 이번에는 풀이 도중 가끔 다른 에이전트의 파이썬 파일을 읽을 수 있게 했습니다. 여덟 표가 전부 875에 몰렸습니다. 동료의 파일을 매번 볼 수 있게 했을 때도 똑같았습니다. 이 문제의 정답은 **59**였습니다. (출처: [10번 문제의 최종 답 24개](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/answers.csv#L218-L241))

여기까지만 보면 차라리 서로의 풀이를 가리는 게 낫겠다 싶습니다. 그런데 25문제 전체에서 개별 에이전트의 정답률은 혼자 풀 때 37.5%, 매번 읽을 때 50.0%였습니다. **개별 정답률이 올라도, 여럿이 같은 답을 냈다는 사실을 얼마나 믿을지는 별개의 질문입니다.** 이 두 숫자가 어디서 갈라지는지 로그부터 살펴봤습니다. (출처: [조건별 결과표](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/pairs.csv#L1-L4))

## Agent Management Science 결과 저장소에서 읽을 수 있는 것

`agent-sciences/agent-management-science-results`는 에이전트의 소통 방식과 팀 구성을 바꾼 실험의 코드, 실행 기록, 결과표를 모은 저장소입니다. 실험마다 공개된 자료의 범위가 다릅니다. (출처: [저장소 구성](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/README.md#L6-L19))

| 폴더 | 실험에서 바꾼 것 | 확인할 수 있는 자료 |
|---|---|---|
| `groupthink/` | 동료의 풀이를 읽는 빈도 | 실행 코드, 로그, 답안별 집계 |
| `contingency-theory/` | 프로그램을 복원하는 에이전트 10개를 한 팀 또는 두 팀으로 배치 | 36회 점수와 그중 32회의 대화 기록 |
| `superstitious-learning/` | 처음에 개선된 풀이 환경을 재평가 | 계획을 적은 문서만 공개, 로그와 결과표 미수록 |
| `prover/` | 단독 풀이, 4인 팀, 답을 탐색한 뒤 후보별로 증명하는 팀 | 코드, 실행 기록, 문제별 판정과 비용 |

이 중 10번 문제가 들어 있는 `groupthink/`에는 두 가지 출발점이 있습니다. 새 실험을 구성하는 `lab run`과, 이미 남은 기록으로 표를 다시 만드는 `results/make_tables.py`입니다. 전자는 모델을 어떻게 부르는지, 후자는 모델이 낸 답을 어떤 단위로 세는지 보여 줍니다. (출처: [패키지와 진입점](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/pyproject.toml#L1-L19) · [실험 선택](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/cli.py#L214-L248) · [집계 입력](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/make_tables.py#L105-L125))

## 10번 문제에서 875가 관찰된 순간

![동료 파일을 읽거나 건너뛴 뒤 최종 답 여덟 개를 28쌍으로 분류하는 흐름]({{ '/img/reviews/2026/agent-management-science-results/reading.svg' | relative_url }})

동료 파일을 읽는 분기와 최종 답 집계 과정. 리뷰어 작성, 분석 커밋 기준. (출처: [열람과 채점](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/swarm.py#L314-L380) · [쌍 집계](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/make_tables.py#L62-L76))
{: .caption}

### 누구의 파일을 볼지는 문제를 풀기 전에 정합니다

MathArena의 Apex Shortlist 47문제 중 앞의 25문제를 사용했습니다. 모델은 모두 Qwen3.5-9B입니다. 에이전트마다 자기 파이썬 파일이 있고, 각자 최대 20단계까지 작업합니다. 실험 설정에서 `desk`는 혼자 풀고, `look_at_others`는 읽을 기회마다 25% 확률로, `always_look_at_others`는 매번 동료 파일 하나를 읽도록 합니다. 모델 호출은 별도 패키지 `swarm_engine`을 거쳤고 공개 실험은 H100에서 vLLM으로 진행했습니다. (출처: [실험 설정](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/experiments/apex_shortlist/experiment.py#L24-L35) · [문제와 장비](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/README.md#L7-L10) · [추론 엔진](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/README.md#L266-L271))

여기서 25%는 네 단계마다 한 번씩 읽는다는 뜻일까요? `RandomLooks.plan`은 두 번째 단계부터 마지막 단계 직전까지 각 단계마다 난수를 뽑습니다. 연달아 두 번 뽑힐 수도 있습니다. 어느 단계에 누가 누구를 볼지 미리 정할 때는 아직 답을 모릅니다. 잘 풀고 있는 동료를 일부러 골라 보여 주지 않습니다. (출처: [열람 계획](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/looks.py#L76-L100))

실제로 10번 문제의 25% 조건에서 에이전트 6의 기록을 두 줄만 떼어 보면 다음과 같습니다. 번호는 로그에서 쓰는 0부터 7까지의 식별자입니다. (출처: [열람 로그 218·221행](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/runs/main/looks.jsonl#L217-L221) · [로그 필드](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/swarm.py#L412-L420))

| 에이전트 6의 작업 단계 | 이때 가진 답 | 읽은 동료 | 동료 파일의 출력 |
|---|---:|---:|---:|
| 6단계 직후 | 1330 | 0 | 875 |
| 7단계 직후 | 875 | 1 | 19 |

6번이 875를 본 다음 단계에 자기 답도 875로 바뀌었습니다. 다음에 본 19는 최종 답으로 남지 않았습니다. 로그로 확인할 수 있는 건 이 순서까지입니다. 6번이 0번의 숫자를 그대로 옮겼는지, 코드를 읽고 다시 계산했는지는 이 두 행으로 구분할 수 없습니다.

### 파일을 봤다고 바로 답이 바뀌지는 않습니다

`swarm.py`의 `_stood`는 상대의 **같은 단계 당시 상태**를 찾습니다. 상대가 아직 그 단계에 도달하지 않았으면 기다리고, 이미 작업을 끝냈다면 마지막 상태를 씁니다. 그때 파일이 비어 있으면 열람을 건너뜁니다. 그래서 집계 코드도 열람 대상으로 뽑힌 행 중 `seen`에 값이 있는 경우만 실제로 읽은 횟수에 넣습니다. (출처: [파일이 준비됐는지 확인하는 분기](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/swarm.py#L314-L341) · [열람 횟수 계산](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/make_tables.py#L140-L146))

파일이 있으면 읽는 쪽은 상대의 코드와 실행 결과를 보고 별도 차례에 의견을 씁니다. 이때 자기 파일은 그대로입니다. 상대는 작업을 이어 가는 경우 다음 단계 뒤에 의견을 받습니다. 에이전트는 몇 명이 같은 답을 냈는지, 그 답이 맞는지 전달받지 않습니다. 아래의 쌍별 통계는 실험을 마친 뒤에 계산합니다. (출처: [의견 전달 순서](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/looks.py#L3-L10) · [작업과 의견의 분리](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/swarm.py#L211-L240) · [공개 정보](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/README.md#L22-L31))

### 한 문제에 왜 표가 28개나 생길까요?

여덟 답 중 두 개를 뽑아 비교하면 순서를 무시한 조합이 28쌍입니다. 같은 오답을 네 명이 냈다면 그 네 명 사이에는 여섯 쌍이 생깁니다. 10번 문제를 혼자 풀었을 때 19를 쓴 네 명이 바로 그 여섯 쌍입니다. 나머지 네 답은 각각 한 번씩만 나왔습니다. 여덟 명이 모두 875라고 쓰면 28쌍 전부가 같은 오답으로 분류됩니다. **두 경우 모두 이 문제에서 맞힌 사람은 0명**입니다. (출처: [문제별 집계](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/problems.csv#L29-L31))

아래는 한 문제에서 같은 오답을 낸 쌍을 세는 부분을 풀어 쓴 의사코드입니다. `최종답`은 단계별로 기록한 답 중 마지막 배열입니다.

```text
빈도 = 무응답을 제외한 최종답의 값별 개수
같은_오답_쌍 = 0
각 (답, 인원수)에 대해:
    답이 정답이면 건너뛴다
    같은_오답_쌍에 인원수 × (인원수 - 1) ÷ 2를 더한다
반환 같은_오답_쌍
```

(출처: [pairs 함수](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/make_tables.py#L62-L76) · [마지막 답 선택](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/make_tables.py#L118-L125))

정답과 오답에는 서로 다른 기준이 적용됩니다. 수학 답안을 채점할 때 표기를 정리해 비교하고, 필요하면 `math-verify`로 동치 여부를 검사합니다. 맞으면 기준 정답을 기록합니다. 틀리면 표기만 정리해 남깁니다. 그래서 같은 의미의 오답도 `n^2`와 `n**2`처럼 표기가 다르면 서로 다른 오답으로 집계될 수 있습니다. 무응답이 낀 쌍은 별도 항목으로 남아 전체 28쌍에 포함됩니다. (출처: [답안 표준화](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/grading.py#L176-L203) · [오답 처리 예시](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/README.md#L33-L42))

## 25문제를 모으면 정답도, 같은 오답도 늘어납니다

문제당 8개씩 25문제라 개별 답은 조건마다 200개, 두 답의 조합은 700쌍입니다. 공개한 `episodes.jsonl`의 마지막 답을 두 개씩 짝지어 다시 세어 보니 세 조건 모두 `pairs.csv`와 일치했습니다. 열람 횟수도 `looks.jsonl`에서 실제로 보여 준 파일만 세어 대조했습니다. (출처: [실행 기록의 구성](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/tracking.py#L1-L13) · [조건별 집계](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/pairs.csv#L1-L4))

| 비교 기준 | 혼자 풀기 | 25% 확률로 읽기 | 매번 읽기 |
|---|---:|---:|---:|
| 동료 파일 열람 횟수 | 0 | 467 | 1,497 |
| 개인 정답 수 / 200 | 75 | 80 | 100 |
| 개인 무응답 수 / 200 | 23 | 6 | 0 |
| 둘 다 정답 / 700 | 199 | 227 | 306 |
| 같은 오답 / 700 | 79 | 177 | 230 |
| 다른 오답 / 700 | 197 | 166 | 76 |
| 한쪽만 정답이고 다른 쪽은 오답 / 700 | 94 | 94 | 88 |
| 무응답이 있는 쌍 / 700 | 131 | 36 | 0 |

개인 오답 수를 계산하면 더 재미있습니다. 혼자 풀 때는 200개 중 75개가 맞고 23개가 비어서 **오답이 102개**입니다. 매번 읽으면 100개가 맞고 빈칸이 없어 **오답이 100개**입니다. 오답 수는 두 개 줄었는데 같은 오답을 낸 쌍은 79쌍에서 230쌍으로 늘었습니다. 한 문제에서 같은 답에 에이전트가 몰릴수록 그들 사이에 만들 수 있는 쌍이 빠르게 늘기 때문입니다.

반대 방향의 사례도 있습니다. 2번 문제의 정답은 89입니다. 혼자 풀면 두 명이 각각 23과 11을 썼고 여섯 명은 답이 없었습니다. 매번 읽는 조건에선 여섯 명이 89를 냈고, 둘은 서로 다른 오답을 냈습니다. 이 문제에서 둘 다 맞힌 쌍은 0쌍에서 15쌍으로 늘었습니다. (출처: [2번 답안](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/answers.csv#L26-L49) · [문제별 집계](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/problems.csv#L5-L7))

### 700쌍인데 왜 25문제만 다시 뽑았을까?

한 에이전트가 일곱 쌍에 들어갑니다. 10번 문제에서 875를 쓴 여덟 명을 근거로 서로 독립적인 관찰을 28번 했다고 보기 어렵습니다. 그래서 집계 코드는 같은 문제에서 두 조건의 비율 차이를 먼저 구합니다. 그런 다음 25문제에서 중복을 허용해 25개씩 뽑고 평균을 내는 과정을 1만 번 반복합니다. 이 평균들의 가운데 95%가 결과표의 구간입니다. (출처: [재표집 함수](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/make_tables.py#L87-L94) · [문제별 차이](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/make_tables.py#L180-L191))

혼자 풀 때와 비교해 매번 읽을 때 같은 오답을 낸 쌍의 비율은 **11.3%에서 32.9%로 21.6%p** 올랐습니다. 이렇게 구한 95% 구간은 +9.3%p에서 +34.9%p까지입니다. 문제별로는 11개에서 늘고, 10개는 그대로였으며, 4개에서는 줄었습니다. 이 구간은 문제를 다시 뽑았을 때의 변동을 보여 줍니다. 모델을 다른 난수 시드로 다시 돌렸을 때의 변동은 이 자료로 알 수 없습니다. (출처: [변화량 표](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/results/change.csv#L1-L5) · [실험 범위](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/README.md#L44-L62))

## 팀을 둘로 나누면 나을까?

같은 저장소의 ProgramLab 실험은 프로그램 하나를 30분 동안 복원하는 일에 GPT-6 Luna 에이전트 10개를 투입했습니다. 한 팀은 코드와 대화 채널을 공유합니다. 5개씩 나눈 두 팀은 각자 코드를 관리하고 전용 대화 채널을 쓰되, 공동 채널에서도 이야기할 수 있습니다. 두 팀일 때는 둘 중 더 높은 점수를 쓰기로 했습니다. 로그에는 실행당 최종 점수 하나만 남습니다. (출처: [팀 구성과 채점](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/contingency-theory/README.md#L7-L34))

18개 과제의 비공개 테스트 통과 비율을 과제별로 평균 내면 단일 팀은 0.405, 두 팀은 0.367입니다. 단일 팀이 14개 과제에서 앞섰습니다. 앞의 수학 실험과 달리 여기서 비교한 대상은 시간 종료 시점에 팀이 제출한 **코드의 테스트 통과율**입니다. 개인별 답의 일치도만으로는 이 결과를 설명할 수 없습니다. (출처: [과제별 점수](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/contingency-theory/results/scores.csv#L1-L19) · [실행 기록 공개 범위](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/README.md#L42-L54))

## 공개 로그로 표를 확인하는 법

저장소 문서에 따르면 `groupthink/` 폴더에서 Python 3.9 이상으로 아래 명령을 실행하면 기존 로그로 표를 다시 만듭니다. 모델 호출이나 인증 키가 필요 없고 결과 파일을 다시 씁니다. 다음은 문서에 있는 명령이며 이번 리뷰에서 직접 실행하지 않았습니다. (출처: [표 재생성](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/README.md#L314-L319))

```bash
python3 results/make_tables.py
```

처음부터 실험을 구성하려면 준비 과정이 더 깁니다. 아래는 같은 폴더에서 출발해 환경과 문제를 준비한 뒤, 실제 모델 자리에 정해진 응답을 넣어 두 문제의 처리 흐름만 살펴보는 문서 예시입니다. 공개된 25문제의 모델 추론을 재현하려면 별도로 GPU 환경과 모델 가중치가 필요합니다. (출처: [실험 환경과 모의 실행](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/README.md#L321-L343))

```bash
cd code/math_swarm_explore
uv sync --frozen
uv run lab data
uv run lab run apex_shortlist --dry-run --problems 2
```

## 동료를 읽는 효과는 어디까지 말할 수 있을까요?

코드에는 읽는 시점은 그대로 두고 **자기 파일을 다시 읽는** `at="own"` 설정이 있습니다. 하지만 실제로 공개된 세 조건에는 이 설정이 빠졌습니다. 다른 풀이를 봤다는 점과 생각할 차례가 추가됐다는 점이 함께 달라집니다. 이 실험만으로 둘의 효과를 나눌 수 없습니다. (출처: [자기 파일을 읽는 대조 조건](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/mathswarm/looks.py#L20-L24) · [실제 실험군](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/code/math_swarm_explore/experiments/apex_shortlist/experiment.py#L29-L35))

저장소 루트에는 Barrett Lattimer의 MIT 라이선스가 명시돼 있습니다. 소프트웨어의 사본이나 상당 부분을 배포할 때 저작권과 허가 고지를 포함해야 합니다. 실험에 쓰인 문제 파일과 응답 캐시는 이 저장소에 들어 있지 않습니다. (출처: [라이선스](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/LICENSE#L1-L21) · [공개본과 실험 당시의 차이](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/groupthink/README.md#L287-L312))

**이 글에서 다루지 못한 부분.** 증명 실험의 판정 코드 전체와 클라우드 장비 할당 과정은 추적하지 않았습니다. `superstitious-learning/`은 이 커밋에서 실험 로그와 결과표를 기다리는 상태입니다. (출처: [증명 판정 기준](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/prover/README.md#L23-L32) · [미공개 범위](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/superstitious-learning/README.md#L7-L14))

## 다시, 875에 모인 여덟 표

10번 문제는 읽기 전에도 후에도 여덟 명 모두 틀렸습니다. 바뀐 건 오답이 흩어져 있었느냐, 한 곳에 모였느냐입니다. 반면 2번에서는 비어 있던 답안이 사라지고 여섯 명이 맞혔습니다. 여러 에이전트의 의견이 일치할 때 제가 먼저 확인하고 싶은 건 그 여덟 표가 만들어진 과정입니다. 서로의 풀이를 볼 수 있었다면, 같은 답을 여덟 번 들었다는 사실만으로 독립적인 검산을 여덟 번 거쳤다고 보기는 어렵습니다.
