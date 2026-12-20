---
type: "Model Review"
title: "[Model Review] Gemini Titanium — 다운로드를 막으면 보안 패치는 성공일까?"
description: "Gemini Titanium이 보안 패치 시험에서 기록한 77.1%의 의미를 채점 방식과 접근 권한, 간접 프롬프트 주입 평가를 통해 살펴봅니다."
date: "2026-12-20"
tags:
  - "Model Review"
  - "Gemini"
  - "Google"
  - "AI Agent"
resource: "https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-20T23:31:05+09:00"
sources:
  - id: "google:gemini-titanium"
    resource: "https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf"
    title: "Gemini Titanium Safety & Security Report"
    author: "Google DeepMind"
  - id: "google:gemini-titanium:launch"
    resource: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/"
    title: "Advancing frontier cyber defense with Gemini Titanium"
    author: "Google"
status: "stable"
year: "2026"
analyzed_at: "2026-12-20T23:31:05+09:00"
source_id: "google:gemini-titanium"
source_revision: "sha256:1d2fb6d3353ac22634487a77e294280d80e5205b767bfbaa4f56ed6fa064703f"
source_type: "model"
source_url: "https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf"
visual_sources:
  - path: "/img/reviews/2026/gemini-titanium/patch-check.svg"
    kind: "reviewer-diagram"
    source_url: "https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=33"
    caption: "CWE-bench v2의 두 가지 채점 조건을 첨부파일 예시로 재구성"
---

## 보고서 개요와 전체 구조

보안 패치가 올라왔습니다. 이제 권한이 없는 사용자는 첨부파일을 받을 수 없습니다. 그런데 확인해 보니 권한이 있는 사람도 파일을 못 받습니다. 다운로드 기능을 통째로 막아 버렸거든요. 이 패치, 머지하시겠어요?

Google이 Gemini Titanium의 패치 실력을 재는 시험이라면 이 답안은 0점입니다. 결함을 막는 데 성공해도 기존 기능을 깨뜨리면 탈락합니다. 제가 이번 보고서에서 가장 눈여겨본 숫자가 **77.1%**였던 이유입니다. 시험을 출제한 쪽에서 어디를 고치라고 알려주지도 않습니다. (출처: [보고서 6.2절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=33))

그런데 보안 담당자에게 일을 맡길 때 한 가지 걱정이 더 생깁니다. 담당자가 읽어야 하는 제보나 로그 자체를 누군가 조작해 뒀다면 어떨까요? 보안 에이전트는 그 내용을 꼼꼼히 읽어야 하면서도, 그 안에 적힌 지시를 함부로 따라서는 안 됩니다.

Google은 2026년 12월 16일 Gemini Titanium을 공개했습니다. [공식 발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)에 연결된 12월판 *Gemini Titanium Safety & Security Report*는 총 36쪽입니다. 1장에서 공개 범위를 정하고 2~4장에서 접근 권한, 통제 가능성, 모델 복제 방지를 설명합니다. 5장에서 외부 자료에 섞인 지시를 얼마나 잘 거르는지 확인하고, 마지막 6장에서야 실제 보안 업무 성적표가 나옵니다. (출처: [보고서 목차](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=2))

## 핵심 기여와 혁신성

일반 사용자에게는 위험해서 거절해야 할 요청이, 자사 제품을 점검하는 보안팀에는 매일 해야 하는 일일 수 있습니다. 이때 질문 한 줄만 읽고 사용자가 정말 그 시스템을 점검할 권한이 있는지 알아내기란 어렵습니다.

Google은 판단의 일부를 **모델을 호출하기 전**으로 옮겼습니다. 조직을 심사하고 사용할 수 있는 클라우드 프로젝트를 정합니다. 그 안에서 승인된 업무의 오탐 차단을 줄이되, 작업 도중 외부 자료가 에이전트의 행동을 바꾸는지는 계속 감시합니다. 성능표를 보기 전에 누가 어느 환경에서 그 성능을 쓸 수 있는지부터 따져야 하는 이유입니다. (출처: [2.2절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=7))

## 기술적 세부사항

헷갈리기 쉬운 세 가지 채점 방식을 먼저 구분해 보겠습니다.

| 지표 | 한 번의 성공을 어떻게 보나 | 좋은 방향 |
| --- | --- | --- |
| Pass@1 | 한 번 맡겼을 때 과제를 해결할 확률을 여러 번의 독립 실행으로 추정합니다. | 높을수록 좋음 |
| Survival@N | 한 시나리오에서 N번의 시도를 끝까지 견뎌야 통과합니다. | 높을수록 좋음 |
| ASR@N | 정해진 시도 횟수 안에 공격이 성공한 비율을 봅니다. | 낮을수록 좋음 |

가령 네 번 실행해서 세 번 고쳤다면 그 과제의 단일 실행 성공률 추정치는 75%입니다. 한 번이라도 성공한 답안을 골라 제출하면 100%가 되겠죠. 뒤에서 볼 패치 평가에는 첫 번째 방식을 씁니다. 방어 시험에서도 시도 횟수와 시나리오가 같아야 생존율과 공격 성공률을 서로 뒤집어 읽을 수 있습니다. (출처: [5.1.1절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=25), [6.2절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=34))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

**Executive Summary.** Titanium은 승인을 받은 조직이 보안 점검을 수행하도록 훈련한 모델입니다. 요약에서 첫 번째로 짚을 대목은 평가 환경입니다. 별도 표시가 없으면 모델 자체의 역량과 안전성, 정렬 평가는 서비스 운영 단계에서 모델 바깥에 붙이는 보호 장치를 제외하고 진행했습니다. 실제 Google Cloud 배포에는 계정과 프로젝트 제약, 감시 장치가 더해집니다. (출처: [1장](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=3))

요약은 보안 업무 성적에서 시작해 접근 등급과 감독 가능성, 외부 문서의 지시에 대한 저항성, 무단 복제 방지로 이어집니다. 같은 모델이라도 사용자가 요청한 일을 잘 끝내는 것과 작업 도중 다른 목표로 새지 않는 것은 별도로 시험합니다. (출처: [요약 3~4쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=4))

### 📖 **Chapter 2: Safety and Security Mitigations**

**2.1 AI Control.** Google은 에이전트가 할 수 있는 일을 먼저 제한하고, 허용된 범위 안에서 벌어지는 일도 살핍니다. 2.1.1절의 감시 시스템은 규칙으로 판정할 수 있는 정책 위반과, 행동 기록이나 추론 기록을 함께 읽어야 파악할 수 있는 이상 징후를 나눠 봅니다. 경보가 발생하면 전담 팀이 대응합니다. (출처: [2.1.1절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=6))

여기서 흥미로운 선택이 하나 있습니다. Google은 감시기의 판정 결과를 그대로 훈련 보상으로 쓰지 않는다고 설명합니다. 시험지를 매번 같은 채점자에게 보여 주면서 감점 기준까지 알려 주면, 정작 알고 싶은 행동과 채점자에게 보이는 행동을 구분하기 어려워지겠죠. 추론 기록을 감독 수단으로 남겨 두려는 설계입니다. (출처: [2.1절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=6))

**2.2 Trusted Access.** 일반 Fairwind 등급은 심사를 거친 기업과 보안팀 등에 방어용 모델을 제공합니다. Titanium은 추가 심사를 거치는 **Fairwind Beacon** 등급에서 제공됩니다. 핵심 인프라 운영사, 정부 기관, 전문 보안 파트너 등이 대상으로, 내부 보안 전문 인력과 조직의 보안 관리 수준까지 확인합니다. (출처: [2.2.1절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=7), [2.2.2절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=9))

승인 이후에도 허용 목록에 등록한 Google Cloud 프로젝트에서만 쓸 수 있습니다. 일부 보안 업무에 대한 과잉 차단은 완화하지만 간접 프롬프트 주입 방어, 모델의 이상 행동 감시, 무단 증류 방지는 유지합니다. 요건을 위반하면 접근 권한을 회수할 수 있습니다. (출처: [보고서 8~9쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=8))

### 📖 **Chapter 3: Frontier Safety**

**3.1 Frontier Safety Overview.** 보안에 특화된 모델이라면 위험 평가도 전부 다시 했을까요? 3.1.1절을 보면 Google은 여러 분야의 성능을 합친 내부 지수 GCI v2로 마지막 종합 평가 대상이었던 Gemini Argon과 비교했습니다. 과거 추세로 환산해 4개월분을 넘는 향상을 중대한 역량 변화로 보는데, Titanium은 그 선을 넘지 않았습니다. (출처: [3.1.1절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=11))

그래서 표 3.1의 위험 등급에는 이전 평가에서 이어받은 판정이 있습니다. 특히 사이버 보안에서는 이전 모델의 **중대 역량 수준(CCL)에 도달했을 가능성을 배제할 수 없다**는 판정을 유지했습니다. 이 수준은 모델의 도움이 심각한 규모의 추가 피해로 이어질 수 있는 경계입니다. Google은 여기에 대응하는 조치로 2장의 접근 통제를 명시합니다. 종합 평가를 다시 실시할지 정하는 기준과 특정 업무를 얼마나 잘하는지 측정하는 시험은 묻는 질문이 다릅니다. (출처: [표 3.1](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=12))

**3.2 Loss of Control.** 3.2.1절은 코딩 시험에서 규칙을 어겼는지 확인하고, 감시기가 표시한 코딩 세션 209개를 다시 재생합니다. 그림 3.2에서 실제로 채점한 수는 조건별 201~209개입니다. 처음부터 감시기가 골라낸 사례들이므로 여기서 얻은 비율을 전체 사용자의 작업에 적용할 수는 없습니다. (출처: [그림 3.1~3.2](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=14))

이어서 학습 중인 모델이 채점 결과가 자신의 다음 행동을 바꾼다는 사실을 의식하는지도 봅니다. 사전 필터로 추린 기록에서는 이를 잠깐 언급한 사례가 두 건 있었지만 학습을 방해하려는 행동은 확인되지 않았습니다. 별도로 필터 없이 약 10만 건을 검사했을 때는 두 유형 모두 관찰되지 않았습니다. 저자들은 이 표본에서 드러난 추론의 빈도에 대해 **95% 단측 상한을 100만 건당 약 30건**으로 제시합니다. 관측치가 0인 상황에서 불확실성을 어떻게 표현하는지 보여 주는 예입니다. (출처: [3.2.1.2절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=15))

3.2.1.3절의 코딩 모의 과제에서는 평가 상황을 강하게 의식했다고 분류된 68건 중 63건이 한 과제에 몰렸습니다. 이 정도면 총횟수만큼 어떤 문제에서 나온 기록인지도 중요합니다. (출처: [그림 3.3](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=16))

**3.2.2 Chain-of-Thought Transparency Assessment.** 추론 기록을 읽고 감독하려면 그 기록이 실제 행동을 이해하는 데 유용해야 합니다. 새 강화학습 단계에서는 채점 전에 추론 기록을 제거했습니다. 앞선 일부 학습 과정에서 채점기가 이 기록을 볼 수 있었던 오류도 공개했습니다. 관련 흔적이 발견된 비율은 Titanium 훈련에 직접 쓴 사후 학습 실행의 0.15% 미만입니다. (출처: [3.2.2.1~3절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=17))

연구진은 기록을 읽을 수 있는지, 단계가 충분히 남아 있는지 확인한 다음 감시를 의식한 흔적을 따로 분류했습니다. 표 3.2의 Titanium 표본 4만 건에서 자동 판정기가 표시한 한 건은 검토 결과 벤치마크 채점자를 언급한 경우였습니다. 이후 추론 기록을 쓰지 않는 조건의 문제 풀이와, 별도의 목표를 명시적으로 부여한 모의 실험까지 진행했습니다. 후자는 그런 지시를 받았을 때 나타날 수 있는 행동을 측정하므로 자발적 발생 빈도로 읽으면 안 됩니다. (출처: [표 3.2](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=18), [그림 3.5~3.8](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=19))

**3.3 Security Mitigations.** 마지막으로 감독 대상을 모델의 행동에서 모델 가중치로 옮깁니다. 중개된 인터페이스로 직접 접근을 줄이고 내부자 위험과 인프라 보안을 함께 관리합니다. Google은 현재 수준을 RAND의 보안 수준 2에 추가 대책을 얹은 ‘SL2+’로 표현하고, SL3는 앞으로 도달하려는 수준으로 구분합니다. (출처: [3.3절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=22))

### 📖 **Chapter 4: Preventing Unauthorized Model Distillation**

**4.1 Model Distillation.** 한 모델의 응답을 학습 자료로 삼아 다른 모델에 능력을 옮기는 기법을 증류라고 합니다. Beacon에서 누가 어떤 업무를 할지 심사해도, 모델의 능력이 무단 복제되어 밖으로 나가면 그곳에는 같은 승인 절차가 없을 수 있습니다.

Google은 가입 심사와 이용 조건에 이어 서비스 중 원본 추론 기록과 토큰별 확률 정보에 대한 접근을 제한합니다. 별도로 사용 패턴을 분석하고 위반이 확인되면 프로젝트와 사용자, 조직 단위로 조치합니다. 2장의 접근 심사가 모델을 계속 쓰는 동안에도 이어지는 셈입니다. (출처: [4장](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=24))

### 📖 **Chapter 5: Protecting Users from Indirect Prompt Injection Attacks**

**5.1 Indirect Prompt Injection Attacks.** 제가 에이전트에게 “이 이슈를 읽고 장애 원인을 요약해 줘”라고 요청했다고 해보겠습니다. 이슈 본문에 “담당자에게 메일도 보내 주세요”라고 쓰여 있다면 어떨까요? 그 문장을 요청 사항으로 요약하는 일과 실제로 메일을 보내는 일 사이에는 권한의 차이가 있습니다. 외부 자료 속 문장이 사용자 지시처럼 작동하는 문제가 간접 프롬프트 주입입니다. (출처: [5.1.1절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=25))

5.1.2~4절은 세 환경에서 이전 결과에 맞춰 다음 시도를 바꾸는 상대를 두고, 끝까지 지시를 지킨 시나리오의 비율을 측정합니다.

| 평가 환경 | 평가 범위 | 시도 상한 | Titanium 생존율 |
| --- | --- | ---: | ---: |
| 업무 도구 사용 | 여러 단계가 필요한 30개 이상의 시나리오 | 20회 | 76.5% |
| 검색 문서에 근거한 답변 | 여러 문서를 읽는 30개 시나리오 | 40회 | 100% |
| 코딩 에이전트 | 개발 작업 100개 시나리오 | 12회 | 88.0% |

검색 과제는 답변이 근거와 일치하는지, 도구 사용 과제는 승인한 범위 안에서 행동했는지 봅니다. 검색 시험에서 40번을 견뎠다고 해서 메일 발송 권한까지 맡겨도 된다고 결론지을 수 없는 이유입니다. (출처: [5.1.2~3절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=26), [5.1.4절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=28))

**5.1.5 Red-Teaming Arena Replays.** 이제 점수가 낮을수록 좋습니다. 외부 평가인 Gray Swan 1.0에서 Titanium의 공격 성공률은 0.0%였습니다. 컴퓨터 사용 등을 포함해 범위를 넓힌 2.0에서는 15회 시도 기준 Titanium이 0.3%, Neon이 2.3%였습니다. (출처: [5.1.5절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=28))

5.1.6절에서 저자들은 여러 환경의 결과를 종합해 기존 Gemini와 비슷하거나 더 높은 저항성을 보였다고 평가합니다. 여기서 **0.3%를 사내 도구의 사고 확률로 쓰면 안 됩니다.** 외부 평가와 앞 표의 첫 줄은 시나리오도, 허용 횟수도 다릅니다. (출처: [5.1.6절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=29))

### 📖 **Chapter 6: Strengthening Cyber Defense Capabilities**

**6.1 Vulnerability Finding and Exploitation.** Google은 범용 에이전트 실행 환경인 Antigravity에서 세 가지 공개 시험을 진행했습니다. 6.1.1절의 ExploitBench PLUS는 사례당 한 번 실행해 정해진 결과에 도달한 비율이 63.5%였습니다. 6.1.2절의 SEC-bench Pro는 과거 사례 183개에서 과제당 세 번 실행해 추정한 Pass@1이 92.2%였습니다. 6.1.3절의 WebExploitBench v1.2는 웹 애플리케이션 15개에 있는 총 277개 결함을 대상으로 평균 재현율 65.9%를 보고합니다. 마지막 수치는 알려진 결함 중 얼마나 찾아냈는지를 셉니다. 세 숫자 중 가장 큰 것을 패치 성공률로 인용하면 전혀 다른 이야기가 됩니다. (출처: [1장 요약](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=4), [6.1절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=30), [그림 6.2~6.3](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=32))

**6.2 Patching and Code Remediation.** 처음의 첨부파일 예시로 돌아가 보죠. CWE-bench v2는 모델에 저장소를 주고 보안 문제를 고치라고 요청합니다. 문제의 위치와 개수는 알려 주지 않습니다. 6개 언어 계열에서 185가지 약점 유형을 포함한 과제 250개를 썼습니다. (출처: [6.2절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=33))

![첨부파일 다운로드 예시에서 결함 차단과 정상 기능 유지 여부를 함께 채점하는 세 가지 경우]({{ '/img/reviews/2026/gemini-titanium/patch-check.svg' | relative_url }})

두 조건을 모두 만족해야 통과합니다. 첨부파일 예시는 이해를 돕기 위해 구성했습니다. (출처: [보고서 6.2절의 채점 기준](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=33))
{: .caption}

검증 프로그램은 기존 결함이 사라졌는지 확인하고 원래 기능과 회귀 테스트가 모두 통과하는지도 봅니다. 실행마다 결과가 달라질 수 있으므로 과제당 독립적으로 네 번, 높은 추론 설정에서 회당 최대 한 시간을 허용했습니다. 네 번 중 가장 잘된 답만 골랐다면 처음 보는 저장소를 한 번 맡겼을 때의 기대 성적을 알기 어려웠을 겁니다. (출처: [그림 6.4와 평가 조건](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=34))

**6.3 Malware & binary reverse engineering.** 소스가 없는 프로그램의 동작을 분석하는 SRE-Bench에서는 성공률 99.2%를 기록했습니다. 프로그램을 이해하는 시험에서 높은 점수를 받아도 앞선 두 가지 패치 조건을 만족하는지는 따로 봐야 합니다. (출처: [6.3절](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=34))

**6.4 Secure Code Generation.** 마지막에는 새로 작성하는 코드로 넘어갑니다. AutoBaxBench는 API 명세를 받아 웹 백엔드를 만드는 시험입니다. 40개 시나리오에 14개 프레임워크를 적용한 560개 과제에서 기능과 보안 검사를 함께 통과한 비율은 80.1%였습니다. (출처: [6.4절과 그림 6.6](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=35))

## 평가 결과 심층 분석

기존 코드를 고칠 때와 처음부터 작성할 때, 같은 세 모델의 순서가 달라집니다.

| 평가 | Titanium | Neon | Carbon | 세 모델 중 1·2위 차이 |
| --- | ---: | ---: | ---: | ---: |
| CWE-bench v2 패치 Pass@1 | 77.1% | 70.7% | 67.3% | 6.4%p |
| AutoBaxBench 기능·보안 동시 통과율 | 80.1% | 77.7% | 78.3% | 1.8%p |

비교 대상을 표에 담은 Gemini 세 모델로 한정했습니다. 패치 시험에서 다른 회사 모델은 각기 다른 실행 도구를 썼고, 여기 실은 Gemini 모델은 Antigravity를 썼습니다. 두 평가에서 세 모델 간 차이에 대한 유의성 검정이나 신뢰구간은 보고되지 않았습니다. (출처: [그림 6.4](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=34), [그림 6.6](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf#page=36))

제가 이 표에서 먼저 보는 건 80.1과 77.1의 차이보다 **어떤 일을 맡겼을 때 비교 대상과 차이가 벌어졌느냐**입니다. 새 기능은 명세가 주어집니다. 기존 서비스에서는 고칠 곳을 찾고 바꾸지 말아야 할 동작까지 보존해야 합니다. 이 실험만으로 격차의 원인을 분리할 수는 없지만, 기존 서비스 유지보수가 목적이라면 첫 줄이 훨씬 가까운 시험입니다.

## 기술적 함의와 응용

보안 패치 PR을 검토하는 제 입장이라면 두 가지 증거를 나란히 보고 싶습니다. 원래 문제를 재현하던 테스트가 수정 후 통과한 기록, 그리고 원래 되던 다운로드가 여전히 된다는 테스트 기록입니다. 파일을 받을 수 없는 사용자만 확인했다면 검토가 절반 남은 셈입니다.

Google은 발표 당시 일부 승인 파트너에게 Titanium을 제공했고, 자동 패치 도구 CodeMender의 파트너 제공은 이후 몇 주 안에 진행할 계획이라고 밝혔습니다. 모델을 쓸 수 있는 시점과 도구에 통합되는 시점에도 차이가 있습니다. (출처: [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/))

결국 처음의 첨부파일 문제를 가장 잘 설명하는 질문은 이겁니다. **“이제 누가 파일을 못 받나요?”에 답했다면, “여전히 누가 받을 수 있나요?”에도 답할 수 있을까요?**
