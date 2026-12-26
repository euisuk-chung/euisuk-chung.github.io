---
type: "Blog Post"
title: "[OpenAI][Release] (16.04.27) 강화학습 알고리즘을 같은 환경에서 비교하는 법"
description: "OpenAI Gym의 2016년 인터페이스를 따라가며 최종 보상과 학습에 필요한 경험을 따로 비교하는 방법을 살펴봅니다."
date: "2016-04-27"
tags:
  - "OpenAI"
resource: "https://openai.com/index/openai-gym-beta/"
generated:
  by: "process:openai-research"
  at: "2026-12-26T23:09:42+09:00"
sources:
  - id: "7k5qM5VW5omioM65Nfk3jx"
    resource: "https://openai.com/index/openai-gym-beta/"
    title: "OpenAI Gym Beta"
    last_modified: "2026-12-18T15:56:37.067Z"
  - id: "arXiv:1606.01540v1"
    resource: "https://arxiv.org/abs/1606.01540v1"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-openai-gym-beta/cover.jpg"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/eYK6h3l3Ia4"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=eYK6h3l3Ia4">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

두 에이전트가 수레 위의 막대를 똑같이 오래 세워 뒀다고 해보겠습니다. 한쪽은 연습을 조금만 하고도 균형을 잡았고, 다른 쪽은 그보다 훨씬 많은 시행착오를 거쳤습니다. 마지막 시범 영상만 보고 두 알고리즘의 성능이 같다고 해도 될까요?

2016년 4월 27일 OpenAI가 공개한 Gym 베타에는 아타리 게임과 로봇 시뮬레이션처럼 서로 다른 환경에서 강화학습 알고리즘을 시험하고 결과를 공유하는 기능이 있었습니다. 같은 해 6월에 나온 논문을 함께 읽어 보면, 당시 연구진이 서로 다른 실험에서 무엇을 맞추려고 했는지 알 수 있습니다. (출처: [OpenAI Gym 베타 발표](https://openai.com/index/openai-gym-beta/) · [OpenAI Gym 논문](https://arxiv.org/abs/1606.01540v1))

## 수레를 밀어 보면 어떤 값이 돌아올까

CartPole에서는 막대가 기울어지는 모습을 보고 수레를 어느 쪽으로 밀지 고릅니다. 에이전트가 왼쪽으로 밀겠다고 결정했다고 해서 막대가 얼마나 움직일지까지 알아야 하는 건 아닙니다. 수레와 막대의 다음 상태는 환경이 계산합니다.

아래는 논문 2절의 예를 반복문으로 정리한 의사코드입니다. 당시 인터페이스를 설명하기 위해 2016년의 반환값을 그대로 뒀습니다. (출처: [논문 2절 상호작용 예시](https://arxiv.org/pdf/1606.01540v1#page=2))

```python
observation = env.reset()
episode_return = 0
while True:
    action = agent.act(observation)
    observation, reward, done, info = env.step(action)
    episode_return += reward
    if done:
        break
```

처음 받는 값은 관측입니다. 행동을 하나 정하면 다음 관측과 방금 한 행동에 대한 보상, 에피소드가 끝났는지 알려 주는 값, 부가 정보가 돌아옵니다. 코드에서 보상을 계속 더한 이유는 한 번 밀었을 때의 보상과 한 판 전체에서 얻은 보상을 구분하기 위해서입니다.

여기서 학습 코드는 어디에 넣어야 할까요? 한 번 행동할 때마다 바로 업데이트하는 방법도 있고, 여러 번 행동한 기록을 모아 한꺼번에 업데이트하는 방법도 있습니다. Gym은 환경을 호출하는 방법을 통일하고, 언제 학습할지는 알고리즘을 만드는 쪽에 맡겼습니다. 그래서 같은 환경에 두 방식을 번갈아 연결할 수 있었습니다. (출처: [논문 3절 설계 원칙](https://arxiv.org/pdf/1606.01540v1#page=2))

## 평균 보상이 같아도 학습 곡선은 다릅니다

아래는 비교 방법을 설명하기 위해 만든 숫자입니다. 두 에이전트 모두 같은 조건에서 평가했고, 목표 평균 보상은 150이라고 가정합니다.

| 평가 시점 | A의 평균 보상 | B의 평균 보상 |
| --- | ---: | ---: |
| 50회 연습 후 | 110 | 60 |
| 100회 연습 후 | 160 | 110 |
| 200회 연습 후 | 180 | 180 |

![A와 B가 각각 100회와 200회 평가에서 목표 보상에 도달하는 가상 학습 곡선]({{ '/img/reviews/2016/openai-research-openai-gym-beta/figure.png' | relative_url }})

목표 보상을 처음 확인한 평가 시점은 A가 100회, B가 200회다. 점 사이의 선은 읽기 쉽게 이은 것이며 수치는 설명용이다. (출처: [Gym 논문 3절의 평가 기준](https://arxiv.org/pdf/1606.01540v1#page=2))
{: .caption}

마지막 행만 보면 두 모델 모두 180입니다. 그런데 목표를 넘긴 첫 **평가 시점**은 A가 100회, B가 200회입니다. 중간 기록이 없으니 A가 100번째에 처음으로 목표를 넘겼다고 단정할 수는 없습니다. 평가 간격을 바꾸면 처음 확인한 시점도 바뀝니다.

논문은 학습을 마친 후의 에피소드당 평균 보상과, 일정 수준에 도달하기까지 필요한 경험의 양을 구분합니다. 후자를 표본 복잡도라고 부릅니다. 목표 평균 보상을 정하는 예로 충분히 오래 학습한 에이전트가 달성할 수 있는 최고 성능의 90%를 들었습니다. 모든 환경에 고정한 기준은 아니었습니다. (출처: [논문 3절 표본 복잡도](https://arxiv.org/pdf/1606.01540v1#page=2))

## 환경 이름 뒤에 버전을 붙인 이유

막대가 넘어졌다고 판정하는 조건을 조금만 바꿔도 한 판의 길이가 달라질 수 있습니다. 알고리즘을 그대로 놔둬도 점수가 바뀌겠죠. 당시 Gym은 환경의 동작을 바꿀 때 버전 번호도 올리는 방식을 택했습니다. 비교할 때는 CartPole이라는 이름만 적으면 어떤 조건에서 나온 점수인지 확인하기 어렵습니다. (출처: [논문 3절 환경 버전 관리](https://arxiv.org/pdf/1606.01540v1#page=2))

당시 Monitor는 환경에서 한 행동과 초기화 호출을 기록했고, 주기적으로 영상을 남길 수도 있었습니다. 학습 곡선에서 보상이 갑자기 올라간 구간을 찾은 뒤, 해당 시점의 영상을 보며 어떤 동작을 익혔는지 살필 수 있는 구성입니다. (출처: [논문 3절 Monitor](https://arxiv.org/pdf/1606.01540v1#page=3))

오늘 이 비교를 다시 한다면 환경 이름과 버전, 보상을 평균 낸 구간, 평가 주기부터 기록하겠습니다. 막대를 오래 세우는 에이전트는 한 판에서 더 많이 행동하니 에피소드 수가 같아도 경험한 상태의 수는 달라집니다. 에피소드 수 옆에 환경과 상호작용한 총횟수를 같이 적어 두면, 처음의 두 에이전트가 같은 수준에 이르기까지 얼마만큼 연습했는지 더 정확히 비교할 수 있습니다.
