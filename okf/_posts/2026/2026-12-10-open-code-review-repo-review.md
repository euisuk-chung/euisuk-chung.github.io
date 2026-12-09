---
type: "Repo Review"
title: "[Repo Review] OpenCodeReview — 코멘트가 0개라면 리뷰가 끝난 걸까요?"
description: "OpenCodeReview가 Git diff에서 대상 파일을 고르고 LLM 의견을 실제 코드 위치에 연결한 뒤, 검토 범위와 함께 결과를 보고하는 과정을 따라갑니다."
date: "2026-12-10"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Tools"
resource: "https://github.com/alibaba/open-code-review/tree/871e2a5f4d2b05f8097c362cdb442cf8501feff1"
generated:
  by: "process:blog-review"
  at: "2026-12-10T06:06:56+09:00"
sources:
  - id: "github:alibaba/open-code-review"
    resource: "https://github.com/alibaba/open-code-review/tree/871e2a5f4d2b05f8097c362cdb442cf8501feff1"
    title: "OpenCodeReview"
status: "stable"
year: "2026"
analyzed_at: "2026-12-10T06:06:56+09:00"
source_id: "alibaba/open-code-review"
source_revision: "871e2a5f4d2b05f8097c362cdb442cf8501feff1"
source_title: "OpenCodeReview"
source_type: "repo"
source_url: "https://github.com/alibaba/open-code-review/tree/871e2a5f4d2b05f8097c362cdb442cf8501feff1"
visual_sources:
  - path: "/img/reviews/2026/open-code-review-repo-review/review-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L602-L739"
    caption: "파일 선택, 그룹 검토, 코멘트 위치 확인과 결과 보고를 고정 커밋의 구현으로 재구성한 흐름도"
---

## 코멘트가 없다는 답부터 의심해 봤습니다

PR에 바뀐 파일이 30개인데 AI 리뷰가 조용하다면 어디까지 읽은 걸까요? 30개를 다 읽고 의견을 남기지 않았을 수도 있고, 몇 그룹을 검토하다 예산이 끝났을 수도 있습니다. OpenCodeReview는 리뷰 코멘트와 함께 파일별 검토 범위를 기록합니다. Go로 작성된 이 도구에서 Git diff가 어떤 단계를 거쳐 코멘트와 보고서가 되는지 따라가 봤습니다. 분석은 `871e2a5f4d2b` 커밋의 소스에 근거합니다. (출처: [프로젝트 소개](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/README.md#L42-L47) · [Go 모듈](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/go.mod#L1-L12) · [결과 보고서](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/cmd/opencodereview/output.go#L392-L451))

![OpenCodeReview의 변경 파일 선택부터 결과 보고서까지 이어지는 흐름]({{ '/img/reviews/2026/open-code-review-repo-review/review-flow.svg' | relative_url }})

변경 파일을 고른 뒤 묶음마다 검토하고, 코멘트와 파일별 검토 범위를 함께 남깁니다. 분석 커밋을 바탕으로 그렸습니다. (출처: [대상 선택](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/selection.go#L33-L62) · [검토 배정](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L668-L736) · [코멘트 위치 확인](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/reviewtask/tools.go#L111-L165) · [JSON 출력](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/cmd/opencodereview/output.go#L392-L451))
{: .caption}

## 1. Git diff에서 검토할 파일을 먼저 고릅니다

CLI는 현재 작업 트리의 변경, 기준 ref부터의 변경 범위, 개별 커밋을 입력으로 받을 수 있습니다. PR의 base와 head처럼 검토할 두 지점이 있으면 그 사이의 diff를 읽는 경로를 쓸 수 있습니다. 같은 저장소에 들어 있는 GitHub PR 워크플로는 별도 진입점으로, 저장소 루트의 재사용 액션을 호출합니다. 여기서는 CLI가 넘겨받은 diff를 처리하는 경로를 살펴봤습니다. (출처: [CLI 입력 예시](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/README.md#L182-L200) · [diff 로딩](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L602-L643) · [PR 워크플로의 액션 호출](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/.github/workflows/ocr-review.yml#L43-L61))

미리보기와 실제 리뷰는 같은 `selectFiles` 함수를 사용합니다. 이 함수는 파일 경로와 형식, 포함·제외 규칙, 삭제 여부, 파일별 diff 크기 제한을 적용해 입력 순서대로 선택 이유를 반환합니다. 미리보기는 앞선 diff 수집 단계에서 빠진 추적 파일의 사유도 별도로 보여 줍니다. 팀에서 “왜 이 파일에 의견이 없지?”라고 묻는다면, 먼저 검토 대상에 들어갔는지부터 확인할 수 있습니다. 실제 실행 중 생기는 공급자 오류와 총 토큰 예산으로 인한 중단은 이 단계 이후에 드러납니다. (출처: [공통 선택 함수](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/selection.go#L33-L101) · [미리보기의 포함·제외 목록](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/preview.go#L52-L105) · [실행 중 예산 검사](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L698-L732))

## 2. 관련 파일을 한 번에 읽을 수 있도록 묶습니다

같은 화면의 영어·한국어 메시지 파일을 함께 수정했다면, 두 파일을 나란히 읽어야 한쪽에만 남은 이전 버튼 이름을 발견하기 쉽습니다. 변경이 작으면 코드는 파일 수와 변경량, 설정에 따라 한 묶음 또는 파일별 묶음을 바로 만듭니다. 의미에 따라 묶을 때는 LLM에 diff 본문 대신 파일의 상태, 경로, 추가·삭제 줄 수를 보냅니다. 모델 호출이나 응답 파싱이 실패하면 파일별로 검토합니다. (출처: [번역 파일을 묶는 README 예시](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/README.md#L83-L94) · [그룹 방식 선택](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/grouping.go#L66-L120) · [파일 목록 형식](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L1713-L1724))

그룹 응답을 받는 쪽에서는 선택한 파일마다 최종적으로 자리가 하나씩 생기도록 보정합니다. 다음은 그 부분을 읽기 쉽게 옮긴 의사코드입니다. 파일 목록이 `[영어 메시지, 한국어 메시지, 스타일]`이고 모델이 앞의 두 파일만 묶었다면, 스타일 파일은 별도 그룹으로 남습니다. 모델이 관련성을 판단하고, Go 코드가 목록의 온전함을 관리하는 구조입니다. (출처: [그룹 응답 구조와 최대 파일 수](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/grouping.go#L22-L48) · [누락·중복·범위 밖 인덱스 처리](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/grouping.go#L277-L338) · [그룹 diff 토큰 검사](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/grouping.go#L341-L363))

```text
입력: 선택된 파일 목록, 모델이 제안한 파일 인덱스 묶음
각 제안에서 유효하고 아직 배정되지 않은 인덱스만 받아들인다
미배정 파일은 각각 한 파일짜리 묶음으로 추가한다
한 묶음이 10개를 넘으면 나누고, diff 토큰 한도를 넘으면 파일별로 다시 나눈다
출력: 선택된 파일이 각각 한 번씩 들어 있는 검토 묶음 목록
```

## 3. 코드가 규칙과 문맥을 준비하고 LLM이 의견을 냅니다

파일별 규칙은 명령행에서 지정한 규칙, 프로젝트, 전역, 내장 규칙 순으로 찾습니다. 매칭된 규칙의 설정에 따라 내장 규칙을 함께 쓸 수 있습니다. 검토 프롬프트에는 해당 그룹의 diff, 다른 변경 파일의 목록, 파일별 규칙, 선택적으로 제공한 작업 배경과 검토 계획이 들어갑니다. 모델이 문맥을 더 찾아야 할 때는 파일 읽기, diff 읽기, 코드 검색 같은 등록된 도구를 쓸 수 있습니다. 예를 들어 번역 파일의 버튼 이름이 바뀌었다면, 모델은 키를 참조하는 화면 코드를 찾아 의견에 근거를 보탤 수 있습니다. (출처: [규칙 우선순위](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/config/rules/system_rules.go#L448-L458) · [그룹별 규칙 합치기](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L1765-L1817) · [프롬프트 구성](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L1381-L1401) · [계획 단계의 실행 조건](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L1473-L1509) · [기본 도구 등록](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/cmd/opencodereview/review_cmd.go#L710-L723))

## 4. 의견에 붙일 코드 위치를 다시 찾습니다

LLM의 의견은 파일 경로와 내용, 인용한 코드 조각 등을 담는 구조체로 들어옵니다. 줄 번호가 아직 없다면, 코드는 먼저 지정된 파일의 diff에서 인용 구절을 찾아 줄 번호에 대응시킵니다. 거기서 못 찾으면 파일 본문도 살펴보고, 이어서 다른 diff를 검사합니다. 다른 파일에서만 한 번 맞으면 경로와 시작·끝 줄을 함께 옮기며, 여러 파일이 맞으면 그 단계에서는 재배치하지 않습니다. 그래도 위치를 못 찾고 설정이 허용하면 별도 LLM 호출로 인용 구절을 다시 받아 같은 파일에서 대조합니다. (출처: [코멘트 구조체](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/model/review.go#L6-L20) · [위치 확인 순서](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/reviewtask/tools.go#L111-L164) · [다른 파일로 옮기는 조건](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/diff/resolver.go#L63-L139) · [모델의 재배치 제안을 코드와 재대조](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/diff/relocation.go#L83-L94))

위치와 내용은 별도로 다룹니다. 위치가 끝내 잡히지 않은 의견도 수집기에 들어갈 수 있습니다. 검토 필터가 켜져 있으면 다른 LLM 호출이 이번 라운드의 의견과 diff를 대조하고, 그중 명백히 틀렸다고 분류한 의견을 제거합니다. 이 호출이 실패하면 기존 의견은 남습니다. 따라서 최종 의견을 읽을 때도 해당 파일의 실제 변경과 의견의 내용이 맞물리는지 살펴볼 여지는 있습니다. (출처: [배치 의견 수집](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/reviewtask/tools.go#L111-L165) · [검토 필터의 판단 조건](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L1640-L1661) · [필터 호출과 제거 처리](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L1932-L1998))

## 5. 코멘트 수 옆에 검토 범위를 함께 봅니다

JSON에는 의견과 경고, 토큰 사용량, 생성된 그룹 목록이 들어갑니다. 실행 매니페스트가 있으면 전체 상태와 어떤 항목이 완료·실패했는지도 내보냅니다. 총 토큰 예산 때문에 새 그룹 배정이 중단된 경우 이미 배정된 그룹에서 일부 결과가 돌아올 수 있습니다. 예산 때문에만 부분 완료된 실행은 종료 코드가 성공일 수 있는 반면, 공급자 오류 등으로 일부 항목이 실패하거나 전체 실행이 실패하면 오류로 종료합니다. 둘 다 보고서가 있을 수 있으므로 자동화에서는 `comments`의 개수와 함께 `manifest.coverage`와 종료 상태를 읽어야 처음의 질문에 답할 수 있습니다. (출처: [새 그룹 배정의 예산 기준](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/agent/agent.go#L688-L732) · [실행 매니페스트](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/internal/session/manifest.go#L288-L315) · [JSON의 보고 항목](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/cmd/opencodereview/output.go#L392-L451) · [보고서 출력과 종료 상태](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/cmd/opencodereview/review_cmd.go#L335-L439))

## 벤치마크 숫자는 어디까지 말해 줄까요?

README는 50개 저장소의 실제 PR 200건, 10개 언어, 사람이 주석을 붙인 이슈 1,505개로 구성한 평가를 소개합니다. 같은 기반 모델의 Claude Code와 비교해 토큰 사용량은 약 9분의 1이었고, 정밀도와 F1은 높았지만 재현율은 낮았다고 보고합니다. 이 평가에서는 남긴 의견 중 맞는 비율이 높아지는 대신, 실제로 찾아야 할 항목의 일부를 더 놓쳤다는 뜻입니다. 수치는 저자 보고에 따랐으며 이 글에서는 CLI 실행이나 벤치마크 재현 없이 소스 흐름을 확인했습니다. (출처: [README의 벤치마크와 지표 정의](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/README.md#L53-L67))

## 사용 조건과 분석 범위

README는 저장소에서 `ocr review`로 작업 트리 변경을 검토하고, `--preview`로 대상 파일을 먼저 확인하는 방법을 설명합니다. 지원 공급자와 모델을 구성하면, 선택한 모델은 검토에 필요한 diff와 도구로 읽은 코드를 처리합니다. 검토 환경에 맞는 공급자와 코드 전송 범위를 확인할 필요가 있습니다. 저장소 라이선스는 Apache-2.0입니다. 이 글은 CLI diff 리뷰를 추적했고 IDE 통합, 별도 `scan` 명령, 내장 규칙의 상세 판정은 다루지 않았습니다. (출처: [CLI 사용 예시](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/README.md#L182-L200) · [라이선스](https://github.com/alibaba/open-code-review/blob/871e2a5f4d2b05f8097c362cdb442cf8501feff1/LICENSE#L1-L8))
