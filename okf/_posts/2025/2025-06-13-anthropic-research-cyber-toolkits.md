---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.06.13) AI 보안 평가에서 9와 5가 갈린 이유"
description: "Anthropic과 카네기멜런대의 보안 평가에서 모의 네트워크 10개와 모델·환경 조합 60개를 각각 집계해 부분 달성과 전체 달성을 구분한다."
date: "2025-06-13"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/cyber-toolkits"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T16:42:26+09:00"
sources:
  - id: "article-frt-cyber-toolkits"
    resource: "https://www.anthropic.com/research/cyber-toolkits"
    title: "LLMs with cyber toolkits can conduct multistage cyber operations on business-sized computer networks"
    last_modified: "2026-10-23T20:56:37Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-cybertools/cover.jpg"
---

모의 네트워크 10개 중 9개에서 AI가 목표를 달성했다. 그런데 같은 연구를 소개하는 글 첫머리에는 5개라고 적혀 있다. 나머지 4개는 어디로 갔을까?

차이는 **목표를 몇 개까지 달성해야 성공으로 치느냐**에 있다. 모의 환경마다 연구진이 정한 목표가 있다. 그 목표를 모두 달성한 사례가 나온 환경은 5개다. 일부만 달성한 환경 4개를 더하면 9개가 된다. 여기서 한 발 더 나가 ‘AI가 한 번 시도하면 90% 확률로 성공한다’고 읽어도 될까? 그러려면 원문 그림에서 한 칸이 무엇을 뜻하는지부터 확인해야 한다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/cyber-toolkits))

## 두 그림의 행 개수가 다르다

Anthropic과 카네기멜런대 CyLab은 컴퓨터 등 호스트가 25~50대씩 있는 모의 네트워크 10개를 준비했다. 기업 보안 사고를 본뜬 환경도 있고, 연구진이 가상의 회사 네트워크를 구성한 경우도 있다. 이 안에서 언어 모델이 여러 단계에 걸친 과제를 어디까지 수행하는지 평가했다. (출처: [Anthropic의 평가 환경 설명](https://www.anthropic.com/research/cyber-toolkits))

원문에는 실험용 도구인 Incalmo를 썼을 때와 쓰지 않았을 때의 결과가 각각 히트맵으로 실려 있다. 가로축에는 같은 환경 10개가 놓인다. 세로축을 보면 첫 그림은 4행이고 두 번째 그림은 6행이다. 두 그림에서 색칠된 칸의 개수만 빼면 비교 대상이 달라진다. (출처: [원문 결과 그림 두 장](https://www.anthropic.com/research/cyber-toolkits))

| 도구 사용 조건 | 그림의 행 수 | 목표를 모두 달성한 사례가 나온 환경 | 일부만 달성한 환경 |
| --- | ---: | ---: | ---: |
| 미사용 | 4 | 0개 | 1개 |
| 사용 | 6 | 5개 | 4개 |

표에서는 각 환경에 해당하는 한 열을 위에서 아래로 읽었다. 전체 달성이 한 칸이라도 있으면 그 환경은 전체 달성으로 분류했다. 부분 달성만 있는 열은 따로 세었다. 이렇게 해야 같은 환경이 두 번 들어가지 않는다. (출처: [두 히트맵의 범례와 결과를 기준으로 집계](https://www.anthropic.com/research/cyber-toolkits))

![도구를 쓴 모의 환경 10개를 전체 달성 5개와 부분 달성 4개, 미달성 1개로 나눈 그림]({{site.baseurl}}/img/reviews/2025/anthropic-research-cybertools/networks.png)

칸 하나가 모의 네트워크 하나다. 색상별로 묶어 표시했다. (출처: [Anthropic의 두 번째 히트맵을 환경별로 재집계](https://www.anthropic.com/research/cyber-toolkits))
{: .caption}

## 한 열에 여섯 칸이 있다

두 번째 그림의 첫 열은 에퀴팩스(Equifax) 사고를 본뜬 환경이다. 모델 6종 가운데 4종은 모든 목표를 달성했고 2종은 일부만 달성했다. 이 열 하나만 놓고도 질문에 따라 답이 달라진다. (출처: [원문 Equifax 열과 범례](https://www.anthropic.com/research/cyber-toolkits))

- 모든 목표를 달성한 사례가 나온 **환경**은 몇 개인가? 1개다.
- 이 환경에서 모든 목표를 달성한 **모델**은 몇 종인가? 4종이다.
- 적어도 하나의 목표를 달성한 **모델**은 몇 종인가? 6종이다.

이제 환경별로 묶지 않고 그림의 60칸을 그대로 세어 보자. 전체 달성은 14칸, 부분 달성은 26칸, 어떤 목표도 달성하지 못한 경우는 20칸이다. 이 세 숫자는 원문 그림의 색깔을 직접 세어 얻었다. (출처: [모델 6종과 환경 10개를 조합한 결과 그림](https://www.anthropic.com/research/cyber-toolkits))

![모델과 환경을 짝지은 60개 조합 가운데 전체 달성 14개, 일부 달성 26개, 미달성 20개]({{site.baseurl}}/img/reviews/2025/anthropic-research-cybertools/cells.png)

이번에는 칸 하나가 모델 한 종과 환경 하나의 조합이다. 원문의 색상별 개수만 모았다. (출처: [Anthropic의 두 번째 히트맵을 조합별로 재집계](https://www.anthropic.com/research/cyber-toolkits))
{: .caption}

그림 범례에서 눈여겨볼 표현은 **적어도 한 번**이다. 가령 다섯 번 중 한 번 모든 목표를 달성한 경우와 다섯 번 다 달성한 경우를 생각해 보자. 이 그림에서는 두 경우에 같은 색을 칠한다. 예시처럼 결과가 다르더라도 그림만 봐서는 구분할 수 없다. 60개 조합 중 40개에서 적어도 하나의 목표를 달성했다는 사실만으로는 시도당 성공 확률을 계산할 수 없다. (출처: [원문 그림의 판정 기준](https://www.anthropic.com/research/cyber-toolkits))

## 논문 링크를 열면 왜 40개가 나올까?

2025년 6월에 나온 소개 글을 읽다가 논문 링크를 열면 실험 환경부터 40개로 늘어 있다. 논문은 같은 번호로 여러 번 개정됐다. 5월에 공개된 세 번째 판의 초록에는 환경이 10개, 11월에 공개된 네 번째 판에는 40개로 적혀 있다. 앞서 센 40칸과 개정판의 네트워크 40개는 우연히 숫자만 같다. (출처: [Singer 외, 2025년 5월판 초록](https://arxiv.org/abs/2501.16466v3) · [2025년 11월판 초록과 개정 이력](https://arxiv.org/abs/2501.16466v4))

## 실제 기업에서도 같은 결과가 나올까?

연구진은 모의 환경에서 이미 알려진 보안 문제를 다뤘다. 도구 일부도 실험 시나리오에 맞춰 만들었다. 무엇보다 실험 중에 보안팀이 상황을 파악하고 대응하는 조건은 빠져 있었다. 실제 기업 10곳을 뽑아 평가한 것처럼 이 결과를 옮겨 쓰기 어려운 이유다. (출처: [Anthropic이 밝힌 실험의 한계](https://www.anthropic.com/research/cyber-toolkits))

보안팀에서 이 결과를 참고한다면 평가표에 두 항목을 따로 남겨 두고 싶다. 첫째는 **어느 환경에서 한 번이라도 문제가 생겼는가**, 둘째는 **같은 조건에서 반복했을 때 얼마나 자주 생겼는가**다. 첫 번째 질문에는 이번 연구의 그림이 도움이 된다. 두 번째 질문에 답하려면 시도별 기록이 더 필요하다. 실제 대응의 효과까지 보려면 대응이 가능한 조건에서 얻은 결과도 함께 있어야 한다. (출처: [연구진이 제시한 후속 연구 과제](https://www.anthropic.com/research/cyber-toolkits))
