---
type: "Repo Review"
title: "[Repo Review] TimeTravelContainer — 실행 중인 리눅스 환경을 같은 지점에서 나누기"
description: "TimeTravelContainer가 실행 중인 샌드박스를 여러 브랜치로 나누고, 메모리·파일의 쓰기를 분리하며 실행 상태를 보존하는 방식을 코드로 따라갑니다."
date: "2026-12-11"
tags:
  - "Repo Review"
  - "AI Agent"
  - "Linux"
  - "NVIDIA"
resource: "https://github.com/NVlabs/TimeTravelContainer/tree/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5"
generated:
  by: "process:blog-review"
  at: "2026-12-11T06:02:42+09:00"
sources:
  - id: "github:nvlabs/timetravelcontainer"
    resource: "https://github.com/NVlabs/TimeTravelContainer/tree/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5"
    title: "TimeTravelContainer"
status: "stable"
year: "2026"
analyzed_at: "2026-12-11T06:02:42+09:00"
source_id: "nvlabs/timetravelcontainer"
source_revision: "c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5"
source_title: "TimeTravelContainer"
source_type: "repo"
source_url: "https://github.com/NVlabs/TimeTravelContainer/tree/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5"
visual_sources:
  - path: "/img/reviews/2026/timetravelcontainer-review/local-fork.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/boot/sandbox_family.go#L2030-L2089"
    caption: "CLI 요청이 데몬을 거쳐 Sentry에서 실행 중인 원본을 두 자식 브랜치로 분기하는 흐름도"
---

## 초기화를 한 번만 하고 두 가지 수정을 비교한다면

테스트 서버가 기동하고 테스트 데이터까지 메모리에 올라온 시점에서 두 가지 수정안을 비교한다고 생각해 보겠습니다. 새 컨테이너를 두 개 띄우면 각자 파일과 프로세스를 갖지만, 서버가 준비되는 과정도 두 번 거칩니다. TimeTravelContainer(TTC)는 준비가 끝난 샌드박스의 **실행 상태**에서 갈라집니다. 두 자식은 같은 프로세스 상태와 지원되는 자원을 물려받고, 이후 각자의 실행과 쓰기를 이어갑니다. 위 예에서 분기 시점을 테스트 직전으로 잡으면 서버를 다시 띄우는 과정 없이 비교를 시작할 수 있습니다. (출처: [프로젝트 소개](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/README.md#L1-L32) · [분기 후 프로세스와 파일의 상태](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/timetravelcontainer.md#L458-L494))

## TTC가 나누는 것은 무엇인가요?

TTC는 gVisor의 사용자 공간 리눅스 커널을 바탕으로 만든 컨테이너 런타임입니다. 하나의 컨테이너 계열을 *family*라 부르고, 그 안의 실행 환경을 `이름@브랜치`로 가리킵니다. 로컬에서 실행 중인 브랜치들은 같은 Sentry 런타임 프로세스 안에서 브랜치별 게스트 커널을 갖습니다. 프로세스의 가상 PID도 복원되므로 원본과 자식에서 각각 PID 1을 볼 수 있습니다. 이 글은 고정 커밋 `c74cf77c5a31`에서 **같은 노드의 실행 중인 원본을 여러 자식으로 만드는 경로**를 중심으로 봤습니다. (출처: [README](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/README.md#L5-L23) · [브랜치 주소](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/README.md#L102-L109) · [공유 Sentry](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/ttc_limitations.md#L11-L20) · [커널과 가상 PID](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/boot/sandbox_family.go#L2070-L2124))

## CLI 요청에서 새 브랜치 이름까지

| 위치 | 역할 |
| --- | --- |
| `runsc/ttc/main.go`, `runsc/ttc/client/` | `ttc`의 Go 진입점입니다. 명령 인자를 데몬 소켓으로 보내고 출력과 종료 상태를 돌려받습니다. |
| `runsc/ttc/cmd/` | `ttcd` 측에서 대상 브랜치와 요청을 해석합니다. 로컬·원격 경로를 구분하고 로컬 분기 결과를 저장합니다. |
| `runsc/sandbox/`, `runsc/boot/` | 분기 요청을 Sentry의 컨테이너 관리자와 `SandboxFamily`로 전달합니다. 원본의 정지·재개 시점과 자식의 시작을 관리합니다. |
| `pkg/sentry/kernel/`, `pkg/sentry/mm/`, `pkg/ttcvolume/` | 커널 상태를 캡처해 자식에 복원하고, 메모리 매핑과 영속 파일에 각각 쓰기 시 복사 규칙을 적용합니다. |

(출처: [CLI 진입점](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/main.go#L4-L15) · [소켓 요청](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/client/client.go#L894-L929) · [데몬 명령 처리](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/daemon.go#L8547-L8592) · [Sentry RPC](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/sandbox/sandbox.go#L2837-L2855) · [가족 내 분기](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/boot/sandbox_family.go#L2030-L2089) · [메모리](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/mm/lifecycle.go#L76-L90) · [영속 파일](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/ttcvolume/repository.go#L3491-L3530))

![TTC CLI 요청을 데몬이 해석하고 Sentry가 원본의 상태를 캡처해 같은 계열의 두 자식 브랜치를 만드는 흐름]({{ '/img/reviews/2026/timetravelcontainer-review/local-fork.svg' | relative_url }})

로컬 분기에서 원본을 한 번 멈춰 자식들이 이어받을 상태를 확보합니다. 분석 커밋을 바탕으로 그린 흐름도입니다. (출처: [CLI 로컬 분기](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L4934-L4951) · [원본 일시 정지와 재개](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/boot/sandbox_family.go#L2030-L2089) · [형제 브랜치 복원](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/kernel/live_fork.go#L661-L715))
{: .caption}

데몬의 `runFork`는 원본과 목적지를 해석합니다. 로컬 경로의 `forkManyNow`는 분기 가능한 계열인지, 목적지 이름이 중복됐는지, 원본 상태가 분기를 허용하는지 확인합니다. 실행 중이거나 일시 정지된 브랜치는 런타임에 분기를 요청하고, 절전 상태의 브랜치는 별도 저장 이미지 경로로 보냅니다. 런타임의 내부 명령과 데몬에 내장된 호출은 모두 Sentry의 `ForkBranch` 또는 `ForkBranches`에 닿습니다. 런타임의 결과를 받은 로컬 데몬은 논리 부모와 자식 파일시스템 브랜치 등의 정보를 기록하고, CLI는 새 브랜치 주소를 줄마다 출력합니다. (출처: [명령 분기 및 출력](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L4889-L4951) · [원본과 목적지 검사](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L14689-L14753) · [런타임 호출 선택](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L14797-L14819) · [내장 호출](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/runtime_command.go#L368-L382) · [내부 명령](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/cmd/timetravel.go#L267-L285) · [결과 해석과 부모 기록](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L14830-L14854) · [저장](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L14902-L14911))

### 한 번의 분기에서 여러 형제가 같은 시점을 보는 이유

`SandboxFamily.ForkMany`는 원본이 실행 중이었다면 잠깐 멈추고, 원래 일시 정지 상태였다면 그대로 둡니다. 커널 쪽에서 첫 자식을 만든 뒤, 여러 자식이 요청됐다면 멈춰 있는 첫 자식의 재사용 가능한 메타데이터와 메모리 매핑 정보를 기록합니다. 원본 재개는 이 기록이 끝난 다음입니다. 나머지 자식은 재개된 원본의 최신 상태를 다시 읽는 대신 그 기록에서 병렬로 복원됩니다. 다음은 여러 자식이 있는 로컬 경로의 핵심 순서를 옮긴 의사코드입니다. (출처: [원본의 이전 상태와 콜백](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/boot/sandbox_family.go#L2035-L2089) · [첫 자식](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/kernel/live_fork.go#L604-L629) · [기록과 병렬 복원](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/kernel/live_fork.go#L661-L715))

```text
입력: 실행 중인 원본과 자식 브랜치 이름 목록
원본을 잠시 멈춘다
첫 자식을 만들고 나머지 자식용 파일시스템 분기를 준비한다
멈춰 있는 첫 자식에서 재사용할 상태를 기록한다
원본을 재개한다
나머지 자식은 같은 기록에서 병렬로 복원한다
출력: 요청 순서대로 정렬된 자식 브랜치
```

자식은 일시 정지된 상태에서 시작하며, 이미 종료된 실행 세션을 붙이지 않도록 자식의 PID 네임스페이스를 검사합니다. 요청이 자식을 일시 정지 상태로 남기라고 지정하지 않았다면 복원과 등록을 마친 뒤 자식을 재개합니다. 중간 복원 실패의 경우 생성된 자식을 정리하는 경로도 코드에 있습니다. (출처: [자식 커널 시작 및 세션 확인](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/boot/sandbox_family.go#L2098-L2124) · [자식 등록과 재개](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/boot/sandbox_family.go#L2159-L2214) · [커널 묶음 실패 처리](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/kernel/live_fork.go#L628-L646) · [복원 오류 검사](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/kernel/live_fork.go#L707-L715))

### 메모리의 쓰기 시 복사

분기 시 메모리 매니저는 일반적인 전용 메모리 매핑을 쓰기 보호하고 `needCOW`로 표시합니다. 자식은 초기 메모리 범위를 가리키는 메타데이터를 복원하고 자기 참조를 얻습니다. 그 뒤 한 브랜치가 공유 주소에 쓰려고 하면 쓰기 요청을 받은 브랜치만 자기 데이터를 확보합니다. 참조가 하나만 남은 범위를 새 버전으로 그 자리에서 가져갈 수 있는지 먼저 확인하며, 큰 페이지와 DMA에 고정된 영역은 별도 경로를 씁니다. 메모리 복사의 단위를 항상 4 KiB로 보면 이 구현의 큰 페이지 처리를 놓치게 됩니다. (출처: [초기 참조 설명](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/mm/lifecycle.go#L76-L90) · [쓰기 보호와 DMA 분기](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/mm/lifecycle.go#L139-L188) · [큰 페이지와 단독 참조](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/mm/pma.go#L507-L548) · [기본 페이지와 연속 쓰기](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/mm/pma.go#L779-L797))

### 영속 파일의 쓰기 시 복사

관리 저장소는 파일마다 바이트를 복제하며 분기를 시작할 필요가 없습니다. 분기 전에 밀린 메타데이터를 반영하고, 현재 스냅샷을 봉인한 뒤 원본과 자식에 각자의 새 작업 세대를 부여합니다. 새 자식의 파일시스템 루트는 원본과 같은 불변 그래프를 가리킵니다. 원본 포인터를 먼저 기록하는 순서도 중요합니다. 자식 포인터가 먼저 공개되면 원본이 여전히 옛 세대에 쓰면서 자식이 보고 있는 객체를 변경할 수 있기 때문입니다. (출처: [메타데이터 반영과 그래프 루트](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/ttcvolume/repository.go#L2735-L2769) · [봉인, 작업 세대, 포인터 기록 순서](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/ttcvolume/repository.go#L2770-L2818))

이후 쓰기 권한으로 파일을 열 때 객체의 데이터 세대가 현재 브랜치의 작업 세대인지 봅니다. 이미 전용이면 그대로 사용합니다. 세대가 다르면 단독 접근 가능한 객체를 승계할 수 있는지 검사하고, 필요하면 새 객체를 만든 뒤 그 브랜치의 inode를 갱신합니다. 복제가 필요할 때 호스트가 reflink를 지원하면 파일 데이터 블록도 변경 전까지 공유할 수 있고, 그렇지 않으면 첫 쓰기에 파일 전체를 복사할 수 있습니다. 같은 샌드박스라도 작은 메모리 수정과 큰 공유 파일의 첫 수정이 서로 다른 비용을 낳는 이유입니다. (출처: [쓰기 권한으로 파일 열기](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/ttcvolume/repository.go#L3695-L3739) · [전용 세대 선택](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/ttcvolume/repository.go#L3491-L3547) · [reflink 선택](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/ttcvolume/repository.go#L5084-L5107) · [복제 비용 조건](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/ttc_limitations.md#L68-L80))

### 잠깐 멈추기, 실행 상태를 보존하기, 파일로 내보내기

| 작업 | 보존 대상과 차이 |
| --- | --- |
| `pause` / `resume` | 브랜치의 실행만 잠시 멈추고 메모리는 유지합니다. 데몬은 런타임 호출 성공 뒤 기록 상태도 갱신합니다. |
| `dehydrate` / `rehydrate` | 프로세스와 커널 상태를 캡처하고 기존 브랜치 정체성과 계보를 보존합니다. 복구하면 원래의 실행 또는 일시 정지 상태로 돌아옵니다. |
| `checkpoint` / `restore` | 명시적으로 내보낼 수 있는 아카이브를 만들고, 이를 복원하면 별개의 새 계열이 생깁니다. 호환되는 빌드와 기록된 이미지 다이제스트가 필요합니다. |
| `stop` | 브랜치의 파일시스템과 식별자는 남고 실행 중이던 프로세스와 메모리 상태는 버립니다. |

(출처: [pause/resume 상태 갱신](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L15288-L15317) · [절전 캡처 및 기록](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L17534-L17569) · [보존 방식 비교](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/timetravelcontainer.md#L771-L833) · [stop과 복원 조건](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/ttc_limitations.md#L58-L66))

특히 `dehydrate`가 끝났을 때 캡처가 곧바로 디스크에 내구성 있게 기록된다고 가정하면 안 됩니다. 단독 데몬에서 같은 계열의 다른 브랜치가 살아 있으면 캡처를 Sentry 안에 두고 `storage_state`를 `resident`로 남길 수 있습니다. 그 상태에서 런타임을 잃으면 실행 상태도 사라집니다. 코드에서는 이 경우를 영속화 경로와 분리하며, 절전 상태를 원본으로 분기해야 할 때는 저장 이미지를 확보한 뒤 진행합니다. (출처: [resident 판정과 영속화](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L17558-L17610) · [절전 브랜치를 분기하는 경로](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/runsc/ttc/cmd/cmd.go#L14724-L14753) · [내구성 조건](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/timetravelcontainer.md#L789-L809))

## 문서에 나온 로컬 사용 흐름

프로젝트는 같은 릴리스의 `ttc` 클라이언트와 `ttcd` 데몬을 배포합니다. 아래 문서 예시는 데몬이 실행 중이고 `web@main`에 테스트 환경을 이미 준비한 상황입니다. 두 자식을 만든 뒤 `ttc ls --tree`로 계보를 확인할 수 있습니다. (출처: [바이너리 안내](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/README.md#L62-L72) · [형제 분기 예제](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/timetravelcontainer.md#L468-L494) · [트리 조회 예제](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/README.md#L111-L120))

```sh
ttc fork web@main test-a test-b
ttc ls --tree
```

테스트 A에서 설정을 바꾸고 B에서 기준 설정을 유지한다면, 각각의 브랜치 파일에서 결과를 비교하면 됩니다. 외부 서비스까지 같은 시작점으로 맞춰야 하는 비교라면 테스트용 의존 서비스도 분기 경계 안에서 다룰 필요가 있습니다. TTC 문서는 내부 가상 네트워크 연결은 복제할 수 있지만 원본의 외부 연결과 호스트에 공개된 포트는 자식에 상속되지 않는다고 설명합니다. (출처: [동일한 초기 상태](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/timetravelcontainer.md#L480-L494) · [내부·외부 연결의 경계](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/ttc_limitations.md#L49-L57))

## 자원과 격리의 경계

읽기 전용 호스트 마운트는 호스트의 변경을 계속 볼 수 있는 공유 뷰입니다. 테스트의 기준 시점에 파일까지 고정하려면 이 자원을 브랜치 전용 파일과 구별해야 합니다. 실행 중인 같은 계열의 브랜치는 Sentry 프로세스를 공유하므로 런타임 자체가 실패하면 형제에게도 영향이 갈 수 있습니다. 프로젝트가 제시하는 사용 범위는 신뢰할 수 있는 개발·테스트·연구 워크로드이며, 적대적 다중 테넌트의 프로덕션 격리에는 별도의 보안 검증이 필요합니다. 분기 지연도 프로세스 수, 매핑, 커널 자원에 따라 달라집니다. (출처: [공유 런타임과 적용 범위](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/ttc_limitations.md#L11-L20) · [분기 비용과 실패 조건](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/ttc_limitations.md#L30-L39) · [호스트 마운트](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/ttc_limitations.md#L68-L78))

저장소의 기본 라이선스는 Apache 2.0이며, 일부 Go 기원 하위 디렉터리는 별도 BSD 3-Clause 조항을 유지합니다. 이 리뷰는 고정된 코드와 문서를 읽어 로컬 분기와 수명주기를 추적했습니다. GPU의 상태 복제, 원격 노드 간 전송 구현, 플랫폼별 실행 성공과 성능은 검증 범위 밖입니다. (출처: [라이선스와 별도 적용 범위](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/README.md#L216-L228) · [원격 분기 문서](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/timetravelcontainer.md#L537-L547))

## 정리

TTC에서 같은 출발점을 공유하는 두 브랜치는 원본이 멈춘 동안 확보한 프로세스 상태와 초기 데이터에서 시작합니다. 실행이 갈라진 뒤에는 메모리 주소와 영속 파일 객체가 서로 다른 층에서 각자의 쓰기를 처리합니다. 같은 상태에서 다시 시작하는 실험을 설계할 때는 어떤 자원이 캡처에 들어가고 어떤 자원이 바깥에 남는지, 그리고 실행 상태를 잠깐 멈춰 둘지 내구성 있게 보존할지를 먼저 구분해야 합니다. (출처: [형제 복원](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/sentry/kernel/live_fork.go#L661-L715) · [영속 파일의 첫 쓰기](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/pkg/ttcvolume/repository.go#L3491-L3530) · [보존 방식](https://github.com/NVlabs/TimeTravelContainer/blob/c74cf77c5a31e2afd4c8351fe9b72f4e78d4e5d5/g3doc/user_guide/timetravelcontainer.md#L783-L825))
