---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.10.13) 하루 3만 건의 변경을 처리한 소스 관리 설계"
description: "앤스로픽이 대규모 모노레포에서 Scion을 만든 이유와 필요한 객체만 가져오는 방식의 효과를 살펴봅니다."
date: "2026-10-13"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/redesigning-source-control"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:29:49+09:00"
sources:
  - id: "article-668809e8-22cc-422e-b29a-e02790f7e697"
    resource: "https://www.anthropic.com/research/redesigning-source-control"
    title: " Redesigning source control at Anthropic"
    last_modified: "2026-10-20T03:28:40Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-srcctrl/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-redesigning-source-control/"
---

코드 한 줄을 수정하고 테스트 결과를 기다리는 중입니다. 30초가 지나도 테스트가 시작되지 않아 로그를 열어 봤더니 아직 소스 코드를 준비하고 있습니다. 이렇게 코드를 준비하는 작업이 하루에 수천만 번씩 반복된다면 어디부터 손을 봐야 할까요?

앤스로픽이 공개한 모노레포 성능 차트에서 가장 먼저 눈에 들어온 건 맨 아래 두 막대였습니다. CI 작업이 테스트할 버전의 파일을 준비하는 시간, 즉 **체크아웃 시간의 중앙값이 Git에서 31초, 사내 버전 관리 시스템인 Scion에서 3.5초**였습니다. 한 줄 수정은 상황을 설명하기 위한 예시입니다. 원문은 변경한 줄 수에 따라 시간을 구분하지 않았습니다. (출처: [모노레포 작업별 성능 차트](https://www.anthropic.com/research/redesigning-source-control#what-we-learned-building-scion))

![앤스로픽 CI 작업의 체크아웃 시간 중앙값을 Git 31초와 Scion 3.5초로 비교한 막대그래프](/img/reviews/2026/anthropic-research-srcctrl/open.png)

원문 성능 차트의 CI 체크아웃 항목입니다. 테스트를 실행한 시간은 포함하지 않습니다. (출처: [CI와 연산 작업의 체크아웃 시간](https://www.anthropic.com/research/redesigning-source-control#what-we-learned-building-scion))
{: .caption}

## 코드 작성보다 저장소 접근이 느려질 때

앤스로픽이 2026년 5월에 모노레포에 병합한 변경은 하루 평균 약 2,500건이었습니다. 같은 해 9월 9일에는 하루에 30,401건이 들어왔습니다. 9월 수치는 그래프에 따로 표시해 둔 하루의 기록입니다. 9월의 하루 평균이 5월보다 몇 배 늘었는지 계산하려면 9월 전체의 기록이 필요합니다. (출처: [일별 변경 건수와 7일 이동평균](https://www.anthropic.com/research/redesigning-source-control))

병합한 변경 수보다 체크아웃 횟수가 훨씬 많습니다. 예를 들어 변경 하나에 대해 빌드와 테스트를 서로 다른 머신에서 진행하면 두 곳 모두 코드가 필요합니다. 앤스로픽은 개발자 환경이나 에이전트, 연구 작업을 빼고 CI에서만 하루 약 2,500만 번 체크아웃한다고 합니다. (출처: [모노레포의 규모와 CI 부하](https://www.anthropic.com/research/redesigning-source-control#growing-our-monorepo))

![압축해도 25기가바이트가 넘는 작업 사본을 하루 약 2,500만 번 모두 받으면 전송량은 600페타바이트 초과](/img/reviews/2026/anthropic-research-srcctrl/load.png)

매번 전체 사본을 전송한다고 가정한 계산입니다. 실제 트래픽을 측정한 수치와 구분해야 합니다. (출처: [작업 사본의 크기와 예상 전송량](https://www.anthropic.com/research/redesigning-source-control#growing-our-monorepo))
{: .caption}

팀은 저장소를 여러 서버에 복제해 요청을 분산하고, 작업을 시작할 때 쓸 스냅샷도 미리 만들어 뒀습니다. 한때 사내 Git 미러를 수백 대까지 운영했습니다. 그런데 병합이 잦아지면서 같은 간격으로 스냅샷을 갱신해도 다음 갱신 때까지 따라잡아야 하는 변경이 점점 많아졌습니다. 이력 일부만 받은 환경에서 특정 줄을 누가 마지막으로 고쳤는지 알아내는 일도 까다로워졌습니다. (출처: [기존 Git 구성도와 운영상의 제약](https://www.anthropic.com/research/redesigning-source-control#growing-our-monorepo))

Git에서 저장소 전체를 복제해 두면 네트워크가 끊겨도 변경 이력을 읽고 두 커밋의 차이를 구할 수 있습니다. 앤스로픽에서는 저장소에 접근하는 주체 대부분이 이미 온라인에서 일하는 에이전트나 자동화 작업이었습니다. 팀은 이들이 항상 서버에 연결할 수 있다고 가정하고, 서버와 클라이언트가 할 일을 다시 나눴습니다. (출처: [Scion 설계의 전제](https://www.anthropic.com/research/redesigning-source-control#principles-for-agent-scale-source-control))

가령 CI가 두 버전에서 달라진 파일만 알아내 테스트 대상을 고른다면 서버 API로 차이를 조회하면 됩니다. 파일을 열어 보지도 않을 작업을 위해 로컬 저장소를 만들 필요가 사라집니다. Scion은 이력 조회뿐 아니라 커밋 생성, 병합, 리베이스도 서버에서 처리합니다. (출처: [서버 API와 작업 사본의 역할](https://www.anthropic.com/research/redesigning-source-control#principles-for-agent-scale-source-control))

## 필요한 객체를 가리키면 캐시가 답합니다

그럼 서버는 어떤 정보를 갖고 있을까요? Git 커밋은 해당 시점의 파일 구성을 나타내는 루트 트리를 가리킵니다. Scion의 변경 기록 단위인 changeset에는 첫 번째 부모와 비교해 달라진 파일 목록이 들어갑니다. 실제 파일 내용은 별도 저장소에 두고, 그 내용을 식별하는 값으로 참조합니다. (출처: [changeset의 구성](https://www.anthropic.com/research/redesigning-source-control#data-structures))

![첫 번째 부모를 기준으로 문서 파일과 실행 파일은 내용을 가리키고 삭제된 소스 파일은 삭제로 기록한 예시](/img/reviews/2026/anthropic-research-srcctrl/change.png)

원문 예시에서 변경된 경로 세 개를 뽑았습니다. 삭제한 파일에는 새 내용이 없습니다. (출처: [Scion changeset 구조도](https://www.anthropic.com/research/redesigning-source-control#data-structures))
{: .caption}

이 목록만으로는 문서의 특정 줄을 누가 마지막으로 수정했는지 바로 알기 어렵습니다. 서버는 경로별 변경 이력과 줄 단위 이력 조회에 쓰는 자료를 따로 만듭니다. 이때 부모 changeset에서 계산해 둔 결과를 재사용합니다. 자주 쓰는 자료는 미리 계산하고 다른 자료는 요청이 들어올 때까지 계산을 미룰 수도 있습니다. (출처: [파생 데이터를 계산하는 방식](https://www.anthropic.com/research/redesigning-source-control#data-structures))

이제 테스트를 실제로 실행할 차례입니다. 예를 들어 이번 테스트에 `src/`만 필요하다면 클라이언트는 최상위 디렉터리에서 출발해 필요한 경로의 트리만 따라갑니다. 트리는 폴더 안에 무엇이 있는지를, 블롭(blob)은 파일 내용을 나타냅니다. 클라이언트는 먼저 필요한 트리 중 로컬에 없는 것만 요청합니다. 파일 목록이 정해지면 블롭도 같은 방식으로 가져옵니다. (출처: [scn 클라이언트의 객체 요청 순서](https://www.anthropic.com/research/redesigning-source-control#scaling-scion))

![CI 작업이 노드의 scion-daemon에서 시작해 캐시에 없는 객체만 같은 리전의 scion-cache와 scion-server에 요청하는 순서](/img/reviews/2026/anthropic-research-srcctrl/cache.png)

원문 구성도에서 CI 작업이 트리와 블롭을 받는 경로만 따라갔습니다. (출처: [Scion 체크아웃 구성도](https://www.anthropic.com/research/redesigning-source-control#scaling-scion))
{: .caption}

같은 노드에서 다른 작업이 방금 그 파일을 받았다면 어떻게 될까요? 파일 내용이 같으면 같은 식별자로 찾을 수 있으니 노드의 데몬이 보관한 사본을 그대로 돌려주면 됩니다. 거기에도 없는 객체만 같은 리전의 캐시로 요청합니다. 리전 캐시에도 없을 때 원본 서버까지 갑니다. 앤스로픽은 이 구성에서 각 계층의 캐시 적중률이 99%를 넘었다고 설명합니다. 각 비율의 분모는 해당 계층까지 도달한 요청입니다. (출처: [캐시 계층별 역할과 적중률](https://www.anthropic.com/research/redesigning-source-control#scaling-scion))

## 체크아웃이 빨라지면 전체 작업은 얼마나 빨라질까

![연산 작업 시작 시 체크아웃은 175초에서 22초로, CI 작업 체크아웃은 31초에서 3.5초로 단축된 중앙값 비교](/img/reviews/2026/anthropic-research-srcctrl/times.png)

위는 연산 작업을 시작할 때, 아래는 CI 작업 중 코드를 준비할 때 걸린 시간의 중앙값입니다. (출처: [작업별 성능 차트의 마지막 두 항목](https://www.anthropic.com/research/redesigning-source-control#what-we-learned-building-scion))
{: .caption}

에이전트 환경에서는 변경 요청 한 건을 처리하면서 소스 관리에 쓴 시간의 중앙값이 34분에서 3.7분으로 줄었습니다. 이 수치로 코드 작성부터 배포까지 얼마나 빨라졌는지는 알 수 없습니다. 인프라 쪽에서는 기존 Git 미러 대비 Scion에 필요한 CPU와 메모리 규모가 약 200분의 1로 줄었고, CI에서 확보한 CPU 여력은 25%라고 보고했습니다. 두 수치도 비교 대상이 다릅니다. (출처: [에이전트 환경에서 측정한 시간](https://www.anthropic.com/research/redesigning-source-control#what-we-learned-building-scion) · [인프라 규모와 CI 용량](https://www.anthropic.com/research/redesigning-source-control#scaling-scion))

앤스로픽은 엔지니어 7명이 5개월에 걸쳐 Scion과 코드 리뷰 도구 Antique 등을 만들고 이전까지 마쳤습니다. 코드 검색과 CI까지 사내 환경에 맞춰 바꿨고, 대부분의 조직과는 에이전트 사용 규모도 달랐습니다. (출처: [개발과 이전 과정](https://www.anthropic.com/research/redesigning-source-control#what-we-learned-building-scion) · [다른 조직에 적용할 때의 제약](https://www.anthropic.com/research/redesigning-source-control#contributing-to-the-wider-ecosystem))

처음의 테스트가 오래 걸린다면 우선 로그에서 파일을 준비하는 시간과 테스트가 돌아가는 시간을 따로 재 보겠습니다. 변경 목록만 있으면 끝나는 작업도 매번 전체 코드를 받는지, 바로 앞 작업에서 받은 파일을 다음 작업이 또 내려받는지 보면 어느 쪽부터 줄여야 할지 감이 옵니다.
