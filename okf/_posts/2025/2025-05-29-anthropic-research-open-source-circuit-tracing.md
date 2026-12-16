---
type: "Blog Post"
title: "[Anthropic][Interpretability] (25.05.29) AI의 답을 바꾼 두 가지 신호"
description: "Anthropic이 공개한 circuit-tracer의 댈러스 예제로 언어 모델이 다음 토큰을 고르는 데 영향을 준 특징을 찾고 그 역할을 실험으로 확인하는 과정을 살펴본다."
date: "2025-05-29"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/open-source-circuit-tracing"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T15:58:34+09:00"
sources:
  - id: "article-e0c9fc98-f56d-48ee-80a1-10804cec00ef"
    resource: "https://www.anthropic.com/research/open-source-circuit-tracing"
    title: "Open-sourcing circuit tracing tools"
    last_modified: "2026-10-13T17:55:00Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-tracetools/cover.jpg"
---

댈러스가 속한 주의 주도는 어디일까? 댈러스는 텍사스주에 있고 텍사스주의 주도는 오스틴이다. 이 질문에 언어 모델도 오스틴이라고 답했다면, 모델 역시 텍사스를 거쳐 답을 찾았다고 볼 수 있을까?

여기서 재미있는 건 질문에 ‘텍사스’라는 단어가 없다는 점이다. 모델 안에서 텍사스와 관련된 신호를 찾은 다음 그 값을 바꿔 보면, 답을 고르는 데 그 신호가 얼마나 중요했는지 알아볼 수 있다. Anthropic이 2025년 5월 29일 공개한 **circuit-tracer**의 첫 번째 예제가 이 질문을 다룬다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/open-source-circuit-tracing) · [공개 당시 튜토리얼의 두 단계 추론 예제](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

## 오스틴이 나왔다는 것부터 확인해 보자

튜토리얼에서는 Gemma 2 2B에 아래 문장을 넣고 바로 다음에 올 토큰의 확률을 확인한다. 영어로 주도를 묻는 문장을 끝까지 쓰지 않고 마지막 한 칸을 남겨 둔 셈이다. (출처: [튜토리얼의 입력과 초기 출력](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

```text
Fact: the capital of the state containing Dallas is
```

공개된 노트북의 실행 결과에서 첫 번째 후보는 `Austin`으로 41%였다. 두 번째 후보 `the`와 세 번째 후보 `not`은 각각 6%였다. 이 숫자는 해당 입력에서 모델이 다음 토큰에 부여한 확률이다. 같은 질문을 백 번 해서 정답을 마흔한 번 받았다는 의미로 읽으면 안 된다. 노트북은 마지막 위치의 출력 점수(logit)에 softmax를 적용해 상위 다섯 후보를 뽑고 화면에는 정수로 반올림해 표시한다. (출처: [튜토리얼의 get_top_outputs](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb) · [확률 표시 코드](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/graph_visualization.py#L351-L367))

## 그래프에서 텍사스를 찾는 방법

Anthropic Fellows의 Michael Hanna와 Mateusz Piotrowski가 주도한 이 프로젝트는 공개 가중치 모델의 내부 계산을 추적하는 라이브러리와 그래프를 직접 탐색할 수 있는 화면을 제공한다. Decode Research가 Neuronpedia 연동을 맡았다. 원문에서 소개한 모델은 Gemma 2 2B와 Llama 3.2 1B다. 여기서는 Gemma 예제에 집중한다. (출처: [연구진과 공개 범위](https://www.anthropic.com/research/open-source-circuit-tracing) · [Neuronpedia의 댈러스 예제](https://www.neuronpedia.org/gemma-2-2b/graph?slug=gemma-fact-dallas-austin))

라이브러리는 모델의 MLP가 하는 계산을 근사하는 **transcoder**를 사용한다. 특정 입력에서 어떤 특징(feature)이 활성화됐는지 찾고, 이 특징이 뒤쪽 특징이나 출력 점수에 직접 미친 영향을 계산한다. 입력 토큰과 근사 과정에서 생긴 오차도 그래프에 들어간다. 이렇게 만든 그림을 attribution graph라고 한다. (출처: [circuit-tracer의 계산 범위](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/README.md#L3-L8) · [튜토리얼의 그래프 설명](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

![댈러스에서 오스틴으로 가는 직접 경로와 텍사스 관련 특징을 거치는 간접 경로]({{site.baseurl}}/img/reviews/2025/anthropic-research-tracetools/paths.png)

오스틴을 지지하는 두 경로를 추려 그렸다. (출처: [튜토리얼의 경로 설명을 바탕으로 재구성](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))
{: .caption}

Neuronpedia에서 댈러스 예제를 열면 위쪽에 입력 토큰과 모델 층을 따라 작은 점이 빼곡히 찍혀 있다. 그중 하나를 고르면 오른쪽에서 그 특징에 영향을 준 입력과 그 특징이 영향을 준 대상을 확인할 수 있다. 원문 화면에는 텍사스의 지명뿐 아니라 텍사스 법률 문서에 반응하는 특징도 보인다. ‘텍사스’라는 이름 하나로 묶인 점들이 전부 같은 맥락에서 반응하는 건 아니다. (출처: [원문의 Neuronpedia 화면](https://www.anthropic.com/research/open-source-circuit-tracing) · [대화형 그래프](https://www.neuronpedia.org/gemma-2-2b/graph?slug=gemma-fact-dallas-austin))

노트북에서는 여러 특징을 **supernode**로 묶고 `Texas`, `Say a capital`처럼 역할을 짐작할 수 있는 이름을 붙였다. 각 특징에는 층 번호, 입력에서의 위치, 특징 번호가 있다. 그래프에는 댈러스에서 오스틴으로 바로 가는 경로도 보인다. 그래서 텍사스라는 이름이 붙은 점을 찾은 뒤에는 그 점이 실제로 하는 일을 따로 확인해야 한다. (출처: [튜토리얼의 Feature와 Supernode 정의](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

## 노드를 하나씩 바꿔 보면

실험에서는 입력 문장을 그대로 두고 묶음 안의 각 특징에 원래 활성값의 특정 배수를 지정했다. 아래는 튜토리얼의 개입 함수를 읽고 정리한 의사코드다. `-2`를 지정하면 원래 값에 마이너스 2를 곱한다. 단순히 값을 0으로 만드는 것보다 강한 조작이다. (출처: [튜토리얼의 supernode_intervention](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

```text
수정 목록 = []
각 묶음과 배수에 대해:
    묶음에 속한 각 특징에 대해:
        새 값 = 특징의 기준 활성값 × 배수
        수정 목록에 (층, 위치, 특징 번호, 새 값)을 추가
같은 입력 문장에 수정 목록을 적용해 출력 점수를 다시 계산
마지막 위치의 다음 토큰 확률을 구해 상위 후보를 비교
```

| 바꾼 묶음 | 가장 높은 후보 | 다음 토큰 확률 |
| --- | --- | ---: |
| 변경 전 | `Austin` | 41% |
| `Say a capital`에 -2배 | `Texas` | 43% |
| `Texas`에 -2배 | `the` | 8% |
| `state`에 -2배 | `Austin` | 38% |

주도 이름을 답하도록 밀어 주는 특징을 바꾸자 텍사스가 1위에 올랐다. 반면 텍사스 쪽을 바꾸자 `the` 다음으로 올버니와 해리스버그가 각각 7%로 나타났다. 어느 주인지에 관한 단서를 흔들어도 주도 이름들이 여전히 후보에 남은 셈이다. `state` 쪽을 바꾼 경우에는 오스틴이 1위를 지켰다. 셋 다 같은 배수를 썼지만 결과가 달랐다. (출처: [튜토리얼에 저장된 개입별 상위 후보](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

## 댈러스를 그대로 두고 새크라멘토를 끌어올리기

이번에는 다른 문장도 하나 준비한다. 댈러스 자리에 오클랜드를 넣은 문장이다. 이 문장으로 캘리포니아 관련 특징의 기준 활성값을 얻는다. 그다음 **다시 댈러스 문장으로 돌아와서** 텍사스 묶음에는 원래 값의 -2배를, 캘리포니아 묶음에는 오클랜드 문장에서 얻은 값의 2배를 적용한다. (출처: [튜토리얼의 Oakland 입력과 두 묶음 개입](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

![댈러스 문장을 유지하고 텍사스와 캘리포니아 특징을 함께 바꾸자 첫 후보가 오스틴에서 새크라멘토로 바뀌었다]({{site.baseurl}}/img/reviews/2025/anthropic-research-tracetools/outcomes.png)

조건별 1위 후보와 해당 토큰의 확률을 표시했다. (출처: [공개 노트북의 실행 결과를 바탕으로 재구성](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))
{: .caption}

새크라멘토가 36%로 첫 후보가 됐다. 여기서 41%와 36%의 차이를 계산하면 서로 다른 조건에서 서로 다른 토큰의 확률을 빼게 된다. 이 예제에서 눈여겨볼 건 **주어진 문장은 그대로인데 첫 후보가 다른 주의 주도로 달라졌다는 점**이다. (출처: [튜토리얼의 California 개입 결과](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

같은 방식으로 밴쿠버 문장에서 얻은 브리티시컬럼비아 관련 특징을 넣었을 때는 기대했던 빅토리아가 상위 다섯 후보에 들지 못했다. 이 경우의 첫 후보는 텍사스 묶음만 바꿨을 때와 같은 `the`였다. 한 번 성공한 개입을 다른 지명에 그대로 적용할 수 있을지는 사례마다 확인해야 한다. (출처: [튜토리얼의 Vancouver 비교 실험](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/demos/circuit_tracing_tutorial.ipynb))

처음의 질문으로 돌아가면, 이 입력에서 텍사스 관련 특징이 오스틴을 고르는 데 기여했다는 근거가 생겼다. 다만 그래프는 내부 계산을 일부만 보여 주고, 시각화할 때 영향이 작은 노드와 연결을 걸러내기도 한다. 모델이 사람처럼 속으로 “댈러스는 텍사스에 있다”라는 문장을 먼저 떠올렸는지까지 알 수 있는 자료는 아니다. (출처: [Anthropic의 설명](https://www.anthropic.com/research/open-source-circuit-tracing) · [그래프에서 표시할 노드와 연결을 고르는 코드](https://github.com/safety-research/circuit-tracer/blob/8b6d10a01a76f08c2280a84ed25efb669854e914/circuit_tracer/graph.py#L157-L184))
