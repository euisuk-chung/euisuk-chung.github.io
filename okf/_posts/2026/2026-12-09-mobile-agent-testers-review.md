---
type: "Repo Review"
title: "[Repo Review] mobile-agent-testers — 기기별 앱 탐색이 회귀 테스트가 되기까지"
description: "모바일 QA 에이전트의 페르소나가 CI 작업으로 나뉘고 화면 증거와 보고서를 거쳐 Android 회귀 테스트로 이어지는 과정을 살펴봅니다."
date: "2026-12-09"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Tools"
  - "Claude"
  - "Anthropic"
resource: "https://github.com/pierridotite/mobile-agent-testers/tree/305b6f0451c635e3b4dbe044df8557576e9b668a"
generated:
  by: "process:blog-review"
  at: "2026-12-09T06:02:58+09:00"
sources:
  - id: "pierridotite/mobile-agent-testers@305b6f0451c635e3b4dbe044df8557576e9b668a"
    resource: "https://github.com/pierridotite/mobile-agent-testers/tree/305b6f0451c635e3b4dbe044df8557576e9b668a"
    title: "mobile-agent-testers"
    author: "Pierre Raffalli"
status: "stable"
year: "2026"
analyzed_at: "2026-12-09T06:02:58+09:00"
source_id: "pierridotite/mobile-agent-testers"
source_revision: "305b6f0451c635e3b4dbe044df8557576e9b668a"
source_type: "repo"
source_url: "https://github.com/pierridotite/mobile-agent-testers/tree/305b6f0451c635e3b4dbe044df8557576e9b668a"
visual_sources:
  - path: "/img/reviews/2026/mobile-agent-testers-review/flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L97-L126"
    caption: "페르소나 매트릭스에서 보고서와 Android 회귀 검사까지. 리뷰어 작성, 분석 커밋 기준."
---

## 앱의 확인 버튼이 화면 아래로 밀려난다면

LocalSend에서 문자 메시지를 보내는 화면이 작은 iPhone SE에서는 달랐습니다. 저장소가 공개한 실행 기록에 따르면, 스웨덴어와 가장 큰 접근성 글자 크기를 적용했을 때 입력칸과 ‘확인’ 버튼에 닿을 수 없었습니다. 이 문제는 그 실행에서 20개 기기 환경 중 하나에서만 보고됐고, 작성자가 스크린샷으로 확인했습니다. 앱을 시작하고 메시지를 보낸다는 같은 목표도 화면 크기와 언어, 글자 설정에 따라 서로 다른 사용 경험이 됩니다. (출처: [LocalSend 실행 조건과 집계](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/runs/localsend-20.md#L1-L14) · [Sven의 기기와 설정](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/runs/localsend-20.md#L48-L56) · [확인한 차단 이슈](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/runs/localsend-20.md#L79-L85))

**mobile-agent-testers**는 자체 앱의 QA를 위해 언어와 기기 설정이 다른 테스트 환경을 만들고, 각각의 목표를 따라 앱을 탐색하는 Claude Code 에이전트를 배치하는 GitHub Actions 템플릿입니다. 페르소나는 가상의 사용자와 기기 조건을 함께 담은 프로필입니다. 에이전트는 화면과 UI 요소를 읽고 다음 행동을 정하며, 화면 번호가 붙은 보고서를 작성합니다. Android에서는 탐색 경로를 별도로 저장하고, 사람이 화면의 기대 조건을 붙여 재생할 수 있습니다. 리뷰는 고정 커밋의 워크플로와 소스, 공개 결과 문서를 정적으로 분석했습니다. (출처: [프로젝트 소개](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/README.md#L28-L36) · [기본 탐색 지시와 보고 형식](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/AGENT_BRIEF.md#L31-L63) · [Android 재생 설명](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/replay.md#L1-L16))

## CI에서 기기를 나누고 로컬에서 결과를 모읍니다

![워크플로가 페르소나마다 기기와 목표를 설정하고 화면 증거를 수집한 뒤, 로컬 보고서와 Android 지도 및 선택적 재생으로 연결하는 흐름]({{ '/img/reviews/2026/mobile-agent-testers-review/flow.svg' | relative_url }})

페르소나 매트릭스와 화면 증거가 로컬 보고서, Android 화면 지도, 선택적 재생으로 이어지는 흐름입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [워크플로 계획](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L97-L126) · [Android 기록과 선택적 재생](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/android/run_agent.sh#L164-L190) · [로컬 수집](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/collect.sh#L33-L40) · [지도에서 검사 추가](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/dashboard.md#L64-L78))
{: .caption}

| 위치 | 읽는 입력과 만드는 출력 |
| --- | --- |
| `.github/workflows/agent-testers.yml`, `scripts/matrix.py` | 요청한 페르소나 ID를 플랫폼별 CI 작업 목록으로 바꿉니다. |
| `personas.json`, `AGENT_BRIEF.md` | 언어·기기 설정과 사용자 목표, 탐색 절차와 보고서 형식을 정의합니다. |
| `scripts/android/`, `scripts/ios/`, `scripts/web/` | 플랫폼별 조작·화면 관찰 도구를 제공합니다. |
| `scripts/collect.sh`, `scripts/summarize.py` | 각 작업의 산출물을 로컬에서 풀고 이슈 목록을 모읍니다. |
| `scripts/dashboard.py`, `dashboard/`, `scripts/ecr_trace.py`, `scripts/ecr_replay.py` | Android 화면과 행동을 묶어 보여주고, 기록된 경로를 재생 검사에 사용합니다. |

빌드와 탐색의 실행 단위가 다릅니다. Android와 iOS 빌드 작업에서 플랫폼별 산출물을 준비하면, 각 페르소나 작업이 같은 플랫폼의 산출물을 내려받아 독립적으로 실행합니다. Android는 Ubuntu의 에뮬레이터, iOS는 macOS의 Simulator를 사용합니다. 웹은 별도의 Playwright 모바일 프로필 경로로 대상 URL을 열고 네이티브 빌드에 의존하지 않습니다. `max-parallel`은 Android 10, iOS 5, 웹 10으로 설정돼 있어, 페르소나 20개를 골라도 모든 작업이 같은 순간에 실행되지는 않습니다. (출처: [Android 빌드 산출물](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L173-L182) · [iOS 빌드 산출물](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L224-L235) · [Android 작업](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L246-L263) · [iOS 작업](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L383-L408) · [웹 작업](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L488-L507))

## 페르소나에서 실제 잡까지

`plan`은 각 플랫폼에 같은 `matrix.py`를 호출하고 결과를 GitHub Actions의 작업 출력에 기록합니다. 스크립트는 `all`이면 해당 플랫폼의 프로필 전체를 선택하고, `none`이나 빈 입력이면 빈 목록을 만듭니다. 지정한 ID가 없거나 다른 플랫폼 소속이면 계획 단계에서 오류를 냅니다. 선택한 프로필에서는 Android의 API 수준과 글자 배율, iOS의 Simulator 모델과 텍스트 크기, 웹의 모바일 브라우저 프로필처럼 플랫폼이 실제로 읽는 설정을 행에 넣습니다. (출처: [매트릭스 출력 전달](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L97-L126) · [페르소나 필터와 검증](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/matrix.py#L10-L30) · [플랫폼별 행 생성](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/matrix.py#L52-L64))

예를 들어 `grace`에는 Pixel 7, API 34, 글자 배율 2.0과 고대비 옵션이 들어 있습니다. CI는 이 값을 에뮬레이터와 실행 스크립트에 전달합니다. 같은 페르소나에 적힌 ‘확대 없이 한 가지 과제를 끝내기’는 에이전트가 읽는 목표입니다. 기기의 글자 배율은 실행 환경에서 적용하고, 어떤 화면을 읽고 어떤 버튼을 눌러 과제를 끝낼지는 에이전트가 정합니다. 아래는 이 분리를 보여주는 의사코드입니다. (출처: [Grace 프로필 원문](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/personas.json#L38-L45) · [에뮬레이터에 전달되는 설정](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L325-L364) · [기기 설정과 에이전트 입력](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/android/run_agent.sh#L30-L43) · [탐색 에이전트 시작](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/android/run_agent.sh#L164-L174))

```text
입력  android_personas = "grace"
계획  personas.json에서 grace 선택 → Android 매트릭스 1행 생성
환경  Pixel 7 / API 34 / 글자 배율 2.0 / 고대비 옵션
목표  해당 페르소나와 brief를 읽고 화면을 확인하며 과제 수행
출력  결과 폴더에 화면 증거, report.md, findings.json 저장
```

## 화면과 모델 실행 상태는 별도 증거입니다

기본 brief는 행동 뒤마다 번호가 붙은 스크린샷을 보고 다음 행동을 고르도록 합니다. 화면에 잘린 글자, 키보드에 가린 버튼, 번역 누락 같은 문제는 UI 요소 목록만 보면 놓치기 쉽습니다. Android의 `screen.py`는 실제 크기의 절반으로 PNG를 저장하고 UIAutomator가 덤프한 XML도 남깁니다. UI 요소 목록, 접근성 점검 결과, 관찰 사이에 쌓인 일부 앱 오류가 에이전트 판단에 들어갑니다. 접근성 점검은 라벨 없는 조작 요소와 저장소가 정한 터치 목표 크기 기준을 표시하며, brief는 스크린샷에서 다시 확인하도록 요구합니다. (출처: [화면 관찰과 점검 지시](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/AGENT_BRIEF.md#L31-L52) · [PNG·XML·로그 기록](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/android/screen.py#L42-L85) · [접근성 점검 범위](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/a11y.py#L1-L27))

보고서 `report.md`에는 관찰 화면 번호와 재현 단계, 실제·기대 결과, 심각도를 남깁니다. `findings.json`에는 이슈 제목과 화면 등 집계용 정보를 담습니다. 모델 실행의 상태는 또 다른 파일에서 판단합니다. Android 실행기는 Claude Code의 표준 출력과 오류를 구분해 저장하고, `agent_status.py`가 실행 완료, 턴 소진, 유효한 출력 없음 등을 분류해 Actions 요약에 알립니다. `finished`는 에이전트 응답이 성공으로 끝났다는 기록입니다. 이슈의 사실 여부는 화면 증거로, 조사하지 못한 구간은 실행 상태와 개별 보고서로 확인해야 합니다. (출처: [결과 파일 계약](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/AGENT_BRIEF.md#L54-L63) · [모델 출력 보존](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/android/run_agent.sh#L164-L176) · [에이전트 상태 판정](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/agent_status.py#L51-L85) · [Actions 요약](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/agent_status.py#L96-L114))

CI는 보고서와 화면 증거를 묶은 결과를 암호화해 올립니다. 로컬의 `collect.sh`는 산출물을 내려받아 복호화한 뒤 `summarize.py`로 `SUMMARY.md`를 만듭니다. 기본 집계는 제목을 소문자로 바꿔 같은 제목끼리 묶습니다. 제목이 다른 두 보고가 같은 원인에서 나왔다면 별도 그룹으로 남을 수 있습니다. 선택적으로 Claude가 그룹화에 관여할 수 있지만, 실행 문서의 LocalSend 결과에서 103개 보고를 46개 문제로 정리한 작업은 작성자의 수작업입니다. (출처: [결과 암호화와 업로드](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/.github/workflows/agent-testers.yml#L371-L381) · [로컬 요약 생성](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/collect.sh#L13-L40) · [제목 기준 및 선택적 그룹화](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/summarize.py#L206-L251) · [LocalSend 정리 방법](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/runs/localsend-20.md#L59-L67))

## 탐색 경로를 Android 회귀 검사로 옮기는 기준

Android의 `adb` 래퍼는 입력 동작을 기록합니다. `ecr_trace.py`는 행동 로그와 화면 트리를 읽어 탐색을 `trace.json`의 단계로 바꿉니다. 탭 대상은 유효한 UI 이름을 먼저 찾고, 다음은 리소스 ID를 시도합니다. 둘로 식별하기 어려우면 화면 너비·높이에 대한 상대 좌표를 남깁니다. 버튼이 이동해도 이름이나 ID가 같으면 다시 찾을 수 있지만, 상대 좌표에 의존한 단계는 화면 크기나 배치가 달라질 때 다른 곳을 누를 수 있습니다. 입력한 문자열은 트레이스에 `TEXT_1` 같은 파라미터로 남고 원문 값은 `trace.params.json`에 따로 기록합니다. (출처: [행동 로그와 트레이스 구조](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/replay.md#L3-L10) · [탭 대상 선택](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/ecr_trace.py#L98-L148) · [입력 파라미터 정의](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/ecr_trace.py#L285-L305) · [두 결과 파일 저장](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/ecr_trace.py#L430-L453))

화면 지도는 트레이스, 스크린샷, XML, 발견 목록을 불러옵니다. 충분한 리소스 ID가 있으면 UI 토큰의 유사도를, ID가 부족하면 텍스트를 뺀 요소 트리의 레이아웃 유사도를 우선 사용합니다. 예컨대 같은 템플릿으로 만들어진 서로 다른 설정 화면이 한 카드로 묶일 수 있습니다. 지도는 화면들을 따라간 경로와 실제 탭 위치를 비교하는 데 도움이 되며, 카드 수를 곧바로 앱의 화면 수로 해석하기는 어렵습니다. (출처: [지도 입력](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/dashboard.py#L278-L320) · [화면 비교와 그룹화](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/dashboard.py#L129-L199) · [카드·경로·탭 위치 표시와 한계](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/dashboard.md#L51-L60) · [지도 한계](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/dashboard.md#L88-L93))

탐색 경로의 단계는 처음에는 `checkpoints`가 비어 있습니다. 저장소의 대시보드에서는 예를 들어 ‘이전 동작 뒤 특정 이름의 버튼이 표시된다’ 같은 검사를 선택한 화면에 붙일 수 있습니다. 이 검사는 그 화면으로 이어진 단계에 저장됩니다. 서버는 검사 외의 단계 데이터가 달라지면 저장을 거부하며, 첫 저장 때 탐색 상태를 `trace.explored.json`에 보존합니다. 이 방식은 버튼을 찾아 누를 수 있다는 사실과, 사용자가 기대한 UI 상태가 나타났다는 사실을 따로 확인할 수 있게 합니다. (출처: [단계와 빈 검사 목록 생성](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/ecr_trace.py#L285-L297) · [검사 대상과 편집 방법](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/dashboard.md#L64-L78) · [편집된 트레이스 검증 및 저장](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/dashboard.py#L460-L481))

`replay_path`를 켜면 Android에서 에이전트가 끝난 다음 같은 기기에서 경로를 재생합니다. `ecr_replay.py`는 Explore-Compile-Replay로 트레이스 검사, Maestro 플로우 컴파일, 재생을 순서대로 요청합니다. 트레이스가 유효하지 않거나 컴파일이 실패하면 재생까지 가지 않고 그 상태를 남깁니다. 재생 단계에 도달한 경우 결과는 `replay.json`에서 확인할 수 있습니다. 현재 워크플로에서 이 선택 기능의 재생 실패는 잡 실패로 연결되지 않으므로, 이를 CI 회귀 판정 기준으로 삼으려면 재생 결과를 별도로 확인해야 합니다. (출처: [후속 재생 호출](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/android/run_agent.sh#L184-L190) · [검사·컴파일·재생](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/ecr_replay.py#L118-L164) · [결과 기록](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/scripts/ecr_replay.py#L175-L196))

## 문서에 나온 사용 방식과 검증 범위

README의 기본 실행 대상은 Expo로 만든 Tiny Todo 데모입니다. 자체 앱을 테스트할 때는 같은 워크플로에 `source_repo`와 `ref`, 앱 식별자, Android·iOS 페르소나 목록을 입력합니다. 빌드 자동 감지 경로를 사용하거나 플랫폼별로 이미 만들어 둔 앱 산출물을 지정할 수 있습니다. 프로젝트가 설명하는 시작 절차는 템플릿 저장소 준비, 모델 인증 및 결과 암호화 키 설정, 워크플로 시작, 실행 결과 로컬 수집 순서입니다. (출처: [데모 패키지](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/demo-app/package.json#L1-L14) · [시작 및 자체 앱 예시](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/README.md#L38-L56) · [빌드와 워크플로 입력](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/configuration.md#L10-L28))

재생·화면 지도는 분석한 커밋에서 실험적 Android 기능입니다. 보고서가 잘 작성돼도 에이전트가 탐색하지 않은 경로와 누락한 행동은 남습니다. 저장소는 LocalSend에서 에이전트의 8단계 경로 한 건이 끝까지 재생됐다고 보고하는 한편, 다른 경로가 요소를 다시 찾지 못하고 중지한 사례도 남겼습니다. 이 결과에는 일반화할 수 있는 재생 성공률이 제시되지 않았습니다. (출처: [실제 앱과 데모의 재생 기록 및 한계](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/replay.md#L77-L92))

LocalSend의 20개 환경과 14개 언어 실험은 빌드 포함 최종 보고까지 69분, 모델 사용 비용 총 4.62달러로 저자 문서에 기록돼 있습니다. 46개 문제 중 일부만 스크린샷 직접 검토 표시가 있습니다. 4.62달러는 해당 실행의 모델 사용량이므로 사설 레포나 다른 모델의 총비용을 뜻하지 않습니다. 또한 한 실행의 결과로 에이전트 기반 QA의 정확도나 전체 기능 점검률을 추정할 수 없습니다. 저장소는 MIT 라이선스입니다. (출처: [실행 조건·수치](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/runs/localsend-20.md#L1-L21) · [검토 표시의 의미](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/runs/localsend-20.md#L59-L69) · [라이선스](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/LICENSE#L1-L13))

## 탐색 결과를 다시 확인할 수 있게 남깁니다

이 저장소의 QA 흐름은 기기 조건과 사용자 목표에서 출발해, 발견 사항에 화면 번호를 붙이고, Android에서는 일부 탐색을 재생 가능한 단계로 남깁니다. 단계에 기대 조건을 추가하면 다음 실행에서 버튼이 표시되는지처럼 구체적인 상태를 확인할 수 있습니다. 이 리뷰의 범위는 기본 워크플로, 화면 관찰과 결과 집계, Android 대시보드와 기본 재생입니다. 자동 지도 탐색과 경로 수리의 세부 알고리즘, 외부 ECR 어댑터 구현, 플랫폼별 빌드 호환성은 확인 범위 밖이며 대상 코드는 실행하지 않았습니다. (출처: [기본 탐색과 산출물](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/AGENT_BRIEF.md#L44-L63) · [검사 저장과 재생](https://github.com/pierridotite/mobile-agent-testers/blob/305b6f0451c635e3b4dbe044df8557576e9b668a/docs/dashboard.md#L64-L78))
