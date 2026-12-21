---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.11.06) 에이전트의 메모리에서 무엇을 남기고 무엇을 고칠까"
description: "작업 중 쓰는 기록과 세션 사이의 정리 과정이 에이전트의 판단에 어떻게 관여하는지 살펴봅니다."
date: "2026-11-06"
tags:
  - "Anthropic"
  - "AI Agent"
resource: "https://www.anthropic.com/research/components-of-agent-memory"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "ba3684bf-77fe-4b71-8830-ef97e9f4dc7a"
    resource: "https://www.anthropic.com/research/components-of-agent-memory"
    title: "The components of agent memory"
    last_modified: "2026-11-06T21:15:32Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-memory/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-components-of-agent-memory/"
---

동굴을 다 지나왔다는 메모를 읽고 다음 도시로 출발했다. 얼마 뒤 눈앞에 나타난 건 동굴에 오기 전 걸었던 길이었다. 앤스로픽이 포켓몬 레드에서 길을 찾게 한 Claude는 왜 같은 길로 세 번이나 돌아갔을까? (출처: [앤스로픽의 동굴 탐색 사례](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-correct-memory))

Claude는 길을 찾을 때 포켓몬센터를 기준으로 삼았다. 이 건물은 동굴 서쪽 입구에 있었다. 그런데 Claude의 메모에는 동쪽 출구에 있다고 적혀 있었다. 건물에서 나오자마자 동굴을 이미 통과했다고 판단한 이유다. 얼마 뒤 턱 아래로 떨어져 원래 길로 돌아갔을 때도 이동 도구에는 낙차가 보이지 않았다. Claude는 자신이 서쪽으로 너무 멀리 걸어갔다고 해석했다. 새로 본 장면에 맞춰 설명을 바꾸면서도 처음 쓴 메모는 계속 믿었다. (출처: [원문 그림 7과 본문](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-correct-memory))

## 다음 작업을 위한 메모는 일종의 예측이다

앤스로픽 엔지니어링 팀은 에이전트가 경험을 통해 얻은 정보 중 다음 세션에서 다시 읽을 수 있도록 남긴 내용을 메모리라고 부른다. 한 대화 안에서 앞서 나온 예시를 따라 하는 일이나, 대화가 길어져 앞부분을 요약하는 작업은 이 글에서 다루는 메모리의 범위에 들지 않는다. (출처: [앤스로픽 원문](https://www.anthropic.com/research/components-of-agent-memory) · [메모리의 정의](https://www.anthropic.com/research/components-of-agent-memory#memory-notes))

![작업 로그에서 사실을 확인하고 메모에 규칙을 남긴 뒤 시작할 때 목표와 파일 위치를 읽는 구조](/img/reviews/2026/anthropic-research-memory/layers.png)

그림 1. 작업을 마친 뒤 기록을 재검토하면 다음 세션에 가져갈 내용을 바꿀 수 있다. (출처: [원문 그림 1·2](https://www.anthropic.com/research/components-of-agent-memory#memory-notes))
{: .caption}

메모에 규칙 한 줄을 적는 순간 에이전트는 두 가지를 예상한다. 다음에도 비슷한 문제가 생길 것이고, 그때 이 규칙을 믿고 써도 될 것이라는 예상이다. 두 번째 예상이 얼마나 잘 맞는지 살펴보기 좋은 과제가 CL-Bench 1.0의 데이터베이스 문답이다. Claude가 데이터를 조회해 답을 내면 채점기가 정답을 알려 준다. 다음 질문은 새 세션에서 풀기 때문에 앞선 대화는 볼 수 없지만 메모 폴더의 파일은 읽을 수 있다. (출처: [CL-Bench 실험 설계](https://www.anthropic.com/research/components-of-agent-memory#memory-can-be-a-prediction-about-what-the-future-will-need))

Sonnet 4.6이 남긴 파일에는 답이 틀린 이유에 관한 추측이 여럿 있었다. 어느 추측이 맞는지 확인한 기록은 없었다. 반면 Opus 5는 대체로 어떤 규칙을 알아냈는지, 그 규칙이 맞다는 걸 어떻게 확인했는지, 이전 문제의 답과 주의할 함정까지 함께 남겼다. 다음 세션에 파일을 건네줬을 때 한쪽은 가설 검증부터 해야 하고 다른 쪽은 검증 과정을 확인한 뒤 규칙을 써 볼 수 있다. (출처: [원문 그림 3과 모델별 기록](https://www.anthropic.com/research/components-of-agent-memory#memory-can-be-a-prediction-about-what-the-future-will-need))

## 메모를 쓰는 법까지 정해 줘야 할까

Sonnet 4.6은 메모를 읽을 수 있어도 답을 내기 전에 파일을 열어 본 경우가 절반에 못 미쳤다. 연구진은 먼저 메모를 읽고 오답의 원인으로 생각한 가설을 직접 확인하라고 지시했다. 폴더만 열어 줬을 때 0.364였던 평균 보상이 0.641로 올랐다. 각 조건은 세 번씩 실행했고, 구체적으로 지시한 조건에서 실행 간 편차가 가장 컸다. (출처: [메모 사용 지시 실험](https://www.anthropic.com/research/components-of-agent-memory#steering-claude-to-write-memory))

![Sonnet 4.6의 평균 보상이 메모 없이 0.330, 메모만 주면 0.364, 읽기와 검증을 지시하면 0.641로 나타난 막대그래프](/img/reviews/2026/anthropic-research-memory/prompt.png)

그림 2. 막대는 세 번의 평균이다. 원문 왼쪽 패널에서 오차 막대는 실행 간 표준편차를 나타낸다. (출처: [원문 그림 5 왼쪽](https://www.anthropic.com/research/components-of-agent-memory#steering-claude-to-write-memory))
{: .caption}

기록할 대상을 좁히면 오히려 유용한 정보가 빠지기도 했다. Opus 5는 메모 없이 평균 0.564, 메모 폴더가 있다고만 알려 주면 0.828을 받았다. 이때 메모 덕분에 얻은 점수 차이는 0.264다. **실패한 일만 적으라고 하자 이 증가분이 0.234만큼 줄었다.** 원문 그림 5 오른쪽의 음수는 이렇게 두 조건에서 얻은 증가분을 다시 비교한 값이다. 모델도 지시 내용도 달라서 이 결과만으로 모든 모델에 지시를 적게 하는 편이 좋다고 말하기는 어렵다. (출처: [원문 그림 3](https://www.anthropic.com/research/components-of-agent-memory#memory-can-be-a-prediction-about-what-the-future-will-need) · [원문 그림 5 오른쪽](https://www.anthropic.com/research/components-of-agent-memory#steering-claude-to-write-memory))

## 화면을 보면 되는 정보와 다시 알아내야 하는 정보

포켓몬 레드에서 현재 위치와 소지금은 화면을 보면 알 수 있다. 그 값을 매번 파일에 옮겨 적으면 이동하거나 물건을 살 때마다 낡은 정보가 쌓인다. 반면 어떤 경로를 시도했는지, 다음 목표를 왜 그렇게 정했는지는 화면에서 바로 읽을 수 없다. Fable 5는 상위 파일 하나에 목표와 계획을 두고 경로와 전략은 별도 폴더에 적었다. (출처: [두 모델의 메모 폴더](https://www.anthropic.com/research/components-of-agent-memory#claude-has-learned-to-judge-salience))

![Sonnet 3.7은 파일 413개와 배지 1개, Fable 5는 상위 파일을 포함한 파일 10개와 배지 4개를 남겼다](/img/reviews/2026/anthropic-research-memory/folders.png)

그림 3. 모델별 한 번의 실행을 비교했다. 배지는 게임 진행 정도를 보여 준다. (출처: [원문 그림 4와 본문](https://www.anthropic.com/research/components-of-agent-memory#claude-has-learned-to-judge-salience))
{: .caption}

여기서 파일 수보다 눈길을 끄는 건 Sonnet 3.7이 약 1만 번째 행동 무렵에 보낸 시간이다. 연속 17번의 행동 동안 파일 6개를 만들고 9개를 지웠다. 정작 게임에서는 한 발짝도 움직이지 않았다. 작업 중에 기록을 관리하는 데도 비용이 든다는 걸 보여 주는 사례다. (출처: [Sonnet 3.7의 행동 기록](https://www.anthropic.com/research/components-of-agent-memory#claude-has-learned-to-judge-salience))

그렇다면 세션이 끝나고 나서 메모를 고치면 어떨까? 앤스로픽은 이때 원래 로그를 되짚어 잘못된 메모를 수정하거나 흩어진 내용을 다시 정리하는 작업을 **dreaming**이라고 부른다. 처음에 본 동굴 사례에서 Claude는 작업 기록과 메모를 대조하고 포켓몬센터 위치를 바로잡았다. 건물 문을 나선 뒤 다음 행동도 달라졌다. 동굴 입구를 다시 찾아 안으로 들어갔고, 마침내 다음 도시에 도착했다. (출처: [위치 메모 교정과 이동 결과](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-correct-memory))

![잘못된 메모를 읽으면 출구라고 판단해 이전 길로 떨어지고 메모를 고치면 입구라고 판단해 동굴에 다시 들어간다](/img/reviews/2026/anthropic-research-memory/review.png)

그림 4. 이 사례에서 메모를 그대로 둔 실행과 메모가 없던 실행은 모두 다음 도시에 도달하지 못했다. (출처: [원문 그림 7·8](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-correct-memory))
{: .caption}

## 위키를 만든 뒤에도 검색이 필요했던 이유

문서가 수십만 개라면 무엇부터 찾아야 할지도 문제다. 연구진은 소프트웨어 회사 Stainless의 사내 파일 약 35만 개로 질문 25개를 만들었다. Opus 5 에이전트들은 이전 세션에서 쓴 위키를 이어받아 원문에 근거가 있는지 확인하고 중복된 페이지를 합쳤다. 두 세션을 거친 위키만 보고 답했을 때는 채점 기준의 13%를 충족했다. 128개 세션까지 편집을 이어 가자 48%까지 올랐다. (출처: [위키 구축과 평가 방법](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-build-new-memory-representations))

![질문 25개의 채점 기준 충족률은 위키만 쓸 때 48%, 검색만 쓸 때 53%, 둘을 함께 쓸 때 61%였다](/img/reviews/2026/anthropic-research-memory/search.png)

그림 5. 128개 세션을 거친 위키를 비교했다. 백분율의 기준은 답변이 충족한 채점 항목이다. (출처: [원문 그림 10](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-build-new-memory-representations))
{: .caption}

위키를 충분히 편집한 뒤에도 원문 검색만 쓴 쪽이 위키만 쓴 쪽보다 점수가 높았다. 둘을 함께 쓰자 검색만 썼을 때보다 8%포인트 높아졌다. 관련 자료가 어디 있는지 위키를 따라가고, 세부 내용은 원문에서 확인하는 식으로 두 도구를 같이 쓸 이유가 생긴다. 다만 위키를 만드는 데 이미 여러 세션을 썼다. 답변 한 건에 드는 비용과 위키를 처음 만드는 비용은 구분해야 한다. (출처: [검색과 위키를 함께 쓴 결과](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-build-new-memory-representations))

별도의 기업 합병 평가에서 질문 24개 중 여러 문서를 종합해야 했던 문항의 점수는 검색만 썼을 때 73%, 위키를 봤을 때 87%였다. 한 문서에서 검색어로 대부분의 근거를 찾을 수 있었던 Harvey LAB 과제에서는 뚜렷한 차이가 없었다. 또 다른 과제에서는 원문 파일 10개의 텍스트가 115KB였는데 위키가 203KB로 커졌다. (출처: [원문 그림 11·12](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-build-new-memory-representations))

## 정보를 옮겨 쓰는 사이에 빠진 것들

기업 인수 조건을 보고서로 정리하는 과제에서는 여러 에이전트가 하나의 표에 동시에 계약 조건을 요약했다. 요약하는 동안 세부 내용이 사라지기도 했고, 한 에이전트가 저장한 내용이 다른 에이전트의 작업을 덮어쓰기도 했다. 완성된 위키를 바탕으로 작성한 보고서에는 평가 대상 57개 중 41개만 들어갔다. (출처: [공유 표에서 생긴 누락](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-focus-memory-on-a-specific-goal))

![한 표에 동시 작성할 때 57개 중 41개를 반영했고 계약별로 한 명이 원문을 인용할 때 57개 전부를 반영했다](/img/reviews/2026/anthropic-research-memory/terms.png)

그림 6. 한 페이지를 쓰는 담당자 수와 계약 문구를 옮기는 방식을 함께 바꾼 결과다. (출처: [원문 그림 14](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-focus-memory-on-a-specific-goal))
{: .caption}

Claude가 실패 이유를 검토한 뒤 작성 지침을 고쳤다. 계약마다 별도 페이지를 두고 한 에이전트만 그 페이지를 쓰게 했다. 조건을 요약하던 자리에는 계약 문구를 그대로 옮겼다. 새 위키로 작성한 보고서는 57개 기준을 모두 충족했다. 이 과제에서는 정보를 짧게 줄일수록 정작 다음 작업에 필요한 표현이 사라질 수 있었다. (출처: [위키 작성 지침을 고친 결과](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-focus-memory-on-a-specific-goal))

동굴 앞에 다시 선 에이전트에게 당장 필요한 건 지나온 길의 전체 기록보다 **지금 서 있는 곳이 입구인지 출구인지**다. 그렇다고 이동 기록까지 버렸다면 처음의 잘못된 메모를 무엇과 대조할 수 있었을까? 시작할 때 읽을 메모는 짧게 두고, 그 판단이 틀렸을 때 확인할 수 있는 기록의 위치를 함께 남기는 이유다. (출처: [새 세션에서 먼저 읽는 정보](https://www.anthropic.com/research/components-of-agent-memory#dreaming-can-promote-notes-up-the-memory-hierarchy))
