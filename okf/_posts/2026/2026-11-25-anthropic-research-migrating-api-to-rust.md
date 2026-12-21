---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.11.25) Messages API를 Rust로 옮길 때 무엇으로 동작을 검증했나"
description: "Messages API의 Rust 전환에서 운영 시스템을 기준으로 동작 차이를 찾고 수정한 과정을 정리합니다."
date: "2026-11-25"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/migrating-api-to-rust"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:17:15+09:00"
sources:
  - id: "6ab063ed-0956-403d-ae0e-cc1316bb6b91"
    resource: "https://www.anthropic.com/research/migrating-api-to-rust"
    title: "Migrating our Messages API to Rust"
    last_modified: "2026-11-25T16:27:43.869Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-rustapi/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-migrating-api-to-rust/"
---

웹 검색 도구의 설명문이 프롬프트에서 빠졌다. 에이전트가 설명문을 파일에 복사해 놓고 Rust 코드에서 읽어 오도록 고쳤다. 기존 API와 프롬프트가 정확히 일치했다. 그런데 엔지니어는 이 수정을 반려했다. 내일 설명문이 바뀌면 어떻게 할까? (출처: [Anthropic Engineering의 전환 기록](https://www.anthropic.com/research/migrating-api-to-rust))

앤스로픽이 Python으로 만든 Messages API를 Rust로 옮길 때 겪은 일이다. Claude가 핵심 요청 경로의 첫 버전을 작성하는 데는 일주일 정도 걸렸다. 그사이에도 Python 쪽에 새 기능이 들어갔다. 새 코드가 기존 서비스와 똑같이 동작하는지 확인하려면, 어제 통과한 테스트가 오늘도 유효한지부터 살펴야 했다. (출처: [전환 배경](https://www.anthropic.com/research/migrating-api-to-rust#why-migrate) · [검증 기준](https://www.anthropic.com/research/migrating-api-to-rust#general-approaches))

## 테스트의 98%를 통과하고도 입력은 네 건 중 한 건만 같았다

2026년 4월에 Rust 구현은 테스트의 약 98%를 통과했다. 그런데 실제 요청을 두 구현에 넣어 보니 모델을 호출하기 전까지 입력이 일치한 비율은 약 4분의 1이었다. 테스트에서는 케이스 하나가 한 표다. 운영 환경에서는 사용자가 같은 기능을 쓸 때마다 버그가 다시 나타난다. 자주 쓰는 기능 하나에 문제가 있어도 입력 일치율이 크게 떨어질 수 있다. (출처: [그림 6과 입력 비교 결과](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production))

![테스트 케이스 기준 통과율 약 98%와 실제 비교 요청 기준 입력 일치율 약 25%](/img/reviews/2026/anthropic-research-rustapi/open.png)

4월의 두 지표는 분모가 다르다. 모델이 작성한 응답은 별도로 비교했다. (출처: [그림 6과 본문을 바탕으로 재구성](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production))
{: .caption}

기존 통합 테스트 약 700개 중에는 Python 프로세스 안에서 과금이나 요청 한도 서비스를 흉내 내는 테스트가 있었다. Rust로 옮기려면 테스트도 함께 고쳐야 했다. 팀이 옮긴 테스트를 다시 검토했더니 조건이 느슨해진 단언문(assertion)이 100개 넘게 나왔다. 구현에서 틀린 부분을 테스트가 그냥 통과시킬 수도 있었다. (출처: [테스트 이식 과정과 감사 결과](https://www.anthropic.com/research/migrating-api-to-rust#tests))

그렇다면 느린 부분만 Rust로 옮기면 어땠을까? 팀이 먼저 시도한 방법이기도 하다. 모델 출력을 해석하는 파서를 Rust로 바꾸자 API의 CPU 사용량이 약 8~10% 줄었다. 대신 응답 토큰 하나가 나올 때마다 두 언어 사이를 세 번 오갔다. (출처: [부분 전환의 비용](https://www.anthropic.com/research/migrating-api-to-rust#incremental-or-all-at-once))

![Rust가 받은 토큰을 Python에서 검사하고 Rust로 파싱한 뒤 Python이 전송하는 순서](/img/reviews/2026/anthropic-research-rustapi/path.png)

부분 전환 당시 토큰 하나가 처리되는 경로다. 숫자는 언어 경계를 넘는 순서를 가리킨다. (출처: [그림 2의 3월 경로를 재구성](https://www.anthropic.com/research/migrating-api-to-rust#incremental-or-all-at-once))
{: .caption}

## 모델을 두 번 부르면 비교가 어려워진다

예를 들어 도구 호출을 JSON으로 쓸 때 Python 쪽은 이모지를 이스케이프했고 Rust 쪽은 문자 그대로 썼다. JSON을 파싱하면 같은 문자여도 모델에 넣는 프롬프트의 바이트열은 달라진다. 양쪽 다 정상 응답을 돌려줄 수 있으니 HTTP 상태 코드만 보고는 알아채기 힘들다. (출처: [프롬프트가 달라진 사례](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production))

운영 요청을 새 구현에도 흘려보내 비교하는 방식을 섀도잉(Shadowing)이라고 한다. 그런데 Claude는 같은 질문에 매번 조금씩 다르게 답할 수 있다. 모델을 두 번 호출하면 문장이 달라졌을 때 그 원인을 가리기 어렵다. 팀은 모델을 한 번 호출하고 그때 나온 토큰을 Rust 쪽에 그대로 재생했다. 과금과 한도 차감도 한 번만 일어나게 했다. (출처: [섀도잉 설계와 그림 7](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production))

![두 구현에서 입력을 만들고 Python 경로가 받은 모델 출력을 Rust에 재생하는 구조](/img/reviews/2026/anthropic-research-rustapi/shadow.png)

입력은 모델 호출 전에 비교한다. 출력 처리를 비교할 때는 양쪽에 같은 토큰을 준다. (출처: [그림 5·7·8을 바탕으로 재구성](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production))
{: .caption}

## 고객의 문장을 읽지 않고 어디까지 알 수 있을까

원문 그림 8의 가상 예시를 보자. 요청을 파싱하고 유효성을 검사할 때까지는 양쪽이 같다. 프롬프트를 조립하다 두 번째 조각에서 처음 차이가 난다. 양쪽 모두 190바이트인데 바이트 위치 17부터 다르다. JSON 키의 순서가 바뀌면 길이는 그대로여도 이런 일이 생긴다. (출처: [그림 8의 체크포인트 예시](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production))

![파싱과 검사를 통과하고 프롬프트 두 번째 조각에서 처음 차이가 난 가상 기록](/img/reviews/2026/anthropic-research-rustapi/diff.png)

기록에는 처리 단계, 조각 번호, 각 길이와 첫 차이의 위치가 남는다. 고객의 문장은 남기지 않는다. (출처: [그림 8의 가상 수치로 재구성](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production))
{: .caption}

팀은 처리 단계와 조각, 처음 달라진 위치, 길이 차를 묶어 오류의 특징을 나타내는 fingerprint로 썼다. 여기에는 주의할 점이 하나 있다. 앞에서 생긴 차이를 고치자 그 뒤에 가려져 있던 차이가 드러났다. 배포 직후 낯선 패턴이 나타났다고 그 배포에서 생긴 버그라고 단정하기 어렵다. (출처: [그림 9의 오류 분류 사례](https://www.anthropic.com/research/migrating-api-to-rust#detecting-parity-with-production))

에이전트가 받는 건 이 기록이다. 에이전트는 원인을 추측하고 직접 요청을 만들어 두 구현에 넣는다. 직접 쓴 요청이니 결과를 전부 읽어도 된다. 입력 비교는 모델을 부르지 않아 1초가 채 걸리지 않았다. 출력 처리를 시험할 때는 미리 작성한 답을 가짜 모델이 돌려줬다. (출처: [샌드박스에서 원인을 찾는 과정](https://www.anthropic.com/research/migrating-api-to-rust#inner-loop))

![에이전트가 가설에 따라 요청을 만들고 재현한 뒤 수정 전후를 테스트하는 과정](/img/reviews/2026/anthropic-research-rustapi/local.png)

운영 기록과 같은 차이를 재현하면 수정 전에는 실패하고 수정 후에는 통과하는 테스트를 남긴다. (출처: [그림 11을 바탕으로 재구성](https://www.anthropic.com/research/migrating-api-to-rust#inner-loop))
{: .caption}

## 설명문을 복사한 수정안이 반려된 이유

처음 사례로 돌아가 보자. Python은 웹 검색 도구의 설명문을 내부 서비스에서 받아 왔다. Rust에는 그 호출이 빠져 있었다. 파일을 복사해 두면 당장 두 프롬프트가 같아진다. 하지만 출시 전에 결국 같은 서비스를 연결해야 하니 지금 만든 코드를 버리게 된다. 엔지니어가 반려한 이유다. (출처: [그림 12의 코드 리뷰](https://www.anthropic.com/research/migrating-api-to-rust#inner-loop))

![내부 서비스에서 최신 설명문을 받는 방식과 파일에 복사한 문구를 쓰는 방식의 차이](/img/reviews/2026/anthropic-research-rustapi/search.png)

비교기는 오늘 두 문구가 일치하는지 판정할 수 있다. 다음 변경을 어떻게 반영할지는 리뷰에서 따졌다. (출처: [웹 검색 도구 사례를 재구성](https://www.anthropic.com/research/migrating-api-to-rust#inner-loop))
{: .caption}

서비스를 연결하는 데는 몇 주가 걸렸다. 그동안 다른 도구에서도 설명이 빠지고 프롬프트 안에서 차이가 나타나는 위치도 달라졌다. 다음 에이전트는 앞서 남긴 리뷰 기록을 읽고 같은 문제에 증거를 추가했다. 담당자가 임시방편을 매번 다시 설명할 필요가 없었다. (출처: [리뷰 결정을 공유한 방법](https://www.anthropic.com/research/migrating-api-to-rust#memory-loop))

팀은 승인한 수정을 배포한 뒤에도 같은 모델과 기능을 쓴 요청끼리 모아 수정 전후 빌드에서 해당 패턴이 얼마나 자주 나타나는지 비교했다. 로컬에서 해결했던 문제가 남아 있으면 에이전트가 새 기록을 가지고 다시 원인을 추적했다. (출처: [운영 트래픽으로 수정 효과 확인](https://www.anthropic.com/research/migrating-api-to-rust#outer-loop))

## 요청당 CPU와 첫 토큰 대기 시간은 따로 읽어야 한다

![요청당 CPU 약 70% 감소, 메모리 80% 넘게 감소, 첫 토큰 대기 시간 중앙값 약 20% 감소](/img/reviews/2026/anthropic-research-rustapi/cost.png)

원문 그림 15에서 각 7일 평균 곡선에 표시한 두 지점을 비교한 값이다. 지표마다 측정 범위가 다르다. (출처: [그림 15의 수치로 재구성](https://www.anthropic.com/research/migrating-api-to-rust#lessons-learned))
{: .caption}

요청당 CPU 사용량은 한 리전에서 약 70% 줄었고 메모리 사용량은 전체 운영 환경에서 80% 넘게 줄었다. 첫 토큰까지 걸린 시간의 중앙값은 고객의 Claude Code 요청을 더 짧은 기간 동안 관찰한 결과다. 이 값은 대부분의 요청을 Python에서 처리할 때부터 이미 내려가고 있었다. 원문이 약 20% 감소를 계산할 때 잡은 두 지점보다 앞서 일어난 하락까지 Rust 전환의 효과로 더하면 안 된다. (출처: [그림 15 측정 범위와 시점](https://www.anthropic.com/research/migrating-api-to-rust#lessons-learned))
