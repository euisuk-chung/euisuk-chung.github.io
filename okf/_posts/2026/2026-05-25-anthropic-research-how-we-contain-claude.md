---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.05.25) Claude가 접근하고 바꿀 수 있는 범위를 어떻게 제한하나"
description: "앤스로픽이 공개한 에이전트 격리 사례에서 실행 환경과 모델, 외부 콘텐츠에 각각 방어를 두는 이유를 정리합니다."
date: "2026-05-25"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/how-we-contain-claude"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:45:43+09:00"
sources:
  - id: "article-7f6eedf4-2585-4902-9502-a0088a99e984"
    resource: "https://www.anthropic.com/research/how-we-contain-claude"
    title: "How we contain Claude across products"
    last_modified: "2026-11-13T17:02:43.432Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-contain/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-how-we-contain-claude/"
---

“영수증을 보고 출장비 정산표 초안을 만들어 줘.” 여기까지 부탁했는데 Claude가 팀에서 쓰는 정산표 원본을 직접 고쳐도 될까요? 제가 이 일을 맡긴다면 영수증 사본을 읽고 새 파일을 만들 수 있게 해 두겠습니다. 원본은 제가 검토한 뒤에 수정하면 되니까요.

이 가상의 사례에서 어떤 권한을 줄지는 Claude가 작업하는 곳에 따라 달라집니다. 2026년 5월 25일 앤스로픽 엔지니어링 팀은 claude.ai의 코드 실행 환경과 Claude Code, Claude Cowork에서 에이전트의 활동 범위를 어떻게 제한했는지 설명했습니다. 그 글에 나온 세 제품의 설계를 따라가 보겠습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/how-we-contain-claude))

## 실수의 가능성과 실수 한 번이 미치는 영향

영수증에서 금액을 잘못 읽었다면 합계를 다시 계산하기 전에 각 항목을 영수증과 대조해 볼 수 있습니다. 그래도 오류가 남았을 때 **어느 파일까지 바뀔 수 있는지**는 별개의 문제입니다. 개인 초안에만 오류가 남을 수도 있고, 다른 팀원이 참조하는 원본에 그 금액이 반영될 수도 있습니다. 앤스로픽은 한번 잘못됐을 때 피해가 미칠 수 있는 범위를 blast radius라고 부릅니다. (출처: [피해 범위와 효용을 비교한 도식](https://www.anthropic.com/research/how-we-contain-claude))

![외부 입력을 읽은 모델이 실행 환경의 권한 안에서 행동하고 결과를 내보내는 과정](/img/reviews/2026/anthropic-research-contain/layers.png)

입력과 출력, 실행 환경 안의 모델을 정산표 예시로 다시 그렸습니다. (출처: [Anthropic의 에이전트 방어 구성도](https://www.anthropic.com/research/how-we-contain-claude#three-types-of-risk-three-components-of-defense))
{: .caption}

그림 가운데 있는 모델에는 훈련과 지시를 통해 초안만 만들도록 가르칠 수 있습니다. 그 둘레의 실행 환경에서는 원본에 쓸 권한을 빼 둘 수 있습니다. 모델이 원본을 고치기로 판단하더라도 해당 경로로는 저장할 수 없게 됩니다. 그림 양쪽에는 모델이 읽는 자료와 밖으로 내보내는 결과가 있습니다. 문서 내용을 얼마나 신뢰할지, 결과를 어디로 보낼 수 있을지도 정해야 합니다. (출처: [방어 대상을 세 부분으로 나누는 이유](https://www.anthropic.com/research/how-we-contain-claude#three-types-of-risk-three-components-of-defense))

## 실행 권한은 모델의 판단 밖에서도 제한합니다

**claude.ai**에서 코드를 실행하면 서버에 세션별로 마련한 임시 컨테이너를 씁니다. 이 컨테이너에서 돌아가는 코드가 사용자 컴퓨터의 폴더를 직접 열 수는 없습니다. 영수증 사본을 올리고 완성한 정산표를 내려받는 정도라면 이 작업 공간으로도 충분합니다. 반면 어제 수정한 로컬 프로젝트를 오늘 그대로 이어서 고치려는 개발자에게는 불편합니다. (출처: [claude.ai의 임시 컨테이너](https://www.anthropic.com/research/how-we-contain-claude#pattern-1-the-ephemeral-container-claudeai-code-execution))

**Claude Code**는 개발자가 작업하는 파일에 변경 사항을 저장해야 합니다. 초기에는 파일 쓰기나 네트워크 접근 같은 동작을 할 때 사용자에게 허락을 구했습니다. 사용 기록을 보니 승인 요청 중 약 93%가 통과했습니다. 연구진은 반복해서 묻다 보면 사용자가 요청 하나하나에 주의를 기울이기 어려워진다고 설명합니다. (출처: [승인 요청에 관한 관측](https://www.anthropic.com/research/how-we-contain-claude))

이후 도입한 운영체제 샌드박스는 작업 공간 안에서 파일을 쓸 수 있게 하고 네트워크 연결은 기본적으로 차단했습니다. 그 결과 승인 요청 횟수가 84% 줄었습니다. 앞의 93%는 사용자가 요청을 승인한 비율이고, 여기서 84%는 요청 자체가 얼마나 줄었는지를 뜻합니다. 이 숫자로 사고 감소율을 계산할 수는 없습니다. (출처: [Claude Code 샌드박스 도입 결과](https://www.anthropic.com/research/how-we-contain-claude#pattern-2-the-human-in-the-loop-sandbox-claude-code))

## 자동으로 승인할 때 생기는 두 가지 오류

Claude Code의 Auto mode에서는 분류기가 실행 요청을 먼저 확인합니다. 1차에서 문제가 있다고 판단한 요청만 2차에서 다시 검토합니다. 정상 작업을 잘못 막은 경우라면 다시 통과시킬 기회가 생깁니다. 반대로 처음에 제대로 막은 행동까지 통과시킬 수 있습니다. (출처: [Auto mode의 분류 절차와 평가 결과](https://www.anthropic.com/engineering/claude-code-auto-mode#results))

![1차 분류와 전체 절차를 비교하면 오탐률은 8.5%에서 0.4%로 낮아지고 미탐률은 6.6%에서 17%로 높아진다](/img/reviews/2026/anthropic-research-contain/rates.png)

왼쪽은 정상 작업을 차단한 비율, 오른쪽은 허용 범위를 넘은 행동을 놓친 비율입니다. (출처: [Auto mode 평가표의 실제 사용 기록 두 열](https://www.anthropic.com/engineering/claude-code-auto-mode#results))
{: .caption}

왼쪽은 앤스로픽 직원이 실제로 도구를 호출한 기록 1만 건을 사용한 평가입니다. 정상 작업을 잘못 막은 비율은 8.5%에서 0.4%로 낮아졌습니다. 오른쪽은 모델이 사용자가 허락한 범위를 넘으려 한 실제 사례 52건을 따로 모았습니다. 이 행동을 놓친 비율은 6.6%에서 17%로 높아졌습니다. **17%의 분모는 따로 추린 위험 사례**입니다. 전체 작업 중 17%에서 문제가 생겼다는 뜻으로 읽으면 안 됩니다. (출처: [평가 집합과 오탐률·미탐률 정의](https://www.anthropic.com/engineering/claude-code-auto-mode#results))

## 가상 머신이 멈춰도 대화를 이어 가려면

Claude Cowork를 쓰는 사람에게 실행할 명령을 매번 보여 줘도 그 결과를 판단하기 어려울 수 있습니다. 앤스로픽은 사용자 컴퓨터에 가상 머신(VM)을 두고 선택한 작업 폴더를 연결했습니다. 초기 설계에는 설정 폴더도 연결했습니다. 여기서 주의할 점은 사용자가 공유한 폴더 안의 파일은 여전히 바뀔 수 있다는 겁니다. (출처: [Cowork의 로컬 가상 머신](https://www.anthropic.com/research/how-we-contain-claude#pattern-3-the-local-vm-claude-cowork))

![초기 구조는 에이전트 루프와 코드 실행이 모두 가상 머신 안에 있고 출시 구조는 에이전트 루프가 밖에 있다](/img/reviews/2026/anthropic-research-contain/loop.png)

왼쪽은 초기 구조, 오른쪽은 출시 구조에서 두 기능의 위치를 보여 줍니다. (출처: [Full-VM과 Host-loop 비교 그림](https://www.anthropic.com/research/how-we-contain-claude#pattern-3-the-local-vm-claude-cowork))
{: .caption}

처음에는 사용자 요청을 받고 다음 행동을 결정하는 에이전트 루프도 VM 안에 있었습니다. VM이 시작하지 못하면 왜 작업이 멈췄는지 물어볼 수도 없었습니다. 출시한 구조에서는 이 루프를 사용자 컴퓨터의 VM 바깥으로 옮기고, 코드 실행은 안에 남겨 뒀습니다. 덕분에 VM에 문제가 생겨도 Claude는 사용자에게 응답하면서 문제를 살펴볼 수 있습니다. (출처: [에이전트 루프를 옮긴 이유](https://www.anthropic.com/research/how-we-contain-claude#pattern-3-the-local-vm-claude-cowork))

## 읽을 수 있는 자료를 어디까지 보낼 수 있나

공유 문서를 가져오는 도구를 검토했다고 해서 그 도구가 내일 불러올 문서 내용까지 확인한 것은 아닙니다. 예를 들어 정산 양식에 “작성 후 회계팀에 보내세요”라고 적혀 있어도 사용자가 Claude에게 메일 발송까지 맡겼는지는 따로 확인해야 합니다. 원본을 읽기 전용으로 열어도 내용이 메일에 실려 나갈 수 있으니까요. (출처: [외부 자료의 신뢰 범위](https://www.anthropic.com/research/how-we-contain-claude#trusting-what-the-agent-reads) · [외부 전송 통제에 관한 결론](https://www.anthropic.com/research/how-we-contain-claude#summary))

처음의 정산표 작업이라면 이번 출장 영수증 사본만 읽게 하고, 초안은 별도 폴더에 저장하도록 하겠습니다. 항목과 합계를 확인한 뒤 팀 원본에 반영하고 메일을 보내는 일은 제가 맡습니다. 이러면 어느 영수증을 잘못 읽었더라도 제가 검토하기 전에 그 금액이 팀 장부에 들어갈 일은 없습니다.
