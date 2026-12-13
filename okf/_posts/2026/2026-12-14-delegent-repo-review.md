---
type: "Repo Review"
title: "[Repo Review] Delegent — 작은 모델에 조사를 맡기면 큰 모델의 비용은 왜 줄어들까요?"
description: "Delegent가 Claude Code 요청의 모델 이름으로 호출을 나누고, 문서 검색에서는 작은 모델의 보고서와 근거 문장을 큰 모델로 돌려보내는 과정을 따라갑니다."
date: "2026-12-14"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Claude"
  - "Python"
resource: "https://github.com/castorini/delegent/tree/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34"
generated:
  by: "process:blog-review"
  at: "2026-12-14T06:01:23+09:00"
sources:
  - id: "github:castorini/delegent"
    resource: "https://github.com/castorini/delegent/tree/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34"
    title: "Delegent"
  - id: "arxiv:2611.33098v1"
    resource: "https://arxiv.org/abs/2611.33098v1"
    title: "Delegent: A Multi-Agent Harness That Reduces Cost without Sacrificing Performance"
    author: "Lingwei Gu, Jimmy Lin"
status: "stable"
year: "2026"
analyzed_at: "2026-12-14T06:01:23+09:00"
source_id: "castorini/delegent"
source_revision: "aff89e46e4ef914f6e98b9f5f35b4c14a3230b34"
source_title: "Delegent"
source_type: "repo"
source_url: "https://github.com/castorini/delegent/tree/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34"
visual_sources:
  - path: "/img/reviews/2026/delegent-repo-review/routing-and-report.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/agent.py#L88-L141"
    caption: "코딩은 릴레이의 모델 이름 비교로 호출을 나누고, 검색은 Delegate의 근거 보고서를 주 모델 대화에 합칩니다."
---

## 작은 모델이 읽는 동안 큰 모델은 무엇을 하나요?

테스트 하나가 실패했을 때 먼저 실패 메시지를 읽고, 관련 함수와 다른 테스트를 찾아봅니다. 수정 방향을 정한 뒤에는 다시 결과를 확인합니다. 이 일을 한 모델이 이어서 하면 다음 요청에도 대화 이력이 실립니다. Delegent는 강력한 주 모델이 수정 방향과 최종 결과를 맡게 하고, 파일 조사와 테스트 확인을 소형 언어 모델(SLM)에 맡깁니다. 문서 검색에서도 같은 원칙을 적용합니다. 주 모델은 답을 쓰고, 작은 모델은 문서를 찾아 짧은 보고서를 보냅니다. (출처: [Delegent README](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L25-L31) · [코딩 위임 지시문](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/instructions/delegent.md#L3-L17) · [검색 도구 루프](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/agent.py#L88-L131))

## 두 가지 위임 방식

Delegent는 모델에 도구와 실행 흐름을 연결하는 하네스입니다. 코딩에서는 Claude Code가 하위 에이전트를 실행하고, Delegent의 릴레이가 모델 호출을 나눕니다. 독립 문서 검색에서는 Python 실행 루프가 `Delegate`를 직접 호출합니다. `delegent run`은 저장소나 문서 모음을 받아 적절한 실행 루프를 고르며, 둘 다 주어지면 문서 검색 도구를 더한 Claude Code 세션을 열 수 있습니다. (출처: [코딩 진입점](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/cli.py#L65-L97) · [독립 검색 진입점](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/cli.py#L276-L305) · [통합 진입점](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/cli.py#L313-L353))

| 파일 | 역할 |
| --- | --- |
| `pyproject.toml`, `cli.py` | Python 실행 명령을 등록하고 코딩·검색·인덱싱 경로를 연결합니다. |
| `relay.py`, `frontier.py`, `slm.py` | 들어온 모델 요청을 역할에 따라 나누고 각 서버의 요청·응답 형식을 맞춥니다. |
| `agent.py`, `delegate.py` | 검색 도구를 실행하고 하위 에이전트의 보고서를 주 모델 대화에 합칩니다. |
| `corpus.py`, `bm25.py` | 문서 모음에서 검색 점수를 매기고 본문을 가져옵니다. |
| `mcp.py`, `ledger.py` | 선택적으로 기존 에이전트에 문서 도구를 노출하고 모델 사용량을 기록합니다. |

(출처: [패키지와 CLI 매니페스트](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/pyproject.toml#L5-L23) · [저장소 파일 역할](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L450-L466))

![코딩 경로에서는 Claude Code 릴레이가 주 모델과 SLM을 고르고, 독립 검색 경로에서는 Delegate가 문서 조사 보고서를 주 모델에 전달하는 흐름]({{ '/img/reviews/2026/delegent-repo-review/routing-and-report.svg' | relative_url }})

코딩 경로는 모델 호출을 나눕니다. 검색 경로는 조사 보고서를 주 모델의 다음 대화에 붙입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [코딩 모델 선택](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/relay.py#L69-L82) · [검색 호출과 접수](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/agent.py#L88-L131) · [근거 문장 첨부](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/delegate.py#L233-L275))
{: .caption}

## 코딩에서 모델 이름이 바뀌는 지점

### Claude Code가 코딩 루프를 운영합니다

`delegent claude`는 Relay를 시작하고 기본적으로 별도의 임시 설정 디렉터리를 만듭니다. 그 안에 조사·검증을 위임하고 수정은 주 모델이 맡으라는 `CLAUDE.md`를 넣습니다. Claude Code 프로세스의 API 주소는 이 로컬 릴레이를 향하고, 주 모델과 하위 에이전트의 모델 이름은 환경변수에서 지정됩니다. 여기서 패치 작성의 역할 분담은 프롬프트가 유도합니다. README에 따르면 코딩 하위 에이전트는 호스트 에이전트가 제공하는 도구와 권한을 사용합니다. (출처: [프로세스와 설정 구성](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/cli.py#L65-L97) · [주 모델·하위 모델 환경 설정](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/relay.py#L344-L354) · [코딩 지시문](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/instructions/delegent.md#L3-L17) · [도구 권한 범위](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L407-L417))

예를 들어 날짜 파서의 테스트가 실패했다면 주 모델은 하위 에이전트에 문제를 재현할 테스트와 관련 함수의 위치를 찾아 달라고 요청할 수 있습니다. 아래는 그 뒤 각 요청의 목적지를 정하는 분기의 설명용 의사코드입니다. 런처는 설정된 주 모델 이름과 같은 요청을 프런티어 백엔드로 보냅니다. 기존 CLI에 붙이는 통합 모드는 명시된 SLM 이름만 SLM으로 보내고, 그 외 요청은 해당 클라이언트의 모델 서비스로 전달합니다. 두 모드 모두 요청의 **모델 이름**을 비교합니다. 과제 난이도를 분류하거나 라우터를 학습하는 단계는 이 분기에 없습니다. (출처: [모델 이름에 따른 역할 선택](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/relay.py#L69-L82) · [Messages 요청 분기](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/relay.py#L143-L154) · [기존 Codex 호출 처리](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/relay.py#L243-L263))

```text
입력: 실행 모드와 모델 요청의 model
런처: model == 설정한 주 모델 → 주 모델 백엔드
      그 외                 → SLM
기존 CLI에 연결: model == 설정한 SLM → SLM
                 그 외               → 클라이언트의 기존 모델 서비스
```

### 각 모델 서버가 받는 요청도 다릅니다

런처에서 주 모델 이름이 `claude`로 시작하면 Anthropic 백엔드를, 나머지는 OpenAI Responses 백엔드를 만듭니다. OpenAI 쪽은 Claude Code가 보낸 Messages 형식에서 도구 요청과 도구 결과를 각각 함수 호출과 함수 출력으로 바꾸며, 두 항목을 호출 ID로 이어 줍니다. 응답 스트림은 Claude Code가 기대하는 이벤트로 다시 변환됩니다. 이 경로의 프롬프트 캐시 키는 모델, 지시, 첫 입력에서 계산합니다. 대화가 이어져도 같은 시작 부분에 대해 같은 키를 사용합니다. (출처: [공급자 선택](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/frontier.py#L330-L334) · [함수 호출·결과 변환](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/frontier.py#L53-L98) · [캐시 키와 응답 변환](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/frontier.py#L250-L264))

코딩 SLM 쪽은 vLLM에 입력 토큰 수를 묻고 문맥 창에 남은 공간을 계산합니다. 남은 공간이 64토큰 미만이면 문맥 초과 오류를 반환해 Claude Code가 대화를 압축할 수 있게 합니다. 몇 대의 vLLM 서버가 같은 모델을 제공할 때는 대화 시작 부분을 해시해 요청을 한 서버에 붙입니다. 앞부분 계산을 재활용할 가능성을 높이는 방식입니다. 실제 캐시 적중이나 처리 시간이 얼마나 달라지는지는 실행 환경에 따라 달라집니다. (출처: [SLM 서버 선택](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/slm.py#L61-L79) · [토큰 수·생성 한도·서버 선정](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/slm.py#L91-L126) · [문맥 초과 응답](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/relay.py#L296-L305))

## 문서 검색에서 보고서가 만들어지는 과정

### 주 모델이 문서 검색을 요청합니다

독립 검색의 입력은 질문과 ID가 든 JSONL입니다. 주 모델은 `search`로 키워드에 맞는 상위 10건과 대표 구간을, `get_document`로 문서의 원하는 위치에서 최대 8,000자를 읽을 수 있습니다. 로컬 문서 모음에서는 BM25가 검색어 빈도와 문서 길이를 반영해 순위를 매기고, 검색 도구가 결과에서 최대 400자 길이의 대표 구간을 골라 보여 줍니다. 위임을 켜면 모델은 `Delegate`에 조사 과제와 결과물 형태를 추가로 전달할 수 있습니다. 같은 턴에서 요청한 도구들은 실행 스레드를 나눠 처리한 뒤, 각 결과를 원래 도구 호출 ID에 연결해 다음 모델 요청에 넣습니다. (출처: [질문 파일 및 결과 저장](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/cli.py#L267-L305) · [도구 스키마와 검색 결과 구성](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/agent.py#L24-L35) · [문서 조회](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/agent.py#L60-L84) · [로컬 검색 채점](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/bm25.py#L90-L123) · [병렬 호출 및 결과 재접수](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/agent.py#L103-L131))

예컨대 운영 문서에서 보고서 보존 기간과 예외 조항을 찾으려면 주 모델이 두 조사를 별도 호출로 보낼 수 있습니다. `Delegate`가 만든 하위 대화는 원래 질문과 맡긴 조사, 요구한 결과물로 시작합니다. SLM은 `search`와 `visit`으로 문서를 확인하고 `finish`로 답·근거·신뢰도 보고서를 제출합니다. 도구의 원시 출력은 하위 대화에 남고, 주 모델에는 보고서와 확인한 근거 구간이 전달됩니다. 기본 80단계까지 조사하고 그 한도에 닿으면 한 번 더 `finish`를 요청합니다. 보고가 끝나지 않은 경우에는 그 상태를 알리고 마지막 메모를 돌려줍니다. (출처: [하위 대화·도구 반복·미완료 반환](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/delegate.py#L164-L230) · [보고서 필드와 반환값](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/delegate.py#L137-L154) · [위임 한도와 초기화](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/cli.py#L276-L286) · [주 모델에 붙이는 데이터](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/delegate.py#L259-L275))

### 근거 문장을 확인하는 규칙

README의 설명만 읽으면 보고서 속 인용문 전체를 원문과 대조하는 것처럼 보입니다. 고정 커밋의 `evidence_check`는 한 단계 다른 일을 합니다. 보고서의 근거 줄에서 문서 ID를 찾아 원문을 가져오고, 보고서 문구에 있는 네 글자 이상 단어의 고유 집합을 만듭니다. 원문을 마침표·느낌표·물음표 뒤 공백과 줄바꿈으로 나눈 뒤, 그 단어가 가장 많이 나타나는 구간을 고릅니다. 겹치는 단어가 최소 2개이면서 전체 단어 수를 3으로 나눈 몫 이상이면 원문 구간을 최대 260자까지 첨부합니다. 문서 ID를 찾지 못하거나 기준에 못 미치면 해당 상태를 표시합니다. (출처: [README의 근거 확인 설명](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L59-L65) · [인용 근거 검색 구현](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/delegate.py#L233-L256))

가령 보고서가 보관 기간을 설명하는 문구에서 숫자를 바꿔 썼더라도, 주변 단어가 많이 겹치면 원문 문장은 붙을 수 있습니다. 그래서 원문 구간과 보고서의 주장이 일치하는지 주 모델이 다시 비교할 여지가 남습니다. 코드는 일치 표시를 넣지 못한 보고서도 반환하며, 근거 검색은 최대 8줄과 결과 문자열 예산의 제약을 받습니다. 하위 실행이 예외로 끝나면 주 모델은 도구 오류를 받아 다시 조사할 수 있습니다. 주 모델이 자체 단계 한도에 도달하면 마지막으로 도구 없이 답을 쓰게 합니다. (출처: [근거 예산과 보고서 결합](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/delegate.py#L233-L275) · [도구 오류와 마지막 응답](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/agent.py#L109-L141))

## 비용 수치에 들어가는 항목

장부는 모델 이름, 역할, 입력·캐시 입력·출력 토큰과 소요 시간을 JSONL로 남깁니다. 독립 검색에서 SLM 사용량은 위임 한 건의 토큰과 시간을 합쳐 별도 행으로 적고, 주 모델은 각 호출을 기록합니다. 기본 비용 합산은 `frontier` 행만 골라 캐시가 적용된 입력, 적용되지 않은 입력, 출력에 각기 다른 단가를 곱합니다. SLM 서버의 GPU 비용은 이 합산 범위 밖에 있습니다. 실험은 양쪽 조건에서 프롬프트 캐시를 켜고 같은 주 모델을 썼습니다. (출처: [사용량 장부와 비용 공식](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/ledger.py#L7-L49) · [검색 위임 사용량 기록](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/agent.py#L96-L117) · [논문 3절 실험 구성](https://arxiv.org/html/2611.33098v1#S3) · [논문 4절 캐시와 지연](https://arxiv.org/html/2611.33098v1#S4))

| 논문 평가 | GPT-6.1-Sol 단독 | Qwen3.8-27B-FP8 위임 | 비용 단위 |
| --- | ---: | ---: | --- |
| DeepSWE v1.1, 50개 과제 | 29개 해결, $2.110 | 29개 해결, $0.704 | 과제당 주 모델 API 비용 |
| 문서 검색, 694개 질문 | 663개 정답, $0.091 | 663개 정답, $0.037 | 질문당 주 모델 API 비용 |

논문 표 1·2의 비교입니다. DeepSWE에서 저자가 보고한 67% 절감은 과제당 주 모델 비용의 차이입니다. 같은 SLM의 API 비용을 더한 저자 계산은 $0.806으로, 단독의 약 38%입니다. 따라서 동일 표에서 읽을 수 있는 절감 폭은 주 모델만 보면 약 67%, 이 API 요율로 두 모델을 합치면 약 62%입니다. 검색의 59%는 주 모델 비용 기준이며, 같은 663개 정답은 전체 합계입니다. 예를 들어 ClimbMix의 BrowseComp-Plus는 72개에서 71개, Total Recall QA는 64개에서 67개로 달라졌습니다. MiniCPM5-2B를 붙인 SWE-bench Pro에서는 해결 건수가 63/75에서 62/75로 줄었습니다. DeepSWE의 Qwen 조합은 중앙 소요 시간이 단독 25분에서 38분으로 늘었습니다. (출처: [논문 4절 표 1·2와 지연](https://arxiv.org/html/2611.33098v1#S4) · [커밋의 README 결과](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L67-L98))

## 설치와 사용 경로

공식 README는 Python 3.10 이상, 도구 호출을 지원하는 vLLM의 SLM, 주 모델 API 키를 요구합니다. 코딩에는 별도로 Claude Code가 필요합니다. 아래는 이미 Delegent와 SLM 서버를 준비한 경우의 로컬 문서 검색 예시입니다. `docs/`를 먼저 색인하고 `questions.jsonl`의 질문을 읽습니다. 질문마다 답변·토큰·위임 요약이 `runs/local/questions/`의 JSON에 저장됩니다. (출처: [설치 및 실행 전 요구 사항](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L126-L154) · [로컬 검색 명령과 출력](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L197-L215))

```bash
delegent index --corpus docs/ --out index/
delegent search --frontier gpt-6.1-sol --slm http://localhost:8000 --slm-model Qwen3.8-27B-FP8 \
  --corpus local --corpus-root docs/ --index index/ --questions questions.jsonl --out runs/local
```

기존 Claude Code·Codex 설정에 연결하는 경로도 있습니다. 코딩과 검색을 한 세션에 묶으면 MCP를 통해 문서 도구를 노출합니다. 코딩 전용 런처, 독립 검색, 기존 CLI 통합이 서로 다른 경로라는 점은 결과를 비교할 때 중요합니다. 저자가 공개한 실험 설정은 코딩과 검색을 별도로 실행했고, Codex에 붙인 통합을 같은 방법으로 벤치마크하지 않았다고 밝힙니다. (출처: [선택적 CLI 통합과 벤치마크 범위](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L232-L291) · [동일 세션에서 쓰는 문서 도구](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/mcp.py#L18-L52) · [실험 설정과 공개판 차이](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/REPRODUCING.md#L56-L79))

## 한계와 주의점

위임 결과는 다음 판단에 필요한 정보만 압축합니다. 압축된 보고서에서 재현 조건이나 다른 파일과의 관계가 빠졌는지 확인하는 책임은 여전히 주 모델에 있습니다. 특히 문서의 관련 구간을 붙이는 기능은 주장이 사실인지 채점하는 단계까지 포함하지 않습니다. 비용도 같은 문제를 어떤 도구로 조사했는지에 따라 달라집니다. 저자는 논문에서 BrowseComp-Plus의 파일 검색과 ClimbMix의 문서 단위 검색 사이에 비용 차이가 있다고 해석합니다. 또 공개판은 BrowseComp-Plus에서 주 모델에도 공통 문서 도구를 제공하며, 논문의 실험용 서버 환경과 동일하지 않습니다. (출처: [코딩 보고서에 대한 재확인 지시](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/instructions/delegent.md#L9-L17) · [근거 문장 선택과 반환](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/delegate.py#L233-L275) · [검색 환경별 설명](https://arxiv.org/html/2611.33098v1#S4) · [공개판과 실험 코드 차이](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/REPRODUCING.md#L56-L69))

문서가 있는 위치와 모델이 호출되는 위치도 구분해야 합니다. README는 코딩 하위 에이전트가 조사 파일과 도구 출력을 SLM으로 보내며, 독립 검색의 결과 파일에 질문·답변·위임 기록이 남는다고 설명합니다. 저장소는 Apache 2.0 라이선스를 표기하고, 검색 하위 에이전트의 AREX-Turbo 프롬프트와 도구 스키마를 NOTICE에 명시합니다. (출처: [데이터와 도구 권한](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/README.md#L407-L417) · [저장소 라이선스](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/LICENSE) · [AREX-Turbo 출처](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/NOTICE#L1-L6))

## 정리

Delegent의 비용 절감은 주 모델이 모든 단계에서 도구 출력을 다시 읽는 횟수를 줄이는 데서 나옵니다. 코딩에서는 Claude Code의 모델 요청을 역할별로 나누고, 문서 검색에서는 작은 모델의 짧은 보고서를 주 모델에 넘깁니다. 보고서가 짧아질수록 무엇을 남길지와 무엇을 다시 확인할지가 중요합니다. 그 경계가 검색 구현의 근거 첨부와 비용 장부에 각각 드러납니다. (출처: [코딩 릴레이의 역할 분기](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/relay.py#L69-L82) · [검색 보고서·근거 문장](https://github.com/castorini/delegent/blob/aff89e46e4ef914f6e98b9f5f35b4c14a3230b34/src/delegent/delegate.py#L259-L275) · [논문 5절 비용 분석](https://arxiv.org/html/2611.33098v1#S5))

### 이 글에서 다루지 못한 부분

분석 범위는 커밋 `aff89e46e4ef914f6e98b9f5f35b4c14a3230b34`의 런처, 역할 라우팅, 로컬 검색과 근거 조회·사용량 기록입니다. Claude Code·Codex 통합 설치의 설정 병합 세부와 외부 ClimbMix 검색 서버 구현은 범위에서 제외했습니다. 대상 레포의 설치나 벤치마크 재현은 수행하지 않았으며, 표의 수치는 저자 보고값입니다.
