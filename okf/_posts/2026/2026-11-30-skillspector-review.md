---
type: "Repo Review"
title: "[Repo Review] SkillSpector — 스킬을 설치하기 전, 무엇을 검사했는지까지 확인하기"
description: "SkillSpector의 입력 해석부터 정적·LLM 분석, 발견 보전과 억제, 점수·검사 완전성·종료 코드까지 추적하며 설치 판단의 경계를 살펴봅니다."
date: "2026-11-30"
tags:
  - "Repo Review"
  - "NVIDIA"
  - "AI Agent"
  - "Python"
  - "LangGraph"
  - "LangChain"
resource: "https://github.com/NVIDIA/SkillSpector/tree/aadffa3c4284877924df1b63e559ec3e8318281c"
generated:
  by: "process:blog-review"
  at: "2026-11-30T06:07:30+09:00"
sources:
  - id: "github:nvidia/skillspector"
    resource: "https://github.com/NVIDIA/SkillSpector/tree/aadffa3c4284877924df1b63e559ec3e8318281c"
    title: "SkillSpector"
    author: "NVIDIA"
status: "stable"
year: "2026"
analyzed_at: "2026-11-30T06:07:30+09:00"
source_id: "NVIDIA/SkillSpector"
source_revision: "aadffa3c4284877924df1b63e559ec3e8318281c"
source_type: "repo"
source_url: "https://github.com/NVIDIA/SkillSpector/tree/aadffa3c4284877924df1b63e559ec3e8318281c"
visual_sources:
  - path: "img/reviews/2026/skillspector-review/scan-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/graph.py#L52-L97"
    caption: "입력에서 보고서까지의 핵심 경로. 리뷰어 작성, 분석 커밋 기준."
  - path: "img/reviews/2026/skillspector-review/report-decisions.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/report.py#L2188-L2233"
    caption: "발견·검사 범위·실행 상태와 추천·종료 코드의 관계. 리뷰어 작성, 분석 커밋 기준."
---

## 들어가며: 설치할 스킬의 설명만 읽어도 될까요

코딩 에이전트에 스킬 하나를 추가하려고 합니다. 소개에는 반복 작업을 줄여 준다고 쓰여 있고, `SKILL.md`도 그럴듯합니다. 하지만 실제로 에이전트가 읽고 실행할 자료에는 셸 스크립트, 의존성 목록, 다른 문서와 도구 설정이 함께 들어갈 수 있습니다. 설명이 무엇을 약속하는지와, 그 묶음이 에이전트에게 어떤 행동을 요구하는지는 따로 살펴봐야 합니다.

**SkillSpector**는 이런 스킬 묶음을 설치하기 전에 검사하는 NVIDIA의 보안 분석 도구입니다. 지시문과 코드를 여러 분석기에 보내 의심되는 부분을 찾고, 위치·근거·위험 점수·검사 범위를 보고서로 남깁니다. 이 글에서는 탐지 패턴을 나열하는 데서 한 걸음 더 들어가, **어떤 자료를 읽었고, 분석이 빠졌을 때 결과를 어떻게 표시하며, 최종 설치 판단에는 무엇이 남는지**를 따라가겠습니다.

분석 기준은 [커밋 `aadffa3c4284877924df1b63e559ec3e8318281c`](https://github.com/NVIDIA/SkillSpector/tree/aadffa3c4284877924df1b63e559ec3e8318281c)입니다. 소스와 문서를 읽은 정적 분석이며, 대상 패키지 설치·실행·테스트나 실제 LLM·OSV 호출은 하지 않았습니다. 아래에서 설명하는 것은 구현의 연결과 분기이지, 탐지 정확도나 안전성을 재현 실험으로 입증한 결과는 아닙니다.

## 무엇인가: 스킬의 내용과 검사 상태를 함께 보고하는 스캐너

SkillSpector는 로컬 디렉터리·파일·ZIP·Git 주소 등의 입력을 받아 **정적 검사와 선택적 LLM 분석을 결합하고, 사람이 읽는 보고서와 기계가 읽는 결과를 만드는 Python 도구**입니다. 이 커밋의 매니페스트는 버전 `2.13.7`, Python `>=3.12,<3.16`, Apache-2.0을 선언합니다. 명령행 진입점은 `skillspector.cli_entry:app`입니다. [패키지 선언](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/pyproject.toml#L1-L15), [진입점 등록](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/pyproject.toml#L81-L85)을 기준으로 확인했습니다.

README는 17개 범주에 걸친 71개 취약점 패턴, 터미널·JSON·Markdown·SARIF 출력을 소개합니다. 또한 연구 데이터의 **분석 대상 31,132개 스킬 중 26.1%에 취약점이 있고 5.2%는 악의적 의도가 의심된다**고 적습니다. 이는 README가 소개하는 특정 연구 부분집합의 결과입니다. 현재 유통되는 모든 스킬의 위험 비율이나, 이 도구로 검사했을 때의 정밀도·재현율을 뜻하지 않습니다. [기능·연구 수치 소개](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/README.md#L8-L38)를 구분해서 읽어야 합니다.

여기서 중요한 출력은 위험 점수 하나가 아닙니다.

| 보고할 대상 | 읽어야 할 의미 |
| --- | --- |
| Finding | 어느 파일·규칙·위치에서 어떤 근거를 찾았는지 |
| Risk assessment | 적용된 점수 규칙 아래의 점수·등급·추천 |
| Analysis completeness | 요청한 검사 범위에서 무엇을 끝냈고 무엇을 검사하지 못했는지 |
| Execution status | 스캔 작업 자체가 정상적으로 수행됐는지 |

이 구분을 놓치면 “종료 코드가 0이다”, “점수가 낮다”, “설치해도 안전하다”를 같은 문장으로 바꾸기 쉽습니다. 실제 코드는 세 가지를 분리합니다.

## 아키텍처: 입력 정리에서 보고서까지

핵심 실행부는 LangGraph로 구성됩니다. `graph.py`는 입력 해석 → 문맥 구성 → 의존성 내용 검사 단계 → 여러 분석기 → 메타 분석 → 검사 기록 확정 → 보고서를 연결합니다. 의존성 내용 검사 노드는 그래프에 있지만, 해당 기능을 요청하지 않으면 `not_requested` 상태를 반환합니다. [실제 그래프 구성](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/graph.py#L52-L97), [의존성 검사 활성화 분기](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/dependency_inspection.py#L541-L554)입니다.

![SkillSpector가 입력을 로컬 검사 대상으로 정리하고 분석기와 메타 검토, 검사 기록 확정, 보고서로 전달하는 흐름]({{ '/img/reviews/2026/skillspector-review/scan-flow.svg' | relative_url }})

입력에서 보고서까지의 핵심 경로입니다. 리뷰어 작성, 분석 커밋 기준. 출처: [그래프 연결](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/graph.py#L52-L97). 의존성 내용 검사는 요청 시 활성화하고, LLM 분석은 설정에 따라 동작합니다.
{: .caption}

| 경로 | 이 글에서 추적한 책임 |
| --- | --- |
| `cli_entry.py`, `cli.py` | 명령 인자를 상태로 바꾸고 그래프 호출·출력·종료 코드 처리 |
| `input_handler.py`, `nodes/resolve_input.py` | 입력 종류 판별, 로컬 검사 경로·임시 자료 관리 |
| `nodes/build_context.py` | 파일·문맥·출처·검사 대상 목록과 누락 기록 구성 |
| `nodes/analyzers/` | 정적 패턴, 코드 구조, 의미·MCP 등 분석기 등록과 실행 |
| `nodes/meta_analyzer.py` | 발견 항목에 대한 LLM 검토와 설명 보강 |
| `inspection_ledger.py`, `nodes/finalize_inspection_ledger.py` | 분석기의 상태와 검사 범위·제한을 합산 |
| `nodes/report.py`, `suppression.py` | 억제 규칙 적용, 점수 계산, 추천과 보고서 생성 |

개발 문서에는 더 간단한 흐름도도 있지만, 여기서는 해당 커밋의 실제 연결을 기준으로 설명합니다. 특히 메타 검토 뒤에 검사 기록을 확정하는 단계가 있고, 그 결과가 최종 추천에도 영향을 줍니다.

### 명령은 어떻게 실행 상태가 되나요?

경량 진입점은 명령 구현을 필요할 때 불러옵니다. `--version`만 요청한 경우에는 스캐너와 공급자 구현을 불러오지 않고 버전을 출력하도록 나뉘어 있습니다. 이것은 명령 로딩의 구분이며 정적 스캔을 별도 엔진으로 구현했다는 뜻은 아닙니다. [경량 진입점](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/cli_entry.py#L34-L63)에서 확인할 수 있습니다.

`scan`의 인자는 `_scan_state()`에서 `input_path`, `output_format`, `use_llm`, `llm_requested`, baseline 등의 상태로 바뀝니다. `--no-llm`이 없으면 LLM 분석을 요청하며, 해당 옵션을 주면 `use_llm`과 `llm_requested`가 모두 거짓이 됩니다. 이후 `_run_graph_scan()`이 이 상태를 `graph.invoke()`에 전달합니다. [초기 상태 구성](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/cli.py#L352-L383), [그래프 호출](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/cli.py#L1767-L1811)입니다.

## 작동 원리: 무엇을 읽고, 어떤 근거를 남기나요?

### 1. 입력 주소를 검사할 자료로 바꿉니다

`InputHandler.resolve()`는 Git 저장소와 저장소 내부 경로, 파일 URL, 로컬 디렉터리, ZIP, 개별 파일을 나누어 처리합니다. 결과는 검사할 로컬 경로입니다. URL·압축 파일 등을 처리하면서 임시 디렉터리가 생기면 `resolve_input`이 `temp_dir_for_cleanup`도 상태에 넣어 호출자가 정리하도록 합니다. [입력 종류 분기](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/input_handler.py#L780-L833), [로컬 경로와 정리 정보](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/resolve_input.py#L44-L113)입니다.

이 단계부터 전체 워크플로의 자원 예산을 공유합니다. 입력을 가져오다 한계에 걸렸을 때 비어 있는 정상 디렉터리를 만들어 넘기지 않고, 별도의 잘림 신호를 전달하는 분기도 있습니다. 검사하지 못한 입력을 “검사했지만 발견이 없는 입력”으로 바꾸지 않으려는 처리입니다.

로컬 입력은 심볼릭 링크와 상위 경로를 검증하고, ZIP 항목은 압축 해제 루트 밖으로 나가는 경로를 거부합니다. 이런 경계 검사가 코드에 있다는 사실은 확인했지만, 모든 파일시스템·네트워크 공격을 막는다고 실행 검증한 것은 아닙니다. [로컬 경로 검증](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/input_handler.py#L266-L311), [ZIP 경로 검증](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/input_handler.py#L652-L697)에 범위가 드러납니다.

### 2. 검사할 파일과 검사하지 못한 부분을 함께 만듭니다

`build_context`가 반환하는 상태에는 단순 파일 문자열 외에 `artifact_inventory`, 파일별 메타데이터, 참조 관계, `inspection_ledger`, 로컬 분석용 캐시와 LLM 전달용 캐시 등이 포함됩니다. 즉 “무엇을 읽을까”와 “읽지 못한 자료를 어떻게 설명할까”를 함께 준비합니다. [문맥 상태의 반환값](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/build_context.py#L4009-L4055)을 보면 구분이 선명합니다.

검사 대상 자체가 신뢰할 수 없는 자료이므로 크기·깊이·시간에 제한을 둡니다. 문서에 정리된 기본값 중 일부는 아래와 같습니다.

| 자원 | 기본 상한 | 범위 |
| --- | --- | --- |
| 발견할 항목 수 | 10,000개 | 스킬 묶음 하나 |
| 파일시스템 탐색 깊이 | 64 | 스킬 묶음 하나 |
| 발견 단계 시간 | 30초 | 스킬 묶음 하나 |
| 원본 소스 캐시 | 64 MiB | 일반 파일과 확장한 중첩 자료 합계 |
| 단일 파일 캐시 | 16 MiB | 파일 하나 |
| 전체 워크플로 시간 | 1,080초 | 그래프 실행 하나 |

출처는 [자원 제한 문서](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/docs/ANALYSIS_RESOURCE_BOUNDS.md#L18-L29)입니다. 이 수치는 처리 성능 벤치마크가 아니라 검사에 허용한 한도입니다. 한도에 걸렸다면 그 사실을 부분 분석으로 남겨야 하며, 64 MiB를 읽었다고 모든 종류의 해석까지 끝났다는 뜻도 아닙니다.

### 3. 여러 분석기가 같은 문맥에서 근거를 찾습니다

분석기 레지스트리는 패키지 안의 모듈을 찾아 `ANALYZER_ID`와 호출 가능한 `node`가 있는 구현을 등록합니다. 그래프는 등록된 분석기를 `guard_analyzer_node()`로 감싸 연결하고, `is_available()`을 제공하는 모듈이 사용 불가능하면 연결하지 않는 분기도 둡니다. 따라서 README의 패턴 수만 보고 모든 환경에서 같은 분석기가 모두 성공했다고 가정하면 안 됩니다. [분석기 발견](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/analyzers/__init__.py#L34-L64), [그래프 등록](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/graph.py#L65-L92)입니다.

정적 패턴의 한 예로 프롬프트 주입 검사 모듈은 기존 지시를 무시하거나 안전 규칙을 우회하라는 표현을 정규식과 신뢰도 값으로 정의합니다. 숨겨진 지시, 제어 문자와 공백을 이용한 신호도 별도 규칙으로 다룹니다. 여기서 패턴 일치는 검토할 근거가 생겼다는 뜻이며, 일치한 문장이 실제 공격에 성공했다는 뜻은 아닙니다. [P1·P2 규칙의 시작](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/analyzers/static_patterns_prompt_injection.py#L48-L94)에 이런 설계가 보입니다.

LLM 기반 `semantic_security_discovery`는 키워드 자체보다 자연어의 의도와 맥락을 보는 역할로 구성됩니다. `use_llm=False`이면 이 노드는 발견 항목 없이 `disabled` 상태를 반환합니다. 정적 분석과 의미 분석은 서로 다른 검사이며, 한쪽을 껐다고 다른 쪽이 같은 의미까지 대신 확인한 것은 아닙니다. [의미 분석의 목적](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/analyzers/semantic_security_discovery.py#L68-L105), [비활성화 분기](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/analyzers/semantic_security_discovery.py#L109-L120)입니다.

### 4. 정적 검사라고 항상 오프라인인 것은 아닙니다

공급망 검사 중 SC4는 의존성 이름과 버전을 OSV 취약점 정보와 대조합니다. 클라이언트에는 OSV 배치 조회와 개별 취약점 조회 주소가 있고, 선택적으로 로컬 스냅샷을 사용합니다. `--no-llm`은 LLM 분석을 끄는 옵션이므로, 이것만으로 모든 네트워크 요청이 사라진다고 설명하면 틀립니다. [OSV 클라이언트](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/analyzers/osv_client.py#L55-L56), [조회 함수의 계약](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/analyzers/osv_client.py#L768-L791), [스냅샷 범위 안내](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/README.md#L1305-L1308)를 함께 확인했습니다.

실제 SC4 경로는 조회로 처리한 항목과 아직 확인하지 못한 항목을 나누고, 후자에 제한된 정적 목록을 적용합니다. OSV에 도달하지 못했고 대체 목록에서도 일치가 없으면, 그 빈 결과를 안전 판정으로 숨기지 않고 불완전한 취약점 조회라는 근거를 남깁니다. [OSV 후 대체 목록과 경고 분기](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/analyzers/static_patterns_supply_chain.py#L3573-L3634)입니다.

또한 의존성 **이름·버전 조회**와 패키지 **내용 검사**는 다른 기능입니다. `--inspect-dependencies`는 지원하는 npm 잠금 파일에서 정확한 공개 패키지 자료를 가져와 SHA-512 무결성을 확인하고, 별도 Linux 작업자에서 정적으로 검사하는 선택 기능입니다. 문서는 이때 패키지를 설치하거나 그 코드를 실행하지 않는다고 명시합니다. 지원하지 않는 자료·격리 환경 부재·예산 소진은 불완전 검사로 남깁니다. [선택적 의존성 내용 검사](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/README.md#L1310-L1325)입니다. 이 글에서는 그 격리 작업자 내부 전체를 분석하거나 직접 실행하지 않았습니다.

### 5. 메타 분석은 정적 발견을 LLM 마음대로 지우지 않습니다

`meta_analyzer`라는 이름만 보면 정적 검사 결과를 LLM이 걸러 최종 통과 여부를 정할 것처럼 느껴질 수 있습니다. 하지만 **이 커밋의 `apply_filter()`는 결정적 분석으로 얻은 발견 항목을 LLM의 의견만으로 제거하지 않습니다.** 함수 설명과 실제 반복문이 모두 이 원칙을 담고 있습니다. [메타 검토 계약](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/meta_analyzer.py#L488-L504), [항목 보전과 보강](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/meta_analyzer.py#L571-L623)입니다.

LLM 응답의 `finding_id`는 제출했던 항목·위치와 대조합니다. 일치하는 검토가 없거나 동의하지 않으면 `llm-unconfirmed` 등의 주석을 붙여 남깁니다. 확인된 항목은 설명·수정 안내를 보강할 수 있고, 신뢰도는 원래 값과 새 값 중 큰 값을 사용합니다. 단순히 “LLM이 오탐이라고 했으니 삭제한다”는 흐름이 아닙니다.

다음은 이 분기를 줄인 **설명용 의사코드**입니다. 원본 구현을 그대로 복사한 코드나 실행 예제가 아니며, 위치 매칭·특수 규칙·배치 처리는 생략했습니다.

```text
입력: 정적 분석의 발견 목록, 해당 항목에 대한 LLM 검토
각 발견 항목에 대해:
    검토를 finding_id 및 파일·규칙·위치와 대조한다
    검토가 없거나 확인되지 않았다면:
        미확인 주석을 붙이고 원래 발견을 유지한다
    확인되었다면:
        발견을 유지하고 설명·수정 안내·신뢰도를 보강한다
출력: 보전된 발견 목록과 검토 근거
```

LLM을 끈 경로도 정적 발견을 보존하며 기본 수정 안내를 채웁니다. LLM 호출이 실패한 경로에는 발견을 통과시키면서 검토 실패를 표시하는 처리가 있습니다. 이것이 이 부분에서의 *fail closed*입니다. 검토가 끝나지 않았다는 이유로 경고를 지워 깨끗한 결과처럼 보이게 하지 않습니다. [LLM 비활성화](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/meta_analyzer.py#L894-L907), [호출 실패 처리](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/meta_analyzer.py#L1102-L1137)에 근거합니다. 설정 자체가 잘못된 일부 오류는 다시 발생시키는 분기도 있으므로 모든 실패가 정상 보고서로 변환된다고 일반화하지는 않습니다.

### 6. 억제 규칙을 적용한 뒤 점수를 계산합니다

최종 보고 단계는 선택된 발견을 baseline과 대조해 활성 항목과 억제 항목으로 나눕니다. **억제된 항목은 위험 점수 계산에서 빠집니다.** baseline은 이미 검토한 발견을 반복 보고하지 않게 하는 정책 자료이며, 위험이 사라졌다는 증거는 아닙니다. [억제 후 점수 계산](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/report.py#L2188-L2199)에서 순서를 확인할 수 있습니다.

스킬 작성자가 묶음에 넣어 둔 baseline은 기본적으로 자동 적용하지 않습니다. CLI는 이를 발견했다는 안내만 하고, `--use-shipped-baseline`을 명시했을 때 적용합니다. 검사받는 쪽이 자신에게 불리한 발견을 숨길 수 있는 설정이므로 이 경계가 중요합니다. [동봉 baseline 안내](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/cli.py#L386-L407), [적용 분기](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/cli.py#L1049-L1066)입니다.

점수는 활성 발견의 심각도와 신뢰도 등을 조합한 규칙 기반 값입니다.

| 계산 요소 | 구현에서 확인한 규칙 |
| --- | --- |
| 기본 점수 | CRITICAL 50, HIGH 25, MEDIUM 10, LOW 5 |
| 신뢰도 | 0–1로 제한하며, 0 이하 항목은 점수에 기여하지 않음 |
| 같은 규칙의 반복 | 심각도가 높은 순으로 최대 세 번, 가중치 1·0.5·0.25 |
| 실행 파일에 있는 발견 | 해당 발견의 기여에 1.3배 적용 |
| 최종 값 | 일부 규칙·검사 공백의 하한을 반영하고 정수화, 최대 100 |

[기본 점수](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/report.py#L623-L628), [반복 가중치](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/report.py#L655-L656), [계산과 점수 하한](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/report.py#L685-L787)을 정리했습니다. 모든 파일을 무작정 같은 횟수로 더하거나, 실행 가능한 파일이 하나 있다는 이유로 보고서 전체를 1.3배 하는 방식은 아닙니다. 이 점수는 확률로 보정된 “침해 가능성 37%” 같은 수치도 아닙니다.

### 7. 낮은 점수라도 검사가 불완전하면 추천은 달라집니다

점수 구간의 기본 추천은 아래와 같습니다.

| 점수 | 등급 | 기본 추천 |
| --- | --- | --- |
| 0–20 | LOW | SAFE |
| 21–50 | MEDIUM | CAUTION |
| 51–80 | HIGH | DO_NOT_INSTALL |
| 81–100 | CRITICAL | DO_NOT_INSTALL |

출처: [점수 구간과 추천](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/report.py#L103-L120). 여기서 끝나지 않습니다. LLM 단계가 제대로 수행되지 않았거나, 치명적 검사 예외·전혀 검사하지 못한 파일·불완전 분석·간접 대상 탐색 잘림이 있다면, 기본 `SAFE`를 `CAUTION`으로 바꾸는 분기가 있습니다. 점수와 심각도를 정직하게 유지하면서 추천에서 검사 공백을 반영하는 설계입니다. [불완전·축소 분석의 추천 처리](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/report.py#L2209-L2233)를 확인했습니다.

![발견 근거와 점수, 검사 완전성 및 실행 상태를 구분하고 추천과 종료 코드를 함께 읽는 보고서 해석 도식]({{ '/img/reviews/2026/skillspector-review/report-decisions.svg' | relative_url }})

발견·검사 범위·실행 상태를 함께 읽어야 합니다. 리뷰어 작성, 분석 커밋 기준. 출처: [추천 조정](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/nodes/report.py#L2188-L2233), [CLI 종료 분기](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/cli.py#L1091-L1124).
{: .caption}

CLI는 보고서를 쓴 뒤 작업 실패면 종료 코드 2, 활성화한 엄격 조건에 걸리거나 점수가 50을 넘으면 1을 반환합니다. 그렇지 않으면 기본적으로 0입니다. **기본 종료 코드 0에는 SAFE와 CAUTION이 함께 들어갈 수 있습니다.** `--fail-on-incomplete`, `--fail-on-findings`, `--min-coverage`는 각각 검사 미완료, 활성 발견 존재, 검사 범위 하한을 통과 조건에 추가합니다. [CLI 구현](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/src/skillspector/cli.py#L1091-L1124), [종료 코드 계약](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/README.md#L1015-L1025)에 따른 구분입니다.

예를 들어 LLM 분석을 요청했지만 끝내지 못한 결과에서 위험 점수만 낮게 나왔더라도, `recommendation`, `analysis_completeness`, `execution_successful`을 함께 읽어야 합니다. 이는 가상의 스캔 결과를 만들어 낸 예시가 아니라, 위 분기들이 서로 다른 판단을 표현한다는 설명입니다.

## 설치와 사용: 문서 명령과 분석 커밋을 구분합니다

이 커밋의 README는 Python 3.13을 명시한 아래 설치 명령을 안내합니다. 이 글에서 실행한 명령은 아닙니다.

```bash
uv tool install --python 3.13 git+https://github.com/NVIDIA/skillspector.git
```

출처: [README의 CLI 설치](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/README.md#L65-L70). 이 명령은 실행 시점의 저장소를 사용하므로, 본문의 고정 커밋과 동일한 코드를 설치한다고 가정하면 안 됩니다. 매니페스트의 Python 허용 범위와 실제 의존성의 사전 빌드 파일 지원도 별개라서, README는 설치 안내에서 Python 3.12·3.13을 구분해 설명합니다.

의존성 내용 검사 안내에는 다음 예가 있습니다.

```bash
skillspector scan ./my-skill --inspect-dependencies --no-llm --fail-on-incomplete
```

출처: [README의 선택적 내용 검사 예](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/README.md#L1310-L1325). 입력은 로컬 스킬 디렉터리, LLM 분석은 비활성화하고, 지원하는 잠금 의존성 내용 검사를 요청하며, 불완전 검사도 실패 조건으로 삼는 구성입니다. 특정 의존성 전체를 지원하거나 완전한 오프라인 실행을 보장하는 명령으로 읽어서는 안 됩니다.

## 한계와 주의점: 탐지와 설치 승인은 다릅니다

이 글은 현재 커밋의 정적 구조를 확인했습니다. 실제 스킬을 넣어 탐지 성능·오탐·미탐·실행 시간·공급자 호환성을 측정하지 않았으므로, README의 패턴 수나 연구 통계를 이번 리뷰의 검증 결과처럼 제시하지 않습니다.

구현은 한계에 부딪힌 파일과 분석 단계를 기록하고, 낮은 점수라도 불완전 검사를 추천에 반영합니다. 그럼에도 결과를 어떻게 설치 차단으로 연결할지는 호출자의 정책에 달려 있습니다. 특히 기본 종료 코드 0만 보는 방식과 `SAFE`만 허용하는 방식, 발견 하나라도 있으면 차단하는 방식은 서로 다른 정책입니다. baseline으로 무엇을 억제했는지도 결과 해석의 일부입니다.

라이선스는 루트 `LICENSE`의 Apache License 2.0이며, `THIRD_PARTY_NOTICES.md`는 포함하거나 의존하는 제3자 구성 요소의 고지를 따로 제공합니다. 이 글의 도식은 원본 이미지를 복제하지 않고 확인한 호출 관계를 독립적으로 정리했습니다. [루트 라이선스](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/LICENSE), [제3자 고지](https://github.com/NVIDIA/SkillSpector/blob/aadffa3c4284877924df1b63e559ec3e8318281c/THIRD_PARTY_NOTICES.md)를 기준으로 구분했습니다.

## 정리: 경고뿐 아니라 검사하지 못한 범위도 산출물입니다

SkillSpector의 핵심 흐름은 스킬 묶음을 검사할 자료로 정리하고, 여러 분석기가 찾은 근거를 위치와 함께 보전하며, 검토·억제·점수·추천을 별개 단계로 처리하는 데 있습니다. LLM은 의미와 설명을 보탤 수 있지만, 이 커밋의 메타 검토는 정적 발견을 의견만으로 지우지 않습니다.

코드에서 특히 눈에 들어온 부분은 “아무것도 발견하지 않았다”와 “필요한 검사를 끝내지 못했다”를 구별하려는 설계입니다. 점수, 검사 완전성, 실행 상태, 추천과 종료 코드를 함께 읽을 때 이 도구가 실제로 무엇을 확인했는지 이해할 수 있습니다.

### 이 글에서 다루지 못한 부분

모든 탐지 규칙의 정밀도·재현율, 언어별 AST·taint 분석 전체, 중첩 파일·암호화·서명 자료 해석의 모든 분기, 간접 대상 탐색 전체, 의존성 격리 작업자 내부, MCP 서버·Pi·OpenCode 확장의 실제 세션, 모든 LLM 공급자와 출력 형식의 실행 호환성은 분석하지 않았습니다. 위 설명은 CLI와 단일 스킬 그래프, 입력 경계·문맥 상태, 대표 정적·의미 분석기, SC4 외부 조회, 메타 검토, 억제·점수·완전성·종료 코드의 핵심 경로에 한정합니다.
