# Tool terminology audit — official vs internal (2026-12-11)

Rule: use the vendor's official English term in code, configs, and external writing. Korean glosses are fine in conversation but must not replace the official name. Internal coinages (슬롯, 위험판, 루틴, 금고) stay inside ops docs and are always glossed on first use.

## Product names (official EN / official KO)

| Internal usage | Official EN | Official KO | Notes |
|---|---|---|---|
| 데빈 / Devin CLI | **Devin** (CLI: `devin`) | 데빈 | Cognition. Session = "session", not "대화". |
| 수파베이스 | **Supabase** | 수파베이스 | Features: Auth, Postgres, Edge Functions, Realtime, Storage, Vault. "schema is your API". |
| 어사이드 / Aside | **Aside** | 어사이드 | Browser agent + Tasks + CLI (`aside exec`). Permission modes: Guard / Ask first. |
| 그록 / Grok | **Grok** | 그록 | xAI. Coding surface: **Grok Build** (formerly Cursor desktop, renamed 2026-11-30). Bot surface: **Grok Bot**. |
| 그록 봇 | **Grok Bot** | 그록 봇 | Job-based agent, not chat. |
| 코덱스 / Codex | **Codex** (OpenAI) | 코덱스 | CLI/agent; config file is `AGENTS.md`. Plan file pattern (Embiricos): `Plans.md` / `sdk_plan.md`. |
| GLM / 지엠엘 | **GLM** / **GLM Coding Plan** | GLM / GLM 코딩 플랜 | Zhipu/Z.AI. Harness: `npx @z_ai/coding-helper`. Durable rules: `CLAUDE.md`/`AGENTS.md`. |
| 깃랩 / Gitlab | **GitLab** | 깃랩 | Flow: issue → MR → green pipeline → risk review → merge. MR = merge request (never "PR" for GitLab). |
| 깃허브 / Github | **GitHub** | 깃허브 | Flow: branch → PR → review → merge → delete branch. PR = pull request. |
| 노션 / Notion | **Notion** | 노션 | Surfaces: Notion Agent (one-off), Skill (repeat), Instructions (always-on), Custom Agent (scheduled/triggered), Autofill. Database = 데이터베이스. |
| 커서 / Cursor | **Cursor** | 커서 | Plan mode (`Shift+Tab`), Rules, Composer/Tab. |
| 리플릿 / Replit | **Replit** | 리플릿 | Replit Agent; `/plan`, Checkpoints, Preview. |

## Internal coinages — keep internal, gloss on first use

| Internal term | Meaning | First-use gloss |
|---|---|---|
| 슬롯 | Coupang 대행사 광고 슬롯 | "대행사(비상마케팅) 광고 슬롯" |
| 위험판 | 행사 결정 리스크 대시보드 | "행사 위험판(risk board)" |
| 행사판 | 행사 관리 화면 | "행사판(event board)" |
| 루틴 | Aside scheduled task | "Aside 루틴(routine)" |
| 금고 | Aside Vault credential store | "Aside Vault(금고)" |
| 장부 | payment/ops ledger | "장부(ledger)" |

## Corrections to apply

- GitLab merge requests are **MR**, not PR — our `/ship` skill says "pull request" generically; when the remote is GitLab, say MR.
- Notion "database" is officially **database** (한국어 문서: 데이터베이스) — not "DB" or "베이스".
- Supabase secret vs publishable keys: official terms are **secret key** (server-only) and **publishable key** (browser-safe, formerly "anon key").
- Devin permission modes are official: `/smart`, `/normal`, `/bypass` — keep slash-command form.
- Cursor desktop was renamed **Grok Build** (2026-11-30) — "Cursor desktop" is stale; the editor remains Cursor.
