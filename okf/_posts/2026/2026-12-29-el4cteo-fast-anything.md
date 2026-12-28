---
type: "Repo Review"
title: "[Repo Review] Fast Anything — 코드가 빨라졌는지 확인하려고 원본끼리 비교하는 이유"
description: "Fast Anything이 복사본에서 코드를 바꾸고 원본끼리 비교해 속도 개선을 판정하는 과정을 블렌더와 Zod의 실험 기록으로 살펴봅니다."
date: "2026-12-29"
tags:
  - "Repo Review"
  - "Tools"
  - "AI Agent"
  - "MCP"
resource: "https://github.com/EL4CTEO/fast-anything/tree/36630542c4b1325336e7cb7f14457fc0bec46750"
generated:
  by: "process:blog-review"
  at: "2026-12-29T06:02:14+09:00"
sources:
  - id: "github:el4cteo/fast-anything"
    resource: "https://github.com/EL4CTEO/fast-anything/tree/36630542c4b1325336e7cb7f14457fc0bec46750"
    title: "Fast Anything V4"
    author: "EL4CTEO"
    last_modified: "2026-12-24T12:33:41Z"
status: "stable"
year: "2026"
analyzed_at: "2026-12-29T06:02:14+09:00"
source_id: "el4cteo/fast-anything"
source_revision: "36630542c4b1325336e7cb7f14457fc0bec46750"
source_title: "Fast Anything V4"
source_type: "repo"
source_url: "https://github.com/EL4CTEO/fast-anything/tree/36630542c4b1325336e7cb7f14457fc0bec46750"
visual_sources:
  - path: "/img/reviews/2026/el4cteo-fast-anything/flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L708-L768"
    caption: "수정안 검증과 프로젝트 적용을 분리한 흐름. 리뷰어 작성, 분석 커밋 기준."
  - path: "/img/reviews/2026/el4cteo-fast-anything/zod.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/benchmarks/v4-real.json#L1675-L1722"
    caption: "Zod 명령의 세 조건별 실행 시간 11개와 중앙값. 리뷰어 작성, 분석 커밋 기준."
---

## 픽셀 하나 때문에 속도 비교를 접은 이유

Fast Anything 개발팀은 블렌더로 같은 교실 장면을 두 가지 설정에서 렌더링했습니다. 두 번째 프레임을 비교하자 한 픽셀에서 차이가 났습니다. 좌표 (9, 130)의 파란색 값이 24에서 25로 바뀌었습니다.

설정을 바꾼 탓일까요? **원래 설정 그대로 다시 돌려도 결과가 달라졌습니다.** 이 실험의 통과 조건은 픽셀까지 똑같은 결과였습니다. 그래서 두 프레임을 렌더링하는 실험은 속도가 개선된 사례에서 빠졌습니다. 저장소에 남은 약 7초라는 기록은 첫 프레임 한 장을 그리는 작업의 중앙값입니다. 이 숫자만으로는 얼마나 빨라졌는지 알 수 없습니다. (출처: [Blender 실험 기록](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/scripts/qa/feats/blender/README.md#L36-L44), [픽셀 비교 데이터](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/benchmarks/v4-real.json#L2460-L2471))

코딩 에이전트에게 “이 코드 좀 빠르게 해 줘”라고 했는데, 수정 전후 실행 시간을 한 번씩만 재서 보여 준다면 어떨까요? 위 사례에서 먼저 확인해야 할 건 원본을 두 번 돌렸을 때도 같은 그림이 나오는지입니다. 실행 시간에도 똑같은 질문을 던질 수 있습니다. 코드를 하나도 안 바꿨을 때 시간은 얼마나 달라질까요?

## Fast Anything이 다루는 성능 문제

Fast Anything은 느린 명령 하나를 입력받아 어디서 시간을 쓰는지 찾고, 프로젝트 복사본에서 수정안을 시험한 뒤 적용할 만한 변경을 골라 주는 개발 도구입니다. 이번에 읽은 버전은 **4.0.1**입니다. 저장소에 공개된 코드와 실험 자료를 정적으로 분석했습니다. 아래 수치는 저장소에서 제공한 측정값이며 이 리뷰에서 실험을 다시 실행하지는 않았습니다. (출처: [패키지 정보](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/package.json#L1-L4), [V4 소개](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/README.md#L30-L36))

수정안은 누가 만들까요? 대표적인 속도 실험 네 건을 보면 Zod의 배열 탐색은 도구에 내장된 규칙이 고쳤습니다. VS Code의 파일 경로 정렬, NetworkX의 그래프 분석, Pygments의 구문 강조 코드는 코딩 에이전트가 고쳤습니다. VS Code에서 첫 자동 수정의 속도는 원본의 약 1.06배였고, 에이전트가 점수 계산 알고리즘을 바꿔 얻은 결과가 2.34배였습니다. 이 차이를 구분해야 도구가 스스로 고친 범위와 검증을 맡은 범위가 보입니다. (출처: [네 실험의 작업 범위와 초기 시도](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/v4-benchmarks.md#L7-L20))

## 명령 하나가 거치는 모듈

![Fast Anything이 느린 명령을 분석해 복사본에서 수정하고 검증을 통과한 패치를 검토 대상으로 내놓는 흐름]({{ '/img/reviews/2026/el4cteo-fast-anything/flow.svg' | relative_url }})

수정안을 시험하는 단계와 실제 프로젝트에 적용하는 단계가 나뉩니다. 리뷰어 작성, 분석 커밋 기준. (출처: [수정 및 검증](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L708-L768), [적용](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L550-L569))
{: .caption}

터미널에서 실행하는 명령줄 도구(CLI)와 코딩 에이전트를 연결하는 MCP(Model Context Protocol) 서버는 모두 TypeScript의 `Engine.execute`를 호출합니다. 그래서 에이전트가 검증한 세션을 사람이 터미널에서 열어 바뀐 코드를 살펴볼 수 있습니다. (출처: [CLI](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/cli.ts#L239-L267), [MCP 서버](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/mcp.ts#L136-L151), [세션 공유](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/README.md#L88-L94))

| 파일 | 맡은 일 |
| --- | --- |
| [src/engine.ts](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L854-L906) | 실행할 명령을 정하고 프로젝트 상태를 복제해 분석 작업을 요청합니다. |
| [src/planner.ts](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/planner.ts#L120-L152) | 측정한 함수 목록과 사용자가 지정한 대상을 대조해 수정할 곳을 고릅니다. |
| [crates/fa-worker](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-worker/src/main.rs#L350-L362) | Rust 작업 프로세스가 분석 요청과 검증 요청을 구분해 실행합니다. |
| [crates/fa-stats](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-stats/src/verdict.rs#L74-L132) | 실행 시간 세 묶음을 비교해 속도 차이를 판정합니다. |
| [src/optimizer.ts](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/optimizer.ts#L40-L100) | 검증을 통과한 수정안 중에서 목표에 맞는 안을 고릅니다. |

## Zod에서 0.238초를 줄인 과정

### 반복해서 찾는 숫자를 한 번만 모아 두기

Zod는 입력값이 정해 둔 규칙에 맞는지 확인하는 라이브러리입니다. 실험에서는 허용할 숫자들을 묶은 규칙을 128개 만들고 입력 1,024개를 검증했습니다. 함수를 지정하지 않고 `optimize`를 실행하자 내부 함수 `getEnumValues`가 수정 대상으로 뽑혔습니다. (출처: [Zod 4.1.12 실험 설계](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/scripts/qa/feats/zod/README.md#L1-L18))

이때 함수 이름을 어떻게 찾을까요? 기본 분석 경로에서 작업 프로세스는 소스 파일을 색인하고, 명령을 실행하면서 어느 함수에 시간을 얼마나 쓰는지 측정합니다. 이 과정을 프로파일링이라고 합니다. 계획을 짤 때는 사용자가 지정한 함수와 호출을 다시 재현할 대상이 있는지 살피고, 둘 다 없다면 내장 규칙으로 수정할 수 있는 함수를 우선 고려합니다. 가장 오래 걸린 함수와 실제로 고쳐 볼 함수가 달라질 수 있습니다. (출처: [색인과 프로파일링](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-worker/src/main.rs#L219-L263), [수정 대상 선택 순서](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/planner.ts#L120-L152))

이 실험의 별도 비교 코드에는 `STATUS_0_0`에 숫자 `0`을, 반대로 `0`에 이름 `STATUS_0_0`을 연결하는 객체가 나옵니다. 숫자와 이름이 양방향으로 들어 있는 목록에서 특정 숫자가 있는지 여러 차례 확인한다고 생각해 보세요. 매번 배열을 처음부터 훑으면 목록이 길어질수록 같은 항목을 여러 번 읽게 됩니다. 이때 숫자를 집합(`Set`)에 한 번 모아 두면 그 뒤로는 집합에 있는지만 물어볼 수 있습니다. (출처: [비교용 입력 생성](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/scripts/qa/feats/zod/compare.mjs#L41-L49), [실제로 선택한 변경](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/scripts/qa/feats/zod/README.md#L3-L5))

여기서 배열을 무조건 집합으로 바꾸면 문제가 생깁니다. 배열에 같은 값이 두 번 들어 있어도 집합에는 한 번만 남습니다. 내장 규칙은 배열 변수를 참조하는 곳을 훑고, 해석할 수 없는 사용처가 있으면 변환을 포기합니다. 빈 배열에 값을 추가한 뒤 그 배열을 돌려주는 경우에는 조회용 집합을 따로 유지하는 경로도 있습니다. 그러면 반환 배열에 담긴 순서와 중복을 보존할 수 있습니다. (출처: [변환 전 검사와 조회용 집합 생성](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/ts/membership.ts#L133-L220))

### 수정한 폴더를 그대로 재지 않는 이유

각 시도에는 수정할 복사본 `edit`와 작업 설명서 `TASK.md`가 생깁니다. 내장 규칙을 적용하거나 지정한 외부 편집기를 호출하고 나면, 엔진은 바뀐 부분만 패치로 추립니다. 그런 다음 깨끗한 복사본 두 개를 다시 만들고 한쪽에만 그 패치를 적용합니다. 이렇게 하면 편집 중에 생긴 임시 파일에 기대지 않고 **나중에 전달할 패치만으로도 같은 결과가 나는지** 확인할 수 있습니다. (출처: [편집 공간](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L645-L662), [편집 주체 선택](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L725-L767), [검증용 복사본](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L1020-L1045))

Zod 실험에서 명령의 최종 출력은 여러 계산 결과를 한 값으로 요약한 체크섬이었습니다. 중간 호출이 똑같은지 알아보려면 더 자세히 볼 필요가 있습니다. 호출 재현(replay) 단계에서는 같은 입력을 원본 두 곳에 먼저 넣습니다. 두 원본이 일치해야 그 답을 수정본과 비교할 기준으로 쓸 수 있습니다. 필수 사례에서 원본이 불안정하면 검사를 중단합니다. (출처: [원본끼리 먼저 비교하는 코드](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-worker/src/verify.rs#L281-L320))

| 확인한 범위 | Zod 실험 기록 |
| --- | --- |
| 함수 호출 재현 | 기록한 호출 28건과 생성한 사례 8건을 사용해 일부러 심은 오류 3개를 모두 발견했습니다. |
| 기존 프로젝트 테스트 | 선택한 67개 파일의 테스트 766건을 원본과 수정본이 각각 통과했습니다. |
| 별도 비교 프로그램 | 4,100개 사례에서 값의 순서를 검사하고, 오류 세부 내용까지 포함해 입력 검증 결과 49,184건을 대조했습니다. |

기존 테스트와 별도 비교는 이 사례를 위해 추가로 수행한 검사입니다. 다른 프로젝트에서도 도구가 알아서 수만 건의 비교를 해 준다는 뜻으로 읽으면 안 됩니다. (출처: [검사별 범위](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/scripts/qa/feats/zod/README.md#L20-L27), [저장한 검사 결과](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/benchmarks/v4-real.json#L1635-L1663))

### 원본을 한 묶음 더 재면 무엇이 보일까

원본과 수정본 두 벌을 만들었는데 시간 기록은 세 묶음입니다. Rust 코드에서 `Base`와 `Control`은 둘 다 같은 원본 경로를 가리킵니다. 세 번째 묶음은 **코드를 바꾸지 않아도 측정값이 얼마나 흔들리는지** 알기 위한 대조군입니다. 세 묶음의 실행 순서를 섞고, 매번 결과가 기준과 일치하는지도 다시 봅니다. (출처: [교차 실행과 결과 비교](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-worker/src/verify.rs#L824-L853))

![Zod 원본과 대조군은 0.89초 부근에, 수정본은 0.66초 부근에 중앙값이 위치한 점 그래프]({{ '/img/reviews/2026/el4cteo-fast-anything/zod.svg' | relative_url }})

Zod 명령을 각 조건에서 11회씩 실행한 기록입니다. 가로 위치는 실행 시간이며, 가까운 점은 위아래로 벌렸습니다. 리뷰어 작성, 분석 커밋 기준. (출처: [실행 시간 33개](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/benchmarks/v4-real.json#L1675-L1722), [측정 코드](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-worker/src/verify.rs#L828-L850))
{: .caption}

수정본의 점을 보면 0.84초가 걸린 실행도 있습니다. 그 한 번을 뽑았다면 개선 폭이 작아 보였겠죠. 기록을 작은 값부터 늘어놓고 여섯 번째 값인 중앙값을 택하면 원본은 약 0.895초, 수정본은 0.657초입니다. **속도는 1.36배로 늘고 걸린 시간은 약 26.6% 감소**했습니다. Node.js 시작과 TypeScript 로딩까지 포함한 명령 전체의 시간입니다. (출처: [측정 범위](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/scripts/qa/feats/zod/README.md#L20-L23), [원자료](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/benchmarks/v4-real.json#L1664-L1722))

### 1.36배라는 숫자를 검증하는 법

프로그램은 측정한 시간에서 중복을 허용해 표본을 다시 뽑고, 두 묶음의 중앙값 비율을 여러 번 구합니다. 이런 방식을 부트스트랩이라고 합니다. 원본과 수정본을 비교해 속도 배율의 95% 구간을 얻고, 원본과 원본 재측정을 비교해 자연스러운 변동 폭을 구합니다. 대조군의 경우 구간 양 끝 중 1배에서 더 멀리 떨어진 쪽을 쓰며 최소 변동 폭을 0.5%로 둡니다. (출처: [재표집과 변동 폭 계산](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-stats/src/bootstrap.rs#L7-L108))

속도 판정 부분만 추린 의사코드입니다. 세 묶음에 유효한 측정값이 충분하다고 가정합니다. (출처: [판정 함수](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-stats/src/verdict.rs#L74-L132))

```python
low, high = speedup_interval(base, trial)
noise = noise_from_repeated_baseline(base, control)
threshold = max(1 + noise, 1 / (1 - min_gain))
if low > threshold:
    return "Faster"
if high < 1 / (1 + noise):
    return "Slower"
return "Same"
```

Zod 기록에 직접 대입해 보겠습니다.

- 최소 시간 절감률은 3%입니다. 원래 시간의 97% 이내에 끝나려면 속도는 약 1.031배가 필요합니다.
- 원본 재측정에서 얻은 변동 폭이 약 4.28%여서 두 기준 중 더 높은 **1.043배**를 넘어야 합니다.
- 측정된 속도 배율의 95% 구간은 약 1.164~1.405배입니다. 가장 낮은 쪽도 1.043배를 웃돕니다. 그래서 속도 개선 판정을 받습니다. (출처: [Zod 판정값](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/benchmarks/v4-real.json#L1671-L1681))

`Same`에는 측정값이 흔들려 차이를 가리기 어려운 경우도 포함됩니다. 속도 최적화 모드에서 작업 프로세스는 이런 경우에 `inconclusive`를 돌려줍니다. 속도가 충분히 개선돼도 최대 메모리 사용량이 허용 범위를 넘으면 탈락합니다. Zod에서 기록한 메모리 비율의 구간은 약 0.977~1.016배로 1을 포함합니다. 이 결과로 메모리까지 줄었다고 결론 내리기는 어렵습니다. (출처: [상태 결정](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/crates/fa-worker/src/verify.rs#L862-L881), [메모리 기록](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/benchmarks/v4-real.json#L1772-L1779))

### 통과한 후보를 곧바로 적용하지 않는 이유

엔진은 같은 표본에서 가능한 중앙값의 분포를 계산할 수 있으면 속도 판정을 한 번 더 점검합니다. 이 계산이 처음 판정과 어긋나면 `keep`을 `inconclusive`로 바꿉니다. 같은 관측값을 다른 방식으로 계산하는 과정이라 측정 당시의 컴퓨터 부하나 실험용 데이터 선택의 영향은 그대로 남습니다. (출처: [재계산](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/calibration.ts#L111-L153), [불일치 처리](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L1101-L1110), [실험 범위](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/v4-benchmarks.md#L18-L20))

속도만 목표로 삼았을 때는 통과한 후보들을 속도 배율 구간의 하한이 높은 순서로 세웁니다. 1위가 다른 언어로 옮긴 구현이라도, 원래 언어로 고친 후보의 상한이 1위의 하한에 닿으면 해당 후보를 우선합니다. 성능 범위가 겹칠 때 새 언어와 빌드 도구를 들여오는 부담까지 생각한 선택으로 읽힙니다. (출처: [후보 자격과 선택 순서](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/optimizer.ts#L40-L100))

사용자가 변경 내역을 읽고 `apply`를 요청하면 그때 실제 프로젝트에 반영합니다. 이 사이에 프로젝트가 바뀌었다면 다시 분석하라는 오류가 납니다. 저장한 패치와 적용할 파일의 내용도 대조합니다. 검증이 끝난 뒤 동료가 고친 파일을 그대로 덮어쓰지 않도록 한 장치입니다. (출처: [후보 적용](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/engine.ts#L550-L568), [패치와 파일 검사](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/src/workspace.ts#L595-L632))

## 설치와 사용

README는 Node.js 24.14 이상과 Git을 요구합니다. 아래 첫 줄은 npm에 게시된 최신 버전을 설치합니다. 이 글에서 읽은 버전과 같은지 두 번째 줄로 확인할 수 있습니다. (출처: [설치와 버전 확인](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/README.md#L38-L48))

```sh
npm install -g @el4cteo/fast-anything
fast-anything --version
fast-anything doctor
```

프로젝트에 반복 실행할 수 있는 npm `bench` 스크립트가 있다면 다음 순서로 분석합니다. `inspect`로 프로젝트 정보를 살피고, `scan`으로 시간을 쓰는 곳을 측정한 뒤, `context`로 분석한 맥락을 확인합니다. 여기까지는 수정안을 적용하지 않습니다. (출처: [프로젝트 분석 예시](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/README.md#L50-L58))

```sh
fast-anything inspect
fast-anything scan --script bench
fast-anything context
```

직접 수정하고 싶다면 `prepare`로 편집할 복사본과 작업 설명을 받고, 편집 후 `verify`로 검사합니다. 에이전트에게 맡겼다면 같은 세션의 `diff`로 어떤 코드가 바뀌었는지 확인할 수 있습니다. (출처: [세션 사용법](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/cli.md#L65-L75))

## 결과를 해석할 때 주의할 점

- **실행하는 일이 달라지면 효과도 달라집니다.** Zod 실험은 숫자 규칙을 계속 만드는 조건입니다. 서비스 시작 때 작은 규칙 하나를 만들고 재사용한다면 집합으로 바꿔서 아낄 수 있는 시간도 달라집니다. (출처: [입력 규모와 적용 범위](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/scripts/qa/feats/zod/README.md#L1-L5))
- **복사본에서 실행해도 사용자 권한은 남습니다.** 명령은 환경 변수와 네트워크를 사용할 수 있고 기록한 호출에는 실제 입력이 남을 수 있습니다. 신뢰하는 코드와 폐기 가능한 데이터로 측정하고, 공유 전에 기록을 살펴야 합니다. (출처: [실행 권한과 기록 관리](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/docs/v4.md#L95))
- **라이선스**는 MIT와 Apache 2.0 중 하나를 선택할 수 있습니다. (출처: [패키지 선언](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/package.json#L30-L33), [MIT](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/LICENSE-MIT#L1-L21), [Apache 2.0](https://github.com/EL4CTEO/fast-anything/blob/36630542c4b1325336e7cb7f14457fc0bec46750/LICENSE-APACHE#L1-L15))

## 다시, 원본과 원본을 비교하는 이유

블렌더에서는 원본을 다시 그렸을 때도 픽셀값이 달라졌습니다. Zod에서는 같은 코드를 다시 돌려 본 덕분에 어느 정도의 시간 차이를 개선으로 인정할지 정할 수 있었습니다. 두 실험에서 대조군이 해 준 일이 조금씩 다릅니다. 하나는 결과가 달라진 책임을 수정안에 성급히 돌리지 않게 했고, 다른 하나는 수정안이 실제로 시간을 줄였다는 해석을 뒷받침했습니다.

## 이 글에서 다루지 못한 부분

이번에는 JavaScript·TypeScript의 함수 수정과 속도 검증 경로를 따라갔습니다. 다른 언어로 옮긴 구현의 빌드 과정, 서비스 부하 측정, 메모리 누수 탐지, 배포 파일 크기 비교는 분석 범위에서 제외했습니다.
