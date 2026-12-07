---
type: "Repo Review"
title: "[Repo Review] BLA: 배포 파일을 바꾸는 과정과 ‘검증 성공’의 경계"
description: "BLA의 CLI·MCP 요청이 형식 판별과 JavaScript 변환을 거쳐 구조 검증·보고서로 이어지는 경로를 추적하고, 검증 성공과 실제 기능 보장의 경계를 설명합니다."
date: "2026-12-04"
tags:
  - "Repo Review"
  - "Tools"
  - "AI Agent"
  - "MCP"
  - "IT지식"
resource: "https://github.com/qybaihe/bla/tree/80d2987e2494c7de9138c708471daddb9f079385"
generated:
  by: "process:blog-review"
  at: "2026-12-04T06:04:47+09:00"
sources:
  - id: "qybaihe/bla"
    resource: "https://github.com/qybaihe/bla/tree/80d2987e2494c7de9138c708471daddb9f079385"
    title: "BLA: Blind LLM Agents"
    author: "BLA Contributors"
status: "stable"
year: "2026"
analyzed_at: "2026-12-04T06:04:47+09:00"
source_id: "qybaihe/bla"
source_revision: "80d2987e2494c7de9138c708471daddb9f079385"
source_type: "repo"
source_url: "https://github.com/qybaihe/bla/tree/80d2987e2494c7de9138c708471daddb9f079385"
visual_sources:
  - path: "/img/reviews/2026/bla-review/pipeline.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defender.ts#L177-L263"
    caption: "단일 파일 defend의 처리 순서. 리뷰어 작성, 분석 커밋 기준."
  - path: "/img/reviews/2026/bla-review/verification-boundary.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/verifier.ts#L826-L853"
    caption: "구조 검사와 실행 검증의 경계. 리뷰어 작성, 분석 커밋 기준."
---

## 들어가며: 파일을 건넨 뒤에도 지킬 수 있는 것은 무엇일까요?

브라우저에서 내려받는 JavaScript나 데스크톱 앱에는 사용자의 기기에서 실행해야 하는 코드가 들어갑니다. 제품의 중요한 로직이라도 배포하려면 그 기기로 보내야 하는 셈입니다. BLA는 이 상황에서 **자신이 소유하거나 수정·배포를 허가받은 소프트웨어의 분석 비용을 높이려는 도구**입니다. README도 비밀 키는 서버에 두고, 코드 서명과 권한 검증은 별도로 유지하라고 설명합니다. (출처: [README의 대상·보장 범위](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/README.md#L24-L30))

이 레포에서 궁금했던 것은 “AI 분석을 막는다”는 표현보다, 실제로 어느 파일을 어떻게 바꾸고 그 결과를 무엇으로 판정하느냐였습니다. 특히 `verify`라는 명령 이름만 보고 앱이 원래대로 실행된다고 받아들여도 되는지 확인하고 싶었습니다.

이번 리뷰는 `qybaihe/bla`의 커밋 `80d2987e2494c7de9138c708471daddb9f079385`를 고정해 읽었습니다. 대상의 의존성 설치, 빌드, 테스트, 보호 기능 실행이나 외부 분석 도구 호출은 하지 않았습니다. 아래의 동작 설명은 코드에서 추적한 경로이며, 성능이나 보호 효과의 재현 결과는 아닙니다.

## BLA는 무엇인가요?

BLA(Blind LLM Agents)는 배포 파일의 형식에 맞춰 코드와 부가 구조를 변환하고, 그 전후를 감사 보고서로 돌려주는 Node.js 도구입니다. CLI, MCP 서버, 라이브러리와 번들러 연결점을 제공합니다. MCP는 코딩 에이전트가 이름과 인자를 가진 도구를 호출하는 연결 규약입니다. 여기서는 에이전트도 터미널 사용자와 같은 방어 엔진을 호출할 수 있도록 합니다. (출처: [패키지 진입점](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/package.json#L48-L77))

README는 26개 파일 형식, 31개 MCP 도구를 소개합니다. [README 개요](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/README.md#L5-L9) 하지만 지원 목록의 길이만으로 모든 형식의 수정 방식이나 보장 수준이 같다고 볼 수는 없습니다. 이번에는 **단일 파일을 처리하는 `defend`의 공통 흐름과 JavaScript 분기**를 중심으로 읽었습니다. 프로젝트 전체의 빌드 산출물을 찾는 `harden`, 소스 수정 계획을 만드는 `weave-plan`, 형식별 세부 변환기는 서로 다른 층입니다. (출처: [명령별 역할](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/docs/cli-and-mcp.md#L5-L22))

## 아키텍처: 입구는 둘, 핵심 흐름은 공유합니다

![CLI와 MCP가 defendTarget을 공유하고 사전 점검, 형식별 변환, 구조 검증, 보고서로 이어지는 흐름]({{ '/img/reviews/2026/bla-review/pipeline.svg' | relative_url }})

단일 파일 `defend`의 처리 순서입니다. 리뷰어 작성, 분석 커밋 기준. [defender의 호출 순서](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defender.ts#L177-L263)
{: .caption}

| 위치 | 이 글에서 확인한 책임 |
| --- | --- |
| `src/cli.ts` | 명령 인자·프로젝트 설정·seed를 읽어 엔진을 호출합니다. |
| `src/mcp/server.ts` | 도구 요청을 해석하고 덮어쓰기 확인·출력 기록을 감쌉니다. |
| `src/engine/defender.ts` | 노출 점검, 사전 감사, 변환, 검증과 선택적 manifest를 조율합니다. |
| `src/core/detector.ts` | 경로 상태, 파일 헤더와 확장자로 형식을 판별합니다. |
| `src/engine/protector.ts` | 입력·출력 경계를 검사하고 형식별 변환기를 호출합니다. |
| `src/shields/javascript/ast-shield.ts` | JavaScript/TypeScript를 구문 트리로 읽고 변환 결과 코드를 만듭니다. |
| `src/engine/auditor.ts`, `verifier.ts` | 파일 특성·추정치를 모으고 구조 조건과 점수를 보고합니다. |

이 표는 레포 전체 기능을 요약한 지원표가 아니라, 아래에서 따라갈 호출 경로입니다. (출처: [CLI 설정과 호출](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/cli.ts#L1003-L1034) · [MCP 변경 확인과 출력 기록](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/mcp/server.ts#L2936-L2988) · [형식 판별](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/core/detector.ts#L189-L272) · [보호 엔진 진입](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/protector.ts#L927-L1006))

## 작동 원리 1: 요청과 계획을 구분합니다

CLI의 `defend` 분기는 현재 디렉터리의 설정을 읽고, 명령 인자의 대상 경로가 없으면 설정의 입력 경로를 사용합니다. 강도는 명시한 인자, 설정, 기본값 순으로 결정하고 `resolveProjectSeed()`의 결과와 함께 `defendTarget()`에 전달합니다. 따라서 같은 명령 이름이라도 작업 디렉터리와 설정이 달라지면 입력 조건이 달라질 수 있습니다. (출처: [CLI 설정과 호출](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/cli.ts#L1003-L1034))

MCP의 `bla_defend`도 같은 흐름으로 들어가지만 파일을 쓰기 전에 출력 경로와 이미 존재하는 파일을 확인합니다. 덮어쓰기가 필요하고 확인 인자가 없으면 실행 대신 확인 필요 결과를 반환합니다. 수행한 경우에는 실제 기록된 경로를 모아 `writeReceipt`를 붙입니다. 이 확인은 **파일 변경에 대한 의사 확인**이며, 앱의 기능 검증 결과를 대신하지 않습니다. (출처: [MCP 변경 확인과 출력 기록](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/mcp/server.ts#L2936-L2988))

한편 `weave-plan`은 별도의 읽기 전용 계획입니다. CLI는 `buildWeavePlan()`의 반환값을 JSON으로 출력합니다. 구현은 경로의 존재 여부를 확인하고 파일별 항목을 모읍니다. 계획에 소스 수정 제안이 들어 있어도, 계획을 얻었다는 사실과 소스가 수정되었다는 사실은 다릅니다. `defend`는 `requireAgentWeave`가 켜졌을 때만 앞선 소스 구조 검사 통과를 요구합니다. **항상 계획 → 자동 소스 수정 → 변환이 순서대로 실행되는 구조는 아닙니다.** (출처: [계획 출력](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/cli.ts#L1537-L1542) · [계획 항목 수집](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/shields/weave/weave-decoy.ts#L2040-L2088) · [선행 구조 검사 조건](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defender.ts#L163-L175))

## 작동 원리 2: 파일 이름보다 먼저 확인할 것들

`detectArtifactFormat()`은 디렉터리인지 확인한 뒤 파일의 앞부분을 읽습니다. 예를 들어 SQLite와 WebAssembly에는 식별 가능한 헤더 바이트가 있습니다. 이어 확장자 기반 분기가 나오며 `.js`, `.mjs`, `.cjs`, `.jsx`는 JavaScript로 분류합니다. 일반 `.db` 파일은 확장자만으로 SQLite라 판단하지 않습니다. (출처: [형식 판별](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/core/detector.ts#L189-L272) · [확장자 분기](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/core/detector.ts#L400-L422))

형식 판별은 변환 완료 판정이 아닙니다. `protectTargetInner()`에는 다음 경계가 따로 있습니다.

- 지원하지 않거나 없는 경로는 거부합니다.
- 실행 로직이 없는 TypeScript 선언 파일은 변환을 거부합니다.
- 입력과 출력의 경로 관계를 검사합니다.
- ZIP·APK·ASAR·SQLite·ELF 등에는 형식별 사전 검사를 호출합니다.

선언 파일을 그대로 배포해야 하는 이유까지 오류 메시지에 들어 있습니다. 이처럼 “형식을 알아봤다”와 “그 형식을 안전하게 수정할 수 있다”를 분리한 점이 눈에 띕니다. (출처: [입력·출력·형식별 사전 검사](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/protector.ts#L938-L984))

출력 기록에도 별도 처리가 있습니다. 기본적으로 심볼릭 링크나 여러 경로가 공유하는 하드 링크를 통해 쓰는 것을 거부하고, 일반 파일에는 임시 파일을 사용하는 쓰기 경로를 둡니다. 명시적인 제자리 변경 옵션에는 별도 허용 분기가 있습니다. 여기서 확인한 것은 코드에 있는 검사와 쓰기 방식이며, 모든 파일 시스템 경쟁 상황에 대한 안전성을 입증한 것은 아닙니다. (출처: [출력 쓰기 경계](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/protector.ts#L807-L861))

## 작동 원리 3: JavaScript를 문자열 뒤에 덧붙이기만 하지는 않습니다

JavaScript 분기에서 `protector`는 원문과 파일명·강도·seed를 AST 변환기에 전달합니다. AST는 소스의 문장과 표현식을 트리로 읽은 구조입니다. 변환기는 파일명으로 로더와 스크립트 종류를 정하고 Babel 파서로 읽습니다. 구문 오류 복구는 꺼져 있으며, 읽을 수 없는 입력은 별도 오류로 반환합니다. (출처: [JS 변환기 호출](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/protector.ts#L1090-L1108) · [로더와 AST 파싱](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/shields/javascript/ast-shield.ts#L2008-L2034))

변환기는 분석 대상을 늘리기 위한 합성 함수와 참조 관계, 부가 코드를 만들어 프로그램의 구문 구조에 결합합니다. 목적은 분석기가 따라갈 경로와 해석할 정보를 늘리는 것이며, 가짜 함수의 개수를 실제 업무 기능이나 보호 효과의 크기로 읽어서는 안 됩니다. (출처: [부가 코드의 AST 구성](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/shields/javascript/ast-shield.ts#L3734-L3745) · [합성 함수와 상태의 참조 연결](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/shields/javascript/ast-shield.ts#L4105-L4120))

난수의 시작값인 seed도 쓰입니다. JS 변환기는 seed에 소스 내용의 SHA-256 해시를 결합해 파생 seed를 만듭니다. 코드 주석은 같은 소스와 seed에 대한 동일 출력을 의도한다고 설명합니다. 다만 전체 산출물의 재현성까지 말하려면 옵션·버전·실행 환경도 함께 고정해 확인해야 합니다. **seed는 변환 선택을 재현하기 위한 값으로 읽어야 하며, 그 자체가 비밀성의 증거는 아닙니다.** (출처: [소스별 파생 seed](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/shields/javascript/ast-shield.ts#L1983-L1993))

변환된 구문 트리는 Babel 생성기를 거쳐 다시 코드가 됩니다. 반환값에는 코드뿐 아니라 로더, export 이름과 변환 집계도 들어갑니다. `protector`는 선택적 부가 처리를 거쳐 출력 파일을 기록하고, 출력 파일을 다시 감사해 원본·결과의 바이트 수와 SHA-256을 보고서에 넣습니다. JS 세부 변환 전체의 의미 보존은 이번 리뷰에서 검증하지 않았습니다. (출처: [코드 생성과 반환](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/shields/javascript/ast-shield.ts#L4290-L4343) · [JS 출력 기록](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/protector.ts#L1125-L1145) · [출력 재감사·보고서](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/protector.ts#L1956-L2006))

아래는 읽은 함수들의 호출 순서를 정리한 **리뷰어 작성 의사코드**입니다. 실행용 예제나 실제 출력은 아닙니다.

```text
입력 경로와 옵션을 받는다
서명이 요청되었으면 필요한 조건과 키를 먼저 검사한다
소스 구조 검사 선행이 요구되었으면 그 결과를 확인한다
노출 점검을 시도한다 → 실패하면 경고를 남기고 계속한다
원본을 사전 감사한다
형식별 변환기로 출력 파일을 만든다
출력과 원본을 기준으로 구조 검증을 수행한다
요청된 경우 manifest를 기록한다
단계별 상태·검사 범위·추정값·경로를 반환한다
```

[방어 흐름과 사전 조건](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defender.ts#L144-L188) · [검증·manifest 기록](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defender.ts#L256-L392)

노출 점검의 실패가 항상 전체 중단을 뜻하지 않는다는 점도 중요합니다. `inspectReleaseExposure()`의 예외는 별도로 저장되고 뒤 단계는 이어집니다. 최종 `overallSuccess`는 `verification.overallPassed`를 사용합니다. 따라서 성공 여부 하나보다 `stages`에 남은 경고와 검사 범위를 함께 읽어야 합니다. (출처: [노출 점검 실패의 경고 처리](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defender.ts#L295-L305) · [최종 성공 범위](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defender.ts#L372-L392))

## 작동 원리 4: verify가 실제로 검증하는 것은 무엇인가요?

`verifyTarget()`은 출력과 선택적인 원본을 `auditTarget()`으로 읽습니다. JS 감사는 파일 바이트를 읽고 `analyzeJsSourceForAudit()` 결과를 이용하며, 마지막에는 `estimateAgentReverseEngineeringCosts()`로 추정값을 계산합니다. 이 호출 경로를 실제 REA 실행 기록이나 실제 모델 청구서로 읽으면 안 됩니다. (출처: [JS 감사 입력](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/auditor.ts#L733-L741) · [점수와 비용 추정](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/auditor.ts#L1709-L1766))

검증기는 이 감사 결과의 필드에 조건을 적용합니다. 예를 들어 내부 시뮬레이션의 분석 상태와 자원 제한 목록을 확인하고, 토큰 증폭 조건도 추정값으로 계산합니다. 원본을 주지 않으면 기본 토큰 수와 비용을 가정합니다. 코드의 `baselineSource: measured`도 원본을 감사해 얻은 **모델 추정치 사이의 비교**라는 문맥에서 읽어야 합니다. 실사용 에이전트의 소모량을 측정했다는 뜻은 아닙니다. (출처: [정적 조건과 기준값](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/verifier.ts#L348-L444))

![BLA의 정적 조건·추정 보고와 별도 실행·효과 실험의 범위를 구분한 도식]({{ '/img/reviews/2026/bla-review/verification-boundary.svg' | relative_url }})

구조 검사와 실행 검증의 경계입니다. 리뷰어 작성, 분석 커밋 기준. [검증 결과의 범위](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/verifier.ts#L826-L853)
{: .caption}

반환 객체의 다음 부분이 이 경계를 가장 분명하게 드러냅니다. 아래는 MIT 라이선스 원본 코드의 필요한 필드를 발췌한 것으로, 중간 필드는 생략했습니다.

```typescript
verificationScope: "counter-rea-structural",
runtimeEquivalence: {
  status: "not-tested",
  reason: "No original-versus-protected programme execution or equivalence oracle was run.",
},
// 중간 필드 생략
functionalIntegrityVerified: false,
```

출처: [검증 결과의 범위](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/verifier.ts#L826-L853). `overallPassed`는 구조 조건이 모두 통과했는지를 뜻하고, 원본과 변환본이 같은 일을 하는지 실행해서 비교한 결과는 아닙니다.

보고 점수에도 알려진 누락 조건에 따라 상한을 적용합니다. `defense-score-honesty.ts`는 점수의 범위를 검사 통과율과 노출 감소로 설명하며, 암호학적 안전성으로 받아들이지 말라고 명시합니다. 점수를 높게 받았다는 사실과 소프트웨어의 비밀을 알아낼 수 없다는 주장은 분리해야 합니다. (출처: [점수의 정의](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defense-score-honesty.ts#L1-L15) · [누락 조건별 점수 조정](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/verifier.ts#L721-L740))

선택적 manifest도 비슷합니다. 파일에는 원본·결과 해시, 형식, 강도와 점수 등을 넣지만 기본값은 `unsigned`입니다. Ed25519 서명을 선택한 경우에만 서명을 붙입니다. 서명은 기록의 출처·변조 여부를 검증하는 데 쓰일 수 있어도, 그 기록에 담긴 효과 주장을 독립적으로 입증하지는 않습니다. (출처: [manifest 생성·서명 분기](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/engine/defender.ts#L325-L359))

## 설치와 사용: 먼저 변경 없는 범위를 봅니다

분석한 매니페스트의 패키지 버전은 `3.7.0`, Node.js 요구 범위는 `^22.23.4 || >=24.0.0`입니다. 아래는 같은 커밋의 README에 있는 **변경 없는 사전 확인 명령**입니다. 이번 리뷰에서 실행하지 않았습니다. npm 버전 표기는 소스 분석에 사용한 Git SHA와 구분해야 합니다. (출처: [패키지와 엔진 조건](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/package.json#L1-L4) · [Node.js 요구 범위](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/package.json#L77-L79))

```bash
npx -y bla-agents@3.7.0 harden . --dry-run
```

README에 따르면 이 명령은 처리 대상과 출력 위치를 미리 보여 주며 파일을 쓰지 않습니다. 실제 변환을 선택할 때에는 원본 보관, 출력 크기, 제외 파일과 누락 범위를 확인하고 자신의 제품 테스트를 거쳐야 합니다. (출처: [README 사전 확인과 제품 테스트 안내](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/README.md#L32-L63))

## 한계와 주의점

가장 큰 경계는 **클라이언트에 배포한 파일에 중요한 비밀을 담아도 된다는 결론이 나오지 않는다**는 점입니다. README 역시 분석 비용을 높이려는 도구라고 설명하고, 결정적인 비밀은 서버에 보관하라고 권합니다. 라이선스·서명·권한 검증을 대체하는 구성으로 해석해서는 안 됩니다. (출처: [README의 대상·보장 범위](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/README.md#L24-L30))

또한 README의 여러 근거는 측정 대상이 다릅니다. 커뮤니티 에이전트 연구, 특정 버전 REA에 대한 probe, 내부 모델의 결정적 benchmark를 나누어 소개합니다. 특히 README가 제시하는 큰 증폭 배수는 모델 추정이며, 에이전트 연구는 분석을 복원한 검사도 통과했다고 함께 기록합니다. 이 리뷰는 해당 실험을 재현하지 않았으며, 이전 버전의 결과를 분석 커밋 전체의 보장으로 옮기지 않습니다. (출처: [README 근거와 한계 표](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/README.md#L99-L108))

변환에는 호환성 비용도 있습니다. 예를 들어 JS 변환기는 TypeScript 출력에 조건부로 `@ts-nocheck`를 추가합니다. 해당 출력에 대한 타입 검사의 보장을 그대로 유지한다고 말할 수 없습니다. 원본 소스의 검사와 변환 산출물의 런타임 검증을 구분해야 하는 구체적인 사례입니다. (출처: [TypeScript 출력 처리](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/src/shields/javascript/ast-shield.ts#L4303-L4315))

라이선스는 MIT입니다. 사용·수정·배포 허용과 함께 저작권·허가문 유지 조건, 무보증 조항이 있습니다. 사용 범위에 관한 프로젝트의 별도 안내는 자신의 소프트웨어 또는 명시적으로 허가받은 대상에만 적용하도록 요구합니다. (출처: [MIT 라이선스](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/LICENSE#L1-L21) · [프로젝트 사용 범위 안내](https://github.com/qybaihe/bla/blob/80d2987e2494c7de9138c708471daddb9f079385/DISCLAIMER.md#L1-L9))

## 마치며

BLA에서 배울 만한 부분은 파일 변환과 그 결과 설명을 한 흐름으로 묶은 설계입니다. CLI와 MCP는 공통 엔진을 호출하고, 엔진은 형식 판별·입출력 검사·변환·재감사·구조 검증을 나누어 수행합니다. 결과에는 성공 여부 외에도 경고, 적용 여부, 해시와 검증 범위가 남습니다.

이 설계는 결과를 읽는 사람에게도 구분을 요구합니다. **파일이 만들어졌는지, 정적 조건이 통과했는지, 앱이 그대로 동작하는지, 실제 분석 비용이 늘었는지는 각각 다른 질문**입니다. BLA의 `verify`는 그중 구조 검사를 담당합니다.

### 이 글에서 다루지 못한 부분

프로젝트 전체 `harden`의 탐색·적용·복구 구현, MCP 전송 계층 전체, 번들러 플러그인, 소스 구조 수정 계획의 모든 규칙, JS 변환기의 개별 변환 패스와 런타임 동작은 전수 분석하지 않았습니다. WASM·네이티브·모델·DB·모바일 등 다른 형식의 변환기와 세부 기만·분석 자원 소모 모듈, 벤치마크·레드팀 하네스도 실행하거나 재현하지 않았습니다. 위 설명의 결론은 단일 파일 공통 흐름과 읽은 JS 연결 구간에 한정됩니다.
