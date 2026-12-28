---
type: "Repo Review"
title: "[Repo Review] Basalt — GPU 메모리에 다 못 올린 모델은 누가 계산할까?"
description: "Basalt가 Qwen4의 전문가 가중치를 GPU로 옮길지 CPU에서 계산할지 결정하는 과정을 따라가고, 출력 유형에 따라 달라지는 생성 속도를 비교합니다."
date: "2026-12-28"
tags:
  - "Repo Review"
  - "NVIDIA"
  - "머신러닝"
  - "Python"
resource: "https://github.com/jesdga95/basalt/tree/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55"
generated:
  by: "process:blog-review"
  at: "2026-12-28T23:10:41+09:00"
sources:
  - id: "github:jesdga95/basalt"
    resource: "https://github.com/jesdga95/basalt/tree/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55"
    title: "Basalt"
    author: "Jesús Gulfo"
    last_modified: "2026-12-28T13:54:56Z"
status: "stable"
year: "2026"
analyzed_at: "2026-12-28T23:10:41+09:00"
source_id: "jesdga95/basalt"
source_revision: "8f4fdce6e1a8558bd4534d4f831cb08e5b002e55"
source_title: "Basalt"
source_type: "repo"
source_url: "https://github.com/jesdga95/basalt/tree/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55"
visual_sources:
  - path: "/img/reviews/2026/jesdga95-basalt/dispatch.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L138-L215"
    caption: "Qwen4의 단일 GPU 경로에서 호스트가 전문가 연산을 배분하는 과정입니다. 리뷰어 작성, 분석 커밋 기준."
---

## 한 단어만 답해 달라고 했는데

Basalt의 첫 채팅 예제는 참 짧습니다. “Reply with the word ready.” 준비됐다는 말 한 단어만 해 달라는 요청입니다. 이걸 보내려고 내려받는 파일 이름은 `Qwen4-35B-A3B-NVFP4.basalt`입니다. 이름에 들어간 35B를 보니 답변보다 먼저 궁금해지는 게 있습니다. **내 그래픽카드에 이 모델이 다 안 들어가면 어떻게 될까요?** (출처: [README의 모델 팩과 첫 요청](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/README.md#L88-L145))

시스템 메모리인 RAM에 나머지를 두면 일단 보관할 곳은 생깁니다. 그런데 다음 단어를 고르는 도중에 마침 RAM에 있는 가중치가 필요해지면요? 그때마다 GPU로 복사하는 게 빠를까요, 아니면 CPU가 그 자리에서 계산한 뒤 결과만 돌려주는 게 빠를까요?

Basalt는 두 방법을 모두 씁니다. 재밌는 부분은 **같은 층을 계산하는 중에도 어느 가중치를 몇 번 쓸지에 따라 선택이 갈린다**는 점입니다. 이 결정을 내리는 코드를 따라가 봤습니다. (출처: [전문가별 작업 배분](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L138-L215))

## Basalt가 다루는 두 가지 메모리

Basalt는 NVIDIA Blackwell GPU에서 대형 언어 모델을 돌리는 로컬 추론 엔진입니다. OpenAI와 Anthropic 형식의 API를 제공하고, GPU 메모리(VRAM)에 담지 못한 모델의 일부를 시스템 RAM에 둘 수 있습니다. 여기서는 별도 그래픽카드 한 장으로 Qwen4-35B-A3B를 돌리는 경우를 따라갑니다. (출처: [지원 모델과 장치](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/README.md#L3-L6))

이 모델은 여러 개의 작은 신경망을 두고 입력에 따라 일부를 골라 쓰는 MoE(Mixture of Experts) 구조입니다. 각각을 **전문가**라고 부릅니다. 모델 문서에 따르면 한 층에 선택 대상이 256개 있고, 토큰 하나가 그 층을 지날 때 라우터가 그중 8개를 고릅니다. 공통으로 쓰는 공유 전문가도 하나 따로 있습니다. (출처: [Qwen4의 층 구성](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/docs/models/qwen4-35b-a3b.md#L55-L58))

그렇다면 8개만 GPU에 올리면 될까요? 다음 토큰에서도 같은 8개를 쓰리라는 보장이 없습니다. 게다가 VRAM에는 앞에서 읽은 내용을 다시 참조하기 위한 **키·값 캐시(KV 캐시)**도 들어갑니다. 대화가 길어져 이 캐시가 가득 차면 카드에 상주시킨 전문가 수를 줄여 공간을 확보하는 방법도 있습니다. 긴 문맥을 받고 싶은 사람과 짧은 답을 빨리 받고 싶은 사람이 같은 카드에서 다른 설정을 쓸 이유입니다. (출처: [KV 캐시 포화 시 조정 기준](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/docs/metrics.md#L112-L118))

## 채팅 요청이 C++ 엔진에 닿기까지

저장소에서 제일 먼저 눈에 띄는 경계는 `serve/`와 `src/`입니다. Python 서버가 클라이언트와 대화하고 C++·CUDA 엔진이 모델을 실행합니다. 둘은 별도 프로세스라서 HTTP 요청 하나가 들어올 때마다 모델을 처음부터 여는 구조를 피할 수 있습니다. (출처: [Python 환경](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/pyproject.toml#L1-L7), [빌드 언어](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/CMakeLists.txt#L13), [엔진 프로세스와 파이프](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/docs/architecture/serving.md#L25-L40))

1. **요청을 읽습니다.** `POST /v1/chat/completions`가 들어오면 `serve/handler.py`가 `_openai`를 호출합니다. 여기서 메시지와 도구를 분리하고 샘플링 설정과 출력 길이를 확인합니다. `svc.prepare`가 돌려준 토큰 ID와 생성 한도가 `openai_chunks`에 들어갑니다. (출처: [경로 분기](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/serve/handler.py#L822-L827), [입력 처리](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/serve/handler_chat.py#L33-L63))
2. **엔진에 생성을 맡깁니다.** `openai_chunks`가 `svc.run`을 호출하면 서비스가 `engine.generate`에서 토큰을 받아옵니다. 단일 요청용 생성기는 엔진이 조용한 동안에도 연결이 살아 있음을 알리는 `None`을 보낼 수 있습니다. 이 값은 모델이 생성한 글자가 아닙니다. (출처: [청크 생성](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/serve/api/openai.py#L102-L110), [서비스와 엔진의 접점](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/serve/service.py#L265-L278), [단일 요청 생성기](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/serve/engine/process_solo.py#L35-L42))
3. **결과를 돌려줍니다.** 첫 예제처럼 스트리밍을 요청하지 않으면 조각을 모아 JSON 한 건으로 응답합니다. 스트리밍을 켜면 서버 전송 이벤트(SSE)로 조각마다 `data:`를 붙여 보내고 마지막에 `[DONE]`을 보냅니다. 이때 앞의 `None`은 연결 유지용 주석으로 바뀝니다. (출처: [응답을 나누는 두 경로](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/serve/handler_chat.py#L64-L95))

방금 2번의 ‘토큰을 받아온다’에 거의 모든 계산이 숨어 있습니다. 그 안을 한 층만 확대해 보겠습니다.

![한 층에서 선택한 전문가의 연산이 VRAM 상주 GPU, PCIe 전송 후 GPU, CPU 작업 풀로 나뉘었다가 토큰별로 합쳐지는 흐름]({{ '/img/reviews/2026/jesdga95-basalt/dispatch.svg' | relative_url }})

Qwen4의 단일 GPU 경로에서 호스트가 전문가 연산을 배분하는 과정입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [작업 분기](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L138-L215), [결과 결합](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/kernels/native_moe.cu#L44-L68))
{: .caption}

## GPU로 옮길 전문가를 고르는 법

Basalt는 여러 토큰을 미리 제안하고 본 모델이 한꺼번에 확인하는 추측 디코딩을 지원합니다. 이렇게 한 번에 확인하는 구간이 코드에 나오는 `verify window`입니다. 여러 토큰이 같은 전문가를 골랐다면 가중치 한 묶음으로 처리할 입력이 여러 개 생깁니다. (출처: [초안 생성 방식](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/docs/models/qwen4-35b-a3b.md#L177-L183), [검증 구간의 작업 함수 선택](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/serve/verify.cpp#L388-L391))

### 1. 모델이 고른 목록을 다시 묶습니다

층을 여러 GPU에 나누지 않은 경우 `drive_pool_multi`가 층 번호를 기록하고 `expert_pool_dispatch_multi`에 입력 벡터와 전문가 ID 목록, 토큰 수, 토큰당 선택 수를 넘깁니다. 여기서부터는 호스트, 즉 CPU 쪽에서 GPU 작업 계획을 짜는 분기를 봅니다. GPU가 계획을 이미 넘겨준 경우에는 그 표를 그대로 읽습니다. (출처: [호출부](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/load/engine_local.cpp#L22-L31), [입력과 분기 조건](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L91-L148))

`first_of`는 같은 전문가 ID가 처음 등장한 위치를 가리키고, `distinct`에는 첫 등장 위치만 모읍니다. 그러면 토큰별 목록을 전문가별로 다시 읽을 수 있습니다. 한 전문가가 맡은 입력 한 건을 코드에서는 행(row) 하나로 셉니다. 같은 가중치를 여러 번 쓸 수 있어도 **토큰마다 입력이 다르니 계산 결과는 따로 남겨야 합니다.** 그래서 GPU 작업표에 원래 토큰 번호 `tok`와 결과를 써 넣을 위치 `dst`도 기록합니다. (출처: [중복 ID 정리](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L146-L161), [행별 목적지 보존](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L215-L233))

### 2. RAM에 있는 가중치를 옮길 만한지 따집니다

VRAM에 이미 있는 전문가는 GPU가 바로 맡습니다. 남은 후보 중에서도 전송을 허용하는 층이어야 하고, 가중치 데이터가 실제로 존재하면서 메모리 위치가 고정돼 있어야 전송 후보가 됩니다. PCIe는 여기서 시스템 RAM과 그래픽카드 사이로 데이터를 옮기는 통로입니다. (출처: [전송 가능 여부와 비용 계산](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L162-L190))

아래는 `ExpertTier::bus_by_rows`에서 일반 경로만 추린 의사코드입니다. 모든 후보를 전송 대상으로 삼는 옵션과 배열 초기화는 생략했습니다. (출처: [전송 대상 선택 함수](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/include/basalt/core/expert_tier.hpp#L854-L873))

```text
전송 비율 = CPU 계산 시간 / (CPU 계산 시간 + PCIe 전송 시간)
목표 = 반올림(상주하지 않은 전문가 수 × 전송 비율)
사용한 그룹 수 = 0

전송 가능한 전문가를 맡은 행이 많은 순서로 순회한다
    사용한 그룹 수가 목표에 도달했으면 종료한다
    필요한 그룹 수 = 올림(이 전문가의 행 수 / 그룹당 행 수)
    남은 임시 공간으로 감당할 수 없으면 다음 후보를 본다
    이 전문가를 GPU 전송 대상으로 표시한다
    사용한 그룹 수에 필요한 그룹 수를 더한다
```

여기서 제일 흥미로운 줄은 정렬 기준입니다. 한 번 옮긴 가중치로 여러 행을 계산할 수 있으니 이번 구간에서 **일감이 많은 전문가부터** 전송 기회를 줍니다. 반대로 통로가 느려져 전송 시간 추정치가 커지면 식의 분모가 커지고, GPU로 보낼 몫이 줄어듭니다.

그런데 왜 마지막에 전문가 수 대신 그룹 수를 더할까요? 이 경로에서 한 그룹은 최대 8행입니다. 경계값만 대입해 보면 8행은 한 그룹, 9행은 두 그룹입니다. 임시 공간이 한 그룹분만 남았다면 9행짜리를 건너뛰고 그 뒤의 더 작은 후보를 살펴봅니다. **목표는 배분을 멈출 기준이고, 임시 공간은 넘을 수 없는 상한**입니다. 이 둘을 구별해야 행이 가장 많은 전문가가 CPU에 남을 수도 있는 이유가 보입니다. (출처: [그룹 크기](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L85-L89), [목표와 용량 검사 순서](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/include/basalt/core/expert_tier.hpp#L861-L871))

### 3. 나눠서 계산한 결과를 토큰별로 합칩니다

호스트는 GPU가 맡을 작업표부터 공개합니다. 그다음 CPU 몫을 전문가 ID별로 묶어 작업 풀에 넘깁니다. GPU가 먼저 일을 시작할 수 있도록 순서를 잡은 셈입니다. 단, RAM 쪽에서 필요한 가중치 덩어리(blob)를 구하지 못하면 실패한 층과 전문가 번호를 기록하고 멈춥니다. 카드에 없는 것과 아예 읽을 수 없는 것은 다르게 처리합니다. (출처: [작업표 공개](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L252-L258), [CPU 작업 구성과 실행](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/expert_dispatch.cpp#L325-L390))

마지막에는 토큰별로 각 전문가의 출력에 라우터가 정한 가중치를 곱해 더하고, 공유 전문가의 출력도 반영합니다. 결합 연산을 다음 층의 첫 읽기와 합칠 수 있는 경우도 있습니다. 어느 장치에서 계산했든 원래 토큰의 자리를 기억해야 하는 이유가 여기 있습니다. (출처: [CUDA 결합 연산](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/kernels/native_moe.cu#L44-L68), [결합 시점 분기](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/src/models/qwen4exp/decode/verify/record_moe.cpp#L261-L294))

## 초당 1,080토큰이라는 숫자를 읽는 법

Qwen4 문서에서 눈에 띄는 수치는 초당 1,080토큰입니다. 그런데 같은 표에서 바로 아래로 한 줄만 내려가면 369가 나옵니다. 둘 다 RTX 5090 한 장을 400W로 설정하고, `--kv int8`, `--ple-io ram`, `--max-context 262144`를 적용한 결과입니다. 한 번에 요청 하나를 처리했고 두 번 중 두 번째 실행의 **출력 생성 속도**를 기록했습니다.

| 출력 유형 | 초안 생성 끔 | MTP | DFlash 2 |
| --- | ---: | ---: | ---: |
| 대화 | 313 | 392 | 445 |
| 정해진 형식의 구조화 출력 | 313 | 529 | 1,080 |
| 일반 산문 | 313 | 346 | 369 |

단위는 초당 토큰입니다. MTP와 DFlash 2는 다음 토큰들을 미리 제안하는 서로 다른 방식입니다. (출처: [프로젝트의 Qwen4 측정 조건과 원본 표](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/docs/models/qwen4-35b-a3b.md#L250-L264))

초안 생성을 껐을 때와 DFlash 2를 비교하면 구조화 출력은 약 3.45배, 산문은 약 1.18배입니다. JSON을 뽑는 서비스와 긴 글을 쓰는 서비스에서 기대할 만한 이득이 꽤 다릅니다. 또 이 표에서 바꾼 조건은 초안 생성 방식입니다. 앞서 살펴본 CPU·GPU 배분 로직만으로 얼마가 빨라졌는지는 여기서 분리해 낼 수 없습니다.

재현할 때 한 가지 더 신경 쓸 게 있습니다. 매번 가장 점수가 높은 토큰을 고르는 그리디 디코딩에서도 CPU와 GPU의 반올림 차이로 순위가 바뀔 수 있습니다. 문서는 품질을 비교할 때 전문가 배치 프로필과 `--expert-cache` 크기를 같게 두고, 카드 한 장에서는 `--adapt-swaps 0`으로 배치 교체를 끄라고 권합니다. (출처: [장치별 연산 차이와 비교 조건](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/docs/models/qwen4-35b-a3b.md#L239-L248))

## 로컬에서 첫 요청을 보내려면

아래는 Linux x86-64에서 미리 빌드된 배포본을 쓰는 README 절차입니다. AVX2를 지원하는 CPU와 Blackwell 주 GPU, CUDA 13 cuBLAS가 필요합니다. 프로젝트는 이 환경에서 R580 이상 드라이버를 권장합니다. 배포 압축을 푼 뒤 `pyproject.toml`과 `uv.lock`이 있는 폴더에서 시작합니다. `main`과 배포판의 지원 모델이 다를 수 있어 배포 태그의 README도 확인해야 합니다. (출처: [요구 사항과 설치 경로](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/README.md#L21-L52))

먼저 Python 의존성을 맞추고 환경을 점검한 다음 모델 팩을 받습니다. (출처: [설치 확인과 Qwen4 다운로드](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/README.md#L82-L98))

```sh
uv sync
bin/basalt doctor
uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
```

같은 폴더에 `basalt_config.json`을 저장합니다. 요청에 쓰는 이름은 `alias`에 지정한 `qwen4`입니다. 여기서는 최대 문맥을 8,192토큰으로 잡으니 앞의 벤치마크 조건과도 차이가 있습니다. (출처: [네이티브 설치용 설정](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/README.md#L100-L109))

```json
{
  "version": 2,
  "models": [{
    "model": "models/Qwen4-35B-A3B-NVFP4.basalt",
    "alias": "qwen4",
    "gpu": 0,
    "kv": "int8",
    "max-context": 8192
  }],
  "server": { "port": 8080 }
}
```

설정을 검사한 뒤 서버를 실행합니다. (출처: [서버 시작 명령](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/README.md#L111-L118))

```sh
bin/basalt config check basalt_config.json
bin/basalt serve --config basalt_config.json
```

서버가 응답하더라도 가중치를 읽고 있을 수 있습니다. 브라우저에서 `http://127.0.0.1:8080/health`를 열어 `"loaded": true`를 확인하고 다른 터미널에서 첫 요청을 보냅니다. 처음에 봤던 바로 그 한 단어짜리 질문입니다. (출처: [준비 상태와 첫 API 호출](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/README.md#L137-L145))

```sh
curl -sS http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"qwen4","messages":[{"role":"user","content":"Reply with the word ready."}],"max_tokens":32,"reasoning_effort":"none"}'
```

## 이 글에서 다루지 못한 부분

분석 기준은 [Basalt 커밋 8f4fdce](https://github.com/jesdga95/basalt/tree/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55)입니다. 소스와 문서를 정적으로 검토했고 설치, 모델 실행, 속도 측정은 직접 재현하지 않았습니다. 여러 GPU에 층을 나누는 구성과 통합 메모리를 쓰는 Spark 계열, 이미지·영상 처리 경로는 분석 범위에서 뺐습니다. Basalt 코드에는 MIT 라이선스가 적용됩니다. 별도로 내려받는 모델 가중치의 사용 조건은 해당 배포처에서 확인해야 합니다. (출처: [Basalt 라이선스](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/LICENSE#L1-L21), [모델 팩 정보](https://github.com/jesdga95/basalt/blob/8f4fdce6e1a8558bd4534d4f831cb08e5b002e55/docs/models/qwen4-35b-a3b.md#L7-L14))

## 결국, GPU에 못 올린 가중치는 누가 계산할까?

처음 질문으로 돌아가면 답은 이번에 그 가중치를 쓸 토큰이 몇 개인지에 달려 있습니다. 같은 전문가를 여러 번 쓴다면 한 번 옮겨서 GPU에 맡길 만합니다. 전송이 비싸거나 임시 공간이 빠듯하면 CPU가 계산을 맡습니다. 모델이 전문가를 고르고 나면 Basalt가 그 선택을 실제 하드웨어에 맞게 다시 나눕니다. 짧은 답변 한 줄 뒤에서도 이 결정은 층마다 반복됩니다.
