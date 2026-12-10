---
name: prompt-kit
description: Ready-made What/How/Result instruction templates for telling Devin how to do dev work — bug fix, feature, refactor, research, deploy, review. For prompts that produce documents (Slack messages, postmortems, decision memos), use /prompt-library instead.
argument-hint: "<task type: bug|feature|refactor|research|deploy|review>"
triggers:
  - user
  - model
---

Fill in the template for the task type the user named (or infer it), then send it as the prompt. These templates encode the power-user What/How/Result structure — do not strip the Result section.

## bug — 버그 수정

```
What: <증상 — 무엇이 틀어졌는지, 재현 방법>
How: 근본 원인을 먼저 찾고 고친다. 증상만 가리는 패치는 금지. 관련 테스트가 있으면 함께 고친다.
Result: <재현 명령이 이제 통과함 + 관련 테스트/빌드 통과>
```

## feature — 기능 추가

```
What: <추가할 기능 한 문장>
How: 기존 패턴·컨벤션을 따른다. 스펙이 모호하면 plan 모드에서 먼저 범위를 합의한다.
Result: <테스트 추가 + 전체 테스트/빌드 통과 + 동작 확인 방법>
```

## refactor — 리팩터링

```
What: <무엇을, 왜 단순화/개선하는지>
How: 동작 변경 금지. 리팩터와 기능 변경을 한 커밋/세션에 섞지 않는다.
Result: <기존 테스트 전부 통과 + diff가 구조만 바꿈>
```

## research — 조사·리서치

```
What: <무엇을 알아내야 하는지>
How: 공식 문서 1차 출처 우선. 로컬 캐시·메모리는 단서로만 쓰고 현재 공식 페이지로 재확인. 관찰/추론/미확인을 구분해 보고.
Result: <출처 URL·확인 날짜가 붙은 결론 + 불확실한 부분 명시>
```

## deploy — 배포

```
What: <무엇을 어디에 배포하는지>
How: 비공개·민감 콘텐츠는 보호 설정(인증/SSO)을 먼저 확인하고, 배포 후 비로그인 접근이 차단되는지 검증한다.
Result: <배포 URL + 보호 상태 확인 결과 + 검증 명령 출력>
```

## review — 검토·감사

```
What: <검토 대상과 관점>
How: 실제 파일·명령으로 확인한다. 추정으로 지적하지 않는다. 발견 사항은 severity와 근거 위치를 붙인다.
Result: <발견 목록 (없으면 "없음" 명시) + 확인한 범위>
```

## 규칙

- 템플릿의 `<>` 부분만 채운다. 사용자가 이미 What/How/Result를 줬으면 템플릿을 쓰지 말고 그대로 실행한다.
- Result에 검증 수단이 없는 작업이면, 가장 작은 검증 방법을 먼저 제안하고 승인받는다.
- 큰 작업이면 `/task-slice`로 먼저 쪼갠 뒤 각 slice에 템플릿을 적용한다.
