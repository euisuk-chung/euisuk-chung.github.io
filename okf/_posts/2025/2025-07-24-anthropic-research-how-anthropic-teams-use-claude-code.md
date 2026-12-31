---
type: "Guide"
title: "[Anthropic][Best practices] (25.07.24) Anthropic 팀들은 장애 조사에 Claude Code를 어떻게 쓸까"
description: "처음 보는 서비스의 오류를 맡으면 스택 트레이스가 가리키는 위치부터 낯섭니다."
date: "2025-07-24"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/how-anthropic-teams-use-claude-code"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-04629862061b7f47b444fdb8"
    resource: "https://claude.com/resources/articles/how-anthropic-teams-use-claude-code"
    title: "How Anthropic teams use Claude Code"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-how-anthropic-teams-use-claude-code/cover.jpg"
---

처음 보는 서비스의 오류를 맡으면 스택 트레이스가 가리키는 위치부터 낯섭니다.

![모니터의 빨간 급등 구간을 확대하는 돋보기]({{site.baseurl}}/img/reviews/2025/anthropic-research-how-anthropic-teams-use-claude-code/cover.jpg)

데이터 인프라팀은 대시보드 화면을 바탕으로 조사를 이어가 파드에 할당할 IP 주소가 바닥났음을 확인했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-anthropic-teams-use-claude-code))
{: .caption}

Anthropic의 여러 팀은 Claude Code를 코드 탐색과 장애 조사에 활용합니다. 오류 메시지에서 시작해 호출 경로를 따라가고 관련 파일을 찾는 과정이 대표적입니다. (출처: [Claude 원문](https://claude.com/resources/articles/how-anthropic-teams-use-claude-code))

## 관찰한 사실을 먼저 고정하기

주문 화면이 비었다면 화면을 그리는 함수, 목록을 읽는 함수, 서버가 반환한 값의 순서로 기록합니다. 빈 배열을 받았다는 사실만으로 주문이 삭제됐다고 결론 내릴 수는 없습니다. 다음에 필요한 증거가 응답 로그인지 화면 테스트인지부터 좁힐 수 있습니다.

**이어서 읽기** · [Anthropic CI 온콜에서 Claude Tag가 사람을 깨우는 기준](https://euisuk-chung.github.io/2026/08/18/anthropic-research-ai-ci-cd-on-call/)
