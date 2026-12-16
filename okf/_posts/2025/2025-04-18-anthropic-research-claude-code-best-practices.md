---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.04.18) Claude Code로 테스트부터 쓰는 이유"
description: "매출이 0인 매장이 차트에서 사라지는 버그를 예로 들어 Claude Code에 탐색과 구현을 맡기고 테스트와 스크린샷으로 결과를 검증하는 방법을 살펴본다."
date: "2025-04-18"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/claude-code-best-practices"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T12:42:30+09:00"
sources:
  - id: "article-052ae47e-ea95-4699-bac4-63b37221544f"
    resource: "https://www.anthropic.com/research/claude-code-best-practices"
    title: "Claude Code: Best practices for agentic coding"
    last_modified: "2026-10-29T17:35:57Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-codepractices/cover.jpg"
---

매장 네 곳의 매출을 보여 주는 차트에서 두 곳이 사라졌다. 한 곳은 아직 집계가 끝나지 않았고, 다른 한 곳은 종일 한 건도 팔지 못했다. 점장이 보고 싶은 건 두 번째 매장이다. 매출이 0이었다는 사실까지 화면에서 사라지면 어디에 전화를 걸어야 할지 알 수 없다.

이런 버그를 Claude Code에 맡긴다면 첫 요청에 뭘 적을까? “차트에서 빠진 매장을 복구해 줘”라고 하면 두 매장을 모두 되살려도 요청에는 들어맞는다. 집계가 끝나지 않은 매장까지 0원으로 표시하면 이번엔 멀쩡한 매장에 전화를 걸게 된다. 이 예에서 먼저 정할 일은 **어떤 값이 차트에 남아야 하는가**다.

2025년 4월 18일, Anthropic의 Boris Cherny는 사내 엔지니어와 외부 개발자들이 Claude Code를 쓰면서 발견한 작업 방식을 정리했다. 여러 방식의 성공률을 비교한 실험 결과는 없다. 이 글에서는 그중 테스트 주도 개발(TDD)과 화면 검증을 골라 가상의 매출 차트에 적용해 본다. 원문은 2026년 1월 26일에 유지보수를 종료한다고 공지했다. 현재 제품을 쓸 때 참고할 내용은 공식 문서로 옮겼다. (출처: [Boris Cherny의 글과 이관 공지](https://www.anthropic.com/research/claude-code-best-practices) · [Claude Code 공식 가이드](https://code.claude.com/docs/en/best-practices))

## 화면에서 사라진 값이 어디까지 왔을까

먼저 매장별 매출을 가져오는 코드와 차트를 그리는 코드 사이에서 값이 사라지는 지점을 찾는다. 서버 응답에서 이미 빠졌다면 막대의 색이나 높이를 아무리 조절해도 매장을 복원할 수 없다. 원문에서 제안하는 탐색과 계획 단계를 이 사례에 맞춰 요청으로 옮기면 다음과 같다. (출처: [구현 전에 관련 파일을 읽고 계획 세우기](https://www.anthropic.com/research/claude-code-best-practices#a-explore-plan-code-commit) · [구체적인 요청 예시](https://www.anthropic.com/research/claude-code-best-practices#a-be-specific-in-your-instructions))

> 아직 파일은 고치지 마. 매출 응답을 받은 뒤 차트에 넘길 때까지 어떤 함수를 거치는지 찾아줘. 0원과 미집계가 처음으로 똑같이 처리되는 줄을 짚고, 그 동작을 재현할 테스트를 어디에 넣으면 좋을지 알려 줘.

매장 이름과 금액을 함께 처리하던 코드에서 금액만 떼어 내 보자. 여기서는 집계 전인 값을 파이썬의 `None`으로 나타낸다. 집계가 끝난 매장의 매출은 정수다.

```python
def visible(values):
    return [v for v in values if v]
```

`if v`에서 파이썬은 각 값을 참과 거짓으로 판정한다. 정수 0과 `None`은 이 자리에서 모두 거짓이다. 따라서 `visible([4, 0, None, 7])`을 실행하면 `[4, 7]`만 남는다. 이 함수에는 매장 이름도 화면을 그리는 코드도 없지만, 차트에서 발견한 증상을 여기서 재현할 수 있다. (출처: [파이썬의 참·거짓 판정 규칙](https://docs.python.org/3/builtins/stdtypes.html#truth-value-testing))

## 실패한 테스트에서 먼저 볼 것

원문은 원하는 입력과 출력을 제시하고 테스트부터 작성하라고 권한다. 구현을 건드리지 않은 상태에서 테스트가 실패하는지 확인하고, 기대값을 검토한 뒤 테스트를 먼저 커밋한다. 이어서 Claude에 테스트는 그대로 두고 구현을 고쳐 다시 실행하게 한다. 구현 변경은 검토를 마친 뒤 다음 커밋에 담는다. (출처: [테스트와 구현을 나눠 커밋하는 절차](https://www.anthropic.com/research/claude-code-best-practices#b-write-tests-commit-code-iterate-commit))

```python
def test_visible_keeps_zero():
    assert visible([4, 0, None, 7]) == [4, 0, 7]
```

실패 메시지에 `NameError`가 뜬다면 아직 차트 버그를 확인하지 못한 셈이다. 테스트가 함수를 찾지 못해 비교 자체를 못 했을 수 있다. 여기서 보고 싶은 실패는 **실제 결과가 [4, 7]이라서 기대한 두 번째 값 0이 빠졌다**는 것이다. 그래야 다음에 테스트가 통과했을 때 무엇이 달라졌는지 설명할 수 있다.

![같은 입력으로 실행한 테스트에서 수정 전에는 0이 빠지고 수정 후에는 0이 남았다]({{site.baseurl}}/img/reviews/2025/anthropic-research-codepractices/tests.png)

원문의 테스트 절차를 매출 예제에 적용했다. 왼쪽은 기존 함수, 오른쪽은 조건을 바꾼 함수의 실행 결과다. (출처: [테스트 주도 개발 절차](https://www.anthropic.com/research/claude-code-best-practices#b-write-tests-commit-code-iterate-commit))
{: .caption}

수정은 조건 하나면 된다. `if v`를 `if v is not None`으로 바꾸면 집계가 끝난 매장의 0원은 그대로 남는다. 이때 테스트도 함께 고쳐서 기대값을 `[4, 7]`로 바꾼다면 기존 코드로도 테스트가 통과한다. 테스트와 구현을 나눠 두면 리뷰어는 첫 커밋에서 “어떤 결과가 맞나”를, 두 번째 커밋에서 “코드가 그 결과를 어떻게 만드나”를 따로 볼 수 있다.

## 예제 하나에만 맞춘 코드를 걸러 내기

극단적으로는 함수가 입력을 무시하고 항상 `[4, 0, 7]`을 돌려줘도 방금 테스트는 통과한다. 원문은 별도의 에이전트에게 구현이 테스트에만 맞춰졌는지 살펴보게 하는 방법을 소개한다. 여기서는 리뷰어가 다음 세 입력을 추가로 골랐다고 하자. (출처: [테스트에 대한 과적합 점검](https://www.anthropic.com/research/claude-code-best-practices#b-write-tests-commit-code-iterate-commit) · [구현과 리뷰를 별도 세션으로 나누기](https://www.anthropic.com/research/claude-code-best-practices#a-have-one-claude-write-code-use-another-claude-to-verify))

| 새 입력 | 기대 결과 | 확인할 동작 |
| --- | --- | --- |
| `[0, 0]` | `[0, 0]` | 매출이 같은 매장도 둘 다 유지한다 |
| `[None, None]` | `[]` | 모두 미집계라면 빈 목록을 돌려준다 |
| `[7, None, 4]` | `[7, 4]` | 값이 남은 순서를 바꾸지 않는다 |

세 번째 입력은 숫자를 정렬해서 돌려주는 구현까지 잡아낸다. 이 표에서 앞의 두 입력은 정렬해도 결과가 똑같다.

## 막대가 안 보이면 화면도 확인한다

함수가 0을 돌려줘도 막대 높이는 여전히 0이다. 매장 이름과 금액을 표시하는 코드에 `if value` 같은 조건이 하나 더 숨어 있다면 점장은 여전히 어느 매장의 매출이 0인지 알 수 없다. 함수 테스트를 통과한 시점에서 처음 문제를 제기한 사람에게 보여 줄 화면을 한 번 더 확인해야 한다.

원문에는 차트의 막대를 초록색으로 바꿔 달라는 요청과 함께 이미지를 붙인 터미널 화면이 나온다. 화면을 고칠 때는 원하는 시안과 구현 결과의 스크린샷을 비교하고 차이가 남으면 다시 수정하는 방법도 소개한다. 매출 차트라면 시안에 ‘나래점 0원’이라고 써 두고 실제 화면에 이 이름과 금액이 함께 보이는지 확인할 수 있다. 미집계 상태인 ‘다온점’이 0원으로 표시되지 않는지도 살핀다. (출처: [원문의 차트 이미지 활용 사례](https://www.anthropic.com/research/claude-code-best-practices#b-give-claude-images) · [시안과 스크린샷 비교](https://www.anthropic.com/research/claude-code-best-practices#c-write-code-screenshot-result-iterate))

## 다음 작업에도 남길 정보

테스트 실행 명령과 매출 데이터의 의미는 다음에 이 저장소를 여는 사람에게도 필요하다. 원문이 `CLAUDE.md`에 적어 두라고 권한 내용에는 자주 쓰는 명령, 테스트 방법, 프로젝트에서 주의할 동작이 포함된다. 이번 사례라면 “매출 데이터에서 0은 집계 완료, None은 미집계”라는 한 줄이 유용하다. 반면 이번 주에 수정할 차트 목록과 남은 오류는 작업별 체크리스트에 두고 해결한 항목부터 지우면 된다. (출처: [CLAUDE.md에 담을 정보](https://www.anthropic.com/research/claude-code-best-practices#a-create-claudemd-files) · [긴 작업의 체크리스트](https://www.anthropic.com/research/claude-code-best-practices#g-use-checklists-and-scratchpads-for-complex-workflows))

![차트 수정과 도움말 링크 수정이 같은 Git 저장소에서 서로 다른 브랜치와 작업 폴더를 쓰는 구조]({{site.baseurl}}/img/reviews/2025/anthropic-research-codepractices/worktrees.png)

Git worktree로 차트 수정과 도움말 수정을 별도 폴더에서 진행하는 예다. (출처: [독립적인 작업에 worktree 사용하기](https://www.anthropic.com/research/claude-code-best-practices#c-use-git-worktrees))
{: .caption}

같은 변경을 다시 읽어 줄 사람이 필요하다면 새 세션에 요구사항과 변경 내역을 주면 된다. 차트를 고치는 동안 도움말 링크도 손봐야 한다면 두 작업이 서로의 파일에 영향을 주지 않도록 작업 폴더를 분리할 수 있다. 두 사람이 같은 매출 집계 규칙을 서로 다르게 이해한 문제는 폴더를 나눠도 그대로 남는다. 그때 합의할 대상은 앞서 쓴 테스트의 기대값이다. (출처: [여러 세션을 쓰는 방법](https://www.anthropic.com/research/claude-code-best-practices#6-uplevel-with-multi-claude-workflows))

마지막으로 수정 보고를 받을 때는 실행한 테스트의 출력과 차트 스크린샷을 함께 요청한다. 테스트 결과에는 0과 미집계를 구별한 흔적이 남고, 화면에는 점장이 찾던 매장 이름이 남는다. 이 두 가지를 확인해야 처음의 “빠진 매장을 복구해 줘”가 어디까지 해결됐는지 알 수 있다. (출처: [현재 공식 문서의 검증 기준](https://code.claude.com/docs/en/best-practices#give-claude-a-check-to-run) · [Anthropic Research 원문](https://www.anthropic.com/research/claude-code-best-practices))
