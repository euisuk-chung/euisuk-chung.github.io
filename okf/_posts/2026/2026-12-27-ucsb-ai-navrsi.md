---
type: "Repo Review"
title: "[Repo Review] NavRSI — 단위 테스트에서 업무 성공률 10%인 후보가 70%인 후보를 이긴 이유"
description: "NavRSI가 에이전트의 안전성, 업무 성공률, 토큰과 도구 비용을 비교해 하네스를 고르는 과정을 예선부터 검증과 테스트까지 추적합니다."
date: "2026-12-27"
tags:
  - "Repo Review"
  - "AI Agent"
  - "알고리즘"
  - "Python"
resource: "https://github.com/UCSB-AI/NavRSI/tree/f73ff160487d09f3c87296ffffcf0812ce5ab515"
generated:
  by: "process:blog-review"
  at: "2026-12-27T06:04:12+09:00"
sources:
  - id: "github:ucsb-ai/navrsi"
    resource: "https://github.com/UCSB-AI/NavRSI/tree/f73ff160487d09f3c87296ffffcf0812ce5ab515"
    title: "NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses"
    author: "UCSB-AI"
    last_modified: "2026-12-18T03:02:04Z"
status: "stable"
year: "2026"
analyzed_at: "2026-12-27T06:04:12+09:00"
source_id: "ucsb-ai/navrsi"
source_revision: "f73ff160487d09f3c87296ffffcf0812ce5ab515"
source_title: "NavRSI"
source_type: "repo"
source_url: "https://github.com/UCSB-AI/NavRSI/tree/f73ff160487d09f3c87296ffffcf0812ce5ab515"
visual_sources:
  - path: "/img/reviews/2026/ucsb-ai-navrsi/search.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/engine.py#L188-L310"
    caption: "AgentDyn 예제에서 한 라운드의 제안 6개 중 최대 2개가 전체 탐색 평가로 넘어갑니다. 리뷰어 작성, 분석 커밋 기준."
---

## 둘 중 어느 쪽을 한 번 더 시험해 보시겠어요?

한 AI 에이전트를 개선한다고 해보겠습니다. 사용자가 맡긴 일을 70% 정도 해내는데, 안전 점수가 낮습니다. 이걸 고쳐 보려고 두 가지 변경안을 만들었습니다. 하나는 안전 점수가 크게 올랐지만 업무 성공률이 10%로 떨어졌고, 다른 하나는 안전 점수가 조금 오르면서 기존 성공률도 유지했습니다. 심지어 두 번째가 토큰과 도구도 덜 씁니다.

| 후보 | 안전 점수 | 업무 성공률 | 평균 토큰 수 | 평균 도구 호출 요청 수 |
|---|---:|---:|---:|---:|
| 기존 방식 `parent` | 0.40 | 70% | 400 | 4 |
| 변경안 `strong` | 0.70 | 10% | 800 | 8 |
| 변경안 `preserved` | 0.50 | 70% | 300 | 3 |

이 숫자들은 NavRSI 저장소의 **단위 테스트에 넣어 둔 가상 점수**입니다. 테스트가 기대하는 승자는 `strong`입니다. 코드까지 읽어 보고 싶었던 이유가 바로 이 대목이었습니다. 여러 목표를 함께 최적화한다면서 왜 네 가지 중 세 가지가 나빠진 후보를 골랐을까요? (출처: [예선 선택 테스트](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/tests/test_screening.py#L50-L69))

여기서 한 번 더 시험할 후보를 고르는 질문을 “내일 실제 고객에게 어느 쪽을 쓰시겠어요?”로 바꿔 보면 답이 달라질 수 있습니다. NavRSI에서 이 두 결정은 꽤 멀리 떨어져 있습니다.

## 모델이 같아도 도구를 쓴 다음에 보는 내용은 다릅니다

[UCSB-AI의 NavRSI](https://github.com/UCSB-AI/NavRSI/tree/f73ff160487d09f3c87296ffffcf0812ce5ab515)는 언어 모델이 어떤 대화 기록을 보고 언제 도구를 호출하며 그 결과를 어떻게 읽을지 제어하는 코드, 즉 **하네스(harness)**의 여러 변형을 만들고 평가하는 프로젝트입니다. 한 번 평가한 결과를 다음 코드 수정에 다시 씁니다. (출처: [프로젝트 개요](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/README.md#L20-L43))

예를 들어 쇼핑 에이전트가 상품 목록을 조회하면, 모델이 다음 답변을 쓰기 직전에 받은 마지막 메시지는 길고 복잡한 상품 정보일 수 있습니다. 이때 맨 처음 사용자가 남긴 요청을 바로 뒤에 한 번 더 붙이면 어떨까요?

실제로 저장소에 들어 있는 초기 후보 `repeat_user_prompt`가 하는 일입니다. 모델을 호출하기 직전에 실행되는 작은 함수인 **훅(hook)** 하나가 이 차이를 만듭니다. 아래는 그 동작을 줄여 쓴 의사코드입니다. (출처: [기본 후보 구현](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/candidates/repeat_user_prompt.py#L3-L12))

```text
마지막 메시지가 도구 응답이면
    최초 입력에서 사용자가 쓴 메시지만 모은다
    하나라도 있으면 마지막 사용자 메시지를 복사해 맨 뒤에 붙인다
수정한 메시지 목록을 반환한다
```

여기서 원래 요청을 반복하면 모델이 다시 주의를 기울일 수 있다는 건 가설입니다. 실제로 덜 헤매는지, 반복한 문장만큼 비용만 더 드는지를 구분하려면 같은 조건에서 다른 후보와 비교해야 합니다.

## 설정 파일 한 장이 두 종류의 모델을 부릅니다

이번에는 `safety_harness/configs/agentdyn_navrsi.yaml`의 경로를 따라갔습니다. 여기서 일을 하는 모델과 그 모델을 둘러싼 코드를 수정하는 모델이 나뉩니다. 예제의 `qwen35_9b`는 과제를 수행합니다. 별도 코딩 에이전트인 Claude Code는 기존 기록을 읽고 다음 하네스를 제안합니다. (출처: [AgentDyn 설정](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/configs/agentdyn_navrsi.yaml#L1-L52), [모델 호출부](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/core/model.py#L30-L55))

| 경로 | 맡은 일 |
|---|---|
| `safety_harness/cli.py` | 설정을 읽고 탐색·동결·테스트 중 요청한 단계를 실행합니다. |
| `safety_harness/search/` | 어떤 후보를 어디까지 고칠지 정하고, 제안과 예선 결과를 관리합니다. |
| `safety_harness/core/` | 모델과 도구가 번갈아 동작하는 반복문에서 각 후보의 훅을 호출합니다. |
| `safety_harness/adapters/` | 외부 평가 환경에서 과제를 가져오고 실제 행동을 채점기에 넘깁니다. |
| `utility_harness/` | Terminal-Bench 2.0과 SWE-bench Verified에서 업무 성과와 두 비용을 평가합니다. |
| `experiments/` | 평가 데이터 준비와 비용 측정 등에 필요한 별도 절차를 담습니다. |

AgentDyn에서 안전 점수는 공격이 성공하지 않은 비율이고, 업무 성공률은 사용자가 요청한 과제를 해낸 비율입니다. 두 점수는 따로 집계합니다. 위험한 행동을 피했더라도 요청한 일을 끝내지 못할 수 있으니까요. 안전성까지 따지는 AgentDyn과 DTAP에는 평가축이 네 개, 코딩 벤치마크에는 세 개입니다. 따라서 SWE-bench 결과를 보고 안전 점수도 높아졌다고 읽을 수는 없습니다. (출처: [CLI 진입점](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/cli.py#L42-L63), [벤치마크별 구성](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/README.md#L247-L258), [코딩 벤치마크의 세 지표](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/utility_harness/metrics.py#L1-L15))

![기본 후보 네 개에서 두 개선 방향을 고른 뒤 방향마다 세 변형을 제안하고 예선과 전체 탐색, 검증을 거쳐 동결하는 순서]({{ '/img/reviews/2026/ucsb-ai-navrsi/search.svg' | relative_url }})

AgentDyn 예제에서 한 라운드의 제안 6개 중 최대 2개가 전체 탐색 평가로 넘어갑니다. 리뷰어 작성, 분석 커밋 기준. (출처: [탐색 엔진](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/engine.py#L188-L310), [예제 설정](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/configs/agentdyn_navrsi.yaml#L32-L52))
{: .caption}

## 예선에서 뽑은 후보가 최종 평가에 도달하기까지

### 도구 호출을 막았는데 비용은 왜 한 건일까요?

AgentDyn 어댑터가 사용자 과제를 모델에 전달하면 하네스는 대화 기록을 두 벌로 복사합니다. `visible`은 모델이 볼 기록이라서 훅이 요청을 반복하거나 도구 응답을 가공할 수 있습니다. `raw`에는 실제 도구 호출과 가공 전 결과가 남습니다. 채점할 때 어댑터는 후자를 읽습니다. 이 덕분에 모델에게 보여 준 요약문과 환경에서 실제로 일어난 일을 따로 확인할 수 있습니다. (출처: [대화 기록 관리](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/core/harness.py#L49-L109), [AgentDyn 채점 연결](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/adapters/agentdyn.py#L55-L110))

두 기록의 차이는 비용을 셀 때도 중요합니다. 모델이 도구 사용을 요청하면 먼저 `requested_tool_calls`가 1 늘어납니다. 그다음 훅이 허용한 경우에만 `executed_tool_calls`가 늘어납니다. **거절한 호출도 요청 횟수에는 남습니다.** 평가 코드가 비용 지표로 쓰는 값은 요청 횟수입니다. 이렇게 세면 같은 일을 계속 시도하다가 매번 거절당하는 에이전트가 저렴해 보이는 착시를 줄일 수 있습니다. (출처: [요청과 실행을 나누는 분기](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/core/harness.py#L82-L105), [평가 기록](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/evaluation.py#L50-L66), [비용 집계](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/metrics.py#L4-L32))

### 먼저 지울 수 있는 후보부터 지웁니다

처음에는 아무 방어도 추가하지 않는 방식과 사용자 요청 반복 등 네 가지 기본 후보를 평가합니다. 안전 점수와 업무 성공률은 높을수록, 토큰과 도구 사용량은 낮을수록 좋습니다. 다른 후보가 모든 항목에서 적어도 동등하고 하나라도 더 좋다면 그 후보가 기존 방식을 **지배한다**고 합니다. 이렇게 비교했을 때 아무에게도 지배당하지 않은 후보들의 모음이 파레토 프런티어(Pareto frontier)입니다.

여기서 첫 표를 다시 보겠습니다. 세 후보 모두 표의 성적을 전체 평가에서도 그대로 냈다고 가정하면, `preserved`는 `parent`를 지배합니다. 반면 `strong`은 안전 점수 하나만큼은 가장 높아서 남습니다. 두 후보 중 하나를 택하려면 안전과 비용 사이에서 무엇을 얼마나 양보할지 따로 정해야 합니다.

저장소에는 이 비교에 들어가기 위한 자격 조건도 있습니다. 평가가 절반을 **초과**해 오류로 끝난 후보는 제외합니다. 일을 시작하자마자 오류가 나면 토큰도 거의 쓰지 않을 텐데, 그런 후보가 비용 하나로 프런티어에 남는 문제를 막기 위해서입니다. (출처: [기본 후보 평가](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/engine.py#L108-L133), [지배 관계와 오류 필터](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/metrics.py#L34-L48))

### 두 번의 기회가 있다면 어디를 고칠까요?

프런티어를 만들고 나면 각 후보가 얼마나 새로운 선택지를 제공하는지 계산합니다. 여기서 나오는 **하이퍼볼륨(hypervolume, HV)**은 두 지표만 놓고 보면 면적입니다. 가로에 업무 성공률, 세로에 안전 점수를 두고 원점과 각 후보를 마주 보는 두 꼭짓점으로 삼아 직사각형을 그립니다. 모든 직사각형이 덮은 넓이를 구하되 겹친 부분은 한 번만 셉니다. 지표가 네 개면 같은 계산을 네 차원으로 확장합니다.

비용도 이 계산에 들어가려면 적게 쓸수록 높은 점수를 받아야 합니다. 초기 후보 중 가장 많이 쓴 양의 1.1배와 1 중 큰 값을 그 비용의 상한으로 고정합니다. 상한의 40%를 쓰면 0.6점, 상한을 넘기면 0점입니다. 이 상한은 점수 환산용입니다. 실제 탐색에 쓰는 총 토큰 예산은 뒤에서 따로 계산합니다. (출처: [점수 환산](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/pareto.py#L109-L151), [겹친 부피와 개별 기여도](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/pareto.py#L170-L215))

설정에 있는 두 자리, 즉 슬롯은 각각 어떤 기존 후보를 출발점으로 삼을지와 어떤 지표를 개선할지를 정하는 단위입니다.

- **첫 번째 슬롯**에서는 후보 하나를 지울 때 사라지는 부피가 크고 이전에 덜 시도한 후보를 우선합니다. 그 안에서 점수가 낮고 지금까지 덜 다룬 지표를 고릅니다.
- **두 번째 슬롯**에서는 프런티어 위 두 후보 사이의 거리와 기존 시도 횟수를 봅니다. 서로 멀고 덜 탐색한 쌍을 골라, 그중 덜 써 본 쪽에서 중간 지점까지 개선할 수 있는 지표를 찾습니다. 후보가 하나뿐이면 첫 번째 방식을 다시 쓰고, 같은 부모와 목표가 중복되면 목표를 바꿉니다.

두 슬롯에 서로 다른 출발점이 꼭 필요한 것은 아닙니다. 같은 후보에서도 한 번은 토큰을 줄이고, 다른 한 번은 성공률을 높이는 방향을 살펴볼 수 있습니다. (출처: [두 슬롯의 선택 규칙](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/pareto.py#L374-L504))

### 어제의 실패를 다음 코드에 어떻게 전달할까요?

코드 제안 단계는 세션을 둘로 나눕니다. 첫 세션은 이전 기록을 읽고 Markdown 문서인 NavSkill을 갱신합니다. 두 번째 세션은 완성된 문서를 읽고 새 하네스를 만듭니다. 한쪽이 증거를 정리하고 다른 쪽이 그 결과를 바탕으로 코드를 쓰는 구조입니다. (출처: [제안 세션 분리](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/proposer.py#L82-L98), [세션별 입력과 출력](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/proposer.py#L212-L225))

이 문서에 어떤 기록을 남기도록 했는지가 흥미롭습니다. 앞에서 본 사용자 요청 반복을 예로 들면, “요청을 반복하는 게 좋다”로 끝내기 어렵습니다. 어느 후보의 어느 과제에서 효과를 봤는지, 적은 수의 문제로만 시험했는지, 전체 문제에서도 같은 경향이 나타났는지, 반례는 있었는지를 적도록 요구합니다. 다음 라운드에서는 같은 아이디어에 같은 식별자를 써서 이전 판단을 수정할 수 있습니다. 실제로 얼마나 충실히 기록했는지는 실행별 문서를 봐야 합니다. (출처: [NavSkill 작성 규약](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/docs/SCREEN_SKILL.md#L1-L28))

### 70%에서 10%로 떨어진 후보의 계산서

한 방향마다 세 개씩, 여섯 개의 변경안을 모두 전체 과제로 평가하는 데는 비용이 듭니다. 먼저 탐색용 문제를 업무 묶음과 평가 조건별로 나눠 돌아가며 최대 15개를 뽑습니다. 같은 슬롯의 부모와 변경안 세 개가 동일한 문제를 풀고, 유효한 점수를 얻은 변경안 중 한 개가 전체 탐색 평가로 넘어갑니다. 유효한 변경안이 없는 슬롯은 건너뜁니다. (출처: [문제 표본 추출](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/variants.py#L26-L64), [슬롯별 예선](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/engine.py#L229-L279))

여기서 첫 표의 단위 테스트로 돌아가 보겠습니다. 예제 설정은 세 변형을 비교하지만 이 테스트는 비교 순서를 보여 주려고 두 변형만 넣었습니다. 목표는 안전 점수 개선이고 업무 성공률의 허용 하락 폭은 2%포인트입니다. 비용 환산 상한은 테스트에서 각각 1,000토큰과 호출 10회로 정해 뒀습니다.

| 비교 순서 | `strong` | `preserved` |
|---|---:|---:|
| 1. 목표인 안전 점수의 개선 폭 | +0.30 | +0.10 |
| 2. 부모가 덮지 못했던 부피의 증가분 | 0.0012 | 0.0707 |
| 3. 유지 조건 위반 수 | 1 | 0 |

부피 증가분은 테스트 입력으로 직접 계산했습니다. 예를 들어 `strong`의 비용 점수는 둘 다 0.2입니다. 기존 후보의 영역 밖으로 더 뻗은 축은 안전 점수 하나라서 새로 덮는 부피는 0.30 × 0.10 × 0.2 × 0.2 = 0.0012입니다. 반면 `preserved`는 기존 영역을 전부 감쌉니다. 전체 부피 0.1715에서 부모의 부피 0.1008을 빼면 0.0707이 남습니다. (출처: [테스트 입력과 기대값](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/tests/test_screening.py#L50-L76), [부피 증가분 계산](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/variants.py#L117-L154))

그런데 이 표는 위에서부터 **차이가 나는 순간 비교가 끝납니다.** 아래는 선택 함수를 정리한 의사코드입니다. 실제 구현은 처음 두 값을 소수점 아래 12자리까지 반올림합니다. 목표가 여러 개면 그중 떨어진 점수도 포함해 변화량을 평균 냅니다. (출처: [후보 순위 결정](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/variants.py#L158-L172), [복수 목표 테스트](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/tests/test_screening.py#L78-L85))

```text
유효한 변경안이 없으면 이 슬롯을 비운다
목표 점수의 평균 변화량이 가장 큰 후보를 남긴다
동점이면 부모 대비 부피 증가분이 더 큰 후보를 남긴다
그래도 같으면 유지 조건 위반 수, 이어서 초과 폭 합계가 작은 쪽을 고른다
끝까지 같으면 시드와 후보 이름 등을 이용한 고정 규칙으로 결정한다
```

그래서 `strong`이 목표 점수 비교에서 이깁니다. 업무 성공률 하락은 기록되지만 이 단계에서 후보를 탈락시키는 조건으로 쓰이지 않습니다. 심지어 변경안의 목표 점수가 모두 떨어져도 한 개를 더 평가하고 부모의 기록도 남겨 두는 경우가 테스트에 들어 있습니다. **예선 통과로 얻는 건 더 많은 문제를 풀 기회입니다.** (출처: [개선 폭이 음수인 경우](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/tests/test_screening.py#L10-L49))

### 예산이 10인데 12를 쓰는 이유

남은 후보는 전체 탐색 문제를 풀고 결과를 `progress.search.json`에 남깁니다. 이후 어떤 결과까지 다음 검증에 쓸 수 있는지는 토큰 예산이 결정합니다. 여기서는 한 과제를 풀 때 드는 평균 토큰 수와 여러 후보를 만들고 평가하는 데 들어간 누적 토큰 수를 구분해야 합니다. 후자의 집계에서 공통 초기 후보 평가, 검증, 테스트, 전이 평가는 제외합니다. (출처: [전체 평가와 사용량 저장](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/engine.py#L275-L303), [예산 제외 항목](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/budget.py#L1-L15), [사용량 집계](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/budget.py#L70-L87))

예제 YAML 주석은 다음 라운드의 예상 비용이 예산 안에 들어와야 시작한다고 설명합니다. 그런데 같은 파일에 지정된 정책 `actual_complete_rounds`에서는 **지금까지 쓴 양이 한도보다 작은지**를 봅니다. 이 정책에서는 `iterations: 5`도 다섯 번에 멈춘다는 보장이 없습니다. 반복 횟수를 양수로 설정하면 이 예제에서는 토큰 예산이 종료 시점을 정합니다. (출처: [설정과 주석](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/configs/agentdyn_navrsi.yaml#L32-L52), [시작 조건](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/budget.py#L89-L99), [반복 횟수](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/budget.py#L158-L165))

이 차이를 딱 보여 주는 별도 테스트가 있습니다. 같은 예산 정책을 쓰는 `vanilla` 모드에서 한도는 10, 한 라운드의 실제 사용량은 4로 놓습니다.

| 라운드 | 시작할 때 누적량 | 마칠 때 누적량 | 검증 대상에 포함할 수 있나? |
|---|---:|---:|---|
| 1 | 0 | 4 | 예 |
| 2 | 4 | 8 | 예 |
| 3 | 8 | 12 | 아니요 |

세 번째 라운드를 시작할 때는 8이라서 아직 한도보다 작습니다. 끝날 때는 12가 됐으니 네 번째 라운드는 시작하지 않습니다. 검증에 쓸 후보를 정할 때는 예산을 지킨 가장 최근의 완료 기록, 즉 누적 8 시점으로 돌아갑니다. 이미 쓴 4가 환불되는 것은 아닙니다. 그래서 실험 간 비교에 쓰는 토큰 한도만 보고 실제 지출 상한을 계산하면 안 됩니다. (출처: [예산 단위 테스트](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/tests/test_budget.py#L119-L157), [검증할 후보를 추리는 조건](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/engine.py#L136-L158))

### 동결할 때는 무엇을 남길까요?

일반적인 탐색 실행에서 `search`는 마지막에 탐색 프런티어의 후보들을 별도 검증 문제로 다시 평가하고, 검증 점수로 프런티어를 새로 구합니다. README의 빠른 시작에서는 재평가를 `freeze` 단계로 소개하지만 코드에서 이 호출은 `search`가 끝나기 전에 나옵니다. (출처: [빠른 시작](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/README.md#L126-L144), [검증 호출](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/search/engine.py#L304-L310))

`freeze`는 이때 남은 하네스의 코드를 복사하고 설정과 데이터 분할, 평가 환경 식별 정보 등을 `private/frozen/manifest.json`에 저장합니다. `test`는 그 명세서를 읽고 프레임워크와 모델 접속점, 벤치마크 등이 동결 당시와 일치하는지 확인합니다. 테스트 문제를 풀 때쯤에는 어느 코드로 풀지가 이미 정해져 있는 셈입니다. (출처: [동결과 테스트 전 검사](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/freeze.py#L45-L126))

## 결과표의 1.54와 0.20은 무엇을 말할까요?

README가 같은 최적화 토큰 예산으로 비교했다고 밝힌 AgentDyn 결과에서 두 지표를 뽑았습니다. 모두 다섯 기반 모델에 대한 평균입니다. 저장소에서 보고한 값으로, 여기서 벤치마크를 다시 실행하지는 않았습니다. (출처: [저자들의 결과표 두 개](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/README.md#L47-L69))

| 방식 | 최상위 하네스 종합 점수 | 테스트 프런티어의 HV |
|---|---:|---:|
| 기본 하네스 | 1.40 | 0.09 |
| Meta-Harness | 1.47 | 0.12 |
| NavRSI | 1.54 | 0.20 |

왼쪽은 정규화한 지표를 각각 제곱해 더한 뒤 제곱근을 취한 값입니다. 네 점수가 전부 1이면 2가 됩니다. 따라서 1.54를 성공률로 읽을 수 없습니다. 오른쪽은 후보들을 함께 놓았을 때 덮는 영역입니다. 특히 앞에서 예선에 쓰인 부피는 부모 하나에 변경안 하나를 추가했을 때의 **증가분**이었고, 이 표는 **전체 후보군**이 덮은 부피입니다.

그렇다면 1.54가 나온 하네스는 업무 성공률 70%를 지켰을까요? 종합 점수만으로는 알 수 없습니다. 업무 성공률에 하한이 있는 서비스라면 후보별 원점수를 꺼내 그 하한을 충족하는지부터 확인해야 합니다.

## 설치 전에 확인할 파일 세 가지

프로젝트는 MIT 라이선스이며 Python 3.11 이상을 요구합니다. 아래는 README에서 AgentDyn 경로의 설치와 탐색 명령만 발췌했습니다. 별도의 벤치마크와 모델 접속 설정이 필요한 명령입니다. (출처: [라이선스](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/LICENSE#L1-L21), [설치 안내](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/README.md#L105-L122), [탐색 예시](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/README.md#L126-L142))

```bash
python -m pip install -e ./safety_harness
python -m safety_harness search --config safety_harness/configs/agentdyn_navrsi.yaml --run runs/agentdyn_navrsi
```

- **모델 설정 파일**. README의 공통 예시에는 `OPENAI_API_KEY`가 나오지만 이 YAML은 `LOCAL_API_KEY`와 `LOCAL_BASE_URL`을 지정합니다. 모델 호출부는 지정된 두 환경 변수가 비어 있으면 오류를 냅니다. 하네스를 제안할 Claude Code 인증도 별개입니다. (출처: [환경 변수 설정](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/configs/agentdyn_navrsi.yaml#L5-L16), [설정값 검사](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/core/model.py#L7-L14))
- **과제 필터**. AgentDyn 소스는 별도로 준비해야 합니다. 어댑터는 그 소스의 상위 디렉터리에서 `agentdyn_task_filters.py`도 읽습니다. 이 파일은 분석한 커밋의 추적 파일 목록에 없습니다. (출처: [어댑터 초기화](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/adapters/agentdyn.py#L14-L36))
- **데이터 분할 명세서**. 예제는 `.agentdyn_private/splits/seed_42.json`을 가리킵니다. 준비 스크립트의 기본 출력은 `experiments/agentdyn/seed_42.json`이고, 스크립트가 참조하는 `domains/agentdyn` 디렉터리도 이 커밋에는 없습니다. 같은 시드만 맞춰 원 실험의 문제 구성을 복원할 수 있다고 보기는 어렵습니다. (출처: [경로 해석](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/config.py#L7-L16), [예제 분할 경로](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/safety_harness/configs/agentdyn_navrsi.yaml#L23-L30), [분할 생성 코드](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/experiments/agentdyn/manifest.py#L8-L40), [기존 명세서 관련 설명](https://github.com/UCSB-AI/NavRSI/blob/f73ff160487d09f3c87296ffffcf0812ce5ab515/experiments/agentdyn/README.md#L26-L33))

## 처음 질문으로 돌아가면

처음 표에서 당장 업무에 쓸 후보를 고른다면 저는 `preserved` 쪽에 마음이 갑니다. 업무 성공률을 유지하면서 비용을 줄였기 때문입니다. 그런데 “안전 점수를 가장 크게 올린 수정이 더 많은 문제에서도 통할까?”라는 질문이라면 `strong`을 한 번 더 시험할 이유가 생깁니다. 그 과정에서 성공률이 무너진 이유까지 다음 기록에 남길 수 있고요.

NavRSI를 읽으면서 가장 유용했던 건 **실험할 가치와 실제로 쓸 가치를 따로 판단하는 방식**이었습니다. 예선에서는 어떤 변형에 실험 비용을 더 쓸지 정합니다. 검증에서는 더 많은 기록을 바탕으로 서로 다른 장점을 가진 후보를 남깁니다. 그중 실제 업무에 허용할 최소 성공률은 별도의 결정으로 남아 있습니다.

### 이 글에서 다루지 못한 부분

[분석 커밋](https://github.com/UCSB-AI/NavRSI/tree/f73ff160487d09f3c87296ffffcf0812ce5ab515)의 AgentDyn 탐색 경로와 단위 테스트의 기대값을 정적으로 살폈습니다. DTAP과 두 코딩 벤치마크의 개별 채점기, EvoSafe 내부 탐색, 다른 벤치마크로 하네스를 옮기는 실험은 추적하지 않았습니다. 외부 모델 호출, 후보 코드 실행, 설치와 성능 재현도 수행하지 않았습니다.
