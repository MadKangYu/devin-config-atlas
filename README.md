# devin-config-atlas

강유 맥의 AI 에이전트(Devin CLI · Codex) 설정과 오케스트레이션을 시각화한 아틀라스.
2026-12-10 세션에서 조사 → 구축 → 시각화 → 배포까지 진행한 결과물.

- 라이브 뷰어(보호됨): https://devin-config-site.vercel.app
- 다이어그램 원본: `diagrams/*.html` (archify 생성, 단일 파일·오프라인 열람 가능)

## Devin CLI — 3개의 서랍

Devin 세션은 세 종류의 설정을 서로 다른 방식으로 읽는다.

```mermaid
flowchart TB
  K(["강유"]) -->|요청·승인| D["Devin 세션"]

  subgraph R["① 설명서 — 매번 자동 로드"]
    R1["~/.config/devin/AGENTS.md"]
    R2["~/AGENTS.md · ~/.claude/CLAUDE.md (자동 합류)"]
    R3["프로젝트 AGENTS.md + .devin/"]
  end

  subgraph S["② 요령서 — 필요할 때만"]
    S1["~/.config/devin/skills (31개+)"]
    S2["~/.agents/skills — 다른 AI와 공유"]
    S3[".devin/skills — repo 전용"]
  end

  subgraph C["③ 설정·연결"]
    C1["config.json — 모델·권한·훅"]
    C2["hooks — 9개 시점에 orca 스크립트"]
    C3["MCP 서버 — GitHub·Slack·Figma·Supabase"]
  end

  D -->|매번 읽음| R
  D -.->|필요할 때 꺼내 읽음| S
  C1 -->|모델·권한 결정| D
  D -->|9개 시점에 신호| C2
  C2 -.->|결과 → 컨텍스트| D
  D -.->|도구 호출| C3
```

**왜 이렇게 나눴나**: 설명서는 매 세션 읽히므로 짧게 유지하고, 자세한 절차는 스킬(SKILL.md)로 분리해 필요할 때만 로드한다. 이는 docs.devin.ai의 공식 권장 패턴.

## Codex 오케스트레이션 — Desktop · CLI · Herdr · MCP · Supabase

여러 Codex 표면이 `~/.codex/config.toml`의 MCP 서버 목록을 공유하며 협업한다.

```mermaid
flowchart LR
  K(["강유"]) -->|작업 지시·승인| DT["Codex Desktop<br/>GUI 작업 표면"]
  K -.->|터미널·pane 조작| H["Herdr<br/>workspace·tab·pane 격자"]
  H -->|에이전트 시작·상태 감시| CL["Codex CLI<br/>pane 안의 코딩 에이전트"]
  CL -->|MCP tool call| M["Codex MCP 서버들<br/>~20개"]
  DT -.->|같은 MCP 공유| M
  M -->|supabase MCP| SB[("Supabase<br/>Postgres + Auth + API")]
  M -.->|github·slack·figma…| O["기타 외부 서비스"]
  SB -.->|쿼리 결과 → 작업 반영| CL
```

**Supabase 연동 장면**: pane 안의 codex 에이전트가 supabase MCP로 DB를 조회·변경하고, 결과가 코드·리포트·마이그레이션에 반영된다. config.toml의 supabase 서버는 `writes` 승인 모드.

## 세션 진행 타임라인 (2026-12-10)

```mermaid
flowchart LR
  A["① 조사<br/>공식 문서 best-practices·스킬 스펙"] --> B["② 구축<br/>AGENTS.md + 스킬 3개"]
  B --> C["③ 시각화<br/>archify 다이어그램 4종"]
  C --> D["④ 배포<br/>Vercel · ssoProtection=all"]
  D --> E["⑤ GitHub 정리<br/>이 리포 + Mermaid"]
```

## 디렉터리

| 경로 | 내용 |
|---|---|
| `diagrams/devin-config-simple.html` | 초보자용 3서랍 구조 (추천) |
| `diagrams/devin-config-detail.html` | 파일 경로 중심 기술 상세 |
| `diagrams/orchestration.html` | Codex 오케스트레이션 장면 |
| `diagrams/session-progress.html` | 오늘 세션 진행 타임라인 |

## 근거와 한계

- Devin 설정 구조는 `~/.config/devin/` 실물과 docs.devin.ai 로컬 번들 문서(`rules.mdx`, `creating-skills.mdx`) 기준.
- Codex MCP 목록은 `~/.codex/config.toml`의 `[mcp_servers.*]` 실측(2026-12-10). 개수는 변동 가능.
- Herdr 상태 모델(idle/working/blocked/done)은 설치된 `herdr` 스킬 문서 기준.
- HTML 다이어그램은 archify 3.3.5로 생성, 브라우저 게이트 통과.
