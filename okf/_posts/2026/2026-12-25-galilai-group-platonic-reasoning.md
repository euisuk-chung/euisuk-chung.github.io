---
type: "Repo Review"
title: "[Repo Review] Platonic Reasoning — 물리 시뮬레이션을 읽은 AI가 언어 모델에 건네는 다섯 문장"
description: "Platonic Reasoning이 물리 시뮬레이션 네 시점의 격자 값을 설명 다섯 개로 옮기고 언어 모델에 질문하는 과정을 추적합니다."
date: "2026-12-25"
tags:
  - "Repo Review"
  - "RAG"
  - "머신러닝"
  - "딥러닝"
  - "PyTorch"
resource: "https://github.com/galilai-group/platonic-reasoning/tree/214d2d8e9025b4cea17d89783381f972a8bfdb9d"
generated:
  by: "process:blog-review"
  at: "2026-12-25T06:04:14+09:00"
sources:
  - id: "github:galilai-group/platonic-reasoning"
    resource: "https://github.com/galilai-group/platonic-reasoning/tree/214d2d8e9025b4cea17d89783381f972a8bfdb9d"
    title: "Platonic Reasoning: Open-World Multimodal Reasoning Without Training on Paired Data"
    author: "Randall Balestriero, Yann LeCun"
    last_modified: "2026-11-30T03:18:26Z"
status: "stable"
year: "2026"
analyzed_at: "2026-12-25T06:04:14+09:00"
source_id: "galilai-group/platonic-reasoning"
source_revision: "214d2d8e9025b4cea17d89783381f972a8bfdb9d"
source_title: "Platonic Reasoning"
source_type: "repo"
source_url: "https://github.com/galilai-group/platonic-reasoning/tree/214d2d8e9025b4cea17d89783381f972a8bfdb9d"
visual_sources:
  - path: "/img/reviews/2026/galilai-group-platonic-reasoning/physics.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L125-L184"
    caption: "시뮬레이션에서 찾은 설명 다섯 개가 질문과 함께 대화 API로 넘어가는 과정입니다. 리뷰어 작성, 분석 커밋 기준."
---

## 들어가며

두 물질 A와 B가 서로 반응하면서 퍼집니다. 어느 조건에서는 동그란 점이 생기고, 다른 조건에서는 미로처럼 구불구불한 무늬가 나타납니다. 이 현상을 다루는 그레이스콧(Gray-Scott) 시뮬레이션에서 네 시점의 농도 값만 꺼내 보겠습니다. “지금 어떤 무늬가 생기고 있나요?”라는 질문에 언어 모델은 어떻게 답할 수 있을까요? (출처: [물리 데이터의 입력과 무늬 예시](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/data/domains/physics/README.md#L34-L51), [여섯 가지 패턴](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/data/domains/physics/README.md#L69-L71))

[Platonic Reasoning](https://github.com/galilai-group/platonic-reasoning/tree/214d2d8e9025b4cea17d89783381f972a8bfdb9d)의 물리 시뮬레이션 예제를 읽다가 흥미로운 점을 발견했습니다. **언어 모델에 보낼 다섯 문장을 고르는 함수에는 질문을 넣는 자리가 없습니다.** 무늬를 묻든 물질을 공급하는 속도를 묻든, 같은 입력에 같은 설정을 쓰면 같은 다섯 문장을 읽게 됩니다. 이 설계가 어디까지 통할지, 원본 배열이 대화 요청으로 바뀌는 과정을 따라가 보겠습니다. (출처: [hypotheses와 ask](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L130-L174))

## 무엇을 학습하고 어디에 짝이 필요할까요?

Platonic Reasoning은 물리량이나 사진을 읽는 모델과 글을 읽는 모델이 각각 만든 숫자 배열을 연결해, 관측한 대상에 대해 글로 답하도록 하는 프로젝트입니다. 여기서 숫자 배열은 입력의 특징을 요약한 **벡터**입니다. 물리 모델은 시뮬레이션의 특징을 알아보고 텍스트 모델은 비슷한 뜻을 가진 문장을 가까운 곳에 놓습니다. 문제는 두 모델이 같은 대상에 대해 어떤 숫자를 내놓을지 서로 모른다는 점입니다. (출처: [README의 구성 요소](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/README.md#L14-L33))

저장소 부제에 나오는 ‘짝지은 데이터로 훈련하지 않는다’는 표현은 어느 단계의 훈련을 말하는지 따져 봐야 합니다. 물리 모델 **Walrus**는 이미 학습된 가중치를 고정해 사용합니다. 글을 읽는 **Platonic JEPA**는 물리 현상을 적은 문장과 각 문장을 네 가지 방식으로 다시 쓴 글로 학습합니다. 이때는 시뮬레이션 배열을 함께 주지 않습니다. (출처: [물리 모델 카드](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/release/cards/platonic-reasoner-physics.md#L18-L32))

두 모델을 연결할 때는 짝이 필요합니다. 연구진은 The Well의 학습 궤적을 둘로 나눴습니다. 한쪽에서는 물리 매개변수로 설명 문장을 만들고, 다른 쪽에서는 시뮬레이션 구간과 그 구간의 설명을 짝지었습니다. 배포판에서는 **100쌍**을 사용해 물리 벡터를 텍스트 벡터로 옮기는 변환을 맞췄습니다. 이 구분을 해 두면 뒤에 등장하는 검색 대상 1,266개가 왜 100개보다 많은지도 이해할 수 있습니다. (출처: [학습 데이터 분할](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/data/domains/physics/README.md#L1-L18), [변환에 쓴 표본과 검색 자료](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/release/cards/platonic-reasoner-physics.md#L23-L32))

## 아키텍처와 디렉터리 구조

`platonic_reasoning.from_pretrained()`는 로컬 폴더나 Hugging Face 저장소의 `config.json`에서 모델 종류를 읽습니다. 종류를 적어 두지 않은 경우에도 설정에 `maps`, `corpus`, `prompt`가 모두 있으면 물리 예제에서 쓰는 `PlatonicReasoner`를 선택합니다. 사진 설명을 만드는 `PlatonicCaptioner`와는 여기서 경로가 갈립니다. (출처: [모델 선택 코드](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/__init__.py#L24-L58))

![네 시점의 격자 값이 Walrus와 리지 회귀를 거쳐 설명 다섯 개로 바뀌고 질문과 함께 대화 API에 전달되는 흐름]({{ '/img/reviews/2026/galilai-group-platonic-reasoning/physics.svg' | relative_url }})

시뮬레이션 한 구간이 질문에 답할 근거로 바뀌는 과정입니다. 리뷰어 작성, 분석 커밋 기준. (출처: [특징 추출](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic/modalities/physics.py#L284-L334), [검색과 답변](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L125-L184), [배포 설정](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/release/cards/platonic-reasoner-physics.md#L18-L32))
{: .caption}

| 위치 | 여기서 살펴볼 역할 |
|---|---|
| [platonic/modalities/physics.py](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic/modalities/physics.py#L260-L334) | 파일을 Walrus 입력으로 바꾸고 마지막 단계의 특징을 꺼냅니다. |
| [platonic/maps.py](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic/maps.py#L17-L42) | 연구 코드에서 변환을 맞출 때 어떤 값들을 준비하는지 보여 줍니다. |
| [platonic_reasoning/reasoner.py](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L87-L155) | 배포 파일을 읽고 입력과 가까운 설명을 골라 메시지를 만듭니다. |
| [tests/test_api.py](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/tests/test_api.py#L13-L41) | 작은 가상 데이터로 검색 순서와 메시지 형식을 확인할 수 있게 구성했습니다. |

## 작동 원리

### 1. 파일 이름에 없는 정보가 옆 파일에 있습니다

그레이스콧의 입력 크기는 `[4, 128, 128, 2]`입니다. 가로세로 128칸인 격자의 각 칸에 두 물질의 농도가 들어 있고, 시간 순서대로 네 장이 쌓여 있습니다. `window.npy`에 이 숫자들이 들어간다면 같은 이름의 `window.json`에는 각 채널의 물리량 이름과 경계 조건이 들어갑니다. 이 예제에서 격자의 한쪽 끝은 반대편 끝과 이어집니다. (출처: [데이터 형식과 Gray-Scott 행](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/data/domains/physics/README.md#L34-L51))

패키지에서 `r.embed(["window.npy"])`를 호출하면 `anchors.embed()`가 파일 경로를 받아 도메인별 처리 함수로 보냅니다. 물리 모델 경로의 `_inflate()`는 2차원 격자에 깊이 1인 축을 추가하고 벡터나 텐서에 필요한 z방향 성분을 0으로 채웁니다. 입력 채널 수가 물리량 목록과 일치하는지도 검사합니다. (출처: [embed 진입점](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L176-L184), [입력 분기](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/anchors.py#L20-L29), [물리 모델 선택](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic/domain.py#L128-L134), [차원 변환](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic/modalities/physics.py#L260-L276))

이후 Walrus 내부의 특정 블록이 계산을 끝낼 때 결과를 가로채는 함수인 **훅**을 등록합니다. 기본 설정에서는 마지막 블록의 마지막 시점만 꺼내 공간 축을 평균 냅니다. 네 시점을 모델에 넣고도 한 구간당 1,408개의 숫자만 남는 이유입니다. 훅은 특징을 모은 직후 전용 예외 `_Stop`을 던지고 호출부가 이를 받아 계산을 끝냅니다. 다음 시점의 격자를 예측하는 디코더까지 돌릴 필요가 없기 때문입니다. (출처: [훅 등록과 종료 처리](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic/modalities/physics.py#L284-L334), [특징을 추출하는 위치](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/data/domains/physics/README.md#L156-L161))

### 2. 1,408개의 숫자를 어떻게 384개로 옮길까요?

배포된 변환 파일에는 짝지은 물리 특징을 표준화한 행렬 `Zk`와 각 설명이 텍스트 공간에서 가리키는 방향 `E`가 있습니다. 새 입력도 저장된 평균과 표준편차로 표준화합니다. 이 결과가 `Zq`입니다. 여기서 쓰는 **리지 회귀**는 서로 비슷한 사례가 많아도 일부 사례에 지나치게 큰 가중치가 실리지 않도록 조절하는 회귀 방법입니다. (출처: [학습 쪽의 값 준비](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic/maps.py#L25-L42), [배포판의 RidgeMap](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L42-L63))

```python
D = Zk.shape[1]
K, kq = Zk @ Zk.T / D, Zq @ Zk.T / D
lam = gamma * np.trace(K) / len(K)
return kq @ np.linalg.solve(K + lam * np.eye(len(K), dtype=K.dtype), E)
```

(출처: [ridge 함수의 계산 부분](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L42-L49), [MIT 라이선스](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/LICENSE#L1-L21))

배포판처럼 100쌍을 쓰면 `K`는 기존 물리 입력끼리의 내적을 특징 수로 나눈 100행 100열 행렬입니다. 새 구간 하나가 들어오면 `kq`에는 이 구간을 기존 입력과 비교한 값 100개가 들어갑니다. `lam`은 `K`의 대각 성분 평균에 설정값 `gamma`를 곱한 값으로, 대각선에 더해 가중치가 커지는 것을 억제합니다. (출처: [리지 계산](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L42-L49))

`solve`가 푸는 연립방정식의 오른쪽에는 설명 100개의 방향이 한 행씩 들어갑니다. 따라서 풀이 결과의 크기는 100행 384열이고, 왼쪽에서 `kq`를 곱하면 새 구간을 나타내는 384차원 벡터 하나가 나옵니다. 이 과정에서 캐시하는 값은 무엇일까요? `maps`에는 읽어 둔 객체가 남지만 `ridge()` 안의 `solve`는 변환을 호출할 때마다 다시 실행됩니다. (출처: [행렬과 변환 함수](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L42-L63), [객체 캐시와 입출력 차원](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L106-L128))

### 3. 검색 결과에 있는 점수가 질문을 보낼 때 사라집니다

`hypotheses()`는 변환된 벡터에서 설명 모음의 평균을 빼고 길이를 1로 맞춘 뒤, 저장된 각 설명의 방향과 내적합니다. 두 방향이 얼마나 일치하는지를 나타내는 **코사인 유사도**입니다. 배포판은 서로 다른 설명 1,266개의 방향을 미리 저장해 둡니다. 그래서 기존 설명을 검색할 때는 문장마다 텍스트 모델을 다시 돌릴 필요가 없습니다. (출처: [설명 파일과 벡터](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/release/cards/platonic-reasoner-physics.md#L80-L88), [검색 구현](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L115-L139))

```python
sim = _normalize(self.map(features, pairs) - c["mean"]) @ c["dirs"].T
idx = np.argsort(-sim, axis=1, kind="stable")[:, : min(n, len(c["texts"]))]  # ties: the earlier text first
```

(출처: [hypotheses의 정렬 부분](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L134-L139), [MIT 라이선스](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/LICENSE#L1-L21))

유사도가 높은 순으로 정렬하고 동점이면 원래 순서를 유지합니다. 테스트에서는 아예 3번 문장과 7번 문장에 같은 방향을 넣고, 검색 결과에서 3번이 먼저 오는지 확인합니다. 여기까지는 호출자가 문장과 점수를 모두 받습니다. (출처: [동점 데이터 준비](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/tests/test_api.py#L25-L31), [동점 처리 테스트](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/tests/test_api.py#L66-L76))

그런데 `context()`는 결과에서 문장만 꺼내 순번을 붙입니다. 이 차이는 저장소의 메시지 테스트에서 잘 보입니다. 입력과 테스트가 기대하는 사용자 메시지를 펼쳐 보면 다음과 같습니다. (출처: [메시지 조립](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L141-L155), [테스트 입력과 기대 문자열](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/tests/test_api.py#L98-L112))

```python
h = [("first text", 0.9), ("second text", 0.8)]
```

```text
Candidates, most likely first:
1. first text
2. second text
Question about this toy signal: What is it?
Answer briefly.
```

두 문장의 유사도가 얼마나 벌어졌는지 언어 모델이 알 수 있을까요? 순서가 그대로라면 점수 차이가 바뀌어도 이 메시지는 같습니다. **입력에 잘 맞는 설명이 하나도 없을 때도 검색은 다섯 개를 채웁니다.** 배포판의 기본 검색에는 일정 점수 아래의 후보를 버리는 조건이 없기 때문입니다. 물리 모델 카드도 일곱 종류 밖의 현상에 대해 그럴듯한 오답을 낼 수 있다고 경고합니다. (출처: [검색과 문맥 구성](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L130-L144), [모델 카드의 한계](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/release/cards/platonic-reasoner-physics.md#L91-L98))

### 4. 같은 구간에 질문을 하나 더 한다면

앞에서 본 그레이스콧 예시로 돌아가겠습니다. 데이터 문서의 예문에는 미로 무늬, 공급률 0.029, 제거율 0.057이 한꺼번에 적혀 있습니다. 이런 설명이 검색되면 모델은 무늬를 묻는 질문에도, 공급률을 묻는 질문에도 그 문장에서 답을 찾을 수 있습니다. 반대로 다른 무늬를 설명하는 문장만 검색됐다면 언어 모델이 원본 농도 배열을 다시 들여다볼 길은 없습니다. 여기서는 문서의 예문으로 검색 결과에 따라 답변이 달라질 수 있는 이유를 설명했습니다. (출처: [설명 생성 코드](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic/modalities/physics.py#L75-L85), [예시 매개변수](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/data/domains/physics/README.md#L69-L71))

`ask()`에 앞서 구한 `hypotheses=h`를 넘기면 두 번째 질문에서 변환과 검색을 모두 건너뜁니다. 기본 클라이언트는 설정된 모델 이름과 메시지, 생성 옵션을 `/chat/completions`로 보내고 첫 답변의 텍스트를 반환합니다. 어느 문장에서 틀렸는지 살펴보려면 `r.prompt()`로 모델이 읽을 내용을 확인하고, `h`에는 유사도가 얼마로 남았는지 따로 볼 수 있습니다. (출처: [검색 생략 조건](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L157-L174), [대화 요청과 응답](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L66-L84))

## 설치와 사용

패키지는 Python 3.11 이상을 요구합니다. 특징 벡터를 갖고 있다면 기본 설치로 검색과 프롬프트 구성이 가능합니다. 원본 배열을 읽으려면 `physics` 옵션과 Walrus, The Well 코드가 추가로 필요합니다. 아래는 사용 문서에 나온 원본 배열용 설치 명령입니다. 이 리뷰에서는 코드를 정적으로 읽었고 설치나 추론, 테스트를 실행하지 않았습니다. (출처: [패키지 명세](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/pyproject.toml#L12-L21), [설치 문서](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/docs/USAGE.md#L6-L23))

```bash
pip install "platonic-reasoning[physics] @ git+https://github.com/galilai-group/platonic-reasoning"
pip install --no-deps "walrus @ git+https://github.com/PolymathicAI/walrus@73f2cf6" "the_well @ git+https://github.com/PolymathicAI/the_well@aac88c0"
```

첫 명령은 저장소의 기본 브랜치를 따릅니다. 분석한 시점의 [커밋 214d2d8](https://github.com/galilai-group/platonic-reasoning/tree/214d2d8e9025b4cea17d89783381f972a8bfdb9d)과 설치 시점의 코드가 다를 수 있습니다. 문서에서 두 패키지의 의존성 설치를 생략하는 이유는 Walrus가 지정한 PyTorch 버전과 이 프로젝트의 요구 버전이 다르기 때문입니다. (출처: [의존성 버전](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/pyproject.toml#L27-L43))

```python
from platonic_reasoning import PlatonicReasoner, OpenAIChat

r = PlatonicReasoner.from_pretrained("galilai-group/platonic-reasoner-physics")
a = r.embed(["window.npy"])
h = r.hypotheses(a[0])
r.prompt("Which physical system is this?", h)
```

사용 문서에서 프롬프트를 반환하는 지점까지 발췌하고 주석은 생략했습니다. `window.json`도 같은 디렉터리에 준비해야 합니다. 이어서 `ask()`를 호출한다면 전송 목적지를 먼저 확인해야 합니다. 기본 클라이언트는 `OPENAI_BASE_URL` 설정이 없으면 Hugging Face 라우터를 쓰고, 인증 키는 `OPENAI_API_KEY`를 `HF_TOKEN`보다 먼저 선택합니다. (출처: [사용 예시](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/docs/USAGE.md#L41-L64), [클라이언트 기본값](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/platonic_reasoning/reasoner.py#L66-L84))

## README의 66.2점과 배포판의 78.5점

README 첫머리에는 10쌍으로 실험했을 때의 평균 점수가 나옵니다. 사용 예시로 불러오는 물리 모델은 100쌍으로 맞춘 변환을 사용합니다. 게다가 배포한 변환 하나의 점수와 표본을 세 번 뽑아 얻은 평균도 다릅니다. (출처: [README의 실험](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/README.md#L21-L23), [배포 구성](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/README.md#L61-L68), [물리 모델 카드의 평가표](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/release/cards/platonic-reasoner-physics.md#L64-L78))

| 설명을 읽는 모델과 입력 | 대응 쌍 수 | 집계 방법 | 점수 |
|---|---:|---|---:|
| gpt-oss-120b, 질문만 제공 | 0 | 모델 카드의 기준값 | 37.1 |
| 검색한 설명으로 답변 | 10 | 세 번 추출한 평균 | 66.2 |
| 검색한 설명으로 답변 | 100 | 배포한 변환 하나 | 78.5 |
| 검색한 설명으로 답변 | 100 | 세 번 추출한 평균 | 78.8 |

모델 카드에서는 테스트 구간 595개에 대해 질문 2,975개를 만들었습니다. 질문에는 물리계의 이름이나 매개변수처럼 정답을 짐작할 단서를 넣지 않도록 지시했습니다. gpt-oss-120b와 Qwen3.8-27B가 기준 답안과 비교해 0~10점으로 채점했고, 두 채점자의 평균에 10을 곱했습니다. **78.5점은 문항의 78.5%를 맞혔다는 뜻이 아닙니다.** 배포한 변환의 95% 부트스트랩 구간은 77.4~79.7점입니다. 이때 같은 구간에 속한 질문들을 한 묶음으로 다시 뽑습니다. (출처: [질문 작성 지침](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/scripts/openqa.py#L44-L52), [평가 집계 코드](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/scripts/openqa.py#L354-L368), [채점 조건](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/release/cards/platonic-reasoner-physics.md#L64-L78))

## 한계와 주의점

질문에 단서가 없어도 **입력 자체에는 단서가 있습니다.** 파일명에서는 물리계의 이름을 지웠지만, 물리량 이름 `A`와 `B`만으로도 그레이스콧을 유추할 수 있습니다. 또한 연구진은 전단 흐름 데이터의 경우 Walrus 사전학습에 쓰인 이전 버전의 궤적과 새 버전의 테스트 궤적이 겹치는지 확인하지 못했다고 적었습니다. 이런 조건을 고려하면 이 점수만으로 처음 보는 물리계의 운동 법칙까지 알아냈다고 해석하기 어렵습니다. (출처: [물리량 이름에 담긴 정보](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/data/domains/physics/README.md#L34-L45), [사전학습 데이터의 범위](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/data/domains/physics/README.md#L162-L168))

저장소 코드는 MIT 라이선스입니다. The Well에서 파생된 설명을 재사용할 때는 원 데이터의 CC BY 4.0 출처 표시 조건도 확인해야 합니다. Walrus 가중치와 답변 모델의 이용 조건은 모델 카드에서 별도로 다룹니다. (출처: [코드 라이선스](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/LICENSE#L1-L21), [구성 요소별 조건](https://github.com/galilai-group/platonic-reasoning/blob/214d2d8e9025b4cea17d89783381f972a8bfdb9d/release/cards/platonic-reasoner-physics.md#L100-L110))

### 이 글에서 다루지 못한 부분

사진 캡션과 시각 질의응답, 사진 검색, 학습용 문장 변형을 고르는 탐색 알고리즘은 이번 분석 범위에서 제외했습니다. 모델 가중치와 평가 원자료를 내려받아 점수를 재현하지도 않았습니다.

## 정리

Platonic Reasoning을 읽을 때 기억에 남는 건 `hypotheses()`와 `ask()` 사이의 경계입니다. 앞에서는 시뮬레이션에 어울리는 설명을 찾고, 뒤에서는 그 설명을 읽고 질문에 답합니다. 미로 무늬까지 맞혔는데 공급률을 틀렸다면, 먼저 상위 다섯 문장에 올바른 수치가 들어 있었는지 확인할 수 있습니다. 두 함수가 따로 열려 있어 검색이 놓친 정보와 언어 모델이 잘못 읽은 정보를 구분해 볼 수 있습니다.
