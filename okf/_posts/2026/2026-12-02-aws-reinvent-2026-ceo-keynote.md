---
type: "Conference Recap"
title: "AWS re:Invent 2026 CEO 키노트 정리 — Nitro v7부터 Amazon Ergo, AWS Greenlight까지"
description: "Matt Garman의 AWS re:Invent 2026 CEO 키노트를 따라가며 Nitro v7, DuckDB, AWS Context, Amazon Ergo와 에이전트 운영에 필요한 권한·정책·감사를 살펴봅니다."
date: "2026-12-02"
tags:
  - "Conference"
  - "AI Agent"
generated:
  by: "human:euisuk-chung"
  at: "2026-12-02T12:43:16+09:00"
sources:
  - id: "youtube:Q4zmoZfJdEs"
    resource: "https://www.youtube.com/watch?v=Q4zmoZfJdEs"
    title: "AWS re:Invent 2026 - CEO Keynote with Matt Garman"
  - id: "aws:reinvent-2026"
    resource: "https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates"
    title: "AWS re:Invent 2026 news briefing"
  - id: "aws:ambitious-agents"
    resource: "https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/"
    title: "AWS builds for more ambitious agents"
  - id: "duckdb:scales"
    resource: "https://duckdb.org/2026/12/01/duckdb-scales"
    title: "DuckDB Scales and DuckDB in Amazon Athena"
  - id: "openai:reinvent-2026"
    resource: "https://openai.com/index/openai-aws-reinvent-2026/"
    title: "OpenAI and AWS expand partnership at re:Invent"
status: "stable"
year: "2026"
---

## 들어가며

![Matt Garman과 AWS 로고가 보이는 re:Invent 무대]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/01-intro.jpg' | relative_url }})

Matt Garman의 키노트 오프닝. [AWS CEO 키노트 영상 02:53](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=173s)
{: .caption}

2026년 12월 1일(라스베이거스 현지 시각), AWS CEO Matt Garman이 re:Invent 키노트에서 AI 에이전트의 실행 환경부터 사내 데이터, 모델 추론, 운영 정책과 업무 도구까지 새 기능을 발표했습니다. (출처: [키노트 전체 영상](https://www.youtube.com/watch?v=Q4zmoZfJdEs) · [AWS 공식 행사 일정](https://aws.amazon.com/events/reinvent/sessions/keynotes/))

- **실행 인프라**에서 AWS는 Nitro v7과 Graviton5 기반 EC2 인스턴스를 소개했습니다. NVIDIA Vera Rubin 기반 EC2 P7은 정식 출시됐고, Trainium4는 차세대 사양이 공개됐습니다.
- **데이터**에서는 DuckDB Scales가 Athena의 분산 쿼리에 적용됐고, AWS Context는 업무 용어와 데이터의 관계를 연결하는 서비스로 정식 출시됐습니다.
- **추론**에서는 Amazon Ergo와 추론에 특화한 Trainium3SR가 공개됐습니다. Bedrock Gateway와 스마트 라우팅은 제한 프리뷰로 발표됐습니다.
- **에이전트 운영**에서는 IAM과 CloudTrail을 통한 행동 추적, AWS Greenlight의 규칙 검사, AWS Assurance의 감사 증거 수집이 소개됐습니다.
- **업무 도구와 보안**에서는 AWS Quick의 문서·시트·슬라이드 편집 기능과 AWS Continuum의 보안 범위 확대가 발표됐습니다. (출처: [AWS 공식 발표 모음](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates))

## 1. 인프라 — 에이전트가 코드를 실행하고 모델을 호출하는 곳

![Nitro v7 카드 이미지가 표시된 무대 스크린]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/02-nitro.jpg' | relative_url }})

Nitro v7 공개 장면. [AWS CEO 키노트 영상 17:22](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=1042s)
{: .caption}

AWS는 11월에 선보인 **AWS Nitro Sandboxes**를 에이전트용 격리 사례로 소개했습니다. EKS의 Pod와 ECS의 태스크 단위로 별도 VM을 둘 수 있고, EC2 위에서 직접 샌드박스를 운영하는 방식도 지원합니다. 모델이 만든 코드를 실행하는 환경에 하드웨어 격리 경계를 둘 수 있다는 점이 핵심입니다. **AWS Nitro v7** 카드의 최대 대역폭은 1.6 Tbps이며, 이를 처음 채택한 범용 컴퓨팅 계열의 네트워크 최적화 인스턴스 **C9gn**은 프리뷰에서 최대 600 Gbps를 제공합니다. 카드의 최대치와 인스턴스에 제공되는 대역폭은 각각 따로 봐야 합니다. (출처: [Nitro Sandboxes 출시 공지](https://aws.amazon.com/about-aws/whats-new/2026/11/nitro-sandboxes-eks-ecs-ec2/) · [Nitro v7·Trainium 공식 발표](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) · [C9gn 프리뷰](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c9gn-instances-preview/))

![에이전트 워크플로에서 CPU와 가속기의 역할을 표시한 슬라이드]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/03-graviton.jpg' | relative_url }})

에이전트 워크플로의 CPU 사용. [AWS CEO 키노트 영상 25:05](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=1505s)
{: .caption}

**Graviton5**는 모델이 호출하는 도구의 실행 비용과 연결됩니다. 에이전트가 Python으로 데이터를 처리하고, 코드를 컴파일하고, 테스트를 실행하는 동안에는 CPU 시간이 쌓입니다. 컴퓨팅 최적화 **C9g·C9gd**는 정식 제공됐고, 고주파수 변형을 적용한 **X9gdz**는 프리뷰로 발표됐습니다. 앞서 나온 NATO 영상에서는 여러 회원국이 함께 쓰는 클라우드에서 데이터에 분류 레이블을 붙이고 그 레이블에 맞춰 접근을 관리하는 사례를 소개했습니다. (출처: [C9g·C9gd 출시 공지](https://aws.amazon.com/blogs/aws/amazon-ec2-c9g-and-c9gd-instances-powered-by-aws-graviton5-processors-are-now-available/) · [Arm의 X9gdz 발표](https://newsroom.arm.com/news/aws-expands-arm-based-graviton5-with-new-instances) · [NATO 사례 18:06](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=1086s))

![AWS Trainium4 목표 사양을 표시한 키노트 무대]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/04-trainium4.jpg' | relative_url }})

Trainium4 사양 업데이트. [AWS CEO 키노트 영상 31:10](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=1870s)
{: .caption}

GPU 쪽에서는 NVIDIA Vera Rubin 기반 **Amazon EC2 P7-VeraRubin UltraServers**와 **P7-Rubin 인스턴스**가 정식 제공됐습니다. AWS가 자체 설계한 차세대 **Trainium4**는 키노트에서 Trainium3 대비 FP4 연산 성능 10배, 메모리 대역폭 5배, 메모리 용량 2배를 목표 사양으로 제시했습니다. Trainium4 UltraServers의 가동은 2027년 하반기 전망입니다. (출처: [EC2 P7 정식 출시 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/) · [Trainium4 공식 발표](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) · [Trainium4 발표 30:52](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=1852s))

DoorDash의 Tony Xu는 자율 배송에서 어려운 부분이 도로 주행에만 있지 않다고 설명했습니다. 주문을 가맹점 시스템과 연결하고, 각 주문을 로봇이나 드론, 파트너 차량, 사람 중 누가 처리할지 결정해야 합니다. DoorDash는 현장에서 관측한 데이터로 시뮬레이션을 돌려 업데이트가 기존 동작에 문제를 일으키는지 확인합니다. 물리적인 업무를 자동화할 때도 관측하고 검증하는 루프가 필요하다는 사례였습니다. (출처: [Tony Xu 발표 31:54](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=1914s))

## 2. 데이터 — DuckDB로 쿼리하고 AWS Context로 뜻을 연결하기

![Hannes Mühleisen 옆 노란 화면에 표시된 DuckDB Scales]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/05-duckdb.jpg' | relative_url }})

DuckDB Scales 소개. [AWS CEO 키노트 영상 52:36](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=3156s)
{: .caption}

DuckDB 공동 창립자 Hannes Mühleisen은 단일 머신에서 실행하던 분석을 여러 머신으로 확장하는 **DuckDB Scales**를 소개했습니다. DuckDB 측은 100 TB를 넘는 워크로드까지 수평 확장할 수 있다고 설명했습니다. 첫 적용 서비스는 **Amazon Athena powered by DuckDB**로, S3 데이터를 조회하는 관리형 서비스의 프리뷰입니다. AWS는 TPC-DS 테스트에서 Athena 엔진 버전 3 대비 최대 2배 빠른 실행을, 100 GB 이상 쿼리에서 최대 50% 비용 절감을 보고했습니다. DuckDB Scales 자체의 오픈소스 공개는 2027년 상반기 예정이며, Amazon EMR과 Amazon Redshift의 DuckDB 지원도 향후 계획으로 소개됐습니다. (출처: [DuckDB 프로젝트 발표](https://duckdb.org/2026/12/01/duckdb-scales) · [Athena 프리뷰 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/) · [Amazon의 DuckDB 발표](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries))

함께 소개된 **AWS Glue의 Graviton 워커**는 Spark 데이터 통합 작업에서 기존 x86 워커 대비 최대 34%의 비용 절감을 제시했습니다. 새 Glue 6.1 Spark 작업에서는 Graviton이 기본값입니다. **Amazon Redshift Serverless**의 Express 구성은 네트워크나 컴퓨팅 설정 없이 약 2초 만에 SQL 실행을 시작할 수 있다고 AWS는 설명했습니다. 이 수치는 쿼리를 실행할 수 있게 되기까지의 시간입니다. (출처: [AWS Glue 출시 공지](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-graviton-processors-lower-costs/) · [Redshift Serverless Express 출시 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/))

![보라색 AWS Context 로고와 제품명이 표시된 발표 화면]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/06-context.jpg' | relative_url }})

AWS Context 정식 출시 발표. [AWS CEO 키노트 영상 1:02:30](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=3750s)
{: .caption}

쿼리가 빨라져도 에이전트는 ‘이번 분기 매출’에 어떤 테이블과 정의를 써야 할지 알아야 합니다. **AWS Context**는 데이터 소스에 흩어진 개념과 관계를 그래프로 정리해 에이전트가 실행 중에 조회하도록 돕습니다. 예를 들어 팀이 쓰는 매출의 정의를 관련 데이터셋과 연결하면, 에이전트가 해당 정의와 데이터의 관계를 확인할 수 있습니다. 서비스는 **GA**이며, 지원되는 AWS 데이터 소스를 대상으로 그래프를 만들고 저장하는 비용은 무료입니다. Snowflake Horizon과 Databricks Unity Catalog 지원은 프리뷰이며, 코드 저장소 연결은 향후 기능으로 예고됐습니다. (출처: [AWS Context GA 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/) · [Amazon의 그래프·커넥터 설명](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation) · [코드 저장소 예고 1:05:55](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=3955s))

## 3. 추론 — Amazon Ergo, Trainium3SR, Bedrock Gateway

![Amazon Ergo를 설명하는 Peter DeSantis]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/07-ergo.jpg' | relative_url }})

Peter DeSantis의 Amazon Ergo 소개. [AWS CEO 키노트 영상 1:12:01](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=4321s)
{: .caption}

Peter DeSantis가 소개한 **Amazon Ergo**는 소프트웨어 엔지니어링과 여러 단계의 도구 사용에 맞춘 추론 모델입니다. Amazon Bedrock에서 정식 제공되고 Kiro에도 추가됐습니다. 가중치는 Hugging Face에서 받을 수 있으며, 상업적 사용에는 Amazon Ergo Open-Weights License의 조건이 적용됩니다. AWS 제품 페이지는 Bedrock에서 Trainium3으로 구동할 때 **초당 출력 토큰 약 400개**를 제시합니다. (출처: [Bedrock 출시 공지](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) · [Amazon Ergo 제품 정보](https://aws.amazon.com/products/ergo/) · [Amazon Ergo 발표](https://www.aboutamazon.com/amazon-ergo))

![Ergo Turbo의 초당 출력 토큰 2,200개 수치가 적힌 파란 발표 슬라이드]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/08-turbo.jpg' | relative_url }})

Ergo Turbo의 출력 토큰 생성 속도. [AWS CEO 키노트 영상 1:21:32](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=4892s)
{: .caption}

여기서 DeSantis는 추론을 두 단계로 나눴습니다. **프리필(prefill)**은 입력을 처리해 이후 토큰 생성에 필요한 상태를 만들고, **디코드(decode)**는 그 상태를 반복해서 읽으며 토큰을 생성합니다. AWS는 프리필에 Trainium3를, 디코드에 SRAM 기반 칩을 배치한 **Trainium3SR** 시스템을 공개했습니다. **Ergo Turbo**는 이 조합에서 같은 Ergo를 실행하는 모드입니다. AWS가 제시한 수치는 **초당 출력 토큰 2,200개**이며, Turbo는 제한 프리뷰입니다. 에이전트의 전체 작업 시간에는 도구 실행과 데이터 조회도 포함되므로, 이 수치는 모델의 토큰 생성 속도로 읽어야 합니다. (출처: [Trainium3SR 구조 설명](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) · [Ergo Turbo 제공 상태](https://aws.amazon.com/products/ergo/))

**Amazon Bedrock Gateway**는 누가 어떤 모델을 호출했는지 파악하고 사용자나 그룹별로 모델 접근과 지출 한도를 관리하는 기능입니다. 함께 발표된 **스마트 라우팅**은 같은 모델 계열에서 요청에 맞는 모델을 고릅니다. 둘 다 신청을 받아 일부 고객에게 제공하는 **gated preview**입니다. 토큰 생성 속도가 개별 요청의 대기 시간을 줄인다면, 이 두 기능은 여러 팀의 모델 사용을 운영하는 데 초점을 둡니다. (출처: [Bedrock Gateway 발표 1:26:46](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=5206s) · [Bedrock Gateway·스마트 라우팅 출시 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/))

## 4. AgentCore — 권한과 정책을 실행 경로에 넣기

![Scope, Know, Bound, Observe가 네 장의 겹친 패널로 표시된 Trust in Depth 슬라이드]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/09-trust.jpg' | relative_url }})

Trust in Depth의 네 가지 계층. [AWS CEO 키노트 영상 1:34:17](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=5657s)
{: .caption}

Garman은 **Amazon Bedrock AgentCore**로 에이전트를 운영할 때 적용할 원칙으로 **Trust in Depth**를 소개했습니다. 여러 번 도구를 호출하는 에이전트에서는 각 단계의 판단이 대체로 맞더라도 작은 오류가 누적될 수 있습니다. AWS는 이 문제를 접근 권한, 행동의 주체, 강제할 업무 규칙, 운영 증거라는 네 가지 질문으로 풀었습니다. (출처: [Trust in Depth 설명 1:33:58](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=5638s) · [AWS News Blog의 AgentCore 발표](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/))

| 계층 | 운영에서 확인할 것 | 발표에 나온 구성 요소 |
| --- | --- | --- |
| Scope | 작업에 필요한 서비스와 권한 범위 | 에이전트·워크로드 ID를 위한 AWS IAM 지원(프리뷰) |
| Know | 행동한 에이전트와 이를 승인한 주체 | 에이전트 ID를 기록하는 AWS CloudTrail |
| Bound | 실행 중에도 적용돼야 하는 업무 규칙 | AWS Greenlight(프리뷰) |
| Observe | 실행 기록과 규정 준수 증거 | CloudWatch의 에이전트 관측 기능, AWS Assurance(GA) |

[에이전트·워크로드 ID 및 CloudTrail 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/) · [AWS Assurance 출시 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/)

![AWS Greenlight의 정책 정의와 적용을 소개하는 초록색 발표 슬라이드]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/10-greenlight.jpg' | relative_url }})

AWS Greenlight 소개. [AWS CEO 키노트 영상 1:44:45](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=6285s)
{: .caption}

**AWS Greenlight**는 자연어로 작성한 업무 정책을 검토 가능한 규칙으로 만들고, 실행 중 에이전트가 호출하려는 동작을 그 규칙과 대조합니다. 규칙 사이에 충돌이나 빈틈이 있는지 자동 추론(automated reasoning)으로 확인하도록 돕고, 키노트에서는 **Strands Box**를 이용해 실행 환경 밖에서 규칙을 적용하는 구성을 소개했습니다. (출처: [AWS Greenlight 프리뷰 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) · [Strands Box 연동 1:45:56](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=6356s))

항공편 재예약 사례가 이 방식을 잘 보여줍니다. 가족 네 명의 새 항공편을 찾는 일은 에이전트에 맡기고, 어린이가 보호자 곁에 앉아야 한다는 규칙이나 기존 수하물 조건은 예약 변경 전에 검사합니다. 필요한 조건이 다 충족되는 선택지가 있을 때만 진행하도록 설계할 수 있습니다. AWS가 소개한 Delta 사례는 이런 업무를 적용해 보는 단계의 이야기입니다. 실행 후에는 정식 출시된 **AWS Assurance**로 에이전트 구성과 접근 범위 등 감사에 필요한 증거를 수집해 규정 준수 프레임워크에 대응시킬 수 있습니다. (출처: [Delta 사례와 Greenlight 설명](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents) · [AWS Assurance 제공 리전 및 기능](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/))

## 5. AWS Quick — 에이전트와 같은 문서에서 일하기

![Sheets, Docs, Slides 작업 화면을 보여주는 AWS Quick 슬라이드]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/11-quick.jpg' | relative_url }})

AWS Quick의 문서·시트·슬라이드. [AWS CEO 키노트 영상 1:55:33](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=6933s)
{: .caption}

AWS Quick 발표에서 눈에 띈 기능은 **Quick Docs, Quick Sheets, Quick Slides**였습니다. 사람과 에이전트가 같은 편집 화면에서 작업하고, 댓글과 변경 제안을 주고받는 방식입니다. 예를 들어 정기 보고서가 연결된 데이터에서 숫자를 가져오면, 에이전트가 최신 데이터에 맞춰 표를 업데이트하고 사람이 편집 내역을 검토하는 흐름을 만들 수 있습니다. Quick Docs는 **2026년 12월 프리뷰**, Quick Sheets와 Slides는 **2027년 1월 프리뷰 예정**으로 각각 발표됐습니다. (출처: [AWS Quick 공식 발표](https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work) · [Quick Docs 프리뷰 공지](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-docs-preview/))

Allianz의 COO Barbara Karuth-Zelle는 **AllianzGPT**가 회사의 공통 AI 환경으로 자리 잡은 과정을 소개했습니다. 각 조직이 개별 파일럿을 운영하면 같은 종류의 보안과 규정 준수 검토를 반복하게 됩니다. Allianz는 AWS Quick을 기반으로 업무에 맞는 에이전트를 공유할 환경을 마련했고, 내부 AI 애플리케이션에는 책임자와 위험 평가를 연결했습니다. AWS 쪽 행사 자료는 이용 직원 규모를 약 10만 명으로 소개했습니다. (출처: [Allianz 자체 사례](https://www.allianz.com/en/mediacenter/news/articles/261130-how-allianzgpt-evolved-into-the-groups-standard-ai-platform.html) · [Allianz 발표 1:56:19](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=6979s) · [Amazon 행사 브리핑](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates))

## 6. AWS Continuum과 OpenAI — 운영 중인 시스템을 지키기

![AWS Continuum이 표시된 주황색 키노트 무대 화면]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/12-continuum.jpg' | relative_url }})

AWS Continuum 소개. [AWS CEO 키노트 영상 2:08:27](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=7707s)
{: .caption}

**AWS Continuum**은 보안팀이 소프트웨어 공급망, 운영 환경, 배포된 에이전트의 위험을 확인하고 조치 우선순위를 잡도록 돕는 서비스입니다. 발표 당시 **for software supply chain**은 프리뷰, **for agents**와 **for threats**는 신청형 제한 프리뷰입니다. 기존 AWS Security Agent에서 이어진 **for penetration testing**의 지속적인 보안 평가와 위협 모델링 기능은 정식 제공됐습니다. (출처: [AWS 보안 발표 요약](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/) · [for software supply chain 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/) · [for agents 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/) · [for threats 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-threats-gated-preview/) · [for penetration testing GA 공지](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-continuous-pentest-ga/))

![Amazon Bedrock에서의 GPT-6 Cyber 제공을 발표하는 Sam Altman]({{ '/img/reviews/2026/aws-reinvent-2026-ceo-keynote/13-openai.jpg' | relative_url }})

Sam Altman의 GPT-6 Cyber 제공 발표 구간. [AWS CEO 키노트 영상 2:22:25](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=8545s)
{: .caption}

마지막 대담에서 Sam Altman은 **GPT-6 Cyber**를 **자격을 충족한 AWS 고객**이 Amazon Bedrock에서 사용할 수 있다고 발표했습니다. OpenAI와 AWS는 Continuum과 OpenAI Daybreak의 연계도 소개했습니다. GPT-6.2 Cyber는 Bedrock 제공이 예고됐으며, 구체적인 출시일은 발표되지 않았습니다. 양사가 제시한 크레딧은 필수 서비스 산업의 적격 AWS 고객 대상이며, 프로그램 총액은 최대 2,500만 달러입니다. (출처: [GPT-6 Cyber 발표 2:22:03](https://www.youtube.com/watch?v=Q4zmoZfJdEs&t=8523s) · [OpenAI의 파트너십 및 자격 조건](https://openai.com/index/openai-aws-reinvent-2026/) · [AWS·OpenAI 공동 발표](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai))

## 마치며

AWS는 에이전트가 사용할 컴퓨팅과 추론 인프라, 업무 데이터의 뜻을 찾는 방법, 실제 동작을 통제하고 기록하는 기능을 함께 발표했습니다. Quick에서는 사람이 에이전트와 함께 문서를 편집하는 모습을, Continuum에서는 조직이 배포한 소프트웨어와 에이전트의 위험을 확인하는 방향을 보여줬습니다.

데이터 사이언티스트 관점에서 저는 **업무 한 건의 처리 시간과 정책 적용 기록**을 함께 보고 싶었습니다. 토큰 생성이 빨라져도 쿼리를 되풀이하거나 도구 응답을 기다리면 업무 전체에는 그 시간이 남습니다. 항공편 재예약이라면 처리 시간을 재는 것과 함께 가족의 좌석·수하물 조건을 통과했는지, 누가 변경을 승인했는지 확인할 수 있어야 합니다.
