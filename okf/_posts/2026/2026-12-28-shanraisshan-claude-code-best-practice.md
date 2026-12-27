---
type: "Repo Review"
title: "[Repo Review] claude-code-best-practice — 날씨 카드 한 장에 왜 명령, 에이전트, 스킬이 다 필요할까?"
description: "Claude Code의 명령·에이전트·스킬이 두바이의 기온을 조회해 카드로 만드는 과정을 따라가며, 조회 실패와 알림 실패를 다르게 처리하는 이유를 살펴봅니다."
date: "2026-12-28"
tags:
  - "Repo Review"
  - "Claude"
  - "Anthropic"
  - "AI Agent"
  - "Python"
resource: "https://github.com/shanraisshan/claude-code-best-practice/tree/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb"
generated:
  by: "process:blog-review"
  at: "2026-12-28T06:10:10+09:00"
sources:
  - id: "github:shanraisshan/claude-code-best-practice"
    resource: "https://github.com/shanraisshan/claude-code-best-practice/tree/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb"
    title: "claude-code-best-practice"
    author: "Shayan Rais"
    last_modified: "2026-12-27T06:32:12Z"
status: "stable"
year: "2026"
analyzed_at: "2026-12-28T06:10:10+09:00"
source_id: "shanraisshan/claude-code-best-practice"
source_revision: "589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb"
source_title: "claude-code-best-practice"
source_type: "repo"
source_url: "https://github.com/shanraisshan/claude-code-best-practice/tree/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb"
visual_sources:
  - path: "/img/reviews/2026/shanraisshan-claude-code-best-practice/weather.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/commands/weather-orchestrator.md#L14-L58"
    caption: "조회 결과가 명령으로 돌아와야 카드 작성을 시작합니다. 리뷰어 작성, 분석 커밋 기준."
---

## 기온을 못 가져왔는데 카드가 보인다면

두바이의 현재 기온을 가져와 카드로 만들어 달라고 해 봅시다. Claude Code에 한 문장으로 부탁할 수 있는 일입니다. 그런데 `claude-code-best-practice`에서 이 예제를 따라가다 보면 명령 하나, 에이전트 하나, 스킬 두 개를 차례로 열어 보게 됩니다.

처음에는 꽤 번거로워 보입니다. 그런데 **날씨 조회에 실패했는데도 카드가 만들어진다면 어디부터 살펴봐야 할까요?** 이 질문을 들고 파일을 다시 읽으면 역할을 나눈 이유가 보입니다. 기온을 확인하는 쪽은 실패를 알려야 하고, 카드를 요청한 쪽은 그 얘기를 듣고 출력을 멈춰야 합니다. 이 저장소에는 두 곳 모두에 그 지시가 들어 있습니다. (출처: [조회 실패 처리](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/agents/weather-agent.md#L59-L69), [출력 전 확인](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/commands/weather-orchestrator.md#L30-L49))

## 이 저장소는 무엇을 가르칠까요?

Shayan Rais의 `claude-code-best-practice`는 Claude Code로 반복 작업을 구성하는 방법을 문서와 프로젝트 설정으로 함께 보여 주는 예제 모음입니다. README는 기능별 설명을 읽고 `/weather-orchestrator`로 여러 기능을 조합해 보도록 안내합니다. 이 글은 커밋 `589ae3a`에 들어 있는 정의 파일과 Python 코드를 정적으로 살펴봤습니다. (출처: [README 사용 안내](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/README.md#L514-L523), [저자와 라이선스](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/LICENSE#L1-L8))

각 기능이 어디까지 맡을 수 있는지 보려면 **파키스탄 시각을 표시하는 예제**부터 비교하는 편이 쉽습니다. 명령, 스킬, 에이전트에 모두 같은 한 줄이 등장합니다.

```bash
TZ='Asia/Karachi' date '+%Y-%m-%d %H:%M:%S %Z'
```

세 파일에 공통으로 들어 있는 명령을 그대로 발췌했습니다. (출처: [time-command](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/commands/time-command.md#L7-L19), [time-skill](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/skills/time-skill/SKILL.md#L1-L25), [time-agent](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/agents/time-agent.md#L1-L36))

`time-command`는 날짜와 시각을 어떤 형식으로 보여 줄지 정해 둡니다. `time-skill`의 설명에는 현재 시각이나 파키스탄 시각을 물었을 때 쓰라는 단서가 있습니다. `time-agent-pkt`에는 따로 일을 맡겼을 때 쓸 모델과 최대 턴 수까지 적혀 있습니다. 어느 파일에서 출발해도 시각을 구하는 일 자체는 같습니다. 셋을 순서대로 호출할 필요도 없습니다.

반면 날씨 예제에서는 **사용자의 선택이 조회 방법을 바꾸고, 조회 결과가 다음 작업을 해도 되는지 결정합니다.** 이때부터는 각 파일이 무엇을 넘겨받는지가 중요해집니다.

## 디렉터리에서 실행 순서 찾기

README의 기능별 표는 파일을 찾는 색인입니다. `best-practice/`와 `implementation/`에서 사용법을 읽었다면, 실제로 이 예제가 어떤 일을 요청하는지는 프로젝트의 `.claude/` 아래에서 확인할 수 있습니다. (출처: [기능별 위치](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/README.md#L26-L42), [워크플로 구성](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/orchestration-workflow/orchestration-workflow.md#L12-L29))

| 파일 위치 | 여기서 확인할 질문 |
| --- | --- |
| `.claude/commands/weather-orchestrator.md` | 사용자에게 무엇을 묻고, 어느 시점에 멈출까요? |
| `.claude/agents/weather-agent.md` | 조회를 맡은 에이전트가 어떤 도구를 써야 할까요? |
| `.claude/skills/weather-fetcher/` | 외부 API의 어느 필드에서 기온과 단위를 꺼낼까요? |
| `.claude/skills/weather-svg-creator/` | 받은 숫자를 어디에 넣고 어떤 파일에 쓸까요? |
| `orchestration-workflow/` | 저장소에 남아 있는 카드와 요약문이 서로 일치할까요? |

![섭씨 또는 화씨 선택 후 조회 스킬이 두바이 기온을 읽고 숫자와 단위가 모두 있을 때만 카드와 요약문을 생성하는 흐름]({{ '/img/reviews/2026/shanraisshan-claude-code-best-practice/weather.svg' | relative_url }})

조회 결과가 명령으로 돌아와야 카드 작성을 시작합니다. 리뷰어 작성, 분석 커밋 기준. (출처: [명령](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/commands/weather-orchestrator.md#L14-L58), [에이전트](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/agents/weather-agent.md#L41-L76))
{: .caption}

## 기온과 단위가 파일 두 개가 되기까지

### 1. 명령이 먼저 단위를 묻습니다

`/weather-orchestrator`는 도시를 두바이로 고정하고 `AskUserQuestion`으로 섭씨와 화씨 중 하나를 고르게 합니다. 다음 단계에서 `Agent` 도구에 넘길 요청에 사용자가 고른 단위를 넣습니다. 이때 요청하는 답은 숫자로 된 기온과 단위입니다. 에이전트를 호출할 수 없다면 명령 자체가 실패를 알리고 멈추도록 적혀 있습니다. (출처: [명령의 실행 조건과 입력](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/commands/weather-orchestrator.md#L1-L41))

화씨를 골랐다면 외부 서비스에 보내는 요청부터 달라집니다.

### 2. 스킬을 미리 읽는 것과 호출하는 것은 다릅니다

여기서 설명 문서와 에이전트 정의가 엇갈립니다. 워크플로 문서는 에이전트를 시작할 때 조회 스킬의 내용을 미리 읽어 두므로 별도로 호출하지 않는다고 설명합니다. 실제 `weather-agent.md`의 설정에도 다음 두 줄이 있습니다. (출처: [워크플로 문서의 사전 로드 설명](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/orchestration-workflow/orchestration-workflow.md#L170-L185))

```yaml
skills:
  - weather-fetcher
```

에이전트 설정 발췌입니다. (출처: [weather-agent 설정](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/agents/weather-agent.md#L1-L13))

그런데 같은 파일의 본문은 **미리 읽은 지시를 그 자리에서 따라 하지 말고 반드시 `Skill` 도구로 `weather-fetcher`를 호출하라**고 명시합니다. 직접 API에 요청하는 것도 금지합니다. 예제 도식에는 이 본문의 호출 지시를 반영했습니다. 실제 세션에서 어떤 도구가 호출됐는지 확인하려면 실행 기록을 따로 봐야 합니다. (출처: [에이전트의 호출 규칙](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/agents/weather-agent.md#L41-L69))

이 차이는 디버깅할 때 중요합니다. 스킬 이름이 설정에 있음을 확인하면 “어떤 절차를 읽도록 했는가”에는 답할 수 있습니다. “방금 그 절차를 호출해서 기온을 얻었는가”는 여전히 남아 있습니다.

### 3. 조회 스킬은 숫자와 단위를 서로 다른 곳에서 꺼냅니다

`weather-fetcher`는 `WebFetch`로 Open-Meteo의 `/v1/forecast`에 요청하도록 합니다. 두바이 좌표는 위도 25.2048, 경도 55.2708입니다. `current=temperature_2m`은 현재 지상 2m 기온을 요청하는 항목입니다. 사용자가 선택한 단위에 따라 `temperature_unit`에 `celsius` 또는 `fahrenheit`가 들어갑니다. (출처: [조회 스킬의 요청과 응답 필드](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/skills/weather-fetcher/SKILL.md#L13-L31))

| JSON 경로 | 읽는 값 | 다음 단계에서 쓰는 곳 |
| --- | --- | --- |
| `current.temperature_2m` | 기온의 숫자 부분 | 카드 가운데 큰 숫자 |
| `current_units.temperature_2m` | 해당 필드의 단위 표기 | 숫자에 붙일 단위와 단위 이름 확인 |

조회 스킬은 값의 변환이나 파일 작성을 맡지 않습니다. 에이전트는 조회 결과가 불완전하면 직접 다시 조회하지 않고 실패를 보고하도록 되어 있습니다. 호출한 명령도 결과를 다시 확인합니다. 아래는 두 파일에 흩어진 지시를 호출 순서대로 옮긴 **리뷰어 의사코드**입니다. (출처: [조회 스킬](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/skills/weather-fetcher/SKILL.md#L27-L47), [에이전트](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/agents/weather-agent.md#L51-L83), [명령](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/commands/weather-orchestrator.md#L22-L49))

```text
명령     사용자가 고른 단위를 weather-agent에 전달
에이전트  weather-fetcher 호출
         숫자나 단위가 빠졌으면 실패를 보고하고 중단
         기온과 단위를 명령에 반환
명령     숫자나 단위가 빠졌으면 사용자에게 알리고 중단
         둘 다 있으면 weather-svg-creator 호출
```

두 번 확인하더라도 확인하는 조건은 같습니다. **숫자와 단위가 모두 있는지**를 보라는 지시입니다. 예컨대 화씨를 요청했는데 섭씨로 표시된 숫자가 돌아오면 두 항목은 모두 채워져 있습니다. 요청 단위와 응답 단위의 일치까지 별도 코드로 검사하는 단계는 이 흐름에서 찾을 수 없었습니다.

### 4. 같은 값으로 카드와 요약을 만듭니다

에이전트가 기온을 돌려주면 명령이 직접 `weather-svg-creator`를 호출합니다. 이 스킬은 대화에 있는 기온을 그대로 쓰고, 템플릿에서 단위 이름과 숫자, 단위 약자를 각각 채웁니다. 같은 기온을 다시 요청하지 않으므로 두 파일을 만드는 사이에 관측값이 달라질 여지도 줄어듭니다. (출처: [출력 스킬](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/skills/weather-svg-creator/SKILL.md#L10-L24), [치환할 항목과 출력 경로](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/skills/weather-svg-creator/reference.md#L15-L62))

저장소에 남아 있는 결과를 열어 보면 `weather.svg`에는 **89.3°F**, `Fahrenheit`, `Dubai, UAE`가 적혀 있습니다. `output.md`에도 같은 세 값이 있고, 마지막 줄은 옆에 있는 `weather.svg`를 가리킵니다. 두 파일이 서로 일치한다는 점까지 확인할 수 있습니다. 이 숫자는 분석한 커밋의 예시입니다. (출처: [저장된 SVG](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/orchestration-workflow/weather.svg#L1-L6), [Markdown 요약](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/orchestration-workflow/output.md#L1-L13))

한 가지 함정이 있습니다. 두 파일은 이미 저장소에 들어 있고 이름도 고정돼 있습니다. 오늘 조회가 실패해 작성을 멈춰도 어제의 카드가 남을 수 있습니다. 요약 양식에 관측 시각도 없습니다. 그래서 **파일이 있는지 확인하는 것만으로는 이번 요청이 성공했는지 알 수 없습니다.**

## 알림음이 들리면 작업도 성공했을까요?

날씨 예제에서 도구를 쓰기 전과 후에 일어나는 일을 보려면 훅(hook)을 따라가면 됩니다. 훅은 특정 이벤트가 일어날 때 실행하도록 등록한 동작입니다. 이 저장소에서 프로젝트 설정과 날씨 에이전트가 같은 Python 파일을 비동기로 부릅니다. 날씨 에이전트 쪽에는 `--agent=voice-hook-agent`라는 인자가 더 붙습니다. (출처: [프로젝트 훅 등록](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/settings.json#L83-L120), [날씨 에이전트의 훅 등록](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/agents/weather-agent.md#L14-L34))

`hooks.py`의 `main()`은 표준 입력에서 JSON을 읽어 로깅 함수를 호출한 뒤, `hook_event_name`을 바탕으로 재생할 소리를 고릅니다. 같은 도구 실행 전 이벤트라도 호출 경로에 따라 선택이 달라집니다. (출처: [진입점](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/hooks/scripts/hooks.py#L439-L470), [소리 선택 함수](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/hooks/scripts/hooks.py#L387-L405))

| `PreToolUse`가 들어온 경로 | 소리를 고르는 순서 |
| --- | --- |
| 프로젝트 훅 | 해당 이벤트를 껐는지 확인합니다. 켜져 있으면 Bash 명령에서 `git commit` 패턴을 찾고, 일치하면 전용 소리를 고릅니다. 나머지는 기본 소리로 돌아갑니다. |
| 날씨 에이전트 훅 | `--agent` 값이 있어 위의 개별 이벤트 설정 검사를 건너뛰고 에이전트용 표에서 `agent_pretooluse`를 고릅니다. |

이 분기는 에이전트 이름의 철자보다 인자에 값이 있는지를 봅니다. 또 도구 실행 실패에도 별도 소리가 배정돼 있습니다. 단순히 소리가 났다는 사실로 어떤 작업이 끝났는지는 판별할 수 없습니다. (출처: [이벤트별 소리와 명령 패턴](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/hooks/scripts/hooks.py#L29-L80), [이벤트 설정 분기](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/hooks/scripts/hooks.py#L452-L466))

소리가 나지 않을 때도 마찬가지입니다. 오디오 재생기를 찾지 못하면 `play_sound()`는 `False`를 반환합니다. 호출한 쪽은 그 반환값을 검사하지 않고 종료 코드 0으로 끝냅니다. 심지어 JSON 해석에 실패해도 표준 오류에 메시지를 남기고 0으로 종료합니다. (출처: [재생기 확인](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/hooks/scripts/hooks.py#L138-L147), [훅 종료 처리](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/hooks/scripts/hooks.py#L464-L479))

이 두 가지 실패를 나란히 놓고 보면 설계 의도가 선명해집니다. **기온을 모르면 카드를 만들 근거가 사라집니다. 스피커가 없어도 카드에 들어갈 기온은 달라지지 않습니다.** 전자에는 출력을 중단하라는 지시를 두고, 후자에는 주 작업을 방해하지 않도록 Python의 종료 방식을 정해 뒀습니다.

## 예제를 사용하기 전에 살펴볼 설정

README는 저장소에서 터미널로 `claude`를 시작하고, 열린 Claude Code 세션에서 `/weather-orchestrator`를 입력하는 순서로 안내합니다. 조회에는 Open-Meteo에 대한 네트워크 접근이 필요하고, 알림 훅은 `python3`를 호출합니다. 여기서는 외부 요청이나 파일 생성, 알림음 재생을 직접 실행하지 않았습니다. (출처: [실행 예시](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/README.md#L106-L111), [조회 대상](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/skills/weather-fetcher/SKILL.md#L19-L29), [훅 명령](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/settings.json#L84-L98))

다른 프로젝트에 옮긴다면 두 파일을 먼저 읽어 볼 만합니다.

- **권한 설정**. `.claude/settings.json`의 허용 목록에는 `Bash(*)`, `WebFetch(domain:*)` 등이 있고, 별도의 확인 목록에는 삭제 명령 등이 있습니다. 프로젝트의 모든 MCP 서버를 켜는 설정도 있습니다. 날씨 조회 예제에 필요한 범위보다 넓습니다. (출처: [권한 목록](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/settings.json#L1-L54), [프로젝트 설정](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/settings.json#L83-L85))
- **로그 설정**. 기본 설정의 `disableLogging`은 `true`입니다. 로컬 설정으로 로깅을 켜면 훅은 이벤트를 복사해 `transcript_path`와 `cwd`를 제거하고 로그 파일에 덧붙입니다. 도구 입력에 민감한 값이 있다면 이 두 필드를 뺀 뒤에도 남을 수 있습니다. (출처: [기본값](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/hooks/config/hooks-config.json#L28-L33), [로컬 설정의 우선순위와 기록 필드](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/.claude/hooks/scripts/hooks.py#L278-L350))

저장소는 MIT 라이선스를 사용합니다. 소프트웨어의 사본이나 상당 부분을 재배포할 때는 저작권 및 허가 고지를 포함해야 합니다. (출처: [LICENSE](https://github.com/shanraisshan/claude-code-best-practice/blob/589ae3a09f5912c8ed107d5bc77fbf3405c5f4bb/LICENSE#L1-L21))

## 다시 날씨 카드로 돌아와서

시계를 보여 주는 예제에서는 명령과 에이전트, 스킬에 같은 작업을 각각 어떻게 정의하는지 비교했습니다. 날씨 카드에서는 세 역할이 기온과 단위를 주고받으며 하나의 작업을 완성합니다.

이 패턴을 업무에 적용한다면 저는 먼저 **지난번 결과가 그대로 남아 있어도 이번 작업의 성공을 확인할 수 있을까?** 하고 묻겠습니다. 날씨 카드라면 관측 시각과 요청 단위를 이번 응답과 대조하는 게 한 방법입니다. 그래야 조회에 실패한 날에도 멀쩡하게 열리는 지난번 카드에 속지 않을 테니까요.

## 이 글에서 다루지 못한 부분

시간·날씨 예제와 관련 훅을 중심으로 읽었습니다. 에이전트 팀, 예약 작업, 영상 제작 엔진은 분석 범위에서 제외했습니다. Claude Code 버전별 실제 권한 적용 결과와 모델 선택도 실행으로 확인하지 않았습니다.
