---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.06.26) MCP 서버 설치, 파일 하나에 뭘 담았을까?"
description: "Claude Desktop의 MCP 번들에 담긴 서버 코드와 매니페스트를 살펴보고, 사용자가 고른 폴더 경로가 로컬 서버까지 전달되는 과정을 따라간다."
date: "2025-06-26"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "MCP"
resource: "https://www.anthropic.com/research/desktop-extensions"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T22:05:51+09:00"
sources:
  - id: "article-32c21a59-04ca-4a61-9c5c-ca173efef86b"
    resource: "https://www.anthropic.com/research/desktop-extensions"
    title: "Desktop Extensions: One-click MCP server installation for Claude Desktop"
    last_modified: "2026-10-13T18:13:32Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-desktop/cover.jpg"
---

팀 회의록을 찾아주는 도구를 만들어 동료에게 건넨다고 해 보자. 내 컴퓨터에선 잘 돌아가는데 동료가 설치하려니 물어볼 게 많다. Node.js도 설치해야 하나? 설정 파일에 적힌 내 이름은 자기 이름으로 바꾸면 되나? 회의록은 다른 폴더에 두고 있는데 어느 줄을 고쳐야 할까?

여기엔 경로가 두 개 등장한다. 하나는 **프로그램이 설치된 폴더**고, 다른 하나는 **회의록을 모아 둔 폴더**다. 앞의 경로는 앱이 이미 안다. 뒤의 경로는 동료가 제일 잘 안다. 설치할 때 이 둘을 각자 아는 쪽에 맡기면 어떨까?

Anthropic이 2025년 6월 26일 소개한 Desktop Extensions가 이 문제를 어떻게 풀었는지 원문의 파일 검색 서버 예시로 살펴보자. 회의록과 폴더 이름은 설명을 위해 가정했다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/desktop-extensions))

## MCP로 연결하는데 왜 설치 파일이 필요할까?

MCP(Model Context Protocol)는 앱과 외부 도구가 요청과 결과를 주고받는 방식을 정한다. 예를 들어 Claude Desktop에서 파일 검색 도구를 호출하면 내 컴퓨터에서 실행 중인 MCP 서버가 파일을 찾는다. 그러려면 그 서버를 먼저 실행할 수 있어야 한다. 원문이 소개한 수동 설치 방식에서는 사용자가 런타임과 패키지를 설치하고 앱의 JSON 설정 파일에 서버를 실행할 명령과 경로를 적었다. (출처: [로컬 MCP 서버 설치에서 겪는 문제](https://www.anthropic.com/research/desktop-extensions#addressing-the-mcp-installation-problem))

Desktop Extensions는 개발자가 서버와 의존 패키지, 실행에 필요한 정보를 한 파일로 묶어 배포하는 방식이다. 사용자는 Claude Desktop에서 이 파일을 열고 확장 정보를 확인한 뒤 설치한다. 예전 글이나 프로젝트에서 보이는 `.dxt`와 원문의 `.mcpb`가 헷갈릴 수 있다. 2025년 9월 11일에 추가된 안내에 따르면 확장자만 바뀌었고 기능은 같다. MCPB는 MCP Bundle을 줄인 이름이다. (출처: [설치 과정의 변화](https://www.anthropic.com/research/desktop-extensions#introducing-desktop-extensions) · [9월 11일 확장자 변경 안내](https://www.anthropic.com/research/desktop-extensions))

## 파일을 열면 무엇이 들어 있을까?

`.mcpb`는 ZIP 형식이다. 원문의 Node.js 예시에서 설치와 실행에 관여하는 부분만 추리면 다음과 같다.

![extension.mcpb 안에 매니페스트, 서버 진입점, 의존 패키지가 함께 들어 있는 구조]({{site.baseurl}}/img/reviews/2025/anthropic-research-desktop/tree.png)

원문의 Node.js 확장 파일 트리에서 세 항목을 골라 그렸다. (출처: [번들의 구조와 런타임](https://www.anthropic.com/research/desktop-extensions#architecture-overview))
{: .caption}

`server/index.js`는 서버가 시작되는 파일이다. 서버 코드가 불러 쓰는 패키지는 `node_modules/`에 들어 있다. 그럼 Node.js 자체도 이 안에 들어 있을까? 원문의 예시에서는 Claude Desktop이 Node.js 런타임을 제공한다. Python으로 만든 서버라면 필요한 실행 환경과 패키지 구성이 달라진다. (출처: [Node.js와 Python 확장 예시](https://www.anthropic.com/research/desktop-extensions#architecture-overview))

남은 파일은 `manifest.json`이다. 이 매니페스트에는 앱이 설치 화면에 보여 줄 이름과 버전, 서버를 실행할 방법, 사용자에게 입력받을 설정이 들어간다. 앱이 실행할 파일을 어떻게 찾는지부터 보자. (출처: [매니페스트의 구성](https://www.anthropic.com/research/desktop-extensions#architecture-overview))

## 첫 번째 경로는 앱이 채운다

원문에서 실행 명령은 `node`이고 인자로 넘기는 경로는 `${__dirname}/server/index.js`다. Claude Desktop은 서버를 실행할 때 `${__dirname}` 자리에 확장의 압축을 푼 폴더 경로를 넣는다. (출처: [설치 폴더 경로를 치환하는 방식](https://www.anthropic.com/research/desktop-extensions#architecture-overview))

예를 들어 압축을 푼 위치가 `/apps/notes`라면 실행할 파일은 `/apps/notes/server/index.js`가 된다. 동료의 컴퓨터에선 앞부분만 달라진다. 개발자가 자기 컴퓨터에서 복사해 온 절대 경로를 일일이 고칠 필요가 없다.

![확장을 설치한 경로는 앱이 관리하고 파일 검색 대상으로 쓸 경로는 사용자가 선택한다]({{site.baseurl}}/img/reviews/2025/anthropic-research-desktop/choice.png)

왼쪽은 실행할 코드의 위치, 오른쪽은 사용자가 고를 검색 대상이다. (출처: [파일 검색 서버의 설정 예시](https://www.anthropic.com/research/desktop-extensions#building-your-first-extension))
{: .caption}

## 두 번째 경로는 사용자가 고른다

회의록이 있는 폴더는 컴퓨터마다 다르니 설치 위치만으로 알아낼 수 없다. 개발자는 매니페스트의 `user_config`에 `allowed_directories`라는 항목을 만들고 어떤 값을 받을지 적는다. 원문 예시에서는 다음 세 조건을 함께 썼다. (출처: [사용자 설정을 선언하는 단계](https://www.anthropic.com/research/desktop-extensions#building-your-first-extension))

| 설정 | 값 | 의미 |
| --- | --- | --- |
| `type` | `directory` | 폴더 경로를 입력받는다. |
| `multiple` | `true` | 여러 폴더를 고를 수 있다. |
| `required` | `true` | 확장을 활성화하려면 값이 필요하다. |

`multiple`과 `required`가 둘 다 켜져 있어도 폴더를 두 개 이상 고를 필요는 없다. 동료가 회의록 폴더 하나만 골라도 된다. 이제 서버가 이 값을 어디서 읽는지 살펴보자.

![사용자가 고른 회의록 폴더를 Claude Desktop이 환경 변수로 전달하면 로컬 MCP 서버가 그 값을 검색에 사용한다]({{site.baseurl}}/img/reviews/2025/anthropic-research-desktop/env.png)

원문의 환경 변수 예시에 회의록 폴더를 대입해 그렸다. (출처: [서버 실행 시 설정값 전달](https://www.anthropic.com/research/desktop-extensions#building-your-first-extension))
{: .caption}

개발자는 서버 실행 설정에서 `ALLOWED_DIRECTORIES`라는 환경 변수에 `${user_config.allowed_directories}`를 연결했다. 앱이 사용자의 선택을 확인한 뒤 서버를 띄울 때 그 값을 넘긴다. 서버 쪽에서는 전달받은 경로를 읽어 검색 범위에 반영해야 한다. 여기서 폴더를 고르는 화면과 실제로 검색 범위를 제한하는 코드는 서로 다른 역할을 한다. (출처: [설정 화면과 환경 변수의 연결](https://www.anthropic.com/research/desktop-extensions#building-your-first-extension))

별도의 API 키 예시를 보면 차이가 더 선명하다. `required`는 값이 꼭 필요한지를, `sensitive`는 민감한 값으로 다룰지를 정한다. 이 예시에서 Claude Desktop은 사용자가 입력한 키를 운영체제의 보안 저장소에 보관하고 실행할 때 서버에 전달한다. 개발자가 배포 파일에 자신의 키를 넣지 않아도 된다. (출처: [API 키 입력과 보관 예시](https://www.anthropic.com/research/desktop-extensions#architecture-overview))

## 설치가 끝나면 회의록 하나를 찾아보자

원문의 제작 절차에서 개발자는 `init`으로 매니페스트를 만들고, 사용자 설정을 정의한 뒤 `pack`으로 매니페스트를 검증하고 번들을 만든다. 설치 화면에서는 확장 설명과 요청하는 권한, 필요한 설정을 확인할 수 있다. (출처: [확장 패키징과 로컬 테스트](https://www.anthropic.com/research/desktop-extensions#building-your-first-extension))

팀에 배포하기 전이라면 동료의 컴퓨터에서 작은 테스트를 하나 더 해 보겠다. 동료가 선택한 폴더에 가짜 회의록을 하나 두고 그 파일을 찾아보는 것이다. 서버가 시작되지 않으면 실행 경로와 의존 패키지부터 살핀다. 도구가 정상적으로 호출되는데 원하는 파일이 안 보인다면 선택한 폴더가 서버에 제대로 전달됐는지부터 확인한다. 처음에 나온 두 경로를 구분해 두면 어디를 먼저 볼지 결정하기 쉽다.
