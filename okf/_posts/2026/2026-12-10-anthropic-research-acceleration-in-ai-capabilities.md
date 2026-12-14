---
type: "Blog Post"
title: "[Anthropic][Economics] (26.12.10) AI 역량의 발전은 왜 빨라지는가"
description: "AI가 후속 모델 연구를 자동화할수록 역량 개선이 빨라질 수 있다는 경제 모형을 살펴보고, 219개 시나리오를 가르는 가정과 벤치마크의 한계를 짚습니다."
date: "2026-12-10"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/acceleration-in-ai-capabilities"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T15:40:19+09:00"
sources:
  - id: "d4c81f37-92ab-4e65-b7d0-5a3e6f19c842"
    resource: "https://www.anthropic.com/research/acceleration-in-ai-capabilities"
    title: "Understanding the acceleration in AI capabilities"
    last_modified: "2026-12-10T22:18:49.200Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-acceleration/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-acceleration-in-ai-capabilities/"
---

![AI 연구를 상징하는 칩과 위로 휘어지는 화살표가 담긴 표지](/img/reviews/2026/anthropic-research-acceleration/cover.jpg)

AI가 다음 모델의 연구를 돕는 되먹임을 표현한 이 글의 표지입니다.
{: .caption}

## AI가 다음 AI를 만드는 일을 얼마나 앞당길까

코딩 에이전트 덕분에 연구팀이 실험 코드를 더 빨리 짤 수 있다면, 그만큼 다음 모델도 빨리 나올까요? 검증할 만한 가설을 고르는 데 여전히 같은 시간이 걸린다면, 코딩에서 아낀 시간만큼 전체 연구가 빨라지지는 않습니다. 반대로 AI가 가설 선택과 결과 해석까지 맡기 시작하면, 새 모델이 다음 모델을 만드는 속도를 다시 끌어올릴 수 있습니다. 앤스로픽 Research에 글을 기고한 찰스 존스 등 여섯 저자는 이 되먹임이 연구의 병목과 맞물릴 때 어떤 일이 벌어지는지 경제 모형으로 살펴봤습니다. [Anthropic Research 원문](https://www.anthropic.com/research/acceleration-in-ai-capabilities)

## 가속과 병목은 동시에 작동합니다

모형의 출발점은 연구 인력과 컴퓨팅 자원입니다. 처음에는 GPU나 연구자를 더 투입해 더 많은 실험을 할 수 있지만, 투입량을 두 배로 늘린다고 항상 같은 비율로 성과가 늘지는 않습니다. 여기에 아이디어 발굴의 어려움도 더해집니다. 이미 쉽게 찾을 수 있는 개선책을 많이 적용했다면, 같은 정도의 성능 향상에 이전보다 더 많은 실험이 필요할 수 있습니다.

AI 자동화는 반대 방향으로 작용합니다. 새 모델이 연구 업무를 더 많이 맡으면, 그 모델을 이용해 후속 모델을 만드는 과정도 빨라질 수 있습니다. 다만 업무별 개선 속도는 다릅니다. 실험 구현이 빨라져도 어떤 실험부터 할지 결정하는 속도가 그대로라면 후자가 전체 연구 속도를 제한합니다. 저자들이 묻는 것은 자동화가 만드는 이득이 투입의 수확 체감, 아이디어 고갈, 느리게 개선되는 업무의 영향을 얼마나 상쇄하느냐입니다. [연구 모형과 시나리오 설명](https://www.anthropic.com/research/acceleration-in-ai-capabilities)

## 같은 과거를 설명하는 모형에서도 미래 경로는 갈립니다

저자들은 여러 벤치마크 결과를 합친 AECI(Anthropic Epoch Capabilities Index)로 역량 변화를 추적합니다. 과거 모델에 대해 관측된 지수와 들어맞으면서도, 앞으로 컴퓨팅의 중요도나 연구 병목이 어떻게 바뀔지에 관해서는 서로 다른 가정을 넣었습니다. 아래 표의 비율은 각 가정에 따라 계산한 시나리오 중 2028년 말 AECI 300에 도달하는 경우의 비중입니다.

| 시나리오에 넣은 가정 | 시나리오 수 | 2028년 말 AECI 300 도달 |
| --- | ---: | ---: |
| 컴퓨팅 투입에 대한 역량의 반응이 일정하게 유지됨 | 108 | 44% |
| 컴퓨팅 투입에 대한 역량의 반응이 갈수록 커짐 | 108 | 94% |
| 개선하기 어려운 연구 업무가 전체 진전을 제한함 | 3 | 1개 |

![2028년 말 AECI 300에 도달한 비율. 컴퓨팅 효과가 일정한 가정 44%, 커지는 가정 94%](/img/reviews/2026/anthropic-research-acceleration/scenario-comparison.jpg)

각각 108개인 두 시나리오 묶음의 도달 비율을 다시 그렸습니다. 세 가지 병목 사례의 결과는 위 표에 있습니다. [Anthropic Research 원본 그림](https://www.anthropic.com/research/acceleration-in-ai-capabilities)
{: .caption}

같은 과거 데이터에 들어맞아도 컴퓨팅에 둔 가정 하나에 따라 44%와 94%로 차이가 납니다. 저자들은 제시한 219개 시나리오에서 향후 2년의 역량 개선 속도가 2026년보다 높아졌다고 보고합니다. 이 숫자를 실제 발생 확률로 해석하려면 어느 가정에 얼마만큼의 가능성을 줄지에 대한 근거가 따로 필요합니다. 블로그에서 저자들이 밝힌 주관적 전망도 표의 시나리오 집계와 구분해서 읽어야 합니다. [Anthropic Research 시나리오 차트와 본문](https://www.anthropic.com/research/acceleration-in-ai-capabilities)

## 지수가 올라가도 현실의 실험에는 시간이 걸립니다

AECI는 서로 다른 시험을 하나로 합친 지표라서 어떤 시험을 포함하고 어떻게 결합하느냐에 영향을 받습니다. 코딩과 수학에서 보인 향상이 다른 업무에서도 같은 속도로 나타날지는 별개의 문제입니다. 또 모델이 신약 후보를 더 잘 제안하더라도 실험, 안전성 검증, 승인에 걸리는 시간은 남습니다. 벤치마크 개선과 사회가 체감하는 성과 사이에 이런 단계가 있다는 점이 저자들이 제시한 한계입니다. [Anthropic Research의 모형 한계](https://www.anthropic.com/research/acceleration-in-ai-capabilities)

이 연구에서 눈여겨볼 관측치는 다음 모델의 점수와 함께 **아직 사람이 붙잡고 있는 연구 업무**입니다. 실험 코드를 생성하는 데 든 시간이 줄었다면, 그다음에는 가설 선택이나 검증에 얼마나 시간이 드는지 봐야 합니다. 자동화가 이미 빠른 일에 집중되는지, 전체 일정을 늦추던 단계로 옮겨 가는지에 따라 같은 벤치마크 상승도 다른 연구 속도로 이어질 수 있습니다.
