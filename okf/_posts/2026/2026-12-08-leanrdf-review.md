---
type: "Repo Review"
title: "[Repo Review] LeanRDF — 그래프가 답을 찾은 뒤, Lean은 무엇을 증명할까요?"
description: "LeanRDF가 그래프에서 증명서를 만들고 Lean으로 함의와 반례를 검사하는 흐름을 반려동물 예제로 따라갑니다."
date: "2026-12-08"
tags:
  - "Repo Review"
  - "Graph"
  - "수학"
  - "Tools"
resource: "https://github.com/Volland/rdf-lean/tree/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec"
generated:
  by: "process:blog-review"
  at: "2026-12-08T06:01:17+09:00"
sources:
  - id: "volland/rdf-lean@8a9067a5d21254a2d280a4b2b4524a6aea2a5eec"
    resource: "https://github.com/Volland/rdf-lean/tree/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec"
    title: "LeanRDF"
status: "stable"
year: "2026"
analyzed_at: "2026-12-08T06:01:17+09:00"
source_id: "volland/rdf-lean"
source_revision: "8a9067a5d21254a2d280a4b2b4524a6aea2a5eec"
source_type: "repo"
source_url: "https://github.com/Volland/rdf-lean/tree/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec"
visual_sources:
  - path: "/img/reviews/2026/leanrdf-review/certificate-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Demo.lean#L173-L212"
    caption: "LeanRDF의 질의 탐색, 증명서 재검증, 반례 판정 흐름. 리뷰어 작성, 분석 커밋 기준."
---

## 고양이가 포유류라는 답에 근거를 붙이려면

그래프에 ‘밥은 톰을 반려동물로 둔다’와 ‘톰은 고양이다’가 적혀 있다고 해볼게요. 여기에 ‘고양이는 포유류다’, ‘반려동물을 두는 주체는 사람이다’라는 규칙까지 있다면 ‘포유류를 반려동물로 둔 사람이 있다’는 질문에 답할 수 있습니다. LeanRDF는 이때 어떤 사실과 규칙을 써서 답에 도달했는지 **다른 프로그램도 검사할 수 있는 증명서**로 남깁니다. (출처: [반려동물 데이터](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/examples/pets.nt#L2-L12) · [질의 그래프](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/examples/query-mammal-owner.nt#L1-L4) · [프로젝트 소개](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/README.md#L7-L11))

RDF는 사실을 주어·술어·목적어의 세 항으로 표현합니다. RDFS는 여기에 클래스의 상하 관계와 속성이 적용되는 범위 등의 의미를 부여합니다. 이 글에서 **함의**는 입력 그래프가 참인 모든 RDFS 해석에서 질의 그래프도 참이라는 뜻입니다. 저장소의 Lean 정의에서 이 ‘모든 해석’이 중요합니다. 탐색은 한 가지 유도 경로를 찾고, 검사를 통과한 경로가 모든 해석에 통한다는 연결은 Lean 정리가 맡습니다. (출처: [RDFS 함의의 Lean 정의](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Semantics/Entails.lean#L14-L28) · [질의 검사 정리](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Check.lean#L246-L266))

## 그래프에서 질의에 필요한 증명서만 추리기

![입력 RDF 그래프에서 Elpi가 증명서를 만들고 Lean 검사기가 검증합니다. 탐색 중단과 검증된 반례는 서로 다른 결과입니다.]({{ '/img/reviews/2026/leanrdf-review/certificate-flow.svg' | relative_url }})

LeanRDF의 질의 탐색과 독립 재검사, 반례 판정 흐름. 리뷰어가 분석 커밋을 바탕으로 그렸습니다. (출처: [데모 실행 경로](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Demo.lean#L173-L212) · [독립 검사기](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/check/LeanRDFCheck/Cli.lean#L144-L195) · [반례 경로](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Demo.lean#L145-L168))
{: .caption}

`leanrdf-demo`는 데이터와 질의 파일 두 개를 N-Triples로 파싱합니다. 기본 해석은 RDFS이며, `program`이 규칙을 Elpi 절로 옮긴 다음 `saturateWith`가 기존 사실에 새 규칙을 적용해 도달 가능한 사실과 유도 경로를 모읍니다. 새 사실이 추가되지 않는 라운드까지 진행하고, 회차별 실행량·전체 실행량·유도한 트리플 수에 제한을 둡니다. 전이 관계가 커지면 Lean 쪽에서 닫힘을 계산하거나, 일부 RDFS 전이 쌍을 질의에 필요할 때 구체화하는 경로도 있습니다. (출처: [입력과 기본 규칙](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Demo.lean#L31-L102) · [Elpi 규칙 컴파일](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Saturate.lean#L401-L431) · [포화와 전이 처리](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Saturate.lean#L978-L1031) · [질의별 전이 쌍 복원](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Certify.lean#L115-L135))

아래는 저장소에 들어 있는 질의 파일 세 줄입니다. `_:owner`와 `_:pet`은 이름을 아직 특정하지 않은 빈 노드입니다. 같은 빈 노드가 여러 번 나오면 같은 대상을 써서 세 조건을 함께 만족해야 합니다. (출처: [N-Triples 질의 원문](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/examples/query-mammal-owner.nt#L1-L4) · [한 매핑으로 질의 트리플을 검사하는 코드](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Check.lean#L233-L244))

```ntriples
_:owner <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://example.org/Person> .
_:owner <http://example.org/hasPet> _:pet .
_:pet <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://example.org/Mammal> .
```

| 질의에 필요한 사실 | 증명서가 가리키는 근거 |
| --- | --- |
| 밥은 사람이다 | `rdfs2`가 `hasPet`의 주어 클래스가 `Person`이라는 선언과 밥의 반려동물 관계를 결합합니다. |
| 밥은 톰을 반려동물로 둔다 | 입력 그래프의 사실을 그대로 씁니다. |
| 톰은 포유류다 | `rdfs9`가 톰의 `Cat` 타입과 `Cat`이 `Mammal`의 하위 클래스라는 선언을 결합합니다. |

`findMu`는 이미 정해진 항으로 인덱스의 후보를 좁히고, 앞서 고른 대상이 다음 트리플과 맞지 않으면 돌아가 다른 후보를 시도합니다. 매핑을 찾으면 `pruneIds`가 질의에 쓰인 유도 경로를 전제까지 거슬러 올라가며 모으고, 전제가 결론보다 앞서도록 번호를 다시 붙입니다. README의 기록에서는 밥과 톰이 선택됐고, 증명서는 여섯 노드였습니다. 위 표는 이 기록의 세 목표를 읽기 쉽게 풀어쓴 것입니다. (출처: [예제 데이터](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/examples/pets.nt#L2-L11) · [도메인 규칙](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Entailment/Rules.lean#L24-L27) · [하위 클래스 규칙](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Entailment/Rules.lean#L51-L54) · [질의 매칭과 증명서 축소](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Certify.lean#L42-L135) · [README의 예제 출력](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/README.md#L50-L57))

## 증명서의 연결 대상과 추론 과정은 따로 검사합니다

데모는 먼저 메모리 안의 증명서를 `checkQuery`로 검사합니다. 그 후 `--cert`로 출력 경로를 지정한 경우, 데이터·질의·규칙을 해시로 묶는 메타데이터인 **envelope**를 추가해 버전 2 파일을 저장합니다. 데이터와 질의는 원본 파일의 바이트 대신 RDFC-1.0으로 정규화한 N-Quads를 SHA-256으로 해시합니다. 이 덕분에 같은 그래프의 트리플 순서나 빈 노드 이름을 바꿔도 해시가 같습니다. 규칙 목록은 규칙마다 이름·전제·결론·조건을 정해진 형식으로 적고 목록 순서를 유지한 뒤 해시합니다. (출처: [데모의 내부 검사·내보내기](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Demo.lean#L192-L208) · [그래프 다이제스트](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Canon/Digest.lean#L4-L20) · [규칙 다이제스트](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Envelope.lean#L29-L56))

별도 실행 파일인 `leanrdf-check`는 Elpi 없이 원본 데이터·질의와 증명서 파일을 다시 읽습니다. Envelope가 있으면 해석 체계와 데이터·질의·규칙 다이제스트를 새로 계산한 값과 비교합니다. 형식에는 검사기 이름·버전, 도구 체인, 정리 이름도 기록하지만, `Envelope.verify`가 대조하는 것은 해석 체계와 세 다이제스트입니다. Envelope가 없는 증명서도 검사할 수 있고, 이 경우 보고서는 바인딩 여부를 `false`로 표시합니다. (출처: [검사기 의존성](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/check/lakefile.lean#L19-L22) · [envelope 구조와 비교](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Envelope.lean#L66-L92) · [파일과 envelope 검사](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/check/LeanRDFCheck/Cli.lean#L144-L185))

그다음 검사기는 증명서의 첫 노드부터 유도 단계를 재생합니다. `fact` 노드는 입력에 있는 사실이어야 합니다. 규칙 노드는 이미 승인한 노드만 전제로 삼을 수 있고, 그 전제가 해당 규칙의 몸체와 맞아야 합니다. 조건 검사까지 통과하면 규칙에 같은 치환을 적용해 얻은 결론을 증명서에 적힌 결론과 비교합니다. 마지막으로 증명서의 빈 노드 매핑을 질의 전체에 적용해, 각 트리플이 승인된 결론 집합에 들어 있는지 확인합니다. JSON에 기록된 `goals`는 보고서에 남고, 정작 질의의 승인 여부는 **입력 질의의 모든 트리플을 다시 확인한 결과**로 결정됩니다. (출처: [노드와 전제 검사](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Check.lean#L104-L123) · [노드 순서대로 검사](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Check.lean#L159-L165) · [질의 전체 검사](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Check.lean#L233-L244) · [보고서의 goals](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/check/LeanRDFCheck/Cli.lean#L169-L185))

그 결과에 의미를 부여하는 정리는 다음과 같습니다. `h`는 RDFS 규칙으로 질의 증명서를 검사했을 때 승인되었다는 조건이고, 오른쪽 `g.RDFSEntails q`는 입력을 만족하는 모든 RDFS 해석에서 질의가 성립한다는 결론입니다. 독립 검사기는 `checkRegime_sound`에서 선택한 해석 체계에 맞는 정리로 이 연결을 확장합니다. (출처: [checkQuery_sound 원문](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Check.lean#L262-L266) · [검사기의 해석 체계별 정리](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/check/LeanRDFCheck/Regime.lean#L72-L94))

```lean
theorem checkQuery_sound {g q : Graph} {c : Certificate}
    (h : checkQuery RDFS.rdfsRules g q c = .ok ()) : g.RDFSEntails q :=
  Derives.sound_graph c.mu (checkQuery_derives h)
```

## 답을 못 찾은 경우와 반례를 찾은 경우

‘톰은 개다’라는 질의를 넣으면 또 다른 경로를 볼 수 있습니다. 데이터에 톰이 고양이라고 적혀 있어도, 그 사실만으로 개일 가능성까지 배제할 수는 없습니다. RDFS 함의를 반박하려면 **입력은 모두 참이지만 톰이 개라는 질의는 거짓인 해석 하나**를 제시하면 됩니다. 저장소의 예제에는 그런 해석을 승인한 기록이 있습니다. 같은 후보를 조금 바꿔 톰을 개로도 해석하게 하면 입력과 질의가 둘 다 참이 되므로 검사기가 후보를 거부합니다. (출처: [톰이 개인지를 묻는 질의](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/examples/countermodels/query-tom-dog.nt#L1-L2) · [반례 예제와 변형된 입력](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/examples/countermodels/README.md#L5-L11) · [반례 검사 정리](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Model/Check.lean#L331-L356))

반례 검사기는 후보 해석의 내부 구조와 RDFS 조건부터 살피고, 입력 트리플이 모두 참인지 확인합니다. 이어서 질의의 빈 노드에 대상을 배정하는 경우를 살펴봅니다. 배정 후보가 한도를 넘거나, 질의를 만족시키는 배정이 하나라도 있으면 후보를 거부합니다. 여기서 확인하는 것은 **이 해석 안에서** 질의를 참으로 만들 수 있는지입니다. 다른 해석에서 질의가 성립할 가능성은 남습니다. (출처: [반례 후보를 검사하는 조건](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Model/Check.lean#L166-L209) · [해석과 빈 노드 배정을 연결하는 정리](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Model/Check.lean#L259-L275))

| 데모 결과 | 무엇을 확인했나요? |
| --- | --- |
| `ENTAILED` (0) | 규칙 유도 증명서를 검사가 승인했습니다. |
| `NOT DERIVED` (1) | 질의의 증명서를 만들지 못했습니다. 탐색량 제한에 도달했거나, 유효한 반례도 확보하지 못한 경우가 여기에 해당합니다. |
| `REFUTED` (5) | 입력을 만족하고 질의를 만족하지 않는 반례를 별도의 모델 검사가 승인했습니다. |
| `INCONSISTENT` (4) | 입력에 모순이 있다는 증명서를 검사했습니다. 데모는 이 경우를 별도의 결과로 보고합니다. |

데모는 RDFS에서 자원 한도에 막히지 않고 질의 증명서를 만들지 못했을 때 반례 후보도 찾아봅니다. 이 후보 역시 검사기를 통과해야 `REFUTED`가 됩니다. 독립 검사기가 반례 파일을 받는 경우 지원 범위는 simple, RDF, RDFS입니다. 해석 체계가 맞아야 하며, RDFS 모델 검사 정리는 검사 성공을 전제로 비함의를 보장합니다. (출처: [모순·반례·자원 한도 분기](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Demo.lean#L119-L198) · [독립 반례 파일 검사](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/check/LeanRDFCheck/Cli.lean#L199-L230) · [RDFS 비함의 정리](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Model/Check.lean#L351-L356))

## 읽은 범위와 사용 조건

분석 기준은 커밋 `8a9067a5d21254a2d280a4b2b4524a6aea2a5eec`입니다. 패키지 선언상 LeanRDF 버전은 `0.6.0`이고 라이선스는 MIT 또는 Apache-2.0입니다. 핵심 라이브러리는 추가 Lake 패키지를 요구하지 않습니다. 도구 체인은 Lean `4.37.0-rc1`로 고정되어 있고, 데모를 제공하는 `elpi/` 하위 패키지는 `lean-elpi` `v0.3.3`을 참조합니다. 파일 입력 예제는 README의 Quick start와 `elpi/examples/`에 있습니다. (출처: [코어 패키지 선언](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/lakefile.lean#L5-L24) · [Lean 도구 체인](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/lean-toolchain#L1) · [Elpi 패키지 의존성](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/lakefile.lean#L17-L23) · [실행 예시](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/README.md#L39-L48))

RDF와 RDFS의 정리는 이 코드가 인식하는 데이터 타입 `xsd:string`, `rdf:langString`, `rdf:dirLangString` 범위에서 읽어야 합니다. README의 W3C RDF 1.2 의미론 테스트 집계에서도 실행한 20건 중 증명서 확인이 16건, 유도 실패가 4건으로 나뉩니다. RDFC-1.0 테스트 86/86은 별도의 정규화 시험 결과입니다. 이 수치는 저장소가 보고한 값이며, 이 글은 정적 코드 읽기에 한정했습니다. oxilite 연동, OWL 규칙 집합의 개별 정리, SPARQL 평가기, SHACL 검증기, 쓰기 승인 도구의 내부 구현은 검토 범위 밖입니다. (출처: [지원 데이터 타입과 의미](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Semantics/Entails.lean#L6-L28) · [README의 시험 집계](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/README.md#L28-L37) · [하위 패키지와 범위](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/README.md#L15-L24))

## 그래프 추론에서 무엇을 믿을 수 있을까요?

같은 그래프 추론에서도 ‘밥과 톰이 답이다’, ‘제한 안에서 답을 못 찾았다’, ‘톰이 개가 아닌 해석이 실제로 있다’는 서로 다른 주장입니다. LeanRDF는 첫 주장에는 규칙 유도 기록을, 셋째에는 입력만 만족하는 해석을 요구합니다. 그래프에서 답을 찾는 구현을 바꿔도, 어떤 결론을 받아들일지 결정하는 기준은 이 작은 검사의 성공 조건으로 남습니다. (출처: [질의 검사와 함의 정리](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Cert/Check.lean#L233-L266) · [반례 경로와 탐색 한계](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/elpi/LeanRDFElpi/Demo.lean#L145-L168) · [반례 승인과 비함의](https://github.com/Volland/rdf-lean/blob/8a9067a5d21254a2d280a4b2b4524a6aea2a5eec/LeanRDF/Model/Check.lean#L331-L356))
