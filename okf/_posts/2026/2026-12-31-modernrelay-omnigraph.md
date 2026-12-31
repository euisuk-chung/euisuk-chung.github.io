---
type: "Repo Review"
title: "[Repo Review] Omnigraph — 친구는 네 명인데 관계는 왜 다섯 건일까?"
description: "두 브랜치가 같은 관계를 추가한 사례로 Omnigraph에서 키가 병합 결과를 어떻게 바꾸고 그 결과가 언제 조회에 보이는지 살펴봅니다."
date: "2026-12-31"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Tools"
resource: "https://github.com/ModernRelay/omnigraph/tree/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0"
generated:
  by: "process:blog-review"
  at: "2026-12-31T06:02:44+09:00"
sources:
  - id: "github:modernrelay/omnigraph"
    resource: "https://github.com/ModernRelay/omnigraph/tree/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0"
    title: "Omnigraph"
    author: "ModernRelay"
    last_modified: "2026-12-31T04:24:19+09:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-31T06:02:44+09:00"
source_authors:
  - "ModernRelay"
source_id: "modernrelay/omnigraph"
source_revision: "f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0"
source_title: "Omnigraph"
source_type: "repo"
source_url: "https://github.com/ModernRelay/omnigraph/tree/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0"
visual_sources:
  - path: "/img/reviews/2026/modernrelay-omnigraph/merge.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5485-L5577"
    caption: "같은 관계를 두 번 추가했을 때 키 선언에 따라 달라지는 병합 결과입니다. 리뷰어 작성, 분석 커밋 기준."
---

## 친구 목록만 봐서는 모르는 일

Alice가 아는 사람은 Carol, Dave, Eve 세 명입니다. 여기에 Bob을 추가했습니다. 친구 목록을 다시 열어보니 딱 네 명이 나옵니다. 그런데 데이터베이스에서 Alice가 누군가를 안다는 기록을 세어 보니 다섯 건입니다. Bob이 두 번 들어갔습니다.

AI 에이전트 두 개가 각자 자료를 읽다가 똑같은 사실을 발견했다고 생각해 보세요. 한쪽은 공용 데이터에, 다른 쪽은 따로 떼어 놓은 작업 공간에 그 사실을 적었습니다. 나중에 두 기록을 합칠 때 한 건만 남겨도 될까요? 만약 두 에이전트가 기록한 내용이 ‘Alice가 Bob을 안다’가 아니라 ‘Alice가 Bob에게 송금했다’라면 어떨까요? 같은 두 사람 사이에서도 송금은 여러 번 일어납니다.

첫 문단의 숫자는 Omnigraph 저장소에 있는 통합 테스트의 기댓값입니다. 이 테스트에는 **친구 목록이 똑같이 네 명인데 저장한 관계도 네 건인 경우**가 하나 더 있습니다. 두 경우의 차이는 데이터 구조를 정할 때 넣은 한 줄입니다. (출처: [두 스키마와 초기 데이터](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5426-L5455) · [두 병합 테스트](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5485-L5577))

## 그래프에도 브랜치가 있습니다

Omnigraph는 사람처럼 개별 대상을 **노드**로, 두 사람을 잇는 관계를 **에지**로 저장하고 그래프의 변경 이력을 브랜치별로 관리하는 데이터베이스입니다. README는 여러 에이전트가 오랫동안 함께 일하며 같은 정보를 읽고 고치는 상황을 상정합니다. 그래프 탐색과 벡터 검색, 전문 검색을 함께 지원한다고 소개합니다. 여기서는 여러 작업자가 정보를 고치는 쪽을 보겠습니다. (출처: [README](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/README.md#L27-L42))

브랜치는 공용 그래프인 `main`에서 갈라져 나온 별도 작업 공간입니다. `feature`를 만든 뒤 그쪽에만 Bob을 추가하면 `feature`에서는 네 명이 보이고, `main`에는 여전히 세 명이 보입니다. 이때 `main`에서도 별도로 Bob을 추가하면 양쪽 모두 네 명입니다. 여기까지는 서로의 변경을 한 번도 가져오지 않았습니다. (출처: [브랜치별 쓰기와 조회](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/index.md#L3-L25) · [테스트의 두 쓰기](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5541-L5566))

이제 `feature`에서 한 작업을 `main`으로 가져옵니다. 이 과정이 병합입니다.

![두 브랜치에서 Alice가 Bob을 안다고 기록한 뒤 키 유무에 따라 총 네 건 또는 다섯 건을 저장하는 과정]({{ '/img/reviews/2026/modernrelay-omnigraph/merge.svg' | relative_url }})

같은 관계를 두 번 추가했을 때 키 선언에 따라 달라지는 병합 결과입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [병합 테스트](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5485-L5577) · [버전 공개](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L6073-L6097))
{: .caption}

## 두 사람을 한 관계의 키로 쓰면

테스트에서 관계를 정의한 부분만 가져왔습니다. `Knows`는 한 사람이 다른 사람을 안다는 뜻이고, `since`에는 언제부터 알았는지를 문자열로 적을 수 있습니다. 물음표가 있으니 비워 둬도 됩니다. (출처: [테스트 스키마 중 에지 선언](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5431-L5434))

```text
edge Knows: Person -> Person {
    since: String?
    @key(@src, @dst)
}
```

마지막 줄의 `@src`는 출발점인 Alice, `@dst`는 도착점인 Bob입니다. 이 둘을 순서대로 묶어 한 관계를 식별합니다. 어느 브랜치에서 추가하든 `Alice → Bob`이면 같은 ID가 나옵니다. 반대로 `Bob → Alice`는 다른 관계로 남습니다. (출처: [키를 정하는 규칙](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L160-L178) · [방향을 뒤집은 테스트](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5579-L5614))

여기서 헷갈리기 쉬운 선언이 `@unique`입니다. ‘두 사람 사이에 관계가 하나만 있어야 한다’는 요구만 들으면 이쪽도 맞는 것 같습니다. 그런데 병합하는 순간에 차이가 드러납니다.

| 관계에 붙인 조건 | 양쪽에서 같은 내용을 추가한 뒤 병합하면 |
| --- | --- |
| 없음 | 따로 생성된 ID 두 개를 모두 남깁니다. 기존 세 건까지 총 다섯 건입니다. |
| `@unique(@src, @dst)` | 각자 기록할 때는 한 건씩이라 성공합니다. 합치면 같은 조합이 두 건이라 `unique_violation`으로 멈춥니다. |
| `@key(@src, @dst)` | 처음부터 같은 ID입니다. 내용까지 같아 한 건으로 합쳐지고 총 네 건이 됩니다. |

`@unique`는 합친 결과에 중복이 있어도 되는지 검사합니다. `@key`는 양쪽의 어떤 기록을 서로 대조할지부터 정합니다. 그래서 같은 사실을 두 에이전트가 독립적으로 찾아낼 수 있는 상황이라면 이 차이가 중요합니다. (출처: [병합 문서의 세 가지 경우](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L160-L178))

## 친구 네 명을 돌려주는 두 가지 방법

그런데 키를 빼면 Bob은 분명 두 번 저장됐습니다. 친구 목록에 한 번만 나오는 이유는 무엇일까요? 저장소의 두 쿼리를 나란히 보면 마지막 줄에 돌려달라고 한 값은 둘 다 `$f.name`입니다. (출처: [테스트에 쓰인 GQ 쿼리](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5468-L5482))

```text
query friends() {
    match {
        $p: Person { name: "Alice" }
        $p knows $f
    }
    return { $f.name }
}

query friend_edges() {
    match {
        $p: Person { name: "Alice" }
        $p $w:knows $f
    }
    return { $f.name }
}
```

첫 번째 쿼리는 Alice에서 출발해 도착한 **사람**을 따라갑니다. 이 예에서는 이미 방문한 Bob에 다시 도착해도 한 번만 셉니다. 두 번째 쿼리는 중간에 `$w:`를 넣어 지나온 **관계 자체**에도 이름을 붙입니다. 같은 Bob으로 향해도 서로 다른 두 행을 따라가니 결과에 Bob이 두 번 들어갑니다. 반환할 항목에 `$w`를 적지 않아도 이 차이가 납니다. (출처: [대조군의 방문 처리와 결과 행 수](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5531-L5577))

따라서 이 사례에서 ‘중복 입력이 방지됐나?’를 확인하려고 친구 수만 검사하면 키를 빼먹어도 테스트를 통과합니다. 실제 테스트는 저장된 행 수와 두 쿼리의 결과 수를 **각각** 확인합니다. (출처: [키가 있을 때의 세 검사](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5520-L5528) · [키가 없을 때의 세 검사](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5568-L5576))

## 병합 코드를 따라가 보면

저장소는 Rust 워크스페이스입니다. 명령줄 도구와 서버, 그래프 엔진이 별도 패키지로 나뉘어 있습니다. 데이터 저장에는 버전을 관리하는 Lance를 쓰며, 워크스페이스는 Arrow와 DataFusion에도 의존합니다. 로컬 그래프를 대상으로 병합 명령을 입력하면 아래 경로를 거칩니다. (출처: [Cargo.toml](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/Cargo.toml#L1-L56) · [저장 형식](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/README.md#L42))

| 경로 | 맡은 일 |
| --- | --- |
| `crates/omnigraph-cli/src/main.rs`와 `app.rs` | 인자를 받아 브랜치 명령을 `run_branch`로 넘깁니다. (출처: [main.rs](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph-cli/src/main.rs#L8-L24) · [app.rs](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph-cli/src/app.rs#L823-L841)) |
| `commands/history/branch.rs`와 `client.rs` | 원본 브랜치와 병합 대상, 미리보기 여부를 읽습니다. 로컬에서는 세션에 검토 또는 실제 병합을 요청합니다. (출처: [branch.rs](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph-cli/src/commands/history/branch.rs#L87-L128) · [client.rs](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph-cli/src/client.rs#L2744-L2856)) |
| `crates/omnigraph/src/exec/merge.rs` | 비교할 버전을 정하고 변경을 합칩니다. 검사를 통과하면 결과를 담은 커밋을 반환합니다. (출처: [입력 결정](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L5236-L5277) · [결과 반환](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L6086-L6113)) |

### 1. 두 기록이 갈라지기 전으로 돌아갑니다

양쪽에 Bob이 보인다는 사실만으로는 원래 Bob이 있었는지, 각자 추가했는지 알 수 없습니다. 엔진은 두 브랜치의 현재 커밋과 **공통 조상**을 찾습니다. 이 예시에서는 친구가 세 명이던 시점이 공통 조상입니다. 이전에 병합한 적이 있다면 그 이력까지 따라가기 때문에 처음 브랜치를 만든 시점이 항상 비교 기준이 되지는 않습니다. (출처: [기준 커밋 선택](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L139-L146) · [resolve_merge_base 호출](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L5236-L5263))

이미 원본의 변경이 대상에 전부 들어 있다면 `AlreadyUpToDate`를 돌려주고 새 커밋을 만들지 않습니다. 대상의 스키마와 테이블 버전이 기준과 그대로 같다면 원본 상태를 가져오는 `FastForward` 경로가 있습니다. 이때는 대상에 새 커밋이 생깁니다. 양쪽 모두 Bob을 추가한 예시에서는 세 버전을 비교해야 합니다. (출처: [결과 유형](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L37-L54) · [조기 반환](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L5264-L5273))

### 2. 같은 ID인데 언제 알게 됐는지가 다르다면

테이블별로 한쪽 상태를 그대로 사용할 수 있는지 먼저 살핍니다. 행을 대조하는 경로에서는 같은 ID에 대해 기준, 원본, 대상의 세 행을 꺼냅니다. 해당 버전에 그 ID가 없을 수도 있습니다. 비교 규칙을 의사코드로 옮기면 다음과 같습니다. (출처: [테이블별 처리](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L5504-L5552) · [행 선택 분기](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L3024-L3054))

```text
feature가 기준과 같으면 → main의 행을 선택
main이 기준과 같으면   → feature의 행을 선택
양쪽의 새 행이 같으면   → main의 행을 선택
그 외에는             → 충돌 목록에 추가
```

두 쪽 모두 Alice와 Bob의 관계를 새로 넣고, `main`에는 `since`를 "2020"으로, `feature`에는 "2021"로 적었다고 해보겠습니다. 키는 두 사람으로 같지만 위의 처음 세 조건에 하나도 해당하지 않습니다. 기준에는 없던 ID를 양쪽에서 서로 다르게 추가했기 때문입니다.

이 경우 테스트가 기대하는 충돌 종류는 `DivergentInsert`, 대상은 `edge:Knows`, ID는 `["Alice","Bob"]`입니다. 어느 해가 맞을지 엔진이 결정하지 않습니다. 한쪽에서 관계를 삭제하고 다른 쪽에서 고친 경우에는 `DeleteVsUpdate`로 구분합니다. (출처: [연도가 다른 테스트](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/tests/integration/branching.rs#L5616-L5660) · [충돌 분류 함수](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L3224-L3251))

### 3. 언제부터 main에 보일까요?

각 행에서 어느 쪽을 남길지 결정하고 나서도 확인할 것이 있습니다. 예를 들어 한쪽에서 Bob을 지우고 다른 쪽에서 Bob으로 향하는 관계를 추가했다고 생각해 보세요. 사람과 관계는 서로 다른 행이라 각각은 선택할 수 있어도 합치고 나면 도착점이 없습니다. 문서가 `orphan_edge`라고 부르는 충돌입니다. 엔진은 병합 후보를 검증하고, 미리보기라면 이 단계에서 커밋 없이 돌아갑니다. (출처: [충돌 목록](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L124-L138) · [후보 검증과 미리보기](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L5764-L5798))

실제 병합에서는 쓰기 직전에 대상을 다시 읽습니다. 비교하는 동안 `main`이 바뀌었다면 예전 계획을 그대로 적용할 수 없습니다. 반면 `feature` 쪽은 처음 잡아 둔 버전을 쓰기 때문에 그 사이에 새 커밋이 생겨도 이번 병합에 따라 들어오지 않습니다. 같은 이름으로 브랜치를 지웠다 만들었거나 스키마가 달라졌는지도 확인합니다. (출처: [병합 직전 재검사](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L5800-L5868))

마지막으로 **그래프가 각 테이블의 어느 버전을 읽을지 적어 둔 목록**을 바꿉니다. 이 목록이 매니페스트(manifest)입니다. 엔진은 아직 예상한 버전일 때만 한 번에 목록을 교체합니다. 사람 테이블과 관계 테이블을 둘 다 고쳤다면 두 변경이 함께 보이는 시점이 바로 여기입니다. 그전까지 새 테이블 데이터를 써 두었더라도 `main`의 기존 목록은 그 데이터를 가리키지 않습니다. (출처: [공개 전 테이블 버전](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L5105-L5110) · [매니페스트 교체](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph/src/exec/merge.rs#L6073-L6097))

## 설치와 사용

README의 Homebrew 설치 방법입니다. 배포된 바이너리 버전은 이 글이 읽은 커밋과 다를 수 있습니다. (출처: [설치 안내](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/README.md#L60-L66))

```bash
brew tap ModernRelay/tap
brew install ModernRelay/tap/omnigraph
```

이미 로컬 그래프 `./graph.omni`와 브랜치 `feature`가 있다면 다음 명령으로 병합 결과를 미리 볼 수 있습니다. (출처: [미리보기 명령](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L103-L112))

```bash
omnigraph branch merge feature --into main --dry-run --target ./graph.omni --json
```

`dry_run`이 `true`이고 `commit`은 `null`인 결과라면 아직 공용 그래프가 바뀐 것은 아닙니다. 실제 반영은 `--dry-run` 없이 별도로 요청합니다. 미리보기 후 다른 작업자가 데이터를 고칠 수도 있으므로 실제 병합이 반환한 커밋까지 확인해야 합니다. (출처: [실제 병합 명령](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L3-L11) · [커밋 정보](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L50-L54))

## 병합이 끝나도 원본 브랜치가 남을 수 있습니다

기본 동작은 원본 브랜치를 보존합니다. `--delete-branch`를 요청해도 병합과 삭제는 별개입니다. 가령 병합할 버전을 정한 뒤 동료가 `feature`에 새 기록을 추가하면 삭제 조건이 맞지 않아 브랜치가 남을 수 있습니다. 이때 브랜치가 남았다는 이유로 병합을 다시 시도하기 전에 병합 결과와 삭제 오류를 따로 확인하는 편이 좋겠습니다. (출처: [삭제 조건](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/docs/user/branching/merge.md#L80-L101) · [클라이언트의 후속 처리](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/crates/omnigraph-cli/src/client.rs#L2807-L2856))

저장소는 MIT 라이선스를 사용합니다. 코드를 복제하거나 상당 부분을 재사용할 때는 저작권 표시와 허가 문구를 함께 보존해야 합니다. (출처: [LICENSE](https://github.com/ModernRelay/omnigraph/blob/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0/LICENSE#L1-L21))

## 이 글에서 다루지 못한 부분

이 글은 [ModernRelay/omnigraph의 분석 커밋](https://github.com/ModernRelay/omnigraph/tree/f57abf60e7e3af1f8fa965ce3851fe6b8a9239a0)에서 문서, 구현, 테스트 코드를 읽어 정리했습니다. 설치와 테스트를 직접 실행하지 않았습니다. 원격 서버의 접근 제어, 벡터·전문 검색의 품질, 대용량 그래프에서의 병합 비용은 검토하지 않았습니다.

## 정리

처음에 든 송금 예시로 돌아가 보겠습니다. Alice가 Bob에게 월요일과 화요일에 한 번씩 송금했다면 두 기록을 모두 남겨야 합니다. 이때는 두 사람만으로 키를 정하면 서로 다른 거래를 구별하지 못합니다. 반대로 여러 에이전트가 같은 송금 영수증을 읽었다면 영수증에 적힌 거래 번호가 같은지를 먼저 확인하고 싶습니다.

결국 에이전트에게 정보를 나눠 수집시키기 전에 먼저 정할 질문은 이겁니다. **무엇이 같아야 같은 한 건으로 볼 수 있을까요?** 친구가 네 명으로 잘 보인다는 것만으로는 그 답을 확인할 수 없습니다.
