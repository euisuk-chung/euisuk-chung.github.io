---
type: "Repo Review"
title: "[Repo Review] Semgrep: 코드 모양을 찾는 패턴과 검사 범위의 경계"
description: "Semgrep의 기본 CLI 폴백, 규칙·대상 선택, OCaml core의 AST 패턴 매칭과 결과 필터링을 추적하며 코드 검색의 원리와 검사 범위의 경계를 설명합니다."
date: "2026-12-05"
tags:
  - "Repo Review"
  - "Tools"
  - "Python"
  - "IT지식"
resource: "https://github.com/semgrep/semgrep/tree/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a"
generated:
  by: "process:blog-review"
  at: "2026-12-05T06:09:16+09:00"
sources:
  - id: "semgrep/semgrep"
    resource: "https://github.com/semgrep/semgrep/tree/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a"
    title: "Semgrep"
    author: "Semgrep, Inc. and contributors"
status: "stable"
year: "2026"
analyzed_at: "2026-12-05T06:09:16+09:00"
source_id: "semgrep/semgrep"
source_revision: "f769b01a94fbe8cb4f71bc71a6590f37c0596b0a"
source_type: "repo"
source_url: "https://github.com/semgrep/semgrep/tree/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a"
visual_sources:
  - path: "/img/reviews/2026/semgrep-review/scan-pipeline.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/core_runner.py#L1229-L1258"
    caption: "기본 일반 scan의 CLI 폴백과 Python·OCaml core 경계. 리뷰어 작성, 분석 커밋 기준."
  - path: "/img/reviews/2026/semgrep-review/metavariable-match.svg"
    kind: "reviewer-diagram"
    source_url: "https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/matching/Matching_generic.ml#L402-L415"
    caption: "메타변수 바인딩과 매칭 위치 생성. 리뷰어 작성, 분석 커밋 기준."
---

## 들어가며: 같은 코드 모양을 찾는다는 것

코드에서 특정 문자열을 찾는 일은 쉽습니다. 그런데 “양쪽이 같은 값을 비교하는 식을 찾아주세요”라고 하면 이야기가 달라집니다. 변수 이름이나 공백이 바뀌어도 같은 형태인지 판단해야 하기 때문입니다. 검색하고 싶은 것은 글자 몇 개보다 **코드의 구조와 그 안에서 유지되어야 할 관계**에 가깝습니다.

Semgrep은 이런 검색을 코드와 비슷한 패턴으로 표현하는 정적 분석 도구입니다. 정적 분석은 대상 프로그램을 실행하지 않고 소스에서 조건에 맞는 부분을 찾는 방식입니다. README는 이를 ‘semantic grep’이라고 소개합니다. 다만 이 이름이 프로그램의 모든 의미를 이해하거나 발견한 문제가 실제 장애라는 것을 보장하지는 않습니다. (출처: [README의 정의](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/README.md#L45-L57))

이번에는 `semgrep/semgrep`의 커밋 `f769b01a94fbe8cb4f71bc71a6590f37c0596b0a`를 고정하고, **OSS 엔진으로 로컬 Python 소스에서 단순 검색 패턴을 찾는 경로**를 읽었습니다. 대상 레포의 의존성 설치, 빌드, 테스트와 스캔 실행은 하지 않았습니다. 아래 예시는 실행 로그가 아니라 고정 문서와 코드를 바탕으로 한 설명입니다.

## Semgrep은 무엇을 입력받고 돌려주나요?

README에는 다음 명령이 있습니다. Python 코드에서 비교식의 양쪽이 같은 형태인지 찾는 예입니다.

```bash
semgrep -e '$X == $X' --lang=py path/to/src
```

출처: [고정 README의 검색 예시](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/README.md#L130-L131). 설치 명령과 마찬가지로 이번 리뷰에서 실행한 명령은 아닙니다.

여기서 `-e` 뒤가 검색 패턴이고 `--lang=py`가 해석할 언어, 마지막 인자가 대상 경로입니다. `$X`는 실제 Python 변수 이름이 아니라 패턴의 **메타변수**입니다. 메타변수는 “이 자리에 들어온 코드 조각을 기억해 두세요”라는 빈칸입니다. 같은 이름의 빈칸이 다시 나오면 앞에서 기억한 조각과 일관되는지 검사합니다. 이 원리를 단순한 변수 비교에 적용하면 `left == left`와 `left == right`를 구별하는 이유를 설명할 수 있습니다. 실제 매칭에는 언어와 규칙 옵션에 따른 처리가 더 있으므로, 이를 모든 표현식의 실행 의미가 같다는 판정으로 확장하면 안 됩니다. (출처: [바인딩 일관성 검사](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/matching/Matching_generic.ml#L402-L415))

한 줄 패턴 외에도 YAML·JSON 규칙을 입력받을 수 있습니다. 설정을 파싱해 `Rule` 객체를 만들고, 선택한 규칙과 대상 파일을 엔진에 전달합니다. 결과에는 매칭된 코드의 위치와 규칙 식별자뿐 아니라 오류·건너뛴 대상처럼 검사 범위를 판단할 정보도 함께 필요합니다. (출처: [설정 파싱](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/config_resolver.py#L863-L881) · [core 결과 집계](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/core_scan/Core_scan.ml#L982-L1064))

## 아키텍처: Python과 OCaml 사이에 두 경계가 있습니다

이 레포를 처음 보면 Python CLI와 OCaml CLI가 모두 있어 어느 쪽이 본체인지 헷갈립니다. 고정 커밋에서는 새 OCaml CLI로 진입하더라도 일반적인 기본 scan이 다시 Python으로 넘어가는 경로를 주의해서 봐야 합니다.

![semgrep 실행이 OCaml CLI의 기본 scan 폴백을 거쳐 Python 조율과 OCaml core 분석으로 이어지는 구조]({{ '/img/reviews/2026/semgrep-review/scan-pipeline.svg' | relative_url }})

기본 일반 scan에서 확인한 주요 경계입니다. 리뷰어 작성, 분석 커밋 기준. [Python 진입점](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/console_scripts/entrypoint.py#L255-L312) · [기본 scan 폴백](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/osemgrep/cli_scan/Scan_subcommand.ml#L692-L723) · [core 호출](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/core_runner.py#L1229-L1258)
{: .caption}

| 위치 | 확인한 역할 |
| --- | --- |
| `cli/src/semgrep/console_scripts/entrypoint.py` | 명령 옵션에 따라 Python 구현 또는 OCaml CLI로 진입합니다. |
| `src/osemgrep/cli/CLI.ml`, `cli_scan/Scan_subcommand.ml` | 서브명령을 분기하고 기본 일반 scan을 Python 구현으로 넘깁니다. |
| `cli/src/semgrep/commands/scan.py`, `run_scan.py` | 규칙·대상·엔진 설정, 결과 후처리와 출력을 조율합니다. |
| `cli/src/semgrep/target_manager.py`, `core_runner.py` | 검사할 파일을 정하고 규칙·대상 계획을 core에 전달합니다. |
| `src/core_cli/Core_CLI.ml`, `core_scan/Core_scan.ml` | core 인자를 받아 파일별 분석을 진행하고 결과를 집계합니다. |
| `src/engine/Match_search_mode.ml`, `src/matching/` | 패턴과 코드의 구문 구조를 비교해 매칭 위치를 만듭니다. |

실제 진입점의 `main()`은 기본적으로 `exec_osemgrep()`을 선택합니다. `--legacy`는 Python 경로를 명시하고 `--experimental`은 OCaml 경로를 선택합니다. 하지만 `Scan_subcommand`는 maturity가 Default인 일반 scan에서 `Pysemgrep.Fallback`을 발생시키며, CLI가 이를 잡아 Python 구현을 실행합니다. 그래서 **‘기본 진입점이 OCaml’이라는 사실과 ‘기본 scan 전체가 OCaml로 대체되었다’는 결론은 구분해야 합니다.** 일부 명령과 조건은 다르며, 여기서는 그 전환 작업 전체를 다루지 않습니다. (출처: [진입 분기](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/console_scripts/entrypoint.py#L288-L312) · [scan의 maturity 분기](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/osemgrep/cli_scan/Scan_subcommand.ml#L692-L723) · [폴백 처리](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/osemgrep/cli/CLI.ml#L174-L204))

같은 실행 파일도 호출 이름에 따라 역할이 달라집니다. `Main.ml`은 `argv[0]`이 `osemgrep`이면 새 CLI, 그 외에는 `Core_CLI`로 들어갑니다. Python이 분석용 core를 호출하는 경계는 앞선 CLI 폴백과 별개입니다. (출처: [실행 이름에 따른 진입점](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/main/Main.ml#L101-L127))

## 작동 원리 1: 패턴을 읽기 전에 검사 범위를 정합니다

Python의 `run_scan()`은 먼저 입력 방식에 따라 규칙을 만듭니다. 명령행 패턴이면 `Config.from_pattern_lang()`, 규칙 문자열이면 `from_rules_string()`, 설정 목록이면 `from_config_list()`를 사용하고 최종 규칙을 가져옵니다. 명령행 패턴에 언어가 없으면 오류를 처리하는 분기도 있습니다. (출처: [규칙 입력 분기](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/run_scan.py#L1421-L1466))

설정 파일을 읽는 것과 코드 패턴을 이해하는 것은 서로 다른 단계입니다. Python 쪽에서는 YAML·JSON 구조와 규칙 스키마를 처리합니다. OCaml core에서는 규칙 파일을 `Parse_rule`로 읽고, 언어 기반 패턴이면 그 언어의 패턴 파서로 보내 구문 구조를 만듭니다. regex나 generic 계열 분석기는 별도 분기를 사용합니다. 따라서 모든 Semgrep 규칙이 같은 AST 검색 방식으로 동작한다고 설명하는 것도 정확하지 않습니다. 이 글의 예시는 Python 언어 패턴 분기입니다. (출처: [규칙 파일 파싱](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/core_scan/Core_scan.ml#L450-L497) · [분석기별 패턴 파싱](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/parsing/Parse_rule_formula.ml#L178-L205))

그다음 `TargetManager`가 대상 경로, include·exclude, 파일 크기 제한, gitignore·semgrepignore 관련 설정 등을 받습니다. 언어에 맞는 파일 집합을 구하고, 규칙의 경로 조건을 존중하는 설정이면 rule별 include·exclude를 적용합니다. 즉 폴더를 인자로 전달했다고 그 안의 모든 파일에 모든 규칙을 적용하는 것은 아닙니다. (출처: [대상 관리 설정](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/run_scan.py#L1553-L1585) · [언어별 대상 선택](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/target_manager.py#L1136-L1170) · [규칙별 경로 선택](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/target_manager.py#L1266-L1298))

여기서 독자가 챙길 점은 “발견 개수”보다 앞선 **검사 범위**입니다. 언어가 맞지 않거나 경로 필터로 빠진 파일에서 문제가 보고되지 않았다고, 그 파일이 검사에 통과했다고 해석할 수는 없습니다.

## 작동 원리 2: core에 규칙과 대상 계획을 전달합니다

`run_rules()`는 정리한 규칙과 대상 관리자를 `CoreRunner.invoke_semgrep_core()`에 전달합니다. `CoreRunner`는 규칙을 JSON으로 직렬화하고 필요하면 여러 조각으로 나눠 임시 파일에 씁니다. 이어 실행 계획에서 대상 목록을 JSON으로 만들고 `-rules`, `-targets` 인자로 core에 넘깁니다. 이 경계에서 Python의 고수준 객체가 core가 소비할 규칙·대상 데이터로 바뀝니다. (출처: [core 위임](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/run_scan.py#L1187-L1208) · [규칙 직렬화](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/core_runner.py#L1028-L1066) · [대상 계획 전달](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/core_runner.py#L1086-L1106))

일반 실행 파일 경로에서는 core에 `-json`을 지정합니다. 코드에는 PyroCaml 사용 조건도 있어 모든 환경이 똑같이 별도 프로세스를 쓰는 것으로 단정할 수는 없습니다. 여기서는 실행 파일로 전달되는 데이터와 JSON 결과 경계를 중심으로 읽었습니다. timeout·메모리 제한도 core 인자에 포함됩니다. 제한이 존재한다는 사실은 모든 검사가 끝난다는 보장이 아니라, 끝내지 못한 검사를 결과에서 구분해야 하는 이유입니다. (출처: [실행 경로 선택](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/core_runner.py#L1014-L1026) · [자원 제한 인자](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/core_runner.py#L1108-L1117))

OCaml의 `Core_CLI.run()`은 `Core_scan.scan`을 호출하고 결과를 출력합니다. 파일 처리에서는 적용할 규칙을 고른 뒤 `Xtarget.resolve()`에 파싱·이름 해석 함수를 연결하고 매칭을 진행합니다. 이름 해석은 코드에 등장한 이름을 분석에 사용할 정보와 연결하는 단계입니다. 다만 이것이 언어의 모든 실행 시 동작을 재현한다는 뜻은 아닙니다. (출처: [core 실행](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/core_cli/Core_CLI.ml#L658-L660) · [파일별 분석](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/core_scan/Core_scan.ml#L926-L981))

## 작동 원리 3: 메타변수의 첫 등장과 재등장을 비교합니다

AST는 추상 구문 트리입니다. `left == right`를 한 줄 문자열로만 보는 대신, ‘비교 연산’ 아래 ‘왼쪽 표현식’과 ‘오른쪽 표현식’이 있는 구조로 읽는 방식입니다. 검색 모드의 언어 분기는 대상 AST를 가져와 `Match_patterns.check()`에 넘깁니다. `Match_rules`에서는 Search 모드와 Taint 모드가 나뉘므로, 이 단순 패턴 검색을 데이터 흐름 추적 전체와 같은 알고리즘으로 보면 안 됩니다. (출처: [모드 분기](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/engine/Match_rules.ml#L290-L325) · [AST 검색 진입](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/engine/Match_search_mode.ml#L254-L300))

![패턴과 코드가 구문 구조로 비교되고 메타변수의 첫 바인딩과 재등장 일관성 검사로 매칭 범위가 만들어지는 흐름]({{ '/img/reviews/2026/semgrep-review/metavariable-match.svg' | relative_url }})

같은 메타변수의 재등장을 검사하는 핵심 흐름입니다. 리뷰어 작성, 분석 커밋 기준. [바인딩 검사](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/matching/Matching_generic.ml#L402-L415) · [매칭 결과 생성](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/matching/Match_patterns.ml#L435-L481)
{: .caption}

메타변수의 일관성 검사를 풀어 쓰면 다음과 같습니다. **원본 소스를 그대로 복사한 코드가 아니라 해당 함수의 분기를 옮긴 의사코드**입니다. `equal_ast_bound_code`의 세부 동등성 규칙까지 아래 예시로 대체한 것은 아닙니다.

```text
입력: 메타변수 이름, 이번에 만난 코드 조각, 현재 바인딩 환경

이미 같은 이름이 환경에 있으면:
    저장된 조각과 이번 조각을 equal_ast_bound_code로 비교한다
    일관되면 현재 환경을 반환한다
    다르면 이 매칭 시도를 실패시킨다
처음 나온 이름이면:
    이름과 코드 조각의 바인딩을 환경에 추가해 반환한다
```

출처: [Matching_generic.check_and_add_metavar_binding](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/matching/Matching_generic.ml#L402-L415)을 바탕으로 리뷰어가 작성했습니다.

`$X == $X`에서는 왼쪽에서 `$X`가 잡은 조각이 오른쪽에서도 일관되어야 합니다. 아무 코드나 두 번 독립적으로 허용하는 빈칸 두 개와는 다릅니다. 이처럼 **패턴 내부의 관계를 환경에 저장한다**는 점이 단순한 문자열 검색과 비교할 때 흥미로운 부분입니다.

실제 expression visitor는 표현식의 위치를 확인하고 `match_e_e`로 패턴을 비교합니다. 매칭에 성공한 환경에서 메타변수 바인딩을 꺼내 `rule_id`, `path`, `env`, `range_loc` 등을 가진 결과를 만듭니다. 검색 모드의 마지막에는 규칙 공식의 결과 범위를 최종 매칭으로 바꾸고 중복을 제거합니다. 따라서 최종 산출물은 “비슷해 보인다”는 점수보다 **어느 규칙이 어느 파일의 어느 범위에서 무엇을 잡았는가**에 가깝습니다. (출처: [표현식 방문과 결과 생성](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/matching/Match_patterns.ml#L435-L481) · [최종 범위 변환과 중복 제거](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/engine/Match_search_mode.ml#L1150-L1170))

여기서 소스가 닮았다는 사실과 실제 버그라는 판단은 한 번 더 구분해야 합니다. 예를 들어 비교식 양쪽이 반복되는 형태를 발견하는 규칙은 검토할 자리를 좁혀 줍니다. 그 비교가 의도된 코드인지, 실제 문제를 일으키는지는 규칙의 목적과 프로그램 문맥을 함께 봐야 합니다. 이번 정적 읽기는 오탐·미탐의 비율을 측정한 실험이 아닙니다.

## 작동 원리 4: core의 매칭이 화면 출력과 같지는 않습니다

core는 매칭과 오류를 출력 구조로 변환해 JSON 문자열로 반환합니다. Python `CoreRunner`는 이를 파싱하고 `RuleMatch`로 변환합니다. 이후 `run_scan()`은 무시 표시와 출력 설정에 따른 필터링을 적용합니다. `nosemgrep` 관련 무시 결과도 출력 형식에 따라 보존할 수 있으므로 “무시한 결과는 언제나 완전히 버린다”고 설명하면 맞지 않습니다. (출처: [core JSON 출력](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/src/core_cli/Core_CLI.ml#L212-L240) · [Python 결과 변환](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/core_runner.py#L1229-L1258) · [무시 결과 처리](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/run_scan.py#L1770-L1778))

최종 `scan.py`는 필터링 후의 결과와 대상·규칙·오류 관련 부가 정보를 출력기에 전달합니다. 그 사이에는 명시된 autofix 동작에 따른 별도 분기도 있습니다. 검색 결과를 얻는 일과 소스 파일에 수정 사항을 적용하는 일은 같은 단계가 아닙니다. (출처: [최종 출력 호출](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/commands/scan.py#L1245-L1258) · [autofix 분기](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/run_scan.py#L1793-L1805))

이 흐름을 읽고 나면 스캔 결과를 보는 순서도 달라집니다. 먼저 어떤 규칙과 파일이 대상이었는지, 파싱 오류나 자원 제한으로 빠진 부분은 없는지 확인하고, 그다음 발견된 위치를 해석해야 합니다. 결과가 0개라는 사실만으로 전체 코드가 안전하다고 결론 내릴 수는 없습니다.

## 설치와 사용: 문서의 출발점

고정 README는 CLI 설치 방법으로 `pipx install semgrep` 등을 안내합니다. 위에서 본 `-e` 예시는 계정 연결이나 서비스 전체 구성을 설명하기 전에, 검색할 패턴·언어·대상이라는 세 입력을 이해하기 좋은 출발점입니다. 아래 명령은 문서 소개용이며 실행 확인 결과가 아닙니다. 또한 버전을 지정하지 않은 설치는 이 글에서 분석한 커밋을 재현하는 방법이 아닙니다. (출처: [README의 CLI 설치](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/README.md#L99-L115))

```bash
pipx install semgrep
semgrep -e '$X == $X' --lang=py path/to/src
```

레포의 Python 패키지 메타데이터에는 버전 `1.187.0`, Python `>=3.10`이 기록되어 있습니다. 이 정보는 고정 소스의 선언이며 사용자의 설치 환경을 검사한 결과는 아닙니다. (출처: [패키지 메타데이터](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/pyproject.toml#L17-L24))

## 지원 범위와 라이선스에서 구분할 점

README는 Community Edition의 분석이 함수·파일 경계에 제약을 받으며, AppSec Platform과 Pro 엔진이 별도 기능을 제공한다고 설명합니다. Python 진입점에도 Pro 실행 경로가 따로 있고 core의 규칙 실행에도 모드가 나뉩니다. 이번에 읽은 OSS의 단순 Search 경로에서 확인한 동작을 Pro의 교차 파일 분석이나 모든 보안 제품의 탐지 성능으로 확대할 수 없습니다. README의 개선율 등 제품 수치도 이 리뷰에서 재현하거나 평가하지 않았습니다. (출처: [README의 범위 설명](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/README.md#L49-L55) · [진입점의 엔진 선택](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/console_scripts/entrypoint.py#L189-L265))

‘로컬 스캔’이라는 말도 조심해서 읽어야 합니다. README는 기본적으로 코드를 업로드하지 않는다고 설명하지만, 이것이 모든 설정에서 네트워크 통신이 없다는 뜻은 아닙니다. 규칙 설정을 가져오는 방식, 지표, 버전 확인처럼 스캔 주변 동작이 있습니다. 이번 리뷰는 통신 내역이나 전송 항목을 측정한 개인정보 감사가 아닙니다. (출처: [README의 로컬 분석 설명](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/README.md#L57-L57) · [설정 입력](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/run_scan.py#L1421-L1466) · [지표 처리](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/run_scan.py#L1782-L1791) · [버전 확인 분기](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/src/semgrep/commands/scan.py#L1268-L1274))

라이선스는 엔진과 규칙의 출처를 나눠 확인해야 합니다. 이 엔진 저장소의 루트 `LICENSE`는 GNU LGPL v2.1 본문이며, Python 패키지 선언은 `LGPL-2.1-or-later`입니다. 외부 Registry에서 가져오는 규칙이나 Pro 제품까지 이 선언 하나로 같은 이용 조건이라고 추정해서는 안 됩니다. 이번 고정 대상에는 외부 규칙 집합과 독점 엔진의 이용 조건 검토가 포함되어 있지 않습니다. (출처: [루트 LICENSE](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/LICENSE#L1-L12) · [패키지 라이선스 선언](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/cli/pyproject.toml#L23-L24) · [README의 제품·Registry 구분](https://github.com/semgrep/semgrep/blob/f769b01a94fbe8cb4f71bc71a6590f37c0596b0a/README.md#L122-L159))

## 마치며

Semgrep에서 배울 만한 부분은 코드처럼 생긴 패턴 자체와, 그 패턴을 실제 분석으로 옮기는 층의 분리입니다. Python은 규칙과 검사 대상을 조율하고, OCaml core는 언어에 맞는 구조를 읽고 패턴과 비교합니다. 메타변수 환경은 패턴 안의 관계를 기억하며, 결과에는 다시 코드 위치와 규칙 식별자가 붙습니다. 사용자가 보는 최종 결과는 그 뒤의 무시 정책과 출력 과정을 거칩니다.

그래서 이 도구를 이해할 때는 검색식뿐 아니라 **어떤 파일에 어떤 규칙을 적용했고, 무엇을 끝까지 검사했으며, 어떤 결과를 표시했는가**를 함께 봐야 합니다. 이 네 질문이 있어야 발견한 코드와 검사하지 못한 코드를 혼동하지 않을 수 있습니다.

### 이 글에서 다루지 못한 부분

언어별 파서·이름 해석의 전체 구현, Taint 데이터 흐름 분석, 상수 전파와 패턴 공식의 모든 연산, prefilter 최적화, 병렬 실행·PyroCaml의 상세 동작, SCA·Secrets·MCP·클라우드 연동, 독점 Pro 엔진은 전수 분석하지 않았습니다. 실행 성능, 탐지 정확도와 실제 보안 효과도 측정하지 않았습니다. 새 OCaml CLI의 전환 과정은 기본 scan의 폴백 경계를 확인한 범위로 한정했습니다.
