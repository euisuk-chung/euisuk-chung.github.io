---
type: "Repo Review"
title: "[Repo Review] Codex Security: CLI 요청이 보안 보고서가 되는 경로"
description: "Codex Security의 CLI와 TypeScript SDK에서 범위 정규화, Codex 실행, 결과 계약 검증을 거쳐 보안 보고서와 로컬 이력을 남기는 흐름을 추적합니다."
date: "2026-12-02"
tags:
  - "Repo Review"
  - "OpenAI"
  - "AI Agent"
  - "Tools"
resource: "https://github.com/openai/codex-security/tree/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a"
generated:
  by: "process:blog-review"
  at: "2026-12-02T06:03:45+09:00"
sources:
  - id: "openai/codex-security"
    resource: "https://github.com/openai/codex-security/tree/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a"
    title: "Codex Security"
    author: "OpenAI"
    last_modified: "2026-12-01T10:02:00-05:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-02T06:03:45+09:00"
source_id: "openai/codex-security"
source_revision: "dcd2cc7eeb0069cde0c33a7ccef9903652ab149a"
source_type: "repo"
source_url: "https://github.com/openai/codex-security/tree/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a"
visual_sources:
  - path: "/img/reviews/2026/codex-security-review/architecture.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3774-L3794"
    caption: "리뷰어 작성, 분석 커밋 기준. CLI·SDK, Codex 실행, 모델 제공자, 로컬 결과의 경계."
  - path: "/img/reviews/2026/codex-security-review/completion.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/finalize_scan_contract.py#L3264-L3292"
    caption: "리뷰어 작성, 분석 커밋 기준. 턴 완료부터 봉인 계약 판독까지의 주요 검사."
---

## 들어가며: 취약점 목록보다 실행의 경계를 읽습니다

보안 분석 도구를 읽을 때는 무엇을 찾아 준다는 소개만큼, 어떤 코드를 대상으로 삼고 언제 분석이 끝났다고 판단하는지가 중요합니다. Codex Security의 README는 취약점 탐색·조사·수정, 경로 및 Git 변경분 스캔, 결과 저장과 외부 연동을 소개합니다. 이 리뷰에서는 그중 **로컬 CLI에서 시작한 요청이 SDK, Codex 실행, 저장 결과를 거쳐 보고서가 되는 경로**를 살펴봅니다. (출처: [README 기능 소개](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L12-L22))

분석 대상은 `openai/codex-security`의 전체 커밋 `dcd2cc7eeb0069cde0c33a7ccef9903652ab149a`입니다. 해당 소스에서 패키지 버전은 `0.11.0`입니다. 아래 설명은 소스와 문서를 읽은 정적 분석이며, 설치·로그인·스캔·테스트는 수행하지 않았습니다. 서비스 이용 가능 여부와 취약점 탐지 정확도도 평가하지 않았습니다. (출처: [패키지 버전과 런타임 조건](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/package.json#L1-L17))

## 무엇인가: 보안 검토를 조율하는 CLI와 SDK

Codex Security는 저장소를 검토할 범위를 정하고, Codex 기반 분석을 실행하며, 발견 사항과 검토 상태를 보존하는 도구입니다. 여기서 발견 사항(finding)은 의심 지점에 대한 제목·심각도·소스 위치 등 구조화된 기록을 뜻합니다. README가 안내하는 인터페이스는 Codex 안의 보안 워크플로, 터미널의 CLI, TypeScript SDK, GitHub Action입니다. (출처: [README 인터페이스](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L3-L10))

공개 코드에서 직접 확인할 수 있는 핵심은 모델 자체의 취약점 판별 알고리즘보다 **분석을 둘러싼 제어와 데이터 계약**입니다. SDK는 스캔을 등록하고, 입력 범위를 전달하고, 이벤트를 읽고, 결과가 완결된 형식인지 확인합니다. 기본 클라이언트 생성은 `@openai/codex-sdk`의 `Codex` 또는 별도 프로필 클라이언트를 선택합니다. 모델 내부나 운영 서버의 구현까지 이 저장소에 공개되어 있다고 해석해서는 안 됩니다. (출처: [기본 Codex 클라이언트 선택](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L808-L814))

## 아키텍처와 디렉터리 구조

`cs`와 `codex-security`는 동일한 실행 파일을 가리킵니다. 실행 파일은 빌드된 `dist/cli.js`의 `runCli()`를 불러옵니다. SDK의 공개 진입점 `index.ts`는 `CodexSecurity`를 `api.ts`에서 내보내므로, CLI와 라이브러리 사용은 아래의 같은 코어로 이어집니다. (출처: [exports와 bin](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/package.json#L25-L44) · [CLI 실행 파일](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/bin/codex-security.mjs#L2-L15) · [SDK export](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/index.ts#L1-L7))

![CLI와 TypeScript SDK가 공통 API를 거쳐 Codex 실행과 모델 제공자에 연결되고 로컬 결과 파일을 남기는 구조]({{ '/img/reviews/2026/codex-security-review/architecture.svg' | relative_url }})

CLI·SDK에서 로컬 결과까지의 개요입니다. 리뷰어 작성, 분석 커밋 기준. 근거: [CLI→SDK](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/cli.ts#L13204-L13208), [Codex 실행→이벤트](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3774-L3794), [결과 수집](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L6911-L6961).
{: .caption}

| 위치 | 실제로 확인한 책임 |
| --- | --- |
| `sdk/typescript/bin/` | CLI 이름 두 개를 하나의 진입점에 연결합니다. |
| `sdk/typescript/src/cli.ts` | 옵션·프로젝트 설정을 합치고 SDK 호출 및 터미널 출력을 조율합니다. |
| `sdk/typescript/src/api.ts`, `targets.ts` | 스캔 생명주기, 범위 정규화, Codex 실행과 결과 수집을 담당합니다. |
| `plugins/codex-security/skills/` | 분석 에이전트가 읽을 검토 절차와 결과 작성 규칙을 담습니다. |
| `plugins/codex-security/mcp-app/src/` | 도구 연결, 저장 결과 판독, Deep Scan 조정 코드를 담습니다. |
| `plugins/codex-security/scripts/` | Codex 프로세스 연결, Python 기반 SQLite 상태와 결과 파일 생성 등을 담당합니다. |

이 표는 아래에서 추적하는 진입점·모듈의 책임을 묶은 것입니다. 스킬 문서는 분석 모델에 전달하는 절차 자료이며, 그 내용이 실제 실행에서 언제나 지켜졌음을 뜻하지는 않습니다. (출처: [스캔 등록](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L2966-L2990) · [분석 절차 문서](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/skills/security-scan/SKILL.md#L6-L18) · [저장과 잠금](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/workbench_db.py#L192-L215))

## 작동 원리 1: 요청을 범위와 설정으로 바꿉니다

### CLI 입력과 프로젝트 설정

`scan` 명령은 프로젝트 설정을 선택한 뒤 CLI의 경로·diff 옵션을 `resolveCliScope()`로 해석하고, 나머지 설정을 `resolveScanSettings()`로 합칩니다. `--path`, `--diff`, `--working-tree`를 동시에 둘 이상 지정하면 오류를 냅니다. 이렇게 만든 설정이 `runScan()`으로 전달되고, 일반 실행은 최종적으로 `security.run(repository, options)`를 호출합니다. `--dry-run`일 때는 `preflight()`로 갈라집니다. 이 분기는 소스에서 확인했으며, 여기서 두 동작을 실행해 보지는 않았습니다. (출처: [설정과 runScan](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/cli.ts#L5780-L5862) · [CLI 범위 충돌 검사](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/cli.ts#L14420-L14486) · [최종 호출 분기](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/cli.ts#L13204-L13208))

### 경로 문자열에서 검토 대상까지

SDK는 `#prepareLocalInputs()`에서 저장소를 정규화하고, 범위·제외 경로·모드를 확인합니다. 기본 모드는 `standard`입니다. `normalizeTarget()`의 대표 분기는 다음과 같습니다. (출처: [로컬 입력 준비](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L5887-L5923) · [기본 모드](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/scan-settings.ts#L9-L12))

| 입력 | 정규화 결과와 확인 조건 |
| --- | --- |
| `repository` | 저장소 전체를 뜻하는 종류와 빈 경로 목록을 만듭니다. |
| `DiffTarget` | Git 기준·대상 ref를 실제 revision으로 해석하고, 커밋 간 차이와 작업 트리 차이를 구분합니다. |
| 경로 배열 | 빈 배열과 잘못된 값을 거부합니다. 실제 경로를 해석해 저장소 밖으로 나가는 항목을 거부하고, 저장소 상대 경로를 집합으로 모아 중복을 제거합니다. |

표의 근거는 [범위 정규화](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/targets.ts#L605-L707)입니다. 커밋 간 diff에는 추가 조건이 있습니다. 체크아웃의 `HEAD`가 요청한 head revision과 같아야 하며, 작업 트리가 깨끗해야 합니다. sparse checkout도 거부합니다. 따라서 임의의 두 ref 이름을 받았다는 사실만으로 다른 체크아웃의 내용을 해당 revision으로 간주하지 않습니다. (출처: [커밋 diff 체크아웃 검증](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/targets.ts#L718-L753))

제외 경로는 절대 경로나 `..` 등을 거부하는 별도 정규화를 거칩니다. 실행 프롬프트에는 제외 경로와 그 하위 경로를 검토 범위에서 빼라는 지침을 덧붙입니다. 다만 제외 파일을 보조 맥락으로 읽는 것은 허용한다는 문장도 들어 있습니다. **보고 대상에서 제외한다는 조건과 파일 접근을 완전히 막는 조건은 구분해야 합니다.** (출처: [제외 경로 검사](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/targets.ts#L135-L171) · [제외 범위와 보조 맥락 지침](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3540-L3545))

예를 들어 README에 있는 `--path src --path tests`와 `--exclude-path examples/`는 검토할 영역을 고르는 입력입니다. 이 옵션이 있다는 사실만으로 파일별 검토의 완전성까지 입증되는 것은 아닙니다. 결과의 제외 목록과 미완료 작업을 함께 읽어야 합니다. (출처: [README 범위 예제](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L68-L84) · [결과 해석 안내](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/docs/sdk.md#L151-L159))

## 작동 원리 2: 로컬 실행이 모델 제공자로 이어지는 지점

입력 준비 후 SDK는 workbench에 스캔과 실행 설정인 recipe를 등록합니다. 이미 등록된 스캔 ID와 출력 디렉터리를 모델에 전달하고, Standard 경로의 프롬프트에서는 새 스캔 등록이나 최종 봉인을 모델이 수행하지 않도록 지시합니다. 첫 위협 모델과 중간 상태를 체크포인트로 저장하고, SDK에 미봉인 결과를 돌려주도록 구성합니다. 이는 런타임 코드가 생성하는 지침이지, 모든 모델 응답의 품질을 보증하는 검증 결과는 아닙니다. (출처: [등록과 recipe](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L2966-L2990) · [Standard 프롬프트](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L6588-L6606))

일반 경로에서는 준비한 Codex 클라이언트로 thread를 시작하거나 재개하고 `thread.runStreamed(prompt, turnOptions)`의 이벤트를 소비합니다. 클라이언트 설정에는 실행 파일 경로, 인증에 사용할 환경, 제공자 설정 등이 들어갑니다. (출처: [실행 클라이언트 설정](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L5131-L5144) · [thread 구성](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3660-L3677) · [이벤트 실행](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3774-L3794))

프로필 클라이언트를 고르는 분기를 더 따라가면, `codex_profile.mjs`가 `exec --experimental-json --profile …` 인자를 만들고 Codex 자식 프로세스를 시작합니다. 프롬프트는 표준 입력으로 보내고, 표준 출력에서 JSON 이벤트를 읽습니다. 이 저장소에서 직접 관찰되는 경계는 여기까지입니다. 실제 모델 네트워크 요청은 선택된 Codex 런타임과 제공자에 위임됩니다. 모델 API의 모든 HTTP 동작이나 운영 서버 계약을 이 코드만으로 확정할 수는 없습니다. (출처: [프로필 클라이언트](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/provider-profile.ts#L183-L199) · [Codex exec 인자](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/codex_profile.mjs#L150-L170) · [프로세스와 입출력](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/codex_profile.mjs#L206-L231))

따라서 README의 “Cloud 연결 없이 로컬 스캔이 동작한다”는 설명에서 로컬은 결과 저장과 실행 진입점을 이해하는 데 도움이 됩니다. 모델 추론까지 네트워크 없이 이루어진다는 뜻으로 읽으면 안 됩니다. README는 OpenAI·Amazon Bedrock·OpenRouter·Fireworks AI를 지원 제공자로 안내하며, 실제 설정에도 외부 제공자의 URL과 인증 환경 변수 이름이 있습니다. (출처: [선택적 Cloud 연결](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L137-L145) · [제공자 안내](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L220-L228) · [외부 제공자 설정](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/config.ts#L26-L43))

다음은 **소스 대조 의사코드**입니다. 일반 Standard 실행의 큰 순서만 다시 썼으며, Deep Scan·복구·사용량 집계의 상세 분기는 생략했습니다. 원본 코드의 재사용 조건은 Apache-2.0입니다. (출처: [입력 준비](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L2281-L2412) · [등록](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L2966-L2990) · [실행](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3774-L3808) · [최종화와 완료](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3952-L4008) · [이벤트와 결과](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L6211-L6378))

```text
입력: 저장소, 범위, 제외 경로, 출력 위치, 실행 옵션
입력과 저장 경계를 정규화하고 검사합니다
workbench에 스캔을 등록하고 scanId를 받습니다
Codex thread에 범위와 scanId가 포함된 프롬프트를 전달합니다
이벤트를 읽으며 활동·진행·비용 정보를 관찰자에게 전달합니다
턴 완료와 thread ID를 확인합니다
workbench에서 저장 상태를 조정하고 결과 생성 준비를 수행합니다
필수 초안 파일과 complete 상태를 확인합니다
필수 파일과 봉인된 계약을 읽어 ScanResult를 만듭니다
workbench의 스캔 완료 처리를 마칩니다
출력: 구조화된 발견 사항, 보고서 경로, 사용량 등
```

### 진행률과 비용 제한은 무엇을 뜻하는가

`runScanEvents()`는 `turn.completed`, `turn.failed`, `thread.started`를 읽고 활동·진행·작업자 상태를 전달합니다. 진행 정보는 이벤트뿐 아니라 workbench의 저장 상태에서도 보완합니다. 이 구조는 터미널 화면과 SDK 콜백이 같은 실행의 관찰 결과를 받도록 만듭니다. (출처: [이벤트 관찰](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L6211-L6280) · [workbench 진행 추적](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3417-L3483))

비용 제한은 추정 사용 비용이 설정값을 넘으면 중단 신호를 발생시키는 방식입니다. 이미 진행 중인 요청의 비용까지 정확히 상한에서 멈춘다고 보장하는 구조로 읽어서는 안 됩니다. README도 진행 중 요청 때문에 제한을 초과할 수 있다고 설명합니다. Standard의 `--max-time` 역시 문서에서는 권고 성격의 조사 시간으로 설명합니다. (출처: [비용 초과 중단 신호](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3219-L3235) · [비용 제한 안내](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L198-L202) · [조사 시간 안내](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L86-L88))

## 작동 원리 3: 완료 이벤트에서 보고서로

모델 턴의 종료와 스캔 결과의 완결은 서로 다른 검사입니다. `runScanEvents()`는 턴이 끝나지 않았거나 thread ID가 없으면 오류를 냅니다. workbench가 관리하는 경로에서는 먼저 최종화 콜백으로 저장 상태를 조정합니다. 그 뒤 `scan-manifest.json`과 `findings.json`이 존재하는지 확인하고 결과 초안을 파싱합니다. `complete: false`인 미완성 체크포인트만 있으면 `IncompleteScanError`를 발생시킵니다. (출처: [턴과 초안 완결 검사](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L6281-L6356))

![Codex 이벤트 완료 확인 뒤 호스트 완료 준비, 초안 완결성, 봉인 계약 판독을 순서대로 확인하는 흐름]({{ '/img/reviews/2026/codex-security-review/completion.svg' | relative_url }})

스캔 결과를 반환하기 전의 주요 검사입니다. 리뷰어 작성, 분석 커밋 기준. 근거: [완료와 초안](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L6281-L6356), [결과 생성 준비](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/finalize_scan_contract.py#L3264-L3292), [봉인 artifact 검사](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/mcp-app/src/sealed-contract.ts#L560-L585).
{: .caption}

SDK의 최종화 콜백은 `prepare-scan-completion`을 부르고, 결과 수집 이후에는 `complete-scan`을 호출합니다. Python workbench는 스캔별 완료 잠금을 잡고 현재 상태와 소유권을 검사합니다. 미완성 초안은 거부하고 최종화에 필요한 구조를 준비합니다. 파일과 SQLite 상태의 완료 처리가 여러 단계로 나뉘어 있다는 점이 핵심입니다. 이를 프로세스 장애에서도 항상 완전한 원자성을 보장한다는 주장으로 확대하지는 않습니다. (출처: [준비와 완료 호출](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L3952-L4008) · [완료 잠금](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/workbench_db.py#L1129-L1147) · [소유권·초안·최종화 준비](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/workbench_db.py#L1273-L1379))

최종화 코드는 JSON 스키마를 검증하고 `findings.json` 등 봉인 대상 파일의 SHA-256을 artifact 기록으로 만듭니다. `report.md`는 manifest·findings·검토 상태를 바탕으로 생성되는 읽기용 표현입니다. 새 결과에서는 findings와 manifest를 쓰고 보고서도 저장합니다. **보고서 파일 전체가 모두 같은 방식으로 해시 봉인된다고 표현하면 부정확합니다.** 실제 봉인 목록은 `scan.artifacts`에 있으며, 보고서는 구조화된 결과에서 생성되는 투영입니다. (출처: [artifact 해시](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/finalize_scan_contract.py#L2681-L2695) · [보고서 투영과 봉인 목록](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/finalize_scan_contract.py#L3264-L3292) · [파일 쓰기](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/finalize_scan_contract.py#L3305-L3365))

읽는 쪽도 확인합니다. `loadContract()`는 봉인 계약 판독기로 연결되고, 판독기는 JSON 스키마와 artifact의 실제 해시를 검사합니다. `collectResult()`는 manifest·findings·report가 있는지 확인하고, manifest의 스캔 상태가 `completed`일 때 `ScanResult`를 만듭니다. 저장 파일이 계약에 맞는지 확인하는 장치이지, 각 발견 사항이 실제 취약점이라는 독립적인 증명은 아닙니다. (출처: [계약 판독 연결](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/contract.ts#L86-L121) · [계약 읽기와 스키마](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/mcp-app/src/sealed-contract.ts#L62-L135) · [artifact 해시 검사](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/mcp-app/src/sealed-contract.ts#L560-L585) · [ScanResult 생성](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L6911-L6961))

반환 객체에서 `reportPath`는 `report.md` 경로이고, `findings.findings`는 해당 스캔의 발견 사항입니다. `review.excludedPaths`는 추가 제외 경로를 담습니다. SARIF 경로는 없으면 `null`이 될 수 있습니다. 문서는 범위와 제외 목록, 보존된 초안의 `deferred`·`openQuestions`를 함께 확인하도록 안내합니다. 발견 사항이 0개라는 결과도 그 범위와 검토 조건 안에서 해석해야 합니다. (출처: [결과 필드](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/result.ts#L60-L118) · [경로와 심각도 조회](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/result.ts#L120-L148) · [결과 해석](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/docs/sdk.md#L139-L159))

## Deep Scan: 반복과 병합의 종료 조건

README는 Deep Scan을 Standard 스캔의 반복과 중복 제거로 설명합니다. 구현에서도 별도 조정자(coordinator)가 배치 결과를 합치고 반복 상태를 저장하는 루프를 확인할 수 있습니다. 배치 병합에서 새 항목 수가 0이면 연속 미발견 횟수를 늘리고, 새 항목이 있으면 0으로 되돌립니다. 마감 시간 도달, 연속 미발견 기준 충족, 최대 실행 횟수 도달이 반복 종료 조건이며, 연속 오류 상한은 별도로 처리합니다. (출처: [Deep 소개](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L12-L15) · [병합·종료·다음 배치](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/mcp-app/src/deep-scan/coordinator.ts#L749-L853))

다음 배치는 설정된 작업자 수와 남은 실행 횟수 중 작은 값으로 정하고, 앞선 발견 사항의 제목과 소스 위치를 넘깁니다. 같은 배치 작업들은 `Promise.allSettled()`로 정리합니다. SDK에는 부모 모델 턴 없이 같은 조정 엔진을 실행하는 직접 경로도 있습니다. 해당 제어 세션의 사용량 0은 주석상 **조정 세션이 모델을 호출하지 않는다는 뜻**이며, 하위 작업자의 추론 비용까지 0이라는 뜻은 아닙니다. (출처: [배치 병렬 실행](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/mcp-app/src/deep-scan/coordinator.ts#L985-L1014) · [직접 조정 엔진 경로](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/deep-scan.ts#L365-L441))

이 구조에서 “새 항목이 더 나오지 않아 종료했다”는 상태는 정해진 반복 조건의 결과입니다. 저장소의 모든 취약점을 찾았다는 보장은 아닙니다. 이 리뷰는 병합·종료·실행 연결까지 확인했으며, 중복 판정 모델의 정확도와 전체 실패 복구 조합은 평가하지 않았습니다.

## 저장 경계와 Cloud 게시 경계

### 로컬 상태와 분석 대상의 분리

상태 디렉터리는 `CODEX_SECURITY_STATE_DIR`로 지정할 수 있습니다. 없으면 `CODEX_HOME` 또는 기본 `~/.codex` 아래 `state/plugins/codex-security`를 사용합니다. Python workbench는 그 아래 `workbench.sqlite3`를 열고 외래 키와 WAL을 설정합니다. 이력과 상태를 관리하는 SQLite 데이터베이스와, manifest·findings·보고서를 담는 스캔 디렉터리가 역할을 나눕니다. (출처: [상태 디렉터리](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/runtime.ts#L265-L293) · [DB 경로](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/workbench_db.py#L192-L193) · [SQLite 연결](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/plugins/codex-security/scripts/workbench_db.py#L261-L313))

사용자가 출력 위치를 지정할 때는 분석 저장소 및 보호되는 Git 작업 트리와의 위치 관계를 검사합니다. 출력·상태 경로가 저장소 내부이거나 저장소를 포함하는 상위 경로가 되는 경우도 거부하는 코드가 있습니다. 기본 실행의 출력 경로는 새 디렉터리 또는 빈 디렉터리를 전제로 검사하며, 별도 보관·재개 옵션에는 예외 경로가 있습니다. (출처: [보호할 작업 트리와 출력 준비](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/api.ts#L5914-L5923) · [출력·상태 위치 경계](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/runtime.ts#L1926-L1951) · [출력 디렉터리 조건](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/runtime.ts#L2237-L2259))

이 경계는 결과와 상태가 분석 대상 소스에 섞이지 않도록 하는 설계입니다. 다만 문서가 알리듯 보고서와 로그에는 소스 코드·취약점 상세·자격 증명이 포함될 수 있습니다. 로컬에 저장했다는 이유만으로 공유 가능한 산출물이 되는 것은 아닙니다. (출처: [민감한 산출물 안내](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/docs/sdk.md#L155-L159))

### Cloud 전송은 별도 호출입니다

Cloud 게시 함수 `publishScanToCloud()`는 저장된 계약을 읽고 발견 사항이 없는 스캔은 거부합니다. 그 다음 payload 전송 함수에서 `dryRun`이면 데이터를 반환하고, 일반 실행이면 인증 정보를 읽어 Cloud 게시 URL로 `POST`합니다. 전송 본문에는 scan 메타데이터와 findings가 들어갑니다. 모델 추론 요청과 이 발견 사항 게시 요청은 목적과 코드 경로가 다릅니다. (출처: [저장 결과 선택](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/cloud-publish.ts#L63-L79) · [dryRun과 POST 본문](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/cloud-publish.ts#L158-L203))

전송 중 응답을 잃으면 서버가 이미 수락했는지 알 수 없으므로, 코드는 자동 재시도 없이 수락 여부를 확인하라는 오류를 냅니다. 이 한 가지 분기에서 외부 상태 변경의 불확실성을 명시적으로 보존하는 방식을 볼 수 있습니다. 여기서 설명한 것은 클라이언트 구현이며, 실제 계정의 Cloud 접근권이나 현재 서버 동작을 시험한 결과는 아닙니다. (출처: [수락 여부 불명과 재시도 중단](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/src/cloud-publish.ts#L204-L209))

또한 이 구분을 “나머지 모든 명령은 네트워크를 쓰지 않는다”는 뜻으로 넓히면 안 됩니다. findings 저장 문서는 로컬 중복 검색도 새 임베딩과 새 검토에는 제공자 접근이 필요하다고 설명합니다. 텔레메트리 문서도 모델 요청 귀속 정보, 네이티브 분석 설정, 로컬 사용량 기록을 별개의 경계로 설명합니다. (출처: [로컬 저장과 제공자 접근](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/docs/findings-service.md#L3-L7) · [임베딩과 새 검토](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/docs/findings-service.md#L30-L33) · [텔레메트리 경계 안내](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/docs/telemetry.md#L1-L44))

## 설치와 사용: 고정 커밋 문서의 안내

분석 커밋의 README는 **Node.js 22.13.0 이상인 22.x, 또는 24.x·26.x와 Python 3.10 이상**을 요구합니다. Python 3.10에는 `tomli`도 필요합니다. 패키지의 `engines.node`도 `^22.13.0 || ^24.0.0 || ^26.0.0`이므로 이를 단순한 “Node 22 이상”으로 줄이면 지원 조건이 달라집니다. (출처: [README 요구 조건](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L37-L40) · [engines.node](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/package.json#L14-L17))

아래는 같은 README의 설치·기본 사용 안내를 발췌한 것입니다. 이 리뷰에서는 실행하지 않았고, 설치 명령 자체가 분석 SHA의 패키지를 고정한다는 뜻도 아닙니다. (출처: [설치와 기본 스캔](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L42-L53))

```bash
npm install --global @openai/codex-security
cs login
cs scan .
```

TypeScript에서는 `CodexSecurity` 객체를 만들고 `run()`으로 결과를 받은 뒤 `close()`로 정리하는 예제를 제공합니다. SDK 문서는 1.0.0 이전에는 minor 릴리스에서도 공개 API가 바뀔 수 있다고 알립니다. 또한 일부 사이버보안 요청과 보호된 발견 사항에는 Trusted Access for Cyber가 필요하다는 안내가 있으므로, 소스가 공개되어 있다는 사실과 계정별 실행 권한은 구분해야 합니다. (출처: [SDK 예제](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L107-L128) · [API 변경 안내](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/sdk/typescript/docs/sdk.md#L22-L22) · [접근 프로그램 안내](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/README.md#L101-L105))

## 한계와 이 글에서 다루지 못한 부분

소스 라이선스는 Apache-2.0입니다. 이 글의 도식은 리뷰어가 코드 흐름을 재구성한 것이며, 원본 UI나 공식 아키텍처 그림을 복제한 것이 아닙니다. 짧은 명령 발췌와 의사코드의 근거는 각 절의 고정 커밋 링크에 연결했습니다. (출처: [Apache License 2.0](https://github.com/openai/codex-security/blob/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a/LICENSE#L1-L4))

이번 분석은 CLI·TypeScript SDK의 대표 스캔 경로, 범위 검사, Codex 프로세스 연결, 이벤트와 완료 처리, 로컬 저장 및 Cloud 게시 경계를 중심으로 했습니다. 취약점별 검증 도구, 패치 생성과 수정 검증, 의존성 exploitability 분석, 외부 스캐너별 가져오기, 임베딩 기반 중복 판정, 호스팅 실행 계약 전체, GitHub Action과 컨테이너 실행의 세부 구현은 검토 범위에서 제외했습니다. Deep Scan도 반복 조정 경로를 읽었으며 모든 복구 분기와 작업자 내부를 전수 분석하지 않았습니다.

실제 스캔을 수행하지 않았으므로 탐지율·오탐률·실행 시간·비용·모델 이용 가능성을 입증하는 수치는 없습니다. 문서에 있는 기능 소개와 코드에서 확인한 제어 흐름을 구분해 읽는 것이 이 리뷰의 전제입니다.

## 마치며

Codex Security의 대표 경로에서 읽을 수 있는 것은 요청 범위의 정규화, Codex 실행으로의 위임, 이벤트와 저장 초안의 결합, 호스트가 담당하는 결과 최종화입니다. 특히 턴 완료, 초안 완결성, 파일 계약, workbench 완료 상태를 나누어 다루는 점이 구조를 이해하는 열쇠입니다. 로컬 결과 저장과 모델 제공자 접근, Cloud 게시를 구별하면 CLI가 입력을 받아 어떤 결과를 남기는지 더 정확히 설명할 수 있습니다.
