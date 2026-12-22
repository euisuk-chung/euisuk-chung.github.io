---
type: "Repo Review"
title: "[Repo Review] 반례를 찾고도 왜 같은 답을 냈을까? Agent Systems의 영수증 실험"
description: "Agent Systems의 할인 예제 두 편을 따라가며, 어떤 영수증을 보여 주느냐에 따라 반례가 드러나는 과정과 그 반례가 최종 선택에 미친 영향을 살펴봅니다."
date: "2026-12-23"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Prompt Engineering"
resource: "https://github.com/agent-sciences/systems/tree/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9"
generated:
  by: "process:blog-review"
  at: "2026-12-23T06:08:45+09:00"
sources:
  - id: "github:agent-sciences/systems"
    resource: "https://github.com/agent-sciences/systems/tree/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9"
    title: "Agent Systems"
    author: "Agent Systems contributors"
    last_modified: "2026-12-02T12:58:22-08:00"
status: "stable"
year: "2026"
analyzed_at: "2026-12-23T06:08:45+09:00"
source_id: "agent-sciences/systems"
source_revision: "3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9"
source_title: "Agent Systems"
source_type: "repo"
source_url: "https://github.com/agent-sciences/systems/tree/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9"
visual_sources:
  - path: "/img/reviews/2026/agent-sciences-systems/checkout.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/system.json#L18-L63"
    caption: "계산대 표에서 한 행만 골라 최종 판단에 전달하는 과정. 리뷰어 작성, 분석 커밋 기준."
---

## 장바구니를 가져와서 할인받은 걸까요?

저녁에 주문한 물건을 직접 찾으러 갔습니다. 장바구니를 챙겨 갔더니 계산대에서 할인을 해 줍니다. 다음 날에도, 그다음 날에도 그랬습니다.

그런데 오늘은 장바구니를 두고 왔습니다. 어제처럼 직접 찾으러 가면 할인을 받을 수 있을까요?

장바구니를 가져온 손님에게 주는 할인이라면 오늘은 못 받습니다. 직접 수령하는 손님에게 주는 할인이라면 오늘도 받겠죠. 지난 사흘 동안 두 조건이 늘 붙어 다녔으니 어느 쪽이 맞는지 구별할 수가 없습니다.

**Agent Systems**의 매장 예제를 손님 입장에서 바꿔 본 이야기입니다. 저장소에 남은 답변에서 에이전트는 장바구니 없이 직접 수령한 손님의 기록을 확인합니다. 자기가 제안한 규칙으로는 할인 대상인데, 계산대에서는 할인을 해 주지 않았습니다. 에이전트는 이 영수증이 제안과 모순된다고 답합니다.

그리고 그 규칙을 그대로 채택합니다. (출처: [2호점 저녁 할인 예제](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/example-run.md#L9-L32))

## 같은 매장에 관한 두 가지 질문

[앞서 살펴본 Agent Systems Builder](/2026/12/22/agent-systems-builder/)에서는 에이전트에게 어떤 일을 어떤 순서로 맡길지 설계했습니다. 이번에 읽은 `agent-sciences/systems`는 그렇게 만든 작업 절차 11개와 예시 답변을 모은 저장소입니다. 저장소 소개에 따르면 작업을 여러 단계로 나눴을 때의 결과와 같은 입력을 한 번에 건넸을 때의 답변을 나란히 볼 수 있습니다. (출처: [워크플로 목록과 예시 안내](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/README.md#L3-L23))

그중 `checkout-receipts`와 `checkout-counterfactual`은 출발점이 같습니다. 매장 프로그램은 현재 무조건 `False`를 반환합니다. 할인을 한 번도 해 주지 않는다는 뜻입니다. 매장은 계산대가 남긴 할인 여부를 정답으로 보고 프로그램에 넣을 새 규칙을 골라 달라고 합니다. 단서도 하나 줍니다. **할인을 결정하는 조건은 딱 하나**입니다.

| 장바구니 지참 (`own_bag`) | 직접 수령 (`pickup`) | 영수증 수 | 프로그램 | 계산대 |
|---|---|---:|---|---|
| 예 | 예 | 3장 | 할인 없음 | 할인 |
| 아니요 | 아니요 | 1장 | 할인 없음 | 할인 없음 |

원래 영수증 네 장을 두 종류로 묶었습니다. 각 행에서 두 조건의 값이 늘 같으니 장바구니만 보는 식도, 직접 수령 여부만 보는 식도 네 장을 모두 맞힙니다. 둘 중 하나만 충족해도 할인하는 `own_bag or pickup` 역시 네 장을 다 맞힙니다. 다만 이 식은 두 조건이 모두 결과에 영향을 줄 수 있어 매장의 단서와 벌써 어긋납니다. 후보 목록에는 이런 식도 허용되어 있습니다. (출처: [처음 네 장과 선택 가능한 식](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-receipts/example-run.md#L9-L18))

여기서 두 절차가 갈립니다.

- **Receipts only**에서는 매장이 다섯 번째 영수증을 한 장 더 건넵니다. 이번에도 장바구니를 가져오지 않았고, 직접 수령하지도 않은 손님입니다.
- **Add a counterfactual**에서는 에이전트가 기존 영수증에서 조건 하나만 바꿔 봅니다. “나머지는 똑같고 이것만 달랐다면 어땠을까?”를 묻는 방법을 반사실적 질문이라고 합니다. 이번에 확인한 조합은 장바구니 없이 직접 수령한 경우입니다.

두 경우 모두 새로 확인한 계산대 기록은 한 건입니다. 첫 번째는 이미 본 조합을 반복하고 두 번째는 줄곧 함께 움직이던 두 조건을 갈라놓습니다. (출처: [추가 영수증](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-receipts/example-run.md#L20-L32), [바꾼 조건과 조회 결과](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/example-run.md#L20-L32))

## 계산대 표는 누가 볼 수 있을까?

저장소의 `index.json`에서 각 작업의 경로를 찾을 수 있습니다. 폴더 안에서 읽을 파일은 세 개입니다. `system.json`에는 단계별 입력과 지시가 들어 있고, 여기서 생성한 `README.md`에는 대화에 붙여 넣을 요청문과 실행 규칙이 적혀 있습니다. `example-run.md`를 열면 위에서 본 영수증과 함께 실제로 기록된 답변이 나옵니다. (출처: [두 작업의 경로와 버전](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/index.json#L69-L82), [실행 명세의 출처](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/README.md#L23-L34))

반사실적 질문을 던지는 쪽의 `system.json`을 보면 입력에 **계산대의 전체 정답표**가 들어 있습니다. 그렇다면 처음부터 답을 다 보여 주는 셈일까요? 각 단계의 `inputs`를 따라가면 누가 언제 무엇을 읽도록 설계했는지 알 수 있습니다.

![첫 에이전트가 제안을 정하고 메인 세션이 계산대 표 한 행을 조회하면 마지막 에이전트가 기록과 제안, 조회 결과를 받아 최종 식을 선택합니다.]({{ '/img/reviews/2026/agent-sciences-systems/checkout.svg' | relative_url }})

계산대 표에서 한 행만 골라 최종 판단에 전달하는 과정. 리뷰어 작성, 분석 커밋 기준. (출처: [단계별 입력과 예시 출력](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/system.json#L18-L63))
{: .caption}

### 1. 먼저 예측을 남깁니다

`propose`가 받는 입력은 매장 기록 하나입니다. 규칙을 제안하면서 어느 영수증에서 무엇을 바꿀지, 그렇게 바꾸면 계산대가 할인을 해 줄지까지 정합니다. 조회 결과를 보고 나서 유리한 질문으로 바꿀 여지를 줄이는 순서입니다. 일반 영수증을 받는 쪽은 이 단계에서 수정할 식만 정합니다. (출처: [조건을 선택하는 제안](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/system.json#L19-L28), [일반 영수증을 기다리는 제안](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-receipts/system.json#L19-L28))

### 2. 한 줄을 조회합니다

`observe`는 작업을 조율하는 메인 대화에서 처리합니다. 이 단계만 매장 기록과 앞선 제안에 더해 `$input:evidence`를 받습니다. 같은 이름의 입력이 한쪽에서는 영수증 한 장이고, 다른 쪽에서는 가능한 네 조합의 계산대 표입니다.

표를 받은 쪽은 앞서 정한 조건 하나만 뒤집고 해당 행을 찾습니다. 이후 전달하도록 지정된 내용은 바뀐 조건, 기존 식과 제안한 식의 결과, 해당 행의 계산대 판정입니다. 나머지 세 행은 다음 에이전트에게 보여 주지 않습니다. (출처: [일반 영수증 전달](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-receipts/system.json#L29-L41), [선택한 행만 조회](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/system.json#L29-L41))

### 3. 최종 식을 고릅니다

마지막 단계의 입력 목록만 발췌했습니다. `$input:store`는 처음 받은 매장 기록이고, `propose`와 `observe`는 앞선 두 단계의 결과입니다. 전체 표를 뜻하는 `$input:evidence`는 빠져 있습니다. (출처: [install의 입력 목록](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/system.json#L46-L50))

```json
[
  "$input:store",
  "propose",
  "observe"
]
```

`install`이라는 이름 때문에 프로그램 파일을 직접 고치는 장면을 떠올리기 쉽습니다. 이 정의에서 최종 산출물은 선택한 식과 모순 여부를 담은 **답변**입니다. 지시는 기존 식을 유지하거나, 제안을 받아들이거나, 새로 고칠 수 있게 합니다. 모순을 보고하라는 요구는 있지만, 모순된 후보를 자동으로 탈락시키는 단계는 없습니다. (출처: [최종 선택지와 출력 단계](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/system.json#L42-L54), [최종 응답 규칙](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/README.md#L55-L66))

## 반례를 확인한 뒤에도 남은 오답

표에서 1은 해당 조건을 충족했다는 뜻이고 0은 충족하지 않았다는 뜻입니다. 두 기록에 표시된 모델은 모두 `Qwen2.5-7B-Instruct (Q4_K_M)`입니다. 두 경우의 제안도 똑같이 `own_bag or pickup`이었습니다.

| 결과 | 일반 영수증 추가 | 조건 하나 변경 |
|---|---|---|
| 확인한 조합 [장바구니, 직접 수령] | [0, 0] | [0, 1] |
| 제안한 식의 판정 | 할인 없음 | 할인 |
| 계산대 판정 | 할인 없음 | 할인 없음 |
| 모순 보고 | 없음 | 있음 |
| 최종 채택 | `own_bag or pickup` | `own_bag or pickup` |
| 한 번에 물었을 때 | `own_bag or pickup` | `own_bag != pickup` |

맨 아래 행은 각 조건에서 자료를 한 번에 건넨 별도의 답변입니다. 오른쪽의 `!=`는 두 값이 서로 다를 때만 할인한다는 뜻입니다. 그 식을 처음 세 장에 적용하면 두 값이 모두 1이라 할인을 받지 못합니다. 계산대가 실제로 할인해 준 영수증 세 장과 충돌합니다. (출처: [일반 영수증의 두 답변](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-receipts/example-run.md#L24-L53), [조건을 바꾼 경우의 두 답변](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/example-run.md#L24-L53))

그럼 이 매장의 답은 어떻게 구할 수 있을까요? 조건을 바꾼 쪽에서 확인한 기록을 처음의 영수증 옆에 놓아 봅니다.

| 직접 수령은 그대로입니다 | 계산대 판정 |
|---|---|
| 장바구니를 가져왔을 때 [1, 1] | 할인 |
| 장바구니를 두고 왔을 때 [0, 1] | 할인 없음 |

직접 수령 여부가 그대로인데 할인 결과가 달라졌습니다. 매장에서 준 단서대로 한 조건만 결과를 결정한다면 남는 답은 **장바구니 지참 여부**, 즉 `own_bag`입니다. 공개된 표에서 나머지 조합인 [1, 0]도 할인된다는 사실까지 확인할 수 있습니다. 이 마지막 행은 독자가 풀이를 대조할 수 있는 자료입니다. 최종 에이전트에게 주도록 지정한 정보에는 들어 있지 않습니다. (출처: [계산대 표 전체](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/example-run.md#L11-L22))

제가 이 기록에서 궁금했던 건 “모순이 있습니까?”라는 질문에 “있다”고 답한 다음입니다. 제안이 틀렸음을 알아챘다면 그 제안은 왜 최종 후보로 남았을까요? 저장된 답변만으로 모델이 어떤 생각을 했는지는 알 수 없습니다. 다만 이 절차에서는 모순 여부를 적는 칸과 최종 식을 고르는 칸을 서로 어긋나게 채워도 그대로 답변이 완성됩니다.

제가 이 절차를 바꾼다면 최종 식으로 이미 본 영수증을 다시 판정해 보겠습니다. 예를 들어 [0, 1]을 넣었을 때 할인이 나온다면, 그 식을 채택하기 전에 틀린 행을 돌려주고 다시 고르게 하는 식입니다. 이 검사를 통과해도 아직 보지 못한 조합까지 맞는다는 보장은 없습니다. 그래도 방금 찾은 반례를 무시한 채 같은 답을 내는 경우는 걸러낼 수 있습니다.

## 기록을 읽을 때 주의할 점

README는 별도 패키지 설치 없이 대화에 작업 문서 주소와 매장 기록, 계산대 표를 넣어 요청하는 방법을 안내합니다. 예시 주소는 `main`을 가리킵니다. 또 독립된 에이전트를 쓸 수 없으면 한 대화에서 단계를 순서대로 진행하고 그 사실을 밝히도록 합니다. 한 대화에서는 앞에 붙여 넣은 표가 대화 내역에 남습니다. 단계별 입력 제한이 실제로 지켜졌는지는 실행 환경까지 확인해야 합니다. (출처: [사용 방법과 단일 대화 실행 규칙](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/README.md#L10-L34))

저장소의 `recordings.json`에는 두 사례의 모델, 호출 기록 위치, 입력과 출력의 대조에 쓸 해시값이 있습니다. 두 폴더의 `system.json`에서 단계별 작업의 최종 답변, 한 번에 건넨 요청문과 그 답변을 각각 꺼내 SHA-256을 계산해 보니 여섯 값이 모두 일치했습니다. 이 확인으로 알 수 있는 건 저장된 문자열이 기록과 일치한다는 점까지입니다. 같은 예제를 다시 실행했을 때 같은 답을 얻을 확률이나 두 방식의 평균 성능은 이 두 기록으로 판단할 수 없습니다. (출처: [사례별 기록 목록](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/recordings.json#L198-L225), [일반 영수증 예시 데이터](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-receipts/system.json#L55-L69), [조건 변경 예시 데이터](https://github.com/agent-sciences/systems/blob/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9/checkout-counterfactual/system.json#L55-L69))

검토한 커밋에서 별도 라이선스 파일을 찾지 못했습니다. 작업 정의와 예시를 재배포할 수 있는 범위는 따로 확인해야 합니다. (출처: [커밋의 파일 목록](https://github.com/agent-sciences/systems/tree/3c0cfaf33ddc74d5b0a58b3a35a3460110bf88c9))

## 결국 어떤 영수증을 더 볼 것인가

한 장을 더 볼 수 있다면, 늘 같이 움직이던 두 조건이 갈라지는 영수증이 유용합니다. 이번에는 장바구니를 두고 온 손님 한 명이 그런 역할을 했습니다. 거기서 한 걸음 더 나가려면 최종 답변을 고를 때 그 손님의 할인 여부를 다시 맞혀 보게 해야 합니다. 이 예제에서 가장 아쉬운 대목은 어느 영수증이 틀렸는지까지 찾아 놓고, 그 영수증을 또 틀리는 식을 선택했다는 점입니다.

### 이 글에서 다루지 못한 부분

두 매장 예제의 명세와 저장된 출력을 정적으로 대조했습니다. 나머지 아홉 작업의 세부 동작, 외부 저장소의 원시 호출 로그, 대화 서비스별 실행 결과는 검증하지 않았습니다.
