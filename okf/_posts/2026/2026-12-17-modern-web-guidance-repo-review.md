---
type: "Repo Review"
title: "[Repo Review] Modern Web Guidance — 모달 바깥을 클릭했을 때만 닫아 주세요"
description: "Modern Web Guidance가 코딩 에이전트의 검색을 안내하는 과정과 대화상자 바깥 클릭을 판정하는 두 가이드의 차이를 살펴봅니다."
date: "2026-12-17"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Google"
  - "Tools"
resource: "https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0"
generated:
  by: "process:blog-review"
  at: "2026-12-17T06:01:43+09:00"
sources:
  - id: "github:googlechrome/modern-web-guidance"
    resource: "https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0"
    title: "Modern Web Guidance"
status: "stable"
year: "2026"
analyzed_at: "2026-12-17T06:01:43+09:00"
source_id: "googlechrome/modern-web-guidance"
source_revision: "f86bda736bdb4cf7391e097b74adb0c2c8b700d0"
source_title: "Modern Web Guidance"
source_type: "repo"
source_url: "https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0"
visual_sources:
  - path: "/img/reviews/2026/modern-web-guidance-repo-review/dialog.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L149-L165"
    caption: "에이전트의 가이드 조회 순서와 대화상자에서 포인터를 누르고 뗀 위치에 따른 분기입니다."
---

## 바깥에서 손을 뗐으면 창을 닫아도 될까요?

화면에 뜬 안내 창에서 문장을 복사하려고 마우스로 긁었습니다. 마지막 글자까지 선택하려다 창 바깥으로 살짝 나가서 손을 뗐습니다. 이때 창이 닫힌다면 꽤 당황스러울 겁니다.

그런데 코딩 에이전트에 전달한 요구 사항은 딱 한 줄이었습니다.

> 모달 바깥을 클릭하면 닫히게 해 주세요.

다시 읽어 보니 ‘바깥을 클릭했다’와 ‘바깥에서 손을 뗐다’ 사이에 차이가 있습니다. GoogleChrome의 **Modern Web Guidance**에서 같은 기능을 다루는 가이드 두 개를 나란히 읽다가 눈에 들어온 부분입니다. 한쪽은 클릭한 위치를 확인하고, 다른 쪽은 누르기 시작한 위치까지 기억합니다. (출처: [바깥 클릭 가이드](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-behaviors/light-dismiss-a-dialog.md#L61-L89) · [대화상자 가이드](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L149-L165))

## 코드를 쓰기 전에 무슨 가이드를 읽을까

Modern Web Guidance는 코딩 에이전트가 웹 기능을 구현하기 전에 관련 가이드를 찾아 읽고, 작업을 마칠 때 브라우저 지원 범위와 대체 동작까지 점검하도록 만든 스킬 모음입니다. Chrome, Edge, Firefox, MDN 팀과 웹 개발 커뮤니티가 함께 관리한다고 소개합니다. (출처: [프로젝트 소개](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md#L5-L11) · [스킬 작업 순서](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md#L9-L47))

대화상자만 해도 사용자가 뒤쪽 페이지를 계속 조작할 수 있어야 하는지에 따라 출발점이 달라집니다. 결제 확인처럼 다른 작업을 잠시 막는 창은 모달로 엽니다. 반면 페이지 안의 단어를 찾는 검색 창은 열린 동안에도 본문을 읽고 조작할 수 있어야 합니다. 가이드는 이 두 경우를 나눈 다음에야 어떤 HTML 요소와 속성을 쓸지 설명합니다. (출처: [Dialog의 선택 기준](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L5-L15) · [찾기 창 예제](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L50-L65))

## 저장소에서 읽을 수 있는 범위

[분석한 커밋](https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0)은 `f86bda736bdb4cf7391e097b74adb0c2c8b700d0`입니다. 기여 안내에는 이 저장소가 배포용이며 개발 작업은 별도의 `modern-web-guidance-src`에서 진행된다고 적혀 있습니다. 실제로 `package.json`의 명령어 진입점은 `skills/modern-web-guidance/modern-web.mjs`인데, 이 커밋의 해당 디렉터리에는 `SKILL.md`와 `guides/`만 들어 있습니다. (출처: [기여 안내](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/CONTRIBUTING.md#L3-L9) · [패키지 설정](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/package.json#L24-L33) · [배포 디렉터리](https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance))

| 위치 | 여기서 확인할 수 있는 것 |
| --- | --- |
| [Codex 플러그인 설정](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/.codex-plugin/plugin.json#L1-L19) | 에이전트가 스킬을 찾는 경로 `./skills/` |
| [웹 개발 스킬](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md#L1-L29) | 작업 범위, 검색어 작성법, 결과가 부실할 때의 다음 선택 |
| [웹 가이드 모음](https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides) | 17개 디렉터리의 Markdown 217개. 기능별 구현과 대체 코드 |
| [확장 프로그램 스킬](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/chrome-extensions/SKILL.md#L1-L8) | Chrome 확장 프로그램 개발용 별도 지침 |

README는 검색에 문장 의미를 비교하는 임베딩 모델과 검색어가 문서에 얼마나 잘 맞는지 점수를 매기는 BM25를 로컬에서 쓴다고 설명합니다. 두 점수를 어떤 비율로 합치는지, 어떤 가이드가 몇 위로 나오는지는 이 커밋에서 확인할 수 없습니다. 대신 에이전트가 **무엇을 물어보고, 어떤 설명을 골라, 그 안의 코드를 어떻게 적용할지**는 파일을 따라가며 확인할 수 있습니다. (출처: [How It Works](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md#L489-L497))

## 요청 한 줄에서 포인터 좌표까지

### 1. 검색어에서 먼저 덜어 내는 것

“React 설정 창에서 바깥을 클릭하면 닫아 줘.” 스킬에 적힌 예시를 보면 에이전트가 남기는 검색어는 `light dismiss dialog`입니다. 여기서 *light dismiss*는 별도 닫기 버튼을 누르지 않고 창 바깥을 눌러 닫는 동작입니다.

React라는 프레임워크 이름과 설정 화면이라는 제품 맥락은 검색어에서 빠집니다. 반대로 `dialog` 한 단어만 남기면 창을 열지, 닫을지, 애니메이션을 넣을지 알기 어렵습니다. 스킬은 한 번에 기능 하나를 영어 2~5단어로 표현하도록 합니다. 프레임워크별 처리는 가이드를 읽은 뒤에 돌아옵니다. 가령 컴포넌트 안에서 대화상자를 여러 번 사용한다면 각각 고유한 ID가 필요합니다. (출처: [검색어 예시](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md#L15-L23) · [프레임워크에 적용하기](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md#L71-L77))

### 2. 설명을 먼저 읽고 본문은 나중에 가져옵니다

`search`의 응답 형식은 가이드 식별자 `id`와 짧은 설명 `description`으로 이루어진 목록입니다. 설명을 읽고 적합한 항목을 고르는 일은 에이전트가 맡습니다. 아래는 스킬 문서의 분기를 정리한 **설명용 의사코드**입니다. (출처: [검색과 조회 절차](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md#L26-L39))

```text
후보 = search(기능을 나타내는 검색어)
설명이 맞는 후보가 없다면:
    구체적인 웹 요소 이름을 넣어 한 번 더 검색
    여전히 맞는 후보가 없다면:
        list로 범주와 그 안의 가이드 확인
조건에 맞는 ID가 있다면:
    retrieve(관련 기능과 공통 가이드의 ID 목록)
그 밖에는:
    관련 없는 가이드를 가져오지 않고 진행
```

README 목록에 있는 `light-dismiss-a-dialog`의 설명은 정확히 이 요청을 가리킵니다. 여기에 공통 가이드 `dialog`를 함께 읽으면 창에 이름을 붙이는 방법, 닫기 요청을 가로채야 하는 경우, 입력 중인 값이 남았을 때의 동작까지 보입니다. 두 문서는 이 글에서 직접 골라 비교했습니다. (출처: [기능별 설명](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md#L376) · [이름과 닫기 동작](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L97-L120))

![스킬의 검색과 가이드 조회 단계 아래에 창 밖에서 눌러 밖에서 뗀 경우와 안에서 눌러 밖에서 뗀 경우를 화살표로 비교한 도식]({{ '/img/reviews/2026/modern-web-guidance-repo-review/dialog.svg' | relative_url }})

가이드 조회 순서와 대화상자 대체 코드의 두 입력 사례입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [스킬](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md#L15-L39) · [포인터 판정](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L149-L165))
{: .caption}

### 3. 닫는 방법을 HTML에 적습니다

기능별 가이드는 `<dialog>`에 `closedby="any"`를 지정하고 스크립트에서 `showModal()`로 여는 예를 보여 줍니다. `closedby`를 지원하는 환경에서는 아래처럼 닫기 동작을 고를 수 있습니다. (출처: [속성값과 예제](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-behaviors/light-dismiss-a-dialog.md#L5-L42))

| 값 | 바깥 누르기 | Esc 등 닫기 요청 | 코드에서 직접 닫기 |
| --- | --- | --- | --- |
| `any` | 가능 | 가능 | 가능 |
| `closerequest` | 불가 | 가능 | 가능 |
| `none` | 불가 | 불가 | 가능 |

가이드가 설명하는 모달 기본 동작은 가운데 행입니다. 바깥 클릭을 허용해도 눈에 보이는 닫기 버튼은 남기고, 창 제목은 `aria-labelledby`로 연결하도록 권합니다. (출처: [접근성 지침](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-behaviors/light-dismiss-a-dialog.md#L44-L53))

### 4. 안쪽 여백과 바깥 배경을 구별합니다

브라우저에 `closedBy` 속성이 없을 때 두 가이드의 차이가 드러납니다. 기능별 가이드는 바깥 클릭이 요구 사항인 상황을 전제로 대체 코드를 제시합니다. 공통 가이드는 Esc와 닫기 버튼만으로 충분한 환경도 인정합니다. 따라서 먼저 정할 것은 지원 대상 브라우저 모두에서 바깥 클릭이 꼭 동작해야 하는지입니다. (출처: [기능별 대체 전략](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-behaviors/light-dismiss-a-dialog.md#L55-L67) · [공통 가이드의 조건](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L141-L152) · [프로젝트별 지원 정책](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md#L79-L83))

바깥 클릭이 꼭 필요하다고 해 보겠습니다. 기능별 예제는 `click` 이벤트를 받았을 때 클릭한 대상이 대화상자의 자식 요소라면 그대로 돌아갑니다. 여기서 대화상자 자체가 클릭 대상이라고 곧바로 닫으면 문제가 생깁니다. **어두운 배경을 눌러도, 창 안의 빈 여백을 눌러도 대상은 똑같이 대화상자일 수 있습니다.** 그래서 예제는 `getBoundingClientRect()`로 창의 사각형을 구한 다음 클릭 좌표가 그 안에 있으면 한 번 더 걸러 냅니다. (출처: [클릭 대상과 좌표 검사](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-behaviors/light-dismiss-a-dialog.md#L63-L89))

공통 가이드는 한 걸음 더 들어갑니다. 포인터를 눌렀을 때와 뗐을 때의 위치를 따로 봅니다. 아래는 공통 가이드의 대체 코드를 줄여 쓴 **설명용 의사코드**입니다. (출처: [누른 위치를 기억하는 코드](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L151-L166))

```text
closedBy가 지원되지 않는 경우:
    closedby="any"인 대화상자마다:
        pressedOutside = false
        pointerdown → pressedOutside = 누른 좌표가 창 바깥인가?
        pointerup   → pressedOutside이고 뗀 좌표도 창 바깥이면 닫기
```

| 누른 곳 | 뗀 곳 | 이 대체 코드가 하는 일 |
| --- | --- | --- |
| 바깥 배경 | 바깥 배경 | 창 닫기 |
| 창 안쪽 여백 | 창 안쪽 여백 | 유지 |
| 창 안의 문장 | 바깥 배경 | 유지 |
| 바깥 배경 | 창 안쪽 | 유지 |

처음에 문장을 복사하려던 상황은 세 번째 행입니다. 마우스를 누른 순간 `pressedOutside`가 거짓이었으니 밖에서 손을 떼도 닫기 함수가 호출되지 않습니다. 표는 이 분기를 따라가며 정리한 결과입니다. 실제 브라우저에서 드래그하면 첫 번째 예제의 `click` 이벤트가 반드시 발생한다고 가정하지 않았습니다.

### 5. 작성 중인 글이 있다면

이번에는 안내 창을 글쓰기 창으로 바꿔 보겠습니다. 취소 버튼을 누를 때 저장하지 않은 글이 있는지 먼저 확인해야 합니다. 공통 가이드는 이 경우 `closedby="none"`과 명시적인 확인 단계를 권합니다. 이 속성을 알아듣지 못하는 환경도 있으므로 `cancel` 이벤트에서 변경 사항을 확인하는 로직을 남겨 둡니다. 취소 버튼도 이 검사를 거쳐야 한다면 `requestClose()`로 닫기를 요청합니다. 앞선 예제처럼 `close()`를 직접 호출하면 이 확인 절차를 건너뛸 수 있습니다. (출처: [닫기와 취소 처리](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L107-L120) · [미지원 환경에서의 주의점](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/guides/ui-components/dialog.md#L143-L149))

## 설치와 사용

README의 빠른 시작은 Node.js 22 이상을 요구합니다. 다음은 설치 마법사와 설치 없이 개별 명령을 써 보는 예시입니다. 아래 명령은 문서에서 가져왔으며 실행하지 않았습니다. (출처: [Quickstart](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md#L13-L32) · [패키지 요구 버전](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/package.json#L16-L19))

```sh
npx modern-web-guidance@latest install
```

```sh
npx modern-web-guidance@latest search "animate a dialog modal backdrop"
npx modern-web-guidance@latest retrieve "animate-to-from-top-layer"
```

이 예시는 대화상자 등장과 퇴장에 애니메이션을 넣는 작업입니다. 프로젝트 전체에서 오래된 패턴을 찾아 달라는 요청이라면 별도의 `legacy-scan` 절차를 따릅니다. 스킬 문서가 밝힌 검사 범위는 가이드의 약 20%입니다. 지원하지 않는 환경에 필요한 대체 코드까지 검출될 수 있어, 결과마다 유지할 조건과 버릴 조건을 대조합니다. (출처: [전체 코드 점검 절차](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md#L49-L63))

## 사용 전에 확인할 것

- **버전과 지원 정책.** 분석한 커밋의 패키지 버전은 1.0.5입니다. 예시의 `@latest`는 실행 시점에 다른 버전을 받을 수 있습니다. README에 따르면 실험적인 일부 기능은 검색 결과에 보여도 프로젝트 설정에서 허용해야 본문 조회가 가능합니다. (출처: [버전](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/package.json#L1-L12) · [기능별 설정](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md#L475-L485))
- **검색과 사용 통계.** README에 따르면 캐시가 준비되면 오프라인 검색이 가능하며, 온라인에서는 에이전트가 만든 검색어와 조회한 가이드 ID 등이 전송될 수 있습니다. 원래 사용자 프롬프트는 수집하지 않는다고 설명합니다. 프로젝트의 `.mwgrc`에서 `"telemetry": false`를 지정할 수 있습니다. (출처: [검색 환경](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md#L491-L497) · [통계 수집과 설정](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md#L652-L666))
- **라이선스.** 이 커밋은 Apache License 2.0을 명시합니다. (출처: [LICENSE](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/LICENSE#L1-L5))

## 다시, 바깥 클릭 한 줄

처음 요청에 대한 제 답은 “창 안에서 글자를 선택하다 밖에서 손을 떼도 그대로 두고, 바깥에서 눌러 바깥에서 뗐을 때 닫아 주세요”입니다. 이 문장은 그대로 테스트 두 개가 됩니다. 기능별 가이드에서 속성 이름을 찾고 공통 가이드에서 그 속성을 쓸 상황을 읽으니, 구현이 끝났다고 판단할 기준까지 구체적으로 적을 수 있었습니다.

### 이 글에서 다루지 못한 부분

분석 범위는 고정 커밋의 배포 설정, 웹 스킬 문서, 대화상자 가이드 두 개와 그 안의 예제 코드입니다. 별도 소스 저장소의 검색 구현과 평가 도구, Chrome 확장 프로그램용 스킬의 세부 동작은 분석하지 않았습니다. 패키지 설치나 브라우저별 동작 시험도 수행하지 않았습니다.
