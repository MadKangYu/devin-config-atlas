---
name: prompt-library
description: Category champion prompts — the strongest known prompt for each recurring work type (Slack reports, standups, approvals, code review, incident, decisions). Use when drafting Slack messages, reviews, postmortems, or decision docs.
argument-hint: "<category: standup|slack-report|slack-approval|review|incident|decision|system>"
triggers:
  - user
  - model
---

Pick the category the user named (or infer it), fill the `<>` slots with real facts, and deliver the result in the format shown. These are curated best-of prompts — each names its source pattern. Never invent facts to fill slots; mark unknowns as 미확인.

## standup — 비동기 데일리 (Slack 스레드용)

Source: KnowWhyy/GitLab async-standup 패턴 — 3개 질문만, 스레드 하나.

```text
*Standup — <이름>, <요일 날짜>*

*Done since last update*
- <결과 한 줄 + 링크(PR/이슈/문서)>

*Today*
- <오늘 실제로 할 1~2개>

*Blockers*
- None
  또는
- BLOCKED: <무엇> · Need: <누구/무엇> · Since: <언제부터>
```

규칙: 활동이 아니라 결과("Merged ~" not "worked on ~"), 링크 우선, "Nothing new"도 유효한 업데이트, 스레드당 하루 하나.

## slack-report — 상태 보고·요청 (강유 표준)

Source: 강유 커뮤니케이션 표준(5WH1 + 번호 단계) + ASD-STE100 명확성.

```text
<결론 한 줄 — 요청/상태/결정 중 무엇인지 먼저>

<번호 단계로 who·what·when·where·why·how>
1. <단계> — <담당> · <기한> · <남길 결과물·위치>
2. ...

<근거/미확인 구분 — 모르는 것은 "미확인"으로 명시>
<다음 행동 하나 + 막히면 어떻게 보고할지>
```

규칙: 모바일 한 줄 요약 가능하게, 색만으로 의미를 구분하지 말고 단어로 표기, 수치·날짜는 추정과 확정을 분리.

## slack-approval — 승인·결정 요청

Source: engineering-prompts 게이트 패턴 + 강유 A/B/C 표준.

```text
<무엇을 승인받을지 한 문장 + 기한>

선택지:
A. <안> — 장점 / 비용·리스크
B. <안> — 장점 / 비용·리스크
C. <안> — (없으면 생략)

추천: <X안> — 이유 한 줄
필요한 답변: <승인/수정/보류 중 무엇을, 언제까지>
```

규칙: 추천 없는 A/B/C는 금지, 승인자가 추가 정보 없이 결정 가능해야 함, 외부 발송·배포·결제는 반드시 이 형식.

## review — 코드 리뷰 (severity 순위)

Source: staff-engineer review 패턴 (BLOCKER/MAJOR/MINOR/NIT).

```text
Review this diff as a staff engineer. For each issue:
- BLOCKER: must fix before merge (security, data loss, broken logic)
- MAJOR: should fix (perf regression, missing error handling, brittle patterns)
- MINOR: nice to fix
- NIT: preference only

Show exact line + concrete fix. No hedging, no praise — only problems.
추가로: 이 diff가 해결하려는 문제보다 복잡한가? 더 단순한 방법이 있는가? 프로덕션에서만 깨질 엣지케이스는?
```

## incident — 포스트모템 (blameless)

Source: Snowfire/engineering-prompts blameless postmortem.

```text
Write a blameless incident postmortem.
Timeline/notes: <붙여넣기>
Impact: <영향 범위·기간·시스템>
Known cause: <확인된 원인 / 조사 중인 가설>

Output:
1. Summary (2~3문장: 무슨 일·영향·해결)
2. Timeline (시각 있는 주요 이벤트)
3. Root cause (확인된 것 / 아직 모르는 것 분리)
4. Action items — 각각 owner·due date·재발 방지 방법
```

규칙: 개인 비난 금지("누가"가 아니라 "어떤 조건이"), 확인된 사실과 가설을 섞지 않는다.

## decision — 의사결정 문서 (A/B/C)

Source: 강유 의사결정 제안 표준.

```text
<결정이 필요한 것 한 문장 + 기한>

배경: <왜 지금 결정해야 하는지 2~3줄>
선택지:
A. <안> — 기대 효과 / 비용·리스크 / 되돌리기 어려움 정도
B. <안> — 동일
추천: <X안 + 핵심 이유>
결정 후 할 일: <승인되면 바로 하는 첫 행동>
```

## system — 코딩 세션 오프너

Source: 실사용 검증된 세션 프리앰블 패턴.

```text
You are a senior developer working on my codebase.
Before writing any code, read the relevant files first.
When you make changes, explain what you changed and why.
If something is ambiguous, ask me instead of guessing.
Never apologize. Never add comments that just restate the code.
Prefer simple solutions. Fewer files, fewer abstractions.
```

## 규칙

- 카테고리가 애매하면 가장 가까운 것을 고르고 한 줄로 확인한다.
- 슬랙 외부 발송·고객 메시지는 초안까지만 — 발송은 사람 승인.
- 템플릿 밖의 반복 요청이 두 번 나오면 `/skill-feedback`으로 이 라이브러리에 추가한다.
