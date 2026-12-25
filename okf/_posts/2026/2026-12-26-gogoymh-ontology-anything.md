---
type: "Repo Review"
title: "[Repo Review] Ontology Anything — 근거 없는 사실이 0건인데 관계 정밀도는 왜 61.5%일까?"
description: "Ontology Anything이 일정 파일과 주문서에서 관계를 찾고 근거를 기록하는 과정을 따라가며, 근거 없는 사실이 0건인데도 관계 정밀도가 61.5%인 이유를 살펴봅니다."
date: "2026-12-26"
tags:
  - "Repo Review"
  - "Graph"
  - "머신러닝"
  - "NLP"
  - "딥러닝"
resource: "https://github.com/gogoymh/ontology-anything/tree/2720274a770a2f660070a8c0644ffaad52756a79"
generated:
  by: "process:blog-review"
  at: "2026-12-26T06:00:43+09:00"
sources:
  - id: "github:gogoymh/ontology-anything"
    resource: "https://github.com/gogoymh/ontology-anything/tree/2720274a770a2f660070a8c0644ffaad52756a79"
    title: "Ontology Anything: Turn any data into a verified ontology"
    author: "Minhyeong Yu"
    last_modified: "2026-12-25T01:10:16Z"
status: "stable"
year: "2026"
analyzed_at: "2026-12-26T06:00:43+09:00"
source_id: "gogoymh/ontology-anything"
source_revision: "2720274a770a2f660070a8c0644ffaad52756a79"
source_title: "Ontology Anything"
source_type: "repo"
source_url: "https://github.com/gogoymh/ontology-anything/tree/2720274a770a2f660070a8c0644ffaad52756a79"
visual_sources:
  - path: "/img/reviews/2026/gogoymh-ontology-anything/evidence.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/api/mod.rs#L982-L1039"
    caption: "일정 파일과 일반 문장에서 개체와 관계를 얻는 두 경로입니다. 리뷰어 작성, 분석 커밋 기준."
---

## 회의에 초대받으면 주최자가 될까요?

회의 초대장에 Alex Chen과 Priya Natarajan이 나옵니다. 두 사람 모두 같은 행사에 이름을 올렸습니다. 그런데 “누가 회의를 잡았나요?”라고 물으면 답은 한 명입니다. 이 저장소의 예제 파일에서 Alex는 주최자(`ORGANIZER`), Priya는 참석자(`ATTENDEE`)로 적혀 있습니다. (출처: [launch.ics 8~12행](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/examples/mixed/launch.ics#L8-L12))

여기서 두 사람의 역할을 바꿔 적어도 이름은 여전히 원문에서 찾을 수 있습니다. **원문에 사람 이름과 행사명이 있는지, 두 대상을 올바른 관계로 연결했는지**는 따로 물어야 합니다.

Ontology Anything의 성능표를 읽을 때도 마찬가지입니다. 개발진은 공개 평가에서 근거 없는 사실이 2,757건 중 0건이라고 보고합니다. 같은 평가에서 출력한 관계가 정답과 일치한 비율은 61.5%입니다. 이 두 숫자가 어떻게 동시에 나올까요? (출처: [README 결과 요약](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/README.md#L20-L28), [관계 정밀도 정의](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/docs/benchmarks.md#L30-L38))

## 온톨로지와 지식 그래프를 초대장 한 장으로 이해하기

**온톨로지**는 이 데이터에 어떤 종류의 대상이 있고, 서로 어떻게 연결될 수 있는지를 정한 규칙입니다. 예를 들어 사람은 행사를 주최하고, 행사는 장소에서 열립니다. 이 규칙에 실제 이름과 행사를 채워 넣으면 **지식 그래프**가 됩니다. 대상을 점으로, 관계를 방향이 있는 화살표로 그릴 수 있습니다.

Ontology Anything은 다양한 파일에서 그 점과 화살표를 추출하고 각각의 근거를 기록하는 Rust 기반 도구입니다. 예제 초대장을 코드에 맞춰 풀어 쓰면 아래와 같습니다. (출처: [프로젝트 소개](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/README.md#L47-L62), [일정 변환 코드](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/crates/oa-convert/src/pim.rs#L296-L362))

| 출발점 | 관계 | 도착점 | 근거 |
|---|---|---|---|
| Alex Chen | 주최한다 · `ORGANIZES` | Ontology Engine launch review | 10행 |
| Priya Natarajan | 참석자로 등록됐다 · `ATTENDS` | Ontology Engine launch review | 11행 |
| Ontology Engine launch review | 열린다 · `HELD_AT` | Seoul HQ | 9행 |

README는 Alex에서 행사를 거쳐 장소까지 이어지는 예시에 10행을 표시합니다. 실제로 장소를 바꾸고 싶다면 9행을 봐야 합니다. 화살표마다 출처를 따로 보관하는 이유입니다.

## 코드를 어디서부터 읽을까

명령행에서 `extract`를 선택하면 `src/main.rs`가 설정을 읽고 엔진을 만듭니다. `--offline`이면 모델을 호출하지 않는 공급자를 등록합니다. 폴더 안의 파일을 개별 처리할 때는 파일 내용과 이름, 형식, 옵션을 `extract_one`으로 넘깁니다. (출처: [진입점](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/main.rs#L451-L470), [공급자 선택](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/main.rs#L728-L741), [파일별 처리](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/main.rs#L1627-L1659))

![일정 파일은 속성에서 바로 관계를 만들고, 일반 문장은 인용문과 양쪽 이름을 확인한 뒤 근거가 약한 관계를 보류하는 흐름]({{ '/img/reviews/2026/gogoymh-ontology-anything/evidence.svg' | relative_url }})

일정 파일과 일반 문장에서 개체와 관계를 얻는 두 경로입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [엔진의 분기](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/api/mod.rs#L982-L1039), [문장 검증](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L4101-L4118))
{: .caption}

엔진이 파일을 읽고 나서 확인하는 값은 `prebuilt`입니다. 이미 개체와 관계를 만든 부분은 `prebuilt_ir`로 넘기고, 그렇지 않은 부분은 추출 전략의 `extract`를 호출합니다. 두 결과가 만나는 `OntologyIR`은 출력 형식을 정하기 전에 쓰는 공통 자료 구조입니다. (출처: [엔진 내부 처리](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/api/mod.rs#L1020-L1039), [미리 만든 그래프 변환](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/deterministic.rs#L756-L788))

## 관계 하나가 만들어지고 검증되는 과정

### 일정 파일은 줄 번호까지 따라갈 수 있습니다

기본 빌드의 문서 변환 모듈 `oa-convert`는 `.ics` 파일의 `text/calendar` 형식을 인식하고 `pim::ics`를 호출합니다. 일정 안에 이미 역할이 표시되어 있어 이 경로에서는 언어 모델에게 주최자를 물을 필요가 없습니다. (출처: [기본 기능](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/Cargo.toml#L26-L32), [파일 형식](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/cli.rs#L139-L143), [일정 파서 선택](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/crates/oa-convert/src/structured.rs#L365-L374))

일정의 제목은 `SUMMARY`에서 가져오지만, 행사 식별에는 `UID`를 우선 사용합니다. `UID`가 없으면 제목과 시작 시각을 조합합니다. 주최자를 읽을 때는 표시 이름인 `CN`을 먼저 보고, 비어 있으면 이메일로 대체합니다. 이름이 있으면 소문자로 바꾼 이름이 사람 노드의 키가 됩니다. 이 단계에서 동명이인 두 명에게 서로 다른 이메일이 있어도 같은 키가 생길 수 있습니다. (출처: [행사 키](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/crates/oa-convert/src/pim.rs#L296-L317), [사람 키](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/crates/oa-convert/src/pim.rs#L167-L192))

이제 주최자와 행사를 잇는 화살표를 하나 넣어 보겠습니다. 아래는 변환 모듈의 `Graph::edge`를 줄여 쓴 **의사코드**입니다. (출처: [중복 관계 처리](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/crates/oa-convert/src/graph.rs#L131-L165), [인용 길이](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/crates/oa-convert/src/graph.rs#L56-L69))

```text
두 끝이 같거나 한쪽 노드가 없으면 → 관계를 만들지 않음
키 = (관계 종류, 출발 노드, 도착 노드)
근거 = (원문 위치, 앞뒤 공백을 뺀 원문 최대 300자)
같은 키가 이미 있으면
    새로운 근거이고 저장한 근거가 64개 미만이면 → 근거만 추가
    기존 관계의 번호를 반환
그 외에는 → 근거를 붙여 관계를 만들고 새 번호를 반환
```

같은 사람이 같은 행사의 주최자로 두 번 등장해도 이 그래프 안에서는 관계가 하나입니다. 반면 그 사람이 참석자 명단에도 올라 있으면 관계 종류가 달라 두 화살표가 남습니다.

`src/preprocess/structured.rs`는 이렇게 모은 인용을 `Provenance`로 바꿉니다. 줄 번호 같은 위치 정보와 발췌문을 담고 `verified`에 참을, 관계의 `confidence`에 1.0을 넣습니다. 이 코드를 보면 1.0을 실제 참석 확률로 읽을 수 없는 이유가 분명해집니다. 파서가 읽은 것은 초대장에 적힌 명단입니다. (출처: [출처와 관계 변환](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/preprocess/structured.rs#L539-L600), [위치 정보 복사](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/preprocess/document.rs#L13-L31))

### 주문서에서 주문번호와 상품명이 한참 떨어져 있다면

일반 문장은 사정이 다릅니다. 기본 전략 `grounded_v17`은 입력과 스키마에 따라 처리 방식을 고릅니다. 여기서는 모델을 사용해 사용자가 정한 개체와 관계를 찾는 `schema_driven` 경로를 보겠습니다. 별도로 조정한 평가용 스키마와 표 등에는 다른 분기 규칙이 있습니다. (출처: [기본 전략](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/mod.rs#L178-L181), [전략 선택](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/grounded_v17/mod.rs#L2106-L2118), [입력 조건](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L122-L175))

저장소의 테스트에 등장하는 주문서에는 첫 문장에 주문번호 **PO-4471**이 있습니다. 배송과 결제에 관한 문장이 지나고 다섯 번째 문장에 **Halcyon Desk Lamp 두 개**가 나옵니다. 모델이 램프가 등장하는 구절만 근거로 제시했다면 어떻게 처리할까요? (출처: [주문서 테스트](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L5053-L5082))

| 연결하려는 두 대상 | 인용문 주변에서 확인한 내용 | 테스트가 기대하는 판정 |
|---|---|---|
| PO-4471과 램프 | 상품명은 근처에 있고 번호는 같은 텍스트 조각 앞부분에 있음 | 근거를 찾았지만 약함 |
| PO-9999와 램프 | 상품명은 같고 이 주문번호는 조각 전체에 없음 | 근거를 찾지 못함 |

`ground_relation`은 인용문에서 두 이름을 찾고, 필요하면 문장 전체로 넓혀 읽습니다. 대명사가 있으면 앞뒤 문장까지 확인합니다. 한쪽 이름만 근처에 있고 다른 이름이 텍스트 조각 안의 다른 곳에 있으면 약한 근거로 표시합니다. 아예 찾지 못한 관계는 `EvidenceNotFound`로 보류합니다. (출처: [인용문 대조](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L1585-L1651), [보류 처리](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L2751-L2776))

### 추가 판정 모델이 응답하지 않으면

약한 관계를 추가 검토하도록 허용한 경우, 초기 신뢰도는 0.4입니다. 중복을 정리한 뒤에도 근거가 약하면 별도의 판정 모델에 원문과 함께 “본문이 두 대상의 이 관계를 말하고 있는가?”를 묻습니다. 한 요청에 최대 20개를 묶으며 원문은 앞에서 12,000자까지 씁니다. (출처: [설정값](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L92-L103), [질문 생성과 호출](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L3644-L3702), [처리 순서](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L4101-L4118))

여기서 두 기준이 갈립니다. 약한 관계는 판정 확률이 **0.5 이상**이어야 남습니다. 다른 관계는 판정 확률이 **0.15 미만**이면 동의가 낮다는 이유로 보류합니다. 가령 같은 0.3을 받더라도 이 단계에서 앞의 관계는 빠지고 뒤의 관계는 남습니다.

판정 모델이 없거나 API 호출에서 오류가 나면 `hold_weak`에 빈 확률표를 넘깁니다. 이때 약한 관계는 0.5 이상이라는 증거가 없어 보류됩니다. 주문서 테스트는 어디까지나 인용문을 검사하는 함수의 결과를 보여 줍니다. PO-4471과 램프의 관계가 최종 그래프까지 남았다는 뜻으로 읽으면 안 됩니다. (출처: [판정 모델이 없는 경우](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L3652-L3659), [호출 실패와 두 임곗값](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/pipeline/schema_driven/mod.rs#L3719-L3785))

### 그림으로 내보낼 때 사라지는 정보

`src/serializer/mermaid.rs`는 원본 위치를 `%% provenance` 주석에 적습니다. 따라서 그림에 보이는 화살표만 복사하면 어느 파일의 몇 번째 줄에서 왔는지 알기 어렵습니다. 발췌문 자체는 이 출력 형식에 남지 않습니다. README에 실린 `team.csv` 변환 예시에서도 원문 위치는 17개가 모두 남고 인용문은 17개가 모두 빠집니다. 형식을 고를 때 `--loss-report`로 확인할 수 있는 차이입니다. (출처: [Mermaid 출력 코드](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/serializer/mermaid.rs#L64-L122), [손실 보고 예시](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/README.md#L341-L346))

## 설치와 사용

아래는 README에서 발췌한 명령입니다. 설치와 환경 점검 후 저장소의 예제 폴더가 있는 위치에서 실행하는 순서입니다. 이 리뷰에서는 대상 코드를 설치하거나 실행하지 않았습니다. 첫 명령은 Git의 최신 코드를 설치하므로 이 글에서 읽은 커밋과 달라질 수 있습니다. (출처: [설치](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/README.md#L96-L103), [폴더 예제](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/README.md#L47-L53), [손실 보고](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/README.md#L341-L346))

```bash
cargo install --git https://github.com/gogoymh/ontology-anything
ontology-anything doctor
ontology-anything extract examples/mixed/ --offline
ontology-anything extract examples/team.csv --offline -f mermaid --loss-report
```

세 번째 명령처럼 폴더를 개별 처리하면 성공한 파일은 `file`과 `ontology`를 짝지어 기록합니다. 같은 폴더를 하나의 그래프로 보고 싶을 때 README는 `--merge`를 붙입니다. 일반 산문 파일 하나를 스키마 없이 오프라인으로 읽으려 하면 CLI가 스키마를 요구합니다. (출처: [파일별 결과](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/main.rs#L1654-L1665), [병합 예제](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/README.md#L110-L118), [오프라인 조건](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/main.rs#L632-L645))

## 근거 없는 사실 0건과 관계 정밀도 61.5%

앞의 주문서 예제는 추출 도중 어떤 관계를 남길지에 관한 이야기였습니다. 성능표는 이미 나온 결과를 별도 채점 코드로 평가합니다. 여기서 정답 관계를 맞히려면 **관계의 종류와 방향, 두 대상**이 정답 데이터에 맞아야 합니다. 이미 맞힌 관계를 한 번 더 내놓아도 중복 오답입니다.

반면 정답과 맞지 않는 관계를 ‘근거 없음’으로 집계할 때는 두 이름이 등장한 문장의 번호 차이를 봅니다. 차이가 2 이하인 조합이 하나라도 있으면 이 항목에 넣지 않습니다. 예컨대 같은 문장에 주최자와 행사 이름이 함께 있다면 둘 사이의 관계를 잘못 붙여도 이 근접성 검사를 통과할 수 있습니다. 개체만 채점할 때는 오답인 이름이 원문에서도 발견되지 않는 경우를 셉니다. (출처: [개체 채점](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/bench/accuracy.rs#L206-L216), [관계 채점](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/bench/accuracy.rs#L248-L290))

개발진은 7개 언어의 공개 자료 네 종류를 200개 문서 단위로 묶어 평가했습니다. 개발 중 결과를 볼 수 있었던 평가 세트와, 같은 자료에서 따로 떼어 튜닝에 사용하지 않은 200개 문서의 결과를 비교하면 차이가 더 잘 보입니다. (출처: [평가 구성](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/docs/benchmarks.md#L8-L12), [두 평가 세트 비교](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/docs/benchmarks.md#L38-L56))

| `grounded_v17` 보고값 | 개발 중 확인한 평가 세트 | 별도 보류 세트 |
|---|---:|---:|
| 근거 없음으로 분류한 사실 | 0 / 2,757 | 0 / 2,653 |
| 관계 정밀도 | 61.5% | 55.3% |
| 평균 F1 | 0.713 | 0.644 |

F1은 출력한 답 중 맞은 비율인 정밀도와 정답 중 찾아낸 비율인 재현율을 함께 보는 지표입니다. 여기서 ‘근거 없음’의 분모에는 개체와 관계가 모두 들어가고, 관계 정밀도의 분모에는 출력한 관계만 들어갑니다. 두 평가에서 근거 없음은 똑같이 0건이지만 관계 정밀도는 6.2%포인트 차이가 납니다. (출처: [F1 계산](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/bench/accuracy.rs#L45-L79), [사실 집계](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/src/bench/accuracy.rs#L324-L342), [공개 평가 건수](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/README.md#L20-L28))

## 다시 초대장으로 돌아가면

이 프로젝트에서 가장 유용해 보인 부분은 그래프의 화살표 하나를 원문까지 거슬러 올라갈 수 있다는 점입니다. Priya를 주최자로 표시한 그래프를 받았다면, 이름이 실제로 존재한다는 확인에서 한 걸음 더 가야 합니다. 초대장 11행을 열어 보면 그 이름 바로 앞에 `ATTENDEE`라고 적혀 있습니다. 관계가 틀렸다는 단서도 그 한 줄에 들어 있습니다.

### 이 글에서 다루지 못한 부분

분석 범위는 [2026년 12월 25일 커밋](https://github.com/gogoymh/ontology-anything/tree/2720274a770a2f660070a8c0644ffaad52756a79)의 일정 파서, 일반 문장의 관계 검증, Mermaid 출력과 채점 코드입니다. 영상·오디오 추출, HTTP·gRPC 서버 운영, 각 전략의 벤치마크 재현은 다루지 않았습니다. 저장소의 라이선스는 [Apache 2.0](https://github.com/gogoymh/ontology-anything/blob/2720274a770a2f660070a8c0644ffaad52756a79/LICENSE#L1-L10)입니다.
