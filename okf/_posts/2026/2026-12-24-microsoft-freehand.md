---
type: "Repo Review"
title: "[Repo Review] Freehand는 대화 기록을 편집한 명령을 어떻게 기억할까요?"
description: "Freehand가 모델이 편집한 대화 기록에 새 도구 호출과 결과를 합치는 과정과 API가 편집본을 거부했을 때의 복구 방식을 살펴봅니다."
date: "2026-12-24"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Python"
  - "Tools"
resource: "https://github.com/microsoft/FreeHand/tree/c7352958f512fe7b792576c13c24e6e7e1fc2909"
generated:
  by: "process:blog-review"
  at: "2026-12-24T06:04:33+09:00"
sources:
  - id: "github:microsoft/FreeHand"
    resource: "https://github.com/microsoft/FreeHand/tree/c7352958f512fe7b792576c13c24e6e7e1fc2909"
    title: "Freehand"
    author: "Microsoft Corporation"
    last_modified: "2026-12-23T09:18:24-08:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-24T06:04:33+09:00"
source_id: "microsoft/freehand"
source_revision: "c7352958f512fe7b792576c13c24e6e7e1fc2909"
source_title: "Freehand"
source_type: "repo"
source_url: "https://github.com/microsoft/FreeHand/tree/c7352958f512fe7b792576c13c24e6e7e1fc2909"
visual_sources:
  - path: "/img/reviews/2026/microsoft-freehand/loop.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L2017-L2087"
    caption: "도구를 실행하고 대화를 갱신하는 경로와 완성된 답변을 기록하는 경로입니다. 리뷰어 작성, 분석 커밋 기준."
---

## 기록을 지운 명령도 기록에 남을까요?

코딩 에이전트가 `hello.txt`를 만들고, 파일이 비어 있지 않은지 검사한 뒤, 검사 과정을 한 문장으로 요약합니다. 그런데 이 요약도 에이전트가 셸 명령을 실행해서 만들었습니다. 대화 기록을 편집한 바로 그 명령과 실행 결과는 다음 요청에 들어갈까요?

Microsoft의 Freehand 저장소에 있는 테스트는 네 번째 모델 요청에 무엇이 담겨야 하는지 보여 줍니다. **파일을 검사한 두 번째 명령은 빠지고, 기록을 편집한 세 번째 명령과 그 결과는 남습니다.** 한편 디스크에는 두 번째 명령의 출력도 남아 있어야 합니다. (출처: [대화 기록 편집 테스트](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_runtime.py#L210-L269))

Freehand는 모델에 대화를 보내고, 모델이 요청한 도구를 실행하고, 결과를 다음 요청에 넣는 프로그램입니다. 이런 프로그램을 에이전트 하니스(harness)라고 부릅니다. Freehand에서는 모델이 다음 요청에 참고할 정보, 즉 **컨텍스트**를 직접 고를 수 있습니다. 기본 프롬프트가 대화 기록 파일 `transcript.json`의 위치를 알려 주고, 모델은 평소 파일을 다룰 때 쓰는 `bash` 도구로 그 파일까지 편집합니다. (출처: [기본 프롬프트](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/prompt.md#L1-L7) · [세션 경로를 넣는 코드](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L946-L960))

이 글에서는 [분석 커밋의 Python 코드](https://github.com/microsoft/FreeHand/tree/c7352958f512fe7b792576c13c24e6e7e1fc2909)를 읽고 비대화형 명령 `freehand -p`가 새 세션을 시작하는 경로를 추적합니다. 아래 사례는 실제 모델을 대신해 정해진 응답을 돌려주는 모의 API를 사용한 테스트에서 가져왔습니다. 패키지 설치, 테스트 실행, 실제 모델 호출은 하지 않았습니다.

## 요청 한 건이 모델에 도착하기까지

![과제 파일을 읽어 모델을 호출하고, Bash 실행 후 대화 기록을 갱신해 다시 요청하거나 완성된 답변을 파일과 표준 출력으로 보내는 흐름]({{ '/img/reviews/2026/microsoft-freehand/loop.svg' | relative_url }})

새 세션의 정상 경로에서 도구 호출이 반복되는 지점과 최종 답변이 나가는 지점입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [CLI](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/cli.py#L618-L639) · [에이전트 루프](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L2017-L2087) · [결과 기록](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1782-L1789))
{: .caption}

`-p`는 터미널 대화 화면을 열지 않고 한 과제를 처리하는 옵션입니다. 예를 들어 README의 `freehand -p "fix the failing test"`를 따라가면 다음 세 단계가 보입니다. (출처: [터미널 사용 예](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/README.md#L88-L97))

1. **과제를 파일로 만듭니다.** 설치할 때 등록되는 진입점은 `freehand.cli:main`입니다. `-p`를 받으면 `run_print()`가 새 세션 디렉터리를 만들고 자격 증명 설정을 확인합니다. 폴더 신뢰 여부에 따라 프로젝트 지침의 포함 여부를 정한 다음, 작업에 필요한 배경과 요청을 `task.md`에 씁니다. (출처: [명령 등록](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/pyproject.toml#L40-L41) · [옵션 분기](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/cli.py#L1451-L1453) · [세션 생성](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/session.py#L648-L671) · [과제 작성](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/cli.py#L613-L635))
2. **첫 대화 항목을 만듭니다.** `ui.py`의 `run_headless()`가 새 세션에서 `Agent.run()`을 부릅니다. 런타임은 설정과 프롬프트를 읽고 `task.md` 전체를 사용자 메시지 하나로 변환합니다. 이 메시지를 목록 `self.items`에 담고 파일에 저장한 뒤 `run_turn()`으로 들어갑니다. (출처: [비대화형 실행](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/ui.py#L3429-L3464) · [첫 요청 준비](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1792-L1824))
3. **모델 API 형식에 맞춥니다.** `runtime/providers.py`의 Responses API 경로에서는 지시문을 `instructions`, 대화 항목을 `input`, 도구 정의를 `tools`로 분리합니다. 대화 항목 중 전송할 수 없는 일부 항목이나 ID는 걸러냅니다. 따라서 대화 파일에서 과거 메시지를 줄여도 기본 프롬프트와 도구 정의는 별도 필드로 계속 전달됩니다. (출처: [요청 본문 구성](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/providers.py#L322-L352))

README가 강조하는 ‘도구 하나’는 이 비대화형 경로에서 확인할 수 있습니다. `bash`는 명령 문자열 `command`를 필수로 받고, 시간 제한 `timeout_s`는 생략할 수 있습니다. 대화형 모드에서는 사용자 입력 처리기가 연결되어 있으면 `request_user_input`도 추가됩니다. (출처: [README의 설계 설명](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/README.md#L166-L181) · [도구 정의](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L304-L324) · [모드별 도구 선택](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L790-L795) · [입력 요청 분기](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L2059-L2065))

## 명령의 전체 출력과 모델이 보는 결과

응답이 오면 `Responses.digest()`는 대화에 보관할 항목, 실행할 도구 호출, 답변 텍스트를 나누어 돌려줍니다. 모델이 한 번에 여러 호출을 요청해도 `run_turn()`은 목록 순서대로 인자를 읽고 도구를 실행합니다. 각 결과에는 호출과 같은 `call_id`가 붙습니다. 나중에 기록을 줄일 때도 어떤 결과가 어떤 명령에 대한 것인지 이 ID로 구분할 수 있습니다. (출처: [응답 분해와 결과 형식](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/providers.py#L262-L288) · [호출별 처리](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L2037-L2074))

여기서 두 종류의 출력을 구분해야 합니다. `tool_bash()`는 명령과 표준 출력·표준 오류를 세션의 `log/outputs/` 아래 파일에 기록합니다. 모델에게 돌려줄 문자열을 만들 때는 맨 앞의 명령을 덜어 내고, 긴 출력은 앞뒤를 남긴 채 중간을 줄입니다. 기본 한도는 40,000자입니다. 생략 안내에 전체 파일 경로를 넣고 마지막에 종료 코드와 소요 시간 또는 제한 시간 초과 여부를 덧붙입니다. (출처: [저장 경로](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L727-L732) · [명령과 출력 기록](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1631-L1637) · [결과 구성](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1664-L1679) · [중간 생략 방식](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L555-L562))

즉, 모델은 대화에 들어온 짧은 결과만으로 판단하거나, 필요하면 다음 명령에서 파일을 다시 읽을 수 있습니다. 대화에서 검사 기록을 덜어 낸 뒤에도 출력 파일을 확인할 수 있는 이유입니다.

## 두 번째 명령을 지워도 세 번째 명령은 남는 이유

처음의 `hello.txt` 예제로 돌아가 보겠습니다. 테스트가 준비한 네 번의 응답과 마지막 요청에 대한 검사를 순서대로 풀어 봤습니다. (출처: [모의 API의 응답 순서](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_runtime.py#L210-L245) · [요청과 파일에 대한 검증 조건](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_runtime.py#L247-L269))

| 모델 요청 | 모의 API의 응답에 따른 동작 | 네 번째 요청에서 확인할 내용 |
| --- | --- | --- |
| 1회 | `hello.txt`에 `hello`를 쓰고 다시 읽습니다. | 첫 번째 호출과 그 결과가 유지됩니다. |
| 2회 | 부가 메시지를 출력하고 `test -s hello.txt`로 파일 크기가 0보다 큰지 검사합니다. | `call_bash_2`는 빠지고 검사 완료를 알리는 요약이 들어갑니다. |
| 3회 | 첫 단계까지 남기고 그 뒤를 요약 한 문장으로 바꿔 저장합니다. | `call_bash_3`의 호출과 결과가 함께 남습니다. |
| 4회 | 도구 호출 없이 파일 확인을 마쳤다고 답합니다. | 요약과 세 번째 결과를 본 뒤 작업을 마칩니다. |

핵심은 **세 번째 명령이 편집하는 파일에는 아직 세 번째 호출의 결과가 없다**는 점입니다. 명령이 파일을 읽을 때는 직전 저장 시점의 기록만 보입니다. 명령이 끝나면 런타임은 그 호출의 결과를 메모리에 추가합니다. 런타임은 도구 처리를 마치고 `load_transcript_if_edited(when="mid-turn")`를 호출해 두 기록을 합칩니다. (출처: [호출과 결과 추가](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L2037-L2078) · [저장 시점의 길이 기록](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1034-L1045))

다음은 Microsoft의 `runtime/agent.py`에서 파일을 해석한 직후의 분기를 발췌한 코드입니다. 앞에서 `tail`은 `self.items[self.saved_len:]`으로 잘라 둡니다. `saved_len`은 마지막으로 저장한 항목 수입니다. (출처: [편집 감지와 병합](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1047-L1074) · [MIT 라이선스](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/LICENSE#L1-L21))

```python
        before = self.saved_len
        old = self.items[:before]
        viewed = viewed_images(old, items) if when != "between turns" else None
        extra = items[before:]
        append_view = (when == "mid-turn" and bool(extra) and items[:before] == old
                       and all(_image_message(item) for item in extra))
        self.trace.edit(self.meta["turn"], when, old, items)
        self.items = self.items + extra if append_view else items + tail
        self.transcript_sha = sha(raw)
        self.edited_pending = True
```

- **일반 편집**에서는 `items + tail`을 택합니다. `items`는 방금 읽은 편집본입니다. 예제에서는 첫 단계와 요약 한 문장 뒤에 메모리에만 있던 세 번째 호출과 결과가 붙습니다. 지워진 두 번째 호출은 이전 저장분에 속하므로 `tail`을 붙여도 되살아나지 않습니다.
- **기존 기록 끝에 이미지 메시지만 추가**했다면 순서가 다릅니다. 실행 도중 원래 앞부분을 그대로 두고 이미지가 든 사용자 메시지만 추가했을 때는 `self.items + extra`를 택합니다. 현재 호출과 결과까지 그대로 둔 다음 새 이미지를 보게 됩니다. 별도의 텍스트 메시지도 함께 추가하면 다시 일반 편집으로 처리합니다. (출처: [이미지 메시지 판별](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L485-L492) · [추가·혼합·교체 순서 테스트](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_runtime.py#L432-L453))

기본 설정에서는 편집 안내 뒤에 상태 정보도 한 줄 붙습니다. 모델이 텍스트를 처리하는 단위인 토큰으로 직전 요청의 크기와 누적 사용량을 보여 주고, 경과 시간과 계산 가능한 경우 비용도 표시합니다. 테스트는 네 번째 요청에서 사라진 두 번째 명령의 부가 메시지가 `log/outputs/t002_c1.txt`에는 여전히 남아 있어야 한다고 검사합니다. (출처: [상태 표시](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1771-L1780) · [기록 저장 순서](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L2078-L2087) · [두 번째 명령의 출력 파일](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_runtime.py#L264-L269))

## 편집본을 API가 거부하면 어떻게 될까요?

파일을 읽을 수 있는지와 모델 API가 그 대화를 받아들이는지는 별개의 문제입니다. 앞의 코드 끝에서 `edited_pending`을 켜는 이유입니다.

### 파일을 JSON으로 읽을 수 없는 경우

먼저 런타임은 파일 내용의 해시를 마지막 저장 시점과 비교합니다. 달라졌다면 JSON을 읽고, 대화가 객체들로 구성된 목록인지 확인합니다. 여기서 실패하면 기존 메모리를 유지하고 편집본을 읽지 못했다는 안내를 추가합니다. 테스트에는 파일에 `not json`을 쓴 뒤 다음 요청의 첫 항목이 그대로인지 확인하는 사례가 있습니다. (출처: [파일 변경 감지](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1047-L1063) · [목록 검사](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1110-L1116) · [잘못된 JSON 테스트](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_runtime.py#L272-L286))

### 형식은 맞지만 호출과 결과의 짝이 깨진 경우

다른 테스트는 앞선 호출 없이 `call_id`가 `orphan`인 결과만 집어넣습니다. 이 항목도 JSON 객체이므로 로컬 목록 검사를 통과합니다. 모의 API는 이 결과를 발견하면 대응하는 호출이 없다는 오류를 돌려줍니다. (출처: [짝 없는 결과를 넣는 테스트](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_runtime.py#L289-L324))

이때 필요한 것이 `.state/transcript.last_good.json`입니다. 런타임은 편집본을 저장해도 `edited_pending`이 켜져 있는 동안에는 이 복구 파일을 갱신하지 않습니다. 다음 요청이 받아들여지면 표시를 해제합니다. 반대로 API 오류를 편집 거부로 판정하고 복구 파일이 있으면 그 파일에서 대화를 되살리고 오류 안내를 붙여 다시 요청합니다. (출처: [복구본을 쓰는 조건](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1034-L1045) · [오류 분류](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L575-L589) · [복구와 재시도](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1954-L1964) · [승인 대기 해제](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L2003-L2008))

이 테스트가 기대하는 요청은 원래 대화, 잘못된 편집본, 복구된 대화까지 세 번입니다. 그동안 셸 실행 횟수(`bash_calls`)는 1이어야 합니다. 복구 코드가 되돌리는 대상은 대화 항목입니다. 셸이 이미 변경한 작업 파일은 그대로 남습니다. (출처: [요청 수와 도구 실행 횟수 검사](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_runtime.py#L326-L350) · [복구 대상](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1954-L1964))

## 자동 요약을 꺼도 요약이 일어나는 조건

모델이 직접 기록을 정리하지 않으면 어떻게 될까요? Freehand는 오래된 대화를 별도 요청으로 요약하고 최근 항목은 유지하는 기능도 갖추고 있습니다. 설정 이름은 `compaction`입니다. 기본값은 `enabled: false`이지만, 모델이 한 번에 처리할 수 있는 토큰 수에 가까워지면 다음과 같이 동작합니다. (출처: [설정과 예외](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/docs/config.md#L276-L303) · [요약 진입 조건](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1497-L1513))

- 모델의 한도를 알면 기본적으로 16,384토큰을 여유분으로 빼 둡니다. 자동 요약이 꺼져 있어도 추정한 사용량이 그 경계를 **초과**하면 요약을 시도합니다. 이때 사용자가 별도로 지정한 `threshold_tokens`는 무시합니다.
- 한도를 모르고 자동 요약도 꺼져 있으면 요청 전에 비교할 기준이 없습니다. 모델 서비스가 입력 길이 초과 오류를 반환했을 때 강제 요약을 시도합니다. 요약으로 진행할 수 없으면 `context_full`로 끝날 수 있습니다. (출처: [기본값](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/compaction.py#L13) · [경계 계산](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/compaction.py#L98-L104) · [입력 길이 초과 처리](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1932-L1944))

요약할 범위는 어디까지일까요? `compaction.prepare()`는 앞에서부터 도구 호출 ID를 집합에 넣고 결과가 나타날 때마다 지웁니다. 아직 답이 없는 호출이 있으면 그 자리에서는 대화를 자르지 않습니다. 이어서 뒤에서부터 최근 20,000토큰을 남길 위치를 추정하고, 그 위치를 넘지 않는 후보 중 가장 뒤의 경계를 고릅니다. 예를 들어 기준점이 호출과 결과 사이에 걸리면 호출까지 함께 남도록 경계를 앞당길 수 있습니다. 적절한 경계가 없으면 요약을 포기합니다. (출처: [호출 ID 추적과 분할 위치](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/compaction.py#L151-L207) · [최근 기록 보존 기본값](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/docs/config.md#L276-L282))

요약 요청에는 도구가 없고, 과거 도구 결과는 건마다 처음 2,000자까지만 요약에 사용합니다. 결과가 길 때 **가운데를 덜어 내던** 일반 도구 처리와도 다릅니다. 그래서 긴 출력 끝의 오류 메시지가 처음에는 모델에 보였어도, 나중에 요약을 만드는 모델에는 전달되지 않을 수 있습니다. 요약에 쓴 토큰과 비용도 누적 사용량에 들어갑니다. (출처: [요약 요청 구성](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/compaction.py#L37-L46) · [과거 결과 잘라내기](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/compaction.py#L224-L235) · [요약 호출과 사용량 집계](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1544-L1555))

런타임은 요약 후 추정 길이가 더 짧고 요약 도중 원본이 바뀌지 않았을 때에만 전체 기록을 별도 파일에 보관하고 요약본으로 교체합니다. 이후 API가 요약본의 형식을 거부하면 요약 직전 상태를 복원하고 **그 실행을 오류로 끝냅니다.** 직접 편집했을 때처럼 자동으로 다시 요청하면 같은 요약에 비용을 거듭 지불할 수 있기 때문입니다. (출처: [교체와 원본 보관](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1574-L1597) · [요약 거부 시 중단](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1945-L1953) · [중단 조건 테스트](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/tests/test_compaction.py#L107-L137))

## 설치와 사용 전에 확인할 점

저장소는 Freehand를 알파 단계로 소개합니다. 보안 문서에 따르면 기본 실행 환경은 별도의 샌드박스나 명령별 승인 절차를 제공하지 않습니다. 셸은 사용자 권한으로 파일과 네트워크에 접근할 수 있고, 세션에는 명령이 출력한 민감한 값도 남을 수 있습니다. 프로젝트 지침을 자동으로 읽지 않도록 해도 셸의 파일 접근 권한은 유지됩니다. 문서는 신뢰하지 않는 코드를 다룰 때 컨테이너나 가상 머신을 사용하도록 안내합니다. (출처: [README 경고](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/README.md#L41-L43) · [권한과 프로젝트 신뢰 설정](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/docs/security.md#L3-L16) · [환경 변수와 세션 보관](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/docs/security.md#L28-L38))

macOS와 Linux에서 README가 안내하는 PyPI 설치 명령은 `pip install freehand-ai`입니다. Python 3.10 이상이 필요하며 설치한 뒤 사용하는 명령 이름은 `freehand`입니다. 이 설치 명령은 버전을 지정하지 않으므로 내려받는 배포판과 분석 커밋의 코드는 다를 수 있습니다. 아래는 README의 사용 예에서 비대화형 실행에 필요한 줄만 추린 것입니다. (출처: [설치 가이드](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/README.md#L67-L72) · [패키지와 Python 버전](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/pyproject.toml#L5-L25) · [터미널 예제](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/README.md#L88-L97))

```bash
freehand login
cd your/project
freehand -p "fix the failing test"
```

### 자동화에서 종료 코드 0을 해석하는 법

정상적으로 답변이 완성되면 새 세션은 `done`으로 끝납니다. 런타임이 `log/result.md`에 상태와 요약을 기록하고, 일반 `-p` 모드의 CLI는 진행 상황을 표준 오류로, 최종 요약을 표준 출력으로 보냅니다. 출력 길이 제한으로 응답이 `incomplete`이면 도구 호출이 없어도 다음 요청으로 넘어갑니다. (출처: [루프 종료 조건](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L2078-L2087) · [결과 파일](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1782-L1789) · [표준 출력 선택](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/cli.py#L604-L639))

사용 문서는 정상 종료 코드를 0으로 설명합니다. 다만 종료 코드가 0이어도 모델이 답변을 마쳤다고 단정할 수는 없습니다. 새 세션에서 `Agent.run()`이 `run_turn()`의 상태를 종료 코드 1로 바꾸는 경우는 `error`와 `stopped_usage_limit` 두 가지입니다. 반복 횟수 상한에 걸린 `stopped_max_turns`나 컨텍스트가 가득 찬 `context_full`도 이 분기에서는 0으로 돌아갑니다. 자동화에서는 `-p`에 `--json`을 추가하고 마지막 `result` 이벤트의 `status`까지 확인해야 모델의 답변 완료와 실행 제한에 따른 중단을 구별할 수 있습니다. (출처: [종료 코드 문서](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/docs/usage.md#L284-L288) · [상태를 코드로 변환하는 부분](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1809-L1824) · [반복 횟수 상한](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/runtime/agent.py#L1895-L1900) · [결과 이벤트](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/src/freehand/ui.py#L3484-L3496))

## README의 성능 비교를 읽는 범위

README의 Terminal-Bench 4 결과에서 GPT-6-astra를 쓴 Freehand의 점수는 57.1%, Codex는 54.6%입니다. 같은 벤치마크에서 GPT-6 Sol을 쓰면 각각 29.2%와 34.9%로 순서가 바뀝니다. 두 비교는 저장소 저자가 보고한 수치입니다. 모델에 따라 결과가 달라지는 만큼, 이 표만으로 대화 편집 기능 하나의 효과를 분리하기는 어렵습니다. (출처: [모델별 결과](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/README.md#L188-L215))

실험 문서도 개인 설정과 프로젝트 지침이 들어갈 수 있는 `freehand -p`와 격리된 평가 환경을 구분합니다. 평가에서는 매번 새 세션을 만들고 평가 프레임워크가 시간과 자원 제한, 채점을 담당합니다. 앞서 설명한 CLI 명령만으로 이 점수를 재현했다고 볼 수 없습니다. (출처: [벤치마크 실행 조건](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/docs/benchmarks.md#L1-L22))

저장소는 MIT 라이선스로 공개됐습니다. 자동 요약 모듈은 pi-mono의 코드를 Python으로 옮겨 조정한 부분과 해당 라이선스를 제3자 고지에 따로 명시합니다. (출처: [Freehand 라이선스](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/LICENSE#L1-L21) · [자동 요약 코드의 출처](https://github.com/microsoft/FreeHand/blob/c7352958f512fe7b792576c13c24e6e7e1fc2909/THIRD_PARTY_NOTICES.md#L137-L146))

## 정리

`hello.txt` 검사를 요약한 뒤에도 세 번째 명령의 결과가 남는 이유는 마지막 저장 시점이 대화를 두 부분으로 나누기 때문입니다. 모델은 파일에 있던 앞부분을 고쳐 쓰고, 런타임은 그 사이 생긴 호출과 결과를 뒤에 붙입니다. 그래서 모델은 다음 요청에서 이미 끝낸 검사의 세부 내역을 덜어 내면서도 방금 실행한 편집의 결과를 볼 수 있습니다. 세션의 원본 출력 파일도 남아 있어 요약에서 빠진 세부 내역을 다시 확인할 수 있습니다.

## 이 글에서 다루지 못한 부분

데스크톱·웹 화면, 편집기 연동, Harbor 평가 어댑터, Responses 이외의 제공자별 전송 구현은 상세히 분석하지 않았습니다. 실제 모델이 어떤 기록을 지울지, 요약 뒤에 작업 품질과 비용이 어떻게 달라질지도 이번 정적 분석으로 확인하지 않았습니다.
