---
type: "Blog Post"
title: "[Anthropic][Engineering] (24.09.19) RAG는 왜 정답이 있는 문단을 놓칠까?"
description: "Anthropic의 Contextual Retrieval 실험에서 문서를 나눌 때 사라진 단서를 복원하는 방법과 상위 20개 검색 결과의 누락률이 5.7%에서 1.9%로 줄어든 조건을 살펴본다."
date: "2024-09-19"
tags:
  - "Anthropic"
  - "RAG"
resource: "https://www.anthropic.com/research/contextual-retrieval"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T19:59:17+09:00"
sources:
  - id: "article-54903db4-4dbb-4afc-bbcf-d0d3de7aa8f1"
    resource: "https://www.anthropic.com/research/contextual-retrieval"
    title: "Introducing Contextual Retrieval"
    last_modified: "2026-10-18T21:28:11Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-contextual/cover.jpg"
---

“주말에 시립도서관 본관에서 빌린 책을 반납하려면 어디로 가야 하나요?”

도서관 홈페이지에 분명히 답이 있다. “정문 오른쪽에 있는 무인 반납함을 이용해 주세요.” 문제는 ‘시립도서관 본관’이 페이지 제목에만 나오고, ‘주말’은 한참 위에 있는 소제목에만 나온다는 거다. 같은 시에서 운영하는 도서관 열 곳의 안내문을 문단별로 잘라 섞어 놓으면, 저 한 문장이 어느 도서관 얘기인지 나도 못 맞힐 것 같다.

이건 Anthropic이 예로 든 기업 공시를 도서관 안내문으로 바꿔 본 상황이다. 원문에서는 회사 이름과 분기가 사라지고 매출이 얼마나 늘었는지만 남았다. 문서에서 필요한 부분을 찾아 언어 모델에 건네는 RAG(Retrieval-Augmented Generation) 시스템은 이럴 때 정답을 담은 문단을 검색 단계에서 놓칠 수 있다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/contextual-retrieval) · [문서를 나눌 때 사라지는 정보](https://www.anthropic.com/research/contextual-retrieval#the-context-conundrum-in-traditional-rag))

## 두 가지 검색을 함께 써도 놓치는 이유

문서를 검색하기 좋은 크기로 나눈 조각을 청크(chunk)라고 한다. ‘빌린 책을 돌려주는 곳’과 ‘무인 반납함’처럼 표현이 달라도 뜻이 가까우면 임베딩 검색으로 찾을 여지가 있다. 반면 ‘도서관’이라는 단어가 거의 모든 안내문에 나오고 ‘솔마루분관’은 두세 곳에만 등장한다면, 이 드문 이름이 어느 안내문을 보여 줄지 정하는 좋은 단서가 된다. BM25는 이런 단어의 희소성과 등장 횟수, 문서 길이 등을 반영해 순위를 매긴다. (출처: [임베딩과 BM25를 같이 쓰는 이유](https://www.anthropic.com/research/contextual-retrieval#a-primer-on-rag-scaling-to-larger-knowledge-bases))

두 방식으로 따로 검색하고 결과를 합쳐 중복을 지울 수도 있다. 그래도 ‘시립도서관’과 ‘주말’이 원래 청크에 없다는 문제는 남는다. 임베딩을 만들 때나 BM25 색인을 만들 때나 그 문장만 받았기 때문이다. (출처: [검색 결과 결합과 문맥 손실](https://www.anthropic.com/research/contextual-retrieval#a-primer-on-rag-scaling-to-larger-knowledge-bases))

## 문서 한 편에 요약은 몇 개가 필요할까

가상의 도서관 안내문 한 페이지에 평일 대출과 주말 반납 안내가 함께 있다고 하자. 모든 청크 앞에 ‘시립도서관 본관 이용 안내’라고 붙이면 지점은 알아볼 수 있다. 그래도 어떤 문장이 주말 반납을 설명하는지 찾으려면 한 가지 정보가 더 필요하다.

| 구분 | 검색할 때 읽을 내용 |
| --- | --- |
| 원래 청크 | 정문 오른쪽에 있는 무인 반납함을 이용해 주세요. |
| 이 청크에 붙일 문맥 | 시립도서관 본관의 주말 도서 반납 절차를 설명한다. |
| 같은 페이지의 다른 청크에 붙일 문맥 | 시립도서관 본관의 평일 대출 시간과 대출 한도를 설명한다. |

**Contextual Retrieval은 청크 하나를 고를 때마다 문서 전체와 그 청크를 함께 보여 주고, 해당 부분을 검색하는 데 필요한 설명을 만든다.** Anthropic은 Claude 3 Haiku로 보통 50~100토큰 분량의 문맥을 생성했다. 위 표의 문장들은 차이를 보여 주려고 짧게 쓴 예시다. (출처: [청크별 문맥과 문서 요약 비교](https://www.anthropic.com/research/contextual-retrieval#introducing-contextual-retrieval) · [문맥 생성 프롬프트](https://www.anthropic.com/research/contextual-retrieval#implementing-contextual-retrieval))

![문서와 청크로 설명을 만든 뒤 설명과 원래 청크를 두 색인에 함께 반영하는 과정]({{site.baseurl}}/img/reviews/2024/anthropic-research-contextual/indexing.png)

새로 만든 설명을 원래 청크 앞에 붙여 두 검색 방식에 모두 쓴다. (출처: [Contextual Retrieval 전처리 도식](https://www.anthropic.com/research/contextual-retrieval#implementing-contextual-retrieval))
{: .caption}

여기서 작업 순서가 중요하다. 독자가 질문하기 전에 문맥을 붙인 텍스트로 임베딩을 계산하고 BM25 색인도 만든다. 같은 문서로 여러 청크의 설명을 만들 때 반복되는 긴 입력은 프롬프트 캐싱으로 재사용할 수 있다. (출처: [문맥 생성 비용과 프롬프트 캐싱](https://www.anthropic.com/research/contextual-retrieval#using-prompt-caching-to-reduce-the-costs-of-contextual-retrieval))

## 검색 실패가 67% 줄었다는 계산

원문 그래프에 쓰인 지표는 **1 − Recall@20**이다. 한 질문에 필요한 근거 청크가 5개이고, 상위 20개에 그중 4개가 들어왔다고 가정하자. 재현율은 4/5, 놓친 비율은 1/5이다. 상위 20칸 중 하나가 비었다고 해석하면 분모가 달라진다. 이 지표로는 생성 모델이 최종 답을 맞혔는지도 알 수 없다. (출처: [실험 방법과 평가 지표](https://www.anthropic.com/research/contextual-retrieval#using-prompt-caching-to-reduce-the-costs-of-contextual-retrieval))

연구팀은 코드, 소설, 논문 등을 대상으로 여러 임베딩 모델과 검색 설정을 비교했다. 아래 그래프는 본문에 실린 Gemini Text 004의 평균값이다. 원문에 나란히 놓인 막대 여섯 개를 검색 방식이 같은 것끼리 묶었다. (출처: [검색 구성별 비교](https://www.anthropic.com/research/contextual-retrieval#further-boosting-performance-with-reranking))

![기본 청크와 문맥을 붙인 청크의 검색 실패율이 임베딩 5.7%와 3.7%, BM25 결합 5.0%와 2.9%, 재정렬까지 적용하면 3.5%와 1.9%로 나타난다]({{site.baseurl}}/img/reviews/2024/anthropic-research-contextual/results.png)

같은 줄에서 남색과 청록색을 비교하면 문맥을 붙였을 때의 차이가 보인다. (출처: [상위 20개 검색 실패율 그래프](https://www.anthropic.com/research/contextual-retrieval#further-boosting-performance-with-reranking))
{: .caption}

첫 줄의 남색 막대에서 마지막 줄의 청록색 막대로 가면 실패율이 5.7%에서 1.9%로 내려간다. 차이는 3.8%포인트다. 처음에 놓쳤던 5.7%를 기준으로 얼마나 줄었는지 계산하면 3.8 ÷ 5.7, 약 67%가 나온다. 여기에는 **문맥 추가, BM25 결합, 재정렬**이 모두 들어간다. (출처: [세 방법을 결합한 결과](https://www.anthropic.com/research/contextual-retrieval#further-boosting-performance-with-reranking))

그런데 이미 임베딩과 BM25 검색 결과를 합쳐서 재정렬하는 서비스를 운영 중이라면 어떨까? 내가 보고 싶은 건 마지막 줄의 두 막대다. 3.5%에서 1.9%로 1.6%포인트, 상대적으로 약 46% 줄었다. 반대로 문맥과 BM25를 이미 쓴다면 재정렬을 추가한 차이는 청록색 막대끼리 비교한 2.9%에서 1.9%까지다. 모두 원문에 표시된 반올림 값으로 계산했다. (출처: [재정렬 전후의 여섯 가지 설정](https://www.anthropic.com/research/contextual-retrieval#further-boosting-performance-with-reranking))

## 후보 150개 안에 없으면 재정렬도 소용없다

Anthropic은 질문이 들어오면 먼저 후보 청크 150개를 찾았다. 그다음 Cohere의 재정렬 모델이 질문과 각 후보를 함께 읽고 관련도 점수를 매겼다. 이 순서로 다시 줄을 세워 상위 20개를 답변 모델에 보냈다. 문맥을 만드는 비용은 색인을 준비할 때 들고, 재정렬에 드는 시간과 비용은 질문이 들어올 때마다 생긴다. (출처: [후보 선정과 재정렬 비용](https://www.anthropic.com/research/contextual-retrieval#further-boosting-performance-with-reranking))

도서관 반납 안내가 처음에 83등이었다면 재정렬 과정에서 20등 안에 들 기회가 있다. 151등이었다면 애초에 재정렬 모델이 그 문장을 읽지 못한다. 같은 검색 실패도 후보를 뽑을 때 놓쳤는지, 마지막 스무 개를 고를 때 밀렸는지에 따라 손댈 곳이 달라진다.

![Gemini Text 004에서 코드, 모호한 코드 질문, 소설, arXiv 논문, 과학 논문의 기본 임베딩과 세 방법 결합 결과 비교]({{site.baseurl}}/img/reviews/2024/anthropic-research-contextual/domains.png)

부록의 다섯 패널에서 Gemini Text 004의 첫 막대와 마지막 막대를 같은 눈금으로 옮겼다. (출처: [부록 I 데이터셋별 결과](https://www.anthropic.com/research/contextual-retrieval#appendix-i))
{: .caption}

부록에서 특히 눈에 띄는 건 코드 관련 질문 두 줄이다. 기본 임베딩에서 일반 코드 질문의 실패율은 9.6%, 모호한 코드 질문은 6.9%다. 세 방법을 합친 뒤에는 각각 2.9%, 4.1%로 순서가 뒤집힌다. 이 그림만으로 어떤 단서가 부족했는지는 알 수 없다. 다만 평균 1.9%만 보고 넘어갔다면 어떤 질문을 다시 열어 볼지 고르기 어려웠을 것 같다. (출처: [Codebases와 Codebases-Vague 비교](https://www.anthropic.com/research/contextual-retrieval#appendix-i))

도서관 검색을 맡았다면 먼저 주말 반납 안내의 원문과 색인에 들어간 문장을 나란히 열어 보겠다. 원문에 있던 지점명과 요일이 사라졌는지, 새로 붙인 설명에 옆 분관 이름이 잘못 들어가진 않았는지 확인한다. 그다음 같은 질문을 다시 넣고 **그 문장이 후보 150개에 들어왔는지, 최종 20개까지 남았는지**를 따로 기록해 두고 싶다.
