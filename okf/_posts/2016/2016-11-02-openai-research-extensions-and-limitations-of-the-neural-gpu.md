---
type: "Blog Post"
title: "[OpenAI][Publication] (16.11.02) Neural GPU의 확장과 한계"
description: "100자리 덧셈을 맞힌 Neural GPU가 짧은 덧셈에서 틀리는 이유를 자리올림이 이어지는 길이로 살펴봅니다."
date: "2016-11-02"
tags:
  - "OpenAI"
resource: "https://openai.com/index/extensions-and-limitations-of-the-neural-gpu/"
generated:
  by: "process:openai-research"
  at: "2026-12-28T21:09:36+09:00"
sources:
  - id: "1KEmdZGNUT1B0805VP8Ay4"
    resource: "https://openai.com/index/extensions-and-limitations-of-the-neural-gpu/"
    title: "Extensions and limitations of the neural GPU"
    last_modified: "2026-12-18T01:09:32.947Z"
  - id: "arXiv:1611.00736v2"
    resource: "https://arxiv.org/abs/1611.00736v2"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-extensions-and-limitations-of-the-neural-gpu/cover.jpg"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/vDVoTXMf8u8"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=vDVoTXMf8u8">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

100자리 수 두 개를 더하는 모델이 있습니다. 임의로 문제를 내면 99% 넘게 맞힙니다. 그럼 이 모델에 19,999 더하기 1을 맡겨도 될까요?

2016년 11월 2일 OpenAI가 소개한 Neural GPU 연구에서 에릭 프라이스와 동료들은 문제를 길게 만드는 방법을 바꿔 봤습니다. 입력 자릿수는 그대로 두고 **자리올림이 얼마나 멀리 가야 하는지**를 조절했습니다. 긴 숫자를 잘 다루던 모델도 이 조건에서는 자주 틀렸습니다. 본문의 실험 수치는 11월 4일 개정판을 기준으로 합니다. (출처: [OpenAI 원문](https://openai.com/index/extensions-and-limitations-of-the-neural-gpu/) · [Price 외, 논문 5절](https://arxiv.org/pdf/1611.00736v2#page=7))

## 한 칸씩 옆으로 전달해야 하는 정보

![12,349와 19,999에 각각 1을 더하면 올림이 한 자리와 네 자리에 걸쳐 일어납니다.]({{ '/img/reviews/2016/openai-research-extensions-and-limitations-of-the-neural-gpu/figure.png' | relative_url }})

같은 길이의 두 입력에서 올림이 이어지는 구간을 바꿔 본 예시입니다. (출처: [논문 그림 6의 실험 원리](https://arxiv.org/pdf/1611.00736v2#page=7))
{: .caption}

12,349에 1을 더하면 일의 자리에서 올라온 1을 십의 자리 4에 더하고 끝납니다. 19,999에 1을 더하면 십의 자리도 9라서 다시 1을 올려야 합니다. 이렇게 만의 자리까지 가야 맨 앞의 1이 2로 바뀝니다.

두 번째 수의 마지막 9를 8로 바꿔 19,998에 1을 더해 보겠습니다. 맨 앞에서 보이는 숫자들은 그대로인데 가장 왼쪽 자리의 답이 달라졌습니다. 오른쪽에서 무슨 일이 있었는지 모르면 왼쪽에서 답을 확정할 수 없습니다. 이 예는 올림의 전달 과정을 설명하기 위해 만든 것으로, 연구팀이 이 두 식에서 오답을 관측했다는 뜻은 아닙니다.

## Neural GPU는 입력이 길어지면 계산도 늘어납니다

Neural GPU는 여기서 신경망 구조의 이름입니다. 입력 기호를 격자에 배치하고, 각 위치에서 이웃을 참조하는 합성곱 연산을 반복합니다. 한 번에 전체 수를 다 볼 수 없어도 업데이트가 쌓이면 멀리 떨어진 자리의 정보가 도달할 수 있습니다. 입력 길이가 n이면 합성곱 층 묶음도 n번 적용합니다. 폭과 필터 수를 고정했을 때 한 번에 갱신할 위치와 반복 횟수가 모두 길이에 비례하니 총 연산량은 길이의 제곱에 비례합니다. (출처: [논문 3쪽](https://arxiv.org/pdf/1611.00736v2#page=3) · [논문 그림 1](https://arxiv.org/pdf/1611.00736v2#page=4))

연산을 충분히 반복할 수 있어도 학습 과정에서 긴 올림을 처리할 규칙이 저절로 생기지는 않습니다. 예를 들어 이진수에서 두 비트 중 하나만 1이면 이전 자리에서 받은 올림이 그대로 다음 자리로 전달됩니다. 독립적으로 비트를 뽑을 때 네 가지 조합 중 두 가지가 여기에 해당합니다. 이미 생긴 올림이 이런 자리를 20번 연달아 만날 확률은 특정 출발점을 기준으로 약 105만 분의 1입니다. 한 숫자 안에 가능한 출발점이 여러 곳이므로 이 값을 문제 하나의 오답률로 읽으면 안 됩니다. (출처: [논문 5절의 이진수 예시](https://arxiv.org/pdf/1611.00736v2#page=7))

## 학습 순서를 바꾸면 어떤 문제가 풀릴까

연구팀은 십진수 곱셈을 가르치면서 필터 수와 학습 순서를 바꿨습니다. 짧은 문제부터 늘려 가는 데 더해 처음에는 쓸 수 있는 숫자의 종류도 줄였습니다. 표는 저자들이 붙인 판정을 옮긴 것으로 각 칸이 특정 성공률을 의미하지는 않습니다. (출처: [논문 표 2](https://arxiv.org/pdf/1611.00736v2#page=6))

| 학습한 진법 순서 | 필터 128개 | 필터 256개 | 필터 512개 |
| --- | --- | --- | --- |
| 10 | 실패 | 실패 | 어려움 |
| 2 → 10 | 실패 | 어려움 | 어려움 |
| 2 → 5 → 10 | 어려움 | 성공 | 성공 |
| 2 → 4 → 10 | 성공 | 성공 | 성공 |

필터가 128개일 때 십진수만 가르치면 실패했지만 2진수, 4진수, 10진수 순으로 가르치면 성공했습니다. 그럼 이 방식으로 학습한 모델은 곱셈을 항상 맞혔을까요? 표 2가 다루는 질문은 주어진 과제를 학습할 수 있느냐입니다. 입력에 특정한 패턴을 넣었을 때의 동작은 따로 봐야 합니다.

## 긴 올림을 직접 가르쳐 봐도

긴 올림을 일부러 넣은 20자리 문제로 학습시키자 대체로 20자리의 올림은 처리했지만 30자리까지 이어지면 틀렸습니다. 그렇다고 이 모델의 한계가 늘 20자리였던 건 아닙니다. 연구팀은 십진수 덧셈 모델의 초기 난수를 바꿔 1,121번 학습하고, 올림이 얼마나 길어질 때 오답률이 50%를 넘는지 측정했습니다. 약 94%는 7~9자리 구간에 몰렸지만 33자리 이상인 모델도 약 5.5%였습니다. 같은 구조로도 학습 결과가 갈렸습니다. (출처: [논문 그림 6](https://arxiv.org/pdf/1611.00736v2#page=7) · [초기 난수별 분포](https://arxiv.org/pdf/1611.00736v2#page=8))

곱셈에서는 앞에 0을 잔뜩 붙인 한 자리 숫자가 문제가 됐습니다. 학습된 모델 하나는 한 자리 숫자 쌍 100개 중 38개를 틀렸습니다. 앞에 붙은 0은 수의 값을 바꾸지 않지만, 입력을 어디에 어떻게 배치하느냐는 모델의 답에 영향을 줬습니다. (출처: [논문 표 3과 본문](https://arxiv.org/pdf/1611.00736v2#page=8))

처음 질문으로 돌아가면 19,999 더하기 1의 정답은 20,000입니다. 다만 무작위 100자리 문제의 평균 점수만으로는 이 식에서 모델이 맞힐지 알 수 없습니다. 계산 모델을 평가한다면 입력 길이별로 행을 나누고, 같은 길이 안에서도 올림이 이어지는 자리 수에 따라 열을 나누겠습니다. 그래야 100자리를 처리했다는 말에 몇 자리의 올림까지 확인했는지 덧붙일 수 있습니다.
