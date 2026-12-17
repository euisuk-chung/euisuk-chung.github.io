---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.10.16) Claude는 스킬을 한 번에 다 읽을까?"
description: "앤트로픽의 PDF 양식 예시로 Claude가 Agent Skills의 설명과 본문, 추가 파일을 읽는 순서와 스크립트가 맡는 일을 살펴본다."
date: "2025-10-16"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T15:02:37+09:00"
sources:
  - id: "article-62977278-f148-4f1f-912e-dbcd4dee6183"
    resource: "https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills"
    title: "Equipping agents for the real world with Agent Skills"
    last_modified: "2026-10-18T21:26:58Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-skills/cover.jpg"
---

같은 주문서 PDF를 두고 “배송지가 어디야?”라고 물을 때와 “배송지 칸에 이 주소를 넣어 줘”라고 부탁할 때, Claude가 참고해야 할 문서는 얼마나 다를까? 이미 적혀 있는 주소를 찾을 때도 양식에 값을 쓰는 방법까지 매번 읽어야 할까?

앤트로픽이 2025년 10월에 소개한 **Agent Skills**는 특정 업무에 필요한 설명과 스크립트, 참고 자료를 폴더 하나에 모아 둔다. 주문서에 값을 채우는 예시를 따라가다 보면 폴더에 들어 있는 파일과 지금 Claude가 읽은 파일을 구분할 수 있다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills))

## 처음부터 읽는 부분은 어디까지일까?

스킬 폴더에서 먼저 볼 파일은 `SKILL.md`다. 이 파일 맨 위에는 YAML로 작성한 메타데이터가 있다. 원문의 PDF 스킬을 간단히 줄여 보면 다음과 같다. 설명 문구는 예시로 새로 썼다. (출처: [원문의 SKILL.md 구조](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#the-anatomy-of-a-skill))

```yaml
name: pdf
description: PDF에서 텍스트와 표를 추출하고 양식에 값을 채운다.
```

에이전트가 시작할 때 설치된 스킬마다 `name`과 `description`이 시스템 프롬프트에 들어간다. 이때 사용자가 주문서를 채워 달라고 하면, Claude는 설명에 적힌 ‘양식에 값을 채운다’를 보고 PDF 스킬을 쓸지 판단할 수 있다. 스킬을 쓰기로 하면 그때 `SKILL.md` 본문을 읽는다. (출처: [스킬을 선택하는 과정](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#the-anatomy-of-a-skill))

![스킬의 이름과 설명, 선택한 스킬의 본문, 작업별 추가 자료를 읽는 시점을 세 단계로 나타낸 그림]({{site.baseurl}}/img/reviews/2025/anthropic-research-skills/levels.png)

원문의 단계별 토큰 표를 읽는 시점에 맞춰 다시 그렸다. (출처: [Progressive disclosure 표](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#the-anatomy-of-a-skill))
{: .caption}

원문 표에서 메타데이터는 약 100토큰, 본문은 5천 토큰 미만으로 표시돼 있다. 마지막 줄의 추가 파일은 크기에 제한이 없다고 표시한다. 스킬 폴더에 자료를 많이 넣어 둘 수 있는 이유는 작업에 필요한 파일만 골라 읽기 때문이다. 한 번에 모델이 참고할 수 있는 정보량인 **컨텍스트 윈도우**에는 여전히 한계가 있다. (출처: [스킬의 구성과 토큰 수](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#the-anatomy-of-a-skill))

## 주문서를 작성할 때 여는 파일

`pdf/SKILL.md`에는 추가로 열어 볼 파일 두 개가 나온다. 하나는 고급 기능을 다룬 `reference.md`, 다른 하나는 양식 작성 절차를 담은 `forms.md`다. 그럼 주문서 작성 요청이 들어왔을 때는 둘 중 어떤 파일을 읽을까? (출처: [추가 파일을 연결하는 예시](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#the-anatomy-of-a-skill))

![주문서 작성 요청에 따라 Claude가 PDF 스킬의 기본 지침을 읽고 양식 작성 파일을 여는 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-skills/trace.png)

원문 그림에서 Claude가 Bash 도구로 읽은 두 파일을 순서대로 표시했다. (출처: [Skills and the Context Window](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#skills-and-the-context-window))
{: .caption}

원문 그림을 위에서 아래로 따라가 보면 `pdf/SKILL.md`를 읽은 결과가 먼저 나오고 그 아래에 `forms.md`를 읽은 결과가 이어진다. `reference.md`를 여는 단계는 없다. 이렇게 작업이 구체화될수록 필요한 설명을 더 읽는 방식을 앤트로픽은 **progressive disclosure**라고 부른다. (출처: [컨텍스트에 추가되는 내용](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#skills-and-the-context-window))

## 입력 칸이 있는지부터 확인한다

눈으로 보면 이름과 주소를 적을 칸이 똑같이 그려져 있어도, PDF에 실제로 값을 넣을 수 있는 필드가 정의돼 있는지는 별개다. 그래서 원문의 `forms.md`는 먼저 입력 가능한 필드가 있는지 확인하고, 그 결과에 따라 안내를 나눠 놓았다. (출처: [양식 작성 지침과 실행 코드](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#skills-and-code-execution))

![입력 가능한 필드가 있는 PDF를 파이썬 스크립트로 읽어서 필드 정보를 JSON으로 저장하는 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-skills/fields.png)

원문 코드 예시에서 입력 가능한 필드가 있을 때 실행하는 부분을 풀어 그렸다. (출처: [Bundling executable scripts](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#skills-and-code-execution))
{: .caption}

이때 쓰는 `extract_fields.py`는 PDF를 열어 `get_fields()`로 필드를 가져오고 JSON 파일에 저장한다. 여기까지 했을 때 얻는 건 **어떤 칸이 있는지 알려 주는 정보**다. 주문서에 주소가 제대로 들어갔는지는 값을 쓴 다음 결과 파일을 열어 봐야 알 수 있다. (출처: [필드 추출 스크립트](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#skills-and-code-execution))

스크립트를 실행하는 동안 Claude가 파이썬 코드와 PDF 원문을 통째로 컨텍스트에 넣을 필요는 없다. 파일을 읽고 필드를 추출하는 일은 파이썬이 맡는다. 반면 Claude가 결과를 확인하려고 JSON의 일부를 읽으면 그 내용은 컨텍스트에 들어간다. (출처: [Skills and code execution](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#skills-and-code-execution))

## 스킬을 고칠 때 확인할 세 가지

앤트로픽은 실제로 맡길 만한 작업부터 시켜 보고 어디에서 막히는지 살피라고 권한다. 앞의 주문서로 테스트를 만든다면 나는 다음 세 경우를 나눠 보겠다. 아래 표는 평가 방법의 예시다. (출처: [스킬 개발과 평가](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#developing-and-evaluating-skills))

| 요청 | 살펴볼 기록 | 확인할 결과 |
| --- | --- | --- |
| 배송지 주소를 읽어 줘 | 양식 작성 지침까지 읽었나? | 원래 적힌 주소와 답이 같은가? |
| 배송지 칸에 새 주소를 넣어 줘 | 입력 가능한 필드가 있는지 확인했나? | 저장한 파일에서 배송지만 바뀌었나? |
| 스캔한 주문서에 주소를 넣어 줘 | 필드가 없으면 어떤 절차를 택했나? | 출력한 주소가 지정한 칸에 들어갔나? |

다른 사람이 만든 스킬을 쓸 때는 실행 파일도 함께 살펴야 한다. 앤트로픽은 출처를 확인하고, 스크립트가 사용하는 라이브러리와 외부 네트워크 연결, 함께 들어 있는 자료까지 검토하라고 권한다. 주문서처럼 개인 정보가 담긴 파일이라면 특히 어느 곳으로 데이터가 전달되는지 먼저 확인할 필요가 있다. (출처: [스킬 사용 시 보안 고려 사항](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills#security-considerations-when-using-skills))

처음 질문으로 돌아가 보자. 두 요청 모두 PDF 스킬을 고를 수 있다. 그래도 주소를 읽기만 하는데 매번 양식 작성법까지 불러온다면, 나는 `SKILL.md`에서 `forms.md`를 언제 열라고 적어 뒀는지부터 확인할 것 같다. 반대로 저장된 주문서의 청구지까지 바뀌었다면 필드 이름과 실제로 쓴 값을 대조하는 쪽이 먼저다.
