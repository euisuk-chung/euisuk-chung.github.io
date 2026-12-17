---
type: "Paper Review"
title: "[Paper Review] CaRAMeL — 로봇은 아까 본 자판기의 위치를 왜 대답하지 못했을까?"
description: "로봇이 자판기를 본 장소와 시각을 어떻게 기억하는지 따라가며, 영상과 문장을 압축해도 위치 기록을 보존하는 방법과 무응답이 평가 점수에 미치는 영향을 살펴봅니다."
date: "2026-12-17"
tags:
  - "Paper Review"
  - "Computer Vision"
  - "딥러닝"
  - "머신러닝"
  - "RAG"
  - "AI Agent"
resource: "https://openreview.net/pdf?id=8bxrbbOHsv"
generated:
  by: "process:blog-review"
  at: "2026-12-17T22:40:35+09:00"
sources:
  - id: "openreview-8bxrbbohsv"
    resource: "https://openreview.net/pdf?id=8bxrbbOHsv"
    title: "CaRAMeL: Compressed and Retrieval-Augmented Memory with Evidence-Grounded Decoding for Long-Horizon Robot Navigation"
    last_modified: "2026-11-13"
status: "stable"
year: "2026"
analyzed_at: "2026-12-17T22:40:35+09:00"
original_source_url: "https://openreview.net/pdf?id=8bxrbbOHsv"
source_document_sha256: "c49828c5e8cfec1e89f1025210f720976b5423c94c3f39ebaaa438f31ca057a4"
source_id: "openreview-8bxrbbohsv"
source_revision: "sha256:c49828c5e8cfec1e89f1025210f720976b5423c94c3f39ebaaa438f31ca057a4"
source_sha256: "c49828c5e8cfec1e89f1025210f720976b5423c94c3f39ebaaa438f31ca057a4"
source_title: "CaRAMeL: Compressed and Retrieval-Augmented Memory with Evidence-Grounded Decoding for Long-Horizon Robot Navigation"
source_type: "paper"
source_url: "https://openreview.net/pdf?id=8bxrbbOHsv"
visual_sources:
  - path: "/img/reviews/2026/caramel-paper-review/overview.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=8bxrbbOHsv#page=2"
    page: 2
    figure: 1
    caption: "기존 캡션 기억과 CaRAMeL의 세 단계"
    attribution: "CaRAMeL, Anonymous authors"
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/caramel-paper-review/chimera.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=8bxrbbOHsv#page=16"
    page: 16
    figure: 3
    caption: "시간 그룹과 연결 영역별 Chimera 구성"
    attribution: "CaRAMeL, Anonymous authors"
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/caramel-paper-review/throughput.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=8bxrbbOHsv#page=10"
    page: 10
    figure: 2
    caption: "Jetson AGX Orin의 배치별 처리량과 메모리 점유량"
    attribution: "CaRAMeL, Anonymous authors"
    license: "CC BY 4.0"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/QnFOUlq_rgc"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=QnFOUlq_rgc">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

“아까 자판기 어디서 봤지? 몇 분 전이었어?” 로봇이 로비를 지나며 남긴 기록을 열어 보니 ‘자판기’라는 단어 옆에 좌표 (18.2, −4.6) m와 시각 12시 4분 31초가 찍혀 있습니다. 이 정도면 답할 수 있을 것 같습니다. 그런데 논문 저자들이 언어 모델이 대답을 포기한 사례 20건을 확인하자, 8건은 이미 정답에 해당하는 기록을 찾아 놓은 상태였습니다. (출처: [그림 1의 예시](https://openreview.net/pdf?id=8bxrbbOHsv#page=2) · [부록 A.17](https://openreview.net/pdf?id=8bxrbbOHsv#page=24))

**로봇이 어디서 자판기를 봤는지**는 주행 기록에 남습니다. **자판기가 어디에 서 있는지**를 알려면 그 장면에서 물체의 위치까지 알아야 합니다. ICLR 2027에 채택된 CaRAMeL은 이 두 질문을 따로 평가합니다. 로봇이 본 장면을 문장으로 저장하는 비용을 줄이고, 찾아낸 기록에서 숫자를 읽어 답하는 절차를 바꿉니다. 이 리뷰는 2026년 11월 13일 개정 PDF를 기준으로 합니다. (출처: [채택 결정](https://openreview.net/forum?id=8bxrbbOHsv&noteId=g2f5VUa42L) · [원문 1쪽](https://openreview.net/pdf?id=8bxrbbOHsv#page=1) · [부록 A.18](https://openreview.net/pdf?id=8bxrbbOHsv#page=25))

| 원문 순서 | 주요 내용 |
| --- | --- |
| 1 Introduction | 로봇 안에서 기록을 만들고 답할 때 드는 비용 |
| 2 Related Work | 시공간 기억, 시각 토큰 축소, 저장 용량 관리 |
| 3 CaRAMeL | 3.1 영상 중복 측정 → 3.2 Chimera → 3.3 캡션 압축 → 3.4 답변 보정 |
| 4 Experiments | 4.1 설정 → 4.2 주 결과 → 4.3 답의 출처 → 4.4 요소별 기여 → 4.5 캡션 품질 → 4.6 장치 실측 |
| 5 Conclusion | 결론과 확장 방향, 이어서 AI 사용·윤리·재현성 선언과 참고문헌 |
| A Appendix | A.1~A.22에서 설정, 압축 규칙, 대조 실험, 장치 측정과 추가 평가를 다룹니다. |

## 핵심 기여와 혁신성

로봇은 나중에 무엇을 물어볼지 모른 채 기록을 만듭니다. 같은 로비에서 오래 멈췄다고 매번 똑같은 설명을 저장하면 검색 결과 네 칸이 한 장소의 기록으로 채워질 수 있습니다. 반대로 비슷한 벽이 이어지는 복도에서 문장이 비슷하다는 이유로 기록을 합치면 서로 멀리 떨어진 지점이 하나로 묶입니다. 저자들은 영상의 중복, 문장의 중복, 숫자를 답하는 과정을 분리했습니다. (출처: [2절](https://openreview.net/pdf?id=8bxrbbOHsv#page=3) · [3.3절](https://openreview.net/pdf?id=8bxrbbOHsv#page=5) · [4.4절](https://openreview.net/pdf?id=8bxrbbOHsv#page=8))

![기존 캡션 기억에서 발생하는 두 가지 비용과 CaRAMeL의 영상 압축, 캡션 통합, 자판기 기록을 이용한 답변 단계]({{ '/img/reviews/2026/caramel-paper-review/overview.png' | relative_url }})

왼쪽은 기존 방식, 오른쪽은 CaRAMeL의 세 단계입니다. 원문 그림 부분 발췌, 번역 없음. (출처: [CaRAMeL 그림 1, PDF 2쪽](https://openreview.net/pdf?id=8bxrbbOHsv#page=2) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

영상에서는 기준 화면을 남기고 변화가 큰 영역을 고릅니다. 장면 설명문인 **캡션**은 이동 범위를 확인한 뒤 묶고, 원래 구간의 위치와 시각은 모두 보관합니다. 질문이 들어오면 언어 모델이 골라 둔 기록을 존중하면서 빠진 좌표나 잘못 옮긴 시간을 보완합니다. 세 절차 모두 추가 학습이 필요 없습니다. 이 설계 덕분에 같은 저장소를 놓고도 ‘기록을 제대로 찾았는가’와 ‘찾은 값을 답했는가’를 따로 시험할 수 있습니다. (출처: [3절](https://openreview.net/pdf?id=8bxrbbOHsv#page=4) · [알고리즘 1과 표 19](https://openreview.net/pdf?id=8bxrbbOHsv#page=24))

## 기술적 세부사항

한 구간은 3초입니다. 시각·언어 모델(VLM)이 영상 여섯 장을 함께 보고 설명을 만듭니다. 화면을 작은 패치로 나눠 얻은 특징 벡터를 시각 토큰이라고 합니다. 언어 모델의 입력 형식으로 변환한 뒤에는 한 장에 196개씩 모두 1,176개입니다. 기본 Chimera 설정에서는 네 장 분량인 784개로 줄어듭니다. (출처: [3.2절](https://openreview.net/pdf?id=8bxrbbOHsv#page=5) · [표 5](https://openreview.net/pdf?id=8bxrbbOHsv#page=15))

저장소는 캡션과 오도메트리(주행 중 추정한 위치와 방향), 관측 시각을 연결합니다. 질문과 관련된 기록을 찾아 모델에 제공하는 검색 증강 생성(RAG) 방식입니다. 캡션이 “로비에 자판기가 있다”고 알려 주면, 그 장면을 본 지점과 시각은 해당 기록에서 바로 읽을 수 있습니다. (출처: [3절의 입력 정의](https://openreview.net/pdf?id=8bxrbbOHsv#page=4) · [3.4절](https://openreview.net/pdf?id=8bxrbbOHsv#page=6))

평가는 주행 영상을 **오프라인으로 재생**해 진행했습니다. NaVQA의 위치 문항 71개, 시각·지속 시간 문항 39개, 예·아니요 문항 67개를 채점합니다. 위치와 시간은 평균 오차가 작을수록, 이진 문항은 정답률이 높을수록 좋습니다. 위치를 답하지 않으면 1,000 m, 시간을 답하지 않으면 1,000분을 오차로 부여합니다. 그래서 아래에서는 평균과 함께 답을 포기한 비율도 살펴봅니다. (출처: [4.1절](https://openreview.net/pdf?id=8bxrbbOHsv#page=6) · [부록 A.1](https://openreview.net/pdf?id=8bxrbbOHsv#page=14))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

3초마다 설명문 하나를 쌓는다면 로봇은 초당 약 0.333개를 처리해야 합니다. 저자들이 Jetson AGX Orin에서 130억 매개변수 모델로 측정한 기존 방식의 처리량은 초당 약 0.12개입니다. 기록을 읽는 쪽에서도 문제가 생깁니다. 외부 API 대신 로봇에서 실행할 수 있는 작은 언어 모델을 쓰면 위치를 묻는 질문의 상당수에 답하지 않습니다. (출처: [1절](https://openreview.net/pdf?id=8bxrbbOHsv#page=1))

저자들은 두 문제의 단서를 기록의 구조에서 찾습니다. 이웃한 화면에는 같은 물체가 반복되고, 멈춰 있는 동안에는 문장까지 반복됩니다. 반면 숫자는 캡션 앞에 별도 항목으로 붙어 있습니다. 질문에 답할 때 이 숫자를 꺼내 쓸 수 있다면 영상과 문장을 얼마나 압축해도 되는지 독립적으로 따져볼 수 있습니다. 2절은 기존 연구가 각 단계에서 어떤 정보를 보존하는지 살펴봅니다. (출처: [1절 후반](https://openreview.net/pdf?id=8bxrbbOHsv#page=2))

### 📖 **Chapter 2: Related Work**

**시공간 기억** 연구에서 ReMEmbR는 문장과 주행 기록을 함께 검색하고, DAAAM은 물체와 공간의 관계를 그래프로 구성합니다. 여기서 채점 기준의 차이가 생깁니다. 로봇이 복도에서 로비 안쪽 자판기를 봤다면 NaVQA가 정답으로 삼는 지점은 복도 쪽이고, OC-NaVQA에서는 로비 안쪽입니다. (출처: [2절](https://openreview.net/pdf?id=8bxrbbOHsv#page=3))

**시각 토큰 축소**에는 한 화면 안에서 중요한 부분을 고르거나 여러 화면의 특징을 합치는 방법이 있습니다. Chimera는 여러 시점을 보되, 남은 토큰 하나하나가 어느 한 프레임에서 왔는지 정할 수 있게 합니다. **저장 용량 관리**에서도 같은 원칙을 적용합니다. 중복 문장은 덜어내도 그때 로봇이 어디 있었는지는 남깁니다. 3절은 이 원칙을 적용할 수 있는지 실제 영상의 중복 정도부터 측정합니다. (출처: [2절의 토큰 축소](https://openreview.net/pdf?id=8bxrbbOHsv#page=3) · [저장 용량 관리](https://openreview.net/pdf?id=8bxrbbOHsv#page=4))

### 📖 **Chapter 3: CaRAMeL**

#### 3.1 Inter-frame redundancy in navigation footage

캠퍼스 영상 일곱 편에서 3,253개 구간의 연속 프레임을 분석했습니다. 두 벡터가 가리키는 방향이 비슷할수록 1에 가까워지는 코사인 유사도로 보면, 프레임 전체를 대표하는 벡터끼리는 0.994였습니다. 같은 격자 위치의 토큰끼리는 0.765, 상대 프레임 어디에서든 가장 닮은 토큰을 찾으면 0.840이었습니다. 로봇이 움직이면 자판기가 화면 안에 계속 있어도 화면에서 차지하는 자리는 달라집니다. (출처: [3.1절](https://openreview.net/pdf?id=8bxrbbOHsv#page=4) · [표 6](https://openreview.net/pdf?id=8bxrbbOHsv#page=15))

같은 위치에서 유사도가 0.95 이상인 쌍은 0.002%에 불과했습니다. 이 기준으로 중복을 제거하면 거의 줄지 않습니다. 그래서 한 프레임은 온전히 보존하고, 나머지에서 **상대적으로 많이 바뀐 위치**를 정해진 비율만큼 고릅니다. (출처: [3.1절](https://openreview.net/pdf?id=8bxrbbOHsv#page=4))

#### 3.2 Chimera token compression

![여섯 프레임을 세 장씩 나누고 첫 그룹의 변화 영역 세 곳에 원본 프레임을 배정해 네 개의 입력을 만드는 과정]({{ '/img/reviews/2026/caramel-paper-review/chimera.png' | relative_url }})

(a) 시간순 그룹 구성, (b) 영역별 원본 선택, (c) 캡션 모델로 보내는 네 입력입니다. 원문 그림 부분 발췌, 번역 없음. (출처: [CaRAMeL 그림 3, PDF 16쪽](https://openreview.net/pdf?id=8bxrbbOHsv#page=16) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

**1단계에서 그룹을 만듭니다.** 여섯 프레임 모두 시각 인코더 첫 층을 거칩니다. 세 장씩 두 그룹으로 나누고 각 그룹의 첫 장을 기준으로 둡니다. 이후의 조합은 픽셀 대신 이 층이 만들어 낸 특징 벡터를 사용합니다. (출처: [3.2절 1단계](https://openreview.net/pdf?id=8bxrbbOHsv#page=4))

**2단계에서 바뀐 위치를 고릅니다.** 그룹 $`g`$의 기준 프레임을 $`r_g`$, 나머지 중 한 장을 $`h_{g,j}`$로 씁니다. 격자 위치 $`\tau`$에서 기준과의 유사도를 계산한 뒤 가장 낮은 값을 남깁니다. (출처: [식 1](https://openreview.net/pdf?id=8bxrbbOHsv#page=5))

```math
S_g[j,\tau]=\cos(h_{g,j}[\tau],r_g[\tau]),\qquad
m_g[\tau]=\min_j S_g[j,\tau].
```

$`m_g`$가 작은 순서로 전체 위치의 70%를 선택합니다. 한순간이라도 기준에서 크게 벗어난 위치를 후보에 넣는 셈입니다. 이 70%는 합성할 화면에서 원본을 바꿀 비율입니다. 모델로 들어가는 화면의 장수는 그룹 수가 결정합니다. (출처: [3.2절 2·4단계](https://openreview.net/pdf?id=8bxrbbOHsv#page=5))

**3단계에서 이웃한 위치에 같은 시점을 배정합니다.** 격자의 상하좌우로 이어진 후보들을 영역 $`C`$로 묶습니다. 각 영역에 속한 위치 수 $`|C|`$로 유사도 합을 나눈 값이 가장 작은 프레임을 고릅니다. (출처: [식 2의 원본 선택 항](https://openreview.net/pdf?id=8bxrbbOHsv#page=5))

```math
j_g(C)=\arg\min_j \frac{1}{|C|}\sum_{\tau\in C} S_g[j,\tau].
```

평균은 원본을 고르는 데만 씁니다. 영역 전체에는 고른 프레임의 토큰을 그대로 넣고, 후보 밖에는 기준 토큰을 넣습니다. 덕분에 움직이는 물체의 인접한 부분을 서로 다른 시점에서 잘라 오는 일을 줄입니다. 이렇게 조립한 한 장이 Chimera입니다. (출처: [식 2](https://openreview.net/pdf?id=8bxrbbOHsv#page=5))

**4단계에서 남은 층을 통과합니다.** 그룹별로 기준 한 장과 Chimera 한 장만 보냅니다. 두 그룹이면 네 장, 한 그룹이면 두 장이므로 각각 784개와 392개 토큰이 됩니다. 다음 구간의 장면을 미리 볼 필요도 없습니다. (출처: [3.2절 4단계](https://openreview.net/pdf?id=8bxrbbOHsv#page=5))

#### 3.3 Caption compression under a physics gate

캡션은 배경과 배치를 담은 SCENE, 물체·사람·행동을 담은 OBJECTS로 나뉩니다. 새 캡션과 현재 묶음의 대표 문장을 비교할 때, 배경은 문장 벡터에서 부호가 일치하는 차원의 비율을 보고 물체는 코사인 유사도를 봅니다. 둘 다 비슷하면 중복 텍스트를 지우고, 배경만 같다면 새로 등장한 물체를 설명하는 문장을 살립니다. (출처: [3.3절](https://openreview.net/pdf?id=8bxrbbOHsv#page=5))

이제 주행 기록이 병합을 허용하는지 확인합니다. 구간 사이 이동 거리를 시간 차로 나눠 속도를 구하고, 속도 분포를 두 집단으로 가르는 Otsu 방법으로 정지와 이동을 판별합니다. 상태가 바뀌면 새 묶음을 시작합니다. 상태가 같아도 묶음의 중심에서 가장 먼 관측점까지의 거리가 정지 중 2 m, 이동 중 4 m를 넘으면 합치지 않습니다. 이 한도는 **묶음 안 관측점과 대표점의 거리**에만 적용됩니다. (출처: [3.3절](https://openreview.net/pdf?id=8bxrbbOHsv#page=5) · [저장 항목](https://openreview.net/pdf?id=8bxrbbOHsv#page=6))

#### 3.4 Evidence-grounded structured decoding

검색 결과에는 위치와 시각이 먼저 나오고 뒤에 장면 설명이 붙습니다. 묶인 기록은 대표 좌표로 중심점, 대표 시각으로 시작 시각을 씁니다. 언어 모델의 답을 받은 뒤 숫자 항목별로 적용하는 규칙을 원문 알고리즘 1에서 옮긴 의사코드입니다. (출처: [3.4절](https://openreview.net/pdf?id=8bxrbbOHsv#page=6) · [알고리즘 1](https://openreview.net/pdf?id=8bxrbbOHsv#page=24))

```text
입력은 질문, 기준 시각, 항목 종류, 검색 순서대로 나열한 기록, 모델의 답 a
각 기록의 점수 = 질문과 캡션에 공통으로 나타난 토큰 집합의 크기
선택 = 최고점 중 검색 순위가 가장 앞선 기록
위치라면
    a가 있으면 a를 반환하고, 없으면 선택한 기록의 좌표를 반환
시각이라면
    g = 기준 시각 - 선택한 기록의 시각
지속 시간이라면
    후보 = 점수가 양수인 기록들의 시각
    g = 후보의 최댓값 - 후보의 최솟값
a가 비었거나 g와 1분을 초과해 차이 나면 g를 반환
그 외에는 a를 반환
```

자판기를 봤을 때의 위치를 이미 답했다면 그대로 둡니다. 몇 분 전인지 묻는다면 기록 시각과 질문 기준 시각의 차이를 계산해 모델의 답과 대조합니다. 자판기 옆에 무엇이 있었는지처럼 문장을 읽어야 하는 질문은 계속 모델이 담당합니다. 4절은 이 구분을 실제 입력에서 하나씩 지워 가며 시험합니다. (출처: [3.4절](https://openreview.net/pdf?id=8bxrbbOHsv#page=6))

### 📖 **Chapter 4: Experiments**

#### 4.1 Setup

캠퍼스 주행 영상 2.7시간을 3,260개 구간으로 나눴습니다. VILA1.5-13B와 NVILA-Lite-8B가 캡션을 만들고, 로컬 Qwen·Llama와 API 모델 GPT-5-mini가 질문에 답합니다. 시각 토큰을 그대로 쓰는 조건, 일정 간격으로 프레임을 고르는 조건, 특징을 합치는 AOT·ToMe와 VisionZip, Chimera를 비교합니다. 표 1의 CaRAMeL은 시각 토큰을 그대로 쓸 때도 캡션 압축과 답변 보정을 적용합니다. (출처: [4.1절](https://openreview.net/pdf?id=8bxrbbOHsv#page=6) · [표 1](https://openreview.net/pdf?id=8bxrbbOHsv#page=8))

#### 4.2 Main results on NaVQA

Qwen3-8B로 읽은 기존 ReMEmbR의 위치 오차는 466 m, Chimera 784개를 적용한 CaRAMeL은 40.1 m였습니다. GPT-5-mini를 쓰면 표 1에서 ReMEmbR와 CaRAMeL은 각각 37 m와 34 m입니다. 이 비교에는 캡션 모델 차이도 있어, 각 요소의 효과는 4.4절의 통제 실험에서 더 분명해집니다. (출처: [표 1](https://openreview.net/pdf?id=8bxrbbOHsv#page=8))

물체 위치를 평가하는 OC-NaVQA에서는 GPT-5-mini를 쓴 CaRAMeL이 45.2 m, ReMEmbR 두 설정이 53.5 m와 55.9 m, DAAAM이 41.8 m입니다. 같은 추론 모델을 써도 물체의 공간 관계를 어떻게 기록하느냐에 따라 결과가 달라집니다. (출처: [표 21](https://openreview.net/pdf?id=8bxrbbOHsv#page=25))

다시 NaVQA에서 Qwen3-8B의 추론 모드를 켜고 시각 입력만 바꾼 결과입니다. 아래 표는 원문에서 전체 문항 집계 열을 발췌해 재구성했습니다. ±는 세 시드의 표준편차입니다. (출처: [표 1](https://openreview.net/pdf?id=8bxrbbOHsv#page=8))

| 방식 | 시각 토큰 | 위치 오차(m) | 시간 오차(분) | 이진 정답률 |
| --- | ---: | ---: | ---: | ---: |
| 시각 입력 유지 | 1,176 | 39.3 ± 9.5 | 2.42 ± 0.11 | 0.48 |
| 균일 추출 | 784 | 36.0 ± 3.6 | 2.61 ± 0.17 | 0.42 |
| AOT | 784 | 48.8 ± 15.7 | 2.40 ± 0.18 | 0.46 |
| ToMe | 784 | 39.5 ± 8.0 | 2.02 ± 0.16 | 0.49 |
| VisionZip | 784 | 39.0 ± 5.6 | 2.50 ± 0.08 | 0.49 |
| Chimera | 784 | 40.1 ± 4.7 | 2.03 ± 0.09 | 0.48 |
| Chimera | 392 | 44.4 ± 8.1 | 2.21 ± 0.11 | 0.42 |

위치 오차는 균일 추출이 더 작고 시간 오차는 ToMe와 Chimera가 가깝습니다. 이 표에서 비슷한 점수가 나온 방식들이 실제로 같은 내용을 기록했는지 알아보려면 답이 어디서 나왔는지부터 확인해야 합니다. (출처: [4.2~4.3절](https://openreview.net/pdf?id=8bxrbbOHsv#page=7))

#### 4.3 Answer provenance

검색 결과와 검색용 벡터를 고정하고 모델에 건네는 위치와 시각만 가렸습니다. 위치·시각 문항의 86~93%가 무응답으로 바뀌었습니다. 반대로 벡터는 남기고 캡션 본문을 지우면 수치 문항의 변화는 유의하지 않았지만(p = 0.85), 이진 정답률은 0.53에서 0.10으로 낮아졌습니다(p = 0.003). ‘자판기’를 찾아주는 벡터의 역할과 찾아온 문장을 읽는 역할을 구분한 실험입니다. (출처: [4.3절](https://openreview.net/pdf?id=8bxrbbOHsv#page=7) · [표 11](https://openreview.net/pdf?id=8bxrbbOHsv#page=21))

언어 모델을 빼고 질문 벡터로 기록 네 개를 검색한 뒤 규칙만 적용해도 NaVQA 위치 오차는 31.9 m였습니다. 반면 OC-NaVQA에서는 이 방식이 78.1 m, GPT-5-mini를 쓰면 45.2 m였습니다(p = 0.013). 저자들은 물체 위치를 찾아야 할 때 어떤 기록을 선택할지 판단하는 능력이 중요해진다고 해석합니다. (출처: [4.3절](https://openreview.net/pdf?id=8bxrbbOHsv#page=7))

#### 4.4 Component contribution

Chimera 784개로 만든 **동일한 기억**에서 Qwen3-8B의 자유 응답과 보정 후 응답을 비교하면 위치 무응답률이 45.1%에서 0.5%로, 평균 오차가 465.3 m에서 40.1 m로 내려갑니다. 시간 무응답률은 35%에서 0%로, 평균 오차는 351.9분에서 2.03분으로 변합니다. Llama-3.1-8B는 보정 후에도 위치 문항의 7%에 답하지 않았습니다. (출처: [표 2a](https://openreview.net/pdf?id=8bxrbbOHsv#page=9))

캡션을 압축하면 어떻게 될까요? 시각 토큰을 유지한 실험에서 검색 결과 네 개가 포괄하는 구간은 4개에서 평균 7.4개로 늘고, 입력 근거는 735토큰에서 943토큰으로 길어집니다. 원래 기록에서 똑같이 7.4개 구간을 가져오려면 1,360토큰이 필요합니다. 따라서 **같은 범위의 이력을 읽을 때** 31%를 아낍니다. (출처: [표 2b](https://openreview.net/pdf?id=8bxrbbOHsv#page=9))

#### 4.5 Caption-level evaluation

저자들은 일곱 영상에서 100개씩 구간을 뽑았습니다. 사람이 없는 158개 구간에서 사람을 언급하면 환각으로, 생성 한도까지 같은 구절을 반복하면 문장 생성 붕괴로 셌습니다. 사람 유무가 불확실한 65건은 직접 검토해 14건을 수정했습니다. (출처: [4.5절](https://openreview.net/pdf?id=8bxrbbOHsv#page=9))

VILA1.5-13B의 환각률은 원본 입력 3.2%, 784토큰에서 AOT 12.0%, ToMe 19.6%였습니다. 표 3의 Chimera **3.8%**는 30장 중 서로 가장 덜 닮은 여섯 장을 썼을 때입니다. 표 1처럼 균일하게 뽑은 여섯 장으로는 **5.7%**입니다. 균일 입력으로 평가한 Chimera의 생성 붕괴는 700건 중 0건이었습니다. 작은 NVILA-Lite-8B에서는 원본과 Chimera의 환각률이 모두 4.4%였습니다. (출처: [표 3과 각주](https://openreview.net/pdf?id=8bxrbbOHsv#page=10))

#### 4.6 Efficiency and on-device feasibility

![세 가지 시각 토큰 수에 대해 동시 처리 구간 수에 따른 초당 캡션 처리량과 장치 메모리 점유량을 비교한 그래프]({{ '/img/reviews/2026/caramel-paper-review/throughput.png' | relative_url }})

Jetson AGX Orin에서 배치 크기에 따른 (a) 처리량과 (b) 메모리 점유량입니다. 원문 그림 부분 발췌, 번역 없음. (출처: [CaRAMeL 그림 2, PDF 10쪽](https://openreview.net/pdf?id=8bxrbbOHsv#page=10) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

한 구간씩 처리할 때 영상 인코딩과 입력을 미리 계산하는 단계는 3.09초에서 1.59초로 줄었습니다. 문장을 생성하는 데만 약 24초가 걸려 전체 지연은 26.73초에서 25.84초로 줄었습니다. 반면 구간이 하나 늘 때 필요한 메모리가 1.61 GiB에서 1.43 GiB로 줄면서 여러 구간을 동시에 처리하기 쉬워졌습니다. 최대 처리량은 초당 0.121개에서 0.168개로 **1.39배**가 됩니다. (출처: [표 13](https://openreview.net/pdf?id=8bxrbbOHsv#page=21))

### 📖 **Chapter 5: Conclusion**

저자들은 위치와 시각을 보존하면서 시각 토큰을 3분의 1, 저장 항목을 약 40% 줄였다고 정리합니다. 후속 방향으로 여러 조건을 결합한 질문, 재방문 기록 묶기, 더 다양한 환경에서의 평가를 제시합니다. (출처: [5절](https://openreview.net/pdf?id=8bxrbbOHsv#page=10))

이어 원고 편집과 표 정리에 생성형 AI를 활용했고 저자들이 원자료와 대조했다고 밝힙니다. 사람의 신원은 판별하지 않았으며 관측 위치와 시각을 보관할 때 접근 권한을 고려해야 한다고 설명합니다. 코드, 압축 전후 저장소, 평가 스크립트는 출판 시 공개할 계획이라고 명시했습니다. 참고문헌 다음에 실험 조건과 추가 검증이 이어집니다. (출처: [AI 사용·윤리·재현성 선언](https://openreview.net/pdf?id=8bxrbbOHsv#page=11))

### 📖 **Chapter A: Appendix**

#### A.1~A.5 실험 설정과 영상 압축의 근거

**A.1 실험 설정**에서는 같은 질문끼리 대응시켜 비교합니다. 시간 39문항은 시각 30개와 지속 시간 9개를 합한 값입니다. 이진 문항은 예·아니요로 해석할 수 없는 답도 오답으로 세고 자유 서술 문항은 수치 집계에서 제외합니다. **A.2 Llama-3.1-8B**에서는 중기 또는 장기 질문 하나의 큰 오차 때문에 평균 시간 오차가 20분을 넘는 조건들을 설명합니다. (출처: [부록 A.1~A.2](https://openreview.net/pdf?id=8bxrbbOHsv#page=14) · [표 4](https://openreview.net/pdf?id=8bxrbbOHsv#page=15))

**A.3 설정표**에서 문장 중복 판별에는 384차원 all-MiniLM-L6-v2, 검색에는 1,024차원 mxbai-embed-large-v1을 사용합니다. **A.4 중복 측정**에서 무작위로 짝지은 토큰의 유사도는 0.420입니다. 같은 위치끼리의 0.765가 어느 정도 높은지 판단하는 기준입니다. (출처: [표 5~6](https://openreview.net/pdf?id=8bxrbbOHsv#page=15))

**A.5 영상 코덱과의 대응**에서 기준 한 장은 독립적으로 저장하는 I 프레임에 해당합니다. Chimera는 기준 화면에 덜 담긴 부분을 전달하려고 가장 차이가 큰 영역을 가져옵니다. 조합은 인코더 안에서 끝나므로 뒤에서 영상을 복원할 필요가 없습니다. (출처: [표 7](https://openreview.net/pdf?id=8bxrbbOHsv#page=16))

#### A.6~A.10 캡션을 묶는 규칙과 저장 비용

**A.6 압축 규칙**은 아래 순서로 처음 만족하는 조건을 적용합니다. 표는 식 3의 기본값을 재구성했습니다. 실제 실험에서는 각 영상의 첫 20쌍에서 구한 평균과 표준편차로 경계를 조정합니다. (출처: [식 3](https://openreview.net/pdf?id=8bxrbbOHsv#page=17))

| 처리 | 장면 부호 일치율 | 물체 유사도 | 동작 |
| --- | ---: | ---: | --- |
| PRUNE | 0.85 이상 | 0.95 이상 | 새 중복 문장을 생략합니다. |
| DEDUP | 0.80 이상 | 0.90 이상 | 비슷한 문장 무리마다 가장 긴 문장을 남깁니다. |
| MERGE | 0.77 이상 | 0.85 미만 | 배경은 유지하고 물체 설명을 갱신합니다. |
| KEEP | 그 외 | 해당 없음 | 별도 기록을 유지합니다. |

**A.7 중복도**에서 인접한 배경 설명의 평균 코사인 유사도는 0.802, 물체 설명은 0.626입니다. **A.8 압축 전후 비교**에서 Chimera는 세 추론 모델 모두 단일 실행의 위치·시간 오차가 줄었지만, AOT와 시각 입력을 유지한 조건에서는 변화 방향이 달랐습니다. (출처: [그림 4](https://openreview.net/pdf?id=8bxrbbOHsv#page=17) · [표 8](https://openreview.net/pdf?id=8bxrbbOHsv#page=18))

**A.9 저장 용량**은 초기 복원 단계를 포함한 버전에서 15.57 MB에서 9.86 MB로 줄었습니다. 절감량의 95%가 검색 벡터에서 나왔고 색인 구조는 제외했습니다. **A.10 사례**에서는 빈 복도 끝에 사람이 있다고 잘못 쓰는 경우와 행인들의 옷차림을 반복해 나열하는 경우를 보여 줍니다. 각각 환각과 생성 붕괴의 예입니다. (출처: [부록 A.9~A.10](https://openreview.net/pdf?id=8bxrbbOHsv#page=18) · [표 9](https://openreview.net/pdf?id=8bxrbbOHsv#page=19) · [표 10](https://openreview.net/pdf?id=8bxrbbOHsv#page=20))

#### A.11~A.16 구성 요소와 측정 조건

**A.11 추가 대조 실험**에서는 위치와 시각을 숨겨도 지속 시간은 아홉 문항 중 최대 두 건만 무응답이었습니다. 반면 검색 벡터를 무작위로 바꾸면 관련 기록을 찾기 어려워집니다. 원본 프레임을 고르는 단위도 중요했습니다. Qwen3-8B의 장기 질문 위치 오차는 격자 칸마다 선택하면 84 m, 연결 영역마다 선택하면 48 m였습니다. (출처: [부록 A.11](https://openreview.net/pdf?id=8bxrbbOHsv#page=18) · [표 11~12](https://openreview.net/pdf?id=8bxrbbOHsv#page=21))

중복 판별용 벡터의 차원을 늘리면 같은 임계값에서도 압축률이 달라졌습니다. 묶음의 공간 범위까지 고려한 재정렬은 일관된 이득이 없었고 대표 시각은 관측이 시작된 때가 적합했습니다. 그룹 수와 생성 붕괴의 연관성은 유의하지 않았으며, 초기 설계의 프레임 복원 단계는 추가 연산에 비해 캡션 품질 차이가 뚜렷하지 않아 뺐습니다. (출처: [부록 A.11의 추가 설정](https://openreview.net/pdf?id=8bxrbbOHsv#page=19) · [복원 단계](https://openreview.net/pdf?id=8bxrbbOHsv#page=21))

**A.12 장치 실측**에서는 준비 실행 후 배치마다 세 번 측정했습니다. 784토큰에서 성공한 최대 배치는 21개지만 처리량이 가장 높았던 배치는 16개였습니다. Qwen3-8B의 추론 모드를 켜면 질문 한 건에 단독 실행 시 164초, 캡션 생성과 동시 실행 시 403초가 걸렸습니다. 캡션 모델을 4비트로 양자화한 조건에서는 한 구간을 17.6초에 처리했습니다. (출처: [표 13](https://openreview.net/pdf?id=8bxrbbOHsv#page=21) · [부록 A.12와 표 14](https://openreview.net/pdf?id=8bxrbbOHsv#page=22))

**A.13 데이터센터 GPU**에서 영상 인코더만 측정하면 구간당 28.24 ms에서 23.48 ms로 줄었습니다. **A.14 GPT-5-mini 재실행**에서 784토큰의 위치 오차는 34.4 m와 40.4 m였습니다. 본문의 37.4 m는 이 두 값의 평균입니다. (출처: [표 15](https://openreview.net/pdf?id=8bxrbbOHsv#page=22) · [표 16](https://openreview.net/pdf?id=8bxrbbOHsv#page=23))

**A.15 연결 영역 통계**에서 변경 비율이 70%일 때 가장 큰 영역은 선택한 칸의 90.8%를 차지합니다. 무작위로 골라도 94.8%입니다. 비율을 30%로 낮추면 57.4% 대 6.3%로 차이가 드러납니다. **A.16 속도 경계 보정**에서 전체 영상으로 경계를 정하는 대신 관측할 때마다 갱신하면 저장 항목 감소율은 39.5%에서 28.8%로 바뀌었습니다. 어느 조건에서도 반경 4 m를 넘긴 묶음은 없었습니다. (출처: [표 17~18](https://openreview.net/pdf?id=8bxrbbOHsv#page=23))

#### A.17~A.22 답변 보정과 추가 평가

**A.17 보정 규칙 분해**에서 GPT-5-mini가 선택한 위치까지 일괄 교체하면 오차가 40.4 m에서 54.8 m로 커집니다. Qwen3-8B에 답변을 거부하지 말라고 지시해도 위치 무응답이 37.1% 남았습니다. JSON 형식으로 숫자를 강제하면 무응답은 사라지지만 시간 오차는 3.49분으로, 기록을 대조한 2.03분보다 컸습니다. 언어 모델 없이 검색할 때는 상위 한 건만 쓰면 34.8 m, 네 건을 쓰면 31.9 m였습니다. (출처: [표 19~20과 검색 대조 실험](https://openreview.net/pdf?id=8bxrbbOHsv#page=24))

**A.18 OC-NaVQA**는 전체 영상의 기록을 열어 두고 210문항을 다룹니다. 기억에 포함된 시간은 평균 7.2분에서 17.1분으로 늘어납니다. **A.19 구축 비용**은 같은 GPU에서 13.7분짜리 영상 한 편으로 비교했습니다. CaRAMeL과 DAAAM은 각각 14.1분과 54.1분, GPU 에너지는 44.9 Wh와 90.7 Wh를 썼습니다. 최대 GPU 메모리는 각각 34.7 GiB와 28.4 GiB로 CaRAMeL 쪽이 더 컸습니다. (출처: [표 21~22](https://openreview.net/pdf?id=8bxrbbOHsv#page=25))

**A.20 잠깐 나타난 사람**을 평가한 사전 등록 실험은 균일 추출로 빠진 프레임에만 사람이 보이는 구간을 골랐습니다. 392토큰에서 124개 중 사람을 언급한 비율은 Chimera 41.9%, 균일 추출 31.5%였습니다(p = 0.018). 784토큰의 74개 구간에서는 25.7% 대 36.5%로 방향이 바뀌었고 차이는 유의하지 않았습니다(p = 0.077). (출처: [부록 A.20](https://openreview.net/pdf?id=8bxrbbOHsv#page=25))

**A.21 공통 응답 문항**만 놓고 보면 자유 응답에서 Qwen3-8B와 GPT-5-mini의 평균 위치 오차는 35.1 m와 32.5 m였습니다. **A.22 세 요소의 조합 실험**에서는 각각을 켜거나 끈 여덟 조건을 비교했습니다. 벌점을 포함한 점수 개선은 주로 답변 보정에서 나왔습니다. 시각 토큰과 캡션을 모두 유지한 ReMEmbR에 보정만 추가해도 Qwen3-8B의 위치 무응답은 44%에서 0%로, 오차는 462.0 m에서 38.1 m로 줄었습니다. (출처: [표 23](https://openreview.net/pdf?id=8bxrbbOHsv#page=25) · [표 24](https://openreview.net/pdf?id=8bxrbbOHsv#page=26))

## 실험 결과 심층 분석

**465.3 m에서 40.1 m로 줄어든 이유**를 살펴보겠습니다. 표 2a의 자유 응답 무응답률 45.1%에 벌점 1,000 m를 곱하면 전체 평균 중 약 451 m가 무응답에서 나옵니다. 무응답률이 0.5%로 내려가면 그 몫은 약 5 m입니다. 반올림한 비율로 계산한 근삿값이지만, 로봇이 매번 수백 미터씩 위치를 잘못 짚었다고 해석하면 안 되는 이유가 보입니다. (출처: [표 2a](https://openreview.net/pdf?id=8bxrbbOHsv#page=9) · [채점 규칙](https://openreview.net/pdf?id=8bxrbbOHsv#page=14))

같은 검색 결과와 모델 출력을 고정한 표 19에서는 Qwen3-8B 첫 시드의 빈 위치만 채웠을 때와 보정 절차 전체를 적용했을 때 모두 37.5 m입니다. 반면 시간 오차는 각각 3.31분과 1.85분입니다. 위치는 빈칸을 채우는 데서 개선이 끝나고, 시간은 이미 쓴 값도 점검하는 절차가 작용합니다. (출처: [표 19](https://openreview.net/pdf?id=8bxrbbOHsv#page=24))

저자들은 질문별 대응을 유지한 부트스트랩 95% 신뢰구간과 Wilcoxon 검정을 사용했다고 설명합니다. Qwen3-8B 세 시드와 GPT-5-mini 두 실행의 위치 오차 40.1 m 대 37.4 m(p = 0.64), 시간 오차 2.03분 대 1.79분(p = 0.23)의 차이는 통계적으로 유의하지 않았습니다. 이 두 차이의 구체적인 신뢰구간 경계값은 논문에 보고되지 않았습니다. 두 모델이 모든 과제에서 동등하다고 단정하기는 어렵습니다. 물체 좌표를 채점한 표 21의 같은 784토큰 조건에서는 각각 57.1 m와 45.2 m였습니다. (출처: [4.1절](https://openreview.net/pdf?id=8bxrbbOHsv#page=6) · [부록 A.14](https://openreview.net/pdf?id=8bxrbbOHsv#page=22) · [표 21](https://openreview.net/pdf?id=8bxrbbOHsv#page=25))

## 기술적 함의와 응용

장치에 적용할 때 눈여겨볼 숫자는 영상이 들어오는 속도입니다. 3초마다 구간 하나가 생기면 초당 약 0.333개를 처리해야 합니다. 논문에서 FP16으로 구동한 VILA1.5-13B는 392토큰으로 줄였을 때도 최대 초당 0.221개를 처리했습니다. 이 측정에서 확인되는 이점은 한정된 메모리에서 같은 시간에 더 많은 기록을 만든다는 것입니다. 실험은 녹화 영상을 재생한 조건이므로 실제 주행 중 모든 구간을 실시간으로 처리했다고 해석할 수는 없습니다. (출처: [4.1절](https://openreview.net/pdf?id=8bxrbbOHsv#page=6) · [표 13](https://openreview.net/pdf?id=8bxrbbOHsv#page=21) · [부록 A.12](https://openreview.net/pdf?id=8bxrbbOHsv#page=22))

처음 질문으로 돌아가 보겠습니다. “아까 자판기 어디서 봤지?”에 답하려면 먼저 자판기를 언급한 장면을 찾아야 합니다. 그때 로봇이 선 곳과 지난 시간은 기록에서 읽을 수 있습니다. “그럼 자판기는 정확히 어디에 있지?”라는 다음 질문에서는 관측 지점과 물체가 있는 곳의 차이가 중요해집니다. CaRAMeL의 실험이 보여 주는 설계상의 교훈은 **무엇을 봤는지 찾는 일, 관측값을 읽는 일, 물체의 위치를 판단하는 일을 구분해 평가해야 한다**는 것입니다. (출처: [4.3절](https://openreview.net/pdf?id=8bxrbbOHsv#page=7) · [부록 A.18](https://openreview.net/pdf?id=8bxrbbOHsv#page=25))
