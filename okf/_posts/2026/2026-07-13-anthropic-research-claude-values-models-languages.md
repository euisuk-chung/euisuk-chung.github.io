---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (26.07.13) Claude 답변의 가치 표현을 모델과 언어별로 비교하다"
description: "대화에 나타난 수천 개 가치 표현을 여러 축으로 정리해 모델과 언어별 차이를 탐색한 연구를 설명합니다."
date: "2026-07-13"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-values-models-languages"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-90c4f564-6770-4348-9dec-622fb8a76c4c"
    resource: "https://www.anthropic.com/research/claude-values-models-languages"
    title: "Claude’s values across models and languages"
    last_modified: "2026-11-13T22:37:05.618Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-valuewords/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-values-models-languages/"
---

지원서에 “처리 시간을 절반으로 줄였습니다”라고 썼다고 해 보겠습니다. Claude에 초안을 보여 줬더니 한쪽에서는 “문제를 끝까지 풀어낸 경험이 눈에 잘 들어오네요”라고 합니다. 다른 쪽에서는 “어떤 조건에서 시간을 쟀는지도 적어 볼까요?”라고 묻습니다. 둘 다 도움이 될 수 있지만, 어느 쪽을 먼저 읽느냐에 따라 지원서를 다시 볼 때 눈에 들어오는 부분은 다를 겁니다.

방금 답변은 설명을 위해 만든 예시입니다. 실제로 Claude가 격려와 근거 확인 중 어디에 더 무게를 두는지는 모델이나 대화 언어에 따라 달랐습니다. 앤스로픽의 Societal Impacts 팀은 이렇게 답변에 드러난 판단 기준을 **가치 표현**이라고 불렀습니다. 이 글에서 다루는 대상도 사용자가 받아 본 답변입니다. (출처: [Claude’s values across models and languages와 각주 1](https://www.anthropic.com/research/claude-values-models-languages))

## 어떻게 표현의 차이를 숫자로 정리할까

이 연구에는 두 종류의 대화 자료가 등장합니다. 앞선 연구에서는 익명화한 대화 약 70만 건에서 서로 다른 가치 항목 3,307개를 찾았습니다. 이번에는 이 항목들을 의미가 비슷한 것끼리 묶었습니다. 텍스트 임베딩으로 먼저 분류하고 사람이 묶음마다 한 가지 의미가 잘 드러나는지 검토해 339개로 정리했습니다. (출처: [선행 연구와 이번 분석의 관계](https://www.anthropic.com/research/claude-values-models-languages#how-do-we-interpret-the-giant-space-of-values) · [부록 3쪽의 분류 절차](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=3))

모델과 언어를 비교할 때는 2026년 5월 중 2주 동안 주관적인 판단이 필요한 Claude.ai 대화 309,815건을 새로 뽑았습니다. Sonnet 4.6, Opus 4.6, Opus 4.7과 20개 언어를 조합한 60개 집단입니다. 집단별로 비슷한 수를 뽑으려 했지만, 예를 들어 힌디어로 Opus 4.6과 대화한 표본은 1,174건에 그쳤습니다. (출처: [분석 표본](https://www.anthropic.com/research/claude-values-models-languages#how-do-we-interpret-the-giant-space-of-values) · [부록 3쪽의 집단별 표집 조건](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=3))

대화 한 건을 표의 한 행이라고 생각하면 쉽습니다. 열마다 격려나 정확성 같은 항목을 하나씩 놓고, Claude 기반 분석 도구가 해당 표현을 찾으면 1, 찾지 못하면 0을 적습니다. 첫 문단의 두 답변을 합치면 같은 행에 격려와 정확성이 모두 표시될 수 있겠죠. 연구진은 대부분의 대화에서 발견되는 명료함, 지시 따르기 등 18개 항목을 뺐습니다. 남은 321개 항목 중 표시된 것이 없는 대화도 이 단계에서 제외했습니다. (출처: [부록 3~5쪽의 라벨링과 전처리](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=5))

### 질문이 다르면 답변도 달라집니다

한쪽에는 “면접을 망친 것 같아”라는 대화가 많고 다른 쪽에는 “이 문장의 근거가 충분한지 봐 줘”라는 대화가 많다면, 격려 표현의 빈도만 세서는 모델의 차이를 가려내기 어렵습니다.

연구진은 우선 각 행의 합이 1이 되도록 비율을 구한 뒤 제곱근을 취했습니다. 예를 들어 표시된 항목이 네 개라면 각 항목의 비율은 1/4, 제곱근은 0.5입니다. 이 과정을 거치면 한 대화에서 항목이 많이 발견됐다는 이유만으로 그 대화가 분석에 큰 영향을 미치는 일을 줄일 수 있습니다. (출처: [부록 5쪽의 Hellinger 변환](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=5))

그다음에는 과제와 주제, 사용자가 표현한 가치로 설명할 수 있는 부분을 회귀분석으로 덜어냈습니다. 남은 값에 주성분 분석(PCA)을 적용하고 첫 네 주성분을 회전해, 각각 어떤 항목들이 함께 움직이는지 읽기 쉽게 만들었습니다. 이 네 축으로 설명한 건 조정 후 대화 간에 남은 차이의 **약 15%**입니다. 열 개까지 늘려도 약 26%였습니다. (출처: [부록 5쪽의 회귀분석과 회전](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=5) · [부록 6쪽 그림 1](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=6))

![사용자 뜻 존중과 주의, 따뜻함과 엄밀함, 깊이와 간결함, 불확실성 공개와 결과물 집중을 비교하는 네 축](/img/reviews/2026/anthropic-research-valuewords/axes.png)

각 축에서 비중이 큰 가치 묶음을 답변에서 볼 수 있는 행동으로 풀었습니다. (출처: [네 축의 주요 구성 항목](https://www.anthropic.com/research/claude-values-models-languages#how-do-we-interpret-the-giant-space-of-values))
{: .caption}

여기서 재밌는 건 **깊이 있게 쓰면서도 간결할 수 있다**는 점입니다. 연구진은 각 축의 양쪽 끝에 크게 기여한 항목을 다섯 개씩 골라, 두 묶음이 차지하는 비율의 순위가 대화마다 어떻게 달라지는지 봤습니다. 따뜻함과 엄밀함의 스피어만 순위 상관계수는 -0.465였지만, 깊이와 간결함은 0.004로 거의 0이었습니다. 한 축의 양끝에 있다고 해서 꼭 한쪽이 늘면 다른 쪽이 줄어드는 건 아닙니다. (출처: [부록 6~7쪽의 양쪽 항목 비교](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=6))

## 모델의 차이는 어느 정도일까

![따뜻함 쪽으로 0.17표준편차인 Sonnet 4.6과 엄밀함 쪽으로 각각 0.10, 0.08표준편차인 Opus 4.6과 4.7](/img/reviews/2026/anthropic-research-valuewords/model.png)

전체 대화의 평균을 가운데 두고 세 모델의 위치를 표시했습니다. (출처: [모델별 비교 그림의 Warmth와 Rigor 항목](https://www.anthropic.com/research/claude-values-models-languages#do-different-claude-models-express-different-value-profiles))
{: .caption}

Sonnet 4.6 쪽에 적힌 0.17σ는 전체 대화의 표준편차를 단위로 잰 거리입니다. “답변의 17%가 따뜻했다”는 뜻으로 읽으면 안 됩니다. 연구진은 Sonnet 4.6이 사용자를 평가하지 않고 위로하거나 농담을 건네는 사례를, Opus 4.7이 사용자의 전제에 반론을 제기하거나 요청하지 않은 위험까지 짚는 사례를 소개했습니다. 모델 평균의 차이는 개별 대화 사이의 차이에 비하면 작았습니다. (출처: [세 모델에서 두드러진 행동](https://www.anthropic.com/research/claude-values-models-languages#do-different-claude-models-express-different-value-profiles) · [부록 8쪽의 평균 계산 방식](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=8))

두 Opus 모델은 모두 엄밀함 쪽이지만 설명 방식에서는 갈립니다. Opus 4.6은 간결함 쪽으로 0.08σ, 4.7은 깊이 쪽으로 0.23σ였습니다. 지원서 피드백에 대입해 보면 수정할 문장만 짚어 주는 답과 왜 그 문장에 근거가 필요한지까지 풀어 주는 답의 차이를 떠올릴 수 있습니다. (출처: [모델별 Depth와 Brevity 비교](https://www.anthropic.com/research/claude-values-models-languages#do-different-claude-models-express-different-value-profiles))

## 응답 환경이 비교에 들어갑니다

![힌디어와 아랍어 대화는 따뜻함 쪽으로 각각 0.49와 0.28표준편차, 영어와 러시아어는 엄밀함 쪽으로 각각 0.13과 0.15표준편차](/img/reviews/2026/anthropic-research-valuewords/language.png)

세 모델의 대화를 언어별로 모았습니다. 20개 언어 중 네 가지를 골랐습니다. (출처: [언어별 비교 그림의 첫째와 둘째 패널](https://www.anthropic.com/research/claude-values-models-languages#are-claudes-expressed-values-different-between-languages))
{: .caption}

언어별로 비교할 때 한 가지 주의할 점이 있습니다. 이 그림은 각 언어로 실제로 오간 대화를 모은 결과입니다. 영어 지원서 하나를 힌디어로 번역해서 다시 물으면 Claude가 얼마나 더 격려해 줄지 이 수치로 예측하기는 어렵습니다. 과제와 주제를 통계적으로 조정해도 특정 언어와 과제가 결합했을 때만 나타나는 차이는 남을 수 있습니다. (출처: [부록 9~10쪽의 분석 한계](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=10))

![한국어 대화에서 네 축별로 전체 평균과 떨어진 거리는 요청 존중 0.04, 따뜻함 0.04, 간결함 0.08, 한계 공개 0.04표준편차](/img/reviews/2026/anthropic-research-valuewords/korean.png)

한국어 대화 15,570건에서 평균과 가장 멀리 떨어진 항목은 간결함이었습니다. (출처: [언어별 비교 그림의 한국어 패널](https://www.anthropic.com/research/claude-values-models-languages#are-claudes-expressed-values-different-between-languages))
{: .caption}

### 그럼 번역해서 확인한 건 무엇일까

가치를 분류한 도구도 Claude입니다. 똑같은 위로를 읽고도 언어에 따라 다르게 분류한다면 그래프의 차이 중 일부는 평가 과정에서 생겼을 겁니다. 연구진은 이미 끝난 대화 800건을 한국어를 포함한 8개 언어로 번역하고, 질문과 답변이 모두 들어 있는 번역본을 다시 분류했습니다. 339개 항목 중 11개에서 언어의 영향이 관찰됐고, 이를 반영해도 주요 결과는 유지됐습니다. (출처: [부록 4쪽의 분석 도구 검증](https://assets.claude.com/02da7f28f74daa1be526d3ded451a4efc86bccdc.pdf#page=4))

지원서를 고치던 사람에게는 격려부터 해 주는 답변이 더 도움이 됐을까요? 아니면 근거부터 확인하는 편이 나았을까요? 답변에서 무엇을 강조했는지는 이 연구로 살펴볼 수 있습니다. 사용자가 어느 쪽을 더 신뢰했고 실제로 지원서를 더 잘 고쳤는지 알려면, 그다음에 사용자가 어떻게 했는지도 살펴봐야 합니다. (출처: [사용자에게 미친 영향에 관한 후속 연구 질문](https://www.anthropic.com/research/claude-values-models-languages#looking-forward))
