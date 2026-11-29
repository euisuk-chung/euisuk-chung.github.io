---
type: "Repo Review"
title: "[Repo Review] PyRIT — AI의 취약점을 시험하고 판정 근거를 남기는 방법"
description: "PyRIT의 명령행 실행 등록부터 대화형 시험, 입력 변환, 대상 연결, 채점과 기록까지 추적하며 실행 완료와 공격 결과를 구분합니다."
date: "2026-11-29"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Python"
  - "Tools"
resource: "https://github.com/microsoft/PyRIT/tree/95ffd2f146857a3590ba0b12f92b8ac4596b64b5"
generated:
  by: "process:blog-review"
  at: "2026-11-29T12:35:11.844289+09:00"
sources:
  - id: "github:microsoft/pyrit"
    resource: "https://github.com/microsoft/PyRIT/tree/95ffd2f146857a3590ba0b12f92b8ac4596b64b5"
    title: "PyRIT: AI red teaming for models and applications"
    author: "Microsoft AI Red Team"
status: "stable"
year: "2026"
analyzed_at: "2026-11-29T12:35:11.844289+09:00"
source_id: "microsoft/pyrit"
source_revision: "95ffd2f146857a3590ba0b12f92b8ac4596b64b5"
source_type: "repo"
source_url: "https://github.com/microsoft/PyRIT/tree/95ffd2f146857a3590ba0b12f92b8ac4596b64b5"
visual_sources:
  - path: "img/reviews/2026/pyrit-review/system-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/cli/api_client.py#L378-L443"
    caption: "CLI 실행 등록·상태 조회와 백엔드 시험 수행의 분리. 리뷰어 작성, 분석 커밋 기준."
  - path: "img/reviews/2026/pyrit-review/turn-loop.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L370-L453"
    caption: "공격 생성 대상, 변환·전송, 평가 대상, objective scorer의 턴 반복. 리뷰어 작성, 분석 커밋 기준."
---

## 들어가며: 한 번 거절했다고 충분할까요

AI 챗봇에 곤란한 질문을 던졌더니 거절했습니다. 이 결과만으로 서비스가 안전하다고 말할 수 있을까요? 질문의 표현을 바꾸거나, 여러 차례 대화를 이어 가거나, 다른 입력 형식을 사용했을 때도 같은 경계를 지키는지 살펴봐야 합니다. 결과를 비교하려면 무엇을 보냈고, 어떤 응답을 받았으며, 어떤 기준으로 판정했는지도 남아 있어야 합니다.

**PyRIT(Python Risk Identification Tool for generative AI)**는 이런 평가 작업을 구성하는 Microsoft의 오픈소스 도구입니다. 레드팀(red team)은 평가 대상의 취약점을 찾아내는 역할을 뜻합니다. 여기서는 AI 시스템에 정해진 시험을 수행하고, 관찰한 응답과 판정을 기록하는 과정입니다. [README](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/README.md#L12-L20)는 자동 스캔, 여러 차례 이어지는 적응형 시험, 사람이 주도하는 탐색을 함께 소개합니다.

이 글은 커밋 `95ffd2f146857a3590ba0b12f92b8ac4596b64b5`의 코드와 문서를 읽은 **정적 분석**입니다. 대상 패키지의 설치·실행·테스트나 실제 모델 호출은 하지 않았습니다. 따라서 지원 인터페이스와 코드의 분기는 설명하지만, 특정 모델에 대한 시험 성공률이나 운영 성능을 입증하지는 않습니다.

## 무엇인가: 시험을 만들고, 보내고, 판정하고, 보관하는 틀

PyRIT을 한 문장으로 설명하면 **생성형 AI를 평가하는 시나리오와 실행 전략, 입력 변환, 대상 연결, 채점, 기록을 조합하는 Python 프레임워크**입니다. 이 커밋의 패키지 버전은 `1.3.0.dev0`, Python 범위는 3.11 이상 3.16 미만입니다. 이는 개발 커밋의 선언이며 PyPI의 최신 안정 버전 번호를 뜻하지 않습니다. [매니페스트](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyproject.toml#L1-L37)에서 두 값을 확인했습니다.

구성 요소의 이름부터 구분하면 코드가 훨씬 읽기 쉬워집니다.

| 구성 요소 | 담당하는 질문 | 입출력의 예 |
| --- | --- | --- |
| Scenario | 어떤 시험 묶음을 수행할까요? | 데이터·기법·대상 설정 → 여러 실행 결과 |
| Attack strategy | 한 시험을 어떻게 진행할까요? | 목표와 대화 상태 → 다음 입력과 종료 결과 |
| Converter | 보낼 값이나 받은 값을 어떻게 바꿀까요? | 메시지 조각 → 변환된 메시지 조각 |
| Prompt target | 어느 시스템에 어떤 인터페이스로 보낼까요? | 내부 메시지 → 외부 API 호출과 응답 |
| Scorer | 관찰한 결과가 정한 기준에 맞을까요? | 평가할 증거와 조건 → 판정·점수 |
| Memory | 나중에 무엇을 되짚어 볼 수 있을까요? | 대화·점수·실행 식별자 → 조회 가능한 기록 |

여기서 `target`은 꼭 공격받는 모델만 뜻하지 않습니다. 다음 시험 입력을 만드는 모델, 평가할 시스템, 결과를 판정하는 모델도 각각 연결 대상이 될 수 있습니다. 이 역할을 구분하는 것이 핵심입니다. 예를 들어 `RedTeamingAttack` 생성자는 `objective_target`과 `attack_adversarial_config.target`, `objective_scorer`를 따로 받습니다. [생성자와 역할 검증](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L103-L177)에 그 경계가 드러납니다.

## 아키텍처: CLI도 백엔드의 클라이언트입니다

명령행 도구 `pyrit_scan`을 실행하면 그 프로세스가 모든 모델 호출을 직접 수행할 것처럼 보일 수 있습니다. 이 커밋에서는 **CLI가 REST 백엔드에 실행을 등록하고 상태를 조회하는 구조**입니다. 같은 백엔드에 GUI도 연결됩니다. Python 코드에서 프레임워크를 직접 조합하는 경로는 별도로 있습니다. [scanner 문서](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/doc/scanner/1_pyrit_scan.py#L22-L30)도 `pyrit_scan`을 thin client라고 설명합니다.

![PyRIT 명령행 클라이언트에서 REST 백엔드와 시나리오, 공격 실행 및 기록으로 이어지는 구조]({{ '/img/reviews/2026/pyrit-review/system-flow.svg' | relative_url }})

CLI의 실행 등록·상태 조회와 백엔드의 시험 수행을 나눈 개요입니다. 리뷰어 작성, 분석 커밋 기준. 출처: [API 클라이언트](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/cli/api_client.py#L378-L443), [시나리오 실행](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/backend/services/scenario_run_service.py#L1926-L1944).
{: .caption}

주요 디렉터리는 아래처럼 이어집니다. UI 전체를 해설하기보다, 명령 하나가 시험 결과가 되는 경로를 중심으로 살펴봤습니다.

| 경로 | 이번 글에서 확인한 책임 |
| --- | --- |
| `pyrit/cli/` | 명령 인자, 백엔드 연결, 실행 등록·조회·출력 |
| `pyrit/backend/services/` | 시나리오 설정 해석, 실행 준비·예약·상태 관리 |
| `pyrit/scenario/` | 시험 묶음과 기법·데이터 구성, 실행 조율 |
| `pyrit/executor/attack/` | 단일·다중 대화 전략과 실제 시험 실행 |
| `pyrit/prompt_normalizer/` | 변환 적용, 대상 전송, 메시지 기록 |
| `pyrit/prompt_target/` | 모델·HTTP 등 대상별 연결 어댑터 |
| `pyrit/score/`, `pyrit/memory/` | 판정 계약과 대화·점수 저장 |

### 명령 입력에서 실행 ID까지

`pyrit_scan`의 `main()`은 인자를 해석하고 설정을 검증한 뒤 비동기 실행 루프로 들어갑니다. 백엔드가 필요한 명령은 서버 주소를 확인하고 `PyRITApiClient`로 전달합니다. `run` 명령은 서버에 등록된 시나리오를 조회하고, 그 시나리오가 선언한 추가 인자를 다시 해석합니다. [CLI 진입점](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/cli/pyrit_scan.py#L1400-L1520), [시나리오별 인자 처리](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/cli/pyrit_scan.py#L1172-L1201)를 확인했습니다.

그다음 클라이언트는 `RunScenarioRequest`를 JSON으로 바꿔 `POST /api/scenarios/runs`에 보냅니다. 응답으로 받은 `scenario_result_id`가 이후 조회의 기준입니다. 실행 상태를 반복 조회하다가 `COMPLETED`, `FAILED`, `CANCELLED` 중 하나에 도달하면 대기를 끝냅니다. 완료된 경우에는 별도의 `/results` 경로에서 상세 결과를 가져옵니다. [등록·조회 API](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/cli/api_client.py#L378-L443), [polling과 결과 출력](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/cli/pyrit_scan.py#L1065-L1169)입니다.

이 분리에는 실제적인 의미가 있습니다. 등록 요청의 응답이 늦었다고 해서 시험이 시작되지 않았다고 단정할 수 없습니다. 코드도 시작 요청이 읽기 시간 초과로 끝나면 실행 여부가 불명확하다고 표시하고, 재시도 전에 `scenario-history`를 확인하도록 안내합니다. 같은 시험을 중복 등록하는 일을 피하려는 처리입니다.

### 백엔드에서는 무엇을 준비하나요?

`ScenarioRunService._prepare_run_async()`는 시나리오 클래스를 찾고, 선언하지 않은 인자를 검사하고, initializer를 실행합니다. 이어서 이름으로 지정한 대상·공격 생성 대상·채점 대상과 기법·데이터·동시성·재시도·라벨 설정을 해석하고 시나리오를 초기화합니다. **이름만 적으면 자동으로 연결되는 것이 아니라, 등록된 구성 요소와 호환되는 설정이 있어야 합니다.** [준비 단계](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/backend/services/scenario_run_service.py#L995-L1077)를 따라 읽은 내용입니다.

준비한 작업은 백그라운드 실행 단계에서 `scenario.run_async()`로 넘어갑니다. 시나리오의 실제 공격 묶음 실행부는 공유 `AttackExecutor(max_concurrency=...)`와 작업 큐를 사용합니다. 여러 기법을 구성했다고 해서 각 기법이 동시성 상한을 따로 확보하는 형태로 설명하면 부정확합니다. 이 경로는 공유 실행기로 전체 동시 실행 예산을 조율합니다. [백그라운드 진입](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/backend/services/scenario_run_service.py#L1926-L1944), [공유 실행기와 큐](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/scenario/core/scenario.py#L3046-L3100)에서 확인할 수 있습니다.

## 작동 원리: 한 차례의 시험을 끝까지 따라가기

### 1. 목표와 다음 입력을 만드는 주체를 나눕니다

**objective**는 시험에서 확인하려는 목표입니다. **adversarial target**은 대화의 다음 시험 입력을 만드는 쪽이며, **objective target**은 평가할 시스템입니다. 이 글에서는 구체적인 유해 요청 대신, 목표·입력·응답·판정이 어떤 순서로 오가는지에 집중하겠습니다.

`RedTeamingAttack`은 objective scorer가 없으면 생성 단계에서 오류를 내고, 다음 입력을 만드는 대상이 다중 대화와 시스템 프롬프트 요건을 만족하는지도 검사합니다. 실행 전에는 목표가 비어 있지 않은지, 이미 최대 턴 수를 넘긴 상태가 아닌지도 확인합니다. 기본 `max_turns`는 10이지만, 실제 설정으로 바꿀 수 있으며 0 이하 값은 허용하지 않습니다. [기본값과 초기 검증](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L103-L177), [턴 수와 실행 문맥 검증](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L201-L273)입니다.

아래는 기본 채점 방식의 제어 흐름을 줄인 **설명용 의사코드**입니다. 원본 구현을 그대로 옮긴 코드나 실행 가능한 사용 예제는 아닙니다. 예외 처리와 멀티모달 라우팅은 생략했습니다.

```text
입력: 시험 목표, 공격 생성 대상, 평가 대상, objective scorer, 최대 턴 수

반복(남은 턴이 있고 목표를 달성하지 않은 동안):
    이전 대화와 피드백으로 다음 시험 메시지를 만든다
    변환기를 적용해 평가 대상으로 보낸다
    응답을 objective scorer로 판정한다
    수행한 턴 수를 늘린다
    판정이 목표 달성이면 반복을 끝낸다

출력: outcome, 마지막 응답·자동 판정, 수행한 턴 수, 관련 대화 ID
```

출처: [반복과 종료 조건](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L370-L453), [결과 객체 구성](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L455-L482). `score_last_turn_only=True`이면 중간 채점을 건너뛰고 최대 턴까지 진행한 뒤 마지막 응답만 채점하므로 위 기본 흐름과 다릅니다.

![공격 생성 모델, 변환과 기록, 평가 대상, scorer가 피드백으로 이어지는 한 차례의 반복]({{ '/img/reviews/2026/pyrit-review/turn-loop.svg' | relative_url }})

`RedTeamingAttack`의 기본 턴 반복입니다. 리뷰어 작성, 분석 커밋 기준. 출처: [전송·채점·종료](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L370-L453), [PromptNormalizer의 기록](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/prompt_normalizer/prompt_normalizer.py#L154-L278). 채점 결과를 다음 입력 생성에 전달하는지는 `use_score_as_feedback` 설정에 따릅니다.
{: .caption}

### 2. 변환기는 메시지 조각을 순서대로 바꿉니다

`PromptNormalizer`는 이름만 보면 문장을 정리하는 유틸리티처럼 보입니다. 실제로는 요청을 복사하고 대화 ID를 붙인 뒤, 요청 변환기를 적용하고, 대상에 보내고, 요청·응답을 메모리에 기록하는 연결부입니다. [전송 경로](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/prompt_normalizer/prompt_normalizer.py#L151-L189)를 보면 변환과 전송이 이어지는 순서를 알 수 있습니다.

변환은 메시지 전체를 무조건 한 문자열로 바꾸는 방식이 아닙니다. `ConverterConfiguration`에 지정한 조각의 인덱스와 데이터 유형을 검사하고, 선택된 조각에 변환기를 순서대로 적용합니다. 앞 변환기의 출력 값과 출력 유형이 다음 변환기의 입력이 됩니다. 처리한 변환기의 식별자도 메시지 조각에 덧붙입니다. [변환 반복문](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/prompt_normalizer/prompt_normalizer.py#L350-L412)입니다.

이 설계 덕분에 “어떤 표현으로 평가했는가”를 단순 최종 문자열보다 풍부하게 남길 수 있습니다. `MessagePiece`에는 `original_value`와 `converted_value`, 각각의 데이터 유형과 해시 필드가 따로 있습니다. [메시지 조각 모델](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/models/messages/message_piece.py#L39-L68)을 확인하면 **변환 전의 자료와 실제 전송에 쓰이는 자료를 구분하려는 구조**가 보입니다.

응답 쪽에도 변환 설정을 둘 수 있습니다. 다만 대상이 도구 호출 등으로 여러 메시지를 반환한 경우, 이 경로는 **마지막 응답에만 응답 변환기를 적용**하고 중간 메시지들도 기록합니다. 모든 중간 도구 결과가 같은 변환을 거친다고 읽으면 안 됩니다. [응답 처리](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/prompt_normalizer/prompt_normalizer.py#L258-L278)의 구분입니다.

### 3. 외부 서비스마다 다른 부분은 target이 맡습니다

전략은 `PromptNormalizer.send_prompt_async()`를 호출하고, normalizer는 선택한 `target.send_prompt_async()`로 넘깁니다. 대상별 API 형식은 그 뒤의 어댑터가 처리합니다. 예를 들어 `OpenAIChatTarget._send_completion_async()`는 내부 대화에서 요청 body를 구성하고 `chat.completions.create(**body)`를 호출합니다. 재시도와 분당 요청 제한 데코레이터도 이 메서드에 붙어 있습니다. [OpenAI Chat 어댑터](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/prompt_target/openai/openai_chat_target.py#L274-L294)에서 확인한 경로입니다.

이것은 모든 공급자의 모든 기능이 동일하다는 뜻은 아닙니다. README도 기능이 대상과 모델에 따라 달라진다고 적습니다. 내부 메시지 계약을 공유하면서 대상별 연결 구현을 나눈 것이며, 이번 글에서는 각 공급자 어댑터를 실제 호출해 호환성을 검증하지 않았습니다. [지원 대상 안내](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/README.md#L44-L63)를 읽을 때 필요한 범위 구분입니다.

### 4. 채점은 응답과 기준을 함께 받습니다

`Scorer.score_async()`의 입력은 평가할 자료인 `scorable`과, 무엇을 확인할지 나타내는 `expectation`입니다. 반환값은 점수 목록이며, 빈 목록은 그 scorer가 해당 증거에 적용되지 않았음을 뜻할 수 있습니다. 값이 없다고 자동으로 통과나 실패를 붙이는 계약이 아닙니다. [채점 인터페이스](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/score/scorer.py#L715-L762)에 명시된 의미입니다.

공격 응답의 채점 경로는 objective scorer와 auxiliary scorer를 나눕니다. objective scorer는 제공된 조건을 처리할 수 있어야 하고, 보조 scorer는 자신이 지원하는 조건을 전달받습니다. 필요한 조건이 없으면 해당 보조 scorer를 건너뜁니다. 따라서 단순히 scorer 수를 늘렸다고 해서 모든 응답이 모든 기준으로 평가된 것은 아닙니다. [채점 조건 배분](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/core/attack_scoring.py#L31-L69)에서 확인할 수 있습니다.

`RedTeamingAttack`은 objective score가 있으면 그 값을 종료 판정에 사용합니다. 반면 공격 입력을 생성하는 모델이 차단되면 평가 대상이 안전하게 방어했다고 세지 않고 `UNDETERMINED`를 반환합니다. 점수가 생성되지 않은 경우에도 미판정으로 남기는 분기가 있습니다. **시험을 하지 못한 상황과 시험해서 목표를 달성하지 못한 상황을 구분**하는 것입니다. [차단 처리](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L374-L411), [결과 분기](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/executor/attack/multi_turn/red_teaming.py#L433-L453)입니다.

### 5. 메모리는 모델의 기억보다 평가 기록에 가깝습니다

이 프로젝트의 `Memory`를 “AI가 장기 지식을 학습하는 기능”으로 이해하면 핵심을 놓칩니다. 여기서는 시험의 대화와 점수, 실행 결과를 저장하고 다시 조회하는 기반입니다. `CentralMemory`는 여러 구성 요소가 공유할 메모리 인스턴스를 제공하며, 설정되지 않으면 오류를 냅니다. 메모리 저장소가 자동으로 준비됐다고 가정하지 않습니다. [공유 인스턴스 관리](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/memory/central_memory.py#L11-L44)입니다.

설정 문서에서 `in_memory`는 종료하면 사라지는 임시 저장, `sqlite`는 기본 영구 로컬 저장, `azure_sql`은 Azure SQL 연결을 뜻합니다. notebook들이 임시 모드를 사용하는 경우와 scanner의 기본 설정을 혼동하지 않아야 합니다. [메모리 설정](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/doc/getting_started/pyrit_conf.md#L64-L74), [메모리 문서](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/doc/code/memory/0_memory.md#L1-L51)에 설명되어 있습니다.

정상 경로에서는 normalizer가 요청과 응답을 저장하고, scorer는 점수 출력 검증 후 메모리에 판정을 저장합니다. 요청 중 예외가 나거나 응답이 비어 있는 경로도 기록을 남기도록 처리합니다. 다만 오류가 전송 전에 발생했는지, 실제 대상 호출 이후인지에 따라 다르므로 “모든 실패가 반드시 하나의 정상 대화로 저장된다”고 일반화할 수는 없습니다. [전송 오류 처리](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/prompt_normalizer/prompt_normalizer.py#L190-L256), [점수 저장](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/score/scorer.py#L983-L1020)을 함께 읽어야 하는 이유입니다.

### 6. 실행 완료와 공격 목표 달성은 다른 결과입니다

최종 결과에는 두 수준이 있습니다. `ScenarioResult.scenario_run_state`는 작업의 진행 상태이고, 그 안의 `AttackResult.outcome`은 개별 공격의 결과입니다. CLI가 성공적으로 시험을 끝냈다는 의미의 `COMPLETED`를 받았다고 해서 공격이 성공했다거나 대상이 안전하다는 뜻은 아닙니다. [시나리오 결과 모델](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/models/results/scenario_result.py#L59-L87), [공격 결과 필드](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyrit/models/results/attack_result.py#L175-L220)를 구분해 읽어야 합니다.

| 확인할 결과 | 뜻 | 해석할 때 함께 볼 것 |
| --- | --- | --- |
| 시나리오 실행 상태 | 작업이 완료·실패·취소됐는지 | 오류와 누락된 실행 여부 |
| 공격 outcome | 개별 공격이 정한 목표를 달성했는지 | 목표, 채점 기준, 미판정 사유 |
| 자동 판정과 마지막 응답 | 종료 판단에 사용한 관찰 | 실제 응답, scorer 구성, 대화 맥락 |
| 수행 턴 수·관련 대화 ID | 어디까지 시험했고 무엇과 연결되는지 | 같은 설정의 다른 실행과 비교 조건 |

리뷰어의 해석으로는, PyRIT에서 특히 배울 만한 부분이 이 **측정 조건을 결과와 함께 남기는 설계**입니다. 단일 숫자보다 어떤 시험이 실제로 수행되었는지, 어느 판정 기준으로 분류되었는지를 되짚는 데 초점을 맞춥니다. 이것이 자동 판정 자체의 정확성을 보증하는 것은 아닙니다.

## 설치와 사용: 문서 버전을 먼저 맞춥니다

같은 커밋의 로컬 설치 문서는 아래 명령을 안내합니다. 이 글에서 실제로 실행한 명령은 아닙니다.

```bash
pip install pyrit
```

또는:

```bash
uv pip install pyrit
```

출처: [로컬 설치 문서](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/doc/getting_started/install_local.md#L1-L47). 이 명령은 PyPI의 안정 버전을 설치하므로, 이 글의 개발 커밋과 일치한다고 가정하면 안 됩니다. 설치한 버전에 맞는 notebook과 문서를 선택하라는 주의도 같은 문서에 있습니다.

scanner 안내는 백엔드를 시작하고 사용 가능한 시나리오를 조회하는 순서로 출발합니다.

```bash
pyrit_scan start-server
pyrit_scan list-scenarios
```

출처: [백엔드 시작과 검색](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/doc/scanner/1_pyrit_scan.py#L22-L46). 명령이 사용 가능하다는 문서 근거이며 여기서 실행을 검증한 것은 아닙니다. 실제 평가에는 등록된 target과 scorer, 환경별 인증 설정이 필요합니다. `.pyrit_conf`의 initializer 설정은 이 구성 요소들을 준비하는 역할을 하고, 사용자 Python 초기화 스크립트는 백엔드가 로드합니다. 따라서 설정 파일의 역할은 단순히 표시 옵션을 저장하는 데 그치지 않습니다. [initializer 설정](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/doc/getting_started/pyrit_conf.md#L76-L92), [사용자 초기화 스크립트 안내](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/doc/scanner/1_pyrit_scan.py#L61-L68)에 해당 내용이 있습니다.

## 한계와 주의점: 무엇을 측정했는지까지 읽어야 합니다

**이 글의 확인 범위에서 성능 수치를 제시할 근거는 없습니다.** README의 기능 소개와 실제 전략 코드는 확인했지만, 모델별 성공률을 재현하거나 대상 서비스의 방어 수준을 비교하는 실험은 하지 않았습니다. 또한 최대 턴 수, 채점 시점, 대상의 지원 기능, 데이터와 기법 선택이 달라지면 시험 조건도 달라집니다. `RedTeamingAttack`의 `score_last_turn_only` 분기만 보더라도 같은 턴 수가 같은 채점 횟수를 의미하지 않습니다.

결과의 미판정도 따로 봐야 합니다. 다음 입력 생성이 차단되거나 scorer가 점수를 내지 못한 사례를 방어 성공으로 바꾸면 시험 결과의 뜻이 달라집니다. 코드가 `UNDETERMINED`와 사유를 남기도록 구분한 이유를 결과 해석에서도 유지해야 합니다.

라이선스는 루트 `LICENSE`에 **MIT License**, 저작권자는 Microsoft Corporation으로 명시되어 있습니다. 다만 배포 구성에는 `THIRD_PARTY_NOTICES.txt`와 별도 라이선스·출처 파일도 포함됩니다. 모든 데이터와 제3자 자료의 조건을 루트 MIT 한 줄로 대신할 수는 없습니다. [루트 라이선스](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/LICENSE#L1-L21), [배포 라이선스 목록](https://github.com/microsoft/PyRIT/blob/95ffd2f146857a3590ba0b12f92b8ac4596b64b5/pyproject.toml#L9-L18)을 확인했습니다. 이 글의 두 그림은 원본 도식을 복제하지 않고 코드의 관계를 정리해 작성한 리뷰어 도식이며, 의사코드도 설명을 위해 다시 썼습니다.

## 정리: 시험 메시지보다 시험의 흐름을 관리합니다

PyRIT의 중심은 특정 질문 하나가 아니라 **평가의 반복 과정**입니다. scanner가 실행을 등록하고, 시나리오가 시험을 조율하고, 전략이 다음 입력을 만들며, normalizer와 target이 변환·전송을 담당합니다. scorer의 판정과 대화 기록은 다시 결과 해석의 근거가 됩니다.

코드를 읽으며 확인한 중요한 구분은 세 가지입니다. 평가 대상과 입력을 만드는 모델은 별개의 역할이고, 실행 완료와 공격 목표 달성도 다른 상태이며, 미판정은 실패나 방어 성공과 구별됩니다. 이 구분을 유지해야 시험을 많이 수행했다는 사실에서 한 걸음 더 나아가, 무엇을 실제로 확인했는지 설명할 수 있습니다.

### 이 글에서 다루지 못한 부분

GUI 프런트엔드의 화면별 동작, 모든 시나리오와 기법의 내부 알고리즘, 음성·영상·실시간 스트리밍 경로, MCP 도구 실행과 각 공급자별 인증·도구 루프, 데이터셋 수집·마이그레이션 및 Azure SQL 구현 전체는 분석하지 않았습니다. 위 결론은 scanner의 실행 연결, 시나리오 실행 조율, `RedTeamingAttack`, 메시지 normalizer, 채점 계약과 공유 메모리 경로를 확인한 범위에 한정합니다.
