---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.04.23) 4월 Claude Code 품질 문제를 일으킨 세 가지 변경"
description: "Claude Code 품질 보고를 계기로 기본 추론 설정, 캐시 처리, 시스템 지시를 조사한 앤스로픽의 회고를 정리합니다."
date: "2026-04-23"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/april-23-postmortem"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-d99b3e41-18b4-45ac-b09c-fc7796568d86"
    resource: "https://www.anthropic.com/research/april-23-postmortem"
    title: "An update on recent Claude Code quality reports"
    last_modified: "2026-10-18T21:26:26Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-postmortem/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-april-23-postmortem/"
---

점심을 먹고 돌아와 Claude Code에 아까 하던 작업을 이어 달라고 했습니다. 첫 답은 괜찮았는데 다음 요청부터 이미 확인한 파일을 다시 읽고, 조금 전 내린 결정을 잊은 듯 행동합니다. 이럴 때 새 세션을 열어 같은 질문을 한 번 더 해 보면 원인을 찾을 수 있을까요?

2026년 4월 23일 앤스로픽이 공개한 회고를 보면, 이런 식으로 시험하면 놓치기 쉬운 버그가 있었습니다. 한 시간 넘게 멈춰 있던 세션을 재개한 뒤 여러 번 요청해야 문제가 드러났거든요. 같은 시기에 추론 설정과 시스템 프롬프트도 바뀌었습니다. 앤스로픽은 세 변경이 Claude Code와 Claude Agent SDK, Claude Cowork 사용 경험에 영향을 줬으며 API와 추론 계층에는 영향이 없었다고 설명했습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/april-23-postmortem))

## 같은 시기에 들어온 제보를 날짜별로 나눠 보기

| 변경 | 적용 | 복구 또는 수정 | 영향을 받은 모델 |
| --- | --- | --- | --- |
| Claude Code의 기본 추론 강도 하향 | 3월 4일 | 4월 7일 | Sonnet 4.6, Opus 4.6 |
| 세션 재개 후 추론 기록 누락 | 3월 26일 | 4월 10일 | Sonnet 4.6, Opus 4.6 |
| 응답 길이를 제한하는 지시 추가 | 4월 16일 | 4월 20일 | Sonnet 4.6, Opus 4.6, Opus 4.7 |

예를 들어 4월 8일에는 추론 강도를 원래대로 돌려놓았어도 세션 재개 버그가 남아 있었습니다. 그날 긴 대화에서 생긴 문제를 열흘 뒤 보고된 문제와 한데 묶으면 어떤 변경을 되돌려야 할지 알기 어렵습니다. 앤스로픽은 4월 20일 배포한 버전 2.1.116까지 세 문제를 모두 해결했다고 밝혔습니다. (출처: [세 변경의 적용 기간과 범위](https://www.anthropic.com/research/april-23-postmortem))

## 기다리는 시간을 줄인 대가

Claude Code는 사용자가 별도로 설정하지 않아도 추론에 얼마나 공을 들일지 정해 Messages API에 `effort` 값으로 보냅니다. Opus 4.6의 초기 기본값은 `high`였습니다. 일부 사용자는 응답을 너무 오래 기다려 화면이 멈춘 것처럼 느꼈습니다. 내부 시험에서 `medium`은 대부분의 과제에서 대기 시간을 크게 줄였고 점수 손실은 비교적 작았습니다. 개발팀이 기본값을 낮춘 이유입니다. (출처: [기본 추론 강도를 바꾼 배경](https://www.anthropic.com/research/april-23-postmortem#a-change-to-claude-codes-default-reasoning-effort))

![Opus 4.6과 4.7의 설정별 총 토큰 수와 내부 코딩 평가 점수](/img/reviews/2026/anthropic-research-postmortem/curve.png)

앤스로픽 내부 코딩 평가의 눈금을 읽어 다시 그렸습니다. 각 점은 추론 강도 설정 하나에 해당합니다. (출처: [추론 강도별 코딩 성능 그래프](https://www.anthropic.com/research/april-23-postmortem#a-change-to-claude-codes-default-reasoning-effort))
{: .caption}

남색 선에서 Opus 4.6의 `medium`은 약 5만 토큰에 49%, `high`는 약 8만 토큰에 55%입니다. 가로축은 총 토큰 수이므로 이 그림만으로 몇 초를 아꼈는지는 알 수 없습니다. 앤스로픽이 설정을 바꿀 수 있도록 안내한 뒤에도 대부분은 기본값을 유지했습니다. 사용자들은 복잡한 일에 맞춰 기본값을 높게 두고 간단한 일에서 직접 낮추는 쪽을 선호한다고 전했습니다. (출처: [설정 선택 화면과 사용자 피드백](https://www.anthropic.com/research/april-23-postmortem#a-change-to-claude-codes-default-reasoning-effort))

## 한 번만 비우려던 기록을 매번 비웠다

Claude가 파일을 고치거나 도구를 부른 이유는 대화에 포함된 추론 블록에 남습니다. 연속 요청에서는 프롬프트 캐시 덕분에 앞부분을 다시 처리하는 비용이 줄어듭니다. 오래 쉬었다가 돌아오면 캐시를 재사용하기 어렵습니다. 개발팀은 이때 오래된 추론 블록을 한 번 덜어내고 가장 최근 블록만 남겨, 다시 처리할 토큰 수를 줄이려 했습니다. (출처: [캐시 최적화의 설계](https://www.anthropic.com/research/april-23-postmortem#a-caching-optimization-that-dropped-prior-reasoning))

![재개 시점에는 양쪽 모두 직전 기록을 보내지만 이후 버그가 있는 쪽은 매번 최신 추론 블록만 보냅니다](/img/reviews/2026/anthropic-research-postmortem/history.png)

한 시간 넘게 쉰 세션에서 요청에 포함되는 추론 블록만 추려 다시 그렸습니다. (출처: [세션 재개 후 계획한 동작과 실제 동작](https://www.anthropic.com/research/april-23-postmortem#a-caching-optimization-that-dropped-prior-reasoning))
{: .caption}

재개 직후 새로 내린 판단을 첫 번째 기록이라고 해 보죠. 그다음 요청에는 재개 전의 마지막 기록과 첫 번째 기록이 함께 들어가야 합니다. 실제로는 정리 옵션이 계속 켜져 있어 첫 번째 기록만 남았습니다. 도구를 실행하는 도중 사용자가 메시지를 더 보내도 새 턴이 시작돼 방금 하던 작업의 근거까지 빠질 수 있었습니다. 대화창에 이전 메시지가 보이는데도 같은 작업을 되풀이한 이유입니다. 앤스로픽은 캐시를 거듭 놓친 탓에 사용 한도가 빨리 소진됐을 가능성도 제시했습니다. 이 버그는 4월 10일 버전 2.1.101에서 수정됐습니다. (출처: [추론 블록 누락과 사용량에 대한 조사](https://www.anthropic.com/research/april-23-postmortem#a-caching-optimization-that-dropped-prior-reasoning))

## 답변을 줄이라는 한 줄은 어떻게 평가했나

4월 16일에는 도구 호출 사이의 설명을 25단어 이내로, 최종 답을 원칙적으로 100단어 이내로 쓰라는 지시가 추가됐습니다. 자세한 설명이 필요한 과제에는 예외가 있었습니다. 배포 전 평가에서는 문제가 드러나지 않았습니다. 이후 평가 범위를 넓히고 지시를 한 줄씩 빼며 비교하는 ablation을 진행했더니, **평가 하나에서 Opus 4.6과 4.7의 점수가 각각 3% 하락**했습니다. 다른 지시와 함께 작용한 결과여서, 모든 코딩 작업에서 짧게 답하면 성능이 3% 떨어진다고 해석하기는 어렵습니다. (출처: [시스템 프롬프트 변경과 추가 평가](https://www.anthropic.com/research/april-23-postmortem#a-system-prompt-change-to-reduce-verbosity))

처음 사례로 돌아가면, 제가 회귀 테스트에 넣고 싶은 구간은 점심 전 마지막 요청부터 오후의 세 번째 요청까지입니다. 요청마다 어느 추론 블록이 남았는지 기록해 두면, 재개 시점에는 똑같아 보이는 두 동작을 구분할 수 있습니다. 사내 실험과 추론 표시 방식이 버그 재현을 방해했던 만큼 어떤 빌드로 시험하는지도 중요합니다. 앤스로픽은 공개 빌드를 그대로 쓰는 직원의 비중을 늘리고, 시스템 프롬프트를 바꿀 때 모델별로 평가 범위를 넓히겠다고 밝혔습니다. (출처: [재현을 어렵게 한 조건](https://www.anthropic.com/research/april-23-postmortem#a-caching-optimization-that-dropped-prior-reasoning) · [후속 조치](https://www.anthropic.com/research/april-23-postmortem#going-forward))
