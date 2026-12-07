---
type: "Repo Review"
title: "[Repo Review] Strix — 보안 에이전트의 실행 경계와 보고서가 만들어지는 과정"
description: "Strix의 CLI 입력이 SDK 에이전트와 Docker 실행 환경을 거쳐 근거가 담긴 보고서로 저장되는 흐름과 각 검증의 경계를 추적합니다."
date: "2026-12-07"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Tools"
  - "Python"
resource: "https://github.com/usestrix/strix/tree/8215c77901eb6db6aa31aa719483460b0b9cf8a4"
generated:
  by: "process:blog-review"
  at: "2026-12-07T06:07:09+09:00"
sources:
  - id: "usestrix/strix@8215c77901eb6db6aa31aa719483460b0b9cf8a4"
    resource: "https://github.com/usestrix/strix/tree/8215c77901eb6db6aa31aa719483460b0b9cf8a4"
    title: "Strix"
status: "stable"
year: "2026"
analyzed_at: "2026-12-07T06:07:09+09:00"
source_id: "usestrix/strix"
source_revision: "8215c77901eb6db6aa31aa719483460b0b9cf8a4"
source_type: "repo"
source_url: "https://github.com/usestrix/strix/tree/8215c77901eb6db6aa31aa719483460b0b9cf8a4"
visual_sources:
  - path: "/img/reviews/2026/strix-review/architecture.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L504-L512"
    caption: "Strix의 결정·실행·기록 경로. 리뷰어 작성, 분석 커밋 기준."
---

## 보안 에이전트의 결론은 어디에서 만들어질까요?

“취약점이 있습니다”라는 문장만으로는 보안 점검 결과를 받아들이기 어렵습니다. 무엇을 확인했는지, 어떤 요청과 코드가 근거인지, 재현에 필요한 조건이 무엇인지가 함께 있어야 합니다. AI가 여러 도구를 직접 쓰는 경우에는 질문이 하나 더 생깁니다. 그 도구는 어디에서, 어떤 권한으로 실행될까요?

Strix는 이 두 질문을 함께 살펴보기 좋은 저장소입니다. 프로젝트는 AI 에이전트가 애플리케이션을 점검하고 재현 절차와 보고서를 작성하는 침투 테스트 도구로 자신을 소개합니다. 이 글에서는 실제 점검을 실행하지 않고, **명령줄 입력이 에이전트와 실행 환경을 거쳐 보고서 파일이 되는 과정**을 코드로 추적합니다. 분석 기준은 커밋 `8215c77901eb6db6aa31aa719483460b0b9cf8a4`입니다. (출처: [프로젝트 소개](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/README.md#L25-L76), [분석 버전](https://github.com/usestrix/strix/tree/8215c77901eb6db6aa31aa719483460b0b9cf8a4))

여기서 침투 테스트는 허가받은 시스템의 보안 약점을 실제 동작과 연결해 살펴보는 점검을 뜻합니다. Strix의 탐지율, 재현 성공률, 운영 안정성은 이번 정적 분석으로 확인하지 않았습니다.

## Strix는 무엇인가요?

Strix는 LLM이 작업을 나누고 도구를 선택하며, Docker 실행 환경과 구조화된 보고서 도구를 연결하는 Python 애플리케이션입니다. LLM은 다음 행동을 결정하는 언어 모델이고, 에이전트는 그 결정을 도구 호출과 후속 관찰로 이어가는 실행 단위입니다.

README에는 오픈소스 로컬 실행, Cloud, Enterprise가 나뉘어 있습니다. Cloud의 검증된 발견이나 원클릭 수정 기능을 오픈소스 코드 전체에서 확인한 기능처럼 읽으면 범위가 섞입니다. 여기서는 로컬 CLI와 공개 구현의 흐름만 다룹니다. 패키지 이름은 `strix-agent`, 선언 버전은 `1.8.0`이며 Python 3.12 이상을 요구합니다. (출처: [실행 형태 구분](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/README.md#L112-L116), [패키지 선언과 의존성](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/pyproject.toml#L1-L72))

공개 구현에서 눈에 띄는 요소는 다음과 같습니다.

- 루트 에이전트와 하위 에이전트를 만들고, 작업 상태와 메시지를 관리합니다.
- 파일·셸 도구와 보고서·기록·프록시 조회 도구를 에이전트에 제공합니다.
- 실행 환경의 세션과 에이전트 상태를 관리해 재개 경로를 마련합니다.
- 발견 내용을 필드 단위로 검사하고 Markdown·JSON·CSV 등의 산출물로 저장합니다.

이 기능들은 하나의 거대한 프롬프트 안에 묶여 있지 않습니다. 각각의 책임이 별도 모듈에 놓여 있습니다. (출처: [에이전트 생성](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/agents/factory.py#L796-L920), [실행 조립](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L237-L283), [보고서 저장](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/report/writer.py#L148-L202))

## 구조를 먼저 보면: 결정, 실행, 기록

![CLI 입력이 runner와 에이전트로 전달되고 실행 환경과 보고서 도구로 갈라지는 Strix의 흐름]({{ '/img/reviews/2026/strix-review/architecture.svg' | relative_url }})

Strix의 결정·실행·기록 경로입니다. 리뷰어 작성, 분석 커밋 기준. 근거: [runner](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L504-L512), [에이전트와 도구](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/agents/factory.py#L865-L920), [보고서 출력](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/report/writer.py#L148-L202).
{: .caption}

도식의 실행 환경과 보고서 도구는 단순히 한 번씩 통과하는 단계가 아닙니다. 에이전트는 도구의 결과를 다시 읽고 다음 행동을 고릅니다. 그 과정에서 발견 내용을 보고서 도구로 제출할 수 있습니다.

| 위치 | 맡은 일 | 다음 단계에 넘기는 것 |
| --- | --- | --- |
| `strix/interface/` | 명령줄·화면 입력을 실행 설정으로 구성 | 대상, 지시, 모드, 로컬 소스, 예산 |
| `strix/core/runner.py` | 모델·세션·도구·에이전트 조립 | 실행 문맥과 루트 에이전트 |
| `strix/agents/factory.py` | 역할에 맞는 도구와 SDK 에이전트 생성 | `SandboxAgent` |
| `strix/core/execution.py` | 실행 주기와 종료·대기·복구 처리 | 도구 결과, 에이전트 상태 |
| `strix/runtime/` | Docker 등의 실행 환경과 세션 관리 | 파일·셸 작업의 실행 기반 |
| `strix/tools/reporting/`, `strix/report/` | 발견 내용 검사와 결과 저장 | 보고서와 실행 기록 |

이 분리는 읽는 순서로도 유용합니다. 먼저 CLI가 무엇을 입력으로 취급하는지 보고, runner가 어떤 의존성을 연결하는지 확인한 뒤, 도구가 실제로 무엇을 반환하는지 내려가면 됩니다. (출처: [CLI의 실행 호출](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/interface/cli.py#L250-L268), [런타임 백엔드](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/runtime/backends.py#L20-L76))

## 입력에서 에이전트까지

### 1. 대상 문자열을 실행 설정으로 바꿉니다

패키지의 `strix` 명령은 `strix.interface.main:main`으로 연결됩니다. 일반 점검 경로에서는 Docker 설치·이미지·환경을 확인하고, 실행 준비 후 CLI 또는 터미널 UI로 넘어갑니다. `view` 같은 별도 명령은 이 흐름보다 앞에서 분기합니다. (출처: [진입점](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/pyproject.toml#L57-L58), [명령 분기와 준비](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/interface/main.py#L430-L520))

CLI가 만드는 `scan_config`에는 대상 목록 외에도 사용자 지시, 점검 모드, 변경 범위, 로컬 소스와 작업 파일 정보가 들어갑니다. 이어 `ReportState`를 준비하고 이전 실행 결과를 불러옵니다. 그러므로 입력은 URL 하나라기보다 **무엇을 점검하고 어떤 문맥으로 실행할지 설명하는 설정 묶음**입니다. (출처: [설정과 보고서 상태 초기화](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/interface/cli.py#L87-L108))

로컬 소스도 경로만 넘기지 않습니다. `collect_local_sources`는 원본 경로와 컨테이너 안 작업 경로, 메타데이터 보호 여부, 읽기 전용 여부를 전달합니다. 읽기 전용은 값으로 결정되므로 “컨테이너에서 보니 로컬 파일은 항상 변경 불가”라고 일반화할 수 없습니다. (출처: [로컬 소스 수집](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/interface/utils.py#L1318-L1344), [마운트 구성](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/runtime/session_manager.py#L81-L105))

### 2. runner가 모델과 실행 환경을 함께 연결합니다

`run_strix_scan`은 세션을 만들거나 재사용하고, 모델 설정과 실행 후크, 에이전트 조정 객체를 구성합니다. 조정 객체인 coordinator는 여러 에이전트의 관계와 상태를 관리합니다. (출처: [세션 준비](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L454-L469), [루트 에이전트 생성](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L612-L641))

이 버전의 핵심 실행 단위는 OpenAI Agents SDK의 `SandboxAgent`입니다. runner는 `RunConfig`에 모델 공급자와 sandbox 세션을 함께 넣습니다. 모델이 답변만 생성하는 경로와 도구를 사용할 실행 환경이 이 지점에서 연결됩니다. 존재하지 않는 도구 이름을 모델이 호출하면 오류를 모델에게 돌려주도록 설정되어 있습니다. 이 설정은 모델이 잘못 선택한 행동을 다음 실행 주기에서 수정할 여지를 줍니다. (출처: [실행 설정](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L504-L512))

### 3. 도구 목록은 역할과 실행 조건에 따라 달라집니다

도구는 모델이 호출할 수 있는 함수입니다. 기본 목록에는 할 일·노트·점검 범위 기록, 보고서 생성과 조회, 프록시 요청 조회, 에이전트 간 메시지 등이 들어갑니다. 파일과 셸은 SDK의 `Filesystem`·`Shell` 기능으로 추가됩니다. (출처: [기본 도구 목록](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/agents/factory.py#L706-L755), [SDK 기능 연결](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/agents/factory.py#L898-L920))

다음 코드는 실제 구현에서 루트와 하위 에이전트의 종료 도구가 갈라지는 부분만 발췌한 것입니다. `base_tools`는 공통 도구, `agent_tools`는 추가 도구입니다. 루트에는 전체 점검을 마치는 `finish_tool`, 하위 에이전트에는 자기 작업을 마치는 `agent_finish`가 들어갑니다.

```python
if is_root:
    tools: list[Tool] = [*base_tools, *agent_tools, finish_tool]
else:
    tools = [*base_tools, *agent_tools, agent_finish]
```

출처: [factory.py 874–877행](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/agents/factory.py#L874-L877). Apache-2.0 코드의 짧은 발췌이며, 전후 도구 구성은 생략했습니다.

실제로는 프록시나 범위 기록 도구를 끄는 옵션, 호출자가 도구를 선택하는 콜백, 이름 중복 확인과 인자·결과 래퍼도 적용됩니다. 따라서 README의 기능 목록만으로 모든 실행이 같은 도구를 가진다고 판단하면 안 됩니다. (출처: [도구 선택과 래핑](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/agents/factory.py#L861-L885))

외부 도구를 연결하는 MCP 경로도 있습니다. MCP는 외부 서버가 제공하는 도구를 찾아 호출하는 연결 방식입니다. runner는 레지스트리를 준비하고, 에이전트는 `list_mcps`, `describe_mcp`, `call_mcp` 등의 공통 도구를 통해 접근합니다. 특정 MCP 서버에 연결하지 못했다고 전체 점검을 항상 중단시키는 구조는 아닙니다. **선택된 연결 상태에 따라 사용할 수 있는 기능이 달라질 수 있습니다.** (출처: [MCP 초기화](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L535-L590), [MCP 진입 도구](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/agents/factory.py#L741-L745))

### 4. 문장이 끝났다고 실행이 끝나지는 않습니다

에이전트가 “완료했습니다”라고 적는 것과 프로그램이 완료 상태에 도달하는 것은 다릅니다. `_run_until_lifecycle`는 명시적인 종료·대기 동작까지 실행을 이어갑니다. 모델이 일반 문장만 반환하고 상태가 계속 실행 중이면, 필요한 lifecycle 도구를 사용하도록 다시 유도합니다. 이 복구에도 한도가 있어 무한히 같은 방식으로 이어가는 것은 아닙니다. (출처: [실행 주기와 복구](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/execution.py#L580-L697))

이 설계가 해결하려는 문제는 상태 불일치입니다. 사용자에게는 끝났다고 말했는데 하위 작업이 남아 있거나 보고서 필드가 비어 있다면 자동화가 다음 단계로 넘어가기 어렵습니다. 루트의 `finish_scan`은 루트 여부와 요약·방법·분석·권고의 필수 내용을 검사하고 최종 필드를 저장합니다. 범위 기록이 없으면 “문제가 없었다”는 범위까지 보여 줄 수 없다는 경고도 반환합니다. (출처: [종료 검증](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/tools/finish/tool.py#L18-L83), [범위 기록 경고](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/tools/finish/tool.py#L86-L114))

종료 정리에서는 하위 작업 취소, 세션 닫기, MCP 연결 닫기, 상태 스냅샷과 설정에 따른 sandbox 정리를 수행합니다. `finally`에 정리 경로가 있다는 점은 코드로 확인할 수 있지만, 모든 장애에서 자원이 완전히 회수되는지는 실행 검증이 필요합니다. (출처: [정리 경로](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L828-L848))

## 실행 경계: sandbox와 승인 설정은 무엇을 보장할까요?

### Docker는 작업 환경을 제공하지만 네트워크 차단과 같지 않습니다

런타임 백엔드는 Docker 클라이언트로 세션을 시작합니다. 로컬 소스는 백엔드의 지원 여부에 따라 bind mount 또는 파일 manifest로 전달됩니다. bind mount는 호스트 경로를 컨테이너 경로에 연결하는 방식입니다. (출처: [Docker 백엔드](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/runtime/backends.py#L20-L55), [소스 전달 방식](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/runtime/session_manager.py#L81-L105))

이 구현은 Docker 생성 옵션에 `NET_ADMIN`, `NET_RAW` 권한과 호스트 접근용 gateway를 추가합니다. 프록시 초기화 실패 시에는 통신을 유지하는 대체 경로도 있습니다. 따라서 sandbox라는 이름을 근거로 외부 연결이 차단되거나 사용자 지정 대상 밖 접근이 운영체제 수준에서 모두 차단된다고 설명할 수 없습니다. 여기서 확인한 것은 **도구 실행 환경을 분리하고 연결하는 코드**입니다. 실제 네트워크·권한 범위는 배포 설정과 실행 조건까지 대조해야 합니다. (출처: [Docker 권한 구성](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/runtime/docker_client.py#L251-L260), [프록시 대체 경로](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/runtime/session_manager.py#L283-L302))

### 행동 승인은 선택 기능이며 기본값은 꺼져 있습니다

`ActionApprovalSettings.enabled`의 기본값은 `False`입니다. 기본 모드는 `ask`, 대기 제한은 300초, 시간 초과 정책은 `block`이지만, 이 값들은 승인 기능이 활성화된 조건에서 의미가 있습니다. (출처: [설정 기본값](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/config/settings.py#L168-L183))

승인 guard는 기능이 꺼져 있거나 점검 대상 도구 목록에 없는 호출이면 즉시 통과시킵니다. 대상 호출에는 작업과 허가된 대상, 실행 정보를 모아 모델 기반 판단을 요청합니다. 위험하다고 판단한 경우 `auto`는 차단하고, `ask`는 승인 결정을 기다립니다. `auto`라는 이름을 “위험한 행동도 자동 승인한다”로 읽으면 의미가 반대가 됩니다. (출처: [검사 진입 조건](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/action_approvals.py#L330-L349), [판단과 분기](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/action_approvals.py#L352-L459))

정리하면 실행 범위 지시, 선택적 승인 guard, Docker 환경은 서로 다른 층입니다. 범위 지시는 모델에게 주는 작업 문맥이고, guard는 지정 호출에 대한 추가 판단이며, Docker는 실행 기반입니다. **세 요소가 있다는 사실만으로 전체 도구의 안전성과 대상 범위 준수가 입증되지는 않습니다.**

## 발견 내용을 보고서로 바꾸는 과정

### 1. 발견의 근거를 필드로 제출합니다

`create_vulnerability_report` 계열은 제목과 심각도만 받지 않습니다. 생성 경로는 설명·영향·대상·기술 분석·재현 설명·재현 코드·수정 방향뿐 아니라 `evidence`와 `assumptions`, 반대 근거, 신뢰도와 판단 이유 등을 검사합니다. PoC는 문제를 재현하는 개념 증명 절차를 뜻합니다. (출처: [생성 시 검사와 필드 구성](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/tools/reporting/tool.py#L804-L935))

이 필드 구분은 보고서를 읽는 데 도움이 됩니다. “이런 응답을 관찰했다”는 증거와 “이 권한이 있어야 한다”는 가정을 별도로 살펴볼 수 있기 때문입니다. 다만 **필수 필드가 채워졌다는 사실은 재현 코드가 독립적으로 실행되어 성공했다는 뜻은 아닙니다.** 해당 생성 함수는 내용을 검사하고 저장하는 경로이며, 그 자체를 재현 성공의 증명으로 볼 수 없습니다.

### 2. 참조한 요청과 중복 발견을 확인합니다

HTTP 요청 근거는 프록시 교환 ID로 연결할 수 있습니다. 검증 함수는 ID가 현재 Caido 프로젝트에 존재하는지 조회합니다. 존재하지 않는 ID는 거부하지만, 프록시를 조회할 수 없는 경우에는 ID를 보존하고 검증하지 못했다는 경고를 반환합니다. 요청이 존재하는지와 그 요청이 실제 취약점을 입증하는지는 별도로 판단해야 합니다. (출처: [HTTP 근거 ID 확인](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/tools/reporting/tool.py#L231-L267), [생성 도구의 검증 호출](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/tools/reporting/tool.py#L1433-L1449))

여러 에이전트가 같은 문제를 보고할 수 있어 중복 확인도 수행합니다. 확인을 기다리는 동안 다른 에이전트가 추가한 보고서를 다시 읽는 반복이 있습니다. 중복으로 판단되면 기존 ID를 돌려주고 새 항목을 저장하지 않습니다. 이는 여러 작업자의 결과를 하나의 목록으로 합칠 때 생기는 경쟁 상황을 다루는 코드입니다. (출처: [중복 확인 반복](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/tools/reporting/tool.py#L780-L801), [중복 분기와 저장](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/tools/reporting/tool.py#L935-L985))

### 3. 구조화된 상태를 여러 파일로 저장합니다

아래는 앞에서 확인한 보고서 생성 경로를 설명용으로 줄인 **의사코드**입니다. 실제 코드의 함수명이나 예외 처리 전체를 옮긴 것은 아닙니다.

```text
입력: 에이전트가 제출한 발견 내용과 근거
필수 필드·분석 항목·참조 값을 검사
검사 실패 → 오류를 도구 결과로 반환
이미 제출된 보고서들과 중복 확인
중복 발견 → 기존 보고서 ID 반환
새 발견 → ReportState에 추가하고 저장
출력: 저장 결과와 보고서 식별자
```

근거: [생성 함수](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/tools/reporting/tool.py#L804-L985). 전역 보고서 상태가 없을 때는 저장하지 못했다는 경고와 함께 성공 응답을 반환하는 별도 경로도 있으므로, 호출의 `success` 값만으로 파일 생성을 확인해서는 안 됩니다.

writer는 개별 `vulnerabilities/<id>.md`, 전체 `vulnerabilities.json`, 목록용 `vulnerabilities.csv`를 만듭니다. 임시 파일에 쓴 뒤 이름을 바꾸는 원자적 저장도 사용합니다. 사람이 읽는 글과 후속 처리를 위한 구조화 데이터가 같은 보고서 상태에서 나오는 구조입니다. (출처: [파일 출력과 원자적 저장](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/report/writer.py#L148-L222))

상태 저장 경로는 SARIF 출력도 별도로 시도합니다. SARIF는 정적 분석 등의 보안 결과를 다른 시스템과 교환할 때 쓰는 형식입니다. SARIF 생성 실패는 다른 보고서 파일 저장을 깨뜨리지 않도록 별도 처리됩니다. 여러 산출물이 있으므로 “실행이 끝났다”와 “필요한 산출물이 모두 만들어졌다”를 나눠 확인할 필요가 있습니다. (출처: [전체 산출물 저장](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/report/state.py#L859-L896))

## 설치와 사용: README가 보여 주는 시작점

고정 README는 설치 스크립트, 모델 이름과 API 키 설정, Docker 기반 첫 실행을 안내합니다. 핵심 CLI 예시는 다음과 같습니다. 아래 명령은 README의 인용이며 이번 분석에서는 실행하지 않았습니다. (출처: [설치와 첫 실행](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/README.md#L80-L96))

```bash
strix --target ./app-directory
```

README에 따르면 첫 실행에서 sandbox Docker 이미지를 가져오고 결과를 `strix_runs/<run-name>`에 저장합니다. 실제 시작 전에 모델 공급자 설정과 Docker가 필요하며, 로컬 실행이라는 표현은 모델 요청까지 모두 로컬이라는 뜻이 아닙니다. runner는 구성한 모델 공급자를 사용합니다. (출처: [모델과 sandbox 연결](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/strix/core/runner.py#L504-L512))

이 글에서 설치 스크립트를 실행하거나 키를 입력하거나 대상 시스템을 점검하지는 않았습니다. 따라서 위 예시는 코드 흐름을 이해하기 위한 진입점이지 실행 성공 기록이 아닙니다.

## 한계와 라이선스

Strix에서 배울 만한 부분은 에이전트의 판단, 도구 실행, 보고서 근거가 코드의 어느 지점에서 연결되는지입니다. 반대로 각 연결이 있다는 사실만으로 결론의 정확도까지 얻어지는 것은 아닙니다.

| 확인한 구현 | 이 분석으로 확인하지 못한 것 |
| --- | --- |
| 도구 선택과 명시적 종료 상태 | 실제 대상에서의 탐지·재현 성공률 |
| Docker 세션과 선택적 행동 승인 | 모든 도구의 대상 범위 준수와 운영 환경별 격리 수준 |
| 근거·가정·신뢰도 등의 필드 검사 | 제출된 근거의 진실성과 취약점 판단의 정확도 |
| 보고서·참조 ID·범위 기록 | 누락 없는 점검 범위와 모든 산출물의 실행 시 생성 성공 |

저장소의 라이선스는 Apache License 2.0입니다. 코드의 사용·재배포 조건은 고정 버전의 LICENSE를 기준으로 확인할 수 있습니다. 이번 글의 짧은 코드 인용은 원본 파일과 커밋을 함께 표시했으며, 도식은 해당 구현을 바탕으로 리뷰어가 새로 작성했습니다. (출처: [라이선스](https://github.com/usestrix/strix/blob/8215c77901eb6db6aa31aa719483460b0b9cf8a4/LICENSE#L1-L24))

## 코드를 읽고 남는 핵심

Strix는 모델에게 도구를 쥐여 주는 데서 한 단계 더 나아가, 작업의 생명주기와 보고서 상태를 프로그램으로 관리합니다. 루트와 하위 에이전트의 종료 도구를 나누고, 발견 내용을 필드로 검사하며, 같은 상태에서 여러 결과 파일을 만듭니다.

이를 읽을 때 가장 유용한 구분은 **판단을 요청하는 곳, 행동이 실행되는 곳, 근거가 기록되는 곳**입니다. 선택적 승인 판단을 실행 격리로 확대 해석하거나, 보고서 필드 검사를 독립적인 재현 검증으로 읽지 않으면 이 저장소가 실제로 제공하는 구조와 남아 있는 검증 과제를 함께 볼 수 있습니다.

### 이 글에서 다루지 못한 부분

취약점 종류별 스킬의 세부 전략, 브라우저 도구의 전체 동작, 외부 MCP 서버 구현, 모델 공급자별 호환성, Cloud·Enterprise 서비스, PDF·뷰어 렌더링과 모든 보고서 갱신 경로는 상세 분석 범위에서 제외했습니다. SDK 내부 구현과 Docker·Caido가 실제 환경에서 보이는 동작도 실행 검증하지 않았습니다.
