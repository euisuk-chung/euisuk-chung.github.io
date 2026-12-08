---
type: "Paper Review"
title: "[Paper Review] GrepMem — 요약에서 빠진 단서를 원본 로그에서 다시 찾기"
description: "GrepMem이 작업 맥락은 요약하고 원본 로그는 정규식으로 검색하는 과정과, 정확한 회수와 상태 추론에서 달라지는 비용과 성능을 살펴봅니다."
date: "2026-12-08"
tags:
  - "Paper Review"
  - "AI Agent"
  - "강화학습"
  - "NLP"
resource: "https://arxiv.org/abs/2611.25123v1"
generated:
  by: "process:blog-review"
  at: "2026-12-08T06:04:20+09:00"
sources:
  - id: "arxiv:2611.25123v1"
    resource: "https://arxiv.org/abs/2611.25123v1"
    title: "Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents"
    author: "Ziyan Yang, Taiwei Shi, Jieyu Zhao"
status: "stable"
year: "2026"
analyzed_at: "2026-12-08T06:04:20+09:00"
source_authors:
  - "Ziyan Yang"
  - "Taiwei Shi"
  - "Jieyu Zhao"
source_id: "2611.25123"
source_revision: "2611.25123v1"
source_title: "Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.25123v1"
visual_sources:
  - path: "/img/reviews/2026/grepmem-review/figure-2-agent-loop.png"
    kind: "source-figure"
    source_url: "https://arxiv.org/html/2611.25123v1#S1.F2"
    caption: "원문 그림 2의 네 패널. PDF 3쪽에서 그림 영역을 잘라냈습니다."
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/grepmem-review/figure-4-stream-length.png"
    kind: "source-figure"
    source_url: "https://arxiv.org/html/2611.25123v1#S5.F4"
    caption: "입력 길이에 따른 ContextBench 정확도. PDF 7쪽에서 그림 영역을 잘라냈습니다."
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/grepmem-review/figure-5-accuracy-cost.png"
    kind: "source-figure"
    source_url: "https://arxiv.org/html/2611.25123v1#S5.F5"
    caption: "강화학습 이후 과제별 정확도와 토큰 비용. PDF 8쪽에서 그림 영역을 잘라냈습니다."
    license: "CC BY 4.0"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/eksDNPQQKDg"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=eksDNPQQKDg">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

장애 원인을 찾는 에이전트가 긴 로그를 읽고 “결제 요청이 여러 번 실패했다”고 요약했다고 해보겠습니다. 다음 질문은 “실패한 요청 중 특정 오류 코드가 나온 건은 몇 개인가?”입니다. 요약은 조사 방향을 기억하는 데 충분하지만, 빠진 오류 코드와 횟수를 되살리려면 원본 로그가 필요합니다. 다음 질문이 무엇인지 모르는 상태에서 요약할수록 이런 일이 생기기 쉽습니다.

University of Southern California의 Ziyan Yang, Taiwei Shi, Jieyu Zhao가 제안한 **GrepMem**은 모델이 현재 읽는 작업 맥락을 요약으로 줄이면서, 에이전트가 주고받은 원래 기록은 검색 가능한 텍스트 로그에 계속 쌓습니다. 필요한 단서가 빠졌다면 모델이 정규식으로 원래 줄을 되가져옵니다. 원문에서 *lossless*는 기록을 빠짐없이 보존한다는 뜻입니다. 검색에 쓸 문자열을 모델이 알아내는 문제는 남아 있습니다. 아래는 **arXiv 2611.25123v1의 PDF 17쪽과 같은 버전 HTML**을 검토한 내용입니다. (출처: [버전 고정 원문](https://arxiv.org/abs/2611.25123v1) · [1절](https://arxiv.org/html/2611.25123v1#S1))

| 원문 순서 | 다루는 내용 |
|---|---|
| 1. Introduction | 요약에서 사라지는 단서와 원본 기록을 보존하는 이유 |
| 2. Related Work | 맥락 압축, 외부 메모리, 기록 검색 방식의 비교 |
| 3. GrepMem | 상호작용 기록, 정규식 도구, 강화학습으로 검색 행동을 학습하는 방법 |
| 4. Experimental Setup | 다섯 전략의 학습 설정과 다섯 평가 조건 |
| 5. Results and Analysis | 정확도, 강화학습 전후, 입력 길이, 비용 |
| 6. Conclusion · Limitations · Ethics Statement · References | 설계의 함의, 적용 범위와 기록 관리, 관련 연구 |
| Appendix A–F | 프롬프트, 구현, 비교군, 학습, 평가, 추가 결과 |

## 핵심 기여와 혁신성

GrepMem은 **모델이 이번 호출에서 읽는 맥락**과 **과거에 실제로 보았던 기록**의 수명을 다르게 둡니다. 현재 맥락에서는 오래된 문장을 요약해도 됩니다. 원본은 로그에 남고, 필요할 때 일치하는 줄만 다시 맥락으로 들어옵니다. 요약에 어떤 정보를 남길지 미리 완벽하게 결정해야 한다는 부담이 줄어듭니다. (출처: [1절](https://arxiv.org/html/2611.25123v1#S1) · [3.1절](https://arxiv.org/html/2611.25123v1#S3.SS1))

두 번째 기여는 복잡한 검색 인프라를 세우기 전에 비교할 수 있는 기준선을 제시했다는 점입니다. 로그에 사실을 따로 추출해 넣거나 임베딩 인덱스를 만드는 절차 없이 정규식으로 원본에 접근합니다. 모델이 무엇을 검색할지, 반환된 줄을 답에 어떻게 쓸지는 같은 에피소드 안에서 학습합니다. 문서 코퍼스를 대상으로 하는 평가의 외부 검색 도구에는 별도의 임베딩 검색기가 사용됩니다. 여기서 인덱스가 없다는 설명의 범위는 **자기 상호작용 로그를 검색하는 메모리**입니다. (출처: [3.2–3.3절](https://arxiv.org/html/2611.25123v1#S3.SS2) · [부록 D](https://arxiv.org/html/2611.25123v1#A4))

## 기술적 세부사항

아래 그림에서 위쪽은 모델이 매 순간 보게 되는 맥락이고, 아래쪽은 오래된 기록도 남는 전체 로그입니다. (a) 모델의 응답과 도구 결과는 현재 맥락과 기록에 들어갑니다. (b) 맥락이 차면 원래 과업과 요약을 중심으로 다시 시작합니다. (c) 검색을 호출하면 일치한 로그 줄을 도구 결과로 받습니다. (d) 사용자 메시지부터 요약과 응답까지 시간순으로 남습니다. (출처: [그림 2](https://arxiv.org/html/2611.25123v1#S1.F2) · [알고리즘 1](https://arxiv.org/html/2611.25123v1#alg1))

![작업 맥락의 에이전트 루프, 요약 압축, 정규식 검색과 전체 로그 사이의 기록·조회 흐름]({{ '/img/reviews/2026/grepmem-review/figure-2-agent-loop.png' | relative_url }})

작업 맥락을 요약하고 필요할 때 아래쪽 전체 로그를 다시 찾는 흐름. Ziyan Yang, Taiwei Shi, Jieyu Zhao의 *Forget Freely, Grep Later*, PDF 3쪽에서 그림 영역만 잘라냈습니다. (출처: [원문 그림 2](https://arxiv.org/html/2611.25123v1#S1.F2), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

알고리즘 1의 두 생성 단계를 한 식으로 옮기면 다음과 같습니다. 여기서 $`c`$는 그 순간의 작업 맥락, $`\pi_\theta`$는 파라미터 $`\theta`$를 가진 모델 정책입니다. $`s`$는 압축 호출의 요약, $`a`$는 일반 호출의 응답입니다. 같은 모델이라도 요약 지시를 받을 때와 과업을 이어갈 때 생성하는 것이 달라집니다. (출처: [알고리즘 1](https://arxiv.org/html/2611.25123v1#alg1))

```math
\begin{aligned}
s &\sim \pi_\theta(\cdot \mid c,\text{summarize}),\\
a &\sim \pi_\theta(\cdot \mid c).
\end{aligned}
```

예를 들어 원래 로그에 `payment_timeout request=Q42`가 남아 있다면, 요약에 요청 ID가 없어도 `grep_history(pattern="request=Q42", context_lines=1)`으로 해당 줄과 앞뒤 줄을 다시 볼 수 있습니다. 횟수만 필요하다면 확인한 패턴에 `count` 옵션을 사용할 수 있습니다. 이 예시는 원문의 인자 이름을 사용해 검색 동작을 설명하려고 구성했습니다. 도구가 세는 단위는 **일치한 줄**이므로, 실제로 세고 싶은 사건과 로그 줄이 일대일인지 확인해야 합니다. (출처: [3.2절](https://arxiv.org/html/2611.25123v1#S3.SS2) · [부록 B](https://arxiv.org/html/2611.25123v1#A2))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

논문의 출발점은 긴 작업에서 중요한 정보가 **언제 중요해질지** 알기 어렵다는 것입니다. 작업이 길어지면 모델에 모든 상호작용을 계속 넣을 수 없습니다. 오래된 도구 응답을 가리거나 요약하면 작업은 이어지지만, 나중 질문의 답이 될 숫자·이름·시간이 빠질 수 있습니다. 사실을 추출해 따로 메모리를 구성하는 방식도 무엇을 어떤 단위로 모을지 결정해야 합니다. 저자들은 원본 기록을 보존하고 검색 질의를 나중에 정하는 방식으로 이 문제를 다룹니다. (출처: [1절](https://arxiv.org/html/2611.25123v1#S1))

저자들이 예고하는 성과에는 서로 다른 두 종류가 있습니다. 하나는 길고 뒤늦게 질문이 주어지는 ContextBench에서 정확한 값과 로그 단서를 되찾는 성과입니다. 다른 하나는 질문을 처음부터 알고 여러 문서를 조사하는 BCP-Multi에서도 이전 조사 결과를 재활용한다는 성과입니다. 그림 1은 강화학습 이후 비교에서 GrepMem이 정확도와 비용을 함께 놓고 봤을 때 어디에 있는지 보여 줍니다. 평균 정확도만으로 어느 과제에서 효과가 컸는지 알기는 어렵습니다. 2절에서는 다섯 전략이 무엇을 남겨 두고 무엇을 다시 꺼낼 수 있는지부터 비교합니다. (출처: [1절](https://arxiv.org/html/2611.25123v1#S1) · [그림 1](https://arxiv.org/html/2611.25123v1#S1.F1))

### 📖 **Chapter 2: Related Work**

**작업 맥락 줄이기.** ReAct 비교군은 한도에 닿을 때까지 맥락을 유지합니다. Masking은 오래된 도구 관찰을 짧은 표시로 바꾸고, SUPO와 ReSum은 필요한 내용을 요약해 작업을 이어갑니다. MemAgent·MEM1처럼 크기를 제한한 상태를 갱신하거나 Context Folding·AgentFold·CLM처럼 맥락을 직접 관리하는 방법도 있습니다. 이런 전략들을 이해하는 축은 모델이 이번 호출에서 무엇을 볼 수 있는지입니다. GrepMem은 SUPO의 요약 흐름에 원본 로그 접근을 붙입니다. (출처: [2절](https://arxiv.org/html/2611.25123v1#S2) · [표 1](https://arxiv.org/html/2611.25123v1#S2.T1))

**외부 기억 구성하기.** MemGPT는 검색할 수 있는 대화 이력에 메모장과 보관 메모리를 더합니다. Generative Agents는 최신성·중요도·관련성을 고려합니다. 분야의 다른 연구는 연결된 노트, 추출된 사실, 지식 그래프 등을 사용합니다. 이 계열은 쌓인 정보를 정리하거나 순위를 매겨 찾는 방식을 설계합니다. GrepMem에서 모델이 보는 검색 단위는 기록의 원래 줄입니다. 표 1에서 두 방법 모두 현재 맥락 밖으로 나간 내용을 검색할 수 있지만, GrepMem의 자체 로그에는 검색 인덱스가 없습니다. (출처: [2절](https://arxiv.org/html/2611.25123v1#S2) · [표 1](https://arxiv.org/html/2611.25123v1#S2.T1))

**기록 검색과 검색 행동 학습.** 저자들은 긴 입력을 프로그램으로 들여다보는 Recursive Language Models와 파일 검색 도구를 쓰는 코딩 에이전트를 관련 흐름으로 소개합니다. 과거 대화에 정규식이나 원문 재검색을 적용한 연구도 있습니다. GrepMem의 실험은 에이전트가 **지금 수행 중인 작업의 기록**을 스스로 검색하고, 그 검색을 포함한 전체 행동을 과업의 최종 보상으로 학습하는 설정으로 좁혀집니다. 3절은 이 차이를 실제 실행 흐름으로 바꿉니다. (출처: [2절](https://arxiv.org/html/2611.25123v1#S2) · [3절](https://arxiv.org/html/2611.25123v1#S3))

### 📖 **Chapter 3: GrepMem**

**3.1 Bounded Context, Persistent History.** 시작할 때 시스템 프롬프트와 과업은 현재 맥락에도, 지속 로그에도 들어갑니다. 실행한 도구와 결과, 모델 응답은 로그에 계속 추가됩니다. 작업 맥락 크기가 압축 임계값에 닿으면 모델에 요약을 요청하고, 그 요약도 로그에 기록합니다. 활성 맥락은 시스템 프롬프트, 과업, 요약을 중심으로 재구성합니다. 압축으로 모델의 화면에서 사라진 기록이 바로 검색의 대상이 되므로 첫 압축이 끝난 뒤 `grep_history`가 열립니다. 알고리즘 1에서 최종 답이 나오면 루프를 끝내고, 상호작용 예산이 다하면 도구를 닫고 최종 답변을 한 번 유도합니다. (출처: [알고리즘 1](https://arxiv.org/html/2611.25123v1#alg1) · [3.1절](https://arxiv.org/html/2611.25123v1#S3.SS1) · [부록 A](https://arxiv.org/html/2611.25123v1#A1))

**3.2 On-Demand Recall with Grep.** 모델은 이전에 본 이름, 날짜, 식별자 등으로 정규식을 구성합니다. 도구는 대소문자를 구별하지 않고 원본 기록을 줄 단위로 검사합니다. 일치한 줄에는 어느 턴의 어느 도구에서 왔는지 표시되어서 비슷한 문자열이 여러 번 나와도 출처를 따라갈 수 있습니다. 주변 줄, 페이지 이동, 집계 옵션도 있습니다. 반대로 단서가 별칭이나 다른 표현으로만 남았다면 모델이 패턴을 다시 짜야 합니다. 저장과 검색 사이에 있는 이 차이가 “로그에는 있다”와 “답에 쓸 수 있다”를 가릅니다. (출처: [3.2절](https://arxiv.org/html/2611.25123v1#S3.SS2) · [부록 B](https://arxiv.org/html/2611.25123v1#A2))

**3.3 Learning with Reinforcement Learning.** 검색 질의나 요약만 평가하는 별도 학습 신호는 없습니다. 모델은 과업 도구 사용, 맥락 압축, 기록 검색, 답안 작성이 섞인 에피소드에서 최종 정답을 기준으로 강화학습합니다. 여러 번 검색해도 근거를 답에 제대로 연결하지 않으면 보상이 늘지 않습니다. 질문에 맞는 근거를 언제 찾고 어떻게 읽을지는 해당 행동이 끝까지 이어졌을 때 받는 신호에 의존합니다. 4절에서는 이 설계와 비교군을 공통 모델 조건에서 훈련합니다. (출처: [3.3절](https://arxiv.org/html/2611.25123v1#S3.SS3) · [부록 D](https://arxiv.org/html/2611.25123v1#A4))

### 📖 **Chapter 4: Experimental Setup**

**4.1 Context Management Strategies.** 비교군은 ReAct, Masking, SUPO, MemGPT 스타일 메모리입니다. 특히 SUPO는 GrepMem이 사용하는 요약·재시작 흐름을 공유해서, 원본 기록에 돌아가는 길을 추가했을 때 차이를 읽기 좋습니다. MemGPT 스타일은 대화 검색과 보관 기억을 함께 갖추므로 검색 기능이 있다고 해서 모든 긴 입력에서 같은 성능이 나오는지를 볼 수 있습니다. 실험 구현의 세부 차이는 부록 B·C에 적혀 있습니다. (출처: [4.1절](https://arxiv.org/html/2611.25123v1#S4.SS1) · [부록 B](https://arxiv.org/html/2611.25123v1#A2) · [부록 C](https://arxiv.org/html/2611.25123v1#A3))

**4.2 Training and Shared Settings.** 다섯 전략은 thinking 모드의 Qwen3.5-9B, GRPO 기반 강화학습 설정, 32,768토큰 맥락 창과 상호작용 예산을 공유합니다. 다만 각 전략에 맞는 상호작용을 생성하면서 **별도로 학습**하므로, 강화학습 이후 비교의 모델 가중치까지 동일하지는 않습니다. 학습 에피소드 4,000개는 단일 질문 OpenResearcher 70%, 세 질문 세션 15%, ContextBench 형태의 합성 스트림 15%로 구성합니다. 단일 질문, 여러 질문 사이의 근거 재사용, 긴 로그에서 값 조회와 집계를 각각 훈련에 포함합니다. (출처: [4.2절](https://arxiv.org/html/2611.25123v1#S4.SS2) · [부록 D](https://arxiv.org/html/2611.25123v1#A4))

**4.3 Evaluation Tasks.** 질문을 먼저 주는 두 과제부터 보겠습니다. BCP-Multi는 BrowseComp 질문 830개를 섞어 겹치지 않는 276개 세 질문 묶음을 만들고, 남은 두 질문은 제외합니다. 각 묶음은 세 질문을 처음에 같이 보여 주고, 원래 약 10만 문서 코퍼스에서 총 60턴을 공유합니다. AMA-Bench file에서는 208개 기록마다 질문 12개가 주어집니다. 모든 비교군이 `grep_trajectory`로 평가용 고정 기록을 검색합니다. GrepMem의 `grep_history`는 조사하면서 **자기가 읽고 주고받은 내용**을 검색한다는 점에서 쓰임이 다릅니다. (출처: [4.3절](https://arxiv.org/html/2611.25123v1#S4.SS3) · [표 2](https://arxiv.org/html/2611.25123v1#S4.T2) · [부록 E](https://arxiv.org/html/2611.25123v1#A5))

질문을 뒤에 주는 ContextBench는 3.3만~96.8만 토큰의 스트림, 11개 길이 수준, 수준별 시드 4개를 사용합니다. KV Store는 지정한 키의 값을 정확히 되찾고, Log Triage는 조건에 맞는 로그를 찾아 답합니다. 스트림당 24문항으로 실행 한 번에 KV 576문항과 Log 480문항입니다. AMA-Bench stream은 평가용 기록 189개를 약 1.2만 문자씩 전달하며, 기록은 최대 128K토큰입니다. 기록 하나를 모두 처리한 뒤 최종 상태를 복제해서 12개 질문을 **서로 독립적으로** 풀게 합니다. 앞 질문을 풀며 복구한 정보가 다음 질문에 남는 구조가 아닙니다. (출처: [4.3절](https://arxiv.org/html/2611.25123v1#S4.SS3) · [표 2](https://arxiv.org/html/2611.25123v1#S4.T2) · [부록 E](https://arxiv.org/html/2611.25123v1#A5))

**4.4 Metrics and Reporting.** OpenResearcher와 BCP-Multi, AMA-Bench는 논문에 기재된 `gpt-5.6-sol`이 참조 답과 대조합니다. ContextBench는 공식 프로그램 채점기를 씁니다. 95% 신뢰구간은 평가 항목을 다시 뽑았을 때의 변이를 드러냅니다. 독립적인 학습 시드로 여러 차례 훈련했을 때의 변이는 여기서 측정하지 않습니다. 비용은 일반 응답에 든 토큰과 요약·검색을 처리하는 호출의 토큰을 모두 합칩니다. (출처: [4.4절](https://arxiv.org/html/2611.25123v1#S4.SS4) · [부록 E](https://arxiv.org/html/2611.25123v1#A5))

### 📖 **Chapter 5: Results and Analysis**

**5.1 Where Does GrepMem Improve Accuracy?** 평균 점수는 강화학습 전 GrepMem 60.5%, MemGPT 54.1%, 강화학습 후 GrepMem 66.4%, MemGPT 56.3%입니다. 평균 격차를 해석하려면 과제별로 봐야 합니다. GrepMem은 BCP-Multi에서 46.9%로 SUPO 38.1%보다 8.8%p 높습니다. 논문은 두 전략 모두 에피소드 평균 25~27회의 압축을 했다고 설명합니다. 반면 모든 비교군에 원래 기록을 검색할 도구를 주는 AMA-Bench file에서는 GrepMem 46.3%, MemGPT 46.4%입니다. AMA-Bench stream도 ReAct를 제외하면 RL 후 44.9~46.1%입니다. 큰 격차는 ContextBench에 집중됩니다. KV의 97.4%는 MemGPT 99.9%보다 낮지만, Log의 95.3%는 MemGPT 50.0%와 요약·마스킹 비교군의 6.6%보다 높습니다. (출처: [5.1절](https://arxiv.org/html/2611.25123v1#S5.SS1) · [표 3](https://arxiv.org/html/2611.25123v1#S5.T3))

**5.2 How Does RL Affect Context Management Strategies?** GrepMem 평균은 60.5%에서 66.4%로 5.9%p 올랐습니다. Log Triage는 75.0%에서 95.3%로 20.3%p, KV Store는 93.9%에서 97.4%로 3.5%p, BCP-Multi는 40.9%에서 46.9%로 6.0%p 올랐습니다. AMA-Bench file은 0.6%p 낮아지고 stream은 0.3%p 높아졌습니다. 저자들은 검색 질의 구성, 근거 집계, 검색 시점이 개선됐을 가능성을 제시합니다. 표는 학습 전후의 결과 차이를 보여 주며, 그 행동들이 각각 몇 점을 설명하는지는 분해하지 않습니다. (출처: [5.2절](https://arxiv.org/html/2611.25123v1#S5.SS2) · [그림 3](https://arxiv.org/html/2611.25123v1#S5.F3))

**5.3 How Does Performance Scale with Stream Length?** 그림 4의 가로축은 스트림 길이를 맥락 창의 배수로 나타냅니다. SUPO와 Masking은 입력이 길어질수록 일부 조건에서 정확도가 0에 가까워집니다. MemGPT는 Log Triage에서 약 50%를 유지합니다. GrepMem의 KV 곡선은 학습 전후 모두 높은 수준에 머물고, Log Triage는 특히 긴 구간에서 학습 후 곡선이 더 높습니다. 이 길이 실험에서 맥락 창은 그대로이고 원본 입력만 더 길어집니다. (출처: [5.3절](https://arxiv.org/html/2611.25123v1#S5.SS3) · [그림 4](https://arxiv.org/html/2611.25123v1#S5.F4))

![왼쪽 KV Store와 오른쪽 Log Triage에서 길이별 정확도를 비교한 그래프. 점선은 강화학습 전이고 실선은 이후입니다.]({{ '/img/reviews/2026/grepmem-review/figure-4-stream-length.png' | relative_url }})

왼쪽은 KV Store, 오른쪽은 Log Triage 길이별 정확도입니다. Ziyan Yang, Taiwei Shi, Jieyu Zhao의 *Forget Freely, Grep Later*, PDF 7쪽에서 그림 영역만 잘라냈습니다. (출처: [원문 그림 4](https://arxiv.org/html/2611.25123v1#S5.F4), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

**5.4 What Does Grep Cost?** 저자들은 다섯 평가에서 GrepMem이 정확도·토큰 비용의 파레토 전선에 있다고 보고합니다. 평가한 전략 중 GrepMem보다 **동시에** 더 저렴하고 더 정확한 전략이 없었다는 뜻입니다. BCP-Multi에서 SUPO보다 토큰을 약 6% 더 쓰고, AMA-Bench file에서는 약 5% 적게 씁니다. ContextBench를 합쳐 보면 SUPO 대비 약 19% 더 쓰고 MemGPT 비용의 약 29%를 씁니다. AMA-Bench stream에서는 SUPO의 약 2.3배를 쓰며 기록 한 건에 정규식 검색을 약 19번 합니다. 그에 비해 차이는 0.9%p입니다. 본문과 부록의 토큰 비용은 ReAct를 제외한 비교입니다. 보고에 사용한 ReAct 체크포인트가 보존되지 않았습니다. (출처: [5.4절](https://arxiv.org/html/2611.25123v1#S5.SS4) · [부록 F 표 6](https://arxiv.org/html/2611.25123v1#A6.T6))

### 📖 **Chapter 6: Conclusion**

논문은 짧은 작업 맥락과 완전한 상호작용 기록이 함께 있을 때 서로 보완할 수 있다고 정리합니다. 현재 진행 사항은 요약으로 이어가고, 나중에 알려진 질문에 필요한 원래 문자열은 로그로 돌아가 찾을 수 있습니다. 저자들은 이를 장시간 실행되는 에이전트의 메모리 설계를 비교할 때 쓸 수 있는 단순한 기준선으로 제안합니다. 정확한 회수가 과업의 중심일수록 차이가 컸고, 이미 요약만으로 필요한 정보를 보유하는 경우에는 비용 대비 이득이 작았습니다. (출처: [6절](https://arxiv.org/html/2611.25123v1#S6) · [5.4절](https://arxiv.org/html/2611.25123v1#S5.SS4))

### 📖 **Limitations**

저자들이 명시한 적용 범위는 통제된 벤치마크와 단일 기반 모델입니다. 실제 사용에서도 같은 결과가 나올지는 이 실험만으로 알 수 없습니다. 글자 패턴을 명시할 수 없는 단서는 어휘 검색이 잘 찾지 못할 수 있습니다. 요약이 필요한 정보를 이미 담고 있는 경우에는 추가 검색이 비용을 늘립니다. 저자들은 원본 검색이 언제 가치가 있고, 어떤 상황에서 선택적으로 사용할지 찾는 문제를 후속 방향으로 제시합니다. (출처: [Limitations](https://arxiv.org/html/2611.25123v1#Sx1))

### 📖 **Ethics Statement**

실험은 기존 벤치마크, 고정된 오프라인 코퍼스와 공개 에이전트 기록을 사용했습니다. 사람을 실험 대상으로 모집하거나 새 개인정보를 수집하지 않았습니다. 실제 서비스에서 원본 상호작용을 남기면 민감한 정보도 함께 쌓일 수 있어 저자들은 배포 환경에 맞는 접근 통제와 보존 정책을 요구합니다. 원문의 공개 관련 문장은 코드, 프롬프트, 학습 체크포인트를 공개하겠다는 계획으로 적혀 있습니다. (출처: [Ethics Statement](https://arxiv.org/html/2611.25123v1#Sx2))

### 📖 **References**

비교를 따라갈 때는 SUPO가 요약·재시작의 출발점이고 MemGPT가 메모리 관리 비교군의 출발점이라는 점을 구분하면 됩니다. BrowseComp-Plus는 조사용 평가 문서와 질문의 출처이고, AMA-Bench와 ContextBench는 기록에 대한 질문과 평가 절차의 출처입니다. 부록에서는 이 연구들을 그대로 쓴 부분과, 세 질문 묶음·별도 검색 도구처럼 GrepMem 평가에 맞춰 바꾼 부분이 드러납니다. (출처: [References](https://arxiv.org/html/2611.25123v1#bib) · [부록 C](https://arxiv.org/html/2611.25123v1#A3) · [부록 E](https://arxiv.org/html/2611.25123v1#A5))

### 📖 **Appendix A: Prompts**

**시스템 프롬프트와 검색 도구.** 문서 검색은 상위 10개 문서와 문서 앞부분을 반환하고, 개별 문서 열기는 최대 8,192토큰을 반환합니다. 시스템 프롬프트에서 검색 도구 설명은 첫 압축 전에는 비어 있다가 이후 `grep_history` 설명으로 바뀝니다. 도구의 패턴 예시에는 모델이 실제로 본 이름·숫자·ID가 권장됩니다. (출처: [부록 A](https://arxiv.org/html/2611.25123v1#A1))

**압축, 재시작, 비교군과 턴 예산.** 요약 프롬프트는 근거 문서 ID·URL, 답 후보의 검증 정도, 해결한 단서와 실패한 접근, 다음 행동을 남기라고 요청합니다. 재시작 메시지는 과업과 요약을 다시 주고, GrepMem에서만 원본 기록이 검색 가능하다고 안내합니다. Masking은 오래된 관찰을 표시문으로 바꾼다고 알리고 MemGPT는 메모장·보관소·검색, 압축 전 경고와 압축 지시를 받습니다. 또 GrepMem의 검색 전용 응답은 에피소드당 최대 10회까지 턴 예산에서 제외되고 MemGPT에도 대응 규칙이 있습니다. 턴 한도가 끝난 경우에는 강제 답변용 호출이 들어가며, 창이 이미 가득 찬 ReAct는 강제 답변 호출을 할 수 없어 답 없이 종료됩니다. (출처: [부록 A](https://arxiv.org/html/2611.25123v1#A1) · [부록 D 표 4](https://arxiv.org/html/2611.25123v1#A4.T4))

### 📖 **Appendix B: Implementation Details**

**로그 형식과 검색 출력.** 로그 레코드는 턴·도구 정보가 담긴 머리말과 원문을 갖습니다. 예전 grep 출력은 원래 기록의 반복이므로 다음 grep이 일치 줄을 찾을 때 건너뜁니다. 결과는 오래된 순서이며 기본은 10개, 최대 30개입니다. 일치 줄의 주변은 기본 1줄, 최대 3줄이고 응답은 6천 문자에서 제한됩니다. 검색이 10초를 넘으면 중단하고 잘못된 패턴은 오류를 돌려줍니다. 원문의 예에서는 문서 ID와 출생연도 패턴을 함께 검색해 도구 출력과 압축 요약에 걸리는 줄을 한 번에 보여 줍니다. (출처: [부록 B](https://arxiv.org/html/2611.25123v1#A2))

**압축 호출을 창에 맞추기.** 커다란 도구 출력 여러 개가 한 턴에 돌아오면 요약을 시키기 전에 이미 임계값을 넘길 수 있습니다. 구현은 직전 호출의 실제 토큰 수로 문자 기반 추정을 보정한 뒤, 시스템 프롬프트·과업·가장 최근 턴을 보존하면서 오래된 턴부터 압축 요청에서 뺍니다. 필요하면 최근 도구 출력도 줄입니다. 모델이 압축 요청에서 텍스트 대신 도구를 호출하려 하면 추론의 마지막 부분을 요약으로 사용합니다. 기록을 보관하는 일과 요약 호출 자체를 모델에 입력할 수 있게 하는 일은 이렇게 별도로 처리됩니다. (출처: [부록 B](https://arxiv.org/html/2611.25123v1#A2))

### 📖 **Appendix C: Baselines**

**Masking.** 오래된 관찰을 묶어서 가려 다음 호출이 임계값의 절반 아래로 내려가도록 합니다. 스트림에서 관찰은 새로 들어온 사용자 메시지입니다. Qwen3.5가 에피소드 내 각 턴의 추론을 보존하기 때문에 관찰만 가려도 모자랄 수 있습니다. 구현은 그런 경우 오래된 추론을 지우고 행동을 남기며, 그래도 공간이 부족하면 턴 전체를 비웁니다. (출처: [부록 C](https://arxiv.org/html/2611.25123v1#A3))

**MemGPT.** 메모장과 메시지 큐를 둡니다. 임계값의 70%에서 모델이 경고를 받고, 임계값에 닿으면 오래된 메시지를 내보낸 뒤 도구 없이 재귀적으로 요약합니다. 대화 검색은 대소문자를 무시한 부분 문자열 검색으로 메시지 단위 결과를, 보관소는 이 구현에서 BM25 순위로 항목을 페이지당 다섯 개씩 돌려줍니다. ContextBench에서는 스트림의 한 연산에 메모리 도구 응답을 최대 8번 허용합니다. 기억을 설계하는 방식과 도구 호출 단위가 GrepMem과 다르므로 이 결과는 논문이 구현한 **MemGPT 스타일 비교군**의 성능입니다. (출처: [부록 C](https://arxiv.org/html/2611.25123v1#A3))

### 📖 **Appendix D: Training Details**

**데이터와 학습 시퀀스.** 세 질문 묶음은 OpenResearcher 학습 질문을 시드 2로 섞어 만들며 단일 질문 훈련과 일부 질문을 공유할 수 있습니다. ContextBench 형태의 학습 입력은 시드 1000 이상, 평가는 42~45를 사용합니다. 서로 같은 맥락을 이어 쓰는 호출들은 하나의 학습 시퀀스로 합칩니다. 압축이나 새 스트림 입력으로 맥락이 바뀌면 새 시퀀스가 됩니다. 이때 압축과 메모리 호출 자체도 학습에 포함되며 한 에피소드의 시퀀스는 같은 에피소드 수준의 어드밴티지, 즉 정책을 어느 방향으로 갱신할지 알려주는 학습 신호를 공유합니다. (출처: [부록 D](https://arxiv.org/html/2611.25123v1#A4))

**하이퍼파라미터·계산과 보상.** 표 4는 80스텝, 스텝당 프롬프트 8개와 프롬프트당 롤아웃 8개, 32,768토큰 창, 생성 예산 4,096토큰, 압축 임계값 28,672토큰을 제시합니다. 기준 설정은 학습 8개와 롤아웃 16개의 H100을 사용하고 ReAct는 롤아웃에 8개를 씁니다. 검색 서버는 별도 GPU 3개를 공용으로 씁니다. 전체 훈련 비용은 약 6천 H100시간입니다. OpenResearcher는 질문별 정오를, ContextBench는 공식 채점기 결과를 사용하며 개별 요약이나 grep 호출에는 별도 보상을 주지 않습니다. 추론의 토큰 비용과 이 학습 자원 수치는 서로 다른 측정입니다. (출처: [부록 D](https://arxiv.org/html/2611.25123v1#A4) · [표 4](https://arxiv.org/html/2611.25123v1#A4.T4))

### 📖 **Appendix E: Evaluation Details**

**벤치마크 단위.** BrowseComp 묶음은 시드 1의 동일한 분할을 전략과 체크포인트에 걸쳐 유지합니다. ContextBench는 KV Store 6개 길이 수준과 Log Triage 5개 길이 수준을 각각 네 시드에서 실행합니다. KV 값 끝의 해시까지 맞아야 합니다. AMA-Bench stream은 기록의 마지막 상태에서 질문마다 다시 시작하고, file은 하나의 세션에서 12문항을 같이 풉니다. (출처: [부록 E](https://arxiv.org/html/2611.25123v1#A5))

**샘플과 재평가.** 평가 코드는 처음에 모델이 도구 호출 형태로 응답했을 때 추론 부분에 남긴 압축 요약을 버리는 문제가 있었습니다. 학습은 별도 서빙 경로를 사용했습니다. 저자들은 평가 하네스를 고쳐 영향받은 SUPO·GrepMem 설정을 다시 평가했고, 최종 RL 결과의 평가 항목 평균에 전략별 샘플 3개를 사용합니다. 선택 체크포인트가 남지 않은 ReAct는 2개입니다. 95% 구간은 평가 항목의 짝을 유지한 부트스트랩 1만 번으로 계산합니다. AMA-Bench 질문 유형별 분석은 서로 관련된 질문을 포함한 기록을 단위로 다시 뽑았습니다. 비용 측정은 같은 설정에서 실행한 표본을 사용하되, MemGPT는 추가 실행이 여러 서버에 분산되어 일반 실행 두 번의 평균을 사용했습니다. (출처: [부록 E](https://arxiv.org/html/2611.25123v1#A5))

### 📖 **Appendix F: Additional Results**

**체크포인트 변동과 AMA-Bench 하위 집단.** SUPO의 BCP-Multi 수치는 직전 평가 42.9%에서 보고된 학습 후 모델 38.1%로 내려갔습니다. GrepMem의 Log Triage도 이전 평가 두 지점에서 97.3%에서 88.1%까지 내려간 예가 있습니다. AMA-Bench stream에서 창을 넘는 기록 65개만 보면 GrepMem 41.7%, SUPO 39.4%로 2.3%p 차이가 났지만, 차이의 95% 구간은 −0.2~4.9%p로 0을 포함합니다. 회상·인과·상태 갱신·상태 추상화 네 질문 유형에서도 SUPO와 GrepMem의 차이는 통계적으로 유의하지 않았다고 저자들은 보고합니다. (출처: [부록 F](https://arxiv.org/html/2611.25123v1#A6) · [표 5](https://arxiv.org/html/2611.25123v1#A6.T5))

**토큰과 실제 실행 시간.** 표 6은 에피소드당 평균 총 처리 토큰과 모델 호출 수를 같이 공개합니다. ContextBench는 에피소드 대신 스트림당 수치입니다. PDF 16쪽에 실린 그림 6은 토큰 수 대신 에피소드당 실제 경과 시간(분)을 로그 눈금으로 비교합니다. ContextBench의 시간 단위는 스트림 한 건입니다. 저자들은 시간 기준으로도 GrepMem이 다섯 과제 모두에서 파레토 전선에 있다고 보고합니다. ContextBench에서는 KV Store 38분 대 61분, Log Triage 56분 대 84분으로 GrepMem이 SUPO보다 짧았다고 보고합니다. 처리 토큰에서 더 쓰면서 시간은 더 짧은 경우입니다. 시간이 여러 에피소드를 공용 서버에서 동시에 실행한 근삿값이라는 측정 조건도 같이 봐야 합니다. (출처: [부록 F 표 6](https://arxiv.org/html/2611.25123v1#A6.T6) · [그림 6](https://arxiv.org/html/2611.25123v1#A4.F6))

## 실험 결과 심층 분석

| 강화학습 후 정확도 (%) | BCP-Multi | AMA file | AMA stream | ContextBench KV | ContextBench Log | 5개 평균 |
|---|---:|---:|---:|---:|---:|---:|
| ReAct | 0.2 | 38.3 | 26.6 | 0.0 | 0.0 | 13.0 |
| SUPO | 38.1 | 45.5 | 45.2 | 13.9 | 6.6 | 29.8 |
| Masking | 34.8 | 44.5 | 44.9 | 20.7 | 6.6 | 30.3 |
| MemGPT | 39.9 | 46.4 | 45.4 | 99.9 | 50.0 | 56.3 |
| GrepMem | 46.9 | 46.3 | 46.1 | 97.4 | 95.3 | 66.4 |

원문 표 3의 강화학습 후 수치를 옮겼습니다. ContextBench KV는 값의 정확 일치, Log는 답의 정확 일치입니다. 평균 66.4%에 가장 크게 기여한 대비는 긴 로그에서 원래 줄을 찾아야 하는 Log Triage입니다. BCP-Multi에서도 같은 세션에서 앞 질문의 조사 근거를 회수하는 이득이 나타납니다. AMA-Bench file은 모든 모델에 이미 평가용 기록의 정규식 검색을 제공하므로, 별도의 자기 기록 검색이 주는 추가 이득을 평가하는 조건에 가깝습니다. (출처: [표 3](https://arxiv.org/html/2611.25123v1#S5.T3) · [4.3절](https://arxiv.org/html/2611.25123v1#S4.SS3) · [5.1절](https://arxiv.org/html/2611.25123v1#S5.SS1))

![다섯 과제에서 강화학습 후 전략별 정확도와 처리 토큰을 비교한 그래프. 점선은 정확도와 비용에서 함께 앞서는 경쟁 전략이 없는 경계입니다.]({{ '/img/reviews/2026/grepmem-review/figure-5-accuracy-cost.png' | relative_url }})

강화학습 후 과제별 정확도와 토큰 비용입니다. Ziyan Yang, Taiwei Shi, Jieyu Zhao의 *Forget Freely, Grep Later*, PDF 8쪽에서 그림 영역만 잘라냈습니다. (출처: [원문 그림 5](https://arxiv.org/html/2611.25123v1#S5.F5), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

| 에피소드당 처리 토큰 / 모델 호출 수 | SUPO | Masking | GrepMem | MemGPT |
|---|---:|---:|---:|---:|
| BCP-Multi | 115만 / 84 | 94.9만 / 51 | 122만 / 88 | 197만 / 101 |
| AMA-Bench file | 59만 / 41 | 49만 / 34 | 56만 / 38 | 67.4만 / 38 |
| AMA-Bench stream | 37.7만 / 24 | 40.4만 / 23 | 86.9만 / 56 | 130만 / 67 |
| ContextBench 스트림당 | 211만 / 114 | 241만 / 112 | 251만 / 154 | 860만 / 391 |

그림 5에서 AMA-Bench stream은 토큰이 늘어날 때 정확도가 얼마나 달라지는지를 읽기 좋은 사례입니다. GrepMem은 SUPO 대비 평균 49.2만 토큰을 더 처리하면서 정확도가 45.2%에서 46.1%로 높아지는 수준이었습니다. 반면 ContextBench는 GrepMem이 MemGPT보다 훨씬 적은 토큰을 처리하고 Log Triage에서 큰 차이를 보였습니다. **질문이 입력 후에 주어진다**는 공통점만으로 검색의 효과를 예측하기는 어렵습니다. 해시까지 같은 값을 찾아야 하는 문제와 여러 시점의 상태 변화를 종합해야 하는 문제는 되찾은 한 줄의 역할이 다릅니다. (출처: [표 3](https://arxiv.org/html/2611.25123v1#S5.T3) · [그림 5](https://arxiv.org/html/2611.25123v1#S5.F5) · [표 5](https://arxiv.org/html/2611.25123v1#A6.T5) · [표 6](https://arxiv.org/html/2611.25123v1#A6.T6))

## 기술적 함의와 응용

여러 문서를 오가며 조사하는 에이전트에 적용한다면, 진행 메모에는 지금까지 확인한 가설과 다음 행동을 담고 원본에는 문서 ID·응답 본문·검색 결과를 기록하는 구성을 생각할 수 있습니다. 다음 질문이 정확한 날짜나 ID를 요구하면 원본에서 다시 확인하고, 인과관계를 묻는다면 돌아온 여러 줄을 이어 읽습니다. 같은 기록을 보존해도 질문이 요구하는 답의 종류에 따라 검색에 기대할 역할이 다릅니다. (출처: [3절](https://arxiv.org/html/2611.25123v1#S3) · [5.1절](https://arxiv.org/html/2611.25123v1#S5.SS1) · [부록 F](https://arxiv.org/html/2611.25123v1#A6))

**현재 작업에 필요한 압축**과 **나중에 원래 증거로 돌아갈 수 있는 보존**은 서로 다른 문제입니다. 숫자와 식별자가 중요하고 로그에 실제 문자열이 남는 작업에서는 단순한 검색만으로도 회수 성능이 달라졌습니다. 기록을 실제 서비스에 보존할 때는 과업이 요구하는 재검색 범위와 함께 민감한 상호작용의 접근 권한과 보존 기간도 정해야 합니다. (출처: [6절](https://arxiv.org/html/2611.25123v1#S6) · [Limitations](https://arxiv.org/html/2611.25123v1#Sx1) · [Ethics Statement](https://arxiv.org/html/2611.25123v1#Sx2))
