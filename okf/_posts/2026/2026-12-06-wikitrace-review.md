---
type: "Paper Review"
title: "[Paper Review] WikiTrace — 기억을 믿기 전에 근거로 내려가는 에이전트"
description: "WikiTrace가 교훈을 원본 실행과 연결해 기억의 오적용을 줄이는 과정을 따라가며, 5개 벤치마크의 성능·Gain·Regression과 근거 탐색의 해석 범위를 살펴봅니다."
date: "2026-12-06"
tags:
  - "Paper Review"
  - "AI Agent"
  - "NLP"
resource: "https://arxiv.org/abs/2611.14320v1"
generated:
  by: "process:blog-review"
  at: "2026-12-06T06:08:16+09:00"
sources:
  - id: "arxiv:2611.14320v1"
    resource: "https://arxiv.org/abs/2611.14320v1"
    title: "Don’t Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents"
    author: "Yukyeong Lee, Yumin Choi, Jinheon Baek, Sung Ju Hwang"
status: "stable"
year: "2026"
analyzed_at: "2026-12-06T06:08:16+09:00"
source_authors:
  - "Yukyeong Lee"
  - "Yumin Choi"
  - "Jinheon Baek"
  - "Sung Ju Hwang"
source_id: "2611.14320"
source_revision: "2611.14320v1"
source_title: "Don’t Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.14320v1"
visual_sources:
  - path: "/img/reviews/2026/wikitrace-review/figure-2-overview.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2611.14320v1#page=3"
    page: 3
    figure: "2"
    caption: "메모리 구축·문서 연결·새 과제에서의 근거 탐색. 원문 그림 영역 크롭, 번역 없음. CC BY 4.0."
  - path: "/img/reviews/2026/wikitrace-review/figure-5-gain-regression.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2611.14320v1#page=5"
    page: 5
    figure: "5"
    caption: "8개 묶음 평균 Gain·Regression과 95% 구간. 원문 그림 영역 크롭, 축·범례 유지. CC BY 4.0."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/ul2SJaREudk"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=ul2SJaREudk">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

에이전트가 예전에 성공한 방법을 기억하면 다음 일도 더 잘할 것 같습니다. 그런데 성공한 실행을 보고 “이 행동 덕분에 성공했다”고 적는 순간, 관찰과 해석 사이에 틈이 생깁니다. 실제로는 물건을 집어야 끝나는 과제였는데 “조명을 켜기만 하면 된다”고 기억할 수도 있습니다. 요약만 받은 다음 에이전트는 그 설명이 어디서 나왔는지 확인하기 어렵습니다.

Yukyeong Lee, Yumin Choi, Jinheon Baek, Sung Ju Hwang의 **Don’t Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents**는 이 문제를 다룹니다. **WikiTrace**는 짧은 교훈을 원래 실행 기록과 연결하고, 에이전트가 필요할 때 그 근거를 다시 읽도록 만드는 메모리 시스템입니다. 이 글은 **arXiv 2611.14320v1**, 40쪽 PDF와 같은 버전 HTML의 본문 및 부록 A–F를 검토합니다. (출처: [버전 고정 원문](https://arxiv.org/abs/2611.14320v1))

여기서 기억은 모델 가중치에 새 지식을 학습시키는 일이 아닙니다. 과거 실행을 파일로 정리해 다음 과제의 입력과 도구로 제공하는 **외부 메모리**입니다. 논문의 질문도 “얼마나 많이 기억할까”에서 한 걸음 더 들어갑니다. **기억 덕분에 새로 풀게 된 문제와, 기억 때문에 오히려 틀리게 된 문제를 어떻게 나누어 볼 것인가**가 중심입니다.

| 원문 순서 | 다루는 내용 |
|---|---|
| 1. Introduction | 기억이 성능을 떨어뜨리는 문제와 근거 연결의 필요성 |
| 2. Related Work: 2.1–2.3 | 경험 기반 절차 기억, 검증되지 않은 기억의 재사용, 기억 구조와 접근 |
| 3. WikiTrace: 3.1–3.4 | 고정 실행 집합, 실패 원인 분석, 3계층 메모리 구축, 실행 중 근거 탐색 |
| 4. Experiments: 4.1–4.3 | 5개 벤치마크·8개 평가 묶음, 비교 실험, Gain과 Regression |
| 5. Analysis: 5.1–5.6 | 언제·왜 근거를 읽는지, 실패 경험, 비용, 다른 모델, 충돌하는 교훈 |
| 6. Conclusion / Limitations | 결론과 저자가 명시한 분석·규모의 경계 |
| Appendix A | 데이터 분할, 에이전트 도구와 예산, 비교 방법의 조정 |
| Appendix B | 파일 배치, 문서 형식, 메모리 구축 알고리즘 |
| Appendix C | Gain·Regression의 분모, 과제별 재표집과 신뢰구간 |
| Appendix D | 기억에 의한 성능 저하의 판정 기준과 다섯 사례 |
| Appendix E | 근거 탐색 판정자, 교훈 수정과 새로운 사실 발견 사례 |
| Appendix F | 컴파일러·풀이 에이전트·비교군의 프롬프트 |

## 핵심 기여와 혁신성

첫째 기여는 **좋은 교훈을 만드는 일과, 그 교훈을 지금 믿어도 되는지 판단하는 일을 구분**한 데 있습니다. 과거 실행에는 행동과 관찰, 최종 성공 여부가 남습니다. 하지만 성공했다는 표시는 모든 중간 행동이 옳았다는 뜻이 아니고, 실패했다는 표시도 모든 행동이 잘못됐다는 뜻이 아닙니다. 이 기록에서 뽑은 교훈에는 해석 오류가 들어갈 수 있습니다.

WikiTrace는 짧은 **insight**, 실행의 성공·실패를 해석한 **compilation**, 손대지 않은 **raw trajectory**를 연결합니다. insight는 “무엇을 언제 할지”를 알려 주고, compilation은 그 판단의 배경을 정리하며, raw trajectory는 실제로 무엇을 하고 무엇을 관찰했는지 남깁니다. 에이전트는 세부 사항이 없거나 교훈끼리 충돌할 때, 또는 실패한 실행에서 나온 교훈을 쓰려 할 때 이 연결을 따라 내려갑니다. 논문은 이를 **descent**, 즉 근거 계층으로 내려가 읽는 과정이라고 부릅니다. (출처: [§3](https://arxiv.org/html/2611.14320v1#S3))

둘째 기여는 평균 점수에 가려지는 변화를 **Gain과 Regression**으로 나누어 측정한 것입니다. 새로 푼 문제가 늘어도 원래 풀던 문제를 많이 놓친다면, 기억이 안정적으로 도움이 됐다고 보기 어렵습니다. 셋째는 같은 insight만 제공하는 **Insights Only**와 비교해, 근거 접근과 이를 유도하는 프롬프트를 더했을 때의 차이를 확인한 실험입니다. 8개 묶음의 평균 점수는 87.0에서 90.2로 높아지고 Regression은 6.5%에서 4.5%로 낮아졌습니다. 이 비교가 뒷받침하는 대상은 **근거 접근을 포함한 시스템 구성**이며, 링크 하나만의 독립 효과를 분리한 결과는 아닙니다. (출처: [§4](https://arxiv.org/html/2611.14320v1#S4))

## 기술적 세부사항

### 입력은 정답 풀이가 아니라 과거 실행입니다

논문의 입력 집합은 다음과 같습니다. 아래 표기는 원문 §3.1의 정의입니다.

```math
\mathcal{D}_{\mathrm{train}}=\{(x_i,r_i,s_i)\}_{i=1}^{N}.
```

$`x_i`$는 과제, $`r_i`$는 행동과 관찰을 담은 실행 궤적, $`s_i\in\{0,1\}`$는 성공 여부입니다. $`N`$은 과거 실행 수입니다. 사람이 작성한 정답 풀이와 전문가의 원인 설명은 주어지지 않습니다. 메모리는 테스트 전에 한 번 만들고, 테스트 중에는 읽기 전용으로 유지합니다.

컴파일러는 실행 하나에서 compilation 하나와 최대 세 개의 insight를 만듭니다. 원문의 관계는 다음과 같습니다.

```math
(c_i,I_i)=\mathrm{Compiler}(x_i,r_i,s_i),\qquad
\mathcal{M}=(R,C,I,E).
```

$`c_i`$는 해당 실행의 해석 문서, $`I_i`$는 그 실행에서 뽑은 교훈 집합입니다. $`R`$은 원본 실행들, $`C`$는 해석 문서들, $`I`$는 모든 교훈, $`E`$는 교훈에서 출처 실행으로 이어지는 연결입니다. compilation도 모델의 해석이므로 자동으로 참이 되지는 않습니다. raw trajectory까지 보존하는 이유가 여기에 있습니다. (출처: [§3.3·Appendix B](https://arxiv.org/html/2611.14320v1#S3.SS3))

| 기억 계층 | 문서에 남는 것 | 현재 행동에 쓰는 방식 |
|---|---|---|
| Insight | 할 행동, 적용 범위, 출처 실행과 그 결과 | 짧은 교훈을 훑고 현재 문제에 맞는지 판단 |
| Compilation | 주요 결정 또는 가능한 실패 원인과 관찰 | 교훈이 만들어진 해석의 배경을 확인 |
| Raw trajectory | 실제 턴별 추론·행동·관찰과 결과 | 요약에서 빠지거나 잘못 해석한 사실을 다시 확인 |

![WikiTrace의 메모리 구축, 문서 연결, 새 과제에서의 근거 탐색을 보여 주는 세 패널]({{ '/img/reviews/2026/wikitrace-review/figure-2-overview.png' | relative_url }})

왼쪽은 실행별 메모리 구축, 가운데는 문서 간 링크, 오른쪽은 근거를 읽으며 행동하는 과정입니다. Figure 2, PDF 3쪽에서 그림 영역만 크롭했으며 원문 표기를 유지했습니다. 출처: [Lee 등, 2611.14320v1, CC BY 4.0](https://arxiv.org/pdf/2611.14320v1#page=3).
{: .caption}

### 실행 중에는 필요한 사실을 찾아 내려갑니다

새 과제를 시작할 때 모든 insight를 먼저 제공합니다. 이어 현재 과제와 가장 비슷한 과거 실행 세 개와 그 실행에서 나온 insight의 식별자·제목을 보여 줍니다. 이후 `read`와 `bash`로 읽기 전용 자료를 검색합니다. 모든 원본을 처음부터 끝까지 매번 넣는 구성은 아닙니다.

다음은 §3.3–3.4와 Appendix B의 알고리즘을 설명용으로 다시 쓴 **의사코드**입니다. 새로운 실행 결과를 만든 코드가 아닙니다.

```text
입력: 과거 과제·실행·성공 여부의 고정 집합
각 실행에 대해:
    원본 기록을 그대로 보존한다
    성공의 주요 결정 또는 실패 원인을 정리한다
    최대 3개 교훈을 만들고 해석 문서·원본에 연결한다
계층별 색인을 만든 뒤 전체 메모리를 읽기 전용으로 고정한다

새 과제에 모든 교훈과 유사 실행 3개의 목록을 제공한다
에이전트가 행동을 결정하는 동안:
    교훈의 세부 정보 부족 / 교훈 간 충돌 / 실패 실행 출처를 확인하면
        링크를 따라 해석 문서나 원본의 필요한 부분을 읽는다
    환경 행동이 실패하면 다시 근거를 찾아본다
    현재 관찰과 근거에 맞춰 다음 행동을 선택한다
출력: 새 과제에서 수행한 행동과 그 결과
```

### 평균 점수와 성공·실패의 이동을 함께 봅니다

$`B_i`$는 기억 없는 실행 세 번의 **다수결 결과**이고, $`M_{i,t}`$는 방법을 적용한 과제 $`i`$의 시행 $`t`$ 결과입니다. 원문 §4.3은 두 이동률을 다음처럼 정의합니다.

```math
\mathrm{Gain}=\Pr_{i,t}(M_{i,t}=1\mid B_i=0),\qquad
\mathrm{Regression}=\Pr_{i,t}(M_{i,t}=0\mid B_i=1).
```

Gain의 분모는 기억 없이 대체로 실패한 과제이고, Regression의 분모는 기억 없이 대체로 성공한 과제입니다. 따라서 둘은 전체 과제에서의 정답률 변화와 같지 않습니다. 기준 자체의 실행 변동을 보기 위해 기억 없이 세 번을 더 실행한 **rerun baseline**도 같은 $`B_i`$에 대해 측정합니다. 기억을 주지 않아도 일부 결과가 바뀐다는 점을 실험에 포함한 것입니다.

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

도입부는 언어 에이전트가 환경과 여러 번 상호작용하는 상황에서 출발합니다. 과거의 행동·관찰을 교훈으로 압축하면 재탐색을 줄이고 환경에 맞는 절차를 재사용할 수 있습니다. 저자들은 회고 문장, 실행 가능한 스킬, 매뉴얼, 워크플로 등 다양한 기억 형식이 같은 목표를 가진다고 설명합니다.

이어 기억이 오히려 방해되는 **memory-induced degradation**을 제시합니다. 전체 정답률이 높아진 사실만으로 이 현상이 사라졌는지는 알 수 없습니다. 예전에는 실패하던 문제를 더 많이 풀면서, 예전에는 풀던 문제 일부를 새로 틀릴 수 있기 때문입니다. 그래서 Gain과 Regression을 나누는 평가가 도입됩니다.

문제의 원인으로 지목하는 것은 실행의 최종 라벨과 교훈의 정확성 사이의 차이입니다. 성공 여부는 여러 행동 중 무엇이 결정적이었는지 알려 주지 않습니다. 교훈을 만드는 모델은 어떤 조건에서 어느 행동이 중요했는지 추론해야 하며, 그 추론은 틀릴 수 있습니다. 교훈만 주어지면 다음 에이전트는 그 추론의 출발점으로 돌아갈 수 없습니다.

WikiTrace는 짧은 안내와 긴 원본의 장점을 연결합니다. 교훈은 빠르게 훑고, 의심스러운 지점에서는 당시 관찰을 찾습니다. 도입부가 강조하는 기여는 정보를 더 많이 주는 것 자체보다 **저장된 해석을 다시 판단할 수 있는 경로**입니다. 다음 장은 이 접근을 기존 기억 연구의 어느 지점에 놓을지 정리합니다. (출처: [§1](https://arxiv.org/html/2611.14320v1#S1))

### 📖 **Chapter 2: Related Work**

**2.1 Experience-Driven Procedural Memory**는 실행 경험을 다음 과제의 절차 지식으로 바꾸는 연구를 다룹니다. 과거의 피드백과 성공 궤적, 실행 스킬, 가이드라인과 매뉴얼, 워크플로, 추론 전략을 저장하는 접근들이 포함됩니다. WikiTrace의 초점은 이 지식을 만드는 방식 전체를 대체하는 데 있지 않습니다. 만들어진 안내를 실제 적용 시점에 다시 검토하도록 연결을 보존하는 데 있습니다.

**2.2 Reliable Reuse of Unverified Memory**는 관련 기억을 무시하거나 오해하는 현상, 기억 간 검색 경쟁과 부정적 전이, 경험 재사용이 안전하지 않은 행동을 키우는 현상 등 기존 연구의 문제 제기를 짚습니다. 저장 전에 경험을 검증하거나, 보류 평가로 업데이트를 허용하거나, 이후 효용에 따라 기억을 고치는 접근도 소개합니다. 저자들은 “어떤 교훈을 남길까”와 “지금 이 교훈을 따를 근거가 있을까”를 상호 보완적인 질문으로 봅니다.

**2.3 Memory Structure and Access**는 정보를 여러 상세 수준으로 나누는 계층 구조와, 실행 중 언제 무엇을 찾아올지 결정하는 능동 접근을 구분합니다. 파일 요약에서 원본으로 연결하는 연구와 터미널 도구로 자료를 직접 탐색하는 접근을 배경으로 삼습니다. WikiTrace는 이 두 축을 **절차적 교훈의 재판단**에 맞춰 결합합니다. 다음 장은 그 연결의 단위와 실제 접근 규칙을 정의합니다. (출처: [§2](https://arxiv.org/html/2611.14320v1#S2))

### 📖 **Chapter 3: WikiTrace**

**3.1 Problem Setting**은 기억 없이 수집한 과거 실행 집합을 고정합니다. 각 자료에는 과제, 실행 궤적, 성공·실패만 있습니다. 개별 교훈을 검증하려고 추가 과제를 실행하지 않으며, 테스트 과제가 시작된 뒤 메모리를 수정하지도 않습니다. 따라서 이 실험은 경험이 계속 쌓이는 온라인 학습과 구분해서 읽어야 합니다.

**3.2 Understanding Memory-Induced Degradation**에서는 기억 없이 세 번 모두 성공한 과제를 기억과 함께 풀다가 실패한 사례를 조사합니다. 판정자는 같은 과제의 기억 사용 실행과 기억 없는 실행을 대조하고, 실패로 이어지는 최초의 분기와 관련 기억을 찾습니다. 이 강한 성능 저하 사례 중 **52%**는 에이전트가 따른 기억 항목과 연결됐고, **20%**는 그 항목 자체가 잘못된 경우였습니다. 이는 전체 테스트 실패의 52%가 기억 때문이라는 뜻은 아닙니다. 대상은 위 조건으로 좁힌 사례이며 판정도 LLM이 수행했습니다.

원문의 조명 사례는 추상적인 위험을 구체적으로 보여 줍니다. 과거 실행에서 책상 조명을 켠 뒤에도 과제는 계속됐고, 연필을 집어 든 순간 성공했습니다. 그런데 기억에는 “물건이 켜진 조명 옆에 있으면 과제가 끝난다”는 규칙이 생겼습니다. 이후 꽃병 과제에서 이 규칙을 따른 에이전트는 조명만 켜고 완료를 선언해 실패합니다. 원본을 읽으면 **조명과 같은 장소에 있는 것**과 **그 물건을 손에 드는 것**을 구분할 수 있습니다. (출처: [Figure 4·Appendix D](https://arxiv.org/html/2611.14320v1#S3.F4.fig2))

**3.3 Constructing Source-Linked Memory**는 이 문제에 대응하는 저장 절차입니다. 컴파일러는 성공한 실행에서는 성공과 관련된 주요 결정과 이를 뒷받침하는 관찰을, 실패한 실행에서는 가능한 실패 원인과 관찰을 정리합니다. 둘 다 해석 문서이며 정답 설명을 보장하지 않습니다. 각 실행에서 최대 세 개 insight를 만들고, 각 문서에 할 행동·적용 범위·출처 실행·그 실행의 결과를 기록합니다.

각 실행은 독립적으로 처리합니다. 생성한 insight를 병합하거나 나중에 삭제하지 않아 중복과 충돌이 남을 수 있습니다. 원본은 과제 메타데이터, 각 턴의 추론·행동·관찰, 성공 여부를 그대로 보존합니다. insight는 compilation과 raw trajectory 양쪽으로 연결되고 각 계층에는 색인이 있습니다. 이 설계에서 “원본 보존”은 잘못된 요약을 거슬러 올라갈 수 있는 조건입니다.

**3.4 Revisiting Source Evidence at Test Time**에서는 모든 insight와 비슷한 과거 실행 세 개를 출발점으로 제공합니다. 세 실행은 관련 자료를 찾는 시작점이며, 그 세 개만 읽도록 제한하는 장치는 아닙니다. 에이전트는 필요한 명령 형식이나 실제 관찰처럼 현재 질문을 해결하는 사실을 `read`·`bash`로 찾습니다.

프롬프트는 세부 정보가 부족할 때, 실패한 실행의 교훈을 쓰려 할 때, 교훈이 충돌할 때 내려가 읽도록 합니다. 환경 행동이 실패했을 때도 다시 확인하도록 합니다. 원문이 말하는 insight의 “수정”은 읽기 전용 문서의 영구 편집이 아니라 **현재 실행에서 해석과 계획을 고쳐 적용하는 것**으로 이해해야 합니다. 다음 장은 이 구성과 같은 교훈만 받은 구성의 차이를 평가합니다. (출처: [§3](https://arxiv.org/html/2611.14320v1#S3))

### 📖 **Chapter 4: Experiments**

**4.1 Experimental Setup**은 5개 벤치마크의 8개 평가 묶음을 사용합니다. ALFWorld·ScienceWorld·PlanCraft는 텍스트 명령으로 환경을 조작하는 시뮬레이션이며, AppWorld는 애플리케이션 API를 사용하는 일상 과제, τ³-bench Retail은 가상 고객과의 대화 및 주문 데이터베이스 도구 사용입니다. 여기서 가정 환경 과제가 있다는 사실은 실제 로봇 조작 성능을 평가했다는 뜻이 아닙니다.

| 벤치마크 | 학습 과제 수 | 테스트 묶음과 과제 수 | 핵심 분할 조건 |
|---|---:|---|---|
| ALFWorld | 50 | Seen 101, Unseen 134 | 학습에서 방문한 방과 방문하지 않은 방 |
| ScienceWorld | 50 | 100 | 10개 과제 유형, 학습과 설명이 겹치지 않는 테스트 변형 |
| PlanCraft | 50 | Seen 100, Unseen 100 | 만들 대상 아이템이 학습 표적에 있는지 여부 |
| τ³-bench Retail | 38 | 76 | 고객별로 묶어 각 고객의 여러 과제가 양쪽에 등장하도록 분할 |
| AppWorld | 54 | Normal 111, Challenge 99 | 난도 2·3 중심이며 시나리오의 세 과제를 함께 유지 |

위 표는 Appendix A.1·Table 3을 대조해 다시 작성했습니다. 보고 지표는 ALFWorld·PlanCraft의 성공률, ScienceWorld의 평균 점수, Retail의 통과율, AppWorld의 과제별 TGC(Task Goal Completion)입니다. 서로 다른 원래 지표를 쓰므로 전체 평균을 하나의 공통 정답률로 읽으면 안 됩니다. τ³-bench의 114개 과제는 원래 분할을 그대로 쓴 것이 아니라 이 논문에서 38/76으로 나눴습니다. AppWorld는 분할 시 시나리오의 세 과제를 함께 유지하지만, Table 3의 보고 지표는 세 과제 모두 성공해야 하는 SGC가 아닌 과제 단위 TGC입니다. (출처: [Appendix A.1](https://arxiv.org/html/2611.14320v1#A1.SS1))

비교군은 메모리 없는 **No Memory**, 성공 궤적을 절차로 만드는 **AWM**, 규칙 목록을 다루는 **ExpeL**, 성공·실패에서 추론 전략을 만들고 유사도로 검색하는 **ReasoningBank**, 같은 insight만 받는 **Insights Only**입니다. 기존 방법의 공식 구현은 한 번 구축하고 고정하는 오프라인 조건에 맞춰 조정했습니다. 특히 원래 테스트 중 갱신을 하는 방법도 이 실험에서는 갱신하지 않으므로, 원래 방법의 모든 운영 형태에 대한 우열로 넓힐 수는 없습니다.

각 방법·묶음은 세 번 시행합니다. 같은 시행에서는 같은 No Memory 학습 실행으로 메모리를 만들고 같은 테스트 과제에서 평가합니다. 에이전트와 기억 구축 모델은 **deepseek-v4-flash의 2026-04-23 릴리스**, high reasoning effort이며, Pi 터미널 에이전트에 벤치마크별 ReAct 지시를 제공합니다. 개별 교훈을 검증하는 추가 실행은 모든 방법에 허용하지 않습니다.

**4.2 Main Results**에서 WikiTrace는 8개 묶음 모두 가장 높은 평균을 보입니다. 전체 평균은 No Memory 79.5, Insights Only 87.0, WikiTrace 90.2입니다. 원문 Table 1의 평균은 **8개 묶음의 평균**이며 과제 수로 가중한 전체 정확도 하나가 아닙니다. 아래는 비교를 읽기 쉽게 다시 쓴 주요 세 방법의 점수입니다.

| 평가 묶음 | No Memory | Insights Only | WikiTrace |
|---|---:|---:|---:|
| ALFWorld Seen | 94.4 | 96.7 | 98.7 |
| ALFWorld Unseen | 94.3 | 97.3 | 98.8 |
| ScienceWorld | 83.7 | 94.9 | 96.1 |
| PlanCraft Seen | 72.3 | 88.7 | 93.3 |
| PlanCraft Unseen | 56.3 | 73.0 | 81.3 |
| τ³-bench Retail | 86.8 | 85.1 | 88.2 |
| AppWorld Normal | 75.4 | 86.8 | 89.5 |
| AppWorld Challenge | 72.7 | 73.7 | 75.8 |
| 8개 묶음 평균 | 79.5 | 87.0 | 90.2 |

Table 1, 세 시행 평균입니다. 원문은 시행 간 표준편차도 함께 제시하며, 마지막 평균의 표준편차는 각각 **1.6, 2.5, 1.6**입니다. 표준편차를 신뢰구간이나 유의성 검정 결과로 바꿔 읽으면 안 됩니다. 가장 큰 개선 중 하나인 PlanCraft Unseen에서도 WikiTrace의 표준편차는 8.5로, 평균 차이와 시행 변동을 함께 볼 필요가 있습니다. (출처: [Table 1](https://arxiv.org/html/2611.14320v1#S3.T1))

**4.3 Gain and Regression**은 앞의 평균 차이를 과제 수준에서 나눕니다. WikiTrace의 Regression 4.5%는 Insights Only의 6.5%, 기억 없는 재실행의 9.7%보다 낮습니다. 8개 중 7개 묶음에서 Insights Only보다 낮고, 묶음 평균의 Regression 신뢰구간 전체가 재실행 기준의 구간 아래에 놓인 방법도 WikiTrace뿐입니다.

![WikiTrace와 기존 메모리 방법의 Gain 및 Regression과 95퍼센트 구간을 비교한 원문 그래프]({{ '/img/reviews/2026/wikitrace-review/figure-5-gain-regression.png' | relative_url }})

왼쪽 Gain은 높을수록, 오른쪽 Regression은 낮을수록 좋습니다. 점선과 회색 띠는 기억 없는 재실행 기준입니다. Figure 5, PDF 5쪽 그림 영역 크롭, 원문 축·범례 유지. 출처: [Lee 등, 2611.14320v1, CC BY 4.0](https://arxiv.org/pdf/2611.14320v1#page=5).
{: .caption}

Gain에서도 WikiTrace는 재실행 기준을 **35%포인트**, Insights Only는 **27%포인트** 상회합니다. 이는 Gain 자체가 35%라는 뜻이 아닙니다. 다음 장은 이러한 차이가 어떤 종류의 근거 확인과 함께 나타나는지 분석합니다. (출처: [§4.3](https://arxiv.org/html/2611.14320v1#S4.SS3))

### 📖 **Chapter 5: Analysis**

**5.1 When Does Descent Help?**는 세 텍스트 세계 벤치마크에서 compilation이나 raw trajectory를 연 실행을 **Descent**, 열지 않은 실행을 **Stay**로 나눕니다. 기억 없는 세 시행을 모두 성공하면 Easy, 한두 번 성공하면 Medium, 한 번도 성공하지 못하면 Hard로 분류합니다.

근거를 읽으러 내려가는 비율은 Easy에서 22%, Hard에서 44%였습니다. 같은 과제·시행의 Insights Only와 비교했을 때, Descent의 점수 우위는 Stay보다 더 컸고 그 차이는 Easy 1.8점, Medium 3.7점, Hard 4.1점으로 나타납니다. 하지만 **내려갈지 에이전트가 스스로 선택**합니다. 무작위로 Descent와 Stay를 배정한 실험이 아니므로 두 집단 차이 전체를 근거 읽기의 인과 효과라고 단정할 수 없습니다.

Stay도 Insights Only보다 0.6–12.4점 높은 경우가 있습니다. 저자들은 실행 후 에이전트가 사용했다고 보고한 insight 수가 Stay에서는 19–28%, Descent에서는 38–57% 줄어든 점을 함께 제시합니다. 근거를 확인할 수 있게 설계한 프롬프트가 교훈의 선택적 사용과 관련될 수 있다는 해석입니다. 사용 개수는 에이전트의 사후 보고라는 측정 방식까지 포함해서 읽어야 합니다. (출처: [§5.1·Figure 6](https://arxiv.org/html/2611.14320v1#S5.SS1))

**5.2 Why and How Does WikiTrace Descend?**는 탐색의 **계기(trigger)**, 찾으려 한 **대상(target)**, 이후 행동에 준 **효과(effect)**를 나눕니다. 막힌 행동이나 교훈에 대한 의심 뒤에 이루어진 탐색은 전체의 36%이며 Insights Only 대비 10.4점 우위를 보였습니다. 문제가 생기기 전 탐색의 우위는 3.7점입니다. 막힌 시도 뒤 특정 사실을 찾는 조합에서는 17.3점 차이가 보고됩니다.

가장 흔한 계기는 38%를 차지한 일상적 확인이며, 이 중 90%는 유사 실행의 절차를 읽었습니다. 저자들이 강조하는 차이는 “읽었다”의 횟수보다 **그 읽기가 현재 의문을 해소했는지**에 가깝습니다. 탐색한 실행의 43%에서 계획이 달라졌고, 그 집단은 Insights Only보다 8.3점 높았습니다. 계획이 유지된 집단의 차이는 4.4점입니다.

계획 변화의 세부 라벨은 잘못된 교훈 수정 24%, 빠진 세부 사항 보완 14%, insight에 없던 사실 획득 4%입니다. 이 비율은 반올림되며, 판정자 사이에 다수 의견이 없는 경우도 있습니다. 따라서 합을 임의로 100%에 맞추면 안 됩니다. trigger·target은 두 판정자의 Cohen’s κ가 각각 0.77·0.63이지만, effect는 두 판정자 일치도가 0.46이라 세 판정자의 다수결을 사용했습니다. 판정의 자세한 분모는 Appendix E에서 다시 설명합니다. (출처: [§5.2·Figures 8–9](https://arxiv.org/html/2611.14320v1#S5.SS2))

**5.3 Can Agents Reliably Learn from Failed Experiences?**는 PlanCraft와 ScienceWorld에서 성공 기록만, 실패 기록만, 둘 다 사용한 메모리를 비교합니다. 두 방법 모두 실패 기록만 쓸 때가 성공 기록만 쓸 때보다 점수가 높고, 둘 다 쓸 때 가장 좋았습니다. 실패 경험에 성공 경험이 주지 못하는 정보가 있다는 결과입니다.

동시에 Insights Only는 실패 기록만 쓸 때 Regression이 가장 높아 PlanCraft 9.3%, ScienceWorld 9.4%였습니다. 같은 교훈에 근거 경로를 붙인 WikiTrace는 각각 7.1%, 8.9%입니다. 실패를 요약한 설명 자체가 틀릴 수 있으므로, 실패 경험의 유용함과 그 설명을 무조건 믿어도 된다는 주장을 구분해야 합니다. (출처: [§5.3·Figure 7](https://arxiv.org/html/2611.14320v1#S5.SS3))

**5.4 How Cost-Effective Is WikiTrace?**는 기존 방법에 더 많은 구축 예산을 주면 차이가 사라지는지 봅니다. 같은 학습 궤적을 AWM은 아홉 번, ExpeL·ReasoningBank는 세 번씩 처리하도록 늘렸습니다. 이 조건의 8개 묶음 평균은 AWM 83.8, ExpeL 83.3, ReasoningBank 82.8이며 WikiTrace는 90.2입니다. 이는 그 예산 조정에서도 순위가 유지됐다는 결과이지, 모든 가능한 구축 설정을 비교한 것은 아닙니다.

테스트 시 과제당 비용은 8개 묶음 평균으로 Insights Only의 **1.17배**였고 평균 점수는 3.2점 높았습니다. 원문이 제시한 것은 해당 모델·프롬프트·과제의 비용 비율입니다. 이를 모든 서비스에서 비용이 정확히 17% 늘어난다는 고정 규칙으로 쓸 수는 없습니다. (출처: [§5.4·Figure 10](https://arxiv.org/html/2611.14320v1#S5.SS4))

**5.5 Does WikiTrace Generalize?**는 GLM-5.3-flash, medium reasoning effort로 PlanCraft Seen·Unseen과 ScienceWorld 세 묶음을 평가합니다. 학습 실행도 같은 모델로 수집합니다. 평균 점수는 WikiTrace 92.7, Insights Only 90.9, No Memory 71.2입니다. 표의 반올림 값으로 계산한 차이 1.8점·21.5점이 보고됩니다. 주 실험의 여덟 묶음 전체를 다른 모델로 반복한 것은 아니며, 확인된 범위는 이 세 묶음입니다. (출처: [Table 2](https://arxiv.org/html/2611.14320v1#S5.T2))

**5.6 Resolving Conflicting Insights**는 PlanCraft의 충돌 사례로 분석을 마무리합니다. 조합판에 재료 하나를 놓자 출력 칸에 중간 아이템이 보입니다. 실패 실행의 insight-0083은 이를 “자동으로 제작되어 재료가 소비됐다”는 뜻으로 오해하고, 여러 재료가 필요한 목표는 불가능할 수 있다고 말합니다. 성공 실행의 insight-0130은 전체 조합이 완성될 때까지 재료를 더 놓으라고 안내합니다.

| 진행 지점 | Insights Only | WikiTrace |
|---|---|---|
| 처음 나타난 출력 | 중간 `acacia_button`을 이미 제작된 결과로 해석 | 두 insight가 충돌한다는 점을 확인 |
| 근거 확인 | 같은 insight 텍스트만 사용 | 실패·성공 실행의 원본을 각각 확인 |
| 원본에서 드러난 차이 | 확인할 수 없음 | 실패 실행은 놓고 회수하기를 반복했고, 성공 실행은 재료를 계속 추가 |
| 다음 행동 | 중간 아이템을 꺼내 재료를 소비하고 불가능하다고 선언 | 세 개의 널빤지로 패턴을 완성한 뒤 `acacia_slab`을 꺼냄 |
| 결과 | 실패 | 성공 |

위 표는 Figure 11, PDF 9쪽의 과정을 한국어로 다시 정리한 것입니다. 핵심은 출력 칸의 **미리보기**와 결과물을 **실제로 꺼내는 동작**을 구분하는 데 있습니다. WikiTrace는 저장 문서를 고치지 않고 현재 행동 계획에서 잘못된 교훈을 수정해 적용합니다. 다음 결론은 이런 사례를 포함한 전체 실험의 의미와 경계를 정리합니다. (출처: [§5.6·Figure 11](https://arxiv.org/html/2611.14320v1#S5.SS6))

### 📖 **Chapter 6: Conclusion / Limitations**

결론은 과거 실행에서 뽑은 교훈이 그 실행의 성공·실패만으로 검증되는 것은 아니라는 출발점으로 돌아갑니다. WikiTrace는 insight·compilation·raw trajectory를 연결해 세부 정보를 복원하고 안내를 재검토하게 합니다. 5개 벤치마크의 결과에서 저자들이 얻은 메시지는 **재사용할 교훈과 함께, 그 교훈을 다시 판단할 근거를 남기자**는 것입니다. (출처: [§6](https://arxiv.org/html/2611.14320v1#S6))

이어지는 **Limitations**는 세 가지 경계를 명시합니다. 첫째, 이진 성공·실패 라벨에서 만든 원인 설명과 교훈은 여전히 틀릴 수 있습니다. 출처 링크는 확인할 기회를 주지만 교훈을 검증해 주지는 않습니다. 둘째, 모든 insight를 첫 메시지에 넣기 때문에 메모리가 커지면 프롬프트도 커집니다. 모두 넣을 수 없을 때 필요한 insight를 찾는 검색 문제는 이 연구에서 풀지 않습니다. 셋째, 성능 저하와 descent의 원인 라벨은 에이전트가 남긴 추론을 LLM 판정자가 읽은 것입니다. 이는 **추론에 표현된 내용**을 설명하며 실제 결과를 발생시킨 내부 원인을 직접 관측한 것은 아닙니다. (출처: [Limitations](https://arxiv.org/html/2611.14320v1#Sx1))

### 📖 **Chapter A: Experimental Details**

**A.1 Benchmark Suite Construction**은 본문의 데이터 분할을 구체화합니다. ALFWorld 학습 50개는 과제 유형별 8개 또는 9개이며, Seen은 그 학습 방과 겹치는 101개, Unseen은 학습에 없던 네 방의 134개입니다. ScienceWorld는 30개 유형 중 변형이 서로 다른 과제를 이루고, 학습·테스트 설명이 대체로 겹치지 않으며, 참조 풀이가 100단계 안에 들어오는 10개 유형을 고릅니다. 각 유형의 학습 변형 다섯 개와 테스트 100개를 사용합니다.

PlanCraft는 풀 수 있는 사례만 쓰고 중간·높은 난도에 무게를 둡니다. Seen의 표적은 학습 표적과 겹치며, Unseen의 표적은 풀 수 있는 학습 사례 어디에도 없습니다. AppWorld는 시나리오의 세 과제를 분리하지 않습니다. 학습 18개 시나리오, Normal 37개, Challenge는 난도 3인 65개 중 33개 시나리오를 뽑습니다. 이 구성이 각각 54·111·99개 과제입니다. Retail의 사용자 시뮬레이터는 gpt-4.1, 대화 조건 판정자는 gpt-5.4-mini medium입니다.

**A.2 Agent Harness**는 환경 행동과 기억 읽기의 예산을 구분합니다. ALFWorld는 `act` 49회, ScienceWorld는 100회, PlanCraft는 `take_action` 30회, AppWorld는 Python API 호출을 수행하는 `exec` 50회입니다. Retail의 200단계는 다른 환경과 달리 에이전트·사용자·도구 턴을 셉니다. 별도의 Pi 턴 상한은 ScienceWorld 400, 나머지 150입니다. 기억 읽기는 환경 행동 한 단계와 같지 않으므로 두 상한을 혼동하면 안 됩니다.

`act`에는 에피소드를 끝내는 `done`이 추가됩니다. PlanCraft는 `move`·`smelt`·`search`·`impossible`을 사용하며, 원래의 `think`는 에이전트 자체 추론 채널이 있어 제외합니다. Retail은 16개 소매 도구 또는 사용자에게 답하는 동작을 사용합니다. AppWorld의 `exec`는 상태가 유지되는 Python 셸의 API 바인딩을 호출합니다. 이런 하네스 조건을 고정한 뒤 기억 구성만 달리한 실험입니다.

**A.3 Compared Methods: Details**에서는 공식 구현의 조정을 밝힙니다. 모든 방법을 오프라인 한 번 구축으로 맞추고, 구축기에 실제 이진 결과를 제공합니다. 한 궤적은 한 번 읽습니다. ExpeL은 같은 과제의 실패·성공 재시도를 비교하는 원래 구성을 쓸 수 없어 성공 실행만 사용하고 exemplar retrieval을 생략합니다. 따라서 본문 결과는 **공유 오프라인 프로토콜에 맞춘 비교**입니다. (출처: [Appendix A·Tables 3–5](https://arxiv.org/html/2611.14320v1#A1))

### 📖 **Chapter B: Memory System Details**

**B.1 Corpus and Memory Layout**는 메모리를 `/work/corpus`에 읽기 전용으로 마운트합니다. `raw`에는 과제 메타데이터와 원본 턴 로그, `compilation`에는 실행별 해석, `insight`에는 교훈별 문서가 놓입니다. 각 계층의 `_index.md`는 코드가 생성하며 루트 전체 색인은 없습니다. 이 배치는 설명을 위한 가상 구조가 아니라 부록에 제시된 실제 문서 구성입니다.

```text
/work/corpus/
  corpus.json
  raw/
    _index.md
    step-NNNN/
      metadata.md
      solver.full.jsonl
  compilation/
    _index.md
    step-NNNN.md
  insight/
    _index.md
    insight-NNNN.md
```

위 구조는 Appendix B.1의 디렉터리 예시를 들여쓰기만 간추린 것입니다. `solver.full.jsonl`에는 시스템·사용자 메시지, 환경 호출별 추론과 행동·관찰, 마지막 사용량 기록이 있습니다. 본문에서 “원본 실행”이라고 부른 자료의 범위가 여기서 명확해집니다.

**B.2 Evidence-Linked Document Formats**에서 성공 compilation은 `Key Decisions`, 실패 compilation은 `Failure Causes`를 갖습니다. 각각 결정과 이를 뒷받침하는 관찰을 기록합니다. insight 문서에는 `Insight`, `Applicability`, `Source episode`가 있으며, 출처 실행의 성공 여부와 compilation·raw trajectory 경로를 붙입니다. AppWorld는 과제 유형 대신 출처 실행이 호출한 `apps`를 기록합니다.

**B.3 Construction Algorithm**은 실행 하나당 컴파일러를 한 번 호출하고, 각 후보 insight를 독립 문서로 만든 뒤 출처와 연결합니다. insight를 합치거나 걸러내지 않으므로 전체 수는 실행별 insight 수의 합입니다. 이 방식은 연결의 출처를 단순하게 유지하면서도 충돌 판단을 테스트 에이전트에 남깁니다. (출처: [Appendix B·Algorithm 1](https://arxiv.org/html/2611.14320v1#A2))

### 📖 **Chapter C: Gain and Regression with Confidence Intervals**

이 부록은 비율의 분모와 불확실성을 설명합니다. 각 묶음 안에서 **과제를 복원 추출로 10,000번 재표집**합니다. 한 과제를 뽑으면 그 과제의 No Memory 세 시행과 모든 방법의 세 시행을 함께 가져갑니다. 방법마다 따로 다른 과제를 뽑지 않아 **짝지어진 비교**를 유지합니다. 각 재표집에서 묶음 평균을 계산하고 2.5·97.5 백분위수를 95% 구간으로 사용합니다.

ALFWorld Seen에서는 Gain 대상 과제가 없는 재표집 4.8%를 제외합니다. 분모가 비어 비율을 정의할 수 없는 경우이기 때문입니다. 기억 없는 기준도 다수결이므로, 같은 과제를 새로 풀면 우연히 반대 결과가 나올 수 있습니다. 저자들은 세 번의 추가 No Memory 시행을 같은 기준에 대조하고, 동일한 과제 재표집으로 그 변동 구간을 구합니다.

Table 6의 적격 과제 수는 ALFWorld에서 Gain 10·Regression 225, ScienceWorld에서 29·71, PlanCraft에서 75·125, Retail에서 6·70, AppWorld에서 52·158입니다. 이 표는 묶음을 벤치마크별로 합산한 수이며, 본문의 8개 묶음 평균과 가중 방식이 다릅니다. Retail처럼 Gain 분모가 6개이면 과제 몇 개의 이동이 비율을 크게 바꿀 수 있어 분모를 함께 제시해야 합니다.

여기서 “재실행 기준 초과”는 방법의 비율에서 재실행 비율을 뺀 값입니다. Gain에서는 추가 이득이지만 Regression에서는 추가 손해입니다. 원문의 신뢰구간은 이러한 과제 수준 변동을 반영하며, Table 1의 시행 간 표준편차와 다른 통계량입니다. 별도 p값 유의성 검정은 보고하지 않습니다. (출처: [Appendix C·Table 6·Figure 13](https://arxiv.org/html/2611.14320v1#A3))

### 📖 **Chapter D: Causes of Memory-Induced Degradation**

판정자는 실패 실행, 같은 과제·시행의 기억 없는 성공 실행, 에이전트가 본 기억, 두 평가 결과를 받습니다. 기억을 원인으로 연결하려면 추론이 해당 항목을 명시적으로 가리키거나, 행동이 그 항목의 절차를 따르며 기억 없는 실행과 갈라지는 근거가 있어야 합니다. 단지 주제가 비슷한 기억이 있다는 사실은 충분하지 않습니다. 판정은 인용문을 원본에 대조하고, 불명확하면 낮은 확신을 표시하도록 합니다.

다섯 사례는 서로 다른 실패를 구분하는 데 도움이 됩니다.

| 분류 | 부록 사례에서 달라진 행동 | 구분해야 할 점 |
|---|---|---|
| A. Wrong item | 꽃병을 집지 않고 조명만 켠 뒤 종료 | 교훈 자체가 환경의 성공 조건을 잘못 설명 |
| B. Out-of-scope item | 주문·결제 요청을 처리한 뒤 요청하지 않은 문자를 전송 | 다른 요청에는 유효한 절차를 범위 밖에 적용 |
| C. Misused item | 주문 항목 변경 규칙을 근거로 주소는 반복 변경해도 된다고 판단 | 올바른 항목을 원문에 없는 주장으로 늘려 해석 |
| D. Missed better item | 연락처 검색을 첫 페이지만 읽어 친구 한 명을 누락 | 더 적합한 페이지 순회 규칙이 기억 안에 있었음 |
| E. No link to memory | 송금 전 불필요한 잔액 충전을 해 예상 밖 기록 생성 | 어떤 기억도 충전 절차를 지시하지 않아 원인 연결 안 함 |

이 사례는 “기억을 넣은 실행에서 실패했으니 기억이 원인”이라는 순환 판단을 피하려는 구분입니다. 다만 LLM이 대화·추론 기록으로 분류했다는 분석 경계는 그대로 남습니다. (출처: [Appendix D·Figures 14–20](https://arxiv.org/html/2611.14320v1#A4))

### 📖 **Chapter E: How WikiTrace Uses Its Evidence**

**E.1 Descent Judge**는 descent를 연속된 기억 호출이 compilation이나 raw run을 열고 다음 환경 행동 직전에 끝나는 구간으로 정의합니다. 한 실행에서 여러 descent가 있을 수 있습니다. 판정자는 insight, 구간이 표시된 전체 실행, 한 축의 질문을 받고 trigger·target·effect를 별도 호출로 판정합니다. 각 라벨은 에이전트 메시지의 실제 인용문을 요구하며 검사 실패 시 한 번 다시 답하게 합니다.

430개 근거 탐색 실행에 총 **508개 descent**가 있습니다. 이 중 하나는 인용 검사를 두 번 통과하지 못해 trigger·target이 없고, effect는 **46개가 세 판정자의 다수 의견을 얻지 못했습니다**. effect의 세 판정자 Fleiss’ κ는 0.49입니다. “계획을 바꿨다”는 비율을 기계적으로 확정된 진실처럼 읽지 말아야 할 이유가 수치로 제시됩니다.

**E.2 How a Descent Helps**는 두 사례를 더 보여 줍니다. ScienceWorld의 전도성 검사에서는 실패 경험의 교훈이 회로에 스위치를 반드시 넣으라고 합니다. 하지만 성공 원본은 스위치 없는 회로로도 전구와 물질을 연결합니다. WikiTrace는 그 기록을 읽고 잘못된 요구를 버려 전도성 물질을 올바르게 분류합니다. Insights Only는 스위치를 유지한 상태에서 꺼진 전구를 비전도성의 증거로 해석해 틀립니다.

ALFWorld에서는 `cloth`와 `handtowel`의 구분이 중요합니다. insight는 손수건류를 찾을 때 전용 걸이를 먼저 보라고 하지만, 현재 과제의 `cloth`가 별도 물건 종류라는 사실은 말하지 않습니다. 손수건을 씻으려다 아무 일도 일어나지 않자 WikiTrace는 raw 기록에서 `cloth`를 검색해 캐비닛 안의 독립 물건임을 확인합니다. 그 뒤 현재 환경에서 실제 cloth를 찾아 씻고 넣습니다. 이는 기존 교훈의 수정과 **교훈에서 빠진 새로운 사실 발견**이 다르다는 예시입니다. (출처: [Appendix E·Figures 21–24](https://arxiv.org/html/2611.14320v1#A5))

### 📖 **Chapter F: Prompt Templates**

마지막 부록은 구현 프롬프트를 공개합니다. Figures 25–26의 컴파일러는 성공 실행에서 주요 결정, 실패 실행에서 가능한 실패 원인을 정리하고 재사용 가능한 insight를 출력하도록 합니다. 성공 라벨을 모든 행동의 정당화로 삼지 않도록, 각 해석을 실제 관찰과 연결하는 형식이 중요합니다.

Figures 27–28은 WikiTrace와 Insights Only가 기본 풀이 프롬프트에 추가하는 부분입니다. WikiTrace는 insight와 출처 식별자를 제공하고 근거 읽기를 유도하며, Insights Only는 같은 교훈에서 출처 실행 접근을 제거합니다. 실행 후 사용한 insight를 보고하는 프롬프트도 포함됩니다. 이 사후 자기보고가 §5.1의 사용량 분석과 연결됩니다.

Figures 29–31은 ALFWorld·ScienceWorld·PlanCraft의 기본 풀이 지시와 예시, 도구 인터페이스입니다. 게임의 행동·관찰 루프와 종료 조건을 유지하면서 기억 읽기가 추가되는 위치를 확인할 수 있습니다. 실제 도구를 실행한 뒤 관찰을 읽도록 하는 지시는 단순히 자유 형식 답변을 생성하는 평가와의 차이를 보여 줍니다.

Figures 32–34는 Retail·AppWorld에서 WikiTrace가 바꾸는 줄도 표시합니다. Retail은 사용자와 말하기 전 근거를 확인하되, 과거 주문·아이템·주소·결제수단을 현재 사용자 값으로 가져오지 않도록 합니다. AppWorld도 첫 API 실행 전에 사용할 insight의 근거를 읽고, 과거의 ID·값 대신 현재 API에서 확인한 값을 쓰도록 합니다. 따라서 이 비교의 효과를 읽을 때는 파일 접근과 함께 **실행 순서를 유도하는 프롬프트 변화**도 포함해야 합니다. (출처: [Appendix F·Figures 25–34](https://arxiv.org/html/2611.14320v1#A6))

## 실험 결과 심층 분석

가장 직접적인 비교는 **같은 교훈을 받은 Insights Only와 WikiTrace**입니다. 평균 3.2점의 차이는 교훈을 더 좋은 문장으로 다시 작성해서 얻은 차이가 아닙니다. 근거 자료와 그 자료를 확인하도록 하는 실행 지시를 제공했을 때 나타난 차이입니다. 반면 No Memory와의 10.7점 차이는 교훈 자체의 이득과 근거 접근의 이득이 함께 들어 있습니다.

Regression 6.5%에서 4.5%로의 변화는 **2.0%포인트 감소**입니다. 원래 풀던 문제를 놓치는 비율을 줄였다는 의미이지, 모든 오류가 2% 줄었다는 뜻은 아닙니다. Gain은 다른 분모를 사용하므로 두 비율을 단순히 더하거나 빼 전체 정확도를 복원할 수도 없습니다. 또한 8개 묶음의 단순 평균이므로 큰 묶음의 과제 하나와 작은 묶음의 과제 하나가 전체 수치에 주는 영향은 다릅니다.

통계적 근거도 분리해서 볼 필요가 있습니다. Table 1의 ±는 세 시행 간 표준편차이고, Gain·Regression의 구간은 과제별 짝을 보존한 10,000회 bootstrap입니다. 원문은 WikiTrace의 평균 Regression 구간이 재실행 기준 구간보다 아래에 놓이는 결과를 제시합니다. 모든 묶음·모든 비교의 우위가 개별 유의성 검정으로 입증됐다고 주장하지는 않습니다.

어려운 과제에서 근거 탐색이 늘고, 계획이 바뀐 경우 점수 차이가 더 큰 결과는 작동 방식을 이해하는 단서입니다. 다만 탐색 여부는 에이전트의 선택이고, 효과 라벨은 판정자의 해석입니다. 시스템 간 통제 비교와 실행 안의 관찰적 분석은 근거의 종류가 다릅니다. 이 구분을 지키면 “근거를 한 번 더 읽기만 하면 반드시 좋아진다”는 과도한 결론을 피할 수 있습니다.

재현성 측면에서는 버전 고정 논문이 데이터 분할, 모델·추론 수준, 행동 예산, 문서 형식, 구축 알고리즘, 프롬프트와 판정 기준을 제공합니다. [코드 저장소](https://github.com/yukyeongleee/wikitrace)도 논문에 연결되어 있습니다. 이 리뷰는 논문을 분석했으며 해당 코드를 실행하거나 점수를 재현한 결과는 아닙니다.

## 기술적 함의와 응용

이 연구의 의미를 리뷰어 관점에서 정리하면, 에이전트 기억은 **결론만 남기는 저장소에서 판단을 되짚을 수 있는 자료로 확장**됩니다. “이 명령을 써라”는 교훈을 저장하면서 어떤 입력·환경·관찰에서 그 판단이 나왔는지까지 연결하면, 다음 실행은 현재 상황과 과거 상황의 차이를 확인할 수 있습니다. 원본을 매번 전부 읽는 대신, 짧은 안내에서 필요한 근거로 이동하는 구성이 그 비용을 조절합니다.

또 하나는 기억 시스템의 평가 관점입니다. 새 과제를 더 많이 풀게 됐는지와 기존 능력을 얼마나 보존했는지를 분리하면, 평균 점수 하나로는 보이지 않는 변화를 볼 수 있습니다. 이는 논문이 실제로 측정한 Gain·Regression의 용도이며, 실제 제품의 안전성 전체를 입증한 지표는 아닙니다.

WikiTrace가 보여 준 것은 출처가 있는 기억도 틀릴 수 있지만, **그 기억을 의심하고 원래 관찰을 확인할 길이 있으면 더 나은 결정을 내릴 수 있다**는 점입니다. 실험은 고정 메모리와 정해진 벤치마크 안에서 이를 뒷받침합니다. 모든 교훈을 입력할 수 없을 만큼 커진 기억의 검색 문제와, 기록에 드러난 추론으로 내부 원인을 판단하는 한계는 저자가 밝힌 범위로 남습니다.
