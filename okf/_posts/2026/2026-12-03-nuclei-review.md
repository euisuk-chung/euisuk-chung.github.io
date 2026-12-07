---
type: "Repo Review"
title: "[Repo Review] Nuclei: YAML 점검 규칙이 결과 기록이 되는 과정"
description: "Nuclei의 YAML 템플릿이 선별·서명 검증·실행 조율을 거쳐 HTTP 응답 판정과 결과 출력으로 이어지는 경로를 고정 커밋의 코드로 추적합니다."
date: "2026-12-03"
tags:
  - "Repo Review"
  - "Tools"
  - "Network"
  - "IT지식"
resource: "https://github.com/projectdiscovery/nuclei/tree/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8"
generated:
  by: "process:blog-review"
  at: "2026-12-03T06:12:36+09:00"
sources:
  - id: "projectdiscovery/nuclei"
    resource: "https://github.com/projectdiscovery/nuclei/tree/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8"
    title: "Nuclei"
    author: "ProjectDiscovery"
status: "stable"
year: "2026"
analyzed_at: "2026-12-03T06:12:36+09:00"
source_id: "projectdiscovery/nuclei"
source_revision: "a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8"
source_type: "repo"
source_url: "https://github.com/projectdiscovery/nuclei/tree/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8"
visual_sources:
  - path: "/img/reviews/2026/nuclei-review/architecture.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/internal/runner/runner.go#L1078-L1102"
    caption: "일반 CLI의 HTTP 경로를 요약한 리뷰어 작성 도식, 분석 커밋 기준."
  - path: "/img/reviews/2026/nuclei-review/trust-boundaries.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/catalog/loader/loader.go#L946-L983"
    caption: "템플릿 로딩의 서명·기능 허용 조건을 요약한 리뷰어 작성 도식, 분석 커밋 기준."
---

## 들어가며: 같은 점검을 다시 실행하려면 무엇을 저장해야 할까요?

웹 서비스의 설정이나 알려진 취약점을 점검할 때, 사람이 보낸 요청과 확인한 응답을 다시 재현해야 하는 순간이 있습니다. 요청을 보내는 스크립트와 판정 기준이 따로 흩어져 있으면, 무엇을 어떤 조건으로 확인했는지 추적하기도 어려워집니다. Nuclei는 이 점검 절차를 템플릿에 담고, 공통 엔진이 실행하도록 만든 도구입니다.

이 글에서는 **YAML 파일이 어떻게 실행 가능한 점검 절차가 되고, 응답이 어떻게 결과 기록으로 바뀌는지**를 따라갑니다. 분석 기준은 `projectdiscovery/nuclei`의 커밋 `a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8`입니다. CLI의 일반 실행과 HTTP 경로를 중심으로 코드를 읽었으며, 대상 프로그램 설치·스캔·빌드·테스트는 수행하지 않았습니다. (출처: [분석한 소스 트리](https://github.com/projectdiscovery/nuclei/tree/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8))

## 무엇인가: 요청과 판정을 템플릿으로 분리한 점검 엔진

Nuclei는 대상 URL이나 호스트에 템플릿이 정의한 요청을 보내고, 응답이 정해진 조건을 만족하는지 판단하는 오픈소스 스캐너입니다. 템플릿에는 식별자와 설명, 요청 내용, 판정 조건인 **matcher**, 값을 꺼내는 규칙인 **extractor** 등이 들어갑니다. 엔진은 이 형식을 해석해 여러 프로토콜의 처리와 결과 출력을 조율합니다. (출처: [README 소개](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/README.md#L31-L42) · [템플릿의 역할](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/DESIGN.md#L7-L15))

구분해 둘 것은 **엔진 저장소와 탐지 템플릿 라이브러리**입니다. 이번 분석 대상은 엔진입니다. README는 실제 점검 템플릿을 별도의 `nuclei-templates` 저장소로 안내합니다. 엔진의 실행 구조를 확인했다고 해서 그 라이브러리의 모든 탐지 규칙이나 정확도를 검증한 것은 아닙니다. (출처: [README의 템플릿 설명](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/README.md#L473-L478))

작동 방식을 가장 작게 보여 주는 예는 이 저장소의 HTTP 테스트 템플릿입니다. 아래 표는 `cmd/nuclei/testdata/leaktest/basic-http.yaml`의 내용을 풀어쓴 것입니다. 실행 결과가 아니라 **소스에 들어 있는 입력 정의**입니다.

| 템플릿 항목 | 소스에 적힌 값 | 뜻 |
| --- | --- | --- |
| `id` | `leaktest-basic-http` | 점검 규칙을 구별하는 이름입니다. |
| `info.severity` | `info` | 템플릿 작성자가 지정한 정보 수준입니다. |
| `http.method`, `path` | `GET`, `BaseURL` 뒤의 `/` | 주어진 기본 URL을 기준으로 요청할 위치를 정의합니다. |
| `matchers.type`, `status` | `status`, `204` | 응답 상태 코드가 204인지 확인합니다. |

이 규칙이 일치한다는 것은 해당 조건을 만족했다는 뜻입니다. 그 자체가 취약점의 존재를 의미하지는 않습니다. 무엇을 취약점이라고 판단할지는 각 템플릿이 정의한 요청과 조건에 달려 있습니다. (출처: [원본 테스트 템플릿](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/cmd/nuclei/testdata/leaktest/basic-http.yaml#L1-L16) · [HTTP 상태 코드 matcher](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/protocols/http/operators.go#L24-L42))

## 아키텍처: 대상과 템플릿이 만나는 지점

CLI 진입점은 옵션을 읽은 뒤 `runner.New(options)`로 실행 환경을 만들고 `RunEnumeration()`을 호출합니다. 일반 실행에서는 로더가 만든 템플릿 집합과 입력 제공자가 관리하는 대상을 실행 엔진에 함께 전달합니다. (출처: [CLI 초기화](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/cmd/nuclei/main.go#L176-L194) · [실행과 종료](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/cmd/nuclei/main.go#L260-L267) · [일반 실행의 엔진 호출](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/internal/runner/runner.go#L1078-L1102))

![대상과 옵션이 템플릿 로더 및 실행 엔진을 거쳐 HTTP 처리, 조건 판정, 결과 출력으로 이어지는 구조]({{ '/img/reviews/2026/nuclei-review/architecture.svg' | relative_url }})

일반 CLI의 HTTP 경로를 요약했습니다. 리뷰어 작성, 분석 커밋 기준. 근거: [runner](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/internal/runner/runner.go#L1078-L1102), [실행기](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/tmplexec/exec.go#L161-L203), [결과 출력](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/output/output.go#L384-L440).
{: .caption}

| 위치 | 이번에 추적한 책임 |
| --- | --- |
| `cmd/nuclei/main.go` | CLI 옵션, runner 생성, 실행과 종료를 연결합니다. |
| `internal/runner/` | 입력·출력·실행 자원을 구성하고 로더와 엔진을 조율합니다. |
| `pkg/input/provider/` | 입력 형식에 맞는 대상 제공자를 선택합니다. |
| `pkg/catalog/loader/`, `pkg/templates/` | 템플릿 경로와 메타데이터를 선별하고 파싱·검증·컴파일합니다. |
| `pkg/core/`, `pkg/tmplexec/` | 대상과 템플릿을 배정하고 템플릿 내부의 요청을 실행합니다. |
| `pkg/protocols/http/` | HTTP 요청 생성·전송·응답 처리와 프로토콜별 판정을 담당합니다. |
| `pkg/operators/`, `pkg/output/` | 추출·조건 결합, 결과 구조화와 직렬화를 담당합니다. |

설계 문서 `DESIGN.md`는 패키지 책임을 파악하는 데 도움이 되지만, 그 문서가 소개하는 `pkg/protocols/common/executer`를 현재 실행 경로로 옮겨 쓰면 안 됩니다. 분석 커밋의 `compileProtocolRequests()`는 `tmplexec.NewTemplateExecuter()`를 호출합니다. 아래 설명은 이 실제 호출 관계를 기준으로 합니다. (출처: [설계 문서의 이전 실행기 설명](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/DESIGN.md#L92-L119) · [현재 실행기 생성](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/compile.go#L619-L628))

## 작동 원리 1: 입력과 템플릿을 실행 전에 정리합니다

### 대상을 같은 인터페이스로 전달합니다

`NewInputProvider()`는 `InputFileMode`가 `list`이면 목록 입력 제공자를 생성합니다. OpenAPI·Swagger 같은 별도 형식에는 다른 분기가 있습니다. 따라서 엔진이 처음부터 모든 입력 포맷을 직접 해석하는 구조는 아닙니다. 입력 제공자가 대상 열거 방식을 맡고, runner는 템플릿과 함께 그 제공자를 전달합니다. 이 글에서는 목록 기반 일반 경로를 추적했습니다. (출처: [입력 제공자 분기](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/input/provider/interface.go#L90-L145) · [엔진으로 입력 전달](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/internal/runner/runner.go#L1088-L1102))

템플릿 쪽에서는 태그, 작성자, ID, 심각도, 프로토콜, 경로 등의 조건으로 실행 후보를 좁힙니다. 로더는 메타데이터 인덱스에서 먼저 조건을 확인할 수 있고, 필요한 경우 파서를 호출합니다. 다만 메타데이터 필터에 통과했다는 사실과 실제 템플릿이 컴파일되었다는 사실은 다릅니다. 소스도 로딩 단계에서 `templates.Parse()`를 다시 호출하고, 파싱·컴파일 오류와 최종 로딩 여부를 구분합니다. (출처: [필터 구성](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/catalog/loader/loader.go#L370-L391) · [메타데이터와 파싱 경로](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/catalog/loader/loader.go#L887-L945))

### YAML을 실행기로 바꿉니다

템플릿 파싱은 내용을 구조체로 읽고 실행 옵션을 붙인 다음, 서명 검증과 요청 컴파일로 이어집니다. 전처리 변수가 있으면 이를 치환한 내용을 파싱하되 서명은 원래 데이터에 대해 검증합니다. `compileProtocolRequests()`는 프로토콜 요청 목록을 모아 `TemplateExecuter`를 생성하고, 이어 각 요청의 `Compile()`이 호출됩니다. 여기서 컴파일은 네이티브 바이너리를 새로 만드는 뜻이 아니라, 템플릿의 요청·표현식·판정 규칙 등을 실행할 수 있도록 준비하는 단계입니다. (출처: [파싱·전처리](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/compile.go#L720-L779) · [검증과 컴파일](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/compile.go#L794-L822) · [프로토콜 실행기 생성](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/compile.go#L566-L628) · [요청별 Compile](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/tmplexec/exec.go#L63-L88))

`TemplateExecuter`는 `flow`가 있는 경우 별도 흐름 실행을 준비하고, 없으면 요청이 하나일 때 generic 엔진, 둘 이상일 때 multiproto 엔진을 선택합니다. **여러 대상을 돌리는 바깥 엔진과, 한 템플릿 안에서 요청을 연결하는 실행기는 서로 다른 층**입니다. 이 구분을 잡아 두면 `pkg/core`와 `pkg/tmplexec`을 읽기가 쉬워집니다. (출처: [실행기 선택](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/tmplexec/exec.go#L40-L60))

## 작동 원리 2: 서명과 실행 기능은 별도로 검사합니다

템플릿은 단순 설명 파일에 그치지 않습니다. HTTP 요청을 만들 수 있고, 종류에 따라 로컬 명령이나 JavaScript 기반 처리도 포함합니다. 로더가 템플릿의 출처와 허용된 기능을 구분하는 이유입니다. 아래 도식은 주요 검사를 읽기 쉬운 순서로 정리한 것이며, 세부 분기를 모두 펼친 순서도는 아닙니다.

![메타데이터 필터 뒤에 파싱과 서명 확인, 종류별 서명 정책 및 기능 허용 검사를 거쳐 최종 로딩 집합을 정하는 과정]({{ '/img/reviews/2026/nuclei-review/trust-boundaries.svg' | relative_url }})

템플릿 로딩의 주요 허용 조건입니다. 리뷰어 작성, 분석 커밋 기준. 근거: [서명 검증](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/compile.go#L922-L993), [로더의 제외 분기](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/catalog/loader/loader.go#L946-L983), [기능 정의](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/capability.go#L41-L132).
{: .caption}

분석 커밋의 일반 로더에서 확인되는 정책은 다음과 같습니다.

| 조건 | 코드에서 확인한 처리 |
| --- | --- |
| 일반 템플릿이 미검증이고 `DisableUnsignedTemplates`가 켜져 있음 | 로딩에서 제외합니다. 이 옵션이 없는 일반 미서명 템플릿까지 모두 자동 차단한다고 쓰면 부정확합니다. |
| code 요청을 포함하고 미검증이며 workflow가 아님 | 미검증 code 템플릿으로 분류해 제외합니다. |
| `IsUnsignedJavascriptTemplate()`에 해당함 | 미검증 JavaScript 템플릿으로 제외합니다. |
| 템플릿이 요구하는 로딩 capability가 없음 | 필요한 기능이 허용되지 않았으므로 제외합니다. |
| 요청 서명을 사용하지만 템플릿이 미검증임 | 제외합니다. |

근거는 [로더의 연속 검사](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/catalog/loader/loader.go#L946-L983)입니다. capability는 기능을 명시적으로 켜는 설정을 뜻하며, code·headless·file·DAST·LLM 등은 각각 관련 옵션과 연결됩니다. 서명이 확인되었다고 필요한 실행 옵션까지 자동 허용되는 것은 아닙니다. (출처: [capability 정의](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/capability.go#L41-L132))

캐시에도 흥미로운 경계가 있습니다. `applyTemplateVerification()`은 디스크의 인증되지 않은 인덱스에 저장된 `Verified=true` 값을 그대로 신뢰하지 않고, 현재 프로세스가 계산한 성공 검증 결과만 메모리에서 재사용하도록 구현되어 있습니다. 재사용할 때도 검증자가 현재 목록에 남아 있는지 확인합니다. 이는 **캐시가 있느냐보다 어떤 판단을 캐시에서 믿느냐가 중요하다**는 설계 사례입니다. 여기서 확인한 것은 해당 분기의 구현이며, 서명 체계 전체에 대한 보안 감사 결과는 아닙니다. (출처: [검증 결과의 경계와 메모리 캐시](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/compile.go#L922-L993))

## 작동 원리 3: 실행량을 줄이는 일과 병렬로 보내는 일을 나눕니다

`ExecuteScanWithOpts()`는 템플릿을 클러스터링하고, 대상에 묶이지 않는 self-contained 템플릿을 분리한 다음 실행 전략을 고릅니다. 분석 커밋에서 전략 `auto`는 아직 입력 규모에 따라 전략을 자동 최적화하는 구현이 아니라 `template-spray`로 바뀌는 분기입니다. `template-spray`는 템플릿을 기준으로 대상을 돌리고, `host-spray`는 대상 중심으로 템플릿을 배정합니다. (출처: [바깥 실행 전략](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/core/execute_options.go#L35-L98))

클러스터링은 같은 요청으로 여러 판정 규칙을 평가할 수 있을 때 요청을 공유하는 최적화입니다. 코드는 조건을 만족하는 단일 HTTP·DNS·TLS 요청을 묶고, flow나 다중 프로토콜 등 의존 실행이 있는 템플릿은 별도로 둡니다. 따라서 템플릿 개수와 네트워크 요청 개수를 같은 숫자로 보면 안 됩니다. 모든 템플릿이 합쳐진다는 뜻도 아닙니다. (출처: [클러스터 구성과 제외 조건](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/cluster.go#L30-L120))

HTTP의 일반 경로에서는 요청 생성 뒤 송신 전 rate limiter를 거칩니다. 반면 pipeline, race, fuzzing, 일부 병렬 실행은 앞부분에서 별도 함수로 분기됩니다. 이 글이 설명하는 순차 HTTP 경로를 모든 모드의 세부 동작으로 일반화하지 않았습니다. (출처: [HTTP 분기와 일반 경로](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/protocols/http/request.go#L829-L849) · [요청 생성과 전송량 제어](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/protocols/http/request.go#L898-L934))

정리하면 클러스터링은 **보낼 요청을 줄이는 결정**, 실행 전략과 작업 풀은 **작업을 배정하는 결정**, rate limiter는 **송신 시점을 제어하는 결정**입니다. 코드에 이런 장치가 있다는 사실만으로 특정 환경에서 몇 배 빠르다고 계산할 수는 없습니다. 이번에는 벤치마크를 수행하지 않았으며, README의 성능 홍보 문구도 측정 결과로 인용하지 않았습니다.

## 작동 원리 4: 응답에서 판정과 결과 기록을 분리합니다

### 값을 꺼내는 것과 일치 여부는 다릅니다

HTTP 처리에서 만든 내부 이벤트는 `eventcreator`로 전달됩니다. 이 함수는 컴파일된 operator를 호출하고, 반환 결과를 감싼 뒤 프로토콜의 `MakeResultEvent()`로 외부 결과 항목을 만듭니다. HTTP matcher는 상태 코드·단어·정규식·DSL 등 종류별 함수를 선택하고, extractor는 값을 꺼내는 역할을 맡습니다. (출처: [이벤트와 결과 생성](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/protocols/common/helpers/eventcreator/eventcreator.go#L43-L77) · [HTTP matcher와 extractor](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/protocols/http/operators.go#L24-L95))

`Operators.Execute()`는 추출값을 먼저 처리해 내부 동적 변수에 넣을 수 있고, 그 값을 같은 요청의 matcher가 사용하도록 연결합니다. matcher들의 결합 조건이 AND이면 하나의 실패가 결과를 결정할 수 있습니다. 여기서 중요한 것은 **내부적으로 다음 처리에 쓸 값이 생긴 것과, 사용자에게 표시할 발견 사항이 생긴 것이 같지 않다**는 점입니다. 실제 코드는 `DynamicValues`, `Matched`, `OutputExtracts`를 별도로 관리합니다. (출처: [추출과 내부 값](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/operators/operators.go#L250-L332) · [조건 평가와 반환](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/operators/operators.go#L334-L426))

분석 커밋에는 LLM 기반 matcher·extractor도 있습니다. 코드에서는 일반 matcher를 먼저 평가하고, OR 조건이 이미 충족되었으면 추가 모델 호출을 생략합니다. 외부 출력용 LLM extractor는 matcher가 일치했거나 matcher가 없는 경우까지 뒤로 미루는 처리도 있습니다. 이는 기본 HTTP 규칙이 반드시 AI를 호출한다는 뜻이 아닙니다. LLM 기능에는 별도의 허용 옵션이 있고, 이번 글에서는 공급자 연결이나 모델 응답 품질까지 분석하지 않았습니다. (출처: [LLM 관련 평가 순서](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/operators/operators.go#L299-L398) · [LLM capability](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/templates/capability.go#L108-L118))

아래는 소스를 설명하기 위해 다시 쓴 **의사코드**입니다. 실제 Go 구현을 복사하거나 실행한 예가 아니며, 일반 CLI에서 응답이 화면으로 가는 핵심 경로만 남겼습니다.

```text
input: 준비된 템플릿, 대상, HTTP 응답 이벤트

operator_result = 판정 규칙과 추출 규칙을 응답에 적용
if 후속 요청에 필요한 내부 값이 있음:
    내부 이벤트에 값을 보존
if 외부 결과를 만들 조건을 만족함:
    ResultEvent 항목을 생성
    if 모든 matcher가 internal인 중간 이벤트:
        화면에 쓰지 않음
    else:
        Writer에 항목 전달
        설정된 형식으로 직렬화해 화면과 출력 파일에 기록
```

이 흐름의 근거는 [eventcreator](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/protocols/common/helpers/eventcreator/eventcreator.go#L57-L73), [중간 이벤트와 출력 분기](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/tmplexec/exec.go#L161-L203), [Writer](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/output/output.go#L384-L440)입니다. 핵심은 네트워크 처리와 판정, 표시할 결과를 만드는 책임을 서로 나누었다는 데 있습니다.

### 최종 출력에도 별도의 처리가 있습니다

`TemplateExecuter.Execute()`의 결과 callback은 모든 matcher가 `internal`인 중간 이벤트를 바로 출력하지 않습니다. 출력할 이벤트는 `writer.WriteResult()`를 거치며, 설정된 이슈 클라이언트가 있으면 연동 경로로도 전달됩니다. `StandardWriter.Write()`는 결과의 템플릿 정보와 시각을 보완하고, 요청·응답 등 지정 필드를 마스킹한 뒤 화면용 문자열이나 JSON으로 직렬화합니다. (출처: [실행기의 결과 callback](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/tmplexec/exec.go#L161-L203) · [출력과 이슈 연동](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/protocols/common/helpers/writer/writer.go#L13-L45) · [마스킹과 직렬화](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/output/output.go#L384-L440))

이 때문에 결과 파일은 단순히 수신한 HTTP 응답을 그대로 쌓은 것이 아닙니다. 템플릿 판정과 결과 생성, 출력 옵션을 거친 기록입니다. 반대로 출력이 없다는 사실만으로 대상이 안전하다고 결론 낼 수도 없습니다. 이 구조에서 직접 알 수 있는 것은 선택·로딩·실행된 규칙이 어떤 조건을 만족했는지이며, 전체 서비스의 보안 상태는 그보다 넓은 질문입니다.

## 설치와 사용: 문서 안내와 확인 범위를 구분합니다

고정 커밋의 README는 다음 설치 명령과 도움말 명령을 안내합니다. 문서에 있는 명령을 소개하는 것이며, 이 리뷰에서 실행하지 않았습니다. `@latest`는 실행 시점의 최신 버전을 받으므로 이 글의 분석 a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8를 재현하는 고정 버전 명령은 아닙니다. (출처: [README 설치와 도움말](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/README.md#L112-L128))

```sh
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
nuclei -h
```

런타임 조건도 자료를 나누어 봐야 합니다. 같은 README에는 Go `>= 1.27.3`이라고 적혀 있지만, 이 커밋의 `go.mod`는 `go 1.27.4`를 선언합니다. 분석 대상 소스의 모듈 선언을 확인해야 하며, 두 값이 일치한다고 쓰지 않았습니다. (출처: [README 요구 조건](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/README.md#L112-L118) · [go.mod](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/go.mod#L1-L3))

사용할 때 지정하는 입력은 대상, 사용할 템플릿, 필터, 허용할 기능, 출력 형식으로 나눠 생각할 수 있습니다. 예컨대 `-u`는 대상, `-t`는 템플릿, `-s`는 심각도 필터이며 `-o`와 JSON 관련 옵션은 출력 경로와 형식을 정합니다. 실제 점검은 소유하거나 명시적으로 허가받은 범위에서 수행해야 합니다. 이 글은 동작 구조를 읽는 데 집중하므로 외부 서비스를 대상으로 한 스캔 예제는 넣지 않았습니다. (출처: [고정 README의 옵션](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/README.md#L140-L225))

## 한계와 주의점

README는 낮은 오탐을 강조하지만, 이번 정적 분석으로 **오탐이 0이라는 성능 주장을 검증하지는 않았습니다**. matcher의 입력과 판정 경로가 공개되어 있다는 것과, 모든 템플릿이 모든 서비스에서 정확하다는 것은 별개의 문제입니다. 테스트용 204 응답 규칙처럼, 탐지 결과의 뜻은 해당 템플릿의 구체적인 조건부터 읽어야 합니다. (출처: [README의 주장](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/README.md#L31-L42) · [테스트 템플릿](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/cmd/nuclei/testdata/leaktest/basic-http.yaml#L1-L16))

프로젝트는 활발히 개발 중이므로 릴리스 사이에 호환되지 않는 변경이 있을 수 있고, 독립 CLI를 주 용도로 삼으며 서비스 형태의 운영에는 보안상 주의가 필요하다고 README에 적혀 있습니다. 템플릿을 읽는 과정에 서명·capability 검사가 있다는 이유만으로 전체 실행 환경이 샌드박스화되었다고 해석해서는 안 됩니다. (출처: [README의 운영 주의](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/README.md#L75-L78) · [로딩 정책](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/pkg/catalog/loader/loader.go#L946-L983))

라이선스는 이 엔진 저장소의 `LICENSE.md`에 명시된 MIT입니다. 저작권·허가 고지를 보존하는 조건과 무보증 조항을 포함합니다. 별도 템플릿 저장소와 외부 서비스의 이용 조건까지 같은 것으로 가정하지 않았습니다. (출처: [엔진 라이선스](https://github.com/projectdiscovery/nuclei/blob/a0ffe6efb5b9131104dcaeaf5e23090f6a55eac8/LICENSE.md#L1-L21))

## 정리

Nuclei의 핵심은 템플릿이라는 입력을 공통 실행 엔진에 연결하는 구조입니다. 로더가 실행 후보와 허용 조건을 정하고, 바깥 엔진이 대상과 템플릿의 작업을 배정하며, 프로토콜 구현이 요청과 응답을 처리합니다. operator는 응답에서 값을 추출하고 조건을 판정하며, writer는 표시할 결과를 기록합니다.

이 코드를 읽으며 얻을 수 있는 설계 관점은 세 가지입니다. 입력 형식과 실행을 분리하는 인터페이스, 서명 검증과 기능 허용을 나누는 경계, 내부 상태 전달과 외부 결과를 구분하는 데이터 구조입니다. 탐지 규칙을 추가하는 유연성은 이러한 공통 처리와 함께 작동합니다.

### 이 글에서 다루지 못한 부분

DNS·TLS·TCP·headless·code·JavaScript 각 프로토콜의 전체 실행 구현, workflow의 조건 분기, 인증 공급자와 비밀정보 관리, 템플릿 설치·업데이트 체계, 외부 콜백 서비스 Interactsh, DAST·fuzzing, plan/replay, 클라우드·이슈 추적기 연동의 전체 동작은 심층 분석 범위에서 제외했습니다. LLM operator는 평가 순서만 확인했고 공급자 호출과 정확도를 평가하지 않았습니다. 별도 `nuclei-templates` 저장소의 탐지 규칙 전체, 실제 스캔 정확도·부하·처리 속도도 검증하지 않았습니다.
