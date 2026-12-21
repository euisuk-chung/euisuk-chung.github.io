---
type: "Blog Post"
title: "[Anthropic][Economics] (26.11.23) 기업은 AI에 맞춰 일을 어떻게 다시 나눌까"
description: "앤스로픽 기업 고객 인터뷰를 바탕으로 AI로 빨라진 일과 새로 생긴 병목, 역할 재설계의 사례를 정리합니다."
date: "2026-11-23"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/working-with-ai"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:17:15+09:00"
sources:
  - id: "a3901ce2-1721-4d32-b700-ca75d215cd2b"
    resource: "https://www.anthropic.com/research/working-with-ai"
    title: "Working with AI"
    last_modified: "2026-11-30T10:08:01.993Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-workai/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-working-with-ai/"
---

한 로펌의 개발자가 우편실 직원 옆에서 편지를 처리하는 과정을 지켜봤다. 스캐너가 메일함으로 PDF를 보내면 직원은 파일을 열어 내용을 훑고, 이름을 바꿔 알맞은 폴더에 저장했다. 편지 한 통에 5분이 걸렸다. 개발자는 한 달 만에 이 일을 자동화했다. 나중에는 API 호출 두 번으로 첫 장을 보고 문서 이름을 짓고 저장 위치까지 정했다. (출처: [앤스로픽의 우편실 인터뷰](https://www.anthropic.com/research/working-with-ai#introduction))

![메일함에 도착한 PDF의 첫 장을 읽어 이름과 저장 위치를 정하는 순서](/img/reviews/2026/anthropic-research-workai/mail.png)

그림 1. 개발자가 직접 관찰한 우편물 분류 과정을 정리했다. (출처: [로펌의 문서 관리 사례](https://www.anthropic.com/research/working-with-ai#introduction))
{: .caption}

같은 개발자가 다음에 맡은 일은 새 의뢰인을 받아도 이해충돌이 없을지 확인하는 절차였다. 개발자는 일주일도 안 돼 변호사가 일상적인 문장으로 확인을 요청하면 AI 에이전트가 전용 검색 시스템에 전달하는 기능을 만들었다. 이번에는 로펌이 결국 예전 방식으로 돌아갔다. 두 번째 프로젝트에서 달라진 건 무엇일까? (출처: [이해충돌 확인 사례](https://www.anthropic.com/research/working-with-ai#top-down-automation))

## 검색을 맡던 사람에게 판단까지 넘어갔다

기존에는 담당 직원이 관련 기록을 찾아 출력한 다음 변호사에게 넘겼다. 새 절차에서는 검색 결과에 뜬 사안을 담당 직원이 하나씩 검토해야 했다. 변호사에게 넘기던 까다로운 문제도 직원의 몫으로 남았다. 직원들이 반발했고 로펌은 에이전트 사용을 중단했다. (출처: [새 절차에서 직원들이 맡은 일](https://www.anthropic.com/research/working-with-ai#top-down-automation))

![기존에는 직원이 검색하고 변호사가 판단했다. 새 절차에서는 직원이 복잡한 사안까지 검토했다.](/img/reviews/2026/anthropic-research-workai/conflict.png)

그림 2. 왼쪽은 기존 절차, 오른쪽은 로펌이 도입을 시도한 절차다. (출처: [자동화와 담당자의 반발](https://www.anthropic.com/research/working-with-ai#top-down-automation))
{: .caption}

우편실 사례에서는 자동화한 뒤 문서에 이름이 붙고 파일이 제자리에 들어갔다. 이해충돌 검사에서는 검색 결과가 나와야 비로소 어려운 검토가 시작됐다. 두 작업의 차이는 **자동화한 단계가 끝났을 때 누구에게 어떤 일이 남느냐**에 있다. (출처: [우편실 사례](https://www.anthropic.com/research/working-with-ai#introduction) · [이해충돌 검사 사례](https://www.anthropic.com/research/working-with-ai#top-down-automation))

## 미국 고객사 58곳에서 들은 이야기

앤스로픽 연구진은 미국 기업 고객 58곳의 경영진과 관리자, 실무자를 만나 익명으로 대면 인터뷰 66건을 진행했다. 산업과 규모, AI 사용 정도가 다양한 회사를 골랐다. 이미 AI를 도입하는 중인 고객사를 대상으로 한 질적 연구여서, 미국 기업 전체의 도입 효과를 추정하는 데는 한계가 있다. (출처: [조사 개요](https://www.anthropic.com/research/working-with-ai) · [참여 기업 선정 방식](https://www.anthropic.com/research/working-with-ai#introduction))

원문 그림 1의 점 하나는 특정 회사에서 AI를 사용한 사례 하나다. 같은 회사의 우편 분류와 이해충돌 검사는 별개로 세는 식이다. 연구진은 이렇게 모은 약 300개 사례에서 직원들이 평가한 가치와 조직을 바꾼 정도를 비교했다. (출처: [원문 그림 1과 분석 단위](https://www.anthropic.com/research/working-with-ai#how-are-businesses-adapting-to-ai))

### 55%가 가리키는 것

응답자가 효과를 설명한 활용 사례를 따로 놓고, 연구진은 인터뷰 기록에서 그 효과가 어디에 나타났는지 자동으로 분류했다. 원문 그림 2에서 산출량이나 품질 향상 등으로 분류한 사례가 55%, 비용 절감은 19%였다. 이때 **55%는 사례의 비중**이다. 한 사람이 같은 시간에 처리하는 일이 얼마나 늘었는지는 이 숫자로 알 수 없다. (출처: [원문 그림 2와 분류 기준](https://www.anthropic.com/research/working-with-ai#how-are-businesses-adapting-to-ai))

![활용 사례 중 산출과 품질 향상 등 55%, 비용 절감 19%, 직원이 누린 이익 7%, 효과가 없거나 불분명한 사례 19%](/img/reviews/2026/anthropic-research-workai/value.png)

그림 3. 원문 그림 2의 네 범주에 표시된 비중을 옮겼다. (출처: [AI 활용 효과의 유형](https://www.anthropic.com/research/working-with-ai#how-are-businesses-adapting-to-ai))
{: .caption}

예를 들어 한 치과 서비스 업체는 야간에 걸려 온 전화를 음성 사서함으로 넘기다가 AI가 받도록 했다. 또 다른 의료기관은 보험을 적용한 뒤 환자가 얼마를 내야 하는지 미리 추산해 알려 줬다. 두 회사 모두 이용자가 진료 시간 밖이나 진료비를 내기 전에 받을 수 있는 서비스를 늘렸다. (출처: [두 의료 서비스 사례](https://www.anthropic.com/research/working-with-ai#how-are-businesses-adapting-to-ai))

### 해고가 드물어도 채용은 줄 수 있다

AI 자동화로 직무가 완전히 사라져 누군가 일자리를 잃었다는 사례는 두 회사에서 나왔다. 반면 참여 기업 세 곳 중 두 곳꼴로 AI 때문에 채용을 줄였다고 답했다. 퇴사자의 빈자리를 채우지 않은 경우도 있었지만, 사업을 키우면서 예전 같으면 뽑았을 인력을 더 뽑지 않았다는 설명이 더 많았다. (출처: [고용 변화에 관한 인터뷰](https://www.anthropic.com/research/working-with-ai#top-down-automation))

![자동화로 인한 실직을 보고한 기업 2곳과 채용을 줄인 기업 약 3분의 2, 외부 계약 업무를 줄인 기업 9곳](/img/reviews/2026/anthropic-research-workai/jobs.png)

그림 4. 회사별 응답을 구분했다. 한 회사에서 여러 변화가 동시에 일어날 수 있다. (출처: [채용과 외부 계약 변화](https://www.anthropic.com/research/working-with-ai#top-down-automation))
{: .caption}

외부 계약 업무를 줄인 기업은 9곳이었다. 소프트웨어 개발과 고객 지원, 법률 자문, 사무 지원이 포함됐다. 반대로 10곳에서는 AI 도입이나 IT 지원에 필요한 인력을 더 뽑았다고 했다. 어느 쪽이든 회사 수만으로 일자리가 총 몇 개 늘거나 줄었는지는 계산할 수 없다. (출처: [채용 증가와 외부 계약 축소 사례](https://www.anthropic.com/research/working-with-ai#top-down-automation))

## 조직을 바꾸면 가치가 커질까

연구진은 개인이 일하는 방식만 바뀐 경우에서 여러 역할이 합쳐지거나 사라진 경우까지 조직 변화의 정도를 점수로 매겼다. 이 점수와 응답자가 평가한 가치의 상관계수는 +0.39였다. 두 지표가 함께 움직였지만 사건이 일어난 순서까지 같지는 않았다. (출처: [원문 그림 1의 두 축과 상관계수](https://www.anthropic.com/research/working-with-ai#how-are-businesses-adapting-to-ai))

![심사 규칙을 먼저 정리한 사례, 초기 성과 뒤에 조직을 바꾼 사례, 기존 승인 절차에 문제가 생긴 사례](/img/reviews/2026/anthropic-research-workai/change.png)

그림 5. 왼쪽은 원문 그림 1의 상관계수, 오른쪽은 본문에 나온 세 가지 경로다. (출처: [조직 변화가 앞서거나 뒤따른 사례](https://www.anthropic.com/research/working-with-ai#how-are-businesses-adapting-to-ai))
{: .caption}

어떤 회사는 AI가 심사 규정을 일관되게 적용할 수 있도록 먼저 규정부터 명확히 했다. 반대로 작은 도입에서 성과가 나자 더 큰 변화를 시도한 회사도 있었다. 상업용 부동산 회사에서는 직원이 고객용 문서를 직접 만들어 보낼 수 있게 되면서 외부 자료를 마케팅팀에 먼저 보내야 한다는 규칙이 깨졌다. 이 회사는 이미 업무 방식이 달라진 뒤에 승인 문제를 마주했다. (출처: [정책 정비와 고객 문서 발송 사례](https://www.anthropic.com/research/working-with-ai#how-are-businesses-adapting-to-ai))

## 직접 앱을 만드는 사람과 그 뒤를 맡는 사람

연구진은 AI로 만든 소프트웨어 140건을 만든 사람의 직무와 용도에 따라 분류했다. 엔지니어가 만든 제품·고객 업무용 소프트웨어는 38건, 기술 인프라는 18건이었다. 내부 앱을 보면 경영진이 만든 사례가 10건, 재무·회계와 운영 직무에서 각각 6건이었다. 인터뷰에서 나온 제작 사례 수라서 직무별 개발자 수나 앱 사용률과는 구분해야 한다. (출처: [원문 그림 3의 직무와 용도](https://www.anthropic.com/research/working-with-ai#bottom-up-experimentation))

![엔지니어와 재무·회계, 운영, 경영진이 만든 소프트웨어를 제품·고객 업무, 기술 인프라, 내부 앱으로 나눈 표](/img/reviews/2026/anthropic-research-workai/apps.png)

그림 6. 원문 그림 3에서 네 직무와 세 용도를 골랐다. 빈칸은 가로줄로 표시했다. (출처: [직무별 소프트웨어 제작 사례](https://www.anthropic.com/research/working-with-ai#bottom-up-experimentation))
{: .caption}

앱을 직접 만들 수 있게 돼도 검토와 배포는 남는다. 한 회사가 만든 퇴직연금 감사용 앱은 시제품을 실제로 구현하는 일을 외부 업체에 맡겨야 했다. 몇 달 뒤에도 현업에서 쓰지 못했다. 한 장비 제조사는 제품에 적힌 문구를 10개 언어로 번역할 수 있었지만 정작 그 언어들로 문의 전화를 받을 직원이 없어 출시 전에 기능을 껐다. (출처: [시제품 배포와 다국어 지원 사례](https://www.anthropic.com/research/working-with-ai#bottom-up-experimentation))

![사람이 확인하기에 너무 많은 결과물 49, 전문가 검토와 시험 필요 42, 검토 없이 결과를 전달한 경우 10](/img/reviews/2026/anthropic-research-workai/review.png)

그림 7. 원문 그림 4에서 결과 확인에 관한 항목만 뽑았다. 숫자는 인터뷰에서 집계한 병목의 빈도다. (출처: [AI 활용을 가로막은 요인](https://www.anthropic.com/research/working-with-ai#bottom-up-experimentation))
{: .caption}

결과물을 빨리 만드는 사람과 읽어야 하는 사람이 다르면 절약한 시간도 다르게 보인다. 한 로펌에서는 직원이 AI로 일곱 쪽짜리 지시문을 만들어 IT팀에 보냈다. 문서를 쓰는 데 걸리는 시간만 측정하면 IT팀이 그 내용을 해석하고 확인하는 데 쓴 시간이 빠진다. (출처: [로펌 IT팀이 받은 지시문](https://www.anthropic.com/research/working-with-ai#introduction) · [원문 그림 4](https://www.anthropic.com/research/working-with-ai#bottom-up-experimentation))

## 신입은 좋은 초안을 어디서 배울까

또 다른 로펌은 AI가 첫 원고를 작성하면 신입 변호사가 좋은 초안을 알아보는 법을 어떻게 배울지 고민했다. 이 로펌은 신입과 선임 변호사가 한 팀으로 초안을 읽고 함께 수정하는 과정을 의무화했다. 첫 문장을 직접 쓰던 시간을 줄이면서도 선임과 함께 문장을 고칠 기회는 남겨 둔 셈이다. (출처: [신입 변호사와 선임 변호사의 공동 검토](https://www.anthropic.com/research/working-with-ai#introduction))

![AI가 작성한 초안을 신입과 선임이 함께 읽고 수정할 부분을 표시한 뒤 편집하는 순서](/img/reviews/2026/anthropic-research-workai/training.png)

그림 8. AI가 작성한 초안을 교육에 활용한 로펌의 절차를 정리했다. (출처: [원문 도입부의 세 번째 로펌](https://www.anthropic.com/research/working-with-ai#introduction))
{: .caption}

다른 기업들은 담당 범위와 인력 배치도 바꿨다. 한 회사는 잠재 고객 발굴과 계약, 계약 후 지원을 한 사람이 맡도록 했다. 담당자가 바뀔 때 그동안 고객과 주고받은 맥락이 사라지는 문제를 줄이기 위해서였다. 인사 지원 기업에서는 복지 혜택 자격을 심사하던 팀이 심사를 자동화한 뒤 고객 전화를 받고 상담하는 업무로 옮겼다. (출처: [고객 담당 범위 확대](https://www.anthropic.com/research/working-with-ai#broadening-roles) · [자격 심사팀의 재배치](https://www.anthropic.com/research/working-with-ai#redeploying-employees-toward-bottleneck-tasks))

트럭 운송 회사에서는 관리자가 분석팀의 작업 순서를 기다리지 않고 직접 데이터를 조회하기 시작했다. 그에 앞서 회사는 여기저기 흩어진 자료를 데이터 웨어하우스에 모으고 에이전트가 조회할 수 있도록 했다. 우편실에서는 파일이 제자리에 들어가면 한 건이 끝났다. 이 회사에서는 자료를 제자리에 모아 두는 일이 관리자가 직접 분석할 수 있게 된 출발점이었다. (출처: [운송 회사의 데이터 웨어하우스](https://www.anthropic.com/research/working-with-ai#building-common-infrastructure) · [우편실 자동화](https://www.anthropic.com/research/working-with-ai#introduction))
