# devin-config-atlas

강유 맥의 AI 에이전트(Devin CLI · Codex) 설정과 오케스트레이션을 시각화한 아틀라스.
2026-12-10 세션에서 조사 → 구축 → 시각화 → 배포 → GitHub 정리까지 진행한 결과물.

- 라이브 뷰어(보호됨): https://devin-config-site.vercel.app
- 다이어그램 원본: `site/diagrams/*.html` (archify 생성, 단일 파일·오프라인 열람 가능)

## 1. Devin CLI — 3개의 서랍 (초보자용)

Devin 세션은 세 종류의 설정을 서로 다른 방식으로 읽는다.
설명서는 매번 자동, 요령서는 필요할 때만, 설정·연결은 세션의 성격과 손발을 결정한다.

![Devin CLI 3서랍 구조](assets/devin-config-simple.svg)

**왜 이렇게 나눴나**: 설명서는 매 세션 읽히므로 짧게 유지하고, 자세한 절차는 스킬(SKILL.md)로 분리해 필요할 때만 로드한다. docs.devin.ai 공식 권장 패턴.

## 2. Devin CLI 설정 아키텍처 (기술 상세)

파일 경로·로딩 메커니즘 중심의 상세 버전.

![Devin CLI 설정 아키텍처 상세](assets/devin-config-detail.svg)

## 3. Codex 오케스트레이션 — Desktop · CLI · Herdr · MCP · Supabase

여러 Codex 표면이 `~/.codex/config.toml`의 MCP 서버 목록을 공유하며 협업한다.
Supabase 연동 시: pane 안의 codex 에이전트가 supabase MCP로 DB를 조회·변경하고 결과가 코드·리포트에 반영된다.

![Codex 오케스트레이션](assets/orchestration.svg)

## 4. 세션 진행 타임라인 (2026-12-10)

조사 → 구축 → 시각화 → 배포 → GitHub 정리의 순서.

![세션 진행 타임라인](assets/session-progress.svg)

## 실제 설정 파일 (`devin-config/`)

이번 세션에서 만든 글로벌 설정 원본. 홈 gitignore 대상이라 별도 버전 관리가 필요한 파일들.

| 리포 경로 | 설치 위치 |
|---|---|
| `devin-config/AGENTS.md` | `~/.config/devin/AGENTS.md` |
| `devin-config/skills/<name>/SKILL.md` | `~/.config/devin/skills/<name>/SKILL.md` |

설치:

```bash
cp -r devin-config/AGENTS.md ~/.config/devin/AGENTS.md
cp -r devin-config/skills/* ~/.config/devin/skills/
devin skills list   # 인식 확인
```

## 디렉터리

| 경로 | 내용 |
|---|---|
| `site/diagrams/*.html` | archify 인터랙티브 HTML (다크/라이트 테마·모션) |
| `assets/*.svg` | README 삽입용 정적 SVG (다크 테마) |
| `site/` | GitHub Pages 발행 폴더 — index.html + 다이어그램 |
| `devin-config/` | ~/.config/devin에 설치하는 실제 설정 원본 |

## 근거와 한계

- Devin 설정 구조는 `~/.config/devin/` 실물과 docs.devin.ai 로컬 번들 문서(`rules.mdx`, `creating-skills.mdx`) 기준.
- Codex MCP 목록은 `~/.codex/config.toml`의 `[mcp_servers.*]` 실측(2026-12-10). 개수는 변동 가능.
- Herdr 상태 모델(idle/working/blocked/done)은 설치된 `herdr` 스킬 문서 기준.
- 다이어그램은 archify 3.3.5로 생성, 브라우저 게이트 통과. SVG는 `export-svg.mjs` 다크 테마 변환.
- 시각화 도구 선정 근거: GitHub에서 쓸 수 있는 렌더러 중 Mermaid는 표현력이 약해 제외. archify HTML이 디자인 품질이 가장 높고 SVG export로 README 삽입이 가능해 채택 (`~/Projects/agent-workflow-viz`의 선행 조사와 동일 결론).
