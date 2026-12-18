---
type: "Paper Review"
title: "[Paper Review] Pitfalls in Evaluating Language Model Forecasters — 채점할 수 있다는 사실이 정답을 알려 준다면?"
description: "채점일과 검색 순위에서 미래 정보가 새어 나가는 경로를 짚고, 뉴스 문항 분류 실험과 동전 모형으로 언어 모델의 예측 점수와 실전 능력이 달라지는 조건을 살펴봅니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "NLP"
  - "딥러닝"
  - "머신러닝"
resource: "https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-18T11:29:20+09:00"
sources:
  - id: "iclr-2026-b9d69c72e4587ddf3fa6352890aefc4f"
    resource: "https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf"
    title: "Pitfalls in Evaluating Language Model Forecasters"
    author: "Daniel Paleka, Shashwat Goel, Jonas Geiping, Florian Tramèr"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T11:24:50+09:00"
source_authors:
  - "Daniel Paleka"
  - "Shashwat Goel"
  - "Jonas Geiping"
  - "Florian Tramèr"
source_document_sha256: "541221a7910fd2507947ddab52325e2dfda0fe40202455810782b8f4461cfe9a"
source_id: "iclr-2026-b9d69c72e4587ddf3fa6352890aefc4f"
source_revision: "iclr-2026-proceedings-b9d69c72e4587ddf3fa6352890aefc4f"
source_title: "Pitfalls in Evaluating Language Model Forecasters"
source_type: "paper"
source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf"
visual_sources:
  - path: "/img/reviews/2026/lm-forecaster-evaluation/resolution.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3"
    page: 3
    caption: "엘리자베스 2세의 100세 생일과 조기 판정의 비대칭성. Paleka 외, ICLR 2026 학회본 2.1절 3쪽을 바탕으로 리뷰어가 작성한 도식입니다."
  - path: "/img/reviews/2026/lm-forecaster-evaluation/deberta.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16"
    page: 16
    caption: "뉴스에서 생성한 4지선다 문항의 무작위 선택 기준선과 DeBERTa 정확도. Paleka 외, ICLR 2026 학회본 부록 C 16쪽 수치로 리뷰어가 작성한 그래프입니다."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/Vjcrd-EvIAU"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=Vjcrd-EvIAU">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

2021년에 “엘리자베스 2세는 100세가 될까요?”라는 질문을 받았다고 가정해 보겠습니다. 당시의 정보만으로는 여왕의 건강과 기대 수명을 따져 봐야 할 듯합니다. 그런데 출제자가 한마디 덧붙입니다. **“2025년까지 정답이 확정된 문제만 골랐습니다.”** 여왕의 100세 생일은 2026년에 돌아옵니다. 2025년에 벌써 채점할 수 있다면 답은 ‘아니요’로 정해집니다. (출처: [2.1절의 예시](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3))

Daniel Paleka 등은 ICLR 2026에서 이 사례로 언어 모델의 예측력을 평가할 때 생기는 문제를 설명합니다. 과거 어느 시점으로 돌아가 그때의 정보만 주고 예측시키는 실험을 **백테스트**라고 합니다. 모델이 이후의 뉴스를 전혀 읽지 않았어도 평가자가 문제를 고르는 과정에서 미래의 정보가 새어 들어갈 수 있습니다. (출처: [1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=1) · [2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=2))

저자들은 한 걸음 더 나아갑니다. 누출을 막은 평가에서 1위를 했다면 새로운 사건을 예측할 때도 그 모델이 가장 유용할까요? 논문은 기존 평가 자료를 조사하고, 과거에 공개된 분류기로 문제를 풀어 보고, 확률을 정직하게 보고해도 대회에서 불리해지는 조건을 수학적으로 분석합니다. (출처: [3절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=6) · [부록 C](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16) · [부록 F](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=20))

| 원문 순서 | 다루는 질문 |
| --- | --- |
| 1. Introduction | 예측의 신뢰성과 일반화는 어떻게 다른가? |
| 2. Challenge 1 | 2.1 문항 선정, 2.2 검색, 2.3 모델 지식에서 미래 정보가 어떻게 들어오는가? |
| 3. Challenge 2 | 3.1 인간 예측의 이용, 3.2 승부 전략, 3.3 주제 편중이 순위에 어떤 영향을 주는가? |
| 4. Looking Ahead | 과거 사건으로 학습하는 동안 예측의 기준 시점이 어떻게 변하는가? |
| 5. Discussion and Conclusion | 성능 주장을 뒷받침하려면 어떤 검증이 필요한가? |
| 감사의 글과 참고문헌, 부록 A–C | 검색 사례, 가용 문항 수와 기간(B.1), 뉴스 기반 문항 실험 |
| 부록 D–G | 평가 지표, 판정 오류, 공통 원인에 대한 베팅, ForecastBench 문항 양식 |

## 핵심 기여와 혁신성

사람과 같은 점수를 냈다는 주장에는 두 가지 전제가 숨어 있습니다. 모델과 사람이 판단할 때 이용한 정보를 비교할 수 있어야 하고, 그 점수 차이가 실제로 풀고 싶은 문제에서도 의미가 있어야 합니다. 날짜 필터를 통과한 문서에 당시의 시장 참여자들이 매긴 확률이 쓰여 있다면 첫 번째 전제부터 점검해야 합니다. 사람들의 추정치를 읽을 수 있던 모델과 그 추정치를 직접 만든 사람들을 비교하기 때문입니다. (출처: [3.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=6))

이 논문의 기여는 **모델이 읽은 문서 밖에서도 정답에 관한 단서가 생기는 과정**을 구체적으로 보여 주는 데 있습니다. 무엇을 물을지 정하는 규칙, 검색기가 옛 문서를 정렬하는 방식, 여러 문항에 동시에 영향을 미친 사건을 차례로 조사합니다. 뉴스 기반 문항에 단서가 얼마나 남는지는 약한 분류기로 측정하고, 확률 예측의 질과 우승 가능성이 갈라지는 조건은 별도의 모형으로 설명합니다. (출처: [2.1–2.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3) · [3.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=7) · [부록 C](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16))

제가 읽은 실무적 함의는 성능 주장의 단위를 더 구체적으로 정할 수 있다는 점입니다. 예컨대 시장 예측을 입력으로 허용하면, 그 수치에 모델의 판단을 더했을 때 같은 기간 같은 문항에서 성적이 얼마나 달라지는지 물을 수 있습니다.

## 기술적 세부사항

### 백테스트에서 고정해야 하는 시점

예측 기준일을 $`T`$라고 하겠습니다. 평가자는 그날 알 수 있던 질문과 문서를 모으고, 모델은 사건이 일어날 확률을 제출합니다. 이후 확인한 결과로 채점합니다. 아래는 2.1절의 문항 채택 조건을 이진 질문에 적용한 의사코드입니다. 실제 결과와 반대인 경우에도 같은 날 채점할 수 있었는지를 확인하는 단계가 중요합니다. (출처: [2절의 백테스트 정의](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=2) · [2.1절의 개선안](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3))

```text
입력: 질문 목록, 예측 기준일 T, 채점일
선정 목록 = []
각 질문에 대해
    T까지 질문이 작성되지 않았으면 건너뛴다
    T에 답이 이미 정해졌으면 건너뛴다
    '예'인 경우와 '아니요'인 경우 중 하나라도
        채점일까지 판정할 수 없다면 건너뛴다
    질문을 선정 목록에 추가한다
반환: 선정 목록
```

### 확률 예측을 채점하는 두 가지 방법

모델이 ‘예’에 부여한 확률을 $`p`$, 실제로 사건이 일어나면 1, 아니면 0인 결과를 $`y`$라고 합니다. 브라이어 점수(Brier score)와 로그 점수는 각각 다음과 같습니다. (출처: [부록 D의 지표 정의](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=17))

```math
B(p,y)=(p-y)^2
```

```math
S(p,y)=y\log p+(1-y)\log(1-p)
```

브라이어 점수는 예측과 결과 사이의 거리를 제곱하므로 작을수록 좋습니다. 로그 점수에서는 실제로 일어난 결과에 배정한 확률의 로그만 남아 클수록 좋습니다. 거의 불가능하다고 본 사건이 일어나면 로그 점수는 큰 폭으로 떨어집니다. 부록 E에서는 이 점수 앞에 음수를 붙여 작을수록 좋은 **로그 손실**로 계산합니다. (출처: [부록 E](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=18))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

저자들이 정의하는 예측은 아직 일어나지 않은 사건에 확률을 매기는 일입니다. 가장 직접적인 평가는 결과를 모를 때 예측을 받아 두었다가 실제 사건이 끝나면 채점하는 것입니다. 이 방식으로는 한 번의 실험 결과를 확인하는 데 몇 달에서 몇 년까지 걸릴 수 있습니다. 연구자가 바로 피드백을 얻으려 할 때 백테스트가 매력적인 이유입니다. (출처: [1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=1) · [2절 도입](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=2))

서론의 시간 여행자는 2035년에서 와서 2040년 전에 외계 생명체를 찾을지 묻습니다. 그가 이미 채점할 수 있다면 발견에 성공했을 것입니다. 앞의 여왕 사례와 정답 방향은 반대입니다. 두 질문 모두 **한쪽 결과만 기한 전에 확정될 수 있다**는 공통점이 있습니다. 이어 저자들은 정보의 시간 경계를 지켜도 사람의 예측을 따라 하거나 여러 문제에 같은 방향으로 베팅해 높은 순위를 얻을 수 있다고 설명합니다. 이 두 문제를 나눠 살펴본 뒤 학습 과정에서 생기는 문제로 돌아오는 구성입니다. (출처: [1절의 두 가지 과제](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=1) · [학습으로의 확장](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=2))

### 📖 **Chapter 2: Challenge 1: Establishing Trustworthy Evaluation Results**

#### 2.1 Issue 1: Logical Leakage of Outcomes in Backtesting

첫 번째 경로는 **논리적 누출**입니다. 모델이 백테스트라는 사실과 채점일을 알아내면, 평가에 포함되었다는 사실만으로 특정 결과를 배제할 수 있습니다. 도입부 사례를 시간순으로 놓으면 어느 쪽 답이 먼저 확정될 수 있는지가 보입니다. (출처: [2.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3))

![2021년에 작성한 질문을 2025년에 채점할 수 있으므로 2026년에야 확인할 수 있는 예가 배제되는 시간표]({{ '/img/reviews/2026/lm-forecaster-evaluation/resolution.svg' | relative_url }})

100세 생일 전에 답이 확정되는 경우를 리뷰어가 그렸습니다. (출처: [Paleka 외, ICLR 2026, 2.1절, PDF 3쪽](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3))
{: .caption}

사건이 끝나고 작성된 뉴스에서 질문을 거꾸로 만들 때는 **어떤 질문이 사라지는지**도 중요합니다. 2024년에는 한 회사의 2025년 3분기 매출을 묻는 것이 자연스럽습니다. 그런데 그 회사가 2025년 1분기에 폐업하면 3분기 매출이 0이었다는 기사가 나오기 어렵습니다. 이후 기사에 등장하는 기업을 중심으로 문제를 만들면 살아남은 기업이 과도하게 대표되는 생존자 편향이 생깁니다. (출처: [2.1절의 사후 생성 사례](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3))

| 저자들이 조사한 자료 | 문항을 고른 조건 | 논문에서 확인한 범위 |
| --- | --- | --- |
| Halawi 등 | 2023년 6월부터 2024년 1월 사이에 판정 | 적어도 3.8%가 일찍 판정돼 정답 전체 또는 일부를 추론할 단서를 제공 |
| Tao 등 | 2024년 8월까지 판정 | 적어도 10%는 그때까지 판정됐다는 사실을 알면 쉽게 답할 수 있음 |

두 비율은 서로 다른 문항 집합에서 구한 하한입니다. 첫 행에는 일부 단서만 얻는 경우도 포함됩니다. 예컨대 선수가 특정 구단에 다음으로 합류할지를 묻는 문제는 일찍 답이 나온다는 정보만으로 어느 구단으로 갔는지까지 알 수는 없습니다. (출처: [2.1절의 실증 근거](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3))

저자들은 모든 결과를 검증할 수 있는 문항만 남기자고 제안합니다. 뉴스에서 질문을 만들 때는 원래 질문의 표현을 조금 바꿔 반대 답을 가진 짝을 추가하는 방법도 있습니다. 다만 이 방법은 사건 발생 전에 누구도 떠올리기 어려운 세부 주소나 날짜가 질문에 등장하는 문제까지 해결하지는 못합니다. Dai 등의 자료에서 이처럼 지나치게 구체적인 문항이 90%를 넘는다는 수치는 저자들이 주관적 판단이라고 밝힌 추정치입니다. (출처: [2.1절의 개선안](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3))

#### 2.2 Issue 2: Unreliable Date-restricted Retrieval

두 번째 경로는 검색입니다. 날짜가 오래된 페이지도 본문이 갱신되거나 최신 댓글과 광고가 붙을 수 있습니다. 검색기가 최초 게시일을 잘못 파악할 수도 있습니다. 저자들이 일본 피폭자 단체 니혼히단쿄를 2024년 1~9월로 한정해 검색했을 때는 1월 14일자로 표시된 결과에 10월 노벨평화상 발표 내용이 들어 있었습니다. (출처: [2.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=4) · [부록 A 그림 3](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=12))

문서 내용이 온전해도 정렬 순서가 단서를 줄 수 있습니다. 그림 1에서 2020년 이전으로 한정한 ‘jan 6’ 검색은 미국 선거인단 관련 글을, 2018년 12월 이전의 ‘wuhan’ 검색은 우한바이러스연구소를 상위에 보여 줍니다. 저자들은 이후 사건으로 중요해진 연관성이 현재 검색기의 순위에 반영됐을 가능성을 제기합니다. 당시 검색 결과와 직접 대조해 원인을 입증한 사례와는 구분해야 합니다. (출처: [2.2절 그림 1과 본문](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=4))

재무 자료에서도 기업이 과거 실적을 정정하고 데이터베이스가 새 값만 남기면 당시 투자자가 본 숫자가 사라집니다. 저자들은 이 문제에 대응해 시기별로 원문을 보관하거나 날짜가 신뢰할 만한 자료만 검색하는 방안을 제안합니다. 순위 편향에는 단어의 문서 내 빈도와 전체 문서에서의 희소성을 반영하는 TF-IDF, 또는 당시의 문장 임베딩 모델을 쓸 수 있습니다. 이때 검색 품질이 저하될 가능성도 함께 지적합니다. (출처: [2.2절 재무 자료 사례](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=4) · [검색 대안](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=5))

#### 2.3 Issue 3: Over-reliance on Model Cutoff Dates

마지막 경로는 모델 내부와 실행 환경입니다. 공지한 지식 기준일은 그 이후 답변의 신뢰도가 낮아질 수 있음을 사용자에게 알려 줍니다. 기준일이 사전학습 자료에만 적용되면 나중에 수집한 선호도 자료를 통해 이후 사건이 반영될 여지도 있습니다. (출처: [2.3절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=5))

저자들이 시험한 `gpt-4o-2024-08-06`은 2023년 10월을 지식 기준일로 답했습니다. 2023년 미중 정상회담을 묻자 처음에는 구체적인 회담을 확인하지 못했지만, 시스템 메시지에 기준일이 11월이라고 알려 주자 11월 15일을 제시했습니다. **저자들은 이 응답만으로 누출을 확정하지 않습니다.** 10월에도 방미 가능성이 보도됐으므로 날짜를 추측했을 수 있다는 각주가 붙습니다. (출처: [그림 2 및 각주 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=5))

논문은 Claude.AI의 시스템 메시지에도 공지한 기준일 이후의 사건이 들어갔다는 사례를 인용합니다. 가중치가 고정된 모델의 출시일을 학습 지식의 상한으로 잡거나 기준일 뒤 몇 달을 비워 두는 방안이 나오지만, 별도로 갱신되는 시스템 메시지는 따로 확인해야 합니다. 이렇게 정보 경계를 설정한 뒤에도 비교 대상과 점수 해석 문제가 남습니다. (출처: [2.3절의 실행 환경](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=5) · [출시일 기준 제안](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=6))

### 📖 **Chapter 3: Challenge 2: Extrapolating from Benchmark Performance**

#### 3.1 Issue 1: Piggybacking on Human Forecasts

한 예측 시장에는 AI가 2025년 말까지 국제수학올림피아드에서 동메달 이상을 받을 수 있을지 묻는 문항이 있었습니다. 2023년 5월부터 사람들이 여기에 베팅하고 근거를 적었습니다. 따라서 결과가 확정되기 훨씬 전부터 모델이 학습이나 검색으로 사람들의 판단을 얻을 수 있었습니다. (출처: [3.1절의 Manifold 사례](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=6))

ForecastBench처럼 미해결 문항에서 군중의 종합 예측치를 기준으로 삼으면 동일한 수치를 찾아 제출하는 것만으로 기준에 도달합니다. 사람도 시장 확률을 볼 수 있지만 경쟁의 목적은 그보다 더 나은 판단을 내리는 데 있습니다. 저자들은 과거의 시장 확률을 모델에도 제공하고 **군중 대비 추가로 얻는 이득**을 평가하자고 제안합니다. (출처: [3.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=6))

#### 3.2 Issue 2: Gaming Benchmarks Through Betting

2024년 9월에 미국 정부가 2025년 학자금 대출 상환금 징수를 재개할지 묻는다고 하겠습니다. 저자들은 대통령 선거 결과가 이 질문을 비롯한 여러 정책 문항에 공통으로 영향을 줄 수 있다고 설명합니다. 이처럼 여러 관측값 뒤에 함께 작용하는 변수를 **잠재변수**라고 합니다. 선거 전에는 두 정당이 각각 이겼을 때의 정책 시행 확률을 구한 뒤 각 당의 승리 가능성으로 가중평균할 수 있습니다. (출처: [3.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=6) · [선거 예시](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=7))

그런데 1위에만 상금이 걸렸다면 한 정당의 승리를 확신하고 모든 문항에 반영하는 전략이 매력적일 수 있습니다. 선거 한 번을 맞히면 여러 답을 한꺼번에 맞힐 수 있기 때문입니다. 서로 다른 방향으로 확신하는 모델들을 모아 놓고 우승자만 뽑으면 운이 좋았던 모델의 능력을 높게 평가할 수 있습니다. 저자들은 현행 언어 모델이 실제로 이런 전략을 일관되게 구사하는지는 불분명하다고 덧붙입니다. (출처: [3.2절의 실증 근거와 단서](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=7))

합성 문항을 늘려도 팬데믹처럼 광범위한 사건의 영향은 남습니다. 저자들이 제안하는 방법은 금융에서 수익률과 변동성을 함께 보듯 서로 겹치지 않는 여러 기간에 평가하는 것입니다. 결과가 확정되는 기간만 바꾸고 예측 기준일을 고정하면 같은 선거 결과를 계속 맞혀야 할 수 있습니다. **예측을 시작하는 날짜까지 바꿔야** 공통 원인의 영향을 분리할 수 있습니다. (출처: [3.2절의 개선안](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=7))

#### 3.3 Issue 3: Skewed Data Distributions

예측 시장에는 이용자의 관심사가 반영됩니다. 논문은 Polymarket의 암호화폐와 스포츠, Manifold의 개인적 질문, Kalshi를 활용하는 ProphetArena의 스포츠 편중을 예로 듭니다. 언어 모델에 기대했던 능력은 다양한 상황을 읽고 개별 사건을 판단하는 것이지만, 어떤 자료를 모으느냐에 따라 반복되는 수치의 등락을 맞히는 문항이 다수를 차지할 수 있습니다. (출처: [3.3절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=7))

논문 표 1에 실린 ForecastBench 문항 6,402개 가운데 안보·국방은 3,353개입니다. 이 중 3,220개가 분쟁 통계 데이터베이스인 ACLED 한 곳에서 나왔습니다. 즉 전체의 약 50.3%가 같은 출처에서 왔다는 계산입니다. 여러 출처를 섞었다는 사실만으로 각 주제가 고르게 반영되지는 않습니다. 뉴스로 문항을 생성하면 주제의 비중을 조절할 수 있지만 2.1절에서 본 보도 편향을 함께 고려해야 합니다. (출처: [Karger 등의 자료를 인용한 표 1 및 3.3절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=8))

### 📖 **Chapter 4: Looking Ahead: Challenges in Optimizing Better Forecasters**

이번에는 백테스트를 모델 학습에 사용합니다. 평가 자료를 학습 자료보다 늦은 시기로 잡았다면 평가 경계는 지킬 수 있습니다. 문제는 학습 자료 안에서도 예측의 조건이 달라진다는 점입니다. 예를 들어 본선 승자를 먼저 학습한 모델이 다음 차례에 경선 승자를 예측한다면 이미 본선에 오른 후보에 관한 단서를 갖고 있습니다. (출처: [1절의 선거 사례](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=2) · [4절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=8))

사건을 시간순으로 정렬해도 첫 기준일에서 얼마나 먼 미래를 예측하느냐는 문제가 남습니다. 사건 $`e_1,\ldots,e_i`$로 모델을 업데이트한 뒤 $`e_{i+1}`$을 묻는다면 앞선 사건들의 결과가 이미 가중치에 들어 있습니다. 처음부터 먼 미래를 내다보는 연습과 중간 결과를 받아 다음 사건을 예측하는 연습은 조건이 다릅니다. 저자들은 사건 자체를 외우면 불이익을 주는 학습이 바람직하다고 설명하며, 구체적인 학습 알고리즘을 실험하지는 않습니다. (출처: [4절의 최적화 문제와 제안](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=8))

### 📖 **Chapter 5: Discussion and Conclusion**

공개 벤치마크의 중요한 쓰임은 사용자가 여러 모델을 비교하도록 돕는 것입니다. 쉬운 문항이 모든 모델의 점수를 똑같이 높였다면 순위는 그대로일 수 있습니다. 반면 어떤 모델만 시장 확률을 잘 찾거나 사후 생성 문항의 단서를 더 잘 활용한다면 순위까지 바뀔 수 있습니다. **논문은 문제를 바로잡을 때 기존에 보고된 모델 성능이 실제로 얼마나 떨어질지 입증하지 않았습니다.** (출처: [5절 도입](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=8) · [5절 논의](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=9))

저자들은 ForecastBench에서 이전 시도보다 명백한 시간적·논리적 누출이 적다고 평가합니다. 여러 지표를 보고하고 가능한 한 최근 사건을 수집하며, 최종 성능을 주장할 단계에서는 실제 예측 시장에서 수익을 목표로 평가해 주제별·예측 기간별 결과를 공개하자고 제안합니다. 이후 감사의 글과 참고문헌에 이어 부록에서 근거와 계산을 보충합니다. (출처: [5절 결론과 감사의 글](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=9) · [참고문헌 끝](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=11))

### 📖 **Chapter A: Additional Examples of Retrieval Bias**

앞선 노벨평화상 사례에서는 검색 결과에 미래 정보가 직접 드러났습니다. 부록의 두 번째 사례는 같은 시점 이전의 자료만 검색해도 날짜에 따라 어떤 글이 상단에 놓이는지가 달라지는 현상입니다. 2022년 이전 ‘October 7’에서는 중동 분쟁 기사가 눈에 띄는 반면, 같은 조건의 ‘June 18’에서는 날짜 자체를 설명하는 결과가 주로 나옵니다. (출처: [그림 3](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=12) · [그림 4a–b](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=13))

‘Yamal’을 2022년 상반기로 제한한 검색에서도 당시 14세였던 축구 선수에 대한 글이 상위 다섯 개에 들었습니다. ‘TV show fantasy’를 2011년 이전으로 제한하자 훗날 드라마로 유명해진 원작 소설이 두드러졌습니다. 과거 자료를 모아도 현재의 검색기가 무엇을 중요하게 판단하는지에 따라 모델이 받는 정보가 달라질 수 있다는 정황입니다. (출처: [그림 4c–d](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=13))

### 📖 **Chapter B: Few Backtesting Questions Are Available**

Manifold에는 ‘오늘 내가 웨이트 트레이닝을 할까?’처럼 외부인이 판단하기 어려운 질문도 올라옵니다. 문항 정제에 흔히 쓰는 기준은 예측 참여자 수입니다. 논문에 따르면 조사한 각 달에 참여자가 12명 미만인 문항이 절반을 넘었습니다. 이들을 모두 제외하면 짧은 시간 안에 결과가 나와 참여자가 모일 틈이 없었던 질문도 함께 사라집니다. (출처: [부록 B 및 그림 5](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=14) · [그림 6](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=15))

#### B.1 The Period Available for Backtesting is Narrowing

그림 7은 모델 출시일과 지식 기준일 사이의 간격이 전반적으로 짧아지는 경향을 보입니다. 최신 모델이 등장할 때마다 바로 평가한다면 출시 후 기다릴 시간도 짧습니다. 이로 인해 문항 수가 줄어 점수 추정의 변동성이 커지고, 평가가 단기 사건에 집중됩니다. 저자들은 단기 예측 성적이 장기 예측으로 이어진다는 보장이 없으며 API 모델이 지식을 계속 갱신하면 백테스트 자체가 불가능해질 수도 있다고 지적합니다. (출처: [B.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=14) · [그림 7과 해설](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=15))

### 📖 **Chapter C: Issues with LLM Generated Questions from News Articles**

뉴스는 예측 시장 밖의 주제를 확보하는 수단입니다. 그런데 사과 주스 리콜이 여러 브랜드에 걸쳐 정확히 133,500상자로 확대될지 묻는 문항을 생각해 보겠습니다. 비슷한 리콜에서 이런 세부 조건이 동시에 맞을 빈도를 따진다면 낮은 확률을 줄 법합니다. 반대로 기사를 바탕으로 만들었다는 사실을 알고 읽으면 유난히 구체적인 숫자 자체가 ‘예’라는 단서가 됩니다. 실제로 논문에 실린 이 문항의 답도 ‘예’였습니다. (출처: [부록 C 도입](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=15) · [뉴스 문항 사례](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16))

저자들은 이런 단서로 문항을 얼마나 풀 수 있는지 시험했습니다. 2021년에 공개된 언어 모델 DeBERTa에 외부 검색 문서를 주지 않고, 학습 자료와 시험 자료를 시점에 따라 나눠 분류기로 미세 조정했습니다. 이진 문항은 ‘예’와 ‘아니요’ 수를 맞춰 어느 한쪽만 골라도 정확도가 50%가 되게 했습니다. 4지선다에서는 질문과 보기만 입력하고 정답의 위치 A, B, C, D 중 하나를 예측하게 했습니다. (출처: [부록 C의 분류 실험](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16))

![4지선다의 무작위 기준은 25%이고 DeBERTa는 Dai 등의 공개 문항에서 최대 80%, 다시 만든 문항에서 55%를 기록했습니다.]({{ '/img/reviews/2026/lm-forecaster-evaluation/deberta.svg' | relative_url }})

외부 검색 없이 푼 4지선다 문항의 정확도를 리뷰어가 그렸습니다. (출처: [Paleka 외, ICLR 2026, 부록 C, PDF 16쪽](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16))
{: .caption}

연구진이 문제 생성에 DeepSeek v3 0324와 개선된 프롬프트를 썼을 때도 분류기 정확도는 55%였습니다. 여기서 DeepSeek는 문항을 만드는 모델이고, 그 문제를 풀어 평가받는 모델은 DeBERTa입니다. 저자들은 이 결과를 분류기가 문항에 남은 손쉬운 단서를 배운 정황으로 해석합니다. (출처: [부록 C의 재생성 실험](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16))

### 📖 **Chapter D: Commonly Used Forecasting Metrics Have Issues**

**보정도(calibration)**는 비슷한 확률을 제출한 질문들을 묶었을 때 실제 사건의 발생 비율이 그 확률과 얼마나 맞는지를 봅니다. 추기경 100명 중 한 명이 교황이 되는 예에서 모두에게 1%를 주면 실제로 100명 중 한 명이 당선돼 완벽히 보정됩니다. 반면 당선자를 포함한 유력 후보 다섯 명에게 각 10%, 나머지에게 약 0.5%를 주면 첫 집단에서 20%, 나머지에서 0%가 당선됩니다. 유력 후보를 잘 좁혔어도 이 표본에서 보정도는 나빠집니다. (출처: [부록 D 보정도 사례](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=17))

**정확도**는 보고한 확률이 0.5 이상이면 ‘예’로 바꾼 뒤 정답과 일치하는 비율을 셉니다. 어느 쪽을 고를지만 같으면 확신의 정도를 바꿔도 점수가 같습니다. 저자들이 이진 예측에서 정확도를 기본 점검용으로 한정하는 이유입니다. (출처: [부록 D 정확도](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=17))

**브라이어 점수**에는 사건의 평소 발생률인 기저율이 반영됩니다. 기저율이 $`b`$일 때 늘 그 값을 예측하는 기준점의 기대 점수는 다음과 같습니다. ‘예’가 나올 때의 오차와 ‘아니요’가 나올 때의 오차를 각각 발생 확률로 가중한 식입니다. (출처: [부록 D 브라이어 점수](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=17))

```math
b(1-b)^2+(1-b)b^2=b(1-b)
```

기저율 5%와 50%인 문항이 50개씩이라면 두 집단의 기준 점수는 각각 0.0475와 0.25입니다. 희귀 사건을 완벽히 맞혀도 다른 쪽에서 기준에 머물면 평균은 0.125입니다. 반면 희귀 사건에서 기준에 머물고 50% 집단의 점수만 0.15로 낮추면 평균이 0.09875로 더 좋습니다. 후자는 원문에서 약 0.1로 제시한 값을 풀어 계산한 것입니다. (출처: [부록 D의 100문항 예시](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=17))

마지막 문제는 **정답 라벨의 오류**입니다. 논문은 실제 시장의 판정 논란과 검색으로 합성 문항을 판정한 선행 연구의 1~5% 오류율을 인용합니다. 저자들은 적어도 브라이어 점수, 보정도, 로그 점수를 함께 보고하고 모두 앞선다면 시장 수익처럼 정보 우위를 나타내는 결과를 제시할 것을 권합니다. (출처: [부록 D 판정 오류](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=17) · [지표 권고](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=18))

### 📖 **Chapter E: Clamping Improves Logarithmic Scoring Under Label Noise: A Toy Example**

정답이 간혹 뒤집힌다면 매우 확신한 예측은 한 번의 판정 오류로 큰 로그 손실을 입을 수 있습니다. 부록 E에서는 각 문항의 참확률 $`p`$가 0과 1 사이에 균일하게 분포하고, 실제 결과 $`Y`$가 문항과 무관하게 일정한 확률 $`0\lt\eta\lt 1/2`$로 뒤집혀 기록된다고 가정합니다. 기록된 결과는 $`Y'`$입니다. 이때 참확률을 그대로 제출한 예측자의 기대 로그 손실은 $`1/2+\eta`$입니다. (출처: [부록 E의 가정과 기대 손실](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=18))

두 번째 예측자는 확률의 양 끝을 잘라 냅니다. 아래 식에서 $`0\lt t\lt 1/2`$이고, 제출값 $`q_t(p)`$는 하한보다 낮으면 하한으로, 상한보다 높으면 상한으로 바뀝니다. 가운데 구간은 그대로 둡니다. (출처: [부록 E의 확률 제한](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=19))

```math
q_t(p)=\max\{t,\min\{p,1-t\}\}
```

각 구간의 로그 손실을 적분해 더하고, 그 결과를 $`t`$로 미분해 손실이 가장 작은 경계값 $`t^\star`$를 구합니다. (출처: [부록 E의 기대 손실과 최적 경계](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=19))

```math
\begin{aligned}
\mathbb E[\ell_t]&=\tfrac12+\eta-t(1+2\eta)-\log(1-t),\\
t^\star&=\frac{2\eta}{1+2\eta}.
\end{aligned}
```

이 범위에서 손실의 감소량은 $`2\eta-\log(1+2\eta)\gt 0`$입니다. 왜 확률을 일부러 바꿨는데 채점 결과가 나아질까요? 부록 E 식 (1)–(2)에서 채점표에 ‘예’라고 적힐 확률을 구하면 이유가 보입니다. (출처: [부록 E 식 (1)–(2)](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=19))

```math
\begin{aligned}
A(p)&=\Pr(Y'=1\mid p)\\
&=p(1-\eta)+(1-p)\eta\\
&=\eta+(1-2\eta)p.
\end{aligned}
```

첫 항은 실제로 일어난 사건을 맞게 기록할 확률이고 둘째 항은 일어나지 않은 사건을 잘못 기록할 확률입니다. 참확률이 0.5에서 멀수록 기록상의 확률은 참확률보다 0.5 쪽으로 더 많이 이동합니다. 정직하게 확률을 보고할 때 기대 점수가 가장 좋은 규칙도 채점에 쓰인 결과의 분포를 따릅니다. 저자들은 실제 오류 분포가 자료 수집 방법에 의존하므로 이 예에서 일반적인 대체 채점법을 도출하지는 않습니다. (출처: [부록 E의 일반적 설명과 결론](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=19))

### 📖 **Chapter F: Betting on Shared Latent Events Maximizes Chance of Winning: A Toy Example**

공정한 동전 하나를 먼저 던져 숨겨진 상태 $`Z`$를 정합니다. 그 한 번의 결과가 뒤이은 $`N`$번의 동전 던지기 전체에 적용됩니다. $`Z=1`$이면 매번 앞면이 나올 확률은 2/3, $`Z=0`$이면 1/3입니다. 상태를 알고 나면 각 시행은 독립이지만, 상태를 모르는 예측자에게는 앞면이 나올 확률이 두 값의 평균인 1/2입니다. (출처: [부록 F 설정](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=19) · [세 예측자](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=20))

세 예측자가 각각 2/3, 1/3, 1/2을 모든 시행에 제출합니다. 상태에 따른 실제 앞면 확률을 $`p`$, 예측자가 제출한 값을 $`\hat p`$라고 하면, 조건부 기대 총점은 한 번의 기대 로그 점수에 시행 수를 곱한 값입니다. 부록 E와 달리 다시 큰 값이 좋은 점수입니다. (출처: [부록 F의 로그 점수 계산](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=20))

```math
\mathbb E[S\mid Z]
=N\big[p\log\hat p+(1-p)\log(1-\hat p)\big]
```

| 매번 제출한 앞면 확률 | 앞면 확률이 2/3인 상태 | 앞면 확률이 1/3인 상태 |
| --- | ---: | ---: |
| 2/3 | **−0.64 N** | −0.87 N |
| 1/3 | −0.87 N | **−0.64 N** |
| 1/2 | −0.69 N | −0.69 N |

두 상태의 가능성을 똑같이 두고 평균을 내면 1/2을 제출한 예측자의 기대 점수가 가장 높습니다. 하지만 한 대회에서는 상태가 한 번만 정해집니다. 어느 쪽으로 정해져도 1/2의 조건부 기대 점수는 2위입니다. 시행 수가 충분히 크면 실제로도 해당 상태에 맞춰 베팅한 예측자가 이길 가능성이 높아집니다. 이 계산은 유한한 대회에서 1/2의 우승 확률이 정확히 0이라고 주장하지 않습니다. (출처: [부록 F의 수치표와 큰 수의 법칙](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=20))

### 📖 **Chapter G: ForecastBench Question Templates**

마지막 부록은 표 1의 출처별 문항이 실제로 무엇을 묻는지 보여 줍니다. 아래는 그림 8의 질문 양식을 출처 순서대로 정리한 것입니다. (출처: [부록 G 그림 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=21))

| 출처 | 질문에서 비교하는 대상 |
| --- | --- |
| ACLED | 판정일 직전 30일의 사건 수가 예측일 이전 360일의 30일 평균보다 많은지, 또는 그 평균에 1을 더한 값의 10배를 넘는지 |
| DBnomics | 프랑스 기상 관측소의 일평균 기온이 예측일보다 판정일에 높은지 |
| FRED | 유로 단기금리 등 금융 지표가 두 날짜 사이에 상승했는지 |
| Wikipedia | 백신 개발 여부, 체스 순위 유지·상승, Elo 점수 1% 이상 상승, 수영 세계 기록 보유 여부 |
| Yahoo | 종목별 종가 등 주가 지표가 예측일보다 판정일에 높은지 |

예컨대 ACLED에서는 국가와 사건 종류가 달라져도 과거 평균과 향후 30일의 사건 수를 비교하는 구조가 반복됩니다. 3.3절에서 확인한 출처별 문항 수와 함께 읽으면, 한 가지 형식의 시계열 문제에 능숙한 모델이 전체 결과에 얼마나 큰 영향을 줄 수 있는지 이해할 수 있습니다.

## 실험 결과 심층 분석

이 논문의 분류 실험에서 가장 유용한 비교는 **검색을 차단한 분류기가 같은 형식의 문항에서 기준선을 얼마나 넘는가**입니다. 논문 본문과 부록의 80%는 적용 조건이 다릅니다. (출처: [2.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=3) · [부록 C](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16))

| 자료와 문항 형식 | 기준선 | DeBERTa 정확도 |
| --- | ---: | ---: |
| Dai 등의 이진 문항 | 균형화 후 한 답만 선택하면 50% | 80% 초과 |
| Dai 등의 4지선다 | 무작위 25% | 최대 80% |
| 개선한 프롬프트와 DeepSeek로 다시 만든 4지선다 | 무작위 25% | 55% |

4지선다에서는 무작위 기준보다 각각 최대 55%포인트, 30%포인트 높습니다. 사후 작성된 문항 자체에 답을 가려내는 단서가 있을 수 있다는 해석을 뒷받침합니다. 문항 생성 모델과 프롬프트가 함께 바뀌었으므로 두 수치 차이만으로 각 변경의 효과를 따로 계산할 수는 없습니다. 저자들은 Metaculus에서 55%, Manifold에서 59%도 보고하지만, 해당 문장에는 두 자료의 선택지 수가 명시돼 있지 않아 위 표의 4지선다 기준선을 적용하지 않았습니다. (출처: [부록 C 실험 결과](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16))

**검증 범위**도 구분할 필요가 있습니다. 시간순 분할, 이진 정답 균형 조정, 검색 문서 배제, 보기 번호 예측이라는 실험 조건은 확인됩니다. 이 실험의 자료별 시험 문항 수, 구체적인 분할일, 유의성 검정과 신뢰구간은 논문에 보고되지 않았습니다. 따라서 이 결과로 특정 언어 모델의 실전 예측력이 몇 퍼센트 과대평가됐는지 산출할 수는 없습니다. (출처: [부록 C](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=16) · [5절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=9))

## 기술적 함의와 응용

저자들이 권하는 최종 검증은 실제로 미해결인 사건에 예측을 제출하고, 결과가 나온 뒤 여러 지표와 시장 성과를 주제별·예측 기간별로 공개하는 방식입니다. 예측 시장의 판단을 참조한 시스템이라면 그 시장의 판단에 얼마나 더 기여했는지도 평가 대상이 됩니다. (출처: [3.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=6) · [5절](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=9) · [부록 D](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9d69c72e4587ddf3fa6352890aefc4f-Paper-Conference.pdf#page=18))

제 해석으로는 예측 서비스의 성능표에서 먼저 확인할 항목은 **어느 날, 무엇을 알고, 무엇과 비교했는가**입니다. 여왕의 생일 문제에서는 채점일 한 줄이 정답을 알려 줬습니다. 선거에 좌우되는 여러 정책 문항에서는 예측 기준일 하나를 고정한 탓에 선거 결과 한 번이 전체 순위를 흔들 수 있었습니다. 두 날짜와 당시 사용한 정보를 기록해 두면, 높은 점수 가운데 새로운 사건을 판단할 때도 기대할 수 있는 부분을 더 분명하게 설명할 수 있습니다.
