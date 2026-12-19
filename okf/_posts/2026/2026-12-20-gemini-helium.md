---
type: "Model Review"
title: "[Model Review] Gemini Helium — 업무 자동화 점수 52%, 다섯 번 맡겨도 될까?"
description: "Gemini Helium의 업무 자동화 점수 52%가 무엇을 세는지, 코딩 도구와 추론 설정에 따라 비교 결과가 어떻게 달라지는지 살펴봅니다."
date: "2026-12-20"
tags:
  - "Model Review"
  - "Gemini"
  - "Google"
  - "AI Agent"
resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-20T06:03:16+09:00"
sources:
  - id: "google:gemini-helium"
    resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf"
    title: "Gemini Helium Model Card"
    author: "Google DeepMind"
  - id: "google:gemini-helium:eval"
    resource: "https://deepmind.google/models/evals-methodology/gemini-helium/"
    title: "Gemini Helium Model evaluation"
    author: "Google DeepMind"
  - id: "google:gemini-helium:launch"
    resource: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
    title: "Introducing Gemini Helium"
    author: "Google"
status: "stable"
year: "2026"
analyzed_at: "2026-12-20T06:03:16+09:00"
source_id: "google:gemini-helium"
source_revision: "sha256:a52be95184148868a38f56944223499bb6faf01bcfee24f671518d8b4249b350"
source_type: "model"
source_url: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf"
visual_sources:
  - path: "/img/reviews/2026/gemini-helium/pass-five.svg"
    kind: "reviewer-diagram"
    source_url: "https://deepmind.google/models/evals-methodology/gemini-helium/#page=3"
    caption: "AutomationBench의 다섯 번 모두 통과 기준을 적용한 예시"
---

## 카드 개요와 전체 구조

월요일마다 팀별 주간 보고서를 모아 한 장으로 정리한다고 해보겠습니다. 이번 주에는 분명히 잘했는데, 다음 주엔 한 팀을 빼먹고 그다음 주엔 지난주 파일을 가져옵니다. 이 정도면 매번 제가 다시 열어 봐야겠죠.

그래서 Gemini Helium 모델 카드에서 제일 먼저 눈에 들어온 숫자가 **52%**였습니다. 업무 자동화 시험에서 받은 점수인데, 제가 궁금했던 건 딱 하나였습니다. **한 번 잘한 일을 다음에도 잘할까?**

Google은 2026년 12월 18일 Helium을 발표했습니다. 공식 목록에 적힌 카드 갱신일도 12월 18일이고, PDF에는 발행 월이 2026년 12월로 기재돼 있습니다. 표지를 포함해 10쪽입니다. 모델의 계보와 데이터, 구현, 배포 경로를 거쳐 평가 결과가 나오고, 뒤쪽에는 사용 범위와 안전성 판단이 이어집니다. 아래 쪽수는 PDF 뷰어 기준입니다. (출처: [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), [모델 카드](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf), [공식 카드 목록](https://deepmind.google/models/model-cards/))

## 핵심 기여와 혁신성

Helium은 Gemini 4 Hydrogen을 바탕으로 만들었습니다. Google이 내세운 변화는 같은 수준의 답을 얻기까지 생성하는 토큰 수입니다. 토큰은 모델이 글을 읽고 쓸 때 처리하는 작은 단위입니다. Google에 따르면 Helium은 기본 추론 설정에서 Hydrogen의 최고 지능 지수에 도달하면서 출력 토큰을 40% 넘게 줄였습니다. **두 모델이 같은 점수에 도달하는 지점**을 비교한 수치입니다. 뒤에 나올 각 모델의 최고 점수 비교와 구별할 필요가 있습니다. (출처: [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/))

## 기술적 세부사항

위의 주간 보고서 예시에서 같은 조건으로 다섯 번 시도했다고 가정해 보겠습니다. 네 번은 모든 팀의 보고서를 모았고, 한 번은 한 팀을 빠뜨렸습니다. 개별 시도 기준으로 성공률은 80%입니다. 그런데 AutomationBench에서 쓰는 **Pass^5** 규칙을 적용하면 이 과제는 탈락입니다.

![다섯 번 모두 통과한 과제 A와 한 번 실패해 제외된 과제 B의 채점 예시]({{ '/img/reviews/2026/gemini-helium/pass-five.svg' | relative_url }})

다섯 칸이 모두 통과인 과제만 셉니다. 설명을 위해 만든 예시입니다. (출처: [평가 방법 3쪽](https://deepmind.google/models/evals-methodology/gemini-helium/#page=3))
{: .caption}

이렇게 세면 가끔 틀리는 과제와 매번 틀리는 과제가 똑같이 0점입니다. 그래서 이 숫자로는 사람이 몇 번이나 고쳐줘야 하는지까지 알 수 없습니다. 대신 다섯 차례 모두 평가 기준을 충족한 과제가 몇 개인지 볼 수 있습니다.

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Model Information**

**Description · Model dependencies.** Helium은 요청이 많이 들어오는 서비스와 여러 보조 에이전트를 동시에 쓰는 작업을 겨냥합니다. 한 에이전트가 팀별 보고서를 모으고 다른 에이전트가 수치를 확인한다면, 마지막 정리는 두 작업이 모두 끝나야 시작할 수 있습니다. 이런 구조에서는 유독 오래 걸리는 한 건이 전체 대기 시간을 좌우합니다. (출처: [카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=2))

**Inputs · Outputs.** 텍스트, 이미지, 오디오, 동영상을 받을 수 있습니다. 입력과 출력을 합쳐 최대 100만 토큰을 담는 하나의 문맥 창을 씁니다. 기본 동기 요청의 출력 상한은 12만 8천 토큰이고, 백그라운드에서 긴 출력을 생성할 때는 최대 100만 토큰입니다. 입력으로 90만 토큰을 이미 썼다면 같은 창에 남은 공간은 산술적으로 10만 토큰입니다. 입력과 출력의 최대치를 더해 쓸 수는 없습니다. (출처: [카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=2))

**Architecture.** 구조 설명은 기반 모델인 Hydrogen의 카드로 연결됩니다. Helium의 추론 비용이 줄었다는 결과만으로 층수나 파라미터 수가 얼마나 달라졌는지 추정하기는 어렵습니다. (출처: [카드 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=3))

### 📖 **Chapter 2: Model Data**

**Training Dataset · Training Data Processing.** 학습 자료와 전처리 항목도 각각 Hydrogen 문서를 참조합니다. Helium에 추가로 사용한 데이터의 규모나 구성 비율은 이 카드에 따로 적혀 있지 않습니다. 긴 입력을 다루는 시험에서 점수가 오른 이유를 특정 학습 자료로 설명할 근거는 여기까지 읽어서는 얻기 어렵습니다. (출처: [카드 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=3))

### 📖 **Chapter 3: Implementation and Sustainability**

**Hardware · Software.** 학습 장비와 소프트웨어, 지속가능성에 관한 설명 역시 Hydrogen 카드를 가리킵니다. 이 부분을 읽을 때 출력 토큰 절감과 전력 소비를 구분해 두면 좋습니다. 앞의 40%는 생성한 토큰을 센 값입니다. Helium 한 요청의 전력량이나 학습 전체의 탄소 배출량은 이 절에 제시되지 않습니다. (출처: [카드 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=3), [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/))

### 📖 **Chapter 4: Distribution**

카드에는 Gemini 앱, Gemini API, Google AI Studio, 기업용 API, Google Antigravity, 검색의 AI 모드와 일부 Workspace 기능이 나옵니다. 출시 글을 함께 읽으면 이용 방식에 차이가 있습니다. 개발자는 API에서 추론 단계를 정할 수 있고, 무료 앱 사용자는 질문에 따라 모델이 자동으로 선택될 때 Helium을 접하게 됩니다. 앱에 같은 질문을 다시 입력하는 실험이라면 매번 어떤 모델이 응답했는지부터 확인해야 합니다. (출처: [카드 3–4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=3), [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/))

### 📖 **Chapter 5: Evaluation**

**Approach.** Google은 전반적인 역량, 코딩, 지식 업무, 멀티모달 이해, 긴 문맥, 과학과 추론을 평가했습니다. 별도 설명이 없으면 Gemini 계열은 안전 필터를 켜고, 가능한 추론 설정 중 각 모델의 점수가 가장 높은 설정을 보고합니다. 비교 모델 수치는 항목에 따라 공급사가 발표한 결과와 공개 순위표, Google이 직접 측정한 결과가 섞여 있습니다. (출처: [카드 4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=4), [평가 방법 2쪽](https://deepmind.google/models/evals-methodology/gemini-helium/#page=2))

**Results.** 카드에 실린 2026년 12월 결과를 옮겼습니다. 첫 줄은 지수이고 나머지는 백분율입니다. 대시(—)는 해당 조건의 비교값이 카드에 없다는 뜻입니다. (출처: [카드 5쪽 결과표](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=5))

| 평가와 조건 | Helium | Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | ---: | ---: | ---: | ---: |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep · mini-SWE | 9.1% | 5.3% | 6.2% | 6.1% |
| SWE-sweep · Antigravity CLI | 18.9% | 13.5% | — | — |
| Terminal-Bench 4.1 · 부정행위 보정 | 60.0% | 59.7% | 53.3% | 63.9% |
| Agents’ Last Exam v1.1 | 74.3% | 67.3% | 65.0% | 68.8% |
| AutomationBench v1.5 · Pass^5 | 52.0% | 44.0% | 24.0% | 35.0% |
| MKA · 가중 만족률 | 53.8% | 53.4% | 43.8% | 52.0% |
| Video-MME-v2 · 그룹 점수 | 64.6% | 64.1% | 56.7% | 49.0% |
| GraphWalks · BFS F1 | 86.8% | 58.5% | 76.0% | 77.9% |
| Terminal-Bench Science | 61.0% | 52.9% | 58.3% | 59.9% |
| HLE-Diamond | 64.7% | 58.8% | 47.3% | 53.3% |

**코딩.** SWE-sweep은 저장소에서 버그를 찾아 고치는 과정을 여러 하위 작업으로 나누고 가중치를 적용합니다. mini-SWE 조건은 과제 100개를 대상으로 합니다. Helium은 과제마다 한 번 시도했고, Antigravity CLI 쪽에서는 보조 에이전트가 병렬로 일했습니다. 9.1%와 18.9%는 같은 모델에 서로 다른 작업 환경을 붙인 결과입니다. 버그를 끝까지 고친 건수가 두 배가 됐다고 읽으면 곤란합니다. (출처: [평가 방법 2쪽](https://deepmind.google/models/evals-methodology/gemini-helium/#page=2), [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/))

**지식 업무.** Agents’ Last Exam은 122개 과제에 대해 5시간의 작업 시간을 허용하고 채점 기준별 점수를 평균합니다. AutomationBench는 Zapier의 v1.5.3 공개 결과를 가져옵니다. 여기서 앞의 질문에 답이 나옵니다. 과제 100개 중 다섯 번 모두 통과한 과제가 Helium은 52개, Hydrogen은 44개입니다. (출처: [평가 방법 3쪽](https://deepmind.google/models/evals-methodology/gemini-helium/#page=3))

**멀티모달과 긴 문맥.** 동영상 시험에서는 Gemini 두 모델에 영상과 소리를 함께 줬고, 다른 두 모델에는 API 제약으로 화면만 줬습니다. 한편 GraphWalks의 200문제는 네 모델 모두 길이 25만 6천~100만 토큰인 입력으로 평가했습니다. 시작점 주변부터 차례로 연결을 따라가는 너비 우선 탐색(BFS)에서, 찾아야 할 지점을 얼마나 빠짐없이 정확하게 골랐는지 F1으로 봅니다. 여기서 두 Gemini의 차이는 28.3%p입니다. 긴 계약서를 요약하는 정확도가 그만큼 올랐다는 의미로 옮기기는 어렵습니다. (출처: [평가 방법 3쪽](https://deepmind.google/models/evals-methodology/gemini-helium/#page=3))

**과학과 추론.** Terminal-Bench Science 0.1에서 Gemini의 값은 과제당 세 번 실행한 평균 보상입니다. GPT와 Claude의 수치는 각 회사의 공개 자료에서 가져왔습니다. HLE-Diamond는 Artificial Analysis 순위표에서 가져온 결과입니다. (출처: [평가 방법 3쪽](https://deepmind.google/models/evals-methodology/gemini-helium/#page=3))

### 📖 **Chapter 6: Intended Usage and Limitations**

**Benefit and Intended Usage.** Google은 응답 속도가 중요한 대량 요청과 병렬 작업부터 일상 개발, 단계가 많은 코딩, 사무 자동화, 개인 비서까지를 예로 듭니다. 출시 글에는 응답이 빨라야 하는 요청을 적절한 곳으로 보내는 작업에 개발자가 최소 추론 단계인 minimal을 선택할 수 있다고 적혀 있습니다. (출처: [카드 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=5), [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/))

**Known Limitations · Acceptable Usage.** 카드에 명시한 지식 기준 시점은 2026년 3월입니다. 분야에 따라 더 오래된 정보를 답할 수 있습니다. 사실과 다른 답변, 간헐적인 지연과 시간 초과도 언급합니다. 추론 강도를 높이면 성능을 위해 토큰을 더 쓸 때도 있습니다. 허용되는 사용 범위는 Hydrogen 카드로 연결됩니다. (출처: [카드 6–7쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=6))

### 📖 **Chapter 7: Safety & Security**

**Evaluation Approach · Safety Policies.** 평가 방식과 정책의 배경은 Hydrogen 문서에, Helium의 세부 평가 내용은 별도 안전 보고서에 연결됩니다. 카드 본문에서는 비교 대상이 중간에 바뀝니다. 먼저 모델이 요청에 어떻게 답하는지 볼 때는 Hydrogen과 비교합니다. (출처: [카드 7쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=7))

**Training and Development Evaluation Results.** 아래 값은 Hydrogen을 기준으로 한 자동 평가 점수의 변화입니다. 마지막 행만 낮을수록 좋습니다. (출처: [카드 8쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=8))

| 평가 항목 | Helium의 변화 |
| --- | ---: |
| 텍스트 요청의 정책 준수 | 0.00%p |
| 여러 언어에서의 정책 준수 | −0.40%p |
| 이미지와 텍스트를 함께 받은 경우의 정책 준수 | +3.50%p |
| 거절 응답의 어조 | −2.00%p |
| 응답 가능한 요청을 부당하게 거절한 비율 | −6.00%p |

거절할 필요가 없는 질문에는 더 자주 답했습니다. 정작 거절할 때 객관적이고 중립적인 어조를 유지하는 점수는 내려갔습니다. 거절을 결정하는 일과 그 결정을 설명하는 일을 따로 채점한 덕분에 보이는 차이입니다.

**Frontier Safety Assessment.** 중대한 역량 변화가 있었는지를 판단할 때는 직전의 정식 위험 평가 대상이었던 Gemini Argon이 기준입니다. 일반 역량 상승폭은 전체 평가를 다시 실시할 기준에 미치지 않았습니다. 다만 생물과 사이버 보안 영역에서는 추가 평가를 했고, 두 영역 모두 중대 역량 기준에 도달했을 가능성을 배제할 수 없다고 적었습니다. (출처: [카드 8–9쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=8))

화학·방사선·핵, 유해한 조작, 머신러닝 연구 자동화와 가속 항목은 Argon에서 해당 기준에 이르지 않았다는 판단을 이어받았습니다. 통제 상실과 관련된 은폐 및 상황 인식 항목은 기준 도달 가능성을 배제할지 판정하지 않았습니다. (출처: [카드 9–10쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=9))

**Risks and Mitigations.** Google은 학습 자료 필터링과 후속 학습, 제품과 시스템의 필터, 이용 상황 모니터링을 함께 적용한다고 설명합니다. 외부 문서 속 지시가 모델의 행동을 바꾸는 간접 프롬프트 주입도 계속 대응하는 문제로 명시했습니다. (출처: [카드 10쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=10))

## 평가 결과 심층 분석

같은 코딩 시험인데도 어떤 두 칸을 고르느냐에 따라 결론이 달라집니다. mini-SWE끼리 비교하면 Helium이 Hydrogen보다 3.8%p 높고, Antigravity CLI끼리 비교하면 5.4%p 높습니다. Helium 안에서만 실행 환경을 바꿔 보면 9.8%p 차이입니다. 이 마지막 숫자에는 도구와 병렬 실행 조건이 함께 들어갑니다. 어느 하나가 기여한 몫은 이 표에서 분리할 수 없습니다.

반면 Terminal-Bench 4.1에서는 두 Gemini가 0.3%p 차이입니다. 이 시험은 다섯 번의 시도를 평균하고, 채점 규칙을 악용해 실격된 시도에는 0점을 줍니다. 앞에서 본 다섯 번 모두 성공해야 하는 채점법과도 다릅니다. 이 점수 차이의 신뢰구간과 통계적 유의성 검정은 카드에 보고되지 않았습니다. (출처: [카드 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=5), [평가 방법 2–3쪽](https://deepmind.google/models/evals-methodology/gemini-helium/#page=2))

비용과 시간도 조건이 다릅니다. Google 내부 실시간 코딩 시험에서 추정 비용이 20~30% 줄어든 설정은 medium이고, 코딩 한 차례를 최대 두 배 빠르게 끝낸 설정은 xhigh입니다. 두 이득을 한 요청에서 동시에 얻었다고 가정하면 예산 계산부터 어긋납니다. (출처: [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/))

## 기술적 함의와 응용

주간 보고서로 돌아가 보겠습니다. 제가 이 일을 맡긴다면 지난주 파일이 섞여 있는 폴더를 그대로 두고 같은 요청을 다섯 번 해볼 것 같습니다. 팀이 빠졌는지, 날짜가 맞는지, 합계가 원본과 같은지 매번 따로 표시해 두고요.

네 번 잘하고 한 번 틀린 결과를 어디까지 받아들일 수 있는지는 그다음 일에 달려 있습니다. 제가 읽을 초안이라면 틀린 곳을 찾고 고치는 데 몇 분이 드는지가 궁금합니다. 월요일 아침마다 자동으로 발송될 보고서라면 다섯 번 중 하필 어느 한 번에 지난주 숫자가 들어갔는지가 더 마음에 걸립니다. 같은 모델 카드에서 52%라는 숫자를 먼저 찾아본 이유입니다.
