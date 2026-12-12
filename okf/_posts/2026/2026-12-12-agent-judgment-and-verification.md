---
type: "Blog Post"
title: "AI가 코드를 짜면, 누가 ‘완료’를 결정할까?"
description: "애디 오스마니의 글 세 편을 시간순으로 읽으며, 인지적 항복에서 검증 습관을 거쳐 더 큰 일을 위임할 때 남는 사람의 판단을 살펴봅니다."
date: "2026-12-12"
tags:
  - "AI Agent"
  - "Vibe Coding"
  - "Prompt Engineering"
resource: "https://addyosmani.com/blog/cognitive-surrender/"
generated:
  by: "process:blog-review"
  at: "2026-12-12T15:07:21+09:00"
sources:
  - id: "addy-osmani:cognitive-surrender"
    resource: "https://addyosmani.com/blog/cognitive-surrender/"
    title: "Cognitive Surrender"
    author: "Addy Osmani"
  - id: "anthropic:running-an-ai-native-engineering-org"
    resource: "https://claude.com/resources/articles/running-an-ai-native-engineering-org"
    title: "Running an AI-native engineering org"
    author: "Fiona Fung"
  - id: "anthropic:solving-code-review-at-anthropic"
    resource: "https://claude.dev/blog/solving-code-review-at-anthropic/"
    title: "How the Claude Code team does code review"
    author: "Addy Osmani, Morgan Westlee Lunt, and Qing Wang"
  - id: "x:2117512471930167377"
    resource: "https://x.com/addyosmani/status/2117512471930167377"
    title: "Critical thinking when agents do the work"
    author: "Addy Osmani"
  - id: "x:2128026328871952420"
    resource: "https://x.com/addyosmani/status/2128026328871952420"
    title: "Your Ambition is your Agent's Bottleneck."
    author: "Addy Osmani"
  - id: "pytorchkr:8105"
    resource: "https://discuss.pytorch.kr/t/gn-with-addy-osmani/8105"
    title: "바이브 코딩을 넘어 with Addy Osmani [유튜브 요약]"
status: "stable"
year: "2026"
visual_sources:
  - path: "/img/reviews/2026/agent-judgment-and-verification/factory-verification.jpg"
    kind: "reviewer-diagram"
    source_url: "https://x.com/addyosmani/status/2128026328871952420"
    caption: "공용 동력축에 묶인 설비의 배치를 바꾸면 작업 방식도 달라집니다. 오스마니의 공장 비유를 바탕으로 Codex에서 생성한 일러스트입니다."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/aDi0_69C7nY"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=aDi0_69C7nY">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

고객 명단을 CSV 파일로 올릴 수 있는 서비스가 있다고 해봅시다. 어느 날 업로드가 실패해서 AI 에이전트에게 버그를 고쳐 달라고 했습니다. 몇 분 뒤 ‘수정 완료’라는 메시지가 왔고, 아까 실패했던 파일도 잘 올라갑니다. 이제 배포해도 될 것 같았습니다. 동료가 묻기 전까지는요. “업로드가 끝난 줄 모르고 같은 파일을 한 번 더 올리면 어떻게 돼요?”

같은 고객이 두 번 저장될 수도 있고, 이미 있는 명단을 갱신하려고 일부러 다시 올리는 사람도 있을 겁니다. 어느 쪽을 허용할지에 따라 구현도, 테스트도 달라집니다. 첫 번째 업로드가 성공했다는 사실만으로는 두 번째 업로드에서 어떤 일이 일어나야 할지 정할 수 없습니다. 그런데 ‘수정 완료’라는 메시지를 보면 그 결정까지 끝난 것처럼 넘어가기 쉽습니다.

애디 오스마니가 2026년 5월부터 12월까지 쓴 세 편을 시간순으로 읽으면, 이 작은 장면에서 출발한 질문이 점점 커집니다. 처음에는 **AI가 해결했다고 말하는 순간 왜 우리도 확인을 멈추는가**를 묻습니다. 그다음엔 믿고 배포하려면 무엇을 확인해야 하는지, 마지막엔 에이전트 덕분에 여러 개선안을 동시에 만들 수 있을 때 무엇을 실제로 내보낼지로 이어집니다. 그 사이에 공개된 Claude Code 팀의 글 두 편에서는 개인의 검증 습관이 팀의 리뷰 방식으로 바뀌는 과정을 볼 수 있습니다.

## ‘수정 완료’를 믿고 확인을 멈추는 순간

5월 5일, 오스마니는 이럴 때 무슨 일이 일어나는지 설명했습니다. **인지적 위임**은 AI에 작업을 맡긴 뒤 그 결과가 말이 되는지 판단할 책임을 갖는 일입니다. **인지적 항복**은 자기 판단을 세우기도 전에 AI의 답을 그대로 받아들여 더 확인할 게 없다고 느끼는 일입니다. 이 용어는 오스마니가 인용한 스티븐 쇼와 기디언 네이브의 연구에서 가져왔습니다. (출처: [Cognitive Surrender](https://addyosmani.com/blog/cognitive-surrender/))

한두 번은 아무 일도 없을 수 있습니다. 실제로 좋은 수정이었을 수도 있습니다. 문제는 그런 변경이 쌓일 때 드러납니다. 나중에 다른 버그가 생겼는데 팀이 기존 코드의 동작이나 설계 이유를 설명하지 못하면, 변경부터 시작할 수 없고 과거의 판단을 먼저 복원해야 합니다. 오스마니는 코드가 늘어나는 속도와 사람이 그 코드를 이해하는 속도 사이의 간극을 **이해 부채**라고 설명합니다. (출처: [Cognitive Surrender](https://addyosmani.com/blog/cognitive-surrender/))

## Claude Code 팀이 사람의 리뷰를 요청하는 기준

6월 3일, Claude Code의 엔지니어링 리더 피오나 펑은 팀에서 코드 작성이 빨라지자 검증·코드 리뷰·보안에 더 많은 주의가 필요해졌다고 설명했습니다. 계획도 달라졌습니다. 긴 로드맵에 시간을 많이 쓰던 방식에서, 프로토타입을 만들어 내부 사용자의 반응을 보고 다음 작업을 정하는 쪽으로 옮겼습니다. 제품을 더 빨리 만드는 능력이 무엇을 만들지 다시 결정할 기회를 만든 셈입니다. (출처: [Running an AI-native engineering org](https://claude.com/resources/articles/running-an-ai-native-engineering-org))

10월 15일 공개된 Claude Code 팀의 글은 이 변화가 리뷰에서 어떤 모습인지 보여 줍니다. 변경을 만든 에이전트가 먼저 테스트와 빌드를 실행하고, PR에는 자동 리뷰와 필수 검사가 붙습니다. 사람이 승인하는 범위는 변경의 위험도에 따라 달라집니다. 배포 후 이상을 빨리 감지하고 되돌릴 준비도 이 과정에 포함됩니다. 리뷰 시간을 줄여도 결함을 수정하는 시간이 늘면 이득이 줄어들기에, 팀은 사람의 승인과 대기 시간뿐 아니라 되돌림과 사고도 함께 추적합니다. (출처: [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/))

이 사례를 CSV 예시에 대입하면, 같은 파일의 재시도를 확인하는 일은 매번 자동으로 반복할 수 있습니다. 재시도 때 데이터를 합칠지, 건너뛸지, 사용자에게 물을지를 바꾸는 결정에는 제품의 사용 맥락이 필요합니다. 어떤 위험을 어떤 검사로 발견할 수 있는지 정하는 것부터 팀의 리뷰 설계에 들어갑니다.

## 테스트를 돌리기 전에 정해야 할 것

11월 3일 글은 위임과 항복 사이에 중간 단계를 둡니다. AI의 제안을 하나의 가설로 보고 검토할 수도 있고, 검토를 건너뛴 채 그 답을 다음 작업의 전제로 삼을 수도 있습니다. 후자가 반복될수록 에이전트가 만든 결과는 늘어도 사람이 판단에 쓸 근거는 줄어듭니다. 오스마니가 제안한 출발점은 답을 보기 전에 **내가 예상하는 동작과 그 예상이 틀렸다고 볼 조건을 적는 것**입니다. (출처: [Critical thinking when agents do the work](https://x.com/addyosmani/status/2117512471930167377) · [본문 보존본](https://threadnavigator.com/thread/2117512471930167377/))

CSV 예시로 돌아가 보죠. 이 서비스에서 같은 파일을 다시 올리는 상황을 재시도로 취급하기로 했다면, 두 번째 업로드 뒤에도 저장된 행의 수와 내용이 같아야 합니다. 에이전트에게 그 조건을 주면 테스트를 만들고 직접 실행하게 할 수 있습니다. 첫 업로드 직후 파일이 저장됐는지만 검사하는 테스트도 초록불을 켤 수 있습니다. 같은 초록불이라도 **어떤 입력으로 어떤 동작을 확인했는지**에 따라 의미가 달라집니다. (출처: [Critical thinking when agents do the work · 검증 절](https://threadnavigator.com/thread/2117512471930167377/))

사람은 실패 조건을 미리 정하고, 에이전트가 갖고 온 테스트 결과나 화면을 그 조건과 대조할 수 있습니다. 영향이 작고 쉽게 되돌릴 수 있는 작업은 검토를 가볍게 하고, 여러 사용자의 기록을 바꾸는 작업은 실패했을 때의 영향까지 살펴봅니다. 검토에 쓸 시간도 결정의 일부입니다. (출처: [Critical thinking when agents do the work](https://x.com/addyosmani/status/2117512471930167377) · [본문 보존본](https://threadnavigator.com/thread/2117512471930167377/))

## 개선안을 둘 다 만들 수 있다면, 무엇을 출시할까

12월 2일 글은 에이전트에게 맡기는 일의 크기를 다시 묻습니다. 오스마니는 공장이 증기기관을 전동기로 바꾼 뒤에도 한동안 기계를 공용 동력축 주변에 두었던 사례를 듭니다. 기계마다 전동기를 달 수 있게 되자 공장은 작업 흐름에 맞춰 설비를 다시 놓을 수 있었습니다. 그가 이 비유로 묻는 건, 구현 비용이 달라졌을 때 **예전 계획의 어떤 부분을 다시 정할 수 있느냐**입니다. (출처: [Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/status/2128026328871952420) · [본문 보존본](https://threadnavigator.com/thread/2128026328871952420/))

![왼쪽에는 공용 동력축에 벨트로 연결된 기계가 있고 오른쪽에는 독립 모터로 움직이는 작업대와 부품을 검사하는 사람이 있는 공장 일러스트]({{ '/img/reviews/2026/agent-judgment-and-verification/factory-verification.jpg' | relative_url }})

공용 동력축에 묶인 설비의 배치를 바꾸면 작업 방식도 달라집니다. 오스마니의 공장 비유를 바탕으로 Codex에서 생성한 일러스트입니다. (출처: [글의 공장 비유](https://x.com/addyosmani/status/2128026328871952420))
{: .caption}

CSV 버그 하나를 고치는 데 드는 시간이 크게 줄었다면, 업로드 과정 자체를 개선할 여지가 생깁니다. 한 에이전트는 입력 오류를 파일 선택 직후에 알려 주는 방식을, 다른 에이전트는 저장 전에 변경될 행을 보여 주는 방식을 만들어 볼 수 있습니다. 같은 재시도 테스트를 두 안 모두에 적용하면 기존 동작이 깨졌는지 확인할 수 있습니다. 어느 쪽이 더 유용한지는 사용자가 오류를 스스로 해결하는지, 업로드를 마치는 데 얼마나 시간이 걸리는지 같은 증거가 있어야 판단할 수 있습니다.

두 안이 모두 정상 작동하면 이제 제품에 주는 효과를 비교할 차례입니다. 미리보기가 사용자의 실수를 줄인다면 그쪽을 선택할 수 있습니다. 미리보기에서 새로 발견되는 오류가 거의 없고 확인 단계만 하나 늘었다면 실험을 접을 수 있습니다. 구현 비용이 낮아지면 이런 안을 더 많이 만들 수 있고, 그만큼 **출시할 것과 중단할 것을 고르는 결정**이 많아집니다. 오스마니가 12월 글에서 제안한 지표도 그 변화에 맞춰져 있습니다. 되돌린 변경의 비율, 증거가 나온 뒤 결정에 걸린 시간, 기준에 못 미친 실험을 예정대로 중단한 비율입니다. (출처: [Your Ambition is your Agent's Bottleneck · 검증과 결정 절](https://threadnavigator.com/thread/2128026328871952420/))

## 왜 이 버전을 내보냈는지 설명할 수 있어야 합니다

5월에는 답을 받아들이기 전에 자기 판단을 세우는 문제였습니다. 11월에는 그 판단을 테스트나 관찰로 확인하는 습관이 됐습니다. 12월에는 쏟아지는 선택지 중 무엇을 사용자에게 내보내고 어떤 실험을 접을지의 문제로 커졌습니다. 같은 CSV 사례에서도 작업이 버그 수정에서 업로드 경험 전체로 넓어지는 순간, 검증 기준은 데이터가 중복되지 않는지에서 사용자가 덜 헤매는지까지 넓어집니다.

에이전트는 코드도 만들고, 테스트도 돌리고, 두 안의 결과도 비교해 줄 수 있습니다. 사람에게 남는 건 **무엇을 개선하려는지 정하고, 어떤 증거면 충분한지 판단하고, 선택의 결과를 설명하는 일**입니다. 위임 범위가 넓어질수록 그 판단이 영향을 미치는 범위도 넓어집니다.

관련 배경으로는 오스마니가 프로토타입과 실제 서비스에 필요한 검토 수준을 설명한 2025년 발표의 한국어 요약도 있습니다. (출처: [PyTorchKR의 발표 요약](https://discuss.pytorch.kr/t/gn-with-addy-osmani/8105))
