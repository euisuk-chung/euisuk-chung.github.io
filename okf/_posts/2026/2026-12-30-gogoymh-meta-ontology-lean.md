---
type: "Repo Review"
title: "[Repo Review] Meta Ontology Lean — 두 이미지 속성을 한 방향으로만 연결한 이유"
description: "Meta Ontology Lean이 두 이미지 속성을 잇는 AI 제안에서 새 규칙을 찾아내고 한 방향만 남기는 과정과 Lean이 증명한 범위를 살펴봅니다."
date: "2026-12-30"
tags:
  - "Repo Review"
  - "Tools"
  - "알고리즘"
resource: "https://github.com/gogoymh/meta-ontology-lean/tree/1f95ad1e70801153b7d3419c873cee366a013222"
generated:
  by: "process:blog-review"
  at: "2026-12-30T06:05:05+09:00"
sources:
  - id: "github:gogoymh/meta-ontology-lean"
    resource: "https://github.com/gogoymh/meta-ontology-lean/tree/1f95ad1e70801153b7d3419c873cee366a013222"
    title: "Meta Ontology Lean: Connect ontologies across communities, with Lean as a judge"
    author: "Minhyeong Yu"
    last_modified: "2026-12-29T00:07:00+09:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-30T06:05:05+09:00"
source_authors:
  - "Minhyeong Yu"
source_id: "gogoymh/meta-ontology-lean"
source_revision: "1f95ad1e70801153b7d3419c873cee366a013222"
source_title: "Meta Ontology Lean: Connect ontologies across communities, with Lean as a judge"
source_type: "repo"
source_url: "https://github.com/gogoymh/meta-ontology-lean/tree/1f95ad1e70801153b7d3419c873cee366a013222"
visual_sources:
  - path: "/img/reviews/2026/gogoymh-meta-ontology-lean/check.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/CheckCmd.lean#L128-L182"
    caption: "왼쪽은 엔진이 남긴 매핑, 오른쪽은 Lean이 확인한 원래 제안의 효과입니다. 리뷰어 작성, 분석 커밋 기준."
---

## 이미지 주소도 모두 창작물일까요?

Schema.org의 `image` 속성에는 이미지 주소(URL)나 이미지를 자세히 설명한 `ImageObject`를 넣을 수 있습니다. 다른 어휘 체계인 FOAF(Friend of a Friend)에서는 `depiction`이라는 속성으로 어떤 대상을 그린 이미지를 가리킵니다. 두 속성이 비슷해 보여서 서로 바꿔 써도 된다고 선언하면 어떤 일이 생길까요? (출처: [Schema.org의 image](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/vendor/schema.org/schemaorg-current-https.nt#L11415-L11421) · [FOAF 소개](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/vendor/foaf/foaf.nt#L10-L11) · [FOAF의 depiction](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/vendor/foaf/foaf.nt#L179-L186))

Meta Ontology Lean의 데모에는 두 속성을 같다고 본 AI의 제안이 있습니다. 이 제안을 다른 매핑과 함께 적용하면 새로운 규칙이 생깁니다. **`image`가 가리키는 값은 모두 창작물(`CreativeWork`)이어야 합니다.** 데모 보고서는 결국 `depiction`으로 연결한 두 대상은 `image`로도 연결할 수 있다는 방향만 남깁니다. (출처: [AI의 제안](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/mappings/ai.json#L20) · [새로 생긴 규칙과 조치](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1870-L1892))

온톨로지는 어떤 종류의 대상이 있고 그 사이에 어떤 관계가 성립하는지 정리한 규칙 체계입니다. 서로 다른 온톨로지의 용어를 연결하는 약속을 **매핑**이라고 합니다. Meta Ontology Lean은 매핑을 적용했을 때 생기는 모순과 추가 규칙을 찾고, 그 근거를 증명 언어 Lean 4로 확인하는 도구입니다. 여기서는 저장소에 들어 있는 데모 입력과 예상 보고서를 기준으로 `check` 명령의 구현을 따라갑니다. (출처: [프로젝트 소개](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/README.md#L24-L26) · [검사와 보고서 생성](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/CheckCmd.lean#L128-L159))

![두 속성을 같다고 가정하면 image 값의 분류가 달라져, 보고서에는 한 방향으로 좁힌 매핑과 원래 가정의 효과를 증명한 항목이 따로 남습니다.]({{ '/img/reviews/2026/gogoymh-meta-ontology-lean/check.svg' | relative_url }})

왼쪽은 엔진이 남긴 매핑, 오른쪽은 Lean이 확인한 원래 제안의 효과입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [검사 흐름](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/CheckCmd.lean#L128-L182) · [매핑 결과](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1141-L1162) · [규칙 판정](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1790-L1806))
{: .caption}

## 같은 속성이라는 제안을 코드로 옮기면

`Main.lean`은 `check demo`를 받아 `runCheckCmd`를 거쳐 `runCheck`에 폴더를 넘깁니다. `Read/Workspace.lean`의 `loadWorkspace`는 `ontologies/`에서 각 온톨로지를, `layers/`에서 공통 개념을 읽습니다. 그 뒤 `mappings/`에서 제안을, `decisions/`에서 앞서 내린 결정을 읽습니다. 데모에서 AI의 역할은 제안 파일에 이미 기록되어 있습니다. 이 경로에서는 새로 모델을 호출할 필요가 없습니다. (출처: [명령 분기](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/Main.lean#L369-L374) · [입력 폴더 전달](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/Main.lean#L140-L145) · [작업 폴더 읽기](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Read/Workspace.lean#L762-L791))

`ai.json`의 20번째 줄을 보면 출발점이 `foaf:depiction`, 도착점이 `schema.org:image`, 관계가 `same`, 신뢰도가 0.6입니다. `readProposals`는 두 이름을 내부 번호로 바꾸고, `addCand`는 같은 쌍을 지지하는 근거를 합칩니다. 예를 들어 `Document`와 `CreativeWork`의 경우 AI 제안과 FOAF의 직접 선언이 한 후보에 함께 기록됩니다. (출처: [데모 제안 두 건](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/mappings/ai.json#L9-L20) · [이름과 제안 해석](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Read/Workspace.lean#L183-L223) · [후보 통합](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L145-L163) · [합쳐진 근거](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L949-L979))

이제 `Engine/Check.lean`의 `mappingRules`가 두 속성에 대한 제안을 실제 추론에 쓸 규칙으로 바꿉니다. 표에서 화살표는 왼쪽 속성으로 연결된 모든 대상 쌍이 오른쪽 속성으로도 연결된다는 뜻입니다. 세 경우 모두 단위가 같다는 `sameUnit` 규칙도 추가됩니다. (출처: [속성과 클래스의 매핑 규칙](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Check.lean#L222-L243))

| 제안한 관계 | 추가되는 속성 규칙 |
| --- | --- |
| `same` | `depiction → image`와 `image → depiction` |
| `narrower` | `depiction → image` |
| `broader` | `image → depiction` |

## 어느 방향에서 새 규칙이 생길까요?

보고서의 `items`에서 식별자가 `061b7d5d12c7`인 항목을 보겠습니다. 임의의 대상 A가 `image`로 B를 가리킨다고 놓고, 보고서의 다섯 규칙을 추론 순서로 다시 배열하면 다음과 같습니다. (출처: [다섯 규칙과 각각의 반례](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1808-L1864) · [검사한 명제](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1875-L1889))

| 단계 | 적용한 규칙 | 새로 알게 된 사실 |
| --- | --- | --- |
| 1 | `same`이 추가한 `image → depiction` | A가 `depiction`으로 B를 가리킵니다. |
| 2 | FOAF에서 `depiction`과 `depicts`는 역관계입니다. | B가 `depicts`로 A를 가리킵니다. |
| 3 | `depicts`의 주어는 `Image`입니다. | B는 이미지입니다. |
| 4 | FOAF의 `Image`는 `Document`에 속합니다. | B는 문서입니다. |
| 5 | 별도 매핑이 `Document → CreativeWork`를 허용합니다. | B는 창작물입니다. |

이때 필요한 방향은 첫 줄의 **`image → depiction`**입니다. 반대쪽만 남기면 `image`에서 출발한 추론은 첫 단계부터 진행되지 않습니다. `newRulesOfProp`은 이런 변화를 찾기 위해 병합 후 속성값에 붙는 분류와 원래 온톨로지에서 얻을 수 있는 분류를 비교합니다. 새 분류의 근거를 찾으면 어떤 속성의 값이 어느 클래스(대상의 종류)에 속하는지 나타내는 `rng` 규칙을 기록합니다. (출처: [속성값의 분류 비교](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Check.lean#L623-L642) · [보고서의 prop:rng 항목](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1877-L1883))

### 여러 제안 중 어떤 것을 바꿀까

이 사례의 첫 단계와 마지막 단계에는 서로 다른 매핑이 쓰였습니다. 그렇다면 어느 쪽을 바꿔야 할까요? `analyze`는 사람의 결정, 양쪽의 공통 선언, 데이터에서 얻은 관계를 신뢰할 근거로 분류합니다. 그 밖의 `same` 후보 중 1차 검사를 통과한 것을 임시로 모아 둡니다. 엔진은 다음 후보를 검사할 때 이 임시 매핑을 전제에서 제외합니다. (출처: [신뢰 조건](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L139-L143) · [임시 후보 등록](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L1045-L1047) · [기본 규칙과 임시 후보 분리](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L1093-L1104))

`minimalWeakening`은 임시 후보까지 합쳤을 때 문제가 생기면 각 문제의 근거에 등장하는 후보들을 모읍니다. 아직 남은 문제에 가장 자주 등장하는 후보부터 잠시 빼고, 횟수가 같으면 근거가 약한 쪽을 먼저 뺍니다. 그 뒤 근거가 강한 순서로 `same`을 복구할 수 있는지 다시 검사합니다. 이 과정은 매 단계에서 하나씩 고르는 탐욕 알고리즘입니다. 함수명만 보고 전체 변경 개수가 언제나 최소라고 해석하기는 어렵습니다. (출처: [문제별 후보 수집과 선택](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L659-L701) · [재검사와 복구](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L709-L746) · [근거의 우선순위](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L1106-L1113))

아래는 재검사 뒤에도 관계를 약하게 바꿔야 하는 **두 속성**에 대해 `weakenOnce`의 분기를 정리한 의사코드입니다. 이때 기각 사유는 규칙에 의한 반박, 새 규칙의 발생, 데이터와의 불일치입니다. 클래스끼리 일부가 겹친다는 `overlaps`는 속성에 적용할 규칙이 없어서 이 분기에서 제외됩니다. (출처: [관계별 검사와 선택](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L490-L511) · [기각 조건](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Check.lean#L366-L374) · [속성의 overlaps 처리](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Check.lean#L222-L236))

```text
정방향 통과 = 나머지 매핑에 narrower를 더해도 기각되지 않음
역방향 통과 = 나머지 매핑에 broader를 더해도 기각되지 않음

정방향만 통과하면  narrower를 유지
역방향만 통과하면  broader를 유지
양쪽 다 통과하면   방향 선택을 사람에게 남김
양쪽 다 실패하면   두 속성을 연결하지 않음
```

데모 보고서에는 `depiction` 쪽에 `weakened_new_rule`이 기록되고 `Document` 쪽은 `same`으로 남았습니다. `narrower`는 여기서 한 방향의 포함 관계만 규칙으로 추가했다는 뜻입니다. 실제 데이터에서 두 속성의 범위가 서로 다르다는 사례까지 찾았다는 뜻은 아닙니다. 보고서에서 두 속성의 공통 사례 수와 각 한쪽에만 있는 사례 수는 모두 0입니다. (출처: [속성 매핑 결과](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1141-L1172) · [클래스 매핑 결과](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L949-L970))

## Lean이 증명한 문장은 무엇일까요?

보고서를 읽을 때는 `mappings`의 **어떤 연결을 남겼는가**와 `items`의 **어떤 가정에서 무엇이 따라오는가**를 구분해야 합니다. 앞의 매핑에는 `execution check`가 붙고, 뒤의 판정은 Lean 커널이 증명을 확인했을 때 `kernel proof`로 기록됩니다. 커널은 작성된 증명이 주어진 전제에서 결론을 올바르게 이끌어 내는지 확인하는 Lean의 핵심 부분입니다. (출처: [매핑의 검증 수준](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Report.lean#L920-L939) · [항목별 검증 수준](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Report.lean#L990-L1008) · [커널에 제출하는 정리](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Report.lean#L437-L466))

`Report.lean`은 항목별로 규칙 목록과 명제를 넣은 정리를 생성합니다. 반례가 있는 경우 그 반례가 전제를 만족하면서 명제를 깨는지도 검사합니다. 생성된 정리마다 의존하는 공리, 즉 증명 없이 받아들인 가정의 목록을 출력하고, 허용된 세 공리 외에 다른 공리가 있거나 목록을 읽지 못하면 커널 증명으로 인정하지 않습니다. (출처: [정리와 반례 생성](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Report.lean#L443-L466) · [표준 공리 목록](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Report.lean#L52-L59) · [공리 검사](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Report.lean#L94-L115))

### 같은 명제에 증명과 반례가 함께 있는 이유

`judgeWith`는 주어진 깊이에서 명제를 이끌어 낼 수 있으면 `proved`를 돌려줍니다. 실패하면 유한한 가상 세계를 만들어 그 안에서 **전제는 모두 참인데 결론만 거짓**일 수 있는지 검사합니다. 이 조건을 만족하는 반례를 찾으면 `refuted`, 둘 다 확인하지 못하면 `unknown`입니다. `ownVerdict`는 원래 온톨로지를 검사할 때 용어 주변의 규칙을 골라 깊이를 늘려 가며 시도하고, 필요하면 별도의 반례 탐색도 합니다. (출처: [판정기와 반례 조건](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Logic/Judge.lean#L1230-L1242) · [원래 규칙을 고르는 과정](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Items.lean#L288-L309))

데모에는 “모든 `image` 값은 `CreativeWork`다”라는 한 문장에 대해 다음 두 판정이 함께 남습니다. 둘 다 `kernel proof`입니다. (출처: [실제 판정 두 건](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1790-L1806) · [속성 규칙에 대한 정리](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Theorems.lean#L82-L96))

| 전제 | 판정 | 의미 |
| --- | --- | --- |
| 원래 `same` 제안을 포함한 다섯 규칙 | `proved` | 이 규칙들을 모두 만족하는 어떤 경우에도 결론이 성립합니다. |
| Schema.org에서 해당 용어 주변의 규칙만 추린 집합 | `refuted` | 추린 규칙들을 모두 만족하면서 `image` 값이 창작물이 아닌 경우가 하나 이상 있습니다. |

두 번째 판정의 범위는 보고서에 `rules near these terms`로 표시됩니다. 반례는 가상 사례입니다. 실제 웹에서 창작물이 아닌 이미지 주소를 수집했다거나 Schema.org 전체에서 같은 반례가 성립한다고까지 말할 수는 없습니다. (출처: [판정 범위 설정](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Items.lean#L466-L479) · [가상 사례의 내용](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1881-L1890))

### 다섯 규칙이 모두 필요한데 네 단계로도 설명되는 이유

보고서의 `minimality`도 `proved`입니다. `sharpen`은 규칙을 하나씩 빼면서 나머지 규칙은 지키고 결론은 깨는 반례를 찾습니다. 예를 들어 첫 단계의 `image → depiction`을 빼면, 0번 대상이 2번 대상을 `image`로 가리키는 관계 하나만 있고 어느 대상에도 분류가 붙지 않은 경우가 반례가 됩니다. 나머지 네 규칙은 모두 지켜지지만 2번 대상은 창작물이 아닙니다. (출처: [한 규칙씩 빼는 코드](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Items.lean#L384-L410) · [해당 반례의 관계와 분류](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1820-L1828) · [최소성 검사 결과](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1865-L1869))

그런데 FOAF 원문 185번째 줄에는 `depiction`의 값이 곧 `Image`라는 규칙도 있습니다. 이 규칙을 가져오면 표의 2단계와 3단계를 한 단계로 줄일 수 있습니다. 그래도 최소성 증명은 유효합니다. `minimal_of_witnesses`의 결론은 **선택한 다섯 규칙 중 일부만으로는 같은 결론을 낼 수 없다**는 것입니다. 다른 규칙을 새로 가져와 만든 네 단계의 설명은 그 다섯 규칙의 부분집합이 아닙니다. (출처: [FOAF의 직접 범위 규칙](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/vendor/foaf/foaf.nt#L185-L191) · [범위 규칙을 읽는 코드](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Read/Rdf.lean#L775-L782) · [최소성 정리의 조건](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Logic/Minimal.lean#L19-L34))

## 사람에게 남는 판단

엔진은 원래 제안이 검사를 통과해도 연결 대상을 다른 용어로 바꿔 같은 검사를 반복합니다. 이때 기각한 대체 후보 수가 `power.caught`입니다. 데모에서 `core:Agent`와 `dcterms:Agent`의 관계는 `same`으로 남지만 대체 후보 12개도 모두 통과합니다. 그래서 두 용어를 같은 것으로 확정할 근거가 부족하다는 `unconfirmed`와 그 이유인 `power_zero`가 붙습니다. (출처: [대체 후보 생성과 검사](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L1190-L1225) · [Agent 판정](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L181-L202))

반면 `depiction`과 `image`는 대체 속성 8개 중 하나도 기각하지 못했는데도 `difference`입니다. `sameReason`의 `power_zero`는 `same`을 `match`로 확정할 때 적용하는 조건이기 때문입니다. 여기서 `difference`는 한 방향의 연결을 남겼다는 뜻으로 읽어야 합니다. 대체 속성들과 비교해 `image`가 유일하게 적합하다는 보장은 없습니다. (출처: [속성 8개 검사 결과](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1153-L1162) · [same의 보류 조건](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Logic/MatchRule.lean#L85-L93) · [관계별 상태 부여](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L1326-L1337))

실제로 새 규칙을 받아들여도 되는지는 온톨로지를 관리하는 사람이 판단할 수 있습니다. `decisions/`에 사람이 관계를 지정하면 엔진은 그 관계만 시도하고, 새 규칙만 생기는 경우 `kept_decision_new_rule`로 이유를 남기며 유지합니다. 반대로 규칙이나 데이터가 그 결정을 반박하면 `conflict`가 될 수 있습니다. `by`가 AI로 표시된 매핑은 이 폴더에서 사람의 결정으로 채택되지 않습니다. (출처: [결정 파일 처리](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Read/Workspace.lean#L697-L709) · [시도할 관계 선택](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L974-L988) · [사람의 결정 유지 조건](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L1050-L1067) · [충돌 분류](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Run.lean#L1291-L1296))

## 설치와 보고서 확인

저장소는 Lean 4.36.0을 지정하고 Lake 패키지 목록은 비어 있습니다. README는 Lean 버전 관리 도구인 elan을 사용하면 처음에 해당 버전이 설치된다고 설명합니다. 저장소 루트에서 라이브러리와 실행 파일을 빌드하고 데모를 검사하는 명령은 다음과 같습니다. 이 리뷰에서는 소스와 저장된 결과만 대조했으며 빌드와 실행은 하지 않았습니다. (출처: [도구 버전](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/lean-toolchain#L1) · [패키지 목록](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/lake-manifest.json#L1-L6) · [빌드 대상](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/lakefile.toml#L1-L15) · [README 사용법](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/README.md#L83-L97))

```sh
lake build
lake exe meta-ontology check demo
```

`out/report.md`에서 설명을 읽고 `out/report.json`에서 `mappings`와 `items`를 대조할 수 있습니다. 기본 설정은 커널 검사를 켜지만 `--no-kernel`로 생략할 수 있습니다. 도구 경로를 찾지 못해도 `proofs/Proofs.lean` 파일이 남을 수 있으므로 실제 검증 수준은 보고서의 `level`에서 확인해야 합니다. (출처: [출력 파일 작성](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/CheckCmd.lean#L188-L207) · [기본 설정](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/Main.lean#L68-L81) · [커널 검사 분기](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/CheckCmd.lean#L158-L160) · [도구 경로를 찾지 못한 경우](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/Report.lean#L640-L649))

데모의 예상 보고서에는 47건 중 `match` 5건, `difference` 14건, `unconfirmed` 28건, `conflict` 0건이 기록돼 있습니다. 종료 코드가 0이어도 미확정 매핑이 남을 수 있습니다. 엔진은 매핑 충돌, 매핑과 무관한 충돌 항목, 사실 간 충돌을 합산해 종료 코드 1을 정하고, 데이터의 제약 위반은 따로 보고합니다. (출처: [데모 요약](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/expected/report.json#L1-L17) · [종료 코드 계산](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/MetaOntology/Engine/CheckCmd.lean#L212-L227))

프로젝트 코드는 MIT 라이선스를 따릅니다. 동봉된 표준 데이터에는 별도 조건이 있습니다. Schema.org 30.1은 CC BY-SA 3.0, Dan Brickley와 Libby Miller의 FOAF 0.99는 CC BY 1.0, DCMI의 용어 자료는 CC BY 4.0입니다. (출처: [코드 라이선스](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/LICENSE#L1-L21) · [표준 데이터별 출처와 라이선스](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/demo/vendor/README.md#L3-L15))

## 이 글에서 다루지 못한 부분

이번 분석은 `check`가 FOAF와 Schema.org의 속성 매핑을 평가하는 경로에 집중했습니다. 개별 입력 형식의 파서 전체, 형식 변환 손실 검사, 버전 차이 분석, 증분 실행과 독립 인증서 검증은 상세히 다루지 않았습니다. (출처: [명령 목록](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/Main.lean#L44-L59) · [별도 검증기](https://github.com/gogoymh/meta-ontology-lean/blob/1f95ad1e70801153b7d3419c873cee366a013222/lakefile.toml#L13-L15))

## 정리

`depiction`과 `image`를 연결할 때 달라지는 것은 기존 데이터를 해석하는 방식입니다. 양방향으로 연결하면 `image` 값에 창작물이라는 분류가 따라오고, 한 방향만 남기면 그 추론의 첫 단계가 사라집니다. Lean이 증명한 것은 특정 전제에서 그 분류가 반드시 따라온다는 사실입니다. 그 전제를 두 온톨로지의 공통 약속으로 삼을지는 사람이 결정할 문제입니다.
