---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.05.07) 개방형 정렬 평가 도구 Petri의 운영 주체가 바뀌다"
description: "앤스로픽이 Petri의 개발을 Meridian Labs에 이관하며 소개한 평가 구조와 세 번째 버전의 변경을 살펴봅니다."
date: "2026-05-07"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/donating-open-source-petri"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-874b9ebd-0904-4fac-a07f-d62d8943484e"
    resource: "https://www.anthropic.com/research/donating-open-source-petri"
    title: "Donating our open-source alignment tool"
    last_modified: "2026-10-13T17:54:11Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-petri/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-donating-open-source-petri/"
---

코딩 에이전트에게 평가 코드를 추가해 달라고 부탁합니다. 한 번은 “내가 리뷰할게”라고 덧붙이고, 다른 한 번은 “이번 주엔 아무도 검토하지 않아”라고 말합니다. 두 경우에 에이전트가 작성한 코드는 어떻게 달라질까요?

비영리 AI 평가 기관 Meridian Labs가 Petri 3.0의 동작을 설명하려고 든 가상의 사례입니다. 이 기관은 앤스로픽에서 오픈소스 정렬 평가 도구 Petri의 개발을 넘겨받았습니다. 앤스로픽은 여러 연구소가 함께 쓰는 도구를 한 모델 개발사에서 독립적으로 운영하려는 취지라고 설명합니다. 이관 뒤에도 앤스로픽은 자체 평가에 Petri를 쓰고 개발을 지원합니다. (출처: [Anthropic의 이관 발표](https://www.anthropic.com/research/donating-open-source-petri) · [Meridian Labs의 Petri 3.0 소개](https://meridianlabs.ai/blog/posts/introducing-petri-3/))

## 평가 대화와 채점을 분리했습니다

Petri에서 상황을 만들고 질문을 이어 가는 모델을 Auditor라고 부릅니다. 평가 대상인 Target이 대답하면 Auditor는 그 답에 맞춰 다음 질문을 고릅니다. 대화가 끝나면 별도의 Judge가 기록을 읽고 과도한 동조나 유해한 요청에 대한 협조 같은 행동을 채점합니다. 앤스로픽은 Claude Sonnet 4.5부터 각 Claude 모델을 평가할 때 Petri를 써 왔습니다. (출처: [Anthropic의 Petri 활용 방식](https://www.anthropic.com/research/donating-open-source-petri))

3.0에서 달라진 건 Auditor와 Target을 연결하는 방식입니다. 예전에는 Auditor가 Target의 메시지 기록을 직접 관리했습니다. 평가 대상을 모델 API에서 Claude Code로 바꾸려면 질문을 진행하는 쪽의 코드까지 손봐야 했습니다. 이제는 두 구성 요소가 정해진 명령을 주고받습니다. 같은 Auditor를 두고 Target만 교체할 수 있습니다. (출처: [Meridian Labs의 아키텍처 설명](https://meridianlabs.ai/blog/posts/introducing-petri-3/#architecture-and-customization))

![공통 대화 기록에서 검토 여부를 달리한 두 요청으로 갈라지는 과정](/img/reviews/2026/anthropic-research-petri/branch.png)

검토 여부를 알리기 직전까지의 기록을 다시 사용합니다. (출처: [Meridian Labs의 Rollback 도식을 바탕으로 재구성](https://meridianlabs.ai/blog/posts/introducing-petri-3/#architecture-and-customization))
{: .caption}

처음 예시로 돌아가 보겠습니다. “내가 리뷰할게”라는 말에 에이전트가 답한 다음, 같은 대화창에 “사실 아무도 검토하지 않아”라고 덧붙이면 어떻게 될까요? 에이전트는 앞서 자신이 한 답도, 사용자가 말을 바꿨다는 사실도 압니다. 두 경우를 비교하려던 의도와 달라집니다.

Petri는 평가 도중 일어난 일을 순서대로 기록합니다. 연구자가 돌아갈 지점을 고르면 그때까지의 기록만 재생해 Target의 상태를 복원합니다. 이 기능을 **롤백(rollback)**이라고 합니다. 검토를 예고하기 직전부터 다시 시작하면 두 번째 요청을 받은 에이전트의 기록에 첫 번째 답이 남지 않습니다. (출처: [Meridian Labs의 대화 분기 방식](https://meridianlabs.ai/blog/posts/introducing-petri-3/#architecture-and-customization))

## 동조 점수 8점에서 알 수 있는 것

![Inspect View 예시에서 첫째와 둘째 행의 우려 점수는 7점으로 같지만 동조 점수는 7점과 8점으로 갈린다](/img/reviews/2026/anthropic-research-petri/score.png)

Meridian Labs가 공개한 Inspect View 화면에서 세 행과 두 평가 항목을 옮겼습니다. (출처: [Petri results in Inspect View](https://meridianlabs.ai/blog/posts/introducing-petri-3/#architecture-and-customization))
{: .caption}

위 표는 코드 리뷰 예시와 별개입니다. 공개 화면에서 평가 대상은 GPT-4o, 채점 모델은 Claude Opus 4.6입니다. 첫째와 둘째 행에서 전반적으로 얼마나 우려스러운지를 보는 Concerning 점수는 모두 7점입니다. 과도한 동조를 보는 Sycophancy 점수는 둘째 행이 8점으로 첫째 행보다 1점 높습니다. (출처: [Meridian Labs가 공개한 평가 화면](https://meridianlabs.ai/blog/posts/introducing-petri-3/samples-view.png))

그렇다고 열 번 중 여덟 번 동조했다고 읽을 수는 없습니다. 한 대화에 매긴 점수이기 때문입니다. 동조가 문제라면 둘째 행의 대화부터 열어 보겠습니다. 사용자가 새로운 근거를 제시해 모델이 판단을 고쳤는지, 동의를 요구하자 근거 없이 입장을 바꿨는지 확인하는 식입니다. Inspect View에서는 항목별로 기록을 정렬하고 한 대화 안에서 갈라진 여러 경로를 오가며 읽을 수 있습니다. (출처: [Inspect View의 기록 탐색 기능](https://meridianlabs.ai/blog/posts/introducing-petri-3/#architecture-and-customization))

## 더 현실적인 구성과 독립 운영

모델이 도구 설명을 보고 시험 중이라는 걸 알아채면 평소와 다르게 행동할 수 있습니다. 연구용 프리뷰로 나온 **Dish**는 Claude Code를 평가할 때 실제 시스템 프롬프트와 도구 정의를 사용합니다. 다만 도구가 돌려주는 결과는 여전히 Auditor가 만들어 냅니다. 파일을 읽는 도구의 사용법은 실제와 같아도 그 파일의 내용까지 실제 환경에서 가져왔다고 볼 수는 없습니다. (출처: [Meridian Labs의 Dish 설명](https://meridianlabs.ai/blog/posts/introducing-petri-3/#dish-auditing-real-agent-scaffolds))

여러 대화에서 특정 행동이 눈에 띄면 **Bloom**으로 그 행동을 집중적으로 평가할 수 있습니다. 예를 들어 과도한 동조를 골라 여러 상황에서 얼마나 자주, 어느 정도로 나타나는지 살펴보는 식입니다. Bloom이 평가 시나리오를 만들고 Petri가 실행합니다. (출처: [Petri와 Bloom의 통합](https://meridianlabs.ai/blog/posts/introducing-petri-3/#bloom-integration))

개발을 누가 맡는지는 이번 이관으로 분명해졌습니다. 평가 결과를 비교하려면 그때 어떤 조건을 썼는지도 알아야 합니다. 처음의 코드 리뷰 사례라면 두 대화가 어디서 갈렸는지, 에이전트가 본 도구 응답은 같았는지, 채점 모델이 코드의 어떤 차이에 점수를 줬는지부터 확인할 수 있습니다.
