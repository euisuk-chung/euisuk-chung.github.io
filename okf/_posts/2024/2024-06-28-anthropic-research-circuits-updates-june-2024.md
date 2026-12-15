---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.06.28) 복원 오차가 줄면 AI 내부도 더 잘 보일까?"
description: "Anthropic의 2024년 6월 Circuits 연구 노트에서 세 가지 sparse autoencoder의 복원 오차와 활성 빈도, 사람이 매긴 해석 점수를 비교한다."
date: "2024-06-28"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/circuits-updates-june-2024"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T16:10:28+09:00"
sources:
  - id: "article-28f89ae7-180b-45ce-8e70-bf91eab44388"
    resource: "https://www.anthropic.com/research/circuits-updates-june-2024"
    title: "Circuits Updates – June 2024"
    last_modified: "2026-10-20T15:26:12Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-june/cover.jpg"
---

같은 곡을 두 사람이 듣고 악보로 옮겼다고 하자. 둘 다 같은 음을 적었는데 한 사람은 작은 소리까지 제대로 살렸다. 이 악보대로 연주하면 원곡에 더 가깝게 들릴 것이다. 그렇다고 두 번째 사람이 첫 번째 사람보다 악기를 더 잘 구분했다고 볼 수 있을까?

Anthropic의 2024년 6월 Circuits 연구 노트를 읽다가 비슷한 질문이 떠올랐다. 모델의 내부 신호를 더 정확하게 복원해도 그 신호를 구성하는 요소를 더 잘 구분해 냈는지는 따로 확인해야 한다. 연구팀은 이번 결과를 연구실 회의에서 공유하는 예비 실험 정도로 읽어 달라고 당부했다. (출처: [Anthropic의 연구 노트 소개](https://www.anthropic.com/research/circuits-updates-june-2024) · [6월 연구 노트의 Future Work](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))

## 같은 음을 조금 더 크게 연주했을 뿐이라면

[앞서 살펴본 sparse autoencoder(SAE)]({{site.baseurl}}/2024/06/13/anthropic-research-engineering-challenges-interpretability/)는 언어 모델 내부의 활성값을 몇 가지 패턴의 조합으로 복원한다. 여기서 패턴 하나를 feature라고 하자. SAE를 비교할 때 연구진은 두 숫자를 함께 본다. (출처: [L0와 MSE 비교](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))

| 지표 | 무엇을 재나 | 비교할 때 던질 질문 |
| --- | --- | --- |
| L0 | 입력 하나에서 활성화되는 feature의 평균 개수 | 몇 개를 써서 복원했나? |
| MSE | 원래 값과 복원값의 차이를 제곱한 뒤 구한 평균 | 원래 신호를 얼마나 가깝게 복원했나? |

기본 SAE는 너무 많은 feature를 쓰지 않도록 활성값의 절댓값 합에 페널티를 준다. 이 L1 페널티 때문에 필요한 feature의 크기까지 작게 추정하는 현상을 *shrinkage*라고 한다. (출처: [Gated SAE 논문](https://arxiv.org/abs/2404.16014v1))

숫자 하나를 복원하는 예를 들어 보자. 원래 값은 5인데 3으로 복원하면 제곱 오차가 4다. 같은 feature를 그대로 쓰면서 크기만 고쳐 5로 복원하면 오차는 0이 된다. 악보에서 음은 손대지 않고 셈여림만 고친 경우다. **오차가 줄어든 이유가 새로운 패턴을 발견했기 때문인지, 이미 찾은 패턴의 크기를 더 잘 맞췄기 때문인지**는 이 숫자만 봐서는 알 수 없다.

## 어떤 패턴을 쓸지와 얼마나 쓸지를 나누기

Gated SAE는 어떤 feature를 사용할지 정하는 일과 그 크기를 추정하는 일을 분리한다. 이렇게 하면 사용 여부를 정하는 쪽에 L1 페널티를 걸 수 있다. TopK SAE는 활성값이 큰 K개를 남긴다. 한 번에 쓸 개수를 직접 지정하는 셈이다. (출처: [Gated SAE의 설계](https://arxiv.org/abs/2404.16014v1) · [TopK의 학습 방식](https://arxiv.org/html/2406.04093v1))

6월 노트의 첫 그래프에서 가로축은 L0, 세로축은 MSE다. 비슷한 수의 feature를 쓸 때 TopK와 Gated의 점들이 기본 SAE보다 아래에 있다. 두 방식 모두 기본 방식보다 적은 오차로 복원했고 둘 사이의 차이는 상대적으로 작았다. 그래프는 각 방식을 얼마나 잘 조정했는지에 따라서도 달라진다. 연구진은 두 새 방식의 학습 설정은 기본 방식만큼 많이 다듬지 못했다고 적었다. (출처: [L0/MSE Results 원본 그래프와 실험 설정](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))

## 입력 하나에 몇 개가 켜지는지와 한 개가 얼마나 자주 켜지는지

가령 토큰이 100개인 문장에서 매번 feature 두 개가 활성화됐다고 하자. 매번 같은 두 개만 켜져도, 매번 다른 두 개가 켜져도 L0는 2다. 이번에는 특정 feature 하나를 고정하고 100개 토큰 중 몇 개에서 켜졌는지 세어 보자. 이 비율이 연구 노트에서 말하는 활성 빈도(density)다.

![TopK 두 설정과 Gated 및 기본 SAE의 평균 활성 개수와 활성 빈도 기준별 feature 수 비교]({{site.baseurl}}/img/reviews/2024/anthropic-research-june/density.png)

왼쪽은 학습 방식과 L0, 오른쪽 두 열은 각각 1%와 0.1%를 초과해 활성화된 feature 수다. (출처: [Density 원본 표](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))
{: .caption}

아래 두 줄에 주목해 보자. Gated와 기본 SAE의 L0는 각각 37과 38로 가깝다. 그런데 전체 토큰의 0.1%보다 자주 켜지는 feature는 Gated가 4,998개, 기본 방식이 360개다. 기준을 1% 초과로 올리면 Gated는 8개, 기본 방식은 13개다. 어느 쪽에 자주 켜지는 feature가 많으냐는 질문은 기준을 어디에 두느냐에 따라 답이 뒤집힌다. (출처: [활성 빈도별 집계](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))

자주 켜지는 것 자체가 문제일까? 연구팀이 K를 20으로 설정한 실험을 따로 살펴보니 문서 끝을 알리는 토큰이나 바로 뒤의 문맥에 반응하는 feature가 있었다. 반면 K를 100으로 둔 실험에서는 토큰 열 개 중 하나보다도 자주 켜지면서 해석하기 어려운 feature가 수십 개 나왔다. 같은 TopK라도 K를 얼마로 뒀는지 확인해야 한다. (출처: [높은 빈도로 활성화된 사례 분석](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))

## 학습 방식을 가리고 100개를 채점했다

어느 방식으로 얻은 feature인지 가린 채 활성화된 문맥을 읽으면 어떨까? 평가자는 반응이 특히 강했던 예시와 활성값 구간별 예시를 받았다. 반응이 아주 약한 구간은 방식마다 모양이 달라서 어느 방식인지 짐작할 수 있었다. 연구팀이 그 구간을 제외한 이유다. (출처: [Blinded evaluations](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))

![강한 반응과 중간 반응에서 보이는 일관성, 패턴의 복잡도를 따로 평가한 세 항목]({{site.baseurl}}/img/reviews/2024/anthropic-research-june/blind.png)

연구진이 feature 100개에 적용한 평가표를 질문 세 개로 정리했다. (출처: [수동 평가 기준과 결과 그래프](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))
{: .caption}

예를 들어 여는 괄호 하나에만 반응하는 feature라면 설명은 간단하고 일관성은 높을 수 있다. 여러 언어에서 같은 뜻의 단어에 반응하는 feature라면 설명할 내용이 조금 더 많아진다. 그래서 패턴이 얼마나 일관적인지와 얼마나 복잡한지를 따로 평가했다. 이 규모의 수동 평가에서는 방식에 따른 뚜렷한 차이를 구분하지 못했다. 가장 약한 반응까지 포함해 세 방식의 품질이 같다고 단정하기는 어렵다. (출처: [복잡도 기준과 평가 범위](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))

## 설명을 읽고 반응을 예측할 수도 있을까

자동 평가 도구 Clerp는 모델이 쓴 feature 설명을 토대로 활성값을 예측하고 실제 값과 얼마나 비슷하게 움직이는지 피어슨 상관계수로 잰다. 각 설정에서 200~250개를 평가했다. (출처: [Clerp 실험](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))

![TopK 20의 평균 상관계수는 0.4439, 기본 방식 계수 5와 10은 각각 0.3577과 0.4342, Gated 계수 5는 0.4390이다]({{site.baseurl}}/img/reviews/2024/anthropic-research-june/clerp.png)

원문 자동 평가 그래프의 평균 상관계수를 설정별로 다시 그렸다. (출처: [Clerp 원본 그래프](https://transformer-circuits.pub/2024/june-update/index.html#topk-gated-comparison))
{: .caption}

TopK의 0.4439를 보고 기본 방식보다 얼마나 좋아졌다고 말할 수 있을까? 비교 대상으로 L1 계수가 5인 모델을 고르면 차이는 0.0862다. 계수가 10인 모델을 고르면 0.0097이다. 두 차이 모두 같은 그래프에서 계산한 값이다. 무엇을 기준으로 삼았는지 빼고 최고점만 남기면 복원 오차에서 보였던 차이가 해석 평가에도 그대로 나타난 것처럼 읽힐 수 있다.

## 파리의 대륙만 바꿀 수 있을까

연구 노트 후반부에서 소개한 외부 연구 RAVEL은 조금 다른 방식으로 묻는다. 모델이 파리와 관련해 알고 있는 정보 중 대륙에 해당하는 부분만 도쿄의 것으로 바꿔 본다. 대륙을 물으면 아시아라고 답하면서도 파리에서 쓰는 언어를 물으면 여전히 프랑스어라고 답하는지 보는 식이다. 대륙과 언어를 얼마나 잘 분리해 냈는지 확인하려는 예다. 앞서 비교한 세 SAE가 이 시험을 통과했다는 뜻은 아니다. (출처: [연구 노트의 RAVEL 소개](https://transformer-circuits.pub/2024/june-update/index.html#evals))

요일이나 달처럼 순환하는 개념을 2차원 공간에서 살펴본 외부 연구도 함께 소개된다. 이런 사례를 보면 악보의 어떤 음 하나에 이름을 붙이는 데서 그치지 않고 음들이 서로 어떤 관계를 맺고 있는지까지 궁금해진다. 복원 오차가 줄었다는 결과 다음에 물어볼 질문도 그쪽에 가깝다. 찾아낸 feature를 가지고 모델이 왜 그런 답을 했는지 어디까지 설명할 수 있을까? (출처: [다차원 표현 사례](https://transformer-circuits.pub/2024/june-update/index.html#multidimensional-features) · [Anthropic Research 원문](https://www.anthropic.com/research/circuits-updates-june-2024))
