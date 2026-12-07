---
type: "Repo Review"
title: "[Repo Review] TruffleHog: 비밀 키를 찾은 다음에는 무엇을 확인할까"
description: "Git 이력에서 읽은 데이터가 디코딩·키워드 선별·탐지·선택적 검증·출력을 거치는 경로를 따라가며, 비밀 키 발견 결과의 의미와 경계를 설명합니다."
date: "2026-12-06"
tags:
  - "Repo Review"
  - "Tools"
  - "Git"
  - "IT지식"
resource: "https://github.com/trufflesecurity/trufflehog/tree/f0e85943d890fd2dd7752fa050cad4749bf4a954"
generated:
  by: "process:blog-review"
  at: "2026-12-06T06:06:10+09:00"
sources:
  - id: "trufflesecurity/trufflehog"
    resource: "https://github.com/trufflesecurity/trufflehog/tree/f0e85943d890fd2dd7752fa050cad4749bf4a954"
    title: "TruffleHog"
    author: "Truffle Security and contributors"
status: "stable"
year: "2026"
analyzed_at: "2026-12-06T06:06:10+09:00"
source_id: "trufflesecurity/trufflehog"
source_revision: "f0e85943d890fd2dd7752fa050cad4749bf4a954"
source_type: "repo"
source_url: "https://github.com/trufflesecurity/trufflehog/tree/f0e85943d890fd2dd7752fa050cad4749bf4a954"
visual_sources:
  - path: "/img/reviews/2026/trufflehog-review/scan-pipeline.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L933-L994"
    caption: "Git 입력에서 디코딩·키워드 선별·탐지·선택적 검증·출력으로 이어지는 흐름. 리뷰어 작성, 분석 커밋 기준."
  - path: "/img/reviews/2026/trufflehog-review/result-categories.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1468-L1495"
    caption: "verified·unknown·unverified를 나누는 notifier의 주요 분기. 리뷰어 작성, 분석 커밋 기준."
---

## 들어가며: 닮았다는 것과 쓸 수 있다는 것 사이

설정 파일에 API 키처럼 보이는 문자열이 남아 있습니다. 이제 무엇을 확인해야 할까요? 문자열의 모양이 특정 서비스의 키 형식과 맞는지, 이미 폐기된 값인지, 실제로 인증이 되는지에 따라 대응은 달라집니다. 문자열을 찾아내는 일과 현재의 위험을 판단할 단서를 얻는 일 사이에는 몇 단계가 더 있습니다.

TruffleHog는 파일·Git 이력 등에서 인증 정보를 발견하고, 서비스별로 분류하며, 설정에 따라 유효성까지 확인하는 도구입니다. 여기서 비밀 정보, 즉 **secret**은 API 키나 데이터베이스 비밀번호처럼 프로그램이 다른 시스템에 자신을 증명할 때 쓰는 값입니다. README는 발견·분류·검증·분석이라는 네 기능으로 제품을 소개합니다. (출처: [README의 기능 설명](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/README.md#L39-L57))

이번에는 커밋 `f0e85943d890fd2dd7752fa050cad4749bf4a954`의 Go 코드를 고정하고, **Git 입력에서 출발한 데이터가 탐지 결과와 출력으로 바뀌는 경로**를 읽었습니다. 대상 프로그램을 설치하거나 실행하지 않았으며, 발견한 키로 외부 서비스에 접속하는 검증도 수행하지 않았습니다. 따라서 아래 설명은 고정 구현의 정적 분석이며 탐지율이나 실행 성능을 측정한 후기는 아닙니다.

## TruffleHog가 돌려주는 것은 무엇인가요?

입력은 Git 저장소 주소나 파일 경로처럼 검사할 장소입니다. 출력은 “수상한 문자열이 있었다”에 그치지 않습니다. 어떤 탐지기가 찾았는지, 어느 파일·커밋·줄에서 나왔는지, 어떤 디코딩을 거쳤는지, 유효성을 확인했는지 같은 정보가 함께 붙습니다. (출처: [Chunk와 Source 인터페이스](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/sources/sources.go#L24-L83) · [JSON 출력 필드](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/output/json.go#L23-L87))

이 구조에서 중요한 것은 **탐지와 검증의 분리**입니다. 탐지는 서비스별 문자열 규칙에 맞는 후보를 찾는 작업입니다. 검증은 그 후보를 가지고 해당 서비스가 제공하는 API 등에 요청하여 사용할 수 있는지 확인하는 작업입니다. 외부 요청 여부는 설정과 탐지기 구현에 달려 있습니다. GitHub 탐지기의 경우 실제 인증 요청을 만드는 코드가 있으므로, 로컬 파일을 읽는 도구라는 이유로 전체 과정이 오프라인이라고 생각하면 안 됩니다. (출처: [GitHub 인증 요청과 반환 조건](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/detectors/github/v1/github_old.go#L151-L218))

README는 800개가 넘는 비밀 유형 분류를 소개합니다. 이 숫자는 프로젝트의 설명이며, 이번 리뷰가 모든 탐지기를 개별 검증했다는 뜻은 아닙니다. 여기서는 공통 엔진과 GitHub 토큰 탐지기를 대표 경로로 살펴봅니다. (출처: [README의 기능 설명](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/README.md#L39-L57))

## 아키텍처: 장소가 달라도 같은 검사 엔진으로 들어갑니다

TruffleHog는 입력 장소마다 다른 `Source`를 두고, 그 결과를 `Chunk`라는 공통 데이터 조각으로 바꿉니다. 엔진은 그 뒤의 디코딩·탐지·결과 처리를 담당합니다. Go 인터페이스는 “어떤 저장소에서 읽었는가”와 “어떤 인증 정보를 찾을 것인가”를 서로 다른 책임으로 나눕니다.

![Git에서 읽은 데이터 조각이 디코딩, 키워드 선별, 탐지와 선택적 검증을 거쳐 위치 정보가 붙은 결과로 출력되는 흐름]({{ '/img/reviews/2026/trufflehog-review/scan-pipeline.svg' | relative_url }})

Git 입력을 기준으로 정리한 공통 처리 흐름입니다. 리뷰어 작성, 분석 커밋 기준. [Git 소스 초기화](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/git.go#L16-L49) · [scannerWorker](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L933-L994) · [결과 필터와 중복 제거](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1468-L1542)
{: .caption}

| 위치 | 맡은 일 |
| --- | --- |
| `main.go` | 명령과 옵션을 읽고 입력 소스·검증 여부·출력기를 구성합니다. |
| `pkg/sources/`, `pkg/sources/git/` | 장소별 데이터를 읽고 출처 메타데이터를 붙입니다. |
| `pkg/decoders/` | 평문과 Base64·UTF-16 등에서 검사할 표현을 만듭니다. |
| `pkg/engine/ahocorasick/` | 키워드가 있는 구간과 적용할 탐지기를 먼저 좁힙니다. |
| `pkg/detectors/` | 서비스별 후보 추출과 선택적 검증을 구현합니다. |
| `pkg/verificationcache/` | 같은 후보의 검증 정보를 재사용합니다. |
| `pkg/output/` | plain text·JSON·GitHub Actions·SARIF 등의 출력을 만듭니다. |

`go.mod`는 Go `1.26.0`과 Kingpin CLI, Aho–Corasick 라이브러리, 각종 서비스 SDK 등의 의존성을 선언합니다. 이를 전부 설치해서 동작을 확인한 것은 아닙니다. 구조적으로는 입력 커넥터와 서비스별 탐지기가 많아질수록 공통 인터페이스의 역할이 커지는 레포입니다. (출처: [의존성 선언](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/go.mod#L1-L24) · [Detector 인터페이스](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/detectors/detectors.go#L25-L43))

채널은 단계 사이의 대기열 역할을 합니다. scanner worker는 데이터 조각을 받아 디코딩과 선별을 하고, detector worker는 후보 추출·검증을, notifier worker는 결과 통지를 맡습니다. `Finish()`도 소스의 완료를 기다린 다음 단계별 worker와 채널을 순서대로 마무리합니다. 입력을 다 읽었다는 사실만으로 아직 처리 중인 결과까지 모두 출력됐다고 볼 수 없기 때문입니다. (출처: [worker 구성](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L743-L817) · [완료 대기 순서](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L820-L841))

## 작동 원리 1: Git 이력에 위치를 붙인 채 읽습니다

CLI는 Git 서브명령의 주소·기준 커밋·종료 커밋·경로 제외 같은 옵션을 `GitConfig`로 모읍니다. 엔진의 `ScanGit()`은 이 설정으로 Git 소스를 초기화하고 소스 관리자에게 열거와 스캔을 요청합니다. 검사 대상을 정하는 단계와 실제 비밀 문자열을 찾는 단계가 여기서 분리됩니다. (출처: [Git 명령 설정과 호출](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/main.go#L892-L937) · [Git 소스 초기화](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/git.go#L16-L49))

Git 소스의 diff 처리에서는 파일 이름, 작성자 이메일, 커밋, 시각, 저장소 주소와 시작 줄 번호를 메타데이터에 넣습니다. diff의 내용을 읽어 `Chunk.Data`에 담고, 이 메타데이터와 `SourceVerify`를 함께 전달합니다. 그래서 뒤에서 후보를 찾았을 때 “문자열만 발견했는데 어디서 왔는지 모르겠다”는 상태를 피할 수 있습니다. (출처: [Git diff에서 Chunk 생성](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/sources/git/git.go#L1038-L1083))

`Chunk`는 단순한 바이트 배열이 아닙니다. `SourceID`, `JobID`, `SourceMetadata`, `SourceVerify` 같은 문맥도 함께 가집니다. 원문 데이터는 디코딩 전에 `OriginalData`에 보존됩니다. 텍스트 표현을 바꿔가며 검사하더라도 원래 위치와 내용을 추적하기 위한 연결입니다. (출처: [Chunk와 Source 인터페이스](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/sources/sources.go#L24-L83) · [scannerWorker](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L933-L994))

읽기 크기와 분할 방식은 소스에 따라 달라집니다. 공통 chunk reader에는 기본 10KiB 읽기와 3KiB peek 설정이 있고, 구현은 다음 바이트를 미리 들여다본 데이터를 덧붙입니다. 이런 겹침은 경계에 걸린 문자열을 검사하는 데 쓰입니다. 다만 Git diff 경로 전체가 언제나 이 기본 크기로만 분할된다고 일반화하면 맞지 않습니다. Git 쪽에는 diff 크기와 긴 줄·바이너리에 따른 별도 처리가 있습니다. (출처: [공통 reader 기본값과 peek 처리](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/sources/chunker.go#L13-L18) · [실제 읽기 구현](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/sources/chunker.go#L152-L217) · [Git diff에서 Chunk 생성](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/sources/git/git.go#L1038-L1083))

## 작동 원리 2: 디코딩한 중간 결과도 버리지 않습니다

키가 항상 사람이 읽는 평문 그대로 저장되는 것은 아닙니다. Base64나 UTF-16으로 감싸져 있으면 원본 바이트에서 키 형식이 바로 보이지 않을 수 있습니다. 기본 디코더 목록에는 UTF-8, Base64, UTF-16, escaped Unicode, HTML이 들어 있습니다. (출처: [기본 디코더](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/decoders/decoders.go#L9-L18))

`iterativeDecode()`는 한 번 풀린 출력을 다시 디코더에 넣는 과정을 최대 깊이까지 반복합니다. 중요한 점은 마지막 출력만 검사하지 않는다는 것입니다. **각 깊이에서 나온 중간 표현도 검사 대상에 남깁니다.** 어떤 단계에서는 키가 보이다가 다음 변환에서는 다른 형태가 될 수 있기 때문입니다. CLI의 `--max-decode-depth` 기본값은 이 커밋에서 5입니다. (출처: [반복 디코딩](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L876-L931) · [디코딩과 overlap 옵션](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/main.go#L71-L77))

반복에는 제약이 있습니다. 두 번째 깊이부터 PLAIN 디코더를 건너뛰고, 내용이 바뀌지 않았거나 이미 본 출력은 다음 깊이의 입력으로 다시 쌓지 않습니다. 이를 “모든 인코딩을 무한히 해제한다”로 이해할 수는 없습니다. 지원 디코더와 설정 깊이 안에서 표현을 넓혀 검사하는 구조입니다. (출처: [반복 디코딩](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L876-L931))

## 작동 원리 3: 모든 탐지기를 모든 바이트에 적용하지 않습니다

디코딩 결과를 얻은 뒤에는 Aho–Corasick 키워드 선별이 먼저 작동합니다. Aho–Corasick은 여러 문자열을 한꺼번에 찾기 위한 알고리즘입니다. 여기서는 각 탐지기의 `Keywords()`를 모아 검색 구조를 만들고, 입력에서 일치한 키워드와 연결된 탐지기만 다음 단계로 보냅니다. (출처: [키워드 검색 구조 생성](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/ahocorasick/ahocorasickcore.go#L220-L250))

예를 들어 GitHub v2 탐지기의 키워드는 `ghp_`, `gho_`, `github_pat_` 같은 토큰 접두사입니다. 키워드가 보이면 “GitHub 후보를 좀 더 자세히 검사할 가치가 있다”는 뜻입니다. 접두사 하나가 보였다고 바로 유효한 토큰으로 판정하지는 않습니다. 이어지는 정규식이 허용하는 형태를 추출하고, 그 뒤에 검증 여부를 따로 결정합니다. (출처: [GitHub v2 탐지기](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/detectors/github/v2/github.go#L71-L119))

키워드 선별은 탐지기뿐 아니라 입력 구간도 좁힙니다. 기본 span 계산은 키워드 주변 반경 512바이트에서 시작하며, 탐지기가 여러 부분으로 된 자격 증명이나 다른 최대 크기를 선언하면 이를 반영합니다. 인접하거나 겹치는 구간은 합칩니다. 엔진의 `detectChunk()`는 이 선별된 구간을 `FromData()`에 넘깁니다. 전체 파일에 모든 정규식을 반복 적용하는 부담을 줄이려는 설계입니다. 이 설명은 코드의 처리 구조이며 속도 향상 비율을 측정한 결과는 아닙니다. (출처: [검사 span 계산](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/ahocorasick/ahocorasickcore.go#L159-L189) · [선별된 구간의 탐지 호출](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1243-L1298))

아래는 실제 코드를 그대로 옮긴 것이 아니라, 핵심 순서를 드러내도록 다시 쓴 **설명용 의사코드**입니다.

```text
입력: 출처 정보가 붙은 데이터 조각
각 깊이의 디코딩 결과에 대해:
    키워드에 맞는 탐지기와 검사 구간을 고른다
    여러 탐지기가 걸리면 겹치는 후보의 검증 경로를 조율한다
    각 탐지기는 구간에서 서비스별 후보를 추출한다
    검증 설정과 캐시에 따라 검증 정보를 얻는다
    후보에 원문 위치와 디코더 정보를 붙인다
    결과 필터와 중복 제거를 거쳐 출력한다
출력: 위치·유형·검증 정보가 포함된 발견 결과
```

근거: [scannerWorker](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L933-L994) · [다중 탐지기 overlap 처리](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1088-L1197) · [선별된 구간의 탐지 호출](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1243-L1298) · [결과 필터와 중복 제거](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1468-L1542). 실제 구현은 채널과 여러 worker로 나뉘어 동시 처리되므로 위 의사코드는 순차 실행 코드가 아닙니다.

## 작동 원리 4: 검증은 서비스 경계를 넘는 선택입니다

검증 가능 여부는 한 군데에서만 결정되지 않습니다. 공통 `Verify`가 꺼져 있으면 `shouldVerifyChunk()`는 false를 반환합니다. 그다음에는 탐지기별 override를 확인하고, 해당 값이 없으면 소스의 `SourceVerify`를 따릅니다. CLI의 `--no-verification`은 공통 검증 설정을 끄는 옵션입니다. (출처: [공통 검증 설정](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/main.go#L663-L686) · [검증 설정 우선순위](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L997-L1030))

GitHub v2 탐지기의 `FromData()`를 보면 이 차이가 선명합니다. 먼저 정규식으로 토큰 형태를 추출해 `Result`를 만들고, `verify`가 true일 때만 `VerifyGithub()`을 호출합니다. 이 메서드는 후보를 인증 헤더에 넣어 설정된 endpoint의 `/user`에 GET 요청을 만듭니다. 2xx 응답과 사용자 정보 JSON 해석이 성공하는 경로에서 `Verified=true`를 반환합니다. 사용자 정보와 일부 응답 헤더는 부가 데이터로 이어질 수 있습니다. (출처: [GitHub v2 탐지기](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/detectors/github/v2/github.go#L71-L119) · [GitHub 인증 요청과 반환 조건](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/detectors/github/v1/github_old.go#L151-L218))

따라서 “발견된 값이 유효하다”는 판단은 서비스별 검증 로직의 조건을 충족했다는 의미로 읽어야 합니다. 모든 자원에 접근할 수 있는지, 어떤 피해가 가능한지까지 이 한 번의 경로가 증명하지는 않습니다. README가 소개하는 별도 credential analysis 기능과 여기서 확인한 탐지기의 유효성 확인을 같은 작업으로 묶지 않는 편이 정확합니다. (출처: [README의 기능 설명](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/README.md#L39-L57) · [GitHub 인증 요청과 반환 조건](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/detectors/github/v1/github_old.go#L151-L218))

### 두 탐지기가 비슷한 값을 잡으면 어떻게 하나요?

여러 탐지기가 같은 디코딩 데이터에 걸리면, 기본 경로는 먼저 검증을 끈 채 후보를 추출합니다. 이후 서로 다른 탐지기가 같거나 유사한 비밀 값을 잡았는지 비교합니다. 겹침으로 판단한 경우에는 검증을 건너뛰었다는 정보와 overlap 오류를 결과에 붙이는 분기가 있습니다. 모든 키워드 중복을 즉시 비밀 값 중복으로 보는 것이 아니라, 후보 추출 뒤 값을 비교하는 단계가 더 있는 것입니다. (출처: [다중 탐지기 overlap 처리](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1088-L1197))

이 장치는 엉뚱한 서비스의 검증 경로로 같은 비밀 값이 전달되는 상황을 막기 위한 경계로 읽을 수 있습니다. `--allow-verification-overlap`은 이 기본 동작에 관여합니다. 단순히 더 많은 결과를 보여 주는 출력 옵션으로 설명하면 안 됩니다. 이번 리뷰에서는 이 경로를 코드로 읽었으며 실제 요청을 보내 효과를 시험하지 않았습니다. (출처: [다중 탐지기 overlap 처리](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1088-L1197) · [디코딩과 overlap 옵션](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/main.go#L71-L77))

### 검증 캐시와 결과 중복 제거는 다릅니다

검증 캐시는 외부 검증 정보를 다시 쓸 수 있는지 확인합니다. 캐시가 활성화된 일반 경로는 먼저 `verify=false`로 후보를 찾고 결과 키를 조회합니다. 전부 적중하면 저장된 검증 정보를 복사해 반환합니다. `ResultVerifier`를 구현한 탐지기는 놓친 후보만 검증하는 별도 경로를 쓰고, 그 외에는 검증을 켠 `FromData()` 호출로 넘어갈 수 있습니다. 캐시에 넣는 복사본에서는 `ClearSecrets()`로 비밀 값 필드를 지웁니다. (출처: [검증 캐시 분기와 저장](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/verificationcache/verification_cache.go#L61-L163))

반면 notifier의 중복 제거는 **이미 발견한 결과를 같은 위치에서 다시 출력할지**를 판단합니다. 그 키에는 작업, 탐지기, 비밀 값과 출처 메타데이터가 반영됩니다. 같은 키가 다른 파일에 등장한 경우까지 하나로 지워버리는 구조가 아닙니다. 디코더가 달라 같은 위치를 재발견하거나 데이터 조각이 겹쳐 같은 결과를 만들 때의 중복을 줄입니다. 외부 요청 절약과 출력 중복 제거는 목적도 시점도 다릅니다. (출처: [결과 필터와 중복 제거](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1468-L1542))

## 작동 원리 5: 결과 필터를 통과해야 화면에 보입니다

발견 후보는 원래 파일의 줄 번호·링크와 연결됩니다. 지원 소스에서는 줄 위치를 계산하며, `trufflehog:ignore` 주석이 있는 줄은 `--no-ignore-tag` 설정에 따라 결과를 내보내지 않을 수 있습니다. 미검증 결과에는 단어 목록 기반 오탐 판별이 붙고, 다른 옵션에 따라 entropy나 탐지기별 정리 로직도 관여합니다. 따라서 후보 추출 개수와 최종 출력 개수는 같은 지표가 아닙니다. (출처: [출처 위치와 무시 태그 처리](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1407-L1448) · [후보 필터](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1363-L1402))

![검증 성공, 검증 정보의 오류, 나머지 미검증 후보가 서로 다른 출력 범주로 나뉘는 그림]({{ '/img/reviews/2026/trufflehog-review/result-categories.svg' | relative_url }})

notifier가 사용하는 주요 결과 범주입니다. unknown에는 overlap처럼 검증을 막은 오류도 들어갈 수 있습니다. 리뷰어 작성, 분석 커밋 기준. [결과 필터와 중복 제거](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1468-L1542)
{: .caption}

| 범주 | 구현에서 읽을 수 있는 뜻 | 확대해서 해석하면 안 되는 것 |
| --- | --- | --- |
| `verified` | 탐지기가 검증 성공 상태를 부여한 결과입니다. | 모든 권한·접근 범위를 조사했다는 뜻은 아닙니다. |
| `unknown` | 검증 성공이 아니며 검증 오류 정보가 있는 결과입니다. | 전부 무효이거나 전부 원격 서버 장애라는 뜻은 아닙니다. |
| `unverified` | 검증 성공이 아니며 위 오류 분류에도 들어가지 않은 후보입니다. | 무해하다는 판정이 아닙니다. 검증을 끈 경우도 구분해서 봐야 합니다. |

위 표는 notifier의 기본 분기 설명입니다. 단어 목록 오탐이나 추가 필터로 그 전에 제외될 수 있고, `filtered_unverified` 같은 별도 출력 옵션도 있습니다. `--results=verified`는 이 중 어떤 결과를 보여 줄지 고르는 옵션입니다. **검증을 수행할지 정하는 `--no-verification`과는 다릅니다.** 검증을 꺼놓고 verified만 출력하도록 하면 결과가 보이지 않는다고 해서 검사 대상에 키 형태가 없었다고 말할 수 없습니다. (출처: [검증·결과 옵션 정의](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/main.go#L60-L74) · [결과 필터와 중복 제거](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/engine/engine.go#L1468-L1542))

출력기는 또 다른 경계입니다. JSON 출력에는 `Verified`, `VerificationError`, `VerificationFromCache`, `SourceMetadata`뿐 아니라 `Raw`, `RawV2`, `SecretParts`도 포함됩니다. `Redacted`라는 필드가 별도로 있다는 이유로 JSON 전체가 마스킹된다고 기대하면 안 됩니다. 검사 결과를 로그나 이슈에 첨부할 때에도 결과 파일 자체가 인증 정보를 담을 수 있다는 점이 구현에서 확인됩니다. (출처: [JSON 출력 필드](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/pkg/output/json.go#L23-L87))

SARIF는 코드 분석 결과 교환 형식입니다. 이 출력기는 스캔 전체 결과를 메모리에 모아 마지막에 하나의 JSON 문서를 쓰며, README도 발견 결과가 아주 많으면 그에 비례해 메모리를 사용한다고 설명합니다. 한 결과씩 내보내는 JSON 출력과 달리, SARIF는 전체 스캔이 끝난 뒤 문서를 완성합니다. (출처: [README의 SARIF 안내](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/README.md#L236-L236))

## 설치와 사용: 같은 문서의 출발점

고정 README가 안내하는 macOS 설치와 Git 검사 예시는 다음과 같습니다. 실행해서 얻은 로그나 결과는 이 리뷰에 없습니다.

```bash
brew install trufflehog
trufflehog git https://github.com/trufflesecurity/test_keys --results=verified
```

첫 줄은 Homebrew 설치, 둘째 줄은 프로젝트가 문서 예시로 사용하는 저장소를 Git 소스로 검사하고 verified 결과만 출력하는 명령입니다. 버전이 없는 설치 명령이므로 이 글의 분석 커밋을 그대로 재현하는 절차와는 구분해야 합니다. 실제 업무에서는 검사 권한이 있는 대상과 검증 요청 범위를 정한 뒤 옵션을 선택해야 합니다. (출처: [README 설치](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/README.md#L79-L83) · [README Git 예시](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/README.md#L184-L190))

JSON을 원하면 README의 같은 예시에 `--json`이 추가됩니다. 검증을 하지 않는 선택지는 CLI에 `--no-verification`으로 정의되어 있습니다. CLI의 `--fail`은 결과가 발견되면 종료 코드 183을 사용하는 옵션이므로, CI에서 쓸 때는 “아무 출력이 있었는가”와 “프로세스가 어떤 종료 코드를 반환했는가”도 별개로 보아야 합니다. (출처: [검증·결과 옵션 정의](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/main.go#L60-L74) · [실패 종료 코드 옵션](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/main.go#L82-L82))

## 지원 범위와 라이선스에서 확인한 점

이 레포의 루트 `LICENSE`는 GNU Affero General Public License 버전 3 본문입니다. 여기의 의사코드와 두 도식은 원본 소스·이미지를 복제한 산출물이 아니라 고정 코드를 읽고 설명을 위해 다시 작성한 자료입니다. 프로그램을 변경하거나 배포할 때의 이용 조건은 이 고정 라이선스 본문을 별도로 확인해야 합니다. (출처: [루트 라이선스](https://github.com/trufflesecurity/trufflehog/blob/f0e85943d890fd2dd7752fa050cad4749bf4a954/LICENSE#L1-L12))

README의 광범위한 커넥터와 탐지기 지원은 프로젝트가 제공하는 기능 목록입니다. 이 글에서는 모든 서비스의 요청·인증 방식, 압축파일·바이너리 처리, credential analysis 모듈, Enterprise 제품을 전부 검토하지 않았습니다. 특히 어떤 후보가 unverified로 남는 이유는 탐지기마다 다를 수 있으므로 GitHub의 예를 모든 서비스에 그대로 적용하지 않았습니다.

이번에 확인한 경계는 분명합니다. 데이터가 들어오지 않은 장소는 검사되지 않으며, 지원 키워드와 후보 추출 규칙에 걸리지 않은 값은 그 경로의 결과가 되지 않습니다. 검증 설정과 캐시, 무시 정책·결과 필터까지 지나야 사용자에게 보입니다. 이 사실만으로 미탐률이나 실제 운영 안전성을 수치로 추정하지는 않았습니다.

## 마치며

TruffleHog에서 배울 부분은 정규식의 개수보다, 발견 후보가 판단 가능한 결과가 되기까지의 연결입니다. 소스는 데이터와 위치를 함께 넘기고, 디코더는 표현을 풀며, 키워드 선별은 검사 범위를 좁힙니다. 탐지기는 서비스별 후보를 추출하고 필요할 때 외부 검증 경계를 넘습니다. 그 뒤에도 위치 복원·필터·중복 제거·출력이라는 단계가 남습니다.

이 흐름을 알면 결과를 읽는 기준도 구체적이 됩니다. 어떤 대상을 어디까지 읽었는지, 검증이 수행됐는지, 오류 때문에 판단을 못 한 것인지, 출력 필터로 보이지 않는지를 나눠볼 수 있습니다. 비밀처럼 생긴 문자열을 찾는 일과 그 결과의 의미를 해석하는 일이 어떻게 이어지는지 보여 주는 구현입니다.
