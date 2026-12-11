---
type: "Repo Review"
title: "[Repo Review] MegaMemory — 다음 코딩 세션에 설계 결정을 남기는 법"
description: "MegaMemory가 코딩 에이전트의 설계 기록을 SQLite에 저장하고, 벡터 검색으로 찾은 개념에 주변 관계를 붙여 돌려주는 과정을 코드로 살펴봅니다."
date: "2026-12-12"
tags:
  - "Repo Review"
  - "AI Agent"
  - "MCP"
resource: "https://github.com/0xK3vin/MegaMemory/tree/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93"
generated:
  by: "process:blog-review"
  at: "2026-12-12T06:06:55+09:00"
sources:
  - id: "github:0xk3vin/megamemory"
    resource: "https://github.com/0xK3vin/MegaMemory/tree/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93"
    title: "MegaMemory"
status: "stable"
year: "2026"
analyzed_at: "2026-12-12T06:06:55+09:00"
source_id: "0xk3vin/megamemory"
source_revision: "e0bb3c270d7fb4f6f280ae4685e0c538eb225d93"
source_title: "MegaMemory"
source_type: "repo"
source_url: "https://github.com/0xK3vin/MegaMemory/tree/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93"
visual_sources:
  - path: "/img/reviews/2026/megamemory-repo-review/concept-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L109-L137"
    caption: "에이전트가 작성한 개념을 저장하고, 다음 세션이 질문으로 찾은 뒤 주변 관계까지 읽는 흐름"
---

## 지난주에 정한 규칙을 다음 세션이 어떻게 알까요?

지난주에 알림 모듈을 고치면서 같은 알림을 두 번 보내지 않도록 처리했다고 해보겠습니다. 다음 세션에서 에이전트가 전송 로직을 다시 만질 때 궁금한 건 함수 이름 하나보다 어떤 조건에서 중복으로 보는지, 그 규칙을 왜 정했는지, 어디서 확인하는지입니다. MegaMemory는 에이전트가 이런 정보를 개념 단위로 써 두고 다음 작업 전에 꺼내 볼 수 있게 하는 도구입니다. README는 작업 전 `understand`로 검색하고 작업 후 `create_concept`나 `update_concept`로 기록하는 흐름을 제안합니다. (출처: [README의 작업 흐름](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L17-L35))

이 저장소에서 **개념**은 기능·모듈·설계 결정처럼 이름을 붙여 설명할 수 있는 단위입니다. 코드를 읽고 설명을 작성하는 주체는 코딩 에이전트입니다. MegaMemory는 에이전트가 보낸 설명을 저장하고, 질문과 가까운 설명을 찾아 부모·자식·연결 관계와 함께 돌려줍니다. OpenCode 플러그인의 `query`와 `record`도 실제 MCP 호출을 에이전트가 하도록 안내 문구를 반환합니다. 작업을 마쳤다는 사실만으로 기록이 생기지 않는 이유입니다. (출처: [누가 지식을 작성하는가](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L19-L33) · [OpenCode 플러그인](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/plugin/megamemory.ts#L74-L122))

## CLI가 열어 주는 프로젝트 데이터베이스

패키지가 등록하는 실행 파일은 `megamemory`입니다. 인자 없이 실행하면 표준 입출력(stdio)으로 요청을 주고받는 MCP 서버를 시작합니다. MCP는 에이전트와 외부 도구 사이의 호출 규약입니다. 같은 실행 파일에 `install`, `serve`, `stats`, `merge` 같은 인자를 주면 CLI가 별도 경로로 분기합니다. MCP 서버가 여는 DB는 `MEGAMEMORY_DB_PATH`를 우선 쓰고, 그 값이 없으면 **서버 프로세스의 현재 작업 디렉터리** 아래 `.megamemory/knowledge.db`를 엽니다. 같은 저장 파일을 재사용하려면 다음 세션도 같은 경로로 실행되어야 합니다. (출처: [패키지 실행 파일](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/package.json#L1-L15) · [CLI 명령 분기](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L62-L113) · [MCP 시작과 DB 경로](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L127-L169) · [stdio 연결](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L538-L541))

| 파일 | 여기서 하는 일 |
| --- | --- |
| `src/index.ts` | CLI 인자를 해석하고, MCP 도구의 입력과 출력 형식을 정합니다. |
| `src/tools.ts` | 개념 검색·생성·갱신·연결·삭제에서 각각 어떤 데이터가 오가는지 결정합니다. |
| `src/embeddings.ts` | 설명과 질문을 벡터로 만들고, 코사인 유사도로 후보를 정렬합니다. |
| `src/db.ts` | 개념·관계·호출 기록을 SQLite에 저장하고 조회합니다. |

(출처: [MCP 도구 등록](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L195-L235) · [검색과 생성 핸들러](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L109-L190) · [벡터 생성과 정렬](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/embeddings.ts#L28-L119) · [스키마](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L50-L98) · [타임라인 스키마](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L136-L155))

![코딩 에이전트의 저장 요청이 SQLite에 개념과 관계를 남기고, 다음 세션의 질문을 벡터로 바꿔 상위 개념과 주변 관계를 반환하는 흐름]({{ '/img/reviews/2026/megamemory-repo-review/concept-flow.svg' | relative_url }})

에이전트가 남긴 개념과 관계는 SQLite에 저장됩니다. 다음 세션은 질문과 가까운 개념을 찾고, 그 개념에 연결된 관계를 함께 읽습니다. 분석 커밋을 바탕으로 그린 흐름도입니다. (출처: [생성·검색 핸들러](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L109-L190) · [검색 응답 조립](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L58-L105) · [노드와 관계의 저장](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L257-L297))
{: .caption}

## 설계 결정을 개념과 관계로 저장하기

`create_concept`에 필요한 값은 이름, 종류, 요약입니다. 결정 이유(`why`), 참고 파일(`file_refs`), 부모 ID, 다른 개념으로 향하는 관계는 선택입니다. 알림 예시로 돌아가면 부모 아래의 **Duplicate Suppression**이라는 개념을 `feature`로 기록하고, 요약에는 중복 판정 기준, 결정 이유에는 같은 알림을 두 번 보내면 생기는 문제, 참고 파일에는 구현 위치를 담을 수 있습니다. 부모가 `notifications`라면 이름을 소문자로 바꾸고 공백을 하이픈으로 정리한 뒤 `notifications/duplicate-suppression`이라는 ID를 만듭니다. 이는 코드의 규칙을 보여 주기 위한 예시입니다. (출처: [생성 도구 입력](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L270-L298) · [ID 변환](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L29-L41) · [생성 처리](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L150-L190))

`parent_id`는 계층을 나타냅니다. 별도 `edges` 행의 `depends_on`이나 `calls`는 계층 밖의 개념도 연결합니다. 알림 중복 억제가 별도의 큐 모듈에 의존한다면 그 관계를 엣지 하나로 나타낼 수 있습니다. 서버는 새 개념과 생성 요청에 딸린 엣지를 한 트랜잭션에서 저장합니다. 생성 요청에 대상 개념이 아직 없는 엣지가 들어오면 그 엣지는 건너뜁니다. 별도의 `link` 요청에서는 두 끝점이 모두 활성 개념인지 확인해 없으면 오류를 반환합니다. 출발점·도착점·관계 유형이 같은 엣지의 중복은 DB의 유일 인덱스로 막습니다. (출처: [노드와 엣지 스키마](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L50-L86) · [생성 트랜잭션](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L257-L297) · [link의 입력 확인](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L225-L253) · [엣지 유일 인덱스](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L157-L169))

| 요청 | DB에 적용되는 변경 | 호출자에게 돌아오는 값 |
| --- | --- | --- |
| `create_concept` | 새 ID의 행에 요약과 벡터를 저장하고, 존재하는 대상에 한해 요청에 포함된 엣지를 저장합니다. | 새 ID와 메시지 |
| `update_concept` | 바뀐 필드를 반영합니다. 이름이나 요약을 받았을 때 벡터도 다시 만듭니다. 기존 ID는 유지합니다. | 갱신 또는 변경 없음 메시지 |
| `link` | 활성 개념 두 개를 지정한 방향과 종류로 연결합니다. | 새 엣지 번호를 담은 메시지 또는 기존 관계 안내 |
| `remove_concept` | 노드 행에 삭제 시각·이유를 남기고, 그 노드에서 나가거나 들어오는 엣지를 지웁니다. | 삭제 이유를 담은 메시지 |

(출처: [생성부터 삭제까지의 처리](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L150-L275) · [갱신 필드와 삭제 트랜잭션](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L311-L377))

## 질문으로 개념을 찾고 주변 관계를 펼치기

1. **개념을 저장할 때** `kind`, `name`, `summary`를 하나의 문자열로 합칩니다. `why`와 `file_refs`는 검색 결과에서 읽을 수 있지만 임베딩 문자열에는 들어가지 않습니다. 가령 이전 결정의 이유를 적어 두면 결과에서 근거를 읽을 수 있고, 그 결정이 검색에 걸릴 단서는 이름과 요약에 넣어야 합니다. (출처: [임베딩에 들어가는 문자열](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/embeddings.ts#L49-L59) · [응답 필드](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L92-L104))
2. **질문이 오면** 같은 모델로 질문 문자열을 벡터화합니다. 처음 필요할 때 양자화된 `Xenova/all-MiniLM-L6-v2` 추출기를 초기화하고, 이후 프로세스 안에서 재사용합니다. 평균 풀링과 정규화를 적용하고 결과 길이가 384개 float32에 해당하는지 검사합니다. 모델 파일은 첫 사용 시 다운로드된다고 README가 설명합니다. (출처: [임베딩 모델과 출력 검사](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/embeddings.ts#L1-L46) · [첫 사용 안내](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L39-L46))
3. **후보 순위를 정할 때** SQL로 삭제되지 않았고 벡터가 있는 행을 가져옵니다. 서버 코드가 질문과 각 후보의 방향이 얼마나 비슷한지 코사인 유사도로 계산한 뒤 높은 순으로 정렬합니다. MCP 입력에서 `top_k`는 1~50이고 생략하면 기본값은 10입니다. (출처: [후보 SQL](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L469-L486) · [유사도와 정렬](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/embeddings.ts#L61-L120) · [MCP 입력 범위](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L205-L214) · [기본값](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L109-L126))
4. **결과를 돌려줄 때** 상위 개념마다 요약·이유·참고 파일에 직계 자식, 들어오는 관계, 나가는 관계, 부모 ID와 이름을 붙입니다. 도구의 성공 응답은 이 결과를 JSON 문자열로 담은 MCP 텍스트입니다. 이미 정확한 ID를 알고 있으면 `get_concept`가 같은 응답 구조를 벡터 계산 없이 만듭니다. (출처: [응답 구조와 정확한 ID 조회](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L58-L147) · [MCP 응답 변환](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L205-L255))

아래 의사코드는 자연어 질문에서 반환값까지를 요약합니다. 먼저 텍스트의 유사도로 개념을 고르고, 그 결과에 관계를 붙입니다.

```text
question_vector = embed(query)
candidates = read_active_concepts_with_vectors()
ranked = sort_by_cosine_similarity_desc(question_vector, candidates)
matches = []
for concept in take(top_k or 10, ranked):
    current = read_active_concept(concept.id)
    if current still exists:
        matches.append(add_direct_children_edges_and_parent(current, concept.score))
return { matches }
```

(출처: [검색 단계](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L109-L137) · [벡터 정렬](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/embeddings.ts#L100-L120))

이 순서를 알면 결과도 해석하기 쉽습니다. 예를 들어 질문이 중복 알림에 관한 것이라면, 큐 개념은 검색 상위에 직접 뽑히지 않아도 알림 개념의 `depends_on` 관계에서 확인할 수 있습니다. 관계에는 연결 상대의 ID·이름·관계 유형·설명이 담깁니다. 연결 상대의 상세 요약과 파일까지 보려면 그 ID로 다시 조회할 수 있습니다. (출처: [관계 출력과 정확한 ID 조회](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L70-L104) · [get_concept](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L139-L148))

## 설치와 사용 흐름

분석 커밋의 패키지 매니페스트는 Node.js 18 이상을 요구합니다. README는 전역 설치 후 에디터를 고르는 대화형 설정을 안내합니다. 다음 명령은 그 문서에서 가져왔습니다. 설정한 에디터가 서버를 실행하면, 제안된 순서는 세션 시작 때 `list_roots`, 작업 전 `understand`, 작업 후 `create_concept` 또는 `update_concept`입니다. (출처: [Node.js 요구 사항](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/package.json#L44-L52) · [README 설치 명령](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L39-L72) · [README의 작업 흐름](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L29-L35))

```bash
npm install -g megamemory
megamemory install
```

README의 `megamemory serve`는 저장된 그래프를 브라우저로 보는 별도 진입점입니다. MCP 서버가 DB를 열 때 필요한 폴더를 만들 수 있는 데 비해, 웹 탐색기는 지정 경로에 DB 파일이 없으면 안내문을 출력하고 종료합니다. 브라우저의 의미 검색은 MCP와 같은 `understand` 함수를 호출합니다. (출처: [웹 탐색기 사용법](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L146-L162) · [DB 생성자](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L12-L25) · [웹 탐색기의 DB 확인](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/web.ts#L109-L124) · [웹 검색 엔드포인트](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/web.ts#L564-L595))

## 읽으면서 확인한 한계

- **검색 후보가 늘면 점수 계산 대상도 늘어납니다.** 현재 경로는 활성 후보 전체에 점수를 매겨 정렬합니다. 관련도 하한을 적용하는 단계가 없어서 후보가 있고 점수가 낮아도 상위 묶음에 포함될 수 있습니다. README의 1만 개 미만 그래프에 관한 설명은 프로젝트 측의 규모 안내입니다. 이 글에서는 처리 시간이나 검색 정확도를 측정하지 않았습니다. (출처: [후보 조회](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L469-L486) · [점수 계산·정렬·잘라내기](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/embeddings.ts#L100-L120) · [README의 규모 안내](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L193-L196))
- **저장된 설명과 벡터가 달라지는 경우가 있습니다.** `kind`도 임베딩 문자열에 들어가지만, 이미 저장한 개념의 종류만 변경했을 때 필드만 바뀌고 벡터는 이전 상태로 남습니다. README는 갱신 시 임베딩이 자동으로 재생성된다고 간단히 설명합니다. 고정 커밋의 구체적인 재생성 조건은 이름 또는 요약이 요청에 포함되는 경우입니다. (출처: [README의 갱신 설명](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L124-L129) · [임베딩 문자열](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/embeddings.ts#L49-L59) · [갱신 분기](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L193-L216) · [종류 필드 갱신](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L321-L346))
- **그래프에는 에이전트가 쓴 설명과 호출 기록이 남습니다.** 개념은 소스가 달라져도 다음 저장 호출 전까지 기존 설명을 유지할 수 있습니다. 또 `understand` 핸들러는 성공·실패 여부와 함께 질의문을 DB의 타임라인에 기록하려고 시도합니다. 공유하는 DB의 내용에는 개념 외에 이런 호출 기록도 포함될 수 있습니다. (출처: [에이전트의 기록 역할](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/README.md#L19-L33) · [질의 기록](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L205-L234) · [타임라인 로거](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/timeline.ts#L14-L33) · [타임라인 INSERT](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/db.ts#L742-L762))

분석은 `e0bb3c270d7f` 커밋의 문서와 코드에 한정했습니다. 라이선스 파일과 패키지 매니페스트 모두 MIT를 명시합니다. 설치·실행·성능 측정은 수행하지 않았으며 DB 병합과 충돌 해소, 웹 UI의 타임라인 재구성, 에디터별 설치 로직은 상세 추적 범위에서 제외했습니다. (출처: [MIT 라이선스](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/LICENSE#L1-L13) · [패키지 라이선스](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/package.json#L34-L39) · [병합·충돌 진입점](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/index.ts#L94-L113))

## 작업 기록과 검색에 쓰는 정보의 경계

MegaMemory에서 다음 세션이 가져오는 건 이전에 기록한 개념과 연결입니다. 의미 검색으로 관련 노드를 고르고, 계층과 의존 관계를 따라 결정의 이유와 확인할 파일을 찾습니다. 기록이 쌓일수록 살펴볼 정보도 늘어나므로, 어떤 필드가 첫 검색에 영향을 주고 어떤 관계가 결과에 붙는지 이해하면 에이전트가 가져온 맥락의 범위를 판단할 수 있습니다. (출처: [검색과 주변 관계 구성](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/tools.ts#L58-L137) · [벡터화하는 필드](https://github.com/0xK3vin/MegaMemory/blob/e0bb3c270d7fb4f6f280ae4685e0c538eb225d93/src/embeddings.ts#L49-L59))
