---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.03.08) 상관계수는 0.82인데 그래프는 왜 다를까?"
description: "앤스컴의 네 데이터셋과 Anthropic의 희소 오토인코더 실험을 통해 지표가 좋아졌는데도 개별 특징을 해석하기 어려워진 이유를 살펴본다."
date: "2024-03-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/transformer-circuits"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T06:18:57+09:00"
sources:
  - id: "article-0bec4437-dbd2-44c4-8a67-9b5e22d7b507"
    resource: "https://www.anthropic.com/research/transformer-circuits"
    title: "Reflections on qualitative research"
    last_modified: "2026-10-20T15:26:02Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-qualitative/cover.jpg"
---

데이터 11쌍으로 피어슨 상관계수를 구했더니 0.82가 나왔다. 그런데 점 하나를 빼자 상관계수를 아예 계산할 수 없게 됐다. 어떤 점을 뺐길래 이런 일이 생겼을까? (출처: [앤스컴 데이터셋](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/anscombe.html))

크리스 올라와 애덤 저민은 모델 내부를 연구할 때 통계량을 어디까지 믿을 수 있는지 묻는다. 두 사람이 쓴 에세이에는 실제로 연구팀이 꽤 유망해 보이던 실험을 접은 이야기가 나온다. 그 사연을 이해하려면 먼저 점 11개를 직접 그려 보는 게 좋다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/transformer-circuits) · [에세이 본문](https://transformer-circuits.pub/2024/qualitative-essay/index.html#summary-stats))

## 점 하나를 빼면 무슨 일이 생길까

통계학자 프랜시스 앤스컴이 만든 데이터셋 네 개를 R에 수록된 값으로 다시 계산했다. 네 묶음 모두 가로축 x의 평균은 9, 세로축 y의 평균은 소수 둘째 자리까지 반올림하면 7.50이다. 피어슨 상관계수도 같은 자리에서 반올림하면 모두 0.82다. 각 묶음에 최소제곱법으로 직선을 그으면 기울기까지 약 0.50으로 일치한다. (출처: [R의 anscombe 데이터 설명](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/anscombe.html) · [계산에 쓴 CSV](https://raw.githubusercontent.com/vincentarelbundock/Rdatasets/master/csv/datasets/anscombe.csv))

![같은 축에 그린 네 산점도에서 직선 주변의 산포와 곡선, 멀리 떨어진 점의 차이]({{site.baseurl}}/img/reviews/2024/anthropic-research-qualitative/quartet.png)

왼쪽부터 앤스컴의 네 데이터셋을 같은 축에 다시 그렸다. 선은 각 묶음의 회귀직선이다. (출처: [에세이의 산점도](https://transformer-circuits.pub/2024/qualitative-essay/index.html#summary-stats) · [R 데이터](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/anscombe.html))
{: .caption}

첫 번째 그림에서는 점들이 직선 양옆에 흩어져 있다. 두 번째에서는 x가 11 부근을 지나면서 y가 오히려 내려간다. 세 번째는 거의 한 줄로 늘어선 점들 가운데 (13, 12.74) 하나만 유독 높다. 같은 직선을 따라 오른쪽으로 갈수록 y가 커진다고 설명하면 두 번째 그림에서 방향이 뒤집히는 구간을 놓친다. (출처: [앤스컴의 네 산점도](https://transformer-circuits.pub/2024/qualitative-essay/index.html#summary-stats))

첫 질문의 답은 네 번째 그림 오른쪽 위에 있다. x가 19인 점을 빼면 남은 열 점의 x는 모두 8이다. 피어슨 상관계수는 두 변수의 공분산을 각 변수의 표준편차를 곱한 값으로 나눠 구한다. x의 표준편차가 0이면 분모도 0이다. 그래서 이때 상관계수는 0이 아니라 **정의되지 않는다**. (출처: [R 데이터로 직접 계산](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/anscombe.html))

![네 번째 묶음에서 x가 19인 점을 제외하자 x가 8인 열 점만 남은 모습]({{site.baseurl}}/img/reviews/2024/anthropic-research-qualitative/leverage.png)

같은 자료에서 오른쪽 끝 한 점이 계산에 미치는 영향을 비교했다. 오른쪽 그림에도 y의 변동은 남아 있다. (출처: [R 데이터로 재구성](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/anscombe.html))
{: .caption}

## 성능을 더 잘 복원했는데 연구를 멈춘 이유

언어 모델에서도 무엇을 요약하느냐에 따라 중요한 차이가 가려진다. Anthropic 연구팀은 희소 오토인코더(SAE)로 모델 내부의 활성값을 소수의 특징(feature)으로 분해한 뒤 다시 복원했다. 예를 들어 어떤 특징이 강하게 켜진 문장들을 모아 읽으면 그 특징이 무엇에 반응하는지 추측할 수 있다. 이때 한 입력에서 켜진 특징의 수(L0)와, 복원한 활성값을 모델에 넣었을 때 원래의 예측 성능을 얼마나 되찾는지(loss recovered)가 유용한 지표다. (출처: [2월 연구 노트](https://transformer-circuits.pub/2024/feb-update/index.html#dict-learning-tanh) · [에세이의 실험 해설](https://transformer-circuits.pub/2024/qualitative-essay/index.html#summary-stats))

기존 L1 페널티는 불필요한 특징을 끄는 데 도움이 되지만 이미 강하게 켜진 특징의 활성값도 줄인다. 연구팀은 이 현상(shrinkage)이 복원을 방해할 수 있다고 봤다. 그래서 활성값이 작을 때는 L1처럼 작동하고, 커지면 기울기가 0에 가까워지는 tanh 함수를 써 봤다. 강한 신호를 더 줄일 유인이 작아진다. (출처: [tanh 페널티의 설계](https://transformer-circuits.pub/2024/feb-update/index.html#dict-learning-tanh))

실제로 비슷한 수의 특징을 쓰고도 모델의 예측 성능을 더 잘 복원할 수 있었다. 그런데 연구팀이 개별 특징을 들여다보자 의미를 해석하기가 훨씬 어려웠다. 입력을 가리지 않고 자주 켜지는 특징이 늘었고, 가장 빈도가 높은 특징은 전체 입력의 10% 넘게 등장했다. 이 수치가 가리키는 건 **특정 특징이 켜진 입력의 비율**이다. (출처: [연구팀의 관찰과 후속 실험](https://transformer-circuits.pub/2024/feb-update/index.html#dict-learning-tanh))

![입력마다 특징 하나가 켜지지만 오른쪽 표에서는 같은 특징에 네 번이 몰리는 예시]({{site.baseurl}}/img/reviews/2024/anthropic-research-qualitative/matrix.png)

설명용으로 만든 가상 사례다. 두 표 모두 한 행에 점이 하나씩 있지만 첫 열의 점은 왼쪽에 하나, 오른쪽에 네 개다. (출처: [빈도 개념을 참고한 연구 노트](https://transformer-circuits.pub/2024/feb-update/index.html#dict-learning-tanh))
{: .caption}

왼쪽 표의 첫 특징은 여섯 입력 중 한 번, 오른쪽에서는 여섯 번 중 네 번 켜졌다. 행별 개수를 평균 내면 양쪽 모두 1이다. 특징별로 열을 따라 세어야 쏠림이 보인다. 실제 실험에서 연구팀은 페널티의 계수와 오토인코더 구조를 바꿔 봤지만 이 문제를 해결하지 못했다. 왜 tanh를 쓰면 빈도가 높은 특징이 늘어나는지는 여전히 설명이 부족하다고 적었다. (출처: [2월 연구 노트의 결론](https://transformer-circuits.pub/2024/feb-update/index.html#dict-learning-tanh))

## 눈으로 확인한 패턴은 얼마나 믿을 만할까

두 저자는 초기 연구에서 관찰의 역할을 강조한다. 후보 가설이 몇 개로 좁혀졌다면 예측이 서로 갈리는 지점을 측정할 수 있다. 반면 모델을 특징이라는 단위로 나눠 이해하는 게 적절한지부터 논쟁 중이라면, 몇 가지 가설만 비교하다가 처음부터 후보에 넣지 않은 설명을 놓칠 수 있다. (출처: [가설의 범위에 관한 논의](https://transformer-circuits.pub/2024/qualitative-essay/index.html#constrained-hypothesis))

그렇다고 선명한 그림을 얻는 순간 설명까지 끝나는 건 아니다. 두 저자는 우연한 잡음으로 보기 어려울 만큼 정교한 패턴을 발견하는 일을 ‘signal of structure’라고 부른다. 여기서 한 가지 더 따져야 한다. **무엇이 그 패턴을 만들었을까?** 일부 saliency map은 모델의 판단에 영향을 준 영역을 시각화하려고 만든 그림인데도 원본 이미지의 윤곽을 그대로 보여 줄 수 있다. 윤곽만으로는 모델이 그 경계를 근거로 판단했는지 알기 어렵다. (출처: [패턴의 출처를 구분하는 법](https://transformer-circuits.pub/2024/qualitative-essay/index.html#signal-of-structure) · [시각화의 함정](https://transformer-circuits.pub/2024/qualitative-essay/index.html#classical-signal))

다음에 SAE 실험에서 성능이 올랐다는 결과를 보면 먼저 두 모델에서 같은 수의 특징을 쓰는 조건을 골라 보자. 그다음 자주 켜지는 특징부터 실제 입력을 펼쳐 놓고, 처음 세운 설명이 들어맞지 않는 사례를 찾아보자. 앤스컴의 네 번째 산점도에서 오른쪽 끝 점을 빼 본 것처럼, 내 결론이 어디에 기대고 있는지 확인할 수 있다. (출처: [정성적 연구의 한계](https://transformer-circuits.pub/2024/qualitative-essay/index.html#success-failure) · [SAE 실험 기록](https://transformer-circuits.pub/2024/feb-update/index.html#dict-learning-tanh))
