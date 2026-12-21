---
type: "Repo Review"
title: "[Repo Review] Agent Systems Builder로 소설 쓰기, 네 단계가 어떻게 세 줄에 담길까?"
description: "Agent Systems Builder의 단편 소설과 회의록 예제로, 공개본과의 버전 비교가 프롬프트 형식을 어떻게 결정하고 검토가 실패하면 어디로 돌아가는지 살펴봅니다."
date: "2026-12-22"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Prompt Engineering"
  - "Tools"
resource: "https://github.com/agent-sciences/builder/tree/c336351440ef32f368f4cb749e2c14db350f2160"
generated:
  by: "process:blog-review"
  at: "2026-12-22T06:02:42+09:00"
sources:
  - id: "github:agent-sciences/builder"
    resource: "https://github.com/agent-sciences/builder/tree/c336351440ef32f368f4cb749e2c14db350f2160"
    title: "Agent Systems Builder"
    author: "Agent Systems contributors"
    last_modified: "2026-12-02T12:53:46-08:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-22T06:02:42+09:00"
source_id: "agent-sciences/builder"
source_revision: "c336351440ef32f368f4cb749e2c14db350f2160"
source_title: "Agent Systems Builder"
source_type: "repo"
source_url: "https://github.com/agent-sciences/builder/tree/c336351440ef32f368f4cb749e2c14db350f2160"
visual_sources:
  - path: "/img/reviews/2026/agent-systems-builder/prompt.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/RunDialog.tsx#L149-L171"
    caption: "공개본 확인부터 프롬프트 복사까지. 리뷰어 작성, 분석 커밋 기준."
---

## 바다코끼리 뒤에 엔터를 한 번 치면

바다코끼리가 주인공인 단편을 한 편 써 달라고 해보죠. 바로 쓰기엔 좀 아쉬우니 줄거리를 다섯 개쯤 먼저 뽑아 보게 합니다. 그중 하나를 골라 초고를 쓰고, 마지막에 앞뒤가 맞는지까지 봐 달라고 하면 벌써 네 단계입니다.

Agent Systems Builder에는 이 순서를 미리 짜 둔 `Write a story`라는 예제가 있습니다. 그런데 주제를 곰에서 바다코끼리로 바꿨을 때, 브라우저 테스트가 기대하는 프롬프트 전문은 이렇습니다. 공개된 예제와 같은 버전에 유료 ChatGPT를 선택한 경우입니다. (출처: [소설 예제](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/starters.ts#L12-L69) · [미리보기 테스트의 기대값](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/test/browser.spec.mjs#L185-L203))

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/write-a-story/README.md
Topic: A walrus
```

다섯 개 중 하나를 고르라는 얘기가 통째로 빠져 있습니다. 그 지시는 두 번째 줄의 주소에 있습니다. 채팅에 붙여 넣으면 모델이 그곳의 작업 지침을 읽고, 세 번째 줄에 적힌 주제에 적용하는 방식입니다. (출처: [링크형 생성 코드](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/compile.ts#L566-L605) · [공유 문서 구성](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/README.md#L5-L9))

재미있는 건 다음 테스트입니다. `A walrus` 뒤에서 엔터를 치고 `who keeps a lighthouse`를 덧붙입니다. 등대를 지키는 바다코끼리로 설정을 조금 보탰을 뿐인데, 이번엔 작업 절차를 전부 풀어 쓴 긴 프롬프트가 먼저 뜨길 기대합니다. 그럼 링크를 못 쓰게 된 걸까요? **여전히 링크를 선택할 수 있습니다.** 반면 작업 이름만 `My story`로 바꾸면 그 선택지 자체가 사라집니다. (출처: [여러 줄을 입력한 경우](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/test/browser.spec.mjs#L268-L278) · [이름을 바꾼 경우](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/test/browser.spec.mjs#L320-L326))

## Run 버튼이 하는 일은 어디까지일까

Agent Systems Builder는 여러 에이전트에게 맡길 일을 브라우저에서 조립하고, 채팅에 붙여 넣을 지시문으로 바꿔 주는 편집기입니다. 화면에서는 아이디어 내기, 나눠서 작업하기, 하나 고르기 등 열 가지 블록을 제공합니다. 내부에서는 이를 일곱 가지 작업 유형으로 표현합니다. 가령 아이디어 다섯 개를 내는 일과 소설 한 편을 쓰는 일은 모두 `single`입니다. 한 작업자가 만드는 결과물의 개수와 지시가 다릅니다. (출처: [설계 문서](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/docs/architecture.md#L3-L21) · [공식 소개](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/README.md#L1-L9) · [두 작업의 설정](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/starters.ts#L29-L56))

화면과 작업 규칙을 나눈 경계가 디렉터리에도 보입니다. `index.html`에서 `src/web/main.tsx`를 불러오면 React가 `App`을 띄웁니다. 여기서 실행 창에 **작업 정의** `system`과 **이번에 쓸 값** `inputValues`를 따로 넘깁니다. `src/core/` 쪽은 React 없이도 작업 정의를 읽고 순서를 정해 글로 바꾸는 TypeScript 코드입니다. (출처: [시작 페이지](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/index.html#L13-L16) · [화면 진입점](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/main.tsx#L1-L10) · [실행 창에 넘기는 값](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/App.tsx#L1456-L1467) · [모듈 구성](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/docs/architecture.md#L9-L29))

![App이 공개본과 버전을 대조한 뒤 RunDialog가 링크형 또는 전체형을 고르고 사용자가 결과를 외부 채팅으로 옮기는 흐름]({{ '/img/reviews/2026/agent-systems-builder/prompt.svg' | relative_url }})

공개본 확인부터 프롬프트 복사까지. 리뷰어 작성, 분석 커밋 기준. (출처: [App](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/App.tsx#L879-L897) · [RunDialog](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/RunDialog.tsx#L149-L171) · [복사 처리](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/RunDialog.tsx#L204-L225))
{: .caption}

`Run`을 눌러 연 창에서 형식을 고르고 `Copy prompt`를 누르면 브라우저가 문자열을 클립보드에 씁니다. 작업 정의에 오류가 있거나 선택한 환경에서 진행을 막는 문제가 있으면 복사를 중단합니다. 클립보드에 쓸 수 없는 경우에는 직접 선택할 수 있도록 미리보기를 엽니다. 이 시점에 작성된 건 소설을 쓰는 방법입니다. 실제로 소설을 쓸 곳은 사용자가 그 문자열을 붙여 넣는 ChatGPT나 Claude 같은 외부 서비스입니다. (출처: [복사 처리](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/RunDialog.tsx#L204-L225) · [사용 절차](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/README.md#L5-L8))

## 링크를 써도 되는지, 링크를 먼저 보여줄지

### 1. 링크가 가리키는 작업이 지금 편집 중인 작업과 같은가

친구에게 소설 쓰는 방법을 고쳐서 보냈는데 친구가 받은 링크가 여전히 예전 방법을 가리킨다면 곤란합니다. `App`은 이 문제를 피하려고 작업 정의에 버전값을 매깁니다. 여기서 버전값은 코드 저장소의 커밋 번호와 별개입니다. `systemRevision`이 작업 정의에서 화면 배치, 예시 실행 기록, 각 단계의 `component` 필드를 덜어내고 객체 키를 정렬한 뒤 SHA-256으로 계산한 값입니다. 배열 순서는 유지합니다. (출처: [키 정렬](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/schema.ts#L320-L333) · [버전값 계산](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/schema.ts#L385-L392))

그래서 실행 창에 `A walrus`를 입력해도 공개본을 그대로 쓸 수 있습니다. 그 값은 이번 실행에만 따로 전달되니까요. 작업 이름은 버전 계산에 들어갑니다. 이름을 바꾸면 공개본과 달라집니다. 같은 문구라도 **이번에 쓸 주제 칸에 쓰는지, 작업 정의 안의 기본 예시를 고치는지**에 따라 결과가 달라집니다. (출처: [주제 기본값](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/starters.ts#L12-L27) · [버전 계산 범위](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/schema.ts#L385-L392) · [실행 값 분리](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/App.tsx#L1456-L1467))

공개본을 찾는 방식도 두 가지입니다.

- GitHub에서 직접 불러온 작업은 불러올 때 저장한 버전값과 현재 값을 대조합니다. (출처: [불러올 때 저장한 값](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/App.tsx#L430-L438) · [공개본 선택](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/App.tsx#L879-L897))
- 내장 예제는 앱에 들어 있는 원본과 일치해야 합니다. 한 번 더 `agent-sciences/systems`의 `index.json`에서 같은 ID를 찾아, 거기에 적힌 버전이 현재 버전의 앞부분과 맞는지 봅니다. 목록을 만들 때는 앞 12자리를 쓰고, 읽을 때는 최소 8자리를 요구합니다. 목록을 가져오지 못하면 내장 예제의 링크를 제안하지 않습니다. (출처: [예제 목록 읽기](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/App.tsx#L380-L396) · [목록 조회](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/github.ts#L793-L815) · [예제 대조](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/starters.ts#L355-L390))

### 2. 지금 이 입력은 링크에 곁들이기 좋은가

링크를 쓸 수 있어도 처음부터 링크형을 보여줄지는 실행 창이 다시 정합니다. 아래는 입력과 실행 환경에 따라 미리보기 내용을 고르는 부분을 정리한 의사코드입니다. 작업 정의의 유효성 검사를 통과한 경우를 전제로 합니다. (출처: [입력 길이 상한](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/RunDialog.tsx#L47-L48) · [형식 선택](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/RunDialog.tsx#L149-L171))

```text
공개본을 확인하지 못했다면 → 전체형
사용자가 형식을 직접 골랐다면 → 고른 형식
유료 ChatGPT 또는 유료 Claude이고
  모든 입력이 각각 한 줄이고 길이가 각각 100 이하면 → 링크형
그 밖의 경우 → 전체형
```

앞뒤 공백을 지운 뒤 줄바꿈이 남아 있는지와 자바스크립트 문자열의 `length`를 입력별로 봅니다. 등대를 지키는 바다코끼리 예문은 짧아도 줄바꿈에 걸립니다. 이때 링크형을 직접 선택하면 입력한 두 줄을 모두 실어 줍니다. **‘세 줄’은 입력이 하나이고 한 줄에 들어갈 때의 모양**입니다. 실제 코드는 실행 요청과 URL을 쓴 다음 입력 항목 수만큼 이름과 값을 덧붙입니다. (출처: [입력 판정](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/RunDialog.tsx#L159-L170) · [여러 줄 처리](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/compile.ts#L566-L605) · [복사할 내용의 기대값](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/test/browser.spec.mjs#L268-L278))

README의 공유 예시에는 GitHub 폴더 주소가 등장합니다. 반면 실행 창의 초기 설정은 `raw`입니다. 첫 예시의 두 번째 줄이 README 파일 자체를 가리키는 이유입니다. (출처: [README 예시](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/README.md#L48-L65) · [초기 설정](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/web/RunDialog.tsx#L130-L133) · [주소 생성](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/github.ts#L142-L158))

## 네 단계가 주고받는 것들

소설 예제에서 가장 눈에 띄는 부분은 초고를 쓰는 사람에게 **탈락한 줄거리 네 개를 넘기지 않는다**는 점입니다. 단계마다 `inputs`에 적힌 이름을 따라가 보면 누가 무엇을 읽도록 설계했는지 보입니다. (출처: [소설 작업 전체 정의](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/starters.ts#L12-L69))

| 단계 | 읽도록 지정한 자료 | 다음에 남기는 것 |
| --- | --- | --- |
| `premises` 발상 | 주제 | 갈등과 선택이 다른 줄거리 다섯 개, 각 두 문장 |
| `select` 선택 | 줄거리 다섯 개 | 하나를 골라 압박과 선택, 그 결과를 풀어 쓴 한 문단 |
| `write` 집필 | 주제와 선택한 한 문단 | 500~700단어 초고 |
| `edit` 편집 | 선택한 한 문단과 초고 | 제목이 붙은 500~700단어 완성본 |

편집자는 초고와 함께 처음 고른 문단을 받습니다. 주인공의 선택이 초고를 쓰는 동안 흐려졌는지 원안에 비춰 읽을 수 있습니다. 발상부터 편집까지 같은 대화 기록을 모두 넘기는 방식으로는 이런 차이를 표현하기 어렵습니다.

전체형을 만드는 `compileCompletePrompt`는 먼저 `analyzeGraph`를 부릅니다. 필요한 앞 단계가 모두 배치된 작업부터 순서에 넣습니다. 앞 단계가 없으면 깊이 0, 여럿이면 그중 가장 깊은 단계에 1을 더합니다. 깊이가 같은 작업끼리 묶으면 어느 일을 함께 시작할 수 있는지 알 수 있습니다. 소설은 앞 작업의 결과를 차례로 기다리니 깊이가 0, 1, 2, 3으로 나뉩니다. 줄거리 다섯 개는 첫 단계 한 명에게 부탁한 다섯 개의 결과물입니다. (출처: [순서와 깊이 계산](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/graph.ts#L94-L134) · [병렬 작업 지시](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/compile.ts#L369-L410) · [전체형 생성](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/compile.ts#L478-L494))

여기서 실행 환경이 중요해집니다. 무료 단일 채팅에는 한 대화에서 순서대로 진행했고 문맥을 공유했다는 사실을 답변 첫 줄에 밝히도록 씁니다. Claude Code와 Codex에는 실행마다 임시 폴더를 만들고 작업자가 지정된 파일만 읽게 하라고 지시합니다. 후자도 작업을 조율하는 에이전트가 규칙을 지켜야 합니다. 탈락한 네 가지가 실제로 다음 작업자의 시야에서 사라졌는지는 프롬프트만 보고 확인할 수 없습니다. (출처: [허용 입력 작성](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/compile.ts#L293-L298) · [환경별 지시문](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/compile.ts#L500-L528))

## 회의록에서 전단지 담당자는 누구일까

회의록 예제에는 이런 대화가 나옵니다. 병원에서 화요일 저녁 진료를 연장하기로 합니다. 프리야는 7월 2일까지 온라인 예약 시간을 고치겠다고 합니다. 바로 다음에 마야가 대기실에 붙일 영어·스페인어 전단지도 누군가 만들어야 한다고 말합니다. (출처: [예제 회의 원문](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/examples/prepare-meeting-minutes.json#L1-L5))

문장을 연달아 읽다 보면 두 일을 프리야에게 같이 맡기기 쉽습니다. 하지만 마야는 담당자도 기한도 정하지 않았습니다. 이 예제의 추출 규칙을 발언에 적용하면 두 행이 이렇게 갈립니다. 아래는 원문 인용 칸을 생략하고 한국어로 정리한 표입니다. (출처: [추출 기준과 회의록 형식](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/starters.ts#L71-L111))

| 할 일 | 담당자 | 기한 |
| --- | --- | --- |
| 온라인 예약 시간 변경 | 프리야 | 7월 2일 |
| 대기실용 이중 언어 전단지 초안 작성 | 미배정(`Unassigned`) | 미정(`TBD`) |

회의록에서는 첫 단계 `extract` 자체가 `parallel`입니다. 세 에이전트가 같은 회의 원문을 읽으면서 확정된 결정, 할 일, 미해결 쟁점을 하나씩 맡습니다. 각자 근거 발언도 함께 뽑습니다. `draft`가 세 메모와 원문을 받아 초안을 쓰고, `verify`가 초안을 원문과 다시 대조합니다. 소설의 다섯 줄거리와 달리 이번에는 `members: 3`으로 역할을 나눈 겁니다. 작업 순서로 따지면 추출, 작성, 검토는 여전히 차례대로 진행합니다. 세 명이 함께 일할 수 있는 건 추출 단계 안에서입니다. (출처: [회의록 작업 정의](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/starters.ts#L89-L132))

검토자가 전단지 담당자 칸에서 근거 없는 이름을 발견한다면 어디까지 돌아가야 할까요? `retry.targetStepId`는 `draft`입니다. 검토 결과와 구체적인 이의를 초안 작성 단계에 돌려보내 한 번 고치게 하고 다시 검토합니다. 그래도 통과하지 못하면 확인되지 않은 항목을 명시해 초안과 함께 반환하라는 규칙이 붙습니다. 이 예제에서 가장 실용적인 대목은 **끝내 확인하지 못한 사실을 회의록에서 어떻게 드러낼지**까지 정해 둔 점입니다. (출처: [재시도 횟수와 종료 조건](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/starters.ts#L111-L130) · [검토 지시 생성](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/compile.ts#L312-L337))

## 직접 쓸 때 확인할 것

공식 [웹 편집기](https://agent-sciences.github.io/builder/)에서 예제를 열고 `Run`에서 입력과 실행 환경을 정한 뒤 프롬프트를 복사합니다. 회의 원문을 첨부 파일로 받도록 설정했다면 외부 채팅에서 프롬프트를 보낼 때 파일도 함께 첨부해야 합니다. 절차를 공유하려면 `Share`에서 README, 그림, `system.json` 등을 묶은 파일을 내려받아 GitHub에 올립니다. (출처: [실행과 공유](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/README.md#L5-L13) · [첨부 파일 안내](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/README.md#L26-L28))

로컬 개발에는 Node.js 22.18 이상이 필요합니다. README의 개발 서버 시작 명령은 아래와 같습니다. 정적 배포용 빌드 명령은 `npm run build`입니다. 이 글에서는 문서와 코드만 읽었습니다. (출처: [개발 환경](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/README.md#L11-L24) · [패키지 설정](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/package.json#L1-L18))

```sh
npm ci
npm run dev
```

링크형을 저장해 두고 나중에 다시 쓸 때는 두 번째 줄을 살펴볼 필요가 있습니다. 바다코끼리 예제의 주소에는 `main`이 들어갑니다. 오늘 복사한 세 줄을 다음 달에도 그대로 붙여 넣더라도, 그동안 README가 바뀌었다면 모델이 읽을 작업 절차도 달라질 수 있습니다. 모델이 해당 주소를 열 수 있어야 한다는 전제도 있습니다. (출처: [테스트에 지정된 주소](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/test/browser.spec.mjs#L192-L203) · [주소 생성 방식](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/github.ts#L142-L158))

그렇다면 공개해 둔 README와 지금의 편집기가 만드는 지시문은 어떻게 대조할까요? `verifyPublishedReadme`는 버전 앞 12자리가 문서에 있는지 확인한 뒤, 실행 규칙부터 끝까지를 현재 코드로 다시 만든 내용과 비교합니다. 작업 정의가 같아도 지시문을 만드는 코드가 바뀌면 문장이 달라질 수 있기 때문입니다. 앞서 본 `Run` 창의 공개 목록 대조와 이 배포 점검은 서로 다른 코드 경로를 탑니다. (출처: [공개 문서 점검 스크립트](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/scripts/check-starter-repo.mjs#L58-L78) · [실행 규칙 비교](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/src/core/github.ts#L474-L497))

코드는 MIT 라이선스로 공개됐습니다. 복사본이나 상당 부분을 재사용할 때는 저작권과 허가 문구를 포함해야 합니다. (출처: [라이선스](https://github.com/agent-sciences/builder/blob/c336351440ef32f368f4cb749e2c14db350f2160/LICENSE#L1-L21))

## 세 줄 밖에 남겨 둔 결정들

곰을 바다코끼리로 바꾸는 일은 세 번째 줄로 충분합니다. 하지만 초고를 쓸 때 탈락한 후보도 보여 줄지, 회의록 검토가 실패했을 때 누가 다시 쓸지는 두 번째 줄이 가리키는 문서에 들어갑니다. 다른 사람에게 같은 일을 다시 맡길 때 재사용하고 싶은 부분도 여기입니다. **누가 어떤 자료를 읽고, 무엇을 남기고, 어디까지 책임지고 고치는지**를 먼저 결정해 두면 다음번에는 주제나 회의 원문만 바꿔 넣을 수 있습니다.

### 이 글에서 다루지 못한 부분

분석 대상은 `agent-sciences/builder`의 [고정 커밋](https://github.com/agent-sciences/builder/tree/c336351440ef32f368f4cb749e2c14db350f2160)입니다. 브라우저 편집 이력, 공유 링크 압축과 ZIP 생성, CLI의 전체 동작은 추적하지 않았습니다. 테스트 파일은 기대값을 확인하는 데 사용했습니다. 의존성 설치와 빌드, 테스트 실행, 외부 채팅에서의 작업 분리와 결과 품질 검증은 진행하지 않았습니다.
