---
type: "Repo Review"
title: "[Repo Review] Pi — 코딩 에이전트가 일하는 중에 Enter를 누르면"
description: "Pi가 터미널에서 받은 방향 수정과 후속 작업을 별도 대기열에 넣고, 도구 호출 결과와 함께 다음 모델 요청을 구성하는 순서를 코드와 테스트로 살펴봅니다."
date: "2026-12-15"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Tools"
resource: "https://github.com/earendil-works/pi/tree/fc4bc83307ad333560520f36985fbe054b3e3ff4"
generated:
  by: "process:blog-review"
  at: "2026-12-15T06:03:15+09:00"
sources:
  - id: "github:earendil-works/pi"
    resource: "https://github.com/earendil-works/pi/tree/fc4bc83307ad333560520f36985fbe054b3e3ff4"
    title: "Pi"
status: "stable"
year: "2026"
analyzed_at: "2026-12-15T06:01:50+09:00"
source_id: "earendil-works/pi"
source_revision: "fc4bc83307ad333560520f36985fbe054b3e3ff4"
source_title: "Pi"
source_type: "repo"
source_url: "https://github.com/earendil-works/pi/tree/fc4bc83307ad333560520f36985fbe054b3e3ff4"
visual_sources:
  - path: "/img/reviews/2026/pi-agent-repo-review/message-queues.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L267-L326"
    caption: "Pi는 한 턴의 도구 결과를 모은 뒤 방향 수정 메시지를 확인하고, 작업을 마칠 수 있을 때 후속 요청을 꺼냅니다."
---

## “잠깐, 그 파일은 건드리지 말아 주세요”

코딩 에이전트에게 테스트 실패 원인을 찾아 달라고 했습니다. 파일을 몇 개 열어 보더니 이제는 테스트 코드까지 고치려는 것 같습니다. 뒤늦게 한마디를 덧붙입니다.

> 테스트는 그대로 두고 구현만 고쳐 주세요.

입력창에서 문장이 사라졌습니다. 그럼 방금 화면에 뜬 파일 수정도 멈출까요?

Pi의 대화형 터미널에서는 **이미 모델이 요청한 도구 호출이 모두 끝난 뒤에야** 다음 응답에 이 말이 반영될 수 있습니다. 이번 수정을 멈추고 싶을 때는 `Escape`, 다음 판단의 방향을 바꾸고 싶을 때는 `Enter`를 씁니다. “다 끝나면 변경 사항도 정리해 주세요”처럼 다음 일을 예약할 때는 `Alt+Enter`를 누릅니다. (출처: [터미널 사용법](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/docs/usage.md#L29-L42) · [도구 실행과 입력 확인 순서](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L267-L317))

키 하나의 차이가 꽤 큽니다. 같은 문장을 보내도 **모델이 그 문장을 처음 읽는 시점**이 달라지기 때문입니다. Pi 저장소에는 이 시점을 확인하려고 이름부터 `interrupt`인 메시지를 보내는 테스트도 있습니다.

## Pi가 맡는 일

Pi는 터미널에서 모델과 대화하며 파일을 읽고 수정하거나 명령을 실행할 수 있는 코딩 도구입니다. 모델이 파일을 읽겠다고 응답하면 Pi가 해당 도구를 찾아 실행하고, 그 결과를 담아 모델에 다시 요청합니다. 이처럼 모델이 작업을 이어 갈 수 있도록 도구와 대화 기록, 실행 순서를 관리하는 프로그램을 **에이전트 하네스**라고 합니다. (출처: [Pi 소개](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/README.md#L13-L21) · [CLI 패키지](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/package.json#L1-L11) · [도구 호출 처리](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L267-L287))

README는 계획 모드나 하위 에이전트 같은 기능을 기본 구성에서 덜어 내고 확장 기능과 스킬로 작업 방식을 바꿀 수 있다고 소개합니다. 여기서는 별도 확장 없이 터미널에 일반 문장을 입력하는 경우를 따라갑니다. 분석 대상은 [Pi의 고정 커밋](https://github.com/earendil-works/pi/tree/fc4bc83307ad333560520f36985fbe054b3e3ff4)이며 CLI 패키지에 적힌 버전은 `1.10.0`입니다. (출처: [설계 방향](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/README.md#L15-L21) · [패키지 버전과 의존성](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/package.json#L1-L49))

## 터미널에서 모델까지, 세 파일의 역할

터미널에서 `pi`를 입력하면 CLI 진입점이 명령행 인자를 `main`에 넘깁니다. 대화형 모드에서 `main`은 세션을 관리하는 런타임을 `InteractiveMode`에 전달하고 터미널 화면을 띄웁니다. 이후에는 입력을 받는 코드와 모델을 호출하는 코드가 나뉩니다. (출처: [CLI 진입점](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/cli.ts#L1-L6) · [세션 생성](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/main.ts#L924-L959) · [대화형 모드 실행](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/main.ts#L1045-L1082))

| 파일 | 담당하는 일 |
| --- | --- |
| `interactive-mode.ts` | 키 입력과 화면 갱신 |
| `agent-session.ts` | 실행 시작과 입력 대기 |
| `agent-loop.ts` | 모델과 도구 호출, 다음 메시지 선택 |

앞의 두 파일은 `coding-agent` 패키지에 있습니다. 터미널을 직접 다루는 코드는 여기까지입니다. 세 번째 파일은 별도의 `agent` 패키지에 있어서 터미널 없이도 같은 루프를 쓸 수 있습니다. (출처: [터미널 입력](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3632-L3641) · [세션](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/core/agent-session.ts#L2248-L2274) · [에이전트 루프](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L184-L194))

처음 보낸 “테스트 실패 원인을 찾아 주세요”는 세션의 `_startRun`을 거쳐 `agent.prompt`로 갑니다. 여기서 대화와 설정을 준비해 `runAgentLoop`를 호출합니다. 루프는 대화 기록을 모델이 받을 수 있는 형태로 바꾸고, SDK가 연결해 둔 `modelRuntime.streamSimple`을 통해 응답을 받아 옵니다. (출처: [세션 시작](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/core/agent-session.ts#L2004-L2034) · [루프 진입](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent.ts#L441-L455) · [메시지 변환](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L397-L424) · [모델 연결](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/core/sdk.ts#L403-L438))

이제 모델이 첫 응답을 보내는 사이 사용자가 한 문장을 더 입력했다고 해 보겠습니다.

## 실행 중 보낸 문장은 어디로 갈까요?

### 방향 수정과 후속 작업을 따로 보관합니다

이미 실행 중인 `Agent`에 다시 `prompt`를 호출하면 오류가 납니다. Pi는 이때 터미널에서 들어온 문장을 세션이 먼저 받게 합니다. 세션은 입력을 준비한 다음 실행 상태를 확인합니다. 모델 인증을 기다리는 사이 다른 요청이 시작될 수도 있어 새 실행 직전에도 한 번 더 확인합니다. (출처: [Agent의 중복 실행 검사](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent.ts#L379-L390) · [세션의 두 차례 상태 확인](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/core/agent-session.ts#L2248-L2274))

터미널은 실행 중 `Enter`로 보낸 문장에 `steer`, `Alt+Enter`로 보낸 문장에 `followUp`이라는 표시를 붙입니다. 세션이 두 입력을 구분하는 코드는 다음과 같습니다. (출처: [Enter 처리](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3632-L3641) · [Alt+Enter 처리](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L4829-L4843) · [아래 분기 발췌](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/core/agent-session.ts#L2344-L2348))

```typescript
if (options.streamingBehavior === "followUp") {
    await this._queueFollowUp(text, images);
} else {
    await this._queueSteer(text, images);
}
```

양쪽 모두 텍스트와 첨부 이미지를 담은 사용자 메시지를 만듭니다. 그다음 `Agent`가 메시지를 서로 다른 큐, 즉 먼저 들어온 항목부터 꺼내는 두 대기열에 넣습니다. 두 큐 모두 기본적으로 한 번에 한 건을 꺼냅니다. 각각의 설정을 `all`로 바꾸면 해당 큐에 쌓인 메시지를 한꺼번에 꺼냅니다. (출처: [메시지 생성](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/core/agent-session.ts#L2477-L2502) · [큐에 넣기](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent.ts#L307-L315) · [큐에서 꺼내기](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent.ts#L149-L175) · [전달 설정](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/docs/settings.md#L30-L35))

![Pi가 모델 응답과 도구 결과를 받은 후 방향 수정 큐를 먼저 읽고 작업이 끝날 때 후속 큐를 확인하는 흐름]({{ '/img/reviews/2026/pi-agent-repo-review/message-queues.svg' | relative_url }})

Pi가 두 대기열을 확인하는 순서입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [에이전트 루프](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L267-L326) · [대기열 연결](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent.ts#L506-L514))
{: .caption}

### 두 번째 도구는 왜 그대로 실행될까요?

Pi에서 모델 응답 한 번과 그 응답이 요청한 도구 처리를 묶어 **한 턴**으로 보면 흐름이 선명해집니다. 한 응답에 도구 호출이 두 개 들어 있다면, 첫 번째 도구의 실행이 끝난 시점과 턴이 끝난 시점은 다릅니다.

저장소의 테스트는 이 차이를 작은 모의 실험으로 보여 줍니다. 모델의 첫 응답에 받은 값을 돌려주는 `echo` 도구 호출 두 개를 넣고 차례로 실행하게 합니다. 첫 번째 호출부터는 방향 수정 메시지 `interrupt`를 꺼낼 수 있도록 조건을 설정합니다. (출처: [모의 도구와 메시지 설정](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/test/agent-loop.test.ts#L815-L856) · [두 번의 모의 응답](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/test/agent-loop.test.ts#L858-L887))

| 순서 | 테스트가 확인하는 내용 |
| --- | --- |
| 1 | 첫 호출이 `first`를 처리하면 `interrupt`가 준비됩니다. |
| 2 | 두 번째 호출도 `second`를 처리합니다. 둘 다 성공합니다. |
| 3 | 두 도구 결과 뒤에 `interrupt`가 나타납니다. |
| 4 | 두 번째 모델 요청에 `interrupt`가 들어갑니다. |

테스트는 최종 답변에 어떤 글자가 들어갔는지보다, **두 도구의 결과와 새 지시가 어떤 순서로 모델에 도착하는지**를 검사합니다. 위 표는 테스트 코드에 적힌 기대 순서입니다. (출처: [실행 목록과 이벤트 순서 검증](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/test/agent-loop.test.ts#L893-L918))

실제 루프에서도 도구 결과를 대화 기록에 넣고 `turn_end` 이벤트를 보낸 뒤에 방향 수정 큐를 읽습니다. 처음 예로 돌아가면 파일 수정 요청이 이미 이번 응답에 포함돼 있을 때 “테스트는 그대로 두세요”를 보내도 그 요청이 취소되지는 않습니다. (출처: [도구 결과와 턴 종료](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L272-L307))

### 화면에 결과가 뜨는 순서와 모델이 읽는 순서

앞의 테스트는 순차 실행을 명시합니다. 실제 에이전트 코어는 병렬 실행이 기본입니다. 다만 전체 설정이 순차 실행이거나 같은 응답에 담긴 도구 중 하나라도 순차 실행을 요구하면 묶음 전체가 차례로 실행됩니다. (출처: [기본값](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent.ts#L251-L262) · [실행 방식 선택](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L518-L533))

병렬 경로에서도 도구 이름을 찾고 인자를 검사하는 준비 작업은 순서대로 합니다. 실행할 수 있는 호출은 함수로 모아 두고, 준비가 끝나면 함께 실행합니다. 각 호출이 끝날 때마다 터미널은 호출 ID를 보고 해당 도구의 표시를 갱신합니다. (출처: [호출 준비](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L708-L751) · [병렬 실행 준비와 완료 알림](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L600-L644) · [화면 갱신](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3902-L3910))

반면 대화에 들어갈 결과 메시지는 아래 코드처럼 `Promise.all`이 돌려준 배열을 순회하며 만듭니다. 느린 첫 번째 도구보다 두 번째 도구의 완료 표시가 먼저 떠도 모델에 넘길 결과는 처음 요청한 순서로 정리됩니다. (출처: [결과 수집 코드 발췌](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L646-L654) · [도구 결과 메시지](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L933-L947))

```typescript
const orderedFinalizedCalls = await Promise.all(
    finalizedCalls.map((entry) => (typeof entry === "function" ? entry() : Promise.resolve(entry))),
);
const messages: ToolResultMessage[] = [];
for (const finalized of orderedFinalizedCalls) {
    const toolResultMessage = createToolResultMessage(finalized);
    await emitToolResultMessage(toolResultMessage, emit);
    messages.push(toolResultMessage);
}
```

### 먼저 보낸 후속 요청을 나중에 읽는 이유

먼저 `Alt+Enter`로 “끝나면 변경 사항을 정리해 주세요”를 보내고, 같은 턴이 끝나기 전에 `Enter`로 “테스트는 그대로 두세요”를 덧붙였다고 해 보겠습니다. 두 문장이 모두 대기 중이면 어느 쪽이 먼저 전달될까요?

안쪽 반복문은 도구 결과로 대화를 이어 갈 필요가 있거나 방향 수정 메시지가 있으면 다시 모델을 호출합니다. 바깥쪽 반복문은 안쪽 반복문을 빠져나온 뒤에야 후속 작업 큐를 확인합니다. 그래서 **나중에 보낸 테스트 관련 지시가 먼저 전달**됩니다. 변경 사항 정리는 그 지시까지 처리한 뒤, 루프가 자연스럽게 끝날 시점에 시작합니다. (출처: [이중 반복문](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L184-L194) · [다음 요청 선택](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L295-L326) · [도구가 종료를 요청하는 조건](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L690-L692))

여기서 “끝났다”는 말은 에이전트의 실행 흐름에 관한 표현입니다. 테스트가 모두 통과했다거나 사용자의 요구가 충족됐다는 뜻까지 담고 있지는 않습니다. 또 모델 응답이 오류나 중단으로 끝나거나 `finishTurn`이 명시적으로 종료를 요청하면 루프는 후속 작업 큐 확인 전에 반환합니다. (출처: [오류와 중단](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L250-L265) · [명시적 종료](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/agent/src/agent-loop.ts#L295-L316))

## 설치와 사용

README에서 안내하는 npm 설치 경로입니다. Node.js 22.19 이상이 필요합니다. 프로젝트 폴더에서 시작한 다음 내장 모델 제공자를 쓴다면 Pi 안에서 `/login`으로 계정을 연결하거나 API 키를 설정합니다. 아래 명령은 버전을 지정하지 않으므로 설치 시점의 패키지가 분석 커밋과 다를 수 있습니다. (출처: [설치 및 시작 안내](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/README.md#L37-L52))

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
cd /path/to/project
pi
```

작업이 진행 중일 때 대기 중인 문장을 편집기로 다시 가져오려면 `Alt+Up`을 누릅니다. 진행 중인 작업이 없으면 `Alt+Enter`도 일반 `Enter`처럼 동작합니다. (출처: [입력 복원](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/docs/usage.md#L29-L42) · [대기 상태의 Alt+Enter](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L4838-L4843))

## 실행을 멈췄다면 변경 내역도 확인하세요

Pi는 실행한 계정의 권한으로 파일을 바꾸고 명령을 실행할 수 있습니다. 매번 도구 호출 전에 승인을 묻지도 않습니다. 프로젝트 폴더를 지정하더라도 그 밖의 경로에 대한 접근까지 제한되지는 않습니다. 중요한 파일이 있다면 처음부터 접근 가능한 범위를 줄여 두고, 작업을 중단한 뒤에는 이미 적용된 변경이 있는지 확인하는 편이 좋습니다. (출처: [권한과 실행 환경](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/packages/coding-agent/docs/security.md#L1-L21))

저장소는 MIT 라이선스로 배포됩니다. 소프트웨어의 복사본이나 상당 부분을 재배포할 때는 저작권 및 허가 고지를 포함해야 합니다. (출처: [Earendil Inc. 라이선스](https://github.com/earendil-works/pi/blob/fc4bc83307ad333560520f36985fbe054b3e3ff4/LICENSE#L1-L21))

## 정리

Pi의 `Enter`와 `Alt+Enter`는 사용자에게 서로 다른 두 시점을 고르게 합니다. 지금 하던 일의 **다음 판단**을 바꾸고 싶다면 `Enter`를, 그 일을 **마친 다음** 새 부탁을 건네고 싶다면 `Alt+Enter`를 씁니다. 이미 진행 중인 동작을 멈춰야 할 때는 두 대기열을 거치지 않고 `Escape`로 중단을 요청해야 합니다.

### 이 글에서 다루지 못한 부분

대화형 터미널의 일반 메시지와 에이전트 코어를 고정 커밋에서 정적으로 분석했습니다. 대상 패키지를 설치하거나 테스트를 실행하지 않았습니다. 확장 명령, 긴 대화의 압축과 복구, RPC 모드, 모델 제공자별 통신 구현은 분석 범위에서 제외했습니다.
