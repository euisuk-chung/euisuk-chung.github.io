---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.10.20) Claude Code는 언제 승인을 요청할까?"
description: "앤트로픽이 내부에서 Claude Code의 승인 요청을 84% 줄인 배경을 살펴보고 샌드박스가 파일 수정과 네트워크 연결, 웹 환경의 Git 푸시를 어떻게 제한하는지 원문 도식으로 따라간다."
date: "2025-10-20"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/claude-code-sandboxing"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T15:49:55+09:00"
sources:
  - id: "article-9e735c0b-2f2b-4b33-8bc9-c95d82e601a8"
    resource: "https://www.anthropic.com/research/claude-code-sandboxing"
    title: "Beyond permission prompts: making Claude Code more secure and autonomous"
    last_modified: "2026-10-18T21:26:55Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-sandbox/cover.jpg"
---

Claude Code에 “README의 설치 예제를 고치고 테스트도 돌려 줘”라고 부탁했다고 하자. 테스트 결과를 프로젝트 안에 저장하는 것까지는 예상했다. 그런데 테스트 도중 처음 보는 서버에 접속해도 되냐는 창이 뜬다면? 앞에서 테스트를 실행해도 된다고 했으니 이 요청도 승인하면 될까?

앤트로픽은 2025년 10월에 공개한 글에서 샌드박스를 적용한 뒤 **내부 사용 환경에서 권한 승인 요청이 84% 줄었다**고 밝혔다. 어떤 요청이 사라졌고 어떤 요청은 여전히 사람에게 돌아오는지 궁금해서 글에 나온 두 그림을 따라가 봤다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/claude-code-sandboxing))

## 84% 줄었다는 건 뭘 센 걸까?

명령을 실행할 때마다 비슷한 창이 뜨면 나중에는 내용을 자세히 읽지 않고 승인하기 쉽다. 앤트로픽은 이 문제를 승인 피로(approval fatigue)라고 부른다. 매번 물어보느라 개발 흐름이 끊기는 데다, 정작 주의해서 봐야 할 요청까지 무심코 넘길 수 있다는 얘기다. (출처: [승인 피로를 설명한 대목](https://www.anthropic.com/research/claude-code-sandboxing#keeping-users-secure-on-claude-code))

![내부 사용 환경의 승인 요청 횟수를 적용 전 100으로 놓으면 적용 후 16이 남는다는 막대그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-sandbox/rate.png)

원문의 감소율을 적용 전 100 기준으로 환산했다. (출처: [샌드박스 적용 후 내부 사용 결과](https://www.anthropic.com/research/claude-code-sandboxing))
{: .caption}

여기서 100과 16은 비율을 쉽게 보려고 잡은 값이다. 원문에는 실제로 몇 번의 요청을 집계했는지, 어떤 작업을 얼마나 오래 관찰했는지 나오지 않는다. 이 수치로 보안 사고가 얼마나 줄었는지, 내 프로젝트에서는 몇 번이나 승인 창을 보게 될지 계산할 수는 없다.

## 테스트를 실행한 뒤에도 확인할 게 남는다

샌드박스는 프로그램이 접근할 수 있는 파일 경로와 접속할 수 있는 서버를 미리 정해 둔 실행 환경이다. 원문에 소개된 Bash 도구는 리눅스의 bubblewrap과 macOS의 Seatbelt 같은 운영체제 기능을 이용한다. Bash 명령이 다른 스크립트를 부르고 그 스크립트가 다시 프로그램을 실행해도 제한이 이어진다. (출처: [샌드박스에서 Bash를 실행하는 방식](https://www.anthropic.com/research/claude-code-sandboxing#sandboxed-bash-tool-safe-bash-execution-without-permission-prompts))

원문의 첫 번째 구조도에서 파이썬 프로그램 하나가 파일을 쓰고 네트워크에 접속한다. 같은 프로그램이 하는 일인데도 결과가 나뉜다. 표는 그 그림에 표시된 설정을 기준으로 정리했다. (출처: [Claude Code Sandboxing 그림](https://www.anthropic.com/research/claude-code-sandboxing#sandboxed-bash-tool-safe-bash-execution-without-permission-prompts))

| 작업 | 그림에 나온 처리 | 판단 기준 |
| --- | --- | --- |
| 현재 작업 폴더의 `README.md` 수정 | 허용 | 쓰기가 허용된 경로다. |
| 작업 폴더 밖의 홈 디렉터리에 파일 쓰기 | 차단 | 허용된 쓰기 범위를 벗어났다. |
| 이미 허용한 서버에 접속 | 허용 | 접속 대상이 허용 목록에 있다. |
| 명시적으로 금지한 서버에 접속 | 차단 | 차단 규칙과 일치한다. |
| 아직 판단하지 않은 서버에 접속 | 사용자에게 확인 | 새 목적지를 허용할지 결정해야 한다. |

![샌드박스 안의 프로그램이 유닉스 도메인 소켓으로 외부 프록시에 연결되고 프록시가 목적지를 확인하는 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-sandbox/network.png)

원문 구조도에서 네트워크 요청이 거치는 경로를 따로 그렸다. (출처: [Bash 도구의 네트워크 격리 구조](https://www.anthropic.com/research/claude-code-sandboxing#sandboxed-bash-tool-safe-bash-execution-without-permission-prompts))
{: .caption}

처음 보는 서버에 접속할지 묻는 창은 여기서 나온다. 프로그램이 샌드박스 밖에 있는 프록시에 연결을 요청하면 프록시가 목적지를 확인한다. 앞에서 테스트 실행을 허용했더라도 이 서버에 접속할지는 따로 결정할 수 있다. 파일 경로와 도메인에 적용할 규칙은 설정에 따라 달라진다. (출처: [프록시와 새 도메인 승인](https://www.anthropic.com/research/claude-code-sandboxing#sandboxed-bash-tool-safe-bash-execution-without-permission-prompts))

그렇다면 둘 중 하나만 제한하면 어떨까? 프로젝트 밖에 파일을 쓰지 못하게 해도 프로젝트 안에서 읽은 내용이 어디로 전송되는지는 알 수 없다. 반대로 외부 연결만 막아 두면 다른 프로젝트의 설정 파일을 잘못 덮어쓰는 문제는 그대로 남는다. 앤트로픽이 파일 시스템과 네트워크를 함께 격리하는 이유다. (출처: [두 제한을 함께 두는 이유](https://www.anthropic.com/research/claude-code-sandboxing#sandboxing-a-safer-and-more-autonomous-approach))

## 웹에서 GitHub로 보낼 때는 누가 확인할까?

원문의 두 번째 그림은 웹에서 실행한 Claude Code가 GitHub로 변경 사항을 보내는 과정이다. 여기서는 서버 이름을 확인하는 것만으로 부족하다. 같은 GitHub에 접속해도 작업용 브랜치에 보내는 것과 기본 브랜치에 바로 보내는 건 다른 요청이기 때문이다. (출처: [Claude Code 웹 환경의 Git 연동](https://www.anthropic.com/research/claude-code-sandboxing#claude-code-on-the-web-running-claude-code-securely-in-the-cloud))

![샌드박스 안의 Git 클라이언트가 요청하면 외부 Git 프록시가 자격 증명과 대상 브랜치, 저장소를 확인한 뒤 GitHub로 전달하는 구조]({{site.baseurl}}/img/reviews/2025/anthropic-research-sandbox/git.png)

원문 그림에서 Git 푸시가 거치는 인증과 대상 검사를 다시 그렸다. (출처: [Claude.com/code 구조도](https://www.anthropic.com/research/claude-code-sandboxing#claude-code-on-the-web-running-claude-code-securely-in-the-cloud))
{: .caption}

샌드박스 안의 Git 클라이언트는 권한 범위가 제한된 자격 증명으로 프록시에 요청한다. 프록시는 이 자격 증명이 유효한지, 대상 브랜치와 저장소가 허용된 곳인지 확인한다. 검사를 통과하면 프록시가 GitHub에 보낼 인증 토큰을 붙인다. 덕분에 작업 환경 안에 GitHub용 토큰이나 서명 키를 직접 둘 필요가 없다. (출처: [Git 프록시의 인증 절차](https://www.anthropic.com/research/claude-code-sandboxing#claude-code-on-the-web-running-claude-code-securely-in-the-cloud))

## 다시 첫 번째 승인 창으로

README 예제만 고치는 테스트라면 나는 일단 새 서버에 왜 접속하려는지부터 확인하겠다. 예제에 쓸 데이터를 내려받는 테스트라면 프로젝트 문서에 적힌 배포처와 요청한 주소가 맞는지 비교해 볼 수 있다. 로컬 파일만 읽어도 끝나는 테스트라면 접속을 보류하고 어느 단계에서 요청이 생겼는지 찾아보겠다.

마지막으로 결과물도 확인해야 한다. 작업 폴더 안의 README를 고쳐도 된다는 규칙은 설치 예제의 내용까지 검증해 주지는 않는다. 승인 창이 한 번도 뜨지 않았더라도 변경 내역을 열어 보고, 수정한 예제가 테스트를 통과했는지 확인할 이유가 여기에 있다.
