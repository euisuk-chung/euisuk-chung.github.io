---
type: "Repo Review"
title: "[Repo Review] OpenCode — 터미널에서 보낸 한 줄이 답변이 되기까지"
description: "OpenCode에서 터미널 입력이 세션 대기열에 들어가고, 모델이 요청한 파일 읽기의 결과가 다음 모델 요청과 화면에 반영되는 과정을 따라갑니다."
date: "2026-12-13"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Vibe Coding"
  - "Tools"
resource: "https://github.com/anomalyco/opencode/tree/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5"
generated:
  by: "process:blog-review"
  at: "2026-12-13T06:05:31+09:00"
sources:
  - id: "github:anomalyco/opencode"
    resource: "https://github.com/anomalyco/opencode/tree/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5"
    title: "OpenCode"
status: "stable"
year: "2026"
analyzed_at: "2026-12-13T06:05:31+09:00"
source_id: "anomalyco/opencode"
source_revision: "16dcf0544ec0102e9c3461b5c8da6ef9681f42c5"
source_title: "OpenCode"
source_type: "repo"
source_url: "https://github.com/anomalyco/opencode/tree/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5"
visual_sources:
  - path: "/img/reviews/2026/opencode-repo-review/prompt-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/step.ts#L130-L193"
    caption: "터미널 입력 접수, 모델과 도구의 반복, 서버 이벤트의 화면 반영을 함께 보여 주는 흐름도"
---

## 엔터를 누른 뒤 누가 일을 맡을까요?

프로젝트를 처음 열고 “README를 읽어서 빌드에 필요한 환경을 알려 주세요”라고 요청한다고 해보겠습니다. 터미널에는 내가 보낸 문장이 바로 나타납니다. 뒤이어 에이전트가 파일을 읽고 답을 적기 시작합니다. 화면에서는 한 번의 대화처럼 보이지만, 코드에서는 **클라이언트가 입력을 표시한 시점**, **서버가 입력을 받아 대기열에 남긴 시점**, **그 입력이 모델에 전달된 시점**이 구분됩니다. 연결이 끊기거나 이미 다른 작업이 진행 중일 때 이 구분이 중요해집니다. (출처: [클라이언트의 임시 표시와 서버 접수](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/client/src/solid/data.ts#L2074-L2122) · [서버의 세션 입력 처리](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/session.ts#L169-L209))

OpenCode는 모델에 프로젝트 작업을 요청하고 도구 호출과 응답을 세션에 남기는 오픈소스 코딩 에이전트입니다. 이 글은 고정 커밋의 터미널 UI(TUI)에서 일반 텍스트를 보낸 뒤, 모델이 서버 쪽에 직접 노출된 파일 읽기 도구를 한 번 요청하는 흐름을 살펴봅니다. README가 소개하는 데스크톱 앱과 내장 에이전트 중에서도, 같은 서버의 세션을 중심으로 화면과 실행이 어떻게 이어지는지가 관심사입니다. (출처: [OpenCode README](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/README.md#L10-L14) · [데스크톱 앱과 내장 에이전트](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/README.md#L65-L98) · [도구 노출 분기](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/tool.ts#L619-L645))

## 터미널 화면과 세션 서버

저장소는 여러 패키지가 한곳에 모인 모노레포입니다. `packages/cli`의 매니페스트는 `opencode` 실행 파일을 등록합니다. TypeScript 진입점의 기본 핸들러는 서버 연결을 결정하고 그 주소를 터미널 UI에 넘깁니다. 이후에는 입력을 보내는 클라이언트와, 그 입력으로 작업을 수행하는 세션 서버가 나뉩니다. (출처: [워크스페이스 구성](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/package.json#L36-L42) · [CLI 패키지의 실행 파일](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/cli/package.json#L1-L16) · [기본 핸들러 등록](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/cli/src/index.ts#L54-L60) · [연결 선택과 TUI 시작](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/cli/src/commands/handlers/default.ts#L48-L65) · [TUI에 전달하는 서버 정보](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/cli/src/commands/handlers/default.ts#L108-L134))

| 패키지 | 이번 요청에서 맡는 일 |
| --- | --- |
| `packages/cli` | 실행 모드와 접속할 서버를 정합니다. |
| `packages/tui`, `packages/client` | 입력을 세션에 제출하고 서버 이벤트를 화면 상태에 반영합니다. |
| `packages/server` | 세션 API로 입력을 받고, 구독 연결을 통해 진행 이벤트를 보냅니다. |
| `packages/core` | 입력 접수와 대기열, 모델 실행, 도구 호출, 메시지 저장을 담당합니다. |

(출처: [입력 UI에서 클라이언트 호출](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/tui/src/component/prompt/index.tsx#L1538-L1556) · [서버의 프롬프트 핸들러](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/server/src/handlers/session.ts#L329-L367) · [이벤트 연결](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/server/src/handlers/event.ts#L8-L39) · [세션 실행기의 반복](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/llm.ts#L217-L248))

![터미널 입력이 세션에 접수되고, 모델이 요청한 도구의 실행 결과가 다음 모델 요청과 화면에 반영되는 흐름]({{ '/img/reviews/2026/opencode-repo-review/prompt-flow.svg' | relative_url }})

세션 실행기는 모델이 로컬 도구를 요청하면 결과를 기록한 뒤 그 내용을 다음 모델 요청에 포함합니다. 터미널 화면은 서버 이벤트를 받아 진행 상태를 갱신합니다. 리뷰어가 분석 커밋의 코드를 바탕으로 그린 흐름도입니다. (출처: [입력 접수](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/session.ts#L169-L209) · [스트림과 도구 실행](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/step.ts#L130-L193) · [이벤트 구독](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/server/src/handlers/event.ts#L11-L39))
{: .caption}

## 화면에 표시된 입력이 세션 기록에 들어가는 과정

**TUI가 무엇을 보내는지.** 사용자가 제출하면 입력 컴포넌트는 현재 내용을 복사하고 입력칸을 먼저 비웁니다. 서버 응답을 기다리는 사이 새로 입력한 문장은 별도로 남습니다. 최초 입력이라면 클라이언트가 세션을 만들고, 실제 전송은 세션 생성과 필요한 환경 설정이 끝날 때까지 기다립니다. 일반 텍스트 경로는 세션 ID와 본문을 `data.session.prompt`에 넘깁니다. 파일 첨부나 별도로 지정한 에이전트·스킬이 있을 때는 그 정보도 함께 전달합니다. (출처: [입력 스냅샷과 복원](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/tui/src/component/prompt/index.tsx#L1347-L1369) · [새 세션 생성과 전송 대기](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/tui/src/component/prompt/index.tsx#L1381-L1422) · [일반 입력의 페이로드](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/tui/src/component/prompt/index.tsx#L1538-L1556))

**무엇이 화면에 먼저 보이는지.** 공유 데이터 계층은 메시지 ID를 먼저 만들고, 아직 서버에서 확인되지 않은 행을 로컬에 표시합니다. 이런 방식을 *낙관적 갱신*이라고 합니다. 서버의 `session.inbox.enqueued` 이벤트가 오면 같은 ID의 행을 서버 데이터로 갱신합니다. 전송이 실패하면 이 요청이 만들었고 아직 확인되지 않은 행만 되돌립니다. 서버도 입력을 준비하기 전에 같은 ID가 대기열이나 이미 전달된 메시지에 있는지 조회하므로 동일한 요청을 재전송해도 메시지를 두 번 쌓지 않습니다. 지속 기록과 충돌하는 ID는 핸들러에서 충돌 오류로 처리합니다. (출처: [임시 행의 추가와 되돌림](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/client/src/solid/data.ts#L2074-L2122) · [서버 이벤트와 임시 행의 결합](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/client/src/solid/data.ts#L1083-L1105) · [같은 ID의 접수 여부 대조](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/inbox.ts#L179-L225) · [충돌 응답](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/server/src/handlers/session.ts#L345-L359))

**언제 모델이 입력을 읽는지.** 서버는 열린 세션을 찾고 입력 준비를 끝낸 다음, 작업이 아직 전달되지 않았음을 나타내는 inbox 행을 기록합니다. 실행이 중간 단계에 도달하면 `steer`로 보낸 요청을 맥락에 넣을 수 있습니다. `queue`로 보낸 입력은 다음 턴의 경계까지 기다립니다. 실행기가 항목을 전달할 때 `InboxDelivered`가 발생하고, SQLite의 대기열에서 가져온 항목이 같은 ID의 사용자 메시지로 저장됩니다. 따라서 접수와 실제 시작을 따로 보여 줄 수 있습니다. 이미 실행 중인 턴에 바로 방향을 추가할지, 다음 턴을 기다릴지 역시 사용자가 보낸 전달 방식에 따라 달라집니다. (출처: [접수와 실행기 깨우기](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/session.ts#L169-L209) · [경계별 입력 범위](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/index.ts#L37-L45) · [입력 전달이 메시지로 기록되는 곳](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/projector.ts#L1095-L1133))

## 모델이 요청한 파일 읽기를 어떻게 끝낼까요?

실행기는 세션의 에이전트·모델·도구 목록을 선택하고 저장된 대화 기록을 불러옵니다. 모델 요청에는 시스템 지시, 대화 메시지, 호출 가능한 도구가 들어갑니다. 도구 목록을 만들 때는 에이전트와 세션의 정책을 쓰고, 모델이나 기능 구성에 따라 일부 도구를 제외하거나 다른 방식으로 제공할 수 있습니다. 아래는 이 요청에서 `read`가 모델에 직접 제공된 경우입니다. (출처: [세션 정책과 도구 목록 선택](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/context.ts#L182-L227) · [저장 기록 조회](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/context.ts#L279-L291) · [모델 요청 조립](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/llm.ts#L315-L342))

1. **모델이 경로를 지정합니다.** 모델 응답에서 로컬 도구 호출이 오면 실행기는 호출 이벤트를 먼저 발행한 뒤 서버 안에서 도구 실행을 시작합니다. 모델 공급자가 자체 실행한 호출은 서버가 같은 방식으로 다시 실행하지 않습니다. 그 결과는 공급자의 스트림에서 처리합니다. (출처: [로컬 도구 분기](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/step.ts#L143-L189) · [공급자가 실행한 결과 처리](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/publish-stream-event.ts#L515-L573))
2. **서버가 읽을 수 있는지 판단합니다.** 파일 읽기 구현은 경로에 접근할 수 있는지 확인한 뒤 파일을 읽습니다. `allow`면 계속 진행하고, `deny`면 읽기 전에 차단 오류가 납니다. `ask`면 권한 요청을 이벤트로 알리고 실행이 응답을 기다립니다. 터미널은 세션 ID와 권한 요청 ID를 붙여 답합니다. 한 번만 허용하면 해당 대기가 풀리고, 항상 허용은 저장 대상이 지정된 경우 프로젝트 단위 규칙도 추가합니다. 저장한 허용 규칙을 삭제하는 별도 경로가 있습니다. (출처: [파일 읽기 직전의 권한 확인](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/file-access.ts#L421-L448) · [판정과 답변 대기](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/permission.ts#L325-L379) · [터미널의 승인 제출](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/tui/src/routes/session/permission.tsx#L135-L151) · [승인 처리와 저장](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/permission.ts#L392-L451) · [저장한 허용 규칙 삭제](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/permission/saved.ts#L110-L114))
3. **읽은 내용을 다음 요청에 전달합니다.** `read`는 경로와 읽기 범위를 입력으로 받고, 문서 내용을 모델에 전달할 형식으로 돌려줍니다. 실행기는 도구 출력을 크기 제한에 맞게 처리한 뒤 호출 ID가 붙은 성공 이벤트를 남깁니다. 일반적인 로컬 도구 단계가 끝나면 러너는 저장 상태를 다시 읽습니다. 완료된 도구 호출의 결과는 다음 모델 요청에서 같은 호출 ID를 가진 도구 결과로 들어갑니다. 처음 예시라면 이런 다음 요청을 통해 모델이 README의 내용에 근거해 답을 쓸 수 있습니다. (출처: [파일 읽기와 결과 변환](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/tool/plugin/read.ts#L126-L188) · [호출 ID가 붙은 성공 이벤트](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/publish-stream-event.ts#L607-L650) · [재호출 판단](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/step.ts#L420-L435) · [다음 모델 입력으로 변환](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/to-llm-message.ts#L188-L227) · [로컬 호출 결과의 대화 배치](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/to-llm-message.ts#L297-L321))

아래 TypeScript 의사코드는 로컬 도구 하나를 허용해 실행하는 정상 경로를 정리한 것입니다. 입력은 세션 ID와 저장된 대화입니다. 모델이 텍스트를 보낼 때는 응답 진행 상태를, 로컬 도구를 요청할 때는 호출과 그 결과를 발행합니다. 실제 구현에서는 도구별 실행을 별도로 시작하고, 다음 단계로 넘어가기 전에 결과를 정리합니다. 의사코드에서는 읽기 쉽게 한 호출을 순서대로 표시했습니다.

```typescript
while (true) {
  const history = loadHistory(sessionID)
  let calledLocalTool = false

  for await (const event of modelStream(history, availableTools)) {
    publishModelEvent(event)
    if (event.type === "tool-call" && !event.providerExecuted) {
      // 파일 읽기는 도구 구현에서 경로별 정책을 확인합니다.
      const result = await executeLocalToolWithPolicy(event)
      publishToolResult(event.id, result)
      calledLocalTool = true
    }
  }

  if (!calledLocalTool) break
}
```

(출처: [실행 단계 반복](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/llm.ts#L217-L248) · [스트림 처리와 도구 실행](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/step.ts#L130-L193) · [도구 실행의 최종 상태 정리](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/step.ts#L373-L435))

## 대화 기록은 어디에 남고 화면은 어떻게 따라갈까요?

서버는 실행 과정에서 세션 이벤트를 발행합니다. 입력 전달, 도구 성공·실패, 텍스트 응답 완료처럼 저장해야 할 사건은 *프로젝터*가 SQLite의 조회용 상태에 반영합니다. 모델이 보내는 텍스트 조각(`session.text.delta`)은 화면에 점진적으로 표시하는 임시 이벤트입니다. 텍스트 완료 이벤트는 최종 문자열을 담습니다. 이 차이 덕분에 화면은 답변을 바로 늘려 그릴 수 있고, 다시 조회할 때는 저장된 메시지를 읽을 수 있습니다. (출처: [영속 이벤트를 SQLite 상태에 반영하는 분기](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/projector.ts#L1231-L1251) · [텍스트 이벤트의 지속성 정의](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/schema/src/session-event.ts#L408-L443) · [화면의 텍스트 추가와 최종 교체](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/client/src/solid/data.ts#L1234-L1251))

화면으로는 서버 발송 이벤트(SSE) 연결을 사용합니다. 서버는 공개 이벤트를 연결별로 전달하고, 클라이언트 데이터 계층은 이벤트의 세션과 메시지 ID로 상태를 갱신합니다. 비대화형 CLI `run`도 같은 세션의 프롬프트 API에 입력을 접수하고 이벤트와 저장된 메시지를 읽습니다. 앱의 입력 컴포넌트 역시 공유 데이터 계층에 세션 ID를 보냅니다. 같은 서버와 세션에 연결하면 각 화면이 같은 서버 측 상태를 읽을 수 있는 이유입니다. (출처: [SSE 응답](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/server/src/handlers/event.ts#L8-L39) · [클라이언트 이벤트 연결](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/client/src/solid/connection.ts#L96-L132) · [비대화형 프롬프트와 기록 조회](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/cli/src/run/noninteractive.ts#L211-L255) · [앱의 세션 입력](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/app/src/composer/submit.ts#L1053-L1077))

## 사용 경로와 분석 범위

고정 커밋의 README는 npm·Homebrew 등으로 CLI를 설치하는 경로와 데스크톱 배포판을 안내합니다. 터미널에서는 프로젝트 경로를 지정해 `opencode`를 열 수 있고, 소스의 CLI 진입점에는 단일 요청용 `run` 경로도 있습니다. 프로젝트는 MIT 라이선스이며, 소프트웨어의 사본이나 상당 부분을 재배포할 때는 저작권 및 허가 고지를 함께 유지해야 합니다. 본문의 흐름도와 의사코드는 분석한 코드를 바탕으로 따로 작성했습니다. (출처: [설치 안내](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/README.md#L46-L78) · [프로젝트 경로 처리](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/cli/src/commands/handlers/default.ts#L19-L36) · [run 명령 등록](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/cli/src/index.ts#L88-L92) · [MIT 라이선스](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/LICENSE#L1-L21))

코드에서 확인한 오류 경계도 있습니다. 스트림이 중단될 때 실행기는 정리되지 않은 도구 호출의 상태를 마무리하는 경로를 갖습니다. 사용자에게 보여 준 허가 요청을 피드백 없이 거절하면 턴 중단으로 처리하고, 거절 이유를 함께 적으면 모델에 보낼 수 있는 도구 오류로 전달합니다. 이 글의 확인 범위는 고정 커밋의 정적 소스입니다. CLI와 공급자 연동의 실제 실행, 모델별 응답 품질·속도, Code Mode·MCP·원격 작업 공간의 내부 실행 경로는 검토 범위에서 제외했습니다. (출처: [중단 시 도구 상태 정리](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/step.ts#L373-L435) · [거절과 피드백을 구별하는 지점](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/permission.ts#L351-L375))

## 엔터 한 번 뒤에 남는 세 가지 상태

OpenCode의 세션에서는 **접수된 요청**, **모델 대화에 들어간 요청**, **도구 실행과 응답까지 기록된 요청**을 구별할 수 있습니다. 클라이언트는 같은 메시지 ID로 빠른 화면 표시와 서버 확인을 이어 붙입니다. 서버 실행기는 저장된 상태를 읽고 모델을 호출하며, 도구의 결과를 다음 요청의 대화에 포함합니다. 덕분에 터미널 화면과 모델 실행의 속도가 달라도 어디까지 진행됐는지를 세션 기록에서 구분할 수 있습니다. (출처: [접수와 전달의 분리](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/projector.ts#L1095-L1133) · [도구 결과를 포함한 다음 요청](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/to-llm-message.ts#L188-L227) · [로컬 호출 결과의 대화 배치](https://github.com/anomalyco/opencode/blob/16dcf0544ec0102e9c3461b5c8da6ef9681f42c5/packages/core/src/session/runner/to-llm-message.ts#L297-L321))
