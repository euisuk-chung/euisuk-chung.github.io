---
type: "Conference Recap"
title: "AWS re:Invent 2026 Data & AI 키노트 — 에이전트가 프로덕션에서 쓸 데이터를 만드는 법"
description: "Swami Sivasubramanian의 AWS re:Invent 2026 Data & AI 키노트를 따라 Aurora의 실험 환경, DuckDB 분석, 데이터 권한과 AWS Context를 살펴봅니다."
date: "2026-12-03"
tags:
  - "Conference"
  - "AI Agent"
generated:
  by: "human:euisuk-chung"
  at: "2026-12-03T12:00:00+09:00"
sources:
  - id: "youtube:z8R2Bu9C7y8"
    resource: "https://www.youtube.com/watch?v=z8R2Bu9C7y8"
    title: "AWS re:Invent 2026 - Data & AI Keynote"
  - id: "aws:agents-data"
    resource: "https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/"
    title: "AWS helps agents do more with your data"
  - id: "aws:context-ga"
    resource: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/"
    title: "AWS Context is now generally available"
  - id: "duckdb:scales"
    resource: "https://duckdb.org/2026/12/01/duckdb-scales"
    title: "DuckDB Scales and DuckDB in Amazon Athena"
status: "stable"
year: "2026"
---

한국 시간 12월 3일 새벽, Swami Sivasubramanian이 AWS re:Invent Data & AI 키노트에서 던진 질문은 “에이전트가 실제 업무를 맡으려면 데이터 쪽에서 무엇이 달라져야 할까?”였습니다. 그 답을 가장 잘 보여준 장면은 **11월 청구서 중 몇 건이 연체 기준에 걸리는지** 묻는 데모였습니다. 같은 모델과 데이터를 준 두 에이전트 중 하나는 기준을 14일로 해석해 8건을 답했고, 다른 하나는 5일이라는 업무 규칙과 근거를 찾아 9건을 답했습니다. 데이터를 조회하는 속도만 올려서는 이 차이를 해결할 수 없습니다. (출처: [키노트 원본 1:03:59](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=3839s))

발표는 이 문제를 세 층으로 나눴습니다. **Aurora**는 에이전트가 운영 데이터와 유사한 환경에서 여러 변경을 동시에 시험하고, 운영 데이터를 분석용으로 보내는 방법을 제시했습니다. **DuckDB와 Athena**는 분석 엔진을 어디서 어떻게 실행할지 다뤘고, **AWS Context**는 에이전트가 찾아낸 데이터에 사내 용어와 규칙을 연결하는 역할을 맡았습니다. Andy Warfield의 **Data Grants**와 Delta 사례는 그 과정에서 누가 어디까지 읽고, 어떤 조건에 업무를 실행할지 보여줬습니다. (출처: [AWS 발표 정리](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/))

![Swami Sivasubramanian이 Data & AI 키노트 무대에서 발표하는 모습]({{ '/img/reviews/2026/aws-reinvent-2026-data-ai-keynote/opening.jpg' | relative_url }})

Swami Sivasubramanian의 오프닝. [Amazon Web Services, Data & AI 키노트 00:01:23](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=83s)
{: .caption}

## Aurora에서 실험 환경과 운영 데이터를 연결하는 세 가지 방법

**Database Branching**은 Aurora PostgreSQL 운영 클러스터에서 격리된 테스트 브랜치를 만듭니다. 예를 들어 두 코딩 에이전트가 같은 테이블을 바꾸는 마이그레이션을 각각 제안하면, PR마다 별도 브랜치에서 실행 결과를 검증할 수 있습니다. AWS는 원본 클러스터와 독립적으로 실험하고 민감 필드에 동적 마스킹을 적용하는 흐름을 소개했습니다. 발표 당시 PostgreSQL 17 이상을 대상으로 오하이오·프랑크푸르트·뭄바이에서 프리뷰였습니다. (출처: [키노트 13:17](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=797s) · [공식 프리뷰 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/))

**Data Groups**는 작은 앱이나 테넌트 여럿이 한 클러스터의 컴퓨팅 용량을 공유하면서도 데이터 그룹별로 암호화 키와 백업·복원 단위를 나누는 기능입니다. 실험 앱마다 전용 클러스터를 만들지 않아도 되고, 커진 그룹은 다른 클러스터로 옮길 수 있다는 설명이었습니다. 발표 당시 오하이오의 RDS Database Preview 환경에서 Aurora PostgreSQL 19 베타 4로 제공됐습니다. (출처: [키노트 15:32](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=932s) · [공식 제공 범위](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/))

**Amazon S3 Tables 연동**은 선택한 운영 테이블을 Apache Iceberg 형식으로 지속 복제합니다. 운영 DB에서 주문을 기록하면 Athena, EMR, Redshift나 다른 Iceberg 호환 엔진이 복제된 테이블을 읽을 수 있습니다. 공식 공지에서 복제 지연은 분 단위로 설명했고, 프리뷰 대상은 Aurora PostgreSQL 16.4·17.4·18.3 이상(각 메이저 버전 기준)입니다. 데이터가 몇 분 늦게 도착할 수 있다면, 에이전트가 답에 사용한 기준 시각도 함께 보여주는 편이 좋습니다. (출처: [키노트 17:18](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=1038s) · [공식 프리뷰 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/))

![Aurora PostgreSQL Database Branching 프리뷰 발표 슬라이드]({{ '/img/reviews/2026/aws-reinvent-2026-data-ai-keynote/branch.jpg' | relative_url }})

Aurora PostgreSQL 브랜칭 프리뷰를 소개하는 장면. [Amazon Web Services, Data & AI 키노트 00:13:46](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=826s)
{: .caption}

## DuckDB를 노트북과 Athena에서 실행한다

Hannes Mühleisen은 MacBook에서 1년치 선박 위치 데이터 약 **30억 행의 문자열 열 집계**를 약 **2초**에 실행했습니다. 포트의 지리 범위를 붙여 선박 움직임을 분석하고, 뒤이어 Claude와 DuckDB로 데이터를 탐색하는 앱도 시연했습니다. 2초는 무대에서 실행한 특정 쿼리의 결과입니다. 데이터 변환, 다른 조인이나 운영 환경의 동시 요청은 각각 측정해야 합니다. (출처: [노트북 데모 32:49](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=1969s) · [30억 행 집계 36:39](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=2199s) · [앱 데모 39:18](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=2358s))

**DuckDB Scales**는 큰 쿼리를 여러 작업 노드에 나눕니다. 관리형 서비스를 원하면 **Amazon Athena powered by DuckDB**의 워크그룹에서 DuckDB 엔진을 고를 수 있습니다. AWS는 대용량 데이터에서 기존 Athena 엔진 v3 대비 최대 2배 빠르고 비용을 최대 50% 줄일 수 있다고 발표했습니다. 이 비교는 앞의 MacBook 데모와 별개입니다. Athena 기능은 버지니아 북부·오하이오·오리건·아일랜드·도쿄에서 프리뷰로 발표됐습니다. (출처: [DuckDB Scales 공식 글](https://duckdb.org/2026/12/01/duckdb-scales) · [Athena 공식 프리뷰 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/))

![Hannes Mühleisen의 DuckDB 터미널에서 선박 데이터 집계 결과가 보이는 화면]({{ '/img/reviews/2026/aws-reinvent-2026-data-ai-keynote/duck-demo.jpg' | relative_url }})

MacBook에서 선박 위치 데이터를 집계한 DuckDB 데모. [Amazon Web Services, Data & AI 키노트 00:36:43](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=2203s)
{: .caption}

Warfield는 데이터 자체만큼 **데이터를 찾고 이해하는 데 필요한 메타데이터**도 중요하다고 봤습니다. AWS System Tables 설명에서는 20개 서비스에서 100개가 넘는 시스템 테이블을 Iceberg로 제공하는 구상을 소개했습니다. 예를 들어 “90일 이상 조회되지 않은 테이블의 저장 용량”을 답하려면 카탈로그의 테이블 목록, 여러 엔진의 쿼리 이력, S3 인벤토리를 함께 봐야 합니다. 공통 형식으로 이 정보에 접근하면 에이전트가 서비스별 화면을 하나씩 돌아다니는 대신 SQL로 대조할 수 있습니다. (출처: [키노트 26:58](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=1618s))

## 같은 파일에서도 사람과 에이전트의 권한은 다르다

Warfield가 설명한 **Data Grants**는 접근 정책을 데이터에 붙이고, 세밀한 필터링은 신뢰하는 엔진이 수행하는 설계입니다. 예로 동료에게는 S3의 Parquet 파일 전체를 읽을 권한을 주고, 통계 에이전트에는 한 열만 줍니다. 동료는 파일을 직접 읽습니다. 에이전트의 직접 요청은 S3가 거절하고, 신뢰하는 엔진 목록을 돌려줍니다. 데모에서는 DuckDB가 Athena에 쿼리를 넘기고, Athena가 허용된 열만 반환했습니다. 발표 시점에는 개발 중이었고, 정책 언어 참조 구현을 2027년 초에 오픈소스로 공개할 계획이라고 밝혔습니다. (출처: [권한 설계 47:26](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=2846s) · [개발 계획 50:39](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=3039s))

![DuckDB에서 Amazon S3 파일에 접근 권한을 부여하는 도식]({{ '/img/reviews/2026/aws-reinvent-2026-data-ai-keynote/grants.jpg' | relative_url }})

S3 파일과 연결한 Data Grants 정책의 예. [Amazon Web Services, Data & AI 키노트 00:47:55](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=2875s)
{: .caption}

Delta Air Lines의 Doncaster는 배포 전 평가, 운영 세션 추적, 카나리 배포, 품질 저하 시 트래픽 롤백과 차단을 묶은 운영 체계를 설명했습니다. 이 가운데 **AWS Greenlight**는 에이전트에 결정적인 규칙 검사를 더하기 위해 도입 중이라고 밝혔습니다. 발표에 나온 게이트웨이 차단 장치는 Delta가 직접 설계한 것입니다. Delta 사례에서는 데이터를 읽을 권한과 에이전트가 이미 실행 중일 때 트래픽을 멈추는 능력이 서로 다른 운영 요구라는 점이 드러납니다. (출처: [Delta 발표 51:38](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=3098s) · [Greenlight 소개 56:22](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=3382s))

## AWS Context가 ‘연체’의 뜻을 찾는 방식

**AWS Context**는 스키마, 문서, 업무 용어와 그 관계를 컨텍스트 그래프로 만들어 에이전트가 근거와 함께 조회하도록 돕습니다. 청구서 데모에서 Context를 사용한 에이전트는 청구 페이지와 테이블, 필요한 열을 찾아 실제 연체 기준 5일과 함께 **9건**을 답했습니다. 다른 에이전트는 Jira 티켓의 14일 재시도 기간을 기준으로 잡아 **8건**을 답했습니다. AWS가 발표한 이 비교에서 Context를 사용한 쪽은 다른 쪽 토큰의 25% 미만을 썼습니다. 한 질문과 같은 모델·데이터를 비교한 무대 데모입니다. (출처: [데모 1:03:59](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=3839s) · [그래프 설명 1:08:13](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=4093s))

![AWS Context 사용 여부에 따라 청구서 조회 흐름이 달라지는 데모 화면]({{ '/img/reviews/2026/aws-reinvent-2026-data-ai-keynote/context-demo.jpg' | relative_url }})

AWS Context 유무에 따른 청구서 조회 비교. [Amazon Web Services, Data & AI 키노트 01:05:15](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=3915s)
{: .caption}

서비스는 버지니아 북부·오리건·아일랜드에 **정식 출시**됐습니다. 온톨로지, 에이전트 피드백 학습, Databricks·Snowflake 등 일부 연결은 **프리뷰**입니다. 그래프 생성·보관 무료 범위는 적격 AWS 자체 데이터와 분석 서비스에 적용됩니다. (출처: [AWS Context 공식 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/))

## Context를 쓰는 업무 도구와 고객 사례

AWS는 이 데이터를 **AWS Quick**의 업무 문서와 **AWS Ops Agent**의 장애 대응에도 연결했습니다. Quick for Industries와 Quick Docs는 프리뷰이며, Quick Sheets와 Quick Slides는 후속 프리뷰 계획을 공개했습니다. AWS Ops Agent는 기존 AWS DevOps Agent를 확장한 정식 출시 제품입니다. 변경 위험 분석과 장애 완화 제안이 소개됐고, 네트워킹 등 개별 기능은 출시 단계가 다릅니다. (출처: [키노트 1:13:47](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=4427s) · [Quick Docs 공지](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-docs-preview/) · [AWS Ops Agent 공지](https://aws.amazon.com/blogs/mt/aws-ops-agent-evolution-of-aws-devops-agent/))

후반부의 고객 이야기는 각기 다른 문제를 다뤘습니다. **Rio Tinto**는 레거시 시스템을 고치기 전에 숨은 의존성과 업무 규칙을 파악했고, **NBA**는 경기 추적 데이터에 농구 규칙과 현장 전문성을 반영했습니다. **Marsh**는 감사 요구를 첫 설계에 넣었고, 마지막에 **Cox Automotive**의 Marianne Johnson은 차량과 판매자·소비자를 연결하는 사업에서 독자적인 데이터가 AI 제품에 어떤 역할을 하는지 설명했습니다. (출처: [고객 사례 1:22:19](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=4939s) · [Cox Automotive 1:26:48](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=5208s))

## 데이터 사이언티스트라면 어디부터 평가할까

청구서 데모를 업무 평가에 옮겨 보면, 정답 9건을 맞혔는지 외에도 확인할 게 있습니다. 에이전트가 **어떤 규칙과 버전**을 인용했는지, **조회 권한이 있는 경로**만 사용했는지, 데이터가 늦거나 규칙끼리 충돌할 때 **질문하거나 실행을 보류**하는지입니다. 그다음에 같은 모델과 입력으로 컨텍스트 제공 여부를 비교하면서 정확도, 쿼리 수, 토큰, 사람이 개입한 횟수를 볼 수 있습니다.

이번 키노트에서 Aurora는 에이전트가 필요한 데이터를 마련하고 변경을 시험할 곳을, DuckDB와 Athena는 질의를 실행할 곳을, AWS Context는 업무 규칙과 출처를 찾을 곳을 제시했습니다. 실제 배포 전에 셋을 한 번에 검증하려면 청구서처럼 **잘못된 규칙을 선택하면 답과 후속 조치가 함께 달라지는 업무**를 골라보겠습니다. (출처: [키노트 마무리 1:36:00](https://www.youtube.com/watch?v=z8R2Bu9C7y8&t=5760s))
