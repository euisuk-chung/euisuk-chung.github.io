---
type: "Repo Review"
title: "[Repo Review] AnyJev로 보는 객관식 분류 — 네 팀이 한 표씩 받았는데 왜 기술지원팀이 이길까요?"
description: "AnyJev가 보기의 위치별 로그 확률을 선택지별로 합치는 과정을 따라가며 배치 보정과 조기 종료가 분류 결과에 미치는 영향을 살펴봅니다."
date: "2026-12-18"
tags:
  - "Repo Review"
  - "NLP"
  - "딥러닝"
  - "머신러닝"
resource: "https://github.com/nokia-applied-research/AnyJev/tree/35311c58955716cb8955ce1368a665988bc63735"
generated:
  by: "process:blog-review"
  at: "2026-12-18T06:05:54+09:00"
sources:
  - id: "github:nokia-applied-research/anyjev"
    resource: "https://github.com/nokia-applied-research/AnyJev/tree/35311c58955716cb8955ce1368a665988bc63735"
    title: "AnyJev"
    last_modified: "2026-10-21T15:30:57-05:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T06:05:54+09:00"
source_authors:
  - "Jiamu Zhang"
  - "Tianze Yang"
  - "Yucheng Shi"
  - "Liang Wu"
source_id: "nokia-applied-research/anyjev"
source_revision: "35311c58955716cb8955ce1368a665988bc63735"
source_title: "AnyJev"
source_type: "repo"
source_url: "https://github.com/nokia-applied-research/AnyJev/tree/35311c58955716cb8955ce1368a665988bc63735"
visual_sources:
  - path: "/img/reviews/2026/anyjev-repo-review/choice.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/tests/test_decider_fake.py#L8-L26"
    caption: "앱 오류 문의를 분류하는 모의 테스트에서 technical이 네 자리를 거쳐 최종 답으로 선택되는 과정입니다. 리뷰어 작성, 분석 커밋 기준."
---

## 앱 오류 문의를 어느 팀에 보낼까요?

“앱이 자꾸 꺼져요.” 이 문의를 결제팀, 기술지원팀, 영업팀, 기타 중 한 곳으로 보내야 합니다. AnyJev 저장소에는 일부러 첫 번째 보기를 선호하도록 만든 모의 모델이 있습니다. 이 모델에 `app crashes`를 입력한 테스트에서 기대하는 답은 한 번만 읽으면 `billing`, 보기를 한 칸씩 옮겨 네 번 읽으면 `technical`입니다. 어떻게 같은 모델에서 답이 달라질까요? (출처: [모의 모델을 사용한 분류 테스트](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/tests/test_decider_fake.py#L8-L26))

AnyJev는 언어 모델이 다음에 출력할 토큰의 확률로 객관식 질문에 답하는 파이썬 라이브러리입니다. 이 글에서는 별도 학습 없이 기존 모델을 쓰는 `Decider`를 따라갑니다. 핵심은 **프롬프트에서의 위치와 실제 선택지를 분리해서 확률을 모으는 것**입니다. `raw`는 보기를 원래 순서로 한 번 읽는 방식이고, 기본값인 `L0`는 정답 데이터 없이 위치와 표지에 대한 편향을 줄이는 방식입니다. (출처: [두 등급의 정의](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/docs/levels.md#L6-L20))

분석 대상은 [AnyJev의 고정 커밋](https://github.com/nokia-applied-research/AnyJev/tree/35311c58955716cb8955ce1368a665988bc63735)이며 코드, 테스트의 기대값과 저장된 평가 기록을 읽었습니다. 설치나 모델 실행, 테스트 재현은 하지 않았습니다. (출처: [공개 인터페이스](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/__init__.py#L1-L18) · [패키지 정보](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/pyproject.toml#L5-L18))

## 한 번씩 1위를 했는데도 기술지원팀이 이기는 이유

테스트의 `FakeBackend`는 확률로 변환하기 전 점수인 로짓에 두 값을 더합니다. 문의 내용과 맞는 `technical`에는 3점, 맨 앞자리 A에는 4점을 줍니다. 처음에는 A에 있는 `billing`이 4점으로 B의 `technical`을 앞섭니다. 다음 배치에서 `technical`이 A로 오면 두 점수를 모두 받아 7점이 됩니다. (출처: [테스트 점수 설정](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/tests/test_decider_fake.py#L8-L23) · [모의 백엔드의 로짓 계산](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/backends/fake.py#L244-L266))

![네 번의 배치에서 technical이 B, A, D, C 순으로 이동하고 모의 백엔드가 돌려준 로그 확률을 기술지원팀 기준으로 모으는 흐름]({{ '/img/reviews/2026/anyjev-repo-review/choice.svg' | relative_url }})

앱 오류 분류 테스트의 네 가지 배치입니다. 초록색은 같은 선택지인 `technical`을 표시합니다. 리뷰어 작성, 분석 커밋 기준. (출처: [테스트 조건](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/tests/test_decider_fake.py#L8-L26) · [순환 이동과 집계](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/permute.py#L24-L66))
{: .caption}

네 배치에서 모두 A가 이기기 때문에 1위만 세면 네 팀이 한 표씩 받습니다. 그런데 `technical`은 A가 아닐 때도 늘 3점을 얻습니다. 다른 팀은 A를 벗어나면 0점입니다. 네 번의 점수를 팀별로 평균하면 `technical`은 4점, 나머지는 각각 1점입니다.

실제 집계 함수 `marginalize`는 각 배치에서 **같은 팀이 있었던 칸의 로그 확률**을 꺼내 평균합니다. 로그 확률은 로짓에서 그 배치의 모든 팀에 공통인 정규화 값을 뺀 값입니다. 따라서 이 예에서는 로그 확률을 평균해도 팀 간 3점 차이가 보존됩니다. 마지막에 지수 함수를 적용하고 합이 1이 되도록 나눕니다. 이렇게 확률의 기하평균을 구해 다시 정규화하는 방식이 기본값인 `logmean`입니다. (출처: [위치 편향이 더해지는 경우의 설명](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/permute.py#L1-L14) · [선택지 복원과 정규화](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/permute.py#L48-L66))

이 계산은 위치에 따른 가산점이 일정하다는 모의 모델의 가정에 기대고 있습니다. 실제 모델에서는 옆에 어떤 보기가 오는지도 영향을 줄 수 있습니다. 순환 이동은 모든 보기를 각 자리에 한 번씩 놓아도 이웃 관계를 대부분 유지합니다. 호출자가 적은 순서까지 통일하려면 `canonical_order=True`로 먼저 선택지 문자열을 정렬한 뒤 순환 이동할 수 있습니다. 기본값은 `False`입니다. (출처: [생성자 기본값](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L40-L48) · [배치 생성 규칙](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L436-L453))

## 입력부터 반환값까지 따라가기

### 질문 종류에 따라 읽을 토큰이 달라집니다

`Decider.decide(state, questions)`는 한 입력에 여러 질문을 적용하고 질문 이름이나 순번으로 조회할 수 있는 `DecisionSet`을 돌려줍니다. `decide_batch(states, question)`는 여러 입력에 같은 질문을 적용해 입력 순서대로 `Decision` 목록을 돌려줍니다. 두 함수 모두 `_run`으로 들어갑니다. `state.py`는 문자열을 그대로 쓰고, 대화 목록에서는 역할과 내용을 한 줄씩 연결하며, 일반 딕셔너리는 JSON 문자열로 바꿉니다. (출처: [진입점](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L153-L173) · [상태 변환](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/state.py#L8-L20) · [결과 조회](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/result.py#L98-L109))

| 질문 생성자 | 기본 L0에서 읽는 대상 | `Decision.answer` |
|---|---|---|
| `Question.choice` | 서로 다른 보기 2~26개를 회전하며 A, B 등 위치 문자 읽기 | 최종 확률이 가장 높은 보기 |
| `Question.noul` | Yes와 No의 제시 순서를 바꾸고 토큰 ID도 함께 교환 | Yes 확률이 0.5 이상이면 참 |
| `Question.score` | 순서를 유지한 2~10단계의 숫자 표지 읽기 | 각 구간 중심값 또는 단계 인덱스의 확률 가중평균 |

점수형에서 숫자를 단일 토큰으로 읽을 수 없으면 문자로 다시 시도합니다. 각 표지는 그 자체와 앞에 공백을 붙인 형태를 차례로 검사합니다. 유효한 단일 토큰을 찾지 못하거나 두 표지의 ID가 겹치면 `LabelTokenError`가 발생합니다. `technical`처럼 긴 보기의 본문은 여러 토큰이어도 됩니다. 한 토큰이어야 하는 것은 답을 표시하는 B 같은 문자입니다. (출처: [질문 정의](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/question.py#L28-L62) · [토큰 선택](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/readout.py#L24-L85) · [답과 점수 계산](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/result.py#L19-L53))

### 모델이 보기에 준 확률과 보기끼리 비교한 확률

`readout.py`는 상태와 질문을 공통 앞부분에 두고 배치마다 달라지는 보기 목록을 뒤에 붙입니다. `Decider._score`의 기본 설정에서는 같은 앞부분과 표지 ID를 공유하는 프롬프트가 3개 이상이고 앞부분이 256토큰 이상이면, 지원하는 백엔드의 `score_shared`를 사용합니다. 나머지는 `next_token_logprobs`로 묶어 보냅니다. 따라서 보기를 네 번 배치한다고 해서 백엔드 호출도 꼭 네 번 발생하지는 않습니다. (출처: [프롬프트 구성](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/readout.py#L98-L127) · [분할과 대체 경로](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/readout.py#L148-L160) · [백엔드 호출](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L196-L229))

Hugging Face 백엔드의 일반 경로는 마지막 위치에서 전체 어휘에 대한 로그 확률을 구하고 요청한 토큰 ID의 값만 돌려줍니다. 여기서 두 가지 수치가 나옵니다. (출처: [백엔드 규약](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/backends/base.py#L11-L21) · [HFBackend 구현](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/backends/hf.py#L367-L389))

- `diagnostics["answer_mass"]`는 원래 모델이 답 표지 전체에 준 확률을 더하고 배치별 합을 평균한 값입니다.
- `confidence`는 선택지끼리 다시 정규화하고 해당 경로의 집계를 마친 최종 분포에서 가장 큰 값입니다.

모델이 주로 설명 문장으로 답하려고 해도, A부터 D까지의 문자 중 한 글자에만 상대적으로 많은 확률을 줄 수 있습니다. 이때 `confidence`가 높으면서 `answer_mass`는 낮을 수 있습니다. 두 값을 함께 보면 모델이 답 형식을 따르는 정도와 후보 사이의 선호를 구별할 수 있습니다. (출처: [표지별 정규화](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L527-L534) · [확률 합과 결과 조립](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L554-L579) · [confidence 정의](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/result.py#L36-L38))

## 같은 L0인데 왜 여덟 번째 문의부터 계산이 바뀔까요?

첫 사례에선 네 번의 순환 이동만으로 답이 바뀌었습니다. 실제로 테스트는 그때 `prior_method`가 `"none"`일 것으로 기대합니다. L0에는 순환 이동 외에 모델이 평소 특정 표지에 얼마나 많은 확률을 주는지 추정해 보정하는 단계가 있습니다. 그 기준 분포를 사전확률이라고 합니다. 기본 설정에서는 같은 질문에 대한 입력이 8건 모일 때부터 이 보정이 작동합니다. (출처: [테스트의 진단값](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/tests/test_decider_fake.py#L20-L26) · [보정 기본값](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L37-L48) · [표본 수 검사](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L181-L186))

아래는 조기 종료를 끈 기본 경로를 줄여 쓴 **의사코드**입니다. 행은 보기의 배열 순서, 열은 각 보기의 표시 위치입니다. `raw`에서는 입력 순서 한 행만 준비합니다. 아래 코드는 분포 계산만 남기고 결과 객체 생성은 생략했습니다. (출처: [배치와 보정 방식 선택](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L527-L552) · [보정 후 집계](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L554-L579) · [나눗셈과 재정규화](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/contextual.py#L36-L47))

```python
p = softmax_by_row(label_logprobs)
if level == "raw":
    return normalize(clip_min(p[0], 1e-12))

if prior_used is not None:
    divisor = clip_min(prior_used ** strength, 1e-8)
    p = normalize_by_row(clip_min(p / divisor, 1e-8))

by_option = restore_each_row(p, perms)
return softmax(mean(log(clip_min(by_option, 1e-12)), axis=0))
```

`prior="batch"`의 배치는 같은 질문에 답할 입력 묶음을 말합니다. 예를 들어 보기를 한 칸 옮겼을 때 A에 주어진 확률은 다른 문의에서도 똑같이 한 칸 옮겼을 때 A에 주어진 확률과 평균을 냅니다. 이렇게 이동량과 위치의 조합마다 평균을 따로 구합니다. 이 평균의 0.75제곱으로 현재 확률을 나누고 각 행의 합을 다시 1로 맞춥니다. 그다음에 원래 팀 순서로 열을 되돌려 로그 평균을 구합니다. 구현은 나눗셈과 로그 계산에 작은 양의 하한을 둡니다. (출처: [보정 강도](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L175-L179) · [사전확률 계산](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/contextual.py#L23-L47) · [로그 평균](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/permute.py#L48-L66))

여기서 **입력을 묶는 방식도 결과에 관여합니다.** 새 `Decider`에 같은 질문으로 한 건씩 보내면 처음 일곱 건은 평균을 쓰지 않습니다. 여덟 건을 한꺼번에 보내면 여덟 건의 합계를 먼저 누적하므로 첫 건에도 그 평균이 적용됩니다. 누적값은 인스턴스에 남고, 질문 키에는 보기 순서가 포함되지만 질문의 별명인 `name`은 들어가지 않습니다. 이름만 바꾸면 같은 통계를 쓴다는 뜻입니다. (출처: [질문 키 생성](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/question.py#L69-L80) · [누적과 적용 순서](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L543-L568))

예를 들어 앱 장애가 발생해 실제 문의가 기술지원팀에 몰리면 그 쏠림도 평균에 섞입니다. 문서는 한 선택지가 지배적인 환경에서 정확도가 떨어질 수 있다고 경고합니다. 이때 `prior="none"`으로 나눗셈을 끄거나, `"content_free"`로 `N/A`, 빈 문자열, `[MASK]`를 넣어 기준 분포를 따로 추정할 수 있습니다. 다만 빈 입력 자체가 특정 답을 유도하는 질문에서는 이 방법도 영향을 받습니다. (출처: [입력이 편중될 때의 한계](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/docs/limitations.md#L18-L19) · [대체 입력과 주의점](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/contextual.py#L3-L33))

`require="L0"`는 결과의 등급을 검사합니다. 실제 보정 적용 여부와 강도를 알려면 반환된 `Decision`에서 `diagnostics["prior_method"]`와 `diagnostics["prior_strength"]`도 확인해야 합니다. `to_dict()`가 만드는 요약에는 이 진단 항목이 빠집니다. (출처: [L0 등급과 진단값 기록](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L564-L579) · [직렬화와 등급 검사](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/result.py#L60-L95))

## 회전을 일찍 멈출 때 무엇을 기준으로 삼을까요?

`adaptive_shifts=True`는 순서에 의미가 없는 3지선다 이상의 L0 질문에 적용됩니다. 기본적으로 보기 순서를 두 가지씩 읽고 그동안 모은 분포에서 1위와 2위의 로그 확률 차이가 임계값 이상인 입력을 다음 계산에서 뺍니다. 네 보기라면 이동량 0과 2를 먼저 보고, 더 필요한 입력만 1과 3을 읽습니다. `shifts_used`에는 실제로 읽은 보기 배열의 수가 남습니다. (출처: [적용 조건](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L462-L475) · [회전 순서](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/permute.py#L30-L45) · [중단 판정과 진단값](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L343-L412))

`calibrate_adaptive`는 각 입력에서 끝까지 읽었을 때의 1위를 기준으로, 일찍 멈춘 답과 다른 횟수를 셉니다. 후보 임계값을 차례로 검사해 이 불일치율의 통계적 상한이 목표 이하가 되는 첫 값을 고릅니다. 기본 목표 1%는 **빠른 경로와 전체 회전 경로의 불일치율**에 관한 값입니다. 두 경로가 똑같이 잘못된 팀을 골라도 불일치는 0건입니다. (출처: [임계값 선택](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/stopping.py#L106-L135) · [보정 절차](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L261-L294))

문서와 구현이 갈리는 경우도 있습니다. 문서는 적합한 임계값이 없으면 모든 회전을 읽는다고 설명합니다. 하지만 이 커밋의 `_stop_rule`은 저장된 `threshold`가 `None`이면 그 값을 건너뜁니다. 수동 설정이 없고 기본 방식인 `logit`이면 8.5가 적용돼 조기 종료가 여전히 가능합니다. `stop_calibrated`는 질문 키가 등록됐는지만 검사합니다. 따라서 보정 결과의 `threshold`와 실제 결정의 `stop_threshold`, `shifts_used`를 구분해 봐야 합니다. (출처: [문서의 표본 부족 사례](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/docs/rotation_budget.md#L63-L66) · [실제 임계값 선택](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L249-L259) · [기본값](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/calibrate/stopping.py#L42-L57) · [진단 필드](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/decider.py#L407-L413))

한편 `Tacit`의 `adaptive=True`는 별도 기능입니다. 전용 모델의 첫 판단에서 상위 두 답의 점수 차이가 작은 항목부터 허용량만큼 추가 추론을 수행합니다. 결과 딕셔너리의 `route`가 `one_forward`인지 `cot`인지로 구별하며 추가 추론을 거친 경우 첫 판단도 `first_pass`에 남깁니다. (출처: [Tacit의 추가 추론 분기](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/anyjev/tacit.py#L366-L396))

## 설치와 사용 범위

분석한 패키지 버전은 0.3.0이며 Python 3.10 이상과 NumPy를 요구합니다. README의 Hugging Face 설치 명령은 `pip install "anyjev[hf]"`입니다. 이 선택 의존성에 PyTorch와 Transformers가 포함됩니다. README의 예제는 `HFBackend("Qwen/Qwen3-8B")`를 `Decider`에 넘기고, 중복 결제 문의에 `route`라는 질문을 적용한 뒤 `r.distribution`과 `r.level`을 조회합니다. 설치 명령 자체에는 버전 고정이 없습니다. (출처: [패키지와 의존성](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/pyproject.toml#L5-L36) · [설치 안내](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/README.md#L35-L40) · [Decider 사용 예](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/README.md#L115-L127))

### README의 평가표를 세 단계로 나눠 보기

저장소에는 Qwen3-8B가 BANKING77의 20개 범주 중 하나를 고른 평가 기록이 있습니다. Hugging Face 백엔드에서 보정용 200건과 테스트용 300건을 사용했고 조기 종료는 껐습니다. 아래 수치는 저자가 공개한 JSON을 반올림했습니다. 마지막 열은 오류율을 5% 이하로 유지하며 자동으로 처리할 수 있다고 추정한 비율입니다. (출처: [평가 설정과 단계별 결과](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/bench/results_v01/2026-09-22/Qwen__Qwen3-8B.json#L1-L67) · [README의 지표 설명](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/README.md#L158-L171))

| 집계 방식 | 정확도 | 보기 순서를 뒤집었을 때 답 변경률 | 자동 처리 가능 비율 |
|---|---:|---:|---:|
| 원래 순서 한 번 | 74.7% | 23.0% | 7.7% |
| 순환 이동만 적용 | 80.0% | 7.7% | 33.7% |
| 순환 이동과 배치 보정 | 80.3% | 7.3% | 46.3% |

순환 이동에 배치 보정을 추가했을 때 정확도는 테스트 300건 중 한 건만큼 올랐지만 자동 처리 가능 비율은 약 12.7%포인트 늘었습니다. 이 차이는 반올림 전 수치로 계산했습니다. 평가 파일에 기록된 AnyJev 버전은 **0.0.2**이고 실행 커밋은 비어 있습니다. 저자도 표본 300건에서 이 비율은 변동이 크다고 밝힙니다. 현재 커밋을 운영 환경에 적용했을 때의 자동 처리율은 이 표만으로 알 수 없습니다. (출처: [저장된 버전과 측정값](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/bench/results_v01/2026-09-22/Qwen__Qwen3-8B.json#L13-L67) · [평가 한계](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/docs/limitations.md#L21-L25))

### 이 글에서 다루지 못한 부분

vLLM, SGLang, llama.cpp 백엔드 간 수치 일치 여부와 Tacit 모델 학습 과정, HTTP 서버의 동시 요청 처리는 검토 범위에서 제외했습니다. 저장소 코드는 Apache-2.0으로 배포되며 평가 데이터의 이용 조건은 데이터셋마다 다릅니다. (출처: [저장소 라이선스](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/LICENSE#L2-L9) · [데이터셋별 출처와 이용 조건](https://github.com/nokia-applied-research/AnyJev/blob/35311c58955716cb8955ce1368a665988bc63735/THIRD_PARTY.md#L1-L14))

## 결론

앱 오류 테스트에서 답을 가른 단서는 기술지원팀이 첫 자리를 벗어나도 꾸준히 받은 3점이었습니다. AnyJev는 배치마다 위치가 달라진 보기를 원래 팀에 연결해 이 정보를 보존합니다. 실제 분류 결과를 해석할 때는 최종 답과 함께 모델이 보기에 준 확률의 합, 누적 통계로 보정했는지, 몇 번의 회전을 읽었는지를 보면 같은 L0 안에서도 계산이 어떻게 달라졌는지 알 수 있습니다.
