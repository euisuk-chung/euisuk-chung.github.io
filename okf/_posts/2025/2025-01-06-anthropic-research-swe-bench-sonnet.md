---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.01.06) 클로드의 버그 수정 점수 49%, 무엇을 채점했을까?"
description: "Claude 3.5 Sonnet이 scikit-learn 오류를 고친 과정을 따라가며 SWE-bench Verified의 채점 방식과 해결률 49%의 의미를 살펴본다."
date: "2025-01-06"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/swe-bench-sonnet"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T03:05:07+09:00"
sources:
  - id: "article-bb0bc638-51c4-4df6-b832-ef72d1cf6492"
    resource: "https://www.anthropic.com/research/swe-bench-sonnet"
    title: "Raising the bar on SWE-bench Verified with Claude 3.5 Sonnet"
    last_modified: "2026-10-09T06:30:03Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-sonnet/cover.jpg"
---

파이썬 함수에 인자를 하나 넘겼더니 그런 인자를 받지 않는다는 오류가 났다. 함수가 그 이름을 받아들이도록 바꾸자 오류가 사라졌다. 이제 버그를 고쳤다고 해도 될까?

Anthropic의 Erik Schluntz가 소개한 scikit-learn 사례에서 사용자는 교차 검증 결과를 저장해 나중에 확인하고 싶었다. 함수가 인자를 받기만 하고 그 값을 버려도 처음의 오류는 사라질 수 있다. 하지만 사용자는 여전히 결과를 볼 수 없다. **오류 메시지가 사라졌는지와 사용자가 요청한 동작이 구현됐는지는 서로 다른 질문이다.** (출처: [Anthropic의 이슈 설명과 실행 기록](https://www.anthropic.com/research/swe-bench-sonnet#examples-of-agent-behavior))

## 채점자는 어떤 테스트를 돌릴까?

SWE-bench는 오픈소스 파이썬 프로젝트에서 이미 해결한 GitHub 이슈를 가져온다. 에이전트에는 당시의 이슈 설명과 개발자가 문제를 고치기 직전의 코드, 실행 환경을 준다. SWE-bench Verified는 이 중 사람이 문제 설명과 테스트를 검토해 추린 500개 과제다. Anthropic은 2025년 1월 6일 공개한 글에서 당시 업데이트한 Claude 3.5 Sonnet을 사용한 에이전트가 이 평가에서 49%를 기록했다고 밝혔다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/swe-bench-sonnet) · [SWE-bench Verified 소개](https://openai.com/index/introducing-swe-bench-verified/))

채점자는 원래 이슈를 해결한 풀 리퀘스트의 테스트와 기존 테스트를 사용한다. 개발자가 쓴 코드와 에이전트가 낸 코드를 한 줄씩 대조할 필요는 없다. 수정안을 적용한 상태에서 다음 두 종류의 테스트를 모두 통과하면 해당 과제를 해결한 것으로 센다. (출처: [SWE-bench의 채점 기준](https://openai.com/index/introducing-swe-bench-verified/))

![수정 전 실패하던 테스트는 통과로 바뀌고 원래 통과하던 테스트도 계속 통과해야 하는 채점 방식]({{site.baseurl}}/img/reviews/2025/anthropic-research-sonnet/grade.png)

두 테스트 집합의 통과 조건을 도식으로 옮겼다. (출처: [OpenAI의 SWE-bench 채점 방식 설명](https://openai.com/index/introducing-swe-bench-verified/))
{: .caption}

| 테스트 집합 | 확인할 동작 | 이 사례로 생각해 본 검사 예시 |
| --- | --- | --- |
| `FAIL_TO_PASS` | 수정 전에 실패하던 검사에 통과하는가 | 옵션을 켰을 때 결과가 실제로 남는지 확인한다 |
| `PASS_TO_PASS` | 기존에 통과하던 검사도 여전히 통과하는가 | 옵션을 생략하던 기존 호출이 그대로 동작하는지 본다 |

표의 마지막 열은 두 조건을 설명하려고 구성한 예시다. 에이전트는 작업하는 동안 채점용 테스트를 볼 수 없다. 직접 만든 재현 코드가 잘 돌아가도 제출 후 채점에서 실패할 수 있는 이유다. (출처: [Anthropic이 관찰한 비공개 테스트 실패 사례](https://www.anthropic.com/research/swe-bench-sonnet#challenges))

## 인자를 받아서 어디까지 넘겨야 할까?

이슈에 실린 코드는 `RidgeClassifierCV`를 만들 때 `store_cv_values=True`를 전달했다. 교차 검증 때 계산한 값을 보관하라는 뜻이다. 당시 버전에서는 생성자가 이 인자를 받지 않아 `TypeError`가 발생했다. 객체를 만들다가 멈췄으니 학습을 수행하는 `fit`까지 갈 수 없었다. 아래는 원문 로그에서 이 인자의 이동 경로만 추린 것이다. (출처: [scikit-learn 재현 스크립트와 오류 메시지](https://www.anthropic.com/research/swe-bench-sonnet#examples-of-agent-behavior))

1. 에이전트가 파일 편집 도구로 재현 스크립트를 만들고 Bash로 실행했다. 제보에 나온 것과 같은 오류가 났다.
2. `RidgeClassifierCV`의 생성자에 `store_cv_values=False`를 추가했다. 값을 지정하지 않은 기존 호출은 기본값을 쓴다.
3. 부모 클래스 `_BaseRidgeCV`의 생성자를 부를 때도 `store_cv_values=store_cv_values`를 넘겼다. 호출자가 켠 옵션이 실제 처리 코드까지 전달되는 지점이다.

에이전트는 수정한 뒤 재현 스크립트를 다시 실행했다. 이 과제에서는 12단계를 거쳐 수정안을 제출했고, 제출 후 채점용 테스트도 통과했다. 여기서 12는 성공 사례 한 건의 단계 수다. 다른 과제에서는 100턴을 넘기기도 했다. (출처: [수정 전후 코드와 제출 결과](https://www.anthropic.com/research/swe-bench-sonnet#examples-of-agent-behavior))

## 같은 모델을 써도 달라지는 조건

누가 스크립트를 실행하고 그 결과를 다음 질문에 넣어 줄까? 모델과 실행 환경 사이에서 이 일을 맡는 소프트웨어를 **스캐폴딩(scaffolding)**이라고 부른다. 모델이 편집을 요청하면 해당 파일을 고치고, 명령을 실행하면 그 출력이나 오류를 다음 입력에 넣는다. 모델이 무엇을 확인할 수 있고 몇 번이나 다시 시도할 수 있는지가 여기서 달라진다. (출처: [SWE-bench가 평가하는 에이전트의 구성](https://www.anthropic.com/research/swe-bench-sonnet))

Anthropic은 프롬프트로 문제를 푸는 순서를 제안하고 Bash와 파일 편집 도구를 제공했다. 매번 같은 순서로 도구를 부르도록 강제하지는 않았다. 에이전트가 작업을 끝냈다고 판단하거나 컨텍스트가 20만 토큰 한도에 이를 때까지 실행했다. 원문 로그의 생각, 행동, 관찰이라는 구분도 기록을 읽기 쉽게 붙인 이름이다. (출처: [도구 구성과 종료 조건](https://www.anthropic.com/research/swe-bench-sonnet#tool-using-agent) · [실행 기록을 표시한 방식](https://www.anthropic.com/research/swe-bench-sonnet#examples-of-agent-behavior))

![신버전 Claude 3.5 Sonnet 49%, 이전 최고 기록 45%, 구버전 Sonnet 33%, Claude 3 Opus 22%를 비교한 막대그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-sonnet/results.png)

원문 결과표의 SWE-bench Verified 해결률을 0~100% 축에 표시했다. (출처: [Anthropic의 Results 표](https://www.anthropic.com/research/swe-bench-sonnet#results))
{: .caption}

원문의 **이전 최고 기록**은 45%다. 신버전의 49%와는 4%포인트 차이다. **같은 이름의 구버전**은 33%였다. 이쪽과 비교하면 차이가 16%포인트로 커진다. 원문 표에 적힌 두 수치의 차이만으로 도구를 추가한 효과가 몇 %포인트인지 알 수는 없다. 그 효과를 보려면 모델을 고정하고 도구 구성을 바꿔 같은 과제를 다시 풀어야 한다. (출처: [모델별 해결률과 비교 대상](https://www.anthropic.com/research/swe-bench-sonnet#results))

## 실패 기록을 볼 때 먼저 나눌 것

어떤 과제에서는 에이전트가 코드를 제대로 고쳐도 설치 패치가 두 번 적용돼 채점 환경이 깨졌다. 또 다른 경우에는 에이전트가 눈앞의 증상만 고쳐서 비공개 테스트를 통과하지 못했다. 둘 다 집계표에서는 실패 한 건으로 보인다. 전자는 환경을 다시 만들고, 후자는 어떤 입력에서 여전히 잘못 동작하는지 확인해야 한다. (출처: [채점 환경과 비공개 테스트의 문제](https://www.anthropic.com/research/swe-bench-sonnet#challenges))

평가 비용도 과제마다 달랐다. 성공한 실행 중에도 수백 턴에 걸쳐 10만 토큰을 넘게 쓴 경우가 많았다. 우리 팀에서 쓸 도구를 고른다면 해결률 옆에 과제별 소요 시간과 토큰 사용량, 실행 환경 때문에 채점하지 못한 건수도 함께 두고 싶다. 그래야 12단계 만에 끝난 수정과 오래 재시도한 수정을 같은 성공 한 건으로 묶었을 때 놓치는 차이가 보인다. (출처: [실행 시간과 토큰 비용](https://www.anthropic.com/research/swe-bench-sonnet#challenges))
