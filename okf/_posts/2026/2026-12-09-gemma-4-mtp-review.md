---
type: "Paper Review"
title: "[Paper Review] Gemma 4의 G-MTP — 초안 토큰을 더 많이 맞혀도 느려지는 이유"
description: "Gemma 4의 G-MTP가 타깃 모델의 캐시를 재사용해 여러 토큰을 예측하고, 초안 길이와 미세조정이 수락률과 실제 생성 속도에 미치는 영향을 살펴봅니다."
date: "2026-12-09"
tags:
  - "Paper Review"
  - "NLP"
  - "딥러닝"
  - "머신러닝"
  - "Google"
resource: "https://arxiv.org/abs/2611.25813v1"
generated:
  by: "process:blog-review"
  at: "2026-12-09T06:04:16+09:00"
sources:
  - id: "arxiv:2611.25813v1"
    resource: "https://arxiv.org/abs/2611.25813v1"
    title: "Efficient and Robust Drafting with Multi-Token Prediction"
    author: "Filippo Galgani, Ziwei Ji, Omri Homburger, Ganesh Jawahar, Michelle Ramanovich, Ivan Korotkov, Luciano Martins, Utku Evci, Edouard Yvinec, Pooja Consul, Vivek Kumar, Tal Schuster"
status: "stable"
year: "2026"
analyzed_at: "2026-12-09T06:00:44+09:00"
source_authors:
  - "Filippo Galgani"
  - "Ziwei Ji"
  - "Omri Homburger"
  - "Ganesh Jawahar"
  - "Michelle Ramanovich"
  - "Ivan Korotkov"
  - "Luciano Martins"
  - "Utku Evci"
  - "Edouard Yvinec"
  - "Pooja Consul"
  - "Vivek Kumar"
  - "Tal Schuster"
source_id: "2611.25813"
source_revision: "2611.25813v1"
source_title: "Efficient and Robust Drafting with Multi-Token Prediction"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.25813v1"
visual_sources:
  - path: "/img/reviews/2026/gemma-4-mtp-review/figure-1-architecture.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.25813v1#S3.F1"
    caption: "토큰 임베딩과 타깃의 마지막 은닉 상태를 결합해 공유 G-MTP 블록으로 보냅니다. Galgani 외, 그림 1, PDF 3쪽, 여백 재단, CC BY 4.0."
    page: 3
    figure: 1
  - path: "/img/reviews/2026/gemma-4-mtp-review/figure-2-draft-steps.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.25813v1#S3.F2"
    caption: "연속 초안 단계가 위치 p1과 같은 타깃 KV 캐시를 사용합니다. Galgani 외, 그림 2, PDF 4쪽, 여백 재단, CC BY 4.0."
    page: 4
    figure: 2
  - path: "/img/reviews/2026/gemma-4-mtp-review/figure-3-lookahead.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.25813v1#A1.F3"
    caption: "왼쪽은 초안 길이별 블록 효율, 오른쪽은 같은 모델의 초당 출력 토큰 수입니다. Galgani 외, 그림 3, PDF 13쪽, 여백 재단, CC BY 4.0."
    page: 13
    figure: 3
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/0mvlpF2cqE8"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=0mvlpF2cqE8">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

언어 모델이 문장을 생성할 때는 직전에 고른 토큰이 다음 계산의 입력이 됩니다. 매번 큰 모델을 호출하는 비용을 줄이기 위해 **추측 디코딩(speculative decoding)**은 작은 모델에 앞으로 나올 토큰 여러 개를 먼저 예상하게 하고, 큰 모델에 한 번에 검증을 맡깁니다. 초안이 잘 맞으면 큰 모델을 덜 부릅니다. 다만 초안을 만드는 시간도 내고, 틀린 부분은 버려야 합니다. Filippo Galgani 외 연구진은 이 두 비용을 Gemma 4의 구조 안에서 줄이는 방법을 제안합니다. (출처: [arXiv 2611.25813v1](https://arxiv.org/abs/2611.25813v1) · [1절](https://arxiv.org/html/2611.25813v1#S1))

**G-MTP**는 여러 토큰을 예상하는 Multi-Token Prediction을 4층 Transformer 하나로 수행합니다. 타깃 모델의 마지막 은닉 상태를 첫 입력에 넣고, 타깃이 이미 계산한 KV 캐시를 초안 단계에서 참조합니다. 소형 변형에서는 어휘를 묶음으로 나눠 유력한 묶음만 세밀하게 계산합니다. 아래에서는 2026년 11월 19일 UTC에 제출된 v1 원문을 기준으로 아키텍처와 실험을 읽습니다. (출처: [버전·제출 이력](https://arxiv.org/abs/2611.25813v1) · [3절](https://arxiv.org/html/2611.25813v1#S3))

| 원문 순서 | 살펴볼 내용 |
| --- | --- |
| 1. Introduction | 큰 모델의 반복 호출과 별도 초안 모델이 더하는 비용 |
| 2. Related Work | 병렬·순차 초안과 상태 공유, 분포 적응 |
| 3. Methodology and Architecture | 타깃 활성값 주입, 캐시 공유, 어휘 군집 투영 |
| 4. Experimental Results | 서버와 모바일에서 실제 생성 처리량 측정 |
| 5. Speculative Decoding Adaptation via Multi-Token Prediction Distillation | 도메인 미세조정 후 초안 모델 다시 맞추기 |
| 6. Discussion and Conclusion · Acknowledgments · References | 결론, 연구 범위와 공개 자료, 참고 연구 |
| Appendix A | 초안 길이·배치 크기, 스마트폰 GPU, 미세조정과 평가 지표 |

## 핵심 기여와 혁신성

- **공유하는 4층 초안 블록.** 블록 하나가 직전 토큰과 내부 상태를 받아 다음 후보를 내고, 같은 블록으로 다시 이어갑니다. 학습 때는 세 토큰을 내다봤고, 서버와 도메인 실험에서는 더 긴 초안도 평가했습니다. (출처: [1절](https://arxiv.org/html/2611.25813v1#S1) · [3절](https://arxiv.org/html/2611.25813v1#S3) · [부록 A.1](https://arxiv.org/html/2611.25813v1#A1.SS1))
- **타깃이 만든 상태 재사용.** 첫 후보를 만들 때 타깃의 마지막 은닉 상태를 가져옵니다. 또 초안 블록이 타깃 KV 캐시를 직접 읽어 초안 모델만을 위한 프롬프트 처리와 캐시 복제를 피합니다. 검증 전 후보 사이의 순서는 재귀적으로 넘기는 은닉 상태에 반영됩니다. (출처: [3.1절](https://arxiv.org/html/2611.25813v1#S3.SS1) · [3.2절](https://arxiv.org/html/2611.25813v1#S3.SS2))
- **어휘 투영 비용과 분포 변화에 대응.** 작은 초안에서는 어휘 전체의 점수를 계산하는 마지막 연산도 부담입니다. G-MTP는 유력한 어휘 군집을 골라 점수를 계산하고, 서비스 도메인에 맞춰 타깃을 조정한 다음에는 증류로 초안과 타깃이 다시 비슷한 예측을 하도록 학습합니다. (출처: [3.3절](https://arxiv.org/html/2611.25813v1#S3.SS3) · [5절](https://arxiv.org/html/2611.25813v1#S5))

## 기술적 세부사항

**한 번의 검증에 몇 토큰을 확정하나.** 초안 길이 $`\gamma`$는 검증 전까지 제안하는 토큰 수입니다. 설명을 위해 탐욕 디코딩으로 세 후보를 제안한다고 해보겠습니다. 앞의 두 후보가 타깃의 선택과 같고 셋째에서 다르면, 일치한 두 토큰과 그 위치에서 타깃이 고른 한 토큰을 확정합니다. 다음 라운드는 여기서 시작합니다. 이 라운드의 수락 비율은 2/3, 타깃 호출당 확정 토큰은 3입니다. 초안 작성 및 검증에 걸린 시간까지 더해야 초당 출력 토큰 수를 알 수 있습니다. (출처: [3절의 병렬 검증](https://arxiv.org/html/2611.25813v1#S3) · [부록 A.3.3](https://arxiv.org/html/2611.25813v1#A1.SS3.SSS3))

**프롬프트 처리와 토큰 생성.** 프리필(prefill)은 입력 프롬프트를 읽고 어텐션에 쓸 키와 값(KV)을 준비하는 단계입니다. 디코딩에서는 이전 문맥을 매번 처음부터 읽는 대신 그 KV 캐시를 조회합니다. G-MTP가 생략하는 것은 별도 초안 모델의 프리필과 그에 따른 KV 캐시입니다. 타깃의 프리필과 검증은 여전히 수행하며, 초안 블록 역시 단계마다 어텐션과 출력 투영을 계산합니다. 서버 벤치마크와 모바일 표는 디코딩 처리량을 비교하므로, 배수를 첫 토큰까지의 시간에 그대로 적용할 수 없습니다. (출처: [3.2절](https://arxiv.org/html/2611.25813v1#S3.SS2) · [4절](https://arxiv.org/html/2611.25813v1#S4) · [부록 A.2](https://arxiv.org/html/2611.25813v1#A1.SS2))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

큰 Transformer가 토큰 하나를 만들 때마다 전체 순전파를 수행하면 하드웨어가 처리할 수 있는 연산을 충분히 묶기 어렵고, 메모리에서 가중치를 반복해서 읽는 비용이 커집니다. 독립적인 소형 초안 모델은 타깃 호출을 줄이는 대신 입력 문맥을 다시 처리합니다. 서버에서는 이 중복이 처리량에 영향을 주고, 모바일에서는 별도 캐시를 두는 메모리 부담도 생깁니다. (출처: [1절](https://arxiv.org/html/2611.25813v1#S1))

서론은 이 부담을 초안 생성의 각 부분에 대응시킵니다. 하나의 4층 블록을 여러 단계에서 공유해 가중치 수를 줄이고, 타깃 내부 활성값과 KV 캐시를 재사용해 문맥을 전달합니다. 마무리 출력에서는 군집 투영으로 어휘 계산량을 줄입니다. 타깃이 미세조정되면 과거 분포를 학습한 초안 모델과 예측이 어긋날 수 있으므로, 저자들은 적은 파라미터만 갱신하는 적응 절차까지 다룹니다. (출처: [1절](https://arxiv.org/html/2611.25813v1#S1) · [5절](https://arxiv.org/html/2611.25813v1#S5))

### 📖 **Chapter 2: Related Work**

Medusa와 같은 병렬 계열은 여러 위치의 후보를 동시에 구합니다. 논문이 비교에 넣은 DFlash도 병렬 초안의 지연을 줄이는 데 초점을 둡니다. EAGLE 계열과 G-MTP의 순차적 접근에서는 앞에서 선택한 후보가 다음 후보 계산에 들어갑니다. 초안에 여러 단계가 필요하지만, 앞 토큰의 실제 선택에 맞춰 다음 후보를 바꿀 수 있습니다. G-MTP는 FastMTP와 마찬가지로 같은 블록의 가중치를 단계마다 다시 사용합니다. (출처: [2절](https://arxiv.org/html/2611.25813v1#S2) · [표 2](https://arxiv.org/html/2611.25813v1#S4.T2))

한 은닉 상태에서 여러 토큰이 충분히 그럴듯할 수 있습니다. 이미 선택된 토큰을 함께 알려주는 EAGLE의 아이디어를 반영해, G-MTP는 타깃의 은닉 상태에 새로 뽑은 토큰 임베딩을 결합합니다. 이어지는 3절은 이 상태를 초안 입력으로 바꾸는 투영, 미리 계산한 타깃 캐시를 공유하는 어텐션, 후보 어휘 계산을 차례로 설명합니다. (출처: [2절](https://arxiv.org/html/2611.25813v1#S2) · [3.1절](https://arxiv.org/html/2611.25813v1#S3.SS1))

### 📖 **Chapter 3: Methodology and Architecture**

**3.1 타깃 활성값을 첫 초안 입력에 넣습니다.** 타깃이 위치 $`t`$까지 읽은 뒤 새 토큰 $`x_{t+1}`$을 뽑았다고 합시다. $`e(x_{t+1})`$은 그 토큰의 타깃 임베딩이고, $`h_t^{(L)}`$은 타깃 마지막 RMSNorm 뒤의 은닉 상태입니다. 두 벡터를 연결($`\parallel`$)한 뒤, $`W_{\text{down}}`$으로 큰 타깃 차원 두 개를 작은 초안 차원으로 줄입니다. 식 (1)에서 $`z_1`$은 앞으로 첫 후보인 $`x_{t+2}`$를 제안하는 데 쓰는 입력입니다. (출처: [식 1](https://arxiv.org/html/2611.25813v1#S3.E1) · [3.1절](https://arxiv.org/html/2611.25813v1#S3.SS1))

```math
z_{1} = W_{\text{down}}\left[e(x_{t+1})\parallel h_t^{(L)}\right]
```

![토큰 임베딩과 타깃 은닉 상태를 연결해 축소하고 공유 초안 블록이 타깃 KV 캐시를 읽는 구조]({{ '/img/reviews/2026/gemma-4-mtp-review/figure-1-architecture.png' | relative_url }})

Galgani 외의 그림 1은 입력 결합, 타깃 캐시 참조, 초안 블록의 재사용을 보여줍니다. 원문 PDF 3쪽의 그림 영역을 재단했습니다. (출처: [그림 1](https://arxiv.org/html/2611.25813v1#S3.F1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

식 (2)의 공유 Transformer는 단계 $`k`$의 입력 $`z_k`$를 쿼리 쪽에 쓰고, 타깃의 $`K_{\text{backbone}}`$과 $`V_{\text{backbone}}`$을 키와 값으로 읽습니다. 출력 $`h_{t+k}^{(\text{draft})}`$는 초안의 마지막 RMSNorm 뒤에 얻는 은닉 상태입니다. 이 상태로 새 후보의 어휘 점수를 계산합니다. (출처: [식 2](https://arxiv.org/html/2611.25813v1#S3.E2))

```math
h_{t+k}^{(\text{draft})} =
\mathrm{Transformer}_{\text{draft}}\left(z_k, K_{\text{backbone}}, V_{\text{backbone}}\right)
```

다음 단계부터는 타깃이 후보를 아직 검증하지 않았으므로 타깃의 새 활성값을 구할 수 없습니다. 식 (3)은 이미 제안된 토큰 $`\tilde{x}_{t+k}`$의 임베딩과 이전 초안 상태를 사용합니다. 작은 초안 상태는 $`W_{\text{up}}`$으로 타깃 차원에 올려 임베딩과 연결하고, $`W_{\text{down}}`$으로 다시 줄입니다. 이 재귀가 후보 토큰 사이의 연결을 유지합니다. (출처: [식 3](https://arxiv.org/html/2611.25813v1#S3.E3) · [그림 2](https://arxiv.org/html/2611.25813v1#S3.F2))

```math
z_{k} = W_{\text{down}}\left[e(\tilde{x}_{t+k})\parallel W_{\text{up}}\,h_{t+k-1}^{(\text{draft})}\right],
\qquad k>1
```

**3.2 초안 단계마다 같은 캐시를 읽습니다.** 초안 블록의 앞 세 층은 타깃에서 KV가 마지막으로 채워진 로컬 어텐션 층을 참조하고, 네 번째 층은 마지막 글로벌 어텐션 KV를 봅니다. 로컬 어텐션은 정해진 범위의 토큰을, 글로벌 어텐션은 전체 문맥을 참조합니다. E2B와 E4B에서는 타깃 자체가 층 사이에 KV를 공유하므로 마지막으로 실제 KV를 채운 층과 모델의 최종 층이 다를 수 있습니다. (출처: [3.2절](https://arxiv.org/html/2611.25813v1#S3.SS2))

한 라운드에서 초안이 참조하는 KV는 검증 전에 만들어진 스냅샷입니다. 그림 2에서 후보 위치가 $`t_2`$, $`t_3`$로 바뀌어도 초안 쿼리의 위치 인코딩은 같은 $`p_1`$을 씁니다. 대신 토큰 임베딩과 직전 은닉 상태가 바뀌면서 순서가 반영됩니다. 층마다 쿼리도 갱신되므로, 같은 키와 값을 읽더라도 각 층의 어텐션은 달라질 수 있습니다. (출처: [3.2절](https://arxiv.org/html/2611.25813v1#S3.SS2) · [그림 2](https://arxiv.org/html/2611.25813v1#S3.F2))

![회색 타깃 모델의 KV 캐시와 위치 p1을 차례로 참조하는 파란색 초안 단계 두 개]({{ '/img/reviews/2026/gemma-4-mtp-review/figure-2-draft-steps.png' | relative_url }})

Galgani 외의 그림 2에서 회색은 타깃, 파란색은 연속 초안 단계입니다. 원문 PDF 4쪽의 그림 영역을 재단했습니다. (출처: [그림 2](https://arxiv.org/html/2611.25813v1#S3.F2) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

**3.3 어휘를 묶어 유력한 토큰만 점수화합니다.** 262,144개 토큰 모두에 점수를 부여하면 매 단계에 $`262{,}144\,d_{\text{draft}}`$ 규모의 곱셈·누산이 필요합니다. 저자들은 사전에 균형 K-means로 출력 가중치를 128개 토큰씩 2,048개 묶음으로 만듭니다. 추론 때는 묶음의 대표 벡터 2,048개에 점수를 매기고, 상위 32개 묶음에 속한 4,096개 토큰만 정확히 점수화합니다. 계산 규모는 $`(2{,}048+4{,}096)d_{\text{draft}}`$가 되어 이 연산에 한해 약 43분의 1로 줄어듭니다. 3.3절은 토큰 적중률 97% 초과를 보고합니다. 이 적중률은 4절의 타깃 검증에서 후보가 수락된 비율과 다른 값입니다. (출처: [3.3절](https://arxiv.org/html/2611.25813v1#S3.SS3) · [표 3](https://arxiv.org/html/2611.25813v1#S4.T3))

### 📖 **Chapter 4: Experimental Results**

**서버의 Gemma 4 다섯 변형.** 초안 블록은 로컬 3층·글로벌 1층, 피드포워드 폭 8배를 공유합니다. E2B·E4B는 초안 폭 256과 군집 투영을, 12B·26B MoE·31B는 폭 1,024와 전체 어휘 투영을 씁니다. 표 1은 SPEED-Bench quality 프롬프트 880개, vLLM 0.26, bfloat16, 배치 1로 측정했습니다. E2B·E4B·12B는 H100 한 장, 26B MoE·31B는 두 장입니다. 아래는 같은 모델의 초안 미사용 대비 결과입니다. (출처: [4절](https://arxiv.org/html/2611.25813v1#S4) · [표 1](https://arxiv.org/html/2611.25813v1#S4.T1))

| 타깃 | 초안 파라미터 | 초안 길이 | 블록 효율 | 기본 → G-MTP (토큰/초) | 처리량 배수 |
| --- | ---: | ---: | ---: | ---: | ---: |
| E2B | 76M | 4 | 2.71 | 278.8 → 550.1 | 1.97× |
| E4B | 77M | 9 | 3.45 | 178.0 → 415.5 | 2.33× |
| 12B | 400M | 6 | 3.69 | 93.5 → 249.7 | 2.67× |
| 26B MoE | 430M | 4 | 3.27 | 248.9 → 334.0 | 1.34× |
| 31B | 500M | 8 | 4.26 | 73.2 → 230.1 | 3.14× |

**동일 타깃에서 다른 초안 방식 비교.** 31B, H100 두 장, FlashAttention 4, 배치 1에서 G-MTP는 보고된 세 길이 모두 DFlash·EAGLE-3보다 높은 블록 효율과 처리량을 보입니다. 논문의 해석으로는 DFlash의 병렬 초안은 후보를 만드는 속도에서 유리하지만, 이 설정에서는 G-MTP가 한 번의 검증에서 더 많은 토큰을 확정했습니다. 표 2의 비교 대상은 공개 대안 초안이 있는 31B입니다. (출처: [표 2](https://arxiv.org/html/2611.25813v1#S4.T2) · [4절](https://arxiv.org/html/2611.25813v1#S4))

| 초안 | 길이 2 | 길이 4 | 길이 8 |
| --- | ---: | ---: | ---: |
| DFlash | 1.94× | 2.37× | 2.60× |
| EAGLE-3 | 1.86× | 2.10× | 2.07× |
| G-MTP | 2.27× | 2.85× | 3.14× |

**Pixel 11의 Edge TPU.** 4비트 양자화 E2B/E4B, SPEED-Bench qualitative 456개 프롬프트, 탐욕 디코딩, 초안 3개, 최대 출력 600토큰으로 군집 투영의 기여를 따로 측정했습니다. E4B는 초안에 드는 전체 시간이 기존 초안의 0.79배로 줄었지만, 초안 수락률 중앙값은 0.52에서 0.50으로 내려갔습니다. 타깃만 사용한 기준의 처리량 배수는 1.96배에서 1.98배로 바뀌었습니다. 두 초안 사이의 실제 증가분은 표의 반올림 기준 약 1.01배입니다. E2B도 초안 시간 0.81배와 처리량 증가 1.01배를 보였습니다. (출처: [표 3](https://arxiv.org/html/2611.25813v1#S4.T3) · [4절 모바일 NPU 실험](https://arxiv.org/html/2611.25813v1#S4.SS0.SSS0.Px1))

| 모델 | 전체 어휘 사용 시 속도 배수 | 군집 사용 시 속도 배수 | 군집 적용 후 초안 시간 비율 |
| --- | ---: | ---: | ---: |
| E2B | 1.89× | 1.92× | 0.81× |
| E4B | 1.96× | 1.98× | 0.79× |

### 📖 **Chapter 5: Speculative Decoding Adaptation via Multi-Token Prediction Distillation**

**타깃을 바꾸면 초안이 더 자주 틀릴 수 있습니다.** 저자들은 자연어 질문을 SPARQL 질의로 바꾸는 SciQA와 초등 수학 문제인 GSM8K에서 E4B를 각각 조정했습니다. 어떤 조정도 하지 않은 조합을 참조로 사용합니다. ① 타깃만 지도 미세조정(SFT)하고 초안을 고정하거나, ② 타깃의 SFT와 초안의 증류를 동시에 수행하거나, ③ 타깃을 먼저 SFT한 후 고정하고 초안만 증류합니다. 증류는 바뀐 타깃이 후보별로 부여한 확률 분포를 초안 쪽이 가깝게 모사하도록 학습하는 방식입니다. 학습 초안 길이는 3, 추론 평가 길이는 7이며 테스트 세트는 500개 표본입니다. (출처: [5절](https://arxiv.org/html/2611.25813v1#S5) · [부록 A.3](https://arxiv.org/html/2611.25813v1#A1.SS3))

| 데이터 | 적응 방법 | 타깃 NTP 정확도 | 초안 수락률 | 블록 효율 | 타깃 호출 |
| --- | --- | ---: | ---: | ---: | ---: |
| SciQA | 조정 전 | 68.40% | 22.36% | 2.51 | 12,334 |
| SciQA | 타깃만 SFT | 99.23% | 8.96% | 1.60 | 19,423 |
| SciQA | 공동 조정 | 99.37% | 28.64% | 2.96 | 10,595 |
| SciQA | 두 단계 증류 | 99.23% | 26.48% | 2.80 | 11,155 |
| GSM8K | 조정 전 | 74.83% | 40.17% | 3.73 | 8,414 |
| GSM8K | 타깃만 SFT | 88.01% | 28.67% | 2.95 | 10,435 |
| GSM8K | 공동 조정 | 88.00% | 40.66% | 3.77 | 8,143 |
| GSM8K | 두 단계 증류 | 88.01% | 37.90% | 3.58 | 8,591 |

SciQA에서 타깃만 바꾸면 정답 접두사 다음 토큰을 맞히는 NTP 정확도가 68.40%에서 99.23%로 올랐지만, 블록 효율은 2.51에서 1.60으로 내려갔습니다. 초안까지 맞춘 뒤에는 공동 조정 2.96, 두 단계 증류 2.80으로 회복됐습니다. 19,423회와 10,595회의 비율이 약 1.83입니다. 이는 타깃 호출 횟수 비교입니다. GSM8K에서도 두 단계 증류 후 타깃 NTP 정확도는 타깃만 조정했을 때와 같은 88.01%였고, 검증 호출은 10,435회에서 8,591회로 줄었습니다. (출처: [표 4](https://arxiv.org/html/2611.25813v1#S5.T4) · [평가 지표](https://arxiv.org/html/2611.25813v1#A1.SS3.SSS3))

### 📖 **Chapter 6: Discussion and Conclusion**

저자들은 타깃 내부 표현을 전달하고 별도 프리필을 없앤 설계가 가벼운 초안과 높은 수락을 함께 뒷받침한다고 정리합니다. 또한 타깃을 다른 도메인에 맞추더라도 초안에 확률 증류를 적용하면 검증 라운드당 확정 토큰 수를 회복할 수 있다고 설명합니다. 원문은 Gemma 4 초안 체크포인트와 도메인 적응 파이프라인의 공개 위치를 안내합니다. (출처: [6절](https://arxiv.org/html/2611.25813v1#S6) · [체크포인트 안내](https://ai.google.dev/gemma/docs/mtp/mtp) · [도메인 적응 코드](https://github.com/google-research/gemma4-mtp-drafter-domain-adaptation))

**원문이 명시한 한계와 후속 방향.** 전 모델 계열의 통일된 비교는 서버 H100에서 이뤄졌고, 모바일에서는 E2B와 E4B를 두 기기에서만 측정했습니다. 저자들은 이후 기기·백엔드·배치 크기를 넓혀 구성요소별 메모리와 배터리 효과를 정량화할 수 있다고 적습니다. 공개 G-MTP의 사전학습 조리법은 논문의 범위 밖이며, 5절 실험은 공개 초안 체크포인트에서 출발합니다. (출처: [6절 Limitations and Future Work](https://arxiv.org/html/2611.25813v1#S6.SS0.SSS0.Px1))

### 📖 **Acknowledgments · References**

감사의 글은 연구에 도움과 피드백을 준 동료들을 밝힙니다. 참고문헌에는 타깃 검증으로 속도를 높이는 추측 디코딩, 초안 토큰·은닉 상태로 다음 후보를 제안하는 EAGLE 계열, 도메인별 초안 분포를 맞추는 DistillSpec 등이 실려 있습니다. 본문에서 어떤 설계나 비교가 어떤 연구에서 이어졌는지는 2절의 관련 연구와 4절의 비교 설정으로 확인할 수 있습니다. (출처: [감사의 글](https://arxiv.org/html/2611.25813v1#Sx1) · [참고문헌](https://arxiv.org/html/2611.25813v1#bib) · [2절](https://arxiv.org/html/2611.25813v1#S2))

### 📖 **Appendix A: Appendix**

**A.1 초안 길이와 배치 크기의 영향.** 길이가 늘면 대체로 한 라운드에서 더 많은 토큰을 수락하지만, 추가 후보를 만들고 검증하는 비용도 증가합니다. 예를 들어 26B MoE에서 초안 길이를 4에서 12로 늘리면 블록 효율은 3.27에서 4.39가 되지만 처리량은 334.0에서 209.5토큰/초로 하락합니다. 초안이 없는 같은 설정의 248.9토큰/초보다도 낮습니다. 31B도 길이 8 이후에는 처리량이 다시 낮아집니다. (출처: [표 5](https://arxiv.org/html/2611.25813v1#A1.T5) · [그림 3](https://arxiv.org/html/2611.25813v1#A1.F3))

![왼쪽에서 길이와 함께 오르는 블록 효율과 오른쪽에서 모델마다 다른 위치에 나타난 처리량 최대점을 비교한 그래프]({{ '/img/reviews/2026/gemma-4-mtp-review/figure-3-lookahead.png' | relative_url }})

Galgani 외의 그림 3에서 왼쪽은 블록 효율, 오른쪽은 초당 출력 토큰 수입니다. 원문 PDF 13쪽의 그림 영역을 재단했습니다. (출처: [그림 3](https://arxiv.org/html/2611.25813v1#A1.F3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

같은 26B MoE에서 초안 길이를 4로 고정한 배치 비교는 다른 효과를 봅니다. 배치 1과 7의 블록 효율은 모두 3.27이지만, 처리량 가속은 1.34배에서 1.71배로 달라집니다. 저자들은 여러 후보가 서로 다른 전문가를 활성화하는 비용이 요청을 묶을 때 여러 시퀀스에 분산된다고 설명합니다. 표 6의 배치 3~15 범위는 1.55~1.71배입니다. 배치를 늘릴 때마다 배수가 올라가지는 않습니다. (출처: [부록 A.1](https://arxiv.org/html/2611.25813v1#A1.SS1) · [표 6](https://arxiv.org/html/2611.25813v1#A1.T6))

**A.2 Galaxy S26 Ultra GPU의 결과.** 이 실험은 LiteRT-LM의 양자화 모델, 탐욕 디코딩, 초안 길이 3, 전체 어휘 투영을 사용합니다. 76개 짧은 프롬프트의 입력 길이 중앙값은 29토큰이고, 최대 512토큰을 생성합니다. E2B는 50.5에서 85.4토큰/초(1.69배), E4B는 21.6에서 47.1토큰/초(2.18배)로 높아졌습니다. 과제별로 자유 생성의 가속이 E2B 1.36배, E4B 1.71배로 가장 작았습니다. 이 실험은 Pixel 11의 Edge TPU에서 군집 투영을 비교한 표 3과 기기, 런타임, 프롬프트가 다릅니다. (출처: [부록 A.2](https://arxiv.org/html/2611.25813v1#A1.SS2) · [표 7](https://arxiv.org/html/2611.25813v1#A1.T7))

**A.3.1 파라미터 효율 미세조정.** 저자들은 전체 가중치에 업데이트를 가하는 대신 LoRA라는 저랭크 어댑터를 적용했습니다. 랭크 8, 스케일 계수 16, 드롭아웃 0.05로 타깃 어텐션 투영에 5,914,624개, 초안 어텐션·MLP·상태 투영에 385,024개의 학습 가능 파라미터를 추가합니다. 원래의 어휘 군집과 출력 투영은 고정합니다. 선택되지 않은 군집의 토큰에는 일정한 최소 로짓을 주고, 이렇게 구성된 262K 어휘 분포 전체로 증류 손실을 계산합니다. 공동 조정에서 학습하는 어댑터는 총 6,299,648개 파라미터이며 AdamW로 3 epoch를 학습했습니다. (출처: [부록 A.3.1](https://arxiv.org/html/2611.25813v1#A1.SS3.SSS1))

**A.3.2 손실과 교사 강제 입력.** 식 (4)는 타깃의 다음 토큰 교차 엔트로피에 각 초안 단계 $`k`$의 손실을 더합니다. $`\lambda_{\text{MTP}}=0.4`$는 상대 가중치이고, $`\gamma_{\text{train}}=3`$은 초안 손실을 계산할 단계 수입니다. 식 (5)는 초안이 정답 토큰을 얼마나 잘 예측했는지 보는 NTP 손실과, 타깃의 확률 분포를 얼마나 비슷하게 따라가는지 보는 TVD 손실을 혼합합니다. 보고된 실험에서는 $`w_{\text{distill}}=1`$이므로 초안 손실은 TVD만 사용합니다. (출처: [식 4](https://arxiv.org/html/2611.25813v1#A1.E4) · [식 5](https://arxiv.org/html/2611.25813v1#A1.E5))

```math
\begin{aligned}
\mathcal{L}_{\text{total}}
&= \mathcal{L}_{\text{backbone LM}} +
\lambda_{\text{MTP}}\sum_{k=1}^{\gamma_{\text{train}}}\mathcal{L}_{\text{head},k},\\
\mathcal{L}_{\text{head},k}
&= (1-w_{\text{distill}})\mathcal{L}_{\text{NTP},k}
+ w_{\text{distill}}\mathcal{L}_{\text{TVD},k}.
\end{aligned}
```

식 (6)에서 $`\mathcal{V}`$는 전체 어휘이며, $`P_{\text{drafter},k}`$와 $`P_{\text{target}}`$은 같은 다음 위치에서 각 토큰 $`v`$에 부여한 확률입니다. $`h_t^{(L)}`$과 $`x_{\le t}`$가 타깃에서 전달된 문맥을 나타내고, $`x_{t+1:t+k}`$는 초안 단계에 순차로 주는 정답 토큰입니다. 학습에서는 정답으로 입력을 이어가는 교사 강제(teacher forcing)를 사용하고, 추론에서는 초안의 이전 후보로 이어갑니다. 공동 조정에서는 타깃의 첫 은닉 상태와 공유 KV로 이어지는 초안 쪽 역전파를 끊어 타깃 표현이 초안 손실에 끌려가지 않도록 합니다. (출처: [식 6](https://arxiv.org/html/2611.25813v1#A1.E6) · [부록 A.3.2](https://arxiv.org/html/2611.25813v1#A1.SS3.SSS2))

```math
\mathcal{L}_{\text{TVD},k} =
\frac{1}{2}\sum_{v\in\mathcal{V}}
\left\lvert P_{\text{drafter},k}(v\mid h_t^{(L)},x_{\le t},x_{t+1:t+k})
-P_{\text{target}}(v\mid x_{\lt t+k+1})\right\rvert
```

**A.3.3 분모가 다른 세 지표.** $`P_s`$는 검증 호출 $`s`$에서 제안한 토큰 개수, $`M_s`$는 그중 수락한 토큰 개수, $`S_{\text{total}}`$은 전체 테스트 세트를 디코딩할 때의 타깃 호출 횟수입니다. 수락률 $`\alpha`$는 전체 제안 대비 수락의 비율이고, 블록 효율 $`\beta`$는 검증 한 번에 추가로 수락한 평균에 타깃이 낸 한 토큰을 더한 값입니다. NTP 정확도는 정답 접두사가 주어졌을 때 타깃의 최상위 다음 토큰이 정답과 일치하는 빈도입니다. (출처: [부록 A.3.3](https://arxiv.org/html/2611.25813v1#A1.SS3.SSS3))

```math
\alpha = \frac{\sum_s M_s}{\sum_s P_s},
\qquad
\beta = 1 + \frac{\sum_s M_s}{S_{\text{total}}}
```

## 실험 결과 심층 분석

서버에서 가장 높은 처리량 배수는 31B의 3.14배이고, 가장 높은 최종 절대 처리량은 E2B의 550.1토큰/초입니다. 가속 배수는 각 모델을 초안 없이 실행했을 때의 속도를 분모로 삼으므로 두 순위가 다릅니다. 26B MoE의 초안 길이 실험에서 블록 효율과 처리량이 반대로 움직인 것도 같은 점을 보여줍니다. 검증 한 번의 산출량이 늘어도 그 라운드에 든 시간이 함께 늘면 가속 폭은 줄어듭니다. (출처: [표 1](https://arxiv.org/html/2611.25813v1#S4.T1) · [표 5](https://arxiv.org/html/2611.25813v1#A1.T5))

Pixel 11에서 군집 투영은 초안만 놓고 보면 E4B의 기존 시간 중 약 21%를 줄였습니다. 실제 디코딩 처리량의 개선 폭이 작았던 조건에서는 수락률도 소폭 감소했습니다. 반대로 도메인 적응 실험의 두 단계 증류는 SciQA에서 타깃의 NTP 정확도를 유지하면서 수락률을 8.96%에서 26.48%로 높였습니다. 이를 종합하면 모델의 정답 토큰 예측, 초안과 타깃의 일치, 실제 디코딩 시간을 서로 다른 지표로 읽어야 합니다. 표는 처리량·비율 또는 호출 합계를 제시하며 유의성 검정과 신뢰구간은 보고하지 않습니다. (출처: [표 3](https://arxiv.org/html/2611.25813v1#S4.T3) · [표 4](https://arxiv.org/html/2611.25813v1#S5.T4) · [부록 A.3.3](https://arxiv.org/html/2611.25813v1#A1.SS3.SSS3))

## 기술적 함의와 응용

G-MTP는 큰 모델의 내부 상태를 초안의 입력으로 삼아, 별도 모델을 하나 더 두는 방식에서 생기는 중복 문맥 처리를 줄입니다. 서버 배치에서는 검증에 드는 연산이, 모바일에서는 어휘 투영과 메모리 사정이 같은 설계의 성과를 다르게 만듭니다. 특정 도메인에 맞춘 타깃을 배포할 때는 타깃 정확도와 함께 초안 수락 및 전체 처리량을 확인할 이유가 생깁니다. 이 논문의 가장 직접적인 결과는 타깃과 초안이 공유하는 문맥, 초안 길이, 분포 정렬을 함께 다뤘을 때 실제 추론 비용을 설명할 수 있다는 점입니다. (출처: [3절](https://arxiv.org/html/2611.25813v1#S3) · [5절](https://arxiv.org/html/2611.25813v1#S5) · [6절](https://arxiv.org/html/2611.25813v1#S6))
