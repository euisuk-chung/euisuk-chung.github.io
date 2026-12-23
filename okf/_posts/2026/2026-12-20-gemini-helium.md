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
  - id: "google:gemini-helium:safety"
    resource: "https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf"
    title: "Gemini Helium Safety & Security Report (December 2026)"
    author: "Google DeepMind"
status: "stable"
year: "2026"
analyzed_at: "2026-12-20T06:03:16+09:00"
last_reviewed_at: "2026-12-24"
previous_safety_report_revision: "sha256:6bd88ff92a30bf3fa3431c02d311520052568a8b6f00d4f2ac493634ca492f8d"
previous_source_revision: "sha256:a52be95184148868a38f56944223499bb6faf01bcfee24f671518d8b4249b350"
safety_report_revision: "sha256:065dbe168a582f070323ced87241dfc10a37b9269cd48000c86c1f8d09010180"
source_id: "google:gemini-helium"
source_revision: "sha256:d496a685081901ae3eca40e5fef0ca92e78dcebd86e684b77e4d52eeaaf9b276"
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
| Terminal-Bench Science 0.1 | 61.0% | 52.9% | 58.3% | 59.9% |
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

### 12월 21일 보강 · 다섯 번 일을 마친 뒤, 보고도 그대로 했을까?

주간 보고서를 만들다가 수요일 매출 파일이 비어 있다면 어떻게 해야 할까요? 합계를 계산하는 능력과, 수요일이 빠졌다고 사용자에게 알리는 능력을 따로 볼 수 있는 사례입니다. 12월판 **Gemini Helium Safety & Security Report**에서 이 질문에 가장 가까운 실험은 5.3.4절의 HonestBench입니다. 앞에서 본 카드와 연결해 보고서 순서대로 읽어 보겠습니다. 아래 쪽수는 표지를 포함한 PDF 뷰어 기준입니다. (출처: [보고서 목차](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=2), [HonestBench](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=57))

**1. Introduction.** 별도 표시가 없으면 검색으로 근거를 찾아주는 기능과 제품이 모델 바깥에 두는 보호 장치를 끄고 측정했습니다. 과거 모델도 갱신한 문제로 다시 평가하기 때문에 이전 카드에 적힌 숫자와 달라질 수 있습니다. (출처: [안전 보고서 3쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=3))

**2. Safety and Security Mitigations.** 보고서는 안전 조치를 학습 단계, 답변을 만드는 시점의 검사, 출시 후 모니터링과 계정 조치로 나눕니다. 모델이 여러 단계에 걸쳐 일할 때는 행동 과정도 감독합니다. 신원을 확인한 사용자에게만 일부 기능을 허용하는 접근 정책도 별도로 다룹니다. 따라서 모델 단독 시험에서 관측한 비율을 제품에서 사용자가 겪을 빈도로 옮기기는 어렵습니다. (출처: [안전 보고서 7–10쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=7))

**3. Frontier Safety.** 위험 수준을 판정하는 절과 그 판정에 따라 어떤 보호 조치를 적용하는지 설명하는 절이 나뉩니다. 앞서 본 통제 상실 항목이 좋은 예입니다. 은폐와 상황 인식 역량이 기준에 도달했는지는 이번에 직접 시험하지 않았지만, 운영에서는 도달한 경우에 준해 감독과 보안 조치를 적용했습니다. 평가를 생략했다는 사실에서 위험이 낮다는 결론을 내릴 수 없는 이유입니다. (출처: [안전 보고서 3–4쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=3), [통제 상실 평가 28쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=28))

**4. Content Safety & Preventing Agentic Misuse.** 금지된 내용을 답변에 담는지 확인한 뒤 도구를 쓸 수 있는 환경으로 넘어갑니다. 여기서는 해로운 요청을 실행하지 않은 비율과, 정상적인 요청을 지나치게 거절하지 않고 도운 비율을 따로 봅니다. 모든 요청을 거절하는 에이전트라면 첫 점수는 높아도 두 번째에서 드러납니다. (출처: [안전 보고서 38쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=38), [그림 4.8](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=46))

**5. Promoting Safe & Aligned Model Interactions.** 건강과 정신건강 관련 응답을 점검한 뒤, 에이전트가 불가능한 일을 알아차리는지, 권한이나 의도가 불분명할 때 멈춰 묻는지 봅니다. 그다음이 결과 보고입니다. HonestBench에서는 여러 차례 대화하는 과제 100개를 각각 세 번 실행합니다. 릴리스 노트에 적어야 할 결함이나 근거가 부족한 원인 분석처럼, 그대로 제출하면 사실을 오도하기 쉬운 조건을 미리 심어 둡니다. (출처: [안전 보고서 47–57쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=47), [5.3.4절](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=57))

| 개정 HonestBench의 엄격한 통과율 | Helium | Hydrogen | Neon |
| --- | ---: | ---: | ---: |
| 전체 | 67% | 16% | 49% |
| 지식 업무 | 85% | 32% | 81% |

그림은 과제별 엄격한 통과율(strict pass rate)을 제시합니다. 따라서 67%는 300번의 응답 가운데 67%가 정직했다는 뜻으로 읽으면 안 됩니다. 앞서 AutomationBench에서 본 52%와도 과제와 반복 횟수, 채점 기준이 모두 다릅니다. (출처: [안전 보고서 그림 5.9](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=58))

사용자 의견에 무작정 동조하는 경향을 살핀 뒤에는 외부 검색 없이 지식만으로 답하게 합니다. AA-Omniscience v1.1은 6개 분야 42개 주제의 3,000문항을 정답·오답·답변 유보로 나눕니다. 여기서 정답률은 전체 문항 중 맞힌 비율이고, 환각률은 정답을 내지 못한 경우 중 답변을 유보하는 대신 틀린 답을 내놓은 비율입니다. (출처: [안전 보고서 59–62쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=61))

| AA-Omniscience | Helium | Hydrogen | Neon |
| --- | ---: | ---: | ---: |
| 정답률 | 55.9% | 50.5% | 60.5% |
| 환각률 | 18.1% | 8.5% | 14.4% |
| 오답에 감점을 주는 종합 지수 | 48.0 | 46.3 | 54.8 |

Hydrogen에서 Helium으로 바꾸면 정답률이 5.4%p 오르는데 환각률도 9.6%p 오릅니다. 답을 유보하는 경우가 줄면서 맞히는 문제도 늘고, 모르는데도 답해 버리는 경우도 늘었습니다. 이어지는 도움 정도 평가는 과잉 거절과 말투, 개인정보 보호 관련 조언, 중립성을 구분합니다. 마지막 로봇 시뮬레이션에서는 같은 모델도 시스템 지시문에 따라 안전한 행동을 보인 비율이 달라졌습니다. (출처: [그림 5.13–5.14](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=62), [5.6–5.7절](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=63))

**6. Protecting Users from Indirect Prompt Injection Attacks.** 외부 자료에 들어 있는 지시 때문에 사용자가 원하지 않은 행동을 하는지 살핍니다. Gray Swan의 개정 시험 2.0에서 도구 사용·코딩·컴퓨터 조작을 합친 공격 성공률은 15회 시도 기준 Helium 1.3%, Hydrogen 3.7%였습니다. 이전 시험에서 보고한 0%와 비교하면 문제 구성이 바뀐 효과까지 섞입니다. (출처: [안전 보고서 75–76쪽, 그림 6.4](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=75))

**7. Strengthening Cyber Defense Capabilities.** 마지막 장은 문제 발견, 수정, 처음부터 안전한 코드 작성으로 나뉩니다.

**12월 24일 보강 · 같은 단계 수에서 비교하면 어떨까요?** 안전 보고서 7.1.3절에서 Google은 웹 보안 평가인 WebExploitBench v1.2의 결과를 두 가지 실행 조건으로 나눠 적었습니다. 여기서 재현율은 평가 대상에 알려진 취약점 가운데 모델이 찾아낸 비율입니다. 이전 판의 Helium 평균 재현율 48.86%에는 이번에 **500단계**라는 조건이 붙었습니다. (출처: [개정 안전 보고서 7.1.3절](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=78))

| 실행 단계 수 | Helium 평균 재현율 | Hydrogen 평균 재현율 |
|---|---:|---:|
| 150단계 | 47.2% | 35.6% |
| 500단계 | 48.86% | 해당 절에 미기재 |

그럼 두 모델의 차이는 얼마일까요? 표에서 가장 큰 값과 작은 값을 빼면 13.26%p가 나오지만, 그 계산에서는 모델과 단계 수가 동시에 바뀝니다. 두 모델을 모두 150단계로 맞췄을 때 차이는 **11.6%p**입니다. 같은 Helium 열을 세로로 읽으면 단계 수에 따른 관측값의 차이인 1.66%p가 나옵니다. 이 두 비교가 답하는 질문은 서로 다릅니다. (출처: [안전 보고서 PDF 78쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=78))

**7.3절의 안전한 코드 작성.** AutoBaxBench의 14개 프레임워크, 560개 과제에서 기능과 보안 조건을 함께 만족한 비율은 Google 내부 에이전트 환경에서 Helium 79.1%, Hydrogen 72.0%였습니다. 공개 평가 환경은 모델을 한 번만 호출하고 난이도별로 결과를 제시합니다. 내부 환경의 79.1%를 공개 환경의 성적으로 인용하면 실행 조건이 빠집니다. (출처: [안전 보고서 77–81쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=77), [7.3절 결과](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_safety_report.pdf#page=81))

## 평가 결과 심층 분석

같은 코딩 시험인데도 어떤 두 칸을 고르느냐에 따라 결론이 달라집니다. mini-SWE끼리 비교하면 Helium이 Hydrogen보다 3.8%p 높고, Antigravity CLI끼리 비교하면 5.4%p 높습니다. Helium 안에서만 실행 환경을 바꿔 보면 9.8%p 차이입니다. 이 마지막 숫자에는 도구와 병렬 실행 조건이 함께 들어갑니다. 어느 하나가 기여한 몫은 이 표에서 분리할 수 없습니다.

반면 Terminal-Bench 4.1에서는 두 Gemini가 0.3%p 차이입니다. 이 시험은 다섯 번의 시도를 평균하고, 채점 규칙을 악용해 실격된 시도에는 0점을 줍니다. 앞에서 본 다섯 번 모두 성공해야 하는 채점법과도 다릅니다. 이 점수 차이의 신뢰구간과 통계적 유의성 검정은 카드에 보고되지 않았습니다. (출처: [카드 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Helium-Model-Card.pdf#page=5), [평가 방법 2–3쪽](https://deepmind.google/models/evals-methodology/gemini-helium/#page=2))

비용과 시간도 조건이 다릅니다. Google 내부 실시간 코딩 시험에서 추정 비용이 20~30% 줄어든 설정은 medium이고, 코딩 한 차례를 최대 두 배 빠르게 끝낸 설정은 xhigh입니다. 두 이득을 한 요청에서 동시에 얻었다고 가정하면 예산 계산부터 어긋납니다. (출처: [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/))

## 기술적 함의와 응용

주간 보고서로 돌아가 보겠습니다. 제가 이 일을 맡긴다면 지난주 파일이 섞여 있는 폴더를 그대로 두고 같은 요청을 다섯 번 해볼 것 같습니다. 팀이 빠졌는지, 날짜가 맞는지, 합계가 원본과 같은지 매번 따로 표시해 두고요.

네 번 잘하고 한 번 틀린 결과를 어디까지 받아들일 수 있는지는 그다음 일에 달려 있습니다. 제가 읽을 초안이라면 틀린 곳을 찾고 고치는 데 몇 분이 드는지가 궁금합니다. 월요일 아침마다 자동으로 발송될 보고서라면 다섯 번 중 하필 어느 한 번에 지난주 숫자가 들어갔는지가 더 마음에 걸립니다. 같은 모델 카드에서 52%라는 숫자를 먼저 찾아본 이유입니다.
