---
type: "Repo Review"
title: "[Repo Review] OpenCompass — 점수 한 줄 뒤에 있는 평가 파이프라인"
description: "OpenCompass의 설정·작업 분할·추론·채점·요약 흐름을 GSM8K 데모 코드로 추적하고, 프롬프트와 후처리 및 결과 재사용이 평가 조건에 미치는 영향을 설명합니다."
date: "2026-12-01"
tags:
  - "Repo Review"
  - "Python"
  - "Tools"
  - "Prompt Engineering"
resource: "https://github.com/open-compass/opencompass/tree/4f3812d4a1fb7ab80ab1f91e04494881400a165b"
generated:
  by: "process:blog-review"
  at: "2026-12-01T06:01:23+09:00"
sources:
  - id: "github:open-compass/opencompass@4f3812d4a1fb7ab80ab1f91e04494881400a165b"
    resource: "https://github.com/open-compass/opencompass/tree/4f3812d4a1fb7ab80ab1f91e04494881400a165b"
    title: "OpenCompass"
    authors:
      - "OpenCompass Contributors"
    last_modified: "2026-11-24T17:43:42+08:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-01T06:01:23+09:00"
source_id: "open-compass/opencompass"
source_revision: "4f3812d4a1fb7ab80ab1f91e04494881400a165b"
source_type: "repo"
source_url: "https://github.com/open-compass/opencompass/tree/4f3812d4a1fb7ab80ab1f91e04494881400a165b"
visual_sources:
  - path: "/img/reviews/2026/opencompass-review/evaluation-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/cli/main.py#L278-L506"
    caption: "설정·추론·평가·요약의 기본 순차 경로. 리뷰어 작성, 분석 커밋 기준. WatchTask 병렬 분기는 본문에서 따로 설명합니다."
  - path: "/img/reviews/2026/opencompass-review/gsm8k-path.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/configs/datasets/gsm8k/gsm8k_gen_1d7fe4.py#L7-L39"
    caption: "GSM8K 데모의 요청 구성과 숫자 정답 비교. 리뷰어 작성, 분석 커밋 기준. 실제 평가 결과를 그린 도식이 아닙니다."
---

## 들어가며: 모델 이름만 같으면 같은 시험일까요

언어 모델 두 개를 같은 문제집으로 평가했습니다. 한쪽은 문제만 읽었고, 다른 쪽은 풀이 예시 네 개를 먼저 받았습니다. 답변 뒤에서 정답을 꺼내는 규칙도 다릅니다. 이때 점수 차이를 모델의 능력 차이라고만 설명하기는 어렵습니다. 모델을 부르는 일보다 **무슨 조건에서 답하게 하고, 무엇을 정답으로 셌는지**가 먼저 정리되어야 합니다.

OpenCompass는 그 평가 절차를 설정과 코드로 묶는 도구입니다. 모델·데이터셋을 고르면 요청을 만들고, 작업을 나눠 실행하고, 답변을 채점해 표로 모읍니다. 여러 모델을 지원한다는 소개보다 흥미로운 부분은 이 단계들이 어떻게 분리되어 있는가입니다. 답변을 다시 만들지 않고 평가 규칙만 바꾸거나, 중단된 추론을 이어 갈 수 있는 이유도 이 구조 안에 있습니다.

이 글은 [커밋 `4f3812d4a1fb7ab80ab1f91e04494881400a165b`](https://github.com/open-compass/opencompass/tree/4f3812d4a1fb7ab80ab1f91e04494881400a165b)을 고정해 읽었습니다. 레포에 기록된 패키지 버전은 **0.5.5**, Python 요구 조건은 **3.9 이상**, 라이선스는 **Apache 2.0**입니다. 대상 패키지 설치·모델 호출·평가 실행은 하지 않았습니다. 아래의 흐름은 정적 코드 분석이며, 점수나 처리 속도를 직접 측정한 결과는 아닙니다. (출처: [버전](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/__init__.py#L1), [패키지 정의](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/setup.py#L123-L156), [라이선스](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/LICENSE#L1-L15))

## 무엇인가: 답변 생성과 채점을 분리한 모델 평가 도구

OpenCompass는 **모델·데이터셋·프롬프트·평가기를 설정으로 조합하는 대규모 모델 평가 프레임워크**입니다. README는 지식·추론·코딩·과학·언어·긴 문맥·안전 영역의 100개 이상 데이터셋, 로컬 모델과 API 모델, HuggingFace·LMDeploy·vLLM 백엔드, VLMEvalKit 연동을 소개합니다. 이는 분석 커밋의 프로젝트 설명이며, 이 리뷰에서 모든 조합의 동작을 검증했다는 뜻은 아닙니다. (출처: [README 소개](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/README.md#L55-L63))

확장 지점은 역할별로 나뉩니다. `MODELS`는 모델, `LOAD_DATASET`은 데이터 로더, `ICL_PROMPT_TEMPLATES`는 요청 형식, `ICL_RETRIEVERS`는 문맥에 넣을 예시 선택, `ICL_INFERENCERS`는 추론 방식, `ICL_EVALUATORS`는 채점기를 등록합니다. Partitioner와 Runner도 별도 등록 대상입니다. 새 모델을 넣는 일과 작업을 어느 장비에 배치하는 일이 같은 클래스에 묶이지 않습니다. (출처: [등록 체계](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/registry.py#L18-L49))

여기서 추론(inference)은 모델의 답변을 만드는 단계이고, 평가(evaluation)는 이미 만들어진 답변을 규칙이나 다른 모델로 채점하는 단계입니다. 프레임워크는 둘을 이어 실행할 수도 있고 따로 실행할 수도 있습니다. 결과 요약은 그 뒤에 있는 세 번째 작업입니다.

## 아키텍처: 설정을 읽은 뒤 산출물의 경계를 나눕니다

`opencompass` 명령은 `opencompass.cli.main:main`으로 연결됩니다. 레포 루트의 `run.py`도 같은 함수를 부릅니다. 하나는 설치된 콘솔 명령이고, 다른 하나는 소스 트리에서 사용하는 얇은 진입점입니다. (출처: [콘솔 등록](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/setup.py#L180-L184), [run.py](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/run.py#L1-L4))

![OpenCompass가 모델과 데이터셋 설정을 저장한 뒤 추론 결과, 평가 결과, 최종 요약표를 별도 단계와 디렉터리로 만드는 흐름]({{ '/img/reviews/2026/opencompass-review/evaluation-flow.svg' | relative_url }})

설정에서 추론·평가·요약까지의 기본 경로입니다. 리뷰어 작성, 분석 커밋 기준. 출처: [CLI의 단계 구성과 실행 분기](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/cli/main.py#L278-L506).
{: .caption}

| 위치 | 맡는 일 | 다음 단계에 넘기는 것 |
| --- | --- | --- |
| `cli/main.py`, `utils/run.py` | 명령 인자와 설정을 합쳐 실행 조건 결정 | 모델·데이터셋·추론·평가 설정 |
| `partitioners/` | 모델과 데이터셋 조합을 작업 단위로 분할 | 작업별 설정 |
| `runners/` | 로컬·Slurm·DLC 실행 전략으로 작업 기동 | 작업 로그와 종료 상태 |
| `tasks/openicl_infer.py` | 모델·데이터·프롬프트·추론기를 조립 | `predictions/`의 샘플별 답변 |
| `tasks/openicl_eval.py` | 예측과 정답을 읽고 후처리·채점 | `results/`의 지표와 판정 |
| `summarizers/default.py` | 지표 수집·그룹 집계·표 생성 | `summary/`의 TXT·CSV·Markdown |

이 표는 이번에 따라간 주요 경로입니다. 데이터셋마다 로더와 채점기의 세부 규칙은 달라집니다. 수학 문제의 최종 숫자를 비교하는 방식과 긴 자유 응답을 심사 모델에 보내는 방식은 같은 `eval` 단계에 들어가도 전혀 다른 측정입니다.

## 작동 원리: GSM8K 데모 한 번을 코드로 따라가 봅니다

대표 경로는 레포의 빠른 시작 문서에 있는 **GPT-6-astra Responses API 모델 설정과 GSM8K 64개 데모**입니다. 문서의 예제와 실제 설정을 함께 읽어 요청·예측·채점의 조건이 어디에서 결정되는지 보겠습니다. 여기서 모델 이름은 분석 커밋에 들어 있는 설정 값입니다. 서비스의 현재 제공 여부나 API 호환성을 직접 시험하지는 않았습니다. (출처: [빠른 시작 문서](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/docs/en/get_started/quick_start.md#L1-L5))

### 1. 설정 파일과 단축 인자가 같은 구성으로 모입니다

설정 파일 경로가 있으면 `Config.fromfile`로 읽습니다. 파일을 지정하지 않았으면 `--models`, `--datasets` 등의 인자로 설정을 찾습니다. 모델 설정은 `models`, 데이터셋 설정은 이름 규칙에 맞는 목록을 꺼내 마지막에 하나의 `Config`로 합칩니다. 사용자가 파일로 보관한 실험과 터미널에서 빠르게 지정한 실험이 이후의 같은 파이프라인에 들어오는 구조입니다. (출처: [설정 우선순위](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/utils/run.py#L123-L184), [모델과 요약 설정 합치기](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/utils/run.py#L203-L275))

이때 단축 이름은 평가 조건 전체가 아닙니다. `gpt_6_astra.py`에는 API 주소·모델 경로·요청 속도·동시 작업 수·재시도 횟수·추론 노력 설정이 들어 있습니다. 예컨대 `query_per_second=1`, `max_workers=8`, `retry=10`, `reasoning.effort='max'`입니다. 이런 값을 버전과 함께 보관해야 같은 이름의 모델을 어떤 조건에서 호출했는지 설명할 수 있습니다. (출처: [모델 설정](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/configs/models/openai/gpt_6_astra.py#L3-L20))

CLI는 실행 폴더 아래 `configs/`에 해석된 설정을 저장한 뒤 그 파일을 다시 읽습니다. 이는 실행 조건을 남기는 장치입니다. Python 설정을 읽는 경로이므로, 임의의 외부 설정 파일을 단순한 비실행 데이터로 취급해서는 안 됩니다. (출처: [설정 저장과 재로딩](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/cli/main.py#L290-L328))

### 2. 문제 64개와 문맥 예시 네 쌍은 서로 다른 조건입니다

데모 설정은 GSM8K 설정을 가져와 데이터셋 약칭 앞에 `demo_`를 붙이고, `reader_cfg.test_range`를 문자열 **`[0:64]`**로 바꿉니다. 무작위 64개를 뽑는다는 뜻이 아니라 시험 분할의 앞부분을 잘라 쓰는 설정입니다. 질문 열은 `question`, 정답 열은 `answer`입니다. (출처: [데모 범위](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/configs/datasets/demo/demo_gsm8k_chat_gen.py#L1-L7), [reader 설정](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/configs/datasets/gsm8k/gsm8k_gen_1d7fe4.py#L7))

로더의 일반 경로는 `train.jsonl`, `test.jsonl`을 읽어 데이터셋으로 만드는 방식입니다. `DATASET_SOURCE=ModelScope`이면 다른 로딩 경로로 들어갑니다. 같은 데이터셋 클래스여도 실제 자료가 어디에서 왔는지 따로 확인해야 하는 이유입니다. (출처: [GSM8K 로더](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/datasets/gsm8k.py#L15-L35))

여기에는 이름만 보고 놓치기 쉬운 조건이 있습니다. 이 설정은 `ZeroRetriever`를 쓰지만, **프롬프트 자체에 문제·풀이 네 쌍이 이미 들어 있습니다.** `ZeroRetriever`는 검색해서 추가할 예시 인덱스를 빈 목록으로 반환할 뿐입니다. 하드코딩된 문맥 예시까지 지우는 기능은 없습니다. 따라서 이를 예시 없는 zero-shot 평가라고 부르면 실제 요청과 달라집니다. (출처: [프롬프트의 고정 예시 네 쌍과 마지막 질문](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/configs/datasets/gsm8k/gsm8k_gen_1d7fe4.py#L9-L26), [ZeroRetriever](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/openicl/icl_retriever/icl_zero_retriever.py#L11-L29))

요청의 끝은 다음과 같은 형식입니다. 아래는 원문 설정에서 마지막 질문 형식만 발췌한 것이며, 그 앞의 네 쌍은 생략했습니다.

```text
Question: {question}
Let's think step by step
Answer:
```

출처: [GSM8K 프롬프트 설정 22행](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/configs/datasets/gsm8k/gsm8k_gen_1d7fe4.py#L22). 원문 코드는 Apache 2.0으로 공개되어 있습니다.

### 3. Partitioner는 작업을 나누고 Runner는 실행합니다

추론 설정이 별도로 없으면 기본 구성은 `NumWorkerPartitioner`와 `OpenICLInferTask`를 사용합니다. 로컬 실행이 기본이고, Slurm이나 DLC 옵션이 있으면 Runner 구성이 달라집니다. 기본 평가 구성은 `NaivePartitioner`와 `OpenICLEvalTask`입니다. **일감을 어떻게 나눌지와 어떻게 실행할지를 분리**한 셈입니다. (출처: [기본 추론·평가 구성](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/utils/run.py#L417-L469))

`NumWorkerPartitioner`는 모델·데이터셋 조합을 순회하며, 이미 최종 예측 파일이 있으면 건너뜁니다. 분할이 필요하면 시험 범위를 조각내고 약칭에 `_0`, `_1` 같은 접미사를 붙입니다. 기본 heuristic 전략에서는 조각을 작업자별 버킷에 순서대로 배분합니다. 이는 평가 문항을 새로 만드는 기능이 아니라 기존 범위를 실행 단위로 나누는 기능입니다. (출처: [분할과 기존 파일 확인](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/partitioners/num_worker.py#L55-L111), [분할 범위 생성](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/partitioners/num_worker.py#L122-L136))

일반 로컬 실행은 작업 설정을 임시 파일로 저장하고 작업 명령을 만들어 subprocess로 실행합니다. 표준 출력과 오류는 작업 로그로 모으며, 종료 코드가 0이 아니면 실패 로그 위치를 남깁니다. `--debug`에는 같은 프로세스에서 작업을 실행하고 추론 모델 객체를 재사용하는 별도 분기도 있습니다. (출처: [일반 실행과 종료 코드](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/runners/local.py#L208-L257), [debug 경로](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/runners/local.py#L105-L145))

CLI의 일반 경로에서는 추론 Runner가 끝난 뒤 평가 Runner를 호출합니다. 다만 평가 task가 `OpenICLEvalWatchTask`인 구성에서는 평가 스레드와 추론을 병행하고 heartbeat로 상태를 조정합니다. 모든 설정이 “추론 전부 완료 후 채점”으로만 동작한다고 일반화할 수는 없습니다. (출처: [순차·WatchTask 병렬 분기](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/cli/main.py#L448-L467))

### 4. 추론기는 요청과 답변을 남기고, 모델 어댑터가 API를 호출합니다

`OpenICLInferTask`는 데이터셋마다 프롬프트·retriever·inferencer를 조립합니다. 모델 설정의 배치 크기나 출력 길이는 추론기 설정에 해당 키가 없을 때만 기본값으로 채웁니다. 이 데모의 데이터셋 추론기에는 `max_out_len=512`가 이미 있으므로, 모델 설정의 `max_out_len=131072`가 이를 덮어쓰지 않습니다. 설정 파일 한 곳만 읽고 유효 출력 한도를 판단하면 놓칠 수 있는 차이입니다. (출처: [조립과 기본값 처리](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/tasks/openicl_infer.py#L105-L162))

`GenInferencer`는 예시 인덱스와 템플릿으로 요청 목록을 만든 뒤 배치 단위로 모델을 호출합니다. 모델의 입력 형식으로 변환한 요청, 예측, 정답을 출력 핸들러에 전달하고, 완료하면 JSON 파일을 씁니다. 정답은 결과 보관용으로 분리되어 처리되며, 이 설정의 마지막 질문 템플릿은 `question`을 사용합니다. 정답 열이 데이터에 있다는 사실만으로 그 정답이 모델 요청에 포함된다고 볼 수는 없습니다. (출처: [요청 생성·정답 분리·호출](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/openicl/icl_inferencer/icl_gen_inferencer.py#L103-L187), [결과 저장](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/openicl/icl_inferencer/icl_gen_inferencer.py#L190-L260))

API 경계는 `OpenAISDKResponse`입니다. 내부 메시지를 Responses API의 `input`으로 바꾸고, 출력 길이를 `max_output_tokens`에 넣으며, 추가 설정을 합친 뒤 SDK의 `responses.create`를 호출합니다. 앞서 본 512는 이 경로에 넘기는 값이며, 실제 요청 전 문맥 길이 처리와 추가 옵션이 적용됩니다. API 서비스가 이를 받아 어떤 답변을 돌려주는지는 이번 정적 분석에서 실행 검증하지 않았습니다. (출처: [요청 데이터 구성](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/models/openai_response.py#L297-L321), [SDK 호출](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/models/openai_response.py#L150-L180))

오류 처리도 답변 해석의 일부입니다. 추출된 텍스트가 있으면 반환하고, 텍스트가 없을 때 content filter나 완료 상태에 따라 빈 문자열을 반환할 수 있습니다. 설정한 상태 코드에는 지정된 오류 문자열을 돌려주는 경로도 있고, 재시도를 모두 소진하면 `RuntimeError`를 발생시킵니다. 그러므로 모든 실패가 같은 예외나 같은 정답률 하락으로 나타나는 구조는 아닙니다. (출처: [응답·실패 분기](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/models/openai_response.py#L180-L232))

### 5. 평가기는 문장을 이해하기 전에 정답을 꺼냅니다

![GSM8K 데모가 시험 문제 64개와 고정 예시 네 쌍으로 요청을 만들고 모델 답변의 마지막 숫자를 정답과 비교하는 경로]({{ '/img/reviews/2026/opencompass-review/gsm8k-path.svg' | relative_url }})

GSM8K 데모의 요청 구성과 숫자 채점 경로입니다. 리뷰어 작성, 분석 커밋 기준. 출처: [데이터셋 설정](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/configs/datasets/gsm8k/gsm8k_gen_1d7fe4.py#L7-L39), [후처리와 채점](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/datasets/gsm8k.py#L38-L81). 평가 점수는 재현하지 않았습니다.
{: .caption}

`OpenICLEvalTask`는 시험 데이터와 예측 파일을 따로 읽습니다. 분할 파일이면 `_0`, `_1` 순서로 읽어 연결합니다. 일반 예측의 후처리는 **모델 지정 후처리 → 데이터셋 평가 설정의 후처리** 순서입니다. 최종 evaluator에는 함수 서명에 맞는 입력만 전달합니다. (출처: [예측 파일 읽기](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/tasks/openicl_eval.py#L152-L193), [후처리 순서](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/tasks/openicl_eval.py#L229-L255), [채점기 구성과 입력 선택](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/tasks/openicl_eval.py#L263-L317))

이 GSM8K 설정의 규칙은 구체적입니다. 정답은 `#### ` 뒤를 꺼내 쉼표를 없앱니다. 예측은 `Question:` 뒤를 먼저 버리고, 천 단위 쉼표를 제거한 뒤 정규식으로 숫자를 찾아 **마지막 숫자**를 택합니다. 숫자가 없으면 `NULL`입니다. `Gsm8kEvaluator`는 문자열이 같거나 숫자 차이가 허용 오차보다 작으면 정답으로 셉니다. 이것은 풀이의 논리 전체를 심사하는 방식이 아닙니다. (출처: [후처리·정답 비교](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/datasets/gsm8k.py#L38-L81))

아래는 해당 함수들의 입력·분기를 줄여 쓴 **설명용 의사코드**입니다. 레포의 실제 실행 코드나 측정 결과를 복사한 것은 아닙니다.

```text
참조 정답 = answer에서 "#### " 뒤를 꺼내 쉼표 제거
예측 후보 = 모델 답변에서 "Question:" 이전 부분
예측 후보의 천 단위 쉼표 제거
예측 숫자 = 발견한 마지막 숫자, 없으면 "NULL"

예측과 참조의 개수가 다르면 error 반환
각 문항에서:
    문자열이 같거나 숫자 차이 < 0.000001이면 correct
출력 = accuracy(정답 수 / 문항 수 × 100), 문항별 details
```

이 흐름에서는 모델이 설명을 잘했는가와 후처리기가 답을 잘 추출했는가가 구별됩니다. 같은 원문 답변도 추출 규칙을 바꾸면 채점 입력이 달라집니다. 모델·문제집 이름 옆에 프롬프트 버전과 후처리 규칙을 같이 적어야 하는 이유가 코드에 드러납니다.

자유 응답 평가에는 별도 경로가 있습니다. `LMEvaluator`는 `judge_cfg`로 심사 모델과 `GenInferencer`를 만들고, 평가용 템플릿에 예측·참조 등을 넣어 다시 추론한 뒤 후처리합니다. 앞의 GSM8K 숫자 비교가 규칙 기반 평가라면, 이쪽은 **심사 모델과 평가 프롬프트도 측정 조건인 평가**입니다. 동일 플랫폼을 쓴다는 이유로 두 점수를 같은 종류의 객관적 판정으로 취급해서는 안 됩니다. (출처: [심사 모델 구성](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/openicl/icl_evaluator/lm_evaluator.py#L124-L160), [심사 요청과 후처리](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/openicl/icl_evaluator/lm_evaluator.py#L333-L367))

### 6. 파일 재사용과 중단 복구는 같은 실험이라는 증명과 다릅니다

`--reuse`는 실행 디렉터리를 고르는 기능입니다. 값 없이 쓰면 작업 폴더 안 이름을 정렬해 마지막 폴더를 선택하고, 값을 주면 해당 실행 폴더를 사용합니다. `eval`, `viz` 모드에는 `--reuse` 또는 station에서 결과를 읽는 설정이 필요합니다. (출처: [모드와 기존 실행 선택](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/cli/main.py#L296-L316))

기존 결과를 건너뛰는 판단은 여러 곳에 있습니다. `NumWorkerPartitioner`와 `NaivePartitioner`는 출력 파일의 존재를 확인하고, 추론·평가 task도 해당 파일이 있으면 그 조합을 건너뜁니다. 파일 경로의 기본 구성은 `root/모델약칭/데이터셋약칭.json`입니다. 이 경로 생성 함수는 프롬프트·모델 옵션 전체의 내용을 해시해 파일명으로 쓰지 않습니다. 따라서 **같은 약칭·실행 폴더에서 설정을 바꿨다는 사실을 파일 존재 검사만으로 알아내지는 못합니다.** 이는 확인한 재사용 경로의 성질이며, 레포의 모든 저장 기능을 포괄한 주장은 아닙니다. (출처: [평가 작업의 기존 파일 확인](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/partitioners/naive.py#L63-L81), [추론 task의 확인](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/tasks/openicl_infer.py#L98-L103), [평가 task의 확인](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/tasks/openicl_eval.py#L80-L98), [출력 경로](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/utils/abbr.py#L7-L48))

한편 생성 도중의 복구는 임시 JSONL을 읽어 이미 저장된 결과 수를 확인하고, 요청 목록의 그다음 위치부터 이어 가는 방식입니다. 최종 JSON이 있으면 작업 전체를 생략하는 동작과 구별해야 합니다. (출처: [중간 결과 복구](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/openicl/icl_inferencer/icl_gen_inferencer.py#L121-L133))

### 7. 요약표는 채점을 새로 하지 않고 결과를 모읍니다

`DefaultSummarizer`는 `results/` 파일에서 수치형 지표를 골라 표를 만듭니다. 파일이 없거나 결과에 `error`가 있으면 그 항목을 정상 점수로 수집하지 않습니다. 여러 하위 데이터셋을 그룹으로 묶을 때에는 필요한 지표가 빠져 있으면 그룹에 오류를 남기고 집계를 건너뜁니다. 정상 지표에는 평균·가중 평균·합계·조화평균·표준편차 등의 설정을 적용할 수 있습니다. 하나의 “종합 점수”도 집계 정의를 함께 보아야 합니다. (출처: [결과 수집](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/summarizers/default.py#L86-L118), [그룹 누락 처리](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/summarizers/default.py#L143-L175), [집계 연산](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/summarizers/default.py#L215-L247))

최종 표는 TXT·CSV·Markdown으로 저장됩니다. 표의 한 칸을 검토하려면 `summary/`에서 시작해 `results/`의 문항별 판정, `predictions/`의 실제 답변, `configs/`의 요청·평가 조건으로 거슬러 올라갈 수 있습니다. 프레임워크가 제공하는 것은 점수 한 줄만이 아니라 그 점수를 설명할 산출물의 구조입니다. (출처: [요약 출력](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/summarizers/default.py#L339-L410))

## 설치와 사용: 문서의 명령과 분석한 코드를 구분합니다

다음은 같은 커밋의 설치·빠른 시작 문서에 있는 명령입니다. 실행한 결과가 아니라 사용 경로를 보여 주기 위한 인용입니다. 기본 패키지와 API용 추가 의존성을 선택하는 예가 있으며, 로컬 모델 백엔드는 별도의 PyTorch·CUDA·프레임워크 호환 조건을 확인하도록 문서가 안내합니다. (출처: [설치 문서](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/docs/en/get_started/installation.md#L1-L44))

```bash
pip install "opencompass[api]"
```

위 명령은 실행 시점의 패키지를 설치하므로 이 리뷰의 고정 SHA와 자동으로 같아지지 않습니다. 이번 분석은 패키지 다운로드 결과가 아니라 지정한 소스 커밋을 대상으로 했습니다.

빠른 시작 문서는 `gpt_6_astra` 설정과 데모 데이터셋을 다음처럼 선택합니다. API 키는 사용자가 모델 설정에서 준비해야 하며, 이 모델 설정의 기본 `key='ENV'`는 `OPENAI_API_KEY`를 가리키고, 빠른 시작 문서는 별도로 `OPENCOMPASS_API_KEY`를 읽도록 설정을 바꾸는 방법을 설명합니다. (출처: [키 설정](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/docs/en/get_started/quick_start.md#L5-L46), [CLI 예시](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/docs/en/get_started/quick_start.md#L82-L100))

```bash
opencompass \
    --models gpt_6_astra \
    --datasets demo_gsm8k_chat_gen \
    --work-dir outputs/quick_start_cli \
    --debug
```

설정 파일로 실행하는 문서 예시에는 `opencompass quick_start_eval.py --dry-run`도 있습니다. 구현상 이 옵션은 추론을 실제 실행하기 전 반환하지만, 그 전에 실행 폴더를 만들고 설정을 저장·재로딩하고 작업을 나눕니다. **모델 호출을 하지 않는 확인 경로이지, 파일을 전혀 만들지 않는 순수 검사 명령은 아닙니다.** (출처: [dry-run 처리](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/cli/main.py#L285-L328), [작업 분할 뒤 반환](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/cli/main.py#L378-L387))

## 한계와 주의점: 평가 조건의 통일은 설정에서 시작됩니다

코드에서 확인한 가장 중요한 조건은 **모델 이름만으로 평가가 정의되지 않는다**는 점입니다. 이번 데모에는 시험 범위 64개, 템플릿 안의 예시 네 쌍, 단계별 설정 우선순위, 숫자 추출 규칙이 함께 작동합니다. 서로 다른 프롬프트나 후처리로 얻은 점수를 한 줄에서 비교하면 그 차이가 어디에서 왔는지 알기 어렵습니다.

또한 재사용을 켰다는 사실이 입력·설정의 동일성을 증명하지 않습니다. 이번에 읽은 기본 경로는 약칭으로 만든 출력 파일이 있으면 생략하고, 임시 결과가 있으면 이어 갑니다. 저장된 설정과 실제 사용한 모델·데이터·평가기 조건을 결과에 연결하는 일이 여전히 필요합니다. 이는 재사용 기능을 부정하는 지적이 아니라, 재사용의 판단 단위를 명확히 읽는 것입니다.

실행 완료와 점수의 존재도 분리해서 보아야 합니다. Runner는 작업 종료 상태를 기록하고, 요약기는 파일이 없거나 오류인 결과를 정상 수치로 읽지 않습니다. 최종 표만으로 모든 예정 작업이 성공했다고 판단할 수는 없습니다. (출처: [Runner의 실패 상태 요약](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/runners/base.py#L57-L85), [요약기의 누락·오류 처리](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/opencompass/summarizers/default.py#L90-L109))

Python 최소 버전과 모든 평가 기능의 실행 조건도 같지 않습니다. 설치 문서는 Python 3.12를 권장하지만, `pyext==0.7`에 의존하는 APPS·TACO·LiveCodeBench Code Generation은 Python 3.10 환경을 안내합니다. `setup.py`에는 Python 3.11 이상에서 해당 의존성을 건너뛰며 관련 평가를 사용할 수 없다는 경고가 있습니다. 기본 설치가 된다는 것과 모든 데이터셋의 코드 실행 평가가 된다는 것은 다른 확인입니다. (출처: [버전별 설치 조건](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/docs/en/get_started/installation.md#L3-L16), [패키징의 경고](https://github.com/open-compass/opencompass/blob/4f3812d4a1fb7ab80ab1f91e04494881400a165b/setup.py#L35-L46))

라이선스는 Apache 2.0입니다. 이 리뷰는 핵심 코드의 설명용 의사코드와 짧은 문서·템플릿 발췌, 리뷰어 작성 도식으로 흐름을 재구성했습니다. 모든 데이터셋·모델·외부 API의 이용 조건까지 이 레포의 라이선스 하나로 결정되는 것은 아닙니다.

## 정리: 점수를 설명할 수 있도록 단계를 남깁니다

OpenCompass에서 배울 만한 설계는 추론·평가·요약의 책임을 나누고 그 사이에 파일을 남긴다는 점입니다. Partitioner가 조합을 실행 단위로 나누고, Runner가 작업을 기동하며, task가 모델 답변과 채점을 연결합니다. 덕분에 마지막 점수에서 실제 답변과 평가 조건으로 돌아가는 경로가 생깁니다.

GSM8K 데모를 따라가면 그 경로가 구체적으로 보입니다. `ZeroRetriever`라는 이름 뒤에도 고정 예시가 있을 수 있고, 모델 설정의 출력 길이보다 데이터셋 추론기의 값이 우선할 수 있으며, 잘 쓰인 설명도 마지막 숫자를 추출하는 규칙을 거쳐 점수가 됩니다. 평가 도구를 이해한다는 것은 어떤 모델을 지원하는지뿐 아니라 **무엇을 입력했고 어떤 절차로 정답을 셌는지**까지 읽는 일입니다.

### 이 글에서 다루지 못한 부분

이번 정적 분석은 기본 CLI·설정·분할·로컬 Runner·생성 추론·평가 task·기본 요약기와 GSM8K/API 대표 경로를 다뤘습니다. 모든 모델 어댑터, 전체 데이터셋별 프롬프트·지표, Slurm·DLC의 실제 실행, WatchTask 내부의 동시성, VLMEvalKit 연동, 코드 실행 채점의 격리 수준, 주관식 평가의 모든 다단계 구성, station의 저장·조회 구현과 반복 분석 도구 전체는 검토하지 않았습니다. 모델 정확도·비용·지연·API 가용성도 측정하지 않았습니다.
