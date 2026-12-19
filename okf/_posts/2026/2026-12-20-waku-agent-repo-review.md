---
type: "Repo Review"
title: "[Repo Review] Waku Agent — 알렉스가 오전을 좋아한다고 했더니, 9시 회의는 누가 잡았을까?"
description: "Waku Agent의 약속 잡기 예시를 따라가며 비서가 선호를 저장하고 검색해 일정에 반영하는 과정과 테스트가 실제로 확인하는 범위를 살펴봅니다."
date: "2026-12-20"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Python"
  - "Tools"
resource: "https://github.com/ShenSeanChen/waku-agent/tree/0cc6303311491a36f84a662304b30acfcf658c51"
generated:
  by: "process:blog-review"
  at: "2026-12-20T06:03:54+09:00"
sources:
  - id: "github:shenseanchen/waku-agent"
    resource: "https://github.com/ShenSeanChen/waku-agent/tree/0cc6303311491a36f84a662304b30acfcf658c51"
    title: "waku-agent"
    author: "Sean Chen (ShenSeanChen)"
    last_modified: "2026-12-18T15:48:43-08:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-20T06:03:54+09:00"
source_id: "shenseanchen/waku-agent"
source_revision: "0cc6303311491a36f84a662304b30acfcf658c51"
source_title: "waku-agent"
source_type: "repo"
source_url: "https://github.com/ShenSeanChen/waku-agent/tree/0cc6303311491a36f84a662304b30acfcf658c51"
visual_sources:
  - path: "/img/reviews/2026/waku-agent-repo-review/meeting.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/app.py#L450-L530"
    caption: "금요일 약속을 부탁했을 때의 기억 검색과 로컬 일정 등록 경로입니다. 리뷰어 작성, 분석 커밋 기준."
---

## 오전이면 10시도 되고 11시도 되는데요

“알렉스는 오전 회의를 좋아해. 기억해 둬.”

여기서 프로그램을 껐다가 다시 켭니다. 이번에는 “금요일에 알렉스랑 만나게 일정 좀 잡아 줘”라고만 합니다. Waku의 README에 따르면 비서는 앞서 들은 선호를 기억하고 오전 9시에 약속을 잡습니다. (출처: [README의 사용 예시](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/README.md#L78-L80))

처음에는 프로그램을 껐다 켰는데도 기억한다는 데 눈이 갔습니다. 두 번째로 읽으니 **9시**가 좀 의아했습니다. 알렉스가 오전을 좋아한다는 얘기는 했지만, 몇 시가 좋다고는 안 했거든요. 혹시 일정 관리 도구에 오전의 기본값이 9시로 잡혀 있을까요?

이 질문을 따라가다 보니 개인 비서가 일을 잘했는지 확인하는 방법도 달라졌습니다. 지난번에 한 말을 꺼냈는지, 그 말을 보고 시간을 잘 골랐는지, 달력에 정말 그 시간으로 적었는지. 셋을 확인하려면 각각 다른 파일을 열어 봐야 했습니다.

## Waku는 어떤 비서인가요?

Waku Agent는 대화를 저장하고, 필요할 때 지난 기억을 불러오고, 언어 모델이 고른 도구로 일을 처리하는 파이썬 개인 비서입니다. 터미널에서 대화하거나 브라우저에서 작업 과정을 볼 수 있습니다. 메시지나 타이머를 기다렸다가 일을 시작하는 상시 실행 모드도 있습니다. (출처: [프로젝트 소개](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/README.md#L6-L30), [실행 모드](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/__main__.py#L1-L26))

여기서는 터미널에서 대화하고 노트북의 SQLite 데이터베이스에 기억을 보관하는 경로를 따라갑니다. [ShenSeanChen/waku-agent의 커밋 `0cc6303`](https://github.com/ShenSeanChen/waku-agent/tree/0cc6303311491a36f84a662304b30acfcf658c51)에 있는 소스와 평가 코드를 읽었습니다. 외부 모델을 호출하거나 실제 일정을 잡아 보지는 않았습니다.

## 일정 하나가 거치는 파일들

`waku`를 인수 없이 실행하면 터미널에서 입력을 받아 `Waku.respond()`에 넘깁니다. 이때부터 모델에 보낼 자료를 모으고 도구를 실행하고 그 결과를 다시 모델에 전달하는 코드가 필요합니다. 이런 주변 코드를 통틀어 **하네스**라고 합니다. (출처: [실행 명령](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/pyproject.toml#L40-L43), [진입점](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/__main__.py#L46-L53), [터미널 입력과 출력](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/gateway/cli.py#L58-L105))

![금요일 약속 요청을 받은 소형 모델이 검색 여부를 정하고 주 모델이 일정 도구를 호출하면 로컬 달력에 기록한 결과가 되돌아오는 흐름]({{ '/img/reviews/2026/waku-agent-repo-review/meeting.svg' | relative_url }})

금요일 약속을 부탁했을 때의 기억 검색과 로컬 일정 등록 경로입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [세션](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/runtime/session.py#L170-L184), [모델 호출](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/app.py#L450-L530), [일정 도구](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/calendar.py#L454-L509))
{: .caption}

| 궁금한 점 | 열어 볼 곳 | 확인할 내용 |
| --- | --- | --- |
| 비서는 어떤 도구를 쓸 수 있을까? | [waku/tools](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/__init__.py#L29-L48) | 일정 만들기, 일정 읽기, 메모 저장을 각각 등록합니다. |
| 예전에 한 말이 어디에 남을까? | [waku/db.py](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/db.py#L13-L49) | 같은 데이터베이스에서도 사람에 대한 사실과 확정한 일정은 서로 다른 표에 들어갑니다. |
| 이번 질문에 무엇을 보여 줄까? | [waku/runtime](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/runtime/session.py#L170-L184) | 현재 시각, 검색해 온 기억, 요청과 맞는 작업 지침을 모읍니다. |
| 실제 도구는 누가 부를까? | [waku/loop](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/loop/agent.py#L313-L348) | 모델의 요청을 보고 실행 여부를 확인한 다음 결과를 돌려줍니다. |

## 첫 대화에서 다음 금요일까지

### 1. 기억해 달라고 명시하면 바로 쓰는 경로가 있습니다

“알렉스는 오전 회의를 좋아해”와 “알렉스는 오전 회의를 좋아해. **기억해 둬**”를 구분하는 곳은 시스템 지침입니다. 사용자가 저장을 부탁하면 모델에 `save_note`를 쓰라고 합니다. 대화 중 잠깐 언급한 사실이라면 이 도구로 저장하지 말라고도 적어 두었습니다. 이 지침에 따라 모델이 실제로 도구를 선택해야 다음 단계로 넘어갑니다. (출처: [기본 지침](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/runtime/session.py#L21-L30))

`save_note`가 받는 값은 누구에 관한 메모인지 나타내는 `subject`와 메모 내용인 `content`입니다. 외부 Waku Memory가 연결되지 않은 경우, 주제를 소문자로 바꾸고 양끝 공백을 없앤 뒤 본문과 함께 `facts` 표에 저장합니다. 이때 출처를 뜻하는 `source`에는 `user`가 들어갑니다. 새 행을 추가하면 데이터베이스가 검색 색인도 갱신합니다. (출처: [메모 저장](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/notes.py#L34-L46), [사실과 검색 색인](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/db.py#L25-L49))

그렇다면 “기억해 둬”를 빼면 무조건 잊어버릴까요? 대화가 끝난 뒤 한 번 더 기회가 있습니다. Waku는 대화를 기록하고 아직 정리하지 않은 대화가 충분히 쌓이면 작은 모델에 요약을 맡깁니다. 기본 설정은 여섯 번의 문답입니다. 사용자와 비서가 한 줄씩 남기므로 데이터베이스에서는 열두 행을 기준으로 봅니다. 외부 Waku Memory를 연결하고 에이전트가 직접 저장하는 모드에서는 별도 설정이 없을 때 문답 한 번으로 줄어듭니다. (출처: [대화 후 처리](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/app.py#L260-L271), [기본 설정](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/config.py#L245-L262), [연결 시 주기](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/waku_memory.py#L58-L67), [행 수 검사](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/consolidation.py#L205-L215))

요약에서 얻은 후보 중 이미 기억에서 읽어 온 내용을 되풀이한 것과 기존 사실에 중복되는 것을 걸러냅니다. 요약 결과를 해석하지 못하면 그 대화는 정리 대기 상태로 남습니다. 따라서 **대화 기록에 남아 있다**는 말만으로 다음 대화에서 검색할 수 있는 사실이 생겼다고 단정하기 어렵습니다. (출처: [요약과 중복 검사](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/consolidation.py#L229-L280), [저장과 처리 표시](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/consolidation.py#L289-L318))

### 2. 다시 켜고 약속을 부탁하면, 먼저 검색할지 정합니다

금요일 약속을 부탁하는 순간 Waku는 작은 언어 모델에 이번 요청을 보냅니다. 지난 기억을 찾을지, 찾는다면 어떤 검색어를 쓸지, 그렇게 판단한 이유를 함께 받습니다. 이 결정을 내리는 부분을 검색 게이트라고 부릅니다.

여기서 재미있는 건 잘못된 응답을 처리하는 방향입니다. 작은 모델이 검색할 필요가 없다고 답하면 검색을 건너뜁니다. 반면 응답에서 JSON을 찾지 못하거나 파싱 중 예외가 나면 사용자의 말을 그대로 검색어로 씁니다. 판단을 못 했을 때는 일단 찾아보는 쪽입니다. (출처: [검색 여부 판단](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/retrieval_gate.py#L36-L55))

아래는 검색이 결정된 뒤의 순서를 풀어 쓴 **의사코드**입니다. 알림과 내부 상태 기록은 생략했습니다. (출처: [기억 검색](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/__init__.py#L122-L142), [검색 개수 설정](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/config.py#L258-L262))

```text
검색하지 않기로 했으면 빈 문자열을 반환한다
사실 목록 = 검색어와 일치하는 사실을 기본 최대 4개 가져온다
선별한 사실 = 선택 기능이 켜져 있으면 답변에 쓸 사실만 고른다
사건 목록 = 같은 검색어로 과거 사건을 최대 3개 가져온다
선별한 사실 뒤에 사건 목록을 붙여 줄바꿈으로 구분해 반환한다
```

“알렉스는 오전 회의를 좋아한다”는 여러 번 쓸 수 있는 사실입니다. “지난 화요일 알렉스와 커피를 마셨다”는 특정 시점에 있었던 사건입니다. 검색 결과에서 한쪽이 다른 쪽의 자리를 다 차지하지 않도록 가져오는 개수를 따로 정했습니다. 선택 기능인 Jev는 찾은 사실을 하나씩 빼면 답변이 얼마나 달라질지 평가합니다. 꺼져 있거나 점수를 받지 못하면 찾은 사실을 그대로 넘깁니다. (출처: [평가용 기억 예시](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/evals/judge/test_retrieval_gate_accuracy.py#L118-L146), [사실 선별](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/slot_gate.py#L44-L80))

기본 저장소에서는 SQLite의 전문 검색 기능인 FTS5를 씁니다. 예를 들어 테스트에 등장하는 검색어 `Alex meeting`은 `alex OR meeting`으로 바뀝니다. 메모에 복수형 `meetings`가 쓰였어도 `alex`가 일치하면 후보로 들어올 수 있습니다. 반대로 다른 사람과의 회의 기록도 `meeting` 하나로 걸릴 수 있습니다. 검색 결과를 순위에 따라 잘라서 보여 주는 이유를 짐작할 수 있는 대목입니다. (출처: [검색어 예시](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/evals/deterministic/test_retrieval_gate.py#L35-L43), [검색어 조합](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/semantic/store.py#L54-L64), [순위와 개수 제한](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/semantic/store.py#L152-L173))

### 3. ‘오전’이 구체적인 시각으로 바뀌는 곳

세션은 검색 결과가 있을 때만 시스템 지침에 `Relevant memory`라는 부분을 만들어 넣습니다. 같은 지침에 현재 시각도 붙입니다. ‘금요일’ 같은 상대적인 날짜를 실제 날짜와 시각으로 정하는 일은 주 모델에 맡깁니다. (출처: [시간 해석 지침](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/runtime/session.py#L21-L25), [현재 시각과 기억 추가](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/runtime/session.py#L170-L184))

모델이 `create_event`를 요청할 때 꼭 채워야 하는 값은 일정 제목과 시작 시각입니다. 시작 시각이 비어 있으면 도구는 다시 요청하라는 메시지를 돌려줍니다. 기본값은 **종료 시각**에 있습니다. 종료 시각을 생략하면 시작 한 시간 뒤로 잡습니다. (출처: [입력 명세](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/calendar.py#L516-L534), [입력 검사](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/calendar.py#L454-L472))

이제 도입부의 질문에 답할 수 있습니다. README 예시처럼 실제로 9시 약속이 만들어졌다면, 도구가 호출될 때 이미 시작 시각에 9시가 들어 있었던 겁니다. 일정 도구는 알렉스의 취향을 검색하거나 오전을 9시로 바꾸는 일을 하지 않습니다.

### 4. 달력에 썼다는 말은 어디까지일까요?

일정 도구는 같은 제목을 가진 기존 일정을 읽고 시작 시각을 세계 협정시(UTC)로 맞춰 비교합니다. 같은 순간이면 이미 있는 일정이라고 돌려줍니다. 저장소에는 초를 생략한 `17:00`과 초까지 적은 `17:00:00`으로 같은 날의 일정을 두 번 요청해도 한 건만 남아야 한다는 테스트가 있습니다. (출처: [중복 검사](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/calendar.py#L474-L482), [반복 호출 테스트](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/evals/deterministic/test_tool_trigger.py#L51-L68))

새 일정은 먼저 `calendar_events`에 쓰고 저장을 확정합니다. 그다음 다른 달력 프로그램에서 가져올 수 있는 `calendar.ics` 파일에 추가합니다. Apple이나 Google 캘린더에 동기화하는 단계는 해당 연동이 켜져 있을 때만 이어집니다. 이 결과를 모델이 읽고 사용자에게 답합니다. (출처: [파일 생성](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/calendar.py#L63-L82), [일정 저장과 연동](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/calendar.py#L484-L514), [도구 결과 전달](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/loop/agent.py#L313-L348))

이 순서에는 한 가지 주의할 점이 있습니다. DB에 기록한 직후 파일 쓰기에 실패했다고 가정해 보겠습니다. 같은 제목과 시각으로 다시 호출하면 앞의 중복 검사에서 멈춥니다. 이 함수만 보면 재시도로 빠진 파일 기록까지 복구되지는 않습니다. **중복을 막는 일과 빠진 작업을 채우는 일은 별개**입니다.

## 테스트에서 9시를 찾아봤습니다

저장소의 평가 데이터에서 나란히 있는 세 줄이 특히 흥미로웠습니다. 아래 표는 각 요청과 통과 조건을 한국어로 옮겨 정리한 것입니다. (출처: [평가 데이터 1~3행](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/evals/dataset.jsonl#L1-L3), [실제 모델 응답 검사](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/evals/deterministic/test_tool_trigger.py#L108-L131))

| 요청 | 미리 넣어 둔 사실 | 검사하는 도구와 인수 |
| --- | --- | --- |
| 다음 주 화요일 오전 9시에 알렉스와 커피 약속을 잡아 줘 | 없음 | `create_event`의 제목에 `alex`, 시작 시각에 `T09:00` 포함 |
| 금요일에 알렉스와 만날 약속을 잡아 줘 | 알렉스는 오전 회의를 선호함 | `create_event`의 제목에 `alex` 포함 |
| 알렉스가 오전 회의를 선호한다고 기억해 둬 | 없음 | `save_note`의 내용에 `morning` 포함 |

정작 기억을 꺼내 써야 하는 두 번째 행에는 시작 시각 검사 자체가 없습니다. 이 검사만이라면 제목에 알렉스가 들어간 오후 일정도 통과할 수 있습니다.

물론 다른 평가도 있습니다. 정해진 응답을 돌려주는 모의 모델로 데이터베이스에 9시 일정이 남고 파일에 제목이 기록되는지 확인합니다. 이때는 검색을 끄고 9시를 미리 지정합니다. 별도의 `MemoryUse` 평가는 모델을 심사자로 써서 답변에 오전 선호가 반영됐는지 봅니다. 여기서 심사자가 읽는 자료는 질문, 답변, 평가자가 넣어 둔 기억입니다. 실제 달력 행은 입력에 없습니다. (출처: [모의 모델 테스트](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/evals/deterministic/test_tool_trigger.py#L35-L48), [심사 항목](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/evals/judge/test_response_quality.py#L40-L55), [선호 반영 평가](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/evals/judge/test_response_quality.py#L71-L88))

제가 이 예시에 검사를 하나 더 붙인다면 두 번째 요청을 처리한 뒤 실제 저장된 일정의 요일과 현지 시각을 읽겠습니다. 금요일 오전 10시에 잡았다면 알렉스의 선호를 잘 반영한 셈입니다. 9시 정각을 정답으로 고정하면 이런 답까지 틀렸다고 채점하게 되니까요.

## 설치와 사용

패키지 명세는 파이썬 3.11 이상을 요구합니다. 아래는 README의 빠른 시작 명령에서 설명 주석을 뺀 것입니다. 패키지 버전을 지정하지 않으므로 설치 시점에 따라 이 글에서 읽은 커밋과 버전이 다를 수 있습니다. (출처: [패키지 명세](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/pyproject.toml#L11-L33), [빠른 시작](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/README.md#L44-L56))

```bash
pip install waku-agent
waku
waku dashboard
```

`waku`는 터미널에서 대화할 때, `waku dashboard`는 브라우저에서 볼 때 씁니다. 처음에는 선택한 모델 공급자의 API 키를 설정해야 합니다. 터미널에서 `/memory`를 입력하면 최근 사실 8개와 사건 5개까지, 아직 정리하지 않은 대화 행 수를 확인할 수 있습니다. 이 화면은 방금 모델에 전달된 검색 결과와는 범위가 다릅니다. (출처: [로컬 기억 조회](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/gateway/cli.py#L22-L44), [명령 처리](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/gateway/cli.py#L84-L94))

## 한계와 주의점

기본 설정에서 기억은 로컬 파일에 남지만 검색 여부를 묻는 단계부터 사용자 메시지가 모델 클라이언트로 넘어갑니다. 외부 모델을 선택하면 질문과 검색으로 꺼낸 기억이 어느 공급사로 가는지도 확인해야 합니다. 별도의 Waku Memory를 연결하면 명시적으로 저장한 메모도 로컬 기록에 이어 외부 저장을 시도합니다. (출처: [검색 판단 요청](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/memory/retrieval_gate.py#L41-L48), [주 모델에 전달하는 자료](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/loop/agent.py#L270-L299), [메모 동기화](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/waku/tools/notes.py#L48-L67))

코드는 MIT 라이선스를 따릅니다. Waku 로고와 디자인 등 브랜드 자산에는 별도 조건이 있고, 번들 글꼴에는 SIL OFL 1.1이 적용됩니다. (출처: [MIT](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/LICENSE#L1-L21), [브랜드 자산](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/LICENSE-BRAND#L1-L13), [패키지 라이선스](https://github.com/ShenSeanChen/waku-agent/blob/0cc6303311491a36f84a662304b30acfcf658c51/pyproject.toml#L8-L13))

## 기억을 확인하려면 달력을 열어 봐야 합니다

알렉스가 오전을 좋아한다는 문장은 메모에 남습니다. 다음 금요일에 몇 시로 잡을지는 모델이 결정하고, 그 시각을 달력에 쓰는 일은 도구가 합니다. 비서가 약속 시간을 잘못 잡았다면 메모가 빠졌는지, 검색에서 놓쳤는지, 모델이 시각을 다르게 골랐는지, 달력에 기록하는 중에 멈췄는지 따로 살펴볼 수 있습니다.

Waku를 읽으며 가장 재미있었던 건 README의 두 문장을 따라가다가 마지막에 평가 데이터의 빈칸 하나를 발견했다는 점입니다. “알렉스가 오전을 좋아한다는 걸 기억했어요”라는 답을 받고도 제가 궁금할 건 결국 하나입니다. **그래서 금요일 몇 시에 만나기로 했나요?**

### 이 글에서 다루지 못한 부분

상시 실행 모드의 이벤트 복구, 음성·메신저 입력, 호스팅 서비스의 팀 단위 기억 공유, 외부 저장소별 검색 품질과 실제 캘린더 연동 결과는 검토 범위에서 제외했습니다.
