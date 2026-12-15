---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.06.13) AI 해석 연구에서 100TB를 어떻게 섞을까?"
description: "Anthropic이 모델의 활성값을 섞고 1억 토큰에서 feature별 사례를 찾을 때 데이터를 어떻게 나눠 읽었는지 살펴본다."
date: "2024-06-13"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/engineering-challenges-interpretability"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T14:23:47+09:00"
sources:
  - id: "article-7cfb9aa0-ce71-4af7-b938-72b99759a7fe"
    resource: "https://www.anthropic.com/research/engineering-challenges-interpretability"
    title: "The engineering challenges of scaling interpretability"
    last_modified: "2026-10-09T02:48:03Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-engineering/cover.jpg"
---

100TB짜리 데이터를 섞는 일을 네 대의 컴퓨터에 맡겼다. 한 대에 25TB씩 맡겼으니 네 대가 읽은 양을 합치면 100TB일 것 같다. 그런데 각자 100TB씩 읽었다. 어디서 계산이 꼬였을까?

답은 **25TB가 입력인지 출력인지**에 있다. 네 대라는 숫자는 설명을 위해 정했다. Anthropic이 초기에 썼던 방법대로라면 각자 맡은 출력 25TB에 어떤 데이터가 들어갈지 알아내려고 원본 전체를 읽어야 했다. (출처: [초기 셔플 구현](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-1-distributed-shuffle))

## AI를 해석하는 데 왜 셔플이 필요할까

[Claude 3 Sonnet의 내부를 살펴본 연구]({{site.baseurl}}/2024/05/21/anthropic-research-mapping-mind-language-model/)에서는 여러 뉴런의 활동에서 특정 개념과 관련된 패턴을 찾았다. 이런 패턴을 feature라고 부른다. 예를 들어 금문교 사진과 금문교를 언급한 문장에 공통으로 반응하는 패턴이 있다. (출처: [Scaling Monosemanticity](https://transformer-circuits.pub/2024/scaling-monosemanticity/))

이때 쓰는 도구가 sparse autoencoder(SAE)다. 모델이 입력을 처리할 때 생기는 활성값을 받아 소수의 feature 조합으로 원래 값을 복원하도록 학습한다. 학습 데이터를 원래 순서대로 넣으면 순서 때문에 우연히 생긴 패턴까지 배울 수 있다. 그래서 훈련에 앞서 활성값을 섞는다. (출처: [SAE 학습 방법](https://transformer-circuits.pub/2023/monosemantic-features/index.html) · [활성값을 섞는 이유](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-1-distributed-shuffle))

처음에는 GPU 한 장에 데이터가 다 들어갔다. 2023년 연구를 진행할 무렵에는 한 건에 1KB인 데이터가 1,000억 건, 약 100TB로 늘었다. 셔플에 걸리는 시간도 몇 시간에서 며칠로 길어졌다. 이 100TB는 당시의 학습 데이터 규모다. 뒤에 나오는 1억 토큰은 시각화에 쓴 데이터다. (출처: [실험 규모의 변화](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-1-distributed-shuffle) · [시각화 대상](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-2-feature-visualization-pipeline))

![출력만 네 조각으로 나누면 네 작업이 각각 100TB를 읽지만 입력까지 나누면 첫 단계에서 각각 25TB를 읽는다]({{site.baseurl}}/img/reviews/2024/anthropic-research-engineering/reads.png)

작업 네 개를 가정하고 첫 단계에서 읽도록 요청한 데이터양을 합산했다. (출처: [두 가지 셔플 방식](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-1-distributed-shuffle))
{: .caption}

초기 구현은 먼저 전체 데이터의 새 순서를 정한다. 첫 번째 작업은 새 순서에서 앞쪽 4분의 1을 맡는다. 그 범위에 들어갈 데이터는 원본의 처음에도 끝에도 있을 수 있다. 그래서 원본을 처음부터 끝까지 훑으면서 자기 몫만 쓴다. 나머지 세 작업도 같은 일을 하니 총 400TB를 읽는다. 한 번에 400TB의 메모리가 필요하다는 뜻은 아니다.

## 카드 열두 장을 세 사람에게 나눠 주면

연구팀은 Jane Street가 소개한 방법을 여러 단계로 확장했다. 이번에는 **처음 읽을 때부터 입력을 나눈다.** 작은 예로 직접 따라가 보자. (출처: [Jane Street의 대용량 셔플](https://blog.janestreet.com/how-to-shuffle-a-big-dataset/) · [Anthropic의 다단계 구현](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-1-distributed-shuffle))

1. A, B, C가 카드 네 장씩을 받는다. 각자 가진 네 장만 섞는다.
2. 각자 앞의 두 장을 1번 봉투에, 나머지 두 장을 2번 봉투에 넣는다.
3. 세 사람의 1번 봉투를 모두 열면 카드 여섯 장이 나온다. 이 여섯 장을 다시 섞는다. 2번 봉투도 마찬가지다.

![A와 B와 C의 첫 번째 파일을 모아 여섯 장을 만들고 두 번째 파일도 같은 방식으로 여섯 장을 만든다]({{site.baseurl}}/img/reviews/2024/anthropic-research-engineering/mix.png)

왼쪽은 각자 받은 카드, 가운데는 섞어서 나눈 파일, 오른쪽은 다음에 섞을 두 묶음이다. (출처: [파일을 나누고 다시 모으는 단계](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-1-distributed-shuffle))
{: .caption}

왜 마지막에 한 번 더 섞을까? 1번 봉투를 A, B, C 순서로 열어 그냥 이어 붙이면 처음 두 장은 반드시 A에게서 온다. 각자 처음에 열심히 섞었어도 어느 묶음에서 왔는지가 순서에 남는다. 다시 섞어야 할 여섯 장이 메모리에 안 들어가면 나누고 모으는 단계를 반복한다.

원문은 작업 하나가 100GB를 메모리에 올려 1GB 파일 100개로 나눠 쓰는 예를 든다. 이 조건에서 처리할 수 있는 전체 크기는 한 단계면 100GB, 두 단계면 10TB, 세 단계면 1PB다. 따라서 100TB는 이 예의 세 단계 범위에 들어간다. 다음 단계에서 파일을 다시 읽고 쓰는 비용이 있으니 앞 표의 400과 100만 보고 전체 실행 속도가 네 배 빨라졌다고 결론 내릴 수는 없다. (출처: [단계별 용량 예시](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-1-distributed-shuffle))

## 1억 토큰에서 찾은 예시의 앞뒤까지 보려면

[Feature Browser](https://transformer-circuits.pub/2023/monosemantic-features/vis/a1.html)에서 특정 feature가 어떤 문맥에서 반응하는지 살펴볼 수 있다. 이런 화면을 만들려면 두 가지 정보가 필요하다. 우선 어떤 토큰을 보여 줄지 골라야 한다. 그다음 선택한 토큰의 앞뒤에서 반응이 어떻게 달라지는지 계산해야 한다. (출처: [시각화 파이프라인](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-2-feature-visualization-pipeline))

첫 단계에서는 데이터와 feature를 모두 나눠 맡는다. 각 작업은 자신이 맡은 구간에서 feature마다 반응이 가장 강한 토큰 K개와 반응이 있었던 토큰 중 무작위로 뽑은 10K개를 후보로 남긴다. 다음 작업은 이를 feature별로 모은다. 강한 반응만 보여 주면 평소에 어떤 문맥에서 약하게 반응하는지 놓치기 쉽다. (출처: [상위 사례와 무작위 표본 수집](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-2-feature-visualization-pipeline))

가령 두 구간에서 상위 두 개씩 남겼다고 하자. 첫 구간은 9점과 8점, 둘째 구간은 7점과 6점이다. 전체 상위 두 개는 모두 첫 구간에서 나온다. 구간마다 하나씩만 가져왔다면 8점을 놓쳤을 것이다. 반대로 각 구간의 3위는 이미 같은 구간 안에 더 높은 값이 두 개 있으니 전체 2위 안에 들 수 없다. 이게 구간별 상위 K개만 모아도 전체 상위 K개를 찾을 수 있는 이유다.

![고른 사례의 위치를 토대로 데이터 구간별로 활성값을 읽어 feature 그룹별 파일에 저장한 뒤 주변 토큰의 반응을 계산한다]({{site.baseurl}}/img/reviews/2024/anthropic-research-engineering/context.png)

예시를 고른 다음 주변 토큰의 반응을 계산할 때까지 작업을 어떤 기준으로 나누는지 그렸다. (출처: [주변 토큰의 활성값 처리](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-2-feature-visualization-pipeline))
{: .caption}

예시의 위치를 알아냈다고 읽는 문제까지 해결되지는 않는다. 한 feature가 반응한 위치가 데이터 전체에 흩어져 있기 때문이다. 연구팀은 S3에 저장해 둔 활성값을 데이터 구간별로 읽고, 필요한 부분만 feature 그룹별 파일에 따로 썼다. 그러면 다음 작업은 자기 그룹의 파일만 열어 주변 토큰의 반응을 계산할 수 있다. (출처: [데이터 구간별 처리를 추가한 이유](https://www.anthropic.com/research/engineering-challenges-interpretability#engineering-problem-2-feature-visualization-pipeline))

두 사례 모두 중간에 파일을 한 번 더 쓴다. 셔플에서는 같은 번호의 조각을 모아 읽고, 시각화에서는 같은 feature 그룹에 필요한 값을 모아 읽는다. 다음 작업이 읽을 단위에 맞게 미리 나눠 둔 셈이다. 연구팀은 SAE가 잘 작동할지 확신이 없던 시기에는 빨리 실험할 수 있는 구현을 택했고, 결과가 쌓이면서 더 큰 실험을 위한 인프라에 투자했다고 한다. 처음의 400TB 계산을 다시 보면, 언제 구현을 바꿔야 할지 판단하는 데도 쓸 만한 숫자다. (출처: [연구와 인프라 투자 시점](https://www.anthropic.com/research/engineering-challenges-interpretability#what-were-looking-for) · [Anthropic Research 원문](https://www.anthropic.com/research/engineering-challenges-interpretability))
