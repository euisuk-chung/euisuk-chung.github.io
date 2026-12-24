---
type: "Blog Post"
title: "[Anthropic][Science] (26.12.23) Lean으로 증명한 명제는 원문과 같을까"
description: "연속한 두 자연수의 곱을 예로 들어 Lean의 증명 검사와 원문 대조의 차이를 설명하고, 양자위상수학 라이브러리의 검토 기록을 따라갑니다."
date: "2026-12-23"
tags:
  - "Anthropic"
  - "Claude"
  - "수학"
  - "AI Agent"
resource: "https://www.anthropic.com/research/tools-for-a-golden-library"
generated:
  by: "process:anthropic-research"
  at: "2026-12-24T18:04:38+09:00"
sources:
  - id: "244e2348-fe27-4845-8c70-393948133f19"
    resource: "https://www.anthropic.com/research/tools-for-a-golden-library"
    title: "Tools for building a golden library for all of mathematics"
    last_modified: "2026-12-23T20:39:44.224Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-tools-for-a-golden-library/cover.jpg"
---

연속한 두 자연수를 곱하면 항상 짝수가 된다는 걸 증명해 보자. 다음과 같은 답안이 돌아왔다고 가정해 본다.

> 첫 번째 수가 짝수라고 하자. 짝수에 어떤 자연수를 곱해도 짝수다. 따라서 두 수의 곱은 짝수다.

어디가 빠졌을까? 2와 3을 넣어 보면 잘 맞는다. 3과 4를 넣으면 곱은 여전히 짝수인데 첫 줄에서 막힌다. 첫 수가 홀수라면 그다음 수가 짝수라는 경우까지 다뤄야 처음 낸 문제의 풀이가 완성된다.

![모든 연속한 두 자연수를 다루는 문제와 첫 수를 짝수로 제한한 문제](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/open.png)

오른쪽 답안은 왼쪽 문제에 없던 가정 하나를 추가했다. 원문의 문제를 설명하기 위해 만든 예시다. (출처: [David Jordan의 가정 강화 사례 설명](https://www.anthropic.com/research/tools-for-a-golden-library#so-why-not-just-trust-the-llms-to-write-the-lean-proofs))
{: .caption}

이 답안을 두 가지 방식으로 채점해 보자. 처음 낸 문제를 그대로 두고 위 풀이를 제출하면 첫 수가 홀수인 경우가 남는다. 그런데 **문제까지 답안 작성자가 옮겨 적고, 그때 첫 수가 짝수라는 가정을 추가했다면** 풀이가 완결된다. 수학자 데이비드 조던(David Jordan)이 앤스로픽과 함께 양자위상수학 라이브러리를 만들면서 다룬 문제가 이 두 번째 경우다. (출처: [Anthropic Research 기고문](https://www.anthropic.com/research/tools-for-a-golden-library))

## Lean이 검사하는 것

Lean은 수학적 명제와 증명을 컴퓨터가 검사할 수 있는 언어로 적는 도구다. 사람이 읽고 쓰기 편한 문법으로 입력하면 Lean이 내부 표현으로 바꾼다. 커널은 이 표현이 타입 이론의 규칙을 따르는지 검사한다. 따라서 검사를 통과한 증명을 읽을 때 먼저 볼 것은 **그 증명이 정확히 어떤 명제에 붙어 있는가**다. (출처: [Lean 공식 문서의 내부 표현과 커널 설명](https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/))

![논문의 문장을 Lean 명제로 옮기는 과정과 명제에 대한 증명 검사](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/kernel.png)

첫 단계에서는 원문과 명제를 대조하고, 다음 단계에서는 명제에 대한 증명을 검사한다. (출처: [Lean 공식 문서](https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/) · [프로젝트 검토 절차](https://www.anthropic.com/research/tools-for-a-golden-library#the-toolkit))
{: .caption}

문제는 논문에서 한 단어로 쓰는 개념도 형식화하려면 여러 정의가 필요하다는 데 있다. 원문이 제시한 페르마의 마지막 정리와 리만 가설은 기존 수학 라이브러리 Mathlib에 필요한 개념이 들어 있었다. 코보디즘 가설의 경우에는 명제를 쓰기까지 83개 모듈에 걸쳐 15,661줄을 먼저 작성해야 했다. 이 숫자는 증명의 길이를 재는 지표로 쓰기 어렵다. (출처: [세 명제의 Lean 표현 비교](https://www.anthropic.com/research/tools-for-a-golden-library#a-shared-body-of-definitions-theorems-and-proofs))

![페르마의 마지막 정리 4줄, 리만 가설 2줄, 코보디즘 가설 10줄과 선행 코드 규모](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/base.png)

각 줄 수는 기고문에 실린 명제 표현을 기준으로 셌다. (출처: [세 명제 비교 자료](https://assets.claude.ai/brand/artifacts/research/golden/three-statements-in-lean.html))
{: .caption}

조던이 말하는 골든 라이브러리는 연구자들이 공통으로 쓰고 고쳐 나갈 수 있는 정의와 정리, 증명의 모음이다. 앞에서 쓴 정의 하나를 뒤의 정리 수십 개가 가져다 쓴다면, 그 정의를 옮길 때 생긴 문제도 같이 따라간다. (출처: [프로젝트의 목표](https://www.anthropic.com/research/tools-for-a-golden-library#a-shared-body-of-definitions-theorems-and-proofs) · [양자위상수학 라이브러리 구성](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/README.md#what-is-here))

## 반례가 없는데도 쓸 수 없는 정리

처음 예시를 조금 더 바꿔 보자. 첫 수가 짝수이면서 동시에 홀수여야 한다는 조건을 넣었다. 그리고 일부러 결론을 ‘두 수의 곱은 홀수다’로 바꾼다. 이 명제의 반례를 들려면 두 가정을 모두 만족하면서 곱이 짝수인 사례가 필요하다. 첫 수부터 고를 수 없으니 반례가 없다.

![짝수이자 홀수인 자연수를 요구하면 가능한 입력이 사라지는 예](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/empty.png)

가정을 만족하는 대상이 없어 조건문이 참이 되는 상황을 ‘공허한 참’이라고 한다. (출처: [원문의 vacuity 설명을 응용한 예시](https://www.anthropic.com/research/tools-for-a-golden-library#so-why-not-just-trust-the-llms-to-write-the-lean-proofs))
{: .caption}

이때 유용한 요청은 “증명을 다시 써 달라”보다 “이 정의를 만족하는 대상을 하나 만들어 달라”다. 실제 검토 과정에서도 3차원 다양체의 방향 구조를 두고, 비어 있지 않은 공간에서 예를 찾을 수 없으면 그 위의 정리 17개가 공허하게 참일 수 있다는 질문이 나왔다. 조던은 먼저 정의 자체를 조사하라고 답했다. 원문에 나온 이 대화는 당시의 문제 제기다. 이 기록만으로 공개본의 정리 17개에 결함이 남았다고 단정할 수는 없다. (출처: [검토 질문과 조던의 답변](https://www.anthropic.com/research/tools-for-a-golden-library#the-challenge-of-scale))

## 곱을 계산하는 대신 정리를 적용해 보기

연구팀은 문헌을 읽고 검사를 설계하는 역할과 Lean 코드를 쓰는 역할을 분리했다. 문헌 담당자는 작성자가 만든 정의를 보지 않고 조건과 사례를 기록한다. 심사자는 작성자에게 공개하지 않은 검사 항목도 사용한다. 또 일부러 잘못된 정의를 넣어 검사 자체가 차이를 잡아내는지 살핀다. (출처: [역할 분담](https://www.anthropic.com/research/tools-for-a-golden-library#the-toolkit) · [공개·비공개 테스트와 잘못된 변형](https://www.anthropic.com/research/tools-for-a-golden-library#the-catalog))

이 절차를 첫 문제에 적용해 보자. 단순히 3과 4를 곱해서 12가 나오는지 묻는 검사는 별 도움이 안 된다. 곱셈으로 바로 답을 내면 새로 만든 정리를 한 번도 사용하지 않고도 검사를 통과한다. **작성한 정리에 3과 4를 대입하고, 필요한 가정을 모두 충족할 수 있는지** 물어야 한다.

![두 자연수 쌍에 정리를 적용하고 조건을 바꾼 뒤 검사를 반복하는 절차](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/test.png)

2와 3만 시험하면 두 버전을 구별하지 못한다. 3과 4를 추가하면 적용 범위의 차이가 보인다. (출처: [검사 설계를 응용한 예시](https://www.anthropic.com/research/tools-for-a-golden-library#the-catalog))
{: .caption}

증명 작업을 시작하면 관련 정의와 명제를 고정한다. 뒤늦게 잘못 옮긴 조건이 발견되면 별도로 수정을 요청한다. 문헌 해석에 따라 결론이 달라질 때는 심사 에이전트 셋이 기존 안과 수정안을 원문과 대조한다. 어느 쪽이 기존 안인지는 가리고 다수결로 정한다. (출처: [정의 고정과 수정 심사](https://www.anthropic.com/research/tools-for-a-golden-library#the-orchestration))

![정의의 점수가 80점이면 그 정의에 의존하는 보조 정리와 최종 정리의 점수 상한도 80점인 예](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/deps.png)

80점은 산정 방식을 설명하기 위한 가상의 값이다. (출처: [의존 관계와 원문 충실도 점수](https://www.anthropic.com/research/tools-for-a-golden-library#the-orchestration))
{: .caption}

앞선 정의의 점수가 80점이라면 그 정의에 의존하는 정리의 점수도 80점을 넘지 못한다. 이 점수를 정리가 맞을 확률로 읽으면 안 된다. 아래쪽 정리의 증명을 여러 번 다시 검사하는 대신, 위쪽 정의에 어떤 예시와 대조 기록이 빠졌는지 찾아가는 데 쓸 수 있다.

## 외부 검사 결과에서 1%와 3,916건을 구분해야 하는 이유

12월 10일에 외부 라이브러리 6개에서 정리와 정의 총 13,605개를 무작위로 뽑았을 때, 도구가 심각하거나 중대한 불일치로 표시한 비율은 라이브러리별 평균 약 1%였다. 라이브러리마다 표본 수가 다를 수 있으므로 전체 표본 수에 1%를 곱해 정확한 건수를 복원할 수는 없다. (출처: [외부 라이브러리 점검 결과와 분류 기준](https://www.anthropic.com/research/tools-for-a-golden-library#so-why-not-just-trust-the-llms-to-write-the-lean-proofs))

![외부 라이브러리별 의심 비율의 최솟값 0.2%, 평균 약 1%, 최댓값 1.6%](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/sample.png)

세 점은 최솟값과 평균, 최댓값이다. 양 끝은 신뢰구간을 나타내지 않는다. (출처: [기고문의 무작위 표본 수치로 작성](https://www.anthropic.com/research/tools-for-a-golden-library#so-why-not-just-trust-the-llms-to-write-the-lean-proofs))
{: .caption}

별도로 대상을 11개 라이브러리로 넓혀 불일치를 집중적으로 찾은 검사에서는 3,916건을 표시했다. 앞의 13,605개를 분모로 쓸 수 없는 이유다. 두 검사 모두 사람이 개별 사례를 확정하기 전의 결과다. (출처: [집중 검사의 범위와 사람의 검토 여부](https://www.anthropic.com/research/tools-for-a-golden-library#so-why-not-just-trust-the-llms-to-write-the-lean-proofs))

## 공개 저장소의 숫자를 직접 읽어 보면

원문이 연결한 [저장소의 공개 시점 버전](https://github.com/formal-math-library/quantum-topology/tree/4934c65)에 들어가면 핵심 항목을 뜻하는 `pinnacle`이 421개 나온다. 한 항목 안에 여러 결과가 들어갈 수 있다. README 첫 단락은 이 중 380개에서 포함된 결과를 모두 증명했다고 설명한다. 34개에는 증명 없이 명제만 적은 추측이 들어 있다. (출처: [공개본 README 첫 단락](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/README.md#L5-L13))

![핵심 항목 421개를 380개, 34개, 나머지 7개로 나눈 저장소의 분류](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/readme.png)

나머지 7개 중 5개는 연구팀이 옮긴 해석과 Lean 결과가 충돌한다. 원 논문에 오류가 있다는 뜻으로 확대해서는 안 된다. (출처: [핵심 항목의 분류](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/README.md#L5-L13) · [저장소가 밝힌 해석의 한계](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/README.md#how-far-to-trust-it))
{: .caption}

같은 README의 신뢰 범위 설명에는 412개가 완료됐다고 쓰여 있다. 여기서는 해당 정의에 남은 검토 과제나 공개하지 않은 중대한 차이가 있는지 등을 기준으로 삼았다. 추측을 원문 그대로 서술했는지 확인하는 작업은 그 추측을 증명하지 않아도 마칠 수 있다. 그래서 두 숫자를 볼 때는 먼저 ‘어떤 작업을 완료했나’를 물어야 한다. (출처: [정의에 관한 완료 기준과 검토 한계](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/README.md#how-far-to-trust-it))

![저장소의 검토 기록 132행을 등급별로 집계한 결과](/img/reviews/2026/anthropic-research-tools-for-a-golden-library/audit.png)

공개본의 `known-faults.csv`에서 헤더를 제외하고 `grade` 열을 집계했다. (출처: [검토 기록 원본](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/audit/known-faults.csv) · [검토 파일 안내](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/audit/README.md))
{: .caption}

이 표에서 원문과의 차이를 공개한 네 행 중 하나를 보면, 원문이 고정한 두 끝점을 형식화 과정에서는 움직일 수 있게 허용했다는 기록이 있다. 처음 문제에서는 가정을 추가하면서 적용 범위가 줄었다. 여기서는 제약을 풀면서 허용 범위가 넓어졌다. 어느 방향으로 달라졌든 그 차이를 알아야 내 문제에 가져다 쓸 수 있다. (출처: [공개본의 차이 설명](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/audit/known-faults.csv) · [검토 기록을 읽을 때의 주의점](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/README.md#how-far-to-trust-it))

이 글에서는 연결된 버전의 문서와 검토 기록을 대조했다. 라이브러리 전체를 직접 빌드하거나 개별 증명을 재검증하지는 않았다. 처음 예시에서 3과 4를 넣어 봤듯이, 실제로 정리를 가져다 쓸 때는 내가 다루는 사례가 그 정리의 가정을 만족하는지부터 확인해 보자.
