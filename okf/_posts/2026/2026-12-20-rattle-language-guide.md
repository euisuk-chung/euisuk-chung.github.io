---
type: "Concept Note"
title: "[개념] Anthropic의 새 프로그래밍 언어 Rattle — 장바구니에서 우유가 사라지지 않음을 증명하기"
description: "장바구니 예제로 Rattle의 requires와 ensures를 읽고, 함수가 약속한 동작을 증명하는 과정과 x86-64 Linux 실행 파일 검증의 범위를 살펴봅니다."
date: "2026-12-20"
tags:
  - "개념정리"
  - "IT지식"
  - "Anthropic"
resource: "https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56"
generated:
  by: "process:blog-review"
  at: "2026-12-20T23:53:21+09:00"
sources:
  - id: "github:anthropics/rattle@3237c1496bb7566637d2bacf51c67d8c984d4e56"
    resource: "https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56"
    title: "Rattle"
    author: "Anthropic PBC"
  - id: "rattle:guide@3237c1496bb7566637d2bacf51c67d8c984d4e56"
    resource: "https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md"
    title: "A guide to Rattle"
    author: "Anthropic PBC"
  - id: "geeknews:39251"
    resource: "https://news.hada.io/topic?id=39251"
    title: "Anthropic의 Rattle - x86 실행 파일까지 정형 검증하는 Rust 스타일 언어"
    author: "neo"
status: "stable"
year: "2026"
visual_sources:
  - path: "/img/reviews/2026/rattle-language-guide/push-contract.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L99-L104"
    caption: "길이가 3인 세 목록 중 원래 상품과 순서를 모두 지킨 결과는 첫 번째뿐입니다."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/JY_5ijCvK7M"
    title="개념 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=JY_5ijCvK7M">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

장바구니에 사과와 우유가 들어 있습니다. 여기에 빵을 하나 담고 나서 상품이 세 개가 됐는지 확인하는 테스트를 짰습니다. 테스트는 통과했습니다.

그런데 장바구니를 열어 보니 **사과, 사과, 빵**이 들어 있습니다. 우유는 어디로 갔을까요?

이 버그를 고치려면 일단 테스트에 한 줄을 더 넣으면 됩니다. 그런데 AI에게 장바구니 코드를 통째로 다시 짜 달라고 할 때마다, 사라질 만한 상품을 하나씩 떠올려 테스트를 추가해야 할까요? 제가 원했던 동작은 한 문장으로 끝납니다.

> 원래 담겨 있던 상품을 순서대로 그대로 두고, 맨 뒤에 새 상품을 하나 붙인다.

[GeekNews에서 소개한 Rattle](https://news.hada.io/topic?id=39251)의 문법을 읽다가 이 문장과 꼭 닮은 코드 한 줄을 발견했습니다.

```text
ensures { self.new ≡ self.old ++ [ value ] }
```

Anthropic이 공개한 **Rattle**은 Rust와 닮은 시스템 프로그래밍 언어입니다. 위 한 줄은 공식 가이드에 나오는 `push`의 계약입니다. 이 함수가 지켜야 할 약속을 수학적으로 적어 두면, 구현이 그 약속을 지킨다는 증명을 기계가 검사합니다. 이 과정을 **정형 검증(formal verification)**이라고 부릅니다. 테스트가 어떤 입력에서 우유가 사라지는지 보여 준다면, 증명은 계약이 허용하는 모든 입력에서 우유가 남아 있는 이유를 설명해야 합니다. (출처: [Rattle 가이드의 push 예제](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L99-L106))

## `push` 한 줄에 우유가 남아 있어야 하는 이유까지 들어 있다

장바구니를 순서가 있는 목록으로 보고, 사과는 A, 우유는 B, 빵은 C라고 써 보겠습니다. 상품을 담기 전인 `self.old`는 `[A, B]`입니다. `[ value ]`는 새 상품만 든 목록 `[C]`이고, `++`는 목록 두 개를 순서대로 이어 붙입니다. 오른쪽을 계산하면 `[A, B, C]`가 됩니다.

![기존 목록 A B에 C를 붙인 세 결과 중 A B C만 순서와 기존 값을 모두 보존한다]({{ '/img/reviews/2026/rattle-language-guide/push-contract.svg' | relative_url }})

길이가 3인 세 목록 중 원래 상품과 순서를 모두 지킨 결과는 첫 번째뿐입니다. (출처: [Rattle의 push 계약](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L99-L104)을 바탕으로 직접 구성)
{: .caption}

이제 함수 선언까지 같이 보겠습니다. 공식 가이드가 구현을 생략하고 보여 주는 부분입니다.

```text
pub fn push(&mut self, value: T)
    ensures { self.new ≡ self.old ++ [ value ] }
```

- `pub fn`은 외부에 공개할 함수를 선언합니다. `T`는 목록에 담을 원소의 타입입니다. 장바구니라면 상품이겠죠.
- `&mut self`는 이 목록을 수정할 수 있게 잠시 빌립니다. 빌려 쓰는 동안에는 다른 곳에서 동시에 같은 목록을 수정할 수 없습니다.
- `ensures`는 함수가 정상적으로 돌아올 때 지켜야 하는 **사후조건**입니다. `≡`는 양쪽 값이 같다는 뜻입니다.
- `self.old`와 `self.new`는 각각 호출 전의 값과 가변 참조를 빌려 쓰는 기간이 끝날 때의 값입니다. 이 예제에서 비교하는 것은 원소의 목록입니다. 메모리를 새로 할당하면서 저장 위치가 바뀌어도 괜찮습니다. (출처: [참조와 계약](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L88-L106), [벡터 구현](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/third_party/nomicon/tests/programs/vec/vec/src/lib.rt#L40-L56))

여기서 `++`를 보면 한 가지 의문이 듭니다. 실행할 때 원래 목록을 복사해 정답을 하나 더 만든 다음, 함수가 만든 결과와 대조하면 비싸지 않을까요?

`ensures`의 중괄호 안은 **AnTT**라는 증명 보조 도구의 언어로 씁니다. 이 식은 실행 파일이 장바구니에 빵을 담을 때마다 계산하지 않습니다. 검증할 때 구현과 비교할 수 있도록, 우리가 원하는 결과를 적어 놓은 겁니다. (출처: [계약 안에서 쓰는 AnTT 문법](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L63-L82))

일반적인 Rattle 프로젝트에서는 함수와 계약을 `src/` 아래의 `.rt` 파일에 씁니다. 계약에 필요한 용어는 `specs/`에, 구현이 계약을 지킨다는 증명은 `proofs/`에 둡니다. 뒤의 두 폴더에서 쓰는 확장자는 `.antt`입니다. 기본 검증 빌드에서는 증명해야 할 조건이 해결되지 않으면 빌드가 실패합니다. 검증을 생략한 빌드에는 같은 보장이 없습니다. (출처: [프로젝트 구조와 빌드](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L7-L33))

## `max(3, 7)`은 7이다. 그걸 어떻게 증명할까?

`push`는 내부에서 메모리까지 다루니, 이번에는 구현 전체가 한 줄인 함수로 넘어가 보겠습니다. 공식 예제의 `max`입니다.

```text
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

`x: u8`은 0부터 255까지의 정수 하나를 받는다는 뜻입니다. `-> u8`은 반환값도 같은 범위에 있다는 뜻이고요. 마지막 줄의 `if`는 그 자체가 값을 갖는 표현식입니다. `x`가 작으면 `y`를, 그렇지 않으면 `x`를 반환합니다. (출처: [max 함수 원문](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/tests/programs/separate/a/src/lib.rt#L24-L29))

계약에 쓰인 `result`는 함수가 돌려준 값입니다. `specs.larger x y`는 AnTT에서 `larger`에 인수 두 개를 넘기는 방식입니다. 괄호와 쉼표를 쓰는 언어에 익숙하다면 `larger(x, y)`로 읽으면 됩니다. 실제 명세 파일에는 이렇게 적혀 있습니다.

```text
abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x
```

`ℕ`은 0을 포함한 자연수입니다. 첫 줄은 자연수 두 개를 받아 자연수 하나를 돌려준다는 뜻입니다. 다음 줄에서 `ltb x y`가 두 수의 크기를 비교하고 `cond`가 참이면 `y`, 거짓이면 `x`를 고릅니다. (출처: [명세 파일 Lib.antt](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/tests/programs/separate/a/specs/Lib.antt#L4-L9))

테스트를 쓴다면 `max(3, 7)`, `max(7, 3)`, `max(7, 7)`부터 넣어 볼 것 같습니다. 이 예제의 증명 파일은 **실행이 어느 쪽으로 갔는지**를 기준으로 경우를 나눕니다.

| 실행이 도달한 곳 | 그 지점에서 아는 사실 | 코드가 돌려주는 값 | 명세가 고른 값 |
|---|---|---|---|
| `if` 쪽 | `x < y` | `y` | `y` |
| `else` 쪽 | `x ≥ y` | `x` | `x` |

두 수가 같은 경우도 두 번째 줄에 들어갑니다. `u8` 두 개로 만들 수 있는 65,536쌍이 모두 이 두 줄 중 하나에 속합니다. 실제 증명에서는 `elim`으로 분기를 나누고, 각 분기에서 `grind_qf`라는 도구가 등식과 산술 관계를 이용해 증명을 찾습니다. 검증기는 이렇게 얻은 증명이 두 경우를 모두 다루는지 검사합니다. (출처: [실제 증명 파일](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/tests/programs/separate/a/proofs/Lib.antt#L21-L22), [증명 읽는 법](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L145-L165))

맨 위의 `#[total]`도 따로 봐야 합니다. `ensures`만 놓고 보면 “돌아온다면 결과가 맞다”는 뜻입니다. 영원히 돌아오지 않는다면 어떨까요? `#[total]`은 패닉으로 중단되지 않고, 실행할 차례를 무한히 빼앗기는 스레드가 없다는 가정 아래 종료한다는 약속을 더합니다. 스택 같은 자원이 고갈돼 실행이 중단되는 경우에는 별도의 한계가 있습니다. (출처: [계약 속성](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L87-L97), [자원 고갈에 관한 설명](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#L9-L17))

## 목록에서 네 번째 상품을 달라고 하면?

앞의 장바구니에는 상품이 세 개 있습니다. 인덱스를 0부터 세면 빵은 2번입니다. 누군가 3번을 요청하면 어디서 막아야 할까요?

Rattle의 벡터 예제에서 원소를 읽는 `at` 함수의 선언과 계약만 떼어 보면 다음과 같습니다.

```text
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
```

이번에는 읽기만 하므로 `&self`로 빌리고, `&T`로 원소를 가리키는 참조를 돌려줍니다. `usize`는 인덱스에 쓰는 부호 없는 정수입니다. `.now`는 그 참조가 지금 가리키는 값을 뜻합니다. (출처: [공식 벡터 예제](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#L26-L35))

| 계약 | 누가 무엇을 증명할까? |
|---|---|
| `requires` | 호출하는 쪽에서 인덱스가 현재 목록의 길이보다 작음을 증명합니다. |
| `ensures` | `at`을 구현하는 쪽에서 반환한 참조가 바로 그 위치의 원소를 가리킴을 증명합니다. |

길이가 3이라고 이미 알고 있다면 `2 < 3`은 증명할 수 있습니다. `3 < 3`은 증명할 수 없으니 이 상태로는 해당 호출을 검증할 수 없습니다. 그럼 사용자가 직접 입력한 번호처럼 실행 전엔 알 수 없는 값은 어떻게 할까요?

```text
입력받은 번호가 목록 길이보다 작으면
    at으로 해당 상품을 읽는다
그렇지 않으면
    상품이 없다고 안내한다
```

위는 **설명용 의사코드**입니다. 첫 번째 분기에 들어왔다는 사실 자체가 `at`이 요구한 근거가 됩니다. 그래서 이 예제의 `at`은 내부에서 범위를 다시 검사하지 않고 버퍼에 직접 접근합니다. 내부에 `unsafe`가 있어도 그 접근이 안전하다는 증명은 필요합니다. (출처: [at 구현](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/third_party/nomicon/tests/programs/vec/vec/src/lib.rt#L68-L74), [unsafe의 검증 방식](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L267-L270))

## 짝수라는 사실도 타입에 담을 수 있다

Anthropic은 Rattle을 **의존 타입(dependent type)** 언어라고 소개합니다. 타입을 정할 때 실제 값을 참조할 수 있다는 뜻입니다. 가이드의 `Even` 구조체를 보면 이 표현이 조금 더 와닿습니다.

```text
#[derive(Drop)]
pub struct Even {
    n: u8,
    ghost even: { n % 2 ≡ 0 },
}
```

`n`에는 숫자가 들어갑니다. 그 아래 `even` 필드에 필요한 증명은 위에서 정한 `n`에 따라 달라집니다. `n`이 4라면 `4 % 2 ≡ 0`을 보여 주면 됩니다. 5라면 그 조건을 만족시킬 수 없습니다.

`ghost`는 증명에만 쓰인다는 표시입니다. 실행 중에 `true`나 `false`를 저장해 두는 칸이 생기지 않습니다. 대신 `Even`을 만들거나 수정하는 쪽이 짝수라는 조건을 지켜야 하고, 검증된 코드에서 `Even`을 받은 쪽은 그 사실을 전제로 다음 계산을 할 수 있습니다. 이렇게 값이 바뀌어도 계속 지켜야 하는 조건을 **불변식**이라고 합니다. (출처: [Even 구조체와 불변식](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L110-L141))

그렇다고 모든 함수에 증명 코드를 손으로 붙여야 하는 건 아닙니다. Rattle에는 Rust와 비슷한 규칙으로 시작할 수 있는 `#![dialect(Rust)]` 모드도 있습니다. 이 모드에서는 범위를 벗어난 인덱스 접근이 패닉을 일으킬 수 있습니다. 메모리를 잘못 읽지 않는다는 보장과 사용자가 언제나 올바른 상품을 받는다는 보장 사이에는 여전히 거리가 있습니다. (출처: [계약 없이 시작하는 예제](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md#L34-L49))

## 실행 파일까지 증명한다는 말의 범위

Rattle 저장소에는 작은 계산식을 받아 Linux 실행 파일을 만드는 컴파일러도 있습니다. 공식 예제의 입력은 `1 2 add 7 mul neg`입니다. 1과 2를 더하고, 7을 곱하고, 부호를 뒤집습니다. 답은 −21입니다.

여기서 증명하려는 것은 이 한 번의 출력보다 넓습니다. **같은 식을 인터프리터가 직접 계산한 결과와, 컴파일러가 만든 실행 파일이 출력한 결과가 일치한다**는 겁니다. 인터프리터가 앞에서 본 `specs.larger`의 역할을 하는 셈입니다. (출처: [표현식 컴파일러의 명세와 예시](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/examples/exprc/README.md#L1-L29))

다만 “실행 파일까지”라는 말에는 출발점도 있습니다.

| 단계 | Rattle의 검증 범위 |
|---|---|
| 소스 코드 → 중간 표현(MIR) | 프런트엔드가 코드와 계약을 올바르게 번역했다고 가정합니다. |
| MIR에서의 동작 | 이 단계부터 동작의 의미가 수학적으로 정의됩니다. 함수가 계약을 지키는지 여기에서 증명합니다. |
| MIR → x86-64 Linux 실행 파일 | 백엔드가 최적화와 기계어 변환을 거쳐도 의미가 보존됨을 증명합니다. |
| 실제 컴퓨터에서의 실행 | 프로세서와 Linux가 검증에 쓴 모델의 가정대로 동작해야 합니다. |

프런트엔드가 조건을 잘못 옮기면 엉뚱한 명제에 대해 올바른 증명을 얻을 수도 있습니다. 백엔드 소스에 대한 증명이 지금 실행하는 컴파일러 바이너리 자체를 보증해 주는 것도 아닙니다. 현재 공개본은 보안 감사를 거치지 않은 연구용 프리뷰입니다. Anthropic은 운영 배포나 신뢰할 수 없는 코드의 검증에 사용하지 말라고 안내합니다. (출처: [검증의 출발점](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#L38-L40), [신뢰해야 하는 구성 요소](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#L19-L33), [공개본 주의 사항](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#L1-L14))

## 다시, 사라진 우유 이야기

Anthropic은 AI가 코드를 많이 작성할수록, 그 코드가 약속을 지키는지 기계적으로 확인하는 일이 중요해진다고 봅니다. 복잡한 구현에 필요한 증명을 작성하는 일에도 모델의 도움을 받겠다는 구상입니다. (출처: [Rattle의 개발 배경](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#L8-L14))

그런데 `max` 예제를 보면서 한 가지 찜찜했던 점이 있습니다. 구현과 명세가 꽤 닮았습니다. 양쪽 모두 비교 방향을 반대로 적어 작은 값을 고르게 만들었다고 해 보죠. 둘이 일치한다는 증명은 여전히 성립합니다. 함수 이름이 `max`라는 사실만으로는 그 실수를 잡아낼 수 없습니다.

장바구니도 마찬가지입니다. “상품 수가 하나 늘어난다”를 완벽하게 증명해도 우유가 사라질 수 있습니다. 그래서 Rattle 코드를 리뷰한다면 저는 `push`의 구현을 펼치기 전에 `ensures`부터 읽을 것 같습니다. **내가 지키고 싶었던 게 상품 개수인지, 이미 담아 둔 상품 전부인지**가 그 한 줄에서 갈리니까요.

코드 예제는 [Rattle 검토 버전](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56)의 가이드와 소스에서 발췌했습니다. Rattle은 © 2026 Anthropic PBC이며 [Apache 2.0](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/LICENSE)을 따릅니다. 벡터 예제의 원작과 이용 조건은 [별도 고지](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/NOTICE#L673-L674)에 있습니다. 예제는 원문을 기준으로 설명했고 컴파일러를 직접 실행하지 않았습니다.
