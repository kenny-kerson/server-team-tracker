# AI Agent 작업 가이드

> **STOP.** 이 파일을 끝까지 읽기 전에 어떤 변경도 시작하지 말 것. (3~5분 소요)
> 본 저장소는 다른 PC·다른 세션의 AI agent 가 컨텍스트 단절 후에도 *원 세션의 의도대로* 작업을 이어가도록 설계됐다. 이 파일이 그 진입점이자 가드레일.

## 1. 이 저장소는 무엇인가

서버개발팀(40명) Tech Manager 가 GitLab 에서 운영하는 **2026년 프로젝트·M/M·유휴 리소스 트래커**. 구글시트 대체. Markdown + git 기반.

**현재 단계**: 🚧 초기 셋업 — 모든 운영 파일이 *샘플 데이터* 로 채워져 있음. 실 운영 즉시 ToDo 는 [`KICKOFF.md`](./KICKOFF.md) 의 3단계 체크리스트, 상세 절차는 [`_rules/transition.md`](./_rules/transition.md) 의 5단계.

### 파일 배치 (한눈에)

```
root/                                            ← 최신 대시보드·리포트 1개씩만 (주차 파일명)
  ├ (SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md           ← 현재 주차 대시보드
  ├ (SAMPLE_)REPORT_<YYYY-MM-Nw>.md              ← 현재 주차 리포트 (있을 때)
  ├ REPORT_TEMPLATE.md                           ← 리포트 템플릿 (주차 suffix 없음)
projects/inbox/        ← planned (예정)
projects/     ← in-progress (활성)
projects/pending/<YYYY-MM>/   ← on-hold (펜딩 시작월)
projects/done/<YYYY-MM>/      ← done (종료월)
projects/drop/<YYYY-MM>/      ← cancelled (취소월)
dashboards/<YYYY-MM>/ ← 과거 주차 대시보드 아카이브
reports/<YYYY-MM>/    ← 과거 주차 리포트 아카이브
standings/    ← Tech Manager ↔ sub-org-lead 스탠딩 기록 (월별 1파일 + AI 집계)
incidents/<YYYY-MM>/  ← 장애 post-mortem (한글 장애명 허용) + `_stats.md` 통계
_rules/        ← vocabulary·컨벤션·ADR·로드맵·전환 가이드
```

## 2. 작업 전 필수 읽기 순서

| # | 파일 | 왜 |
|---|------|-----|
| 1 | [README.md](./README.md) | 디렉터리·워크플로우·운영 환경·현재 단계 |
| 2 | [_rules/decisions.md](./_rules/decisions.md) | **20개 ADR** — 왜 이렇게 설계됐는지·폐기된 안·재도입 금지 항목 |
| 3 | [_rules/conventions.md](./_rules/conventions.md) | frontmatter 필드·본문 구조·M/M 산정·MR 컨벤션 |
| 4 | [_rules/transition.md](./_rules/transition.md) | 샘플→실데이터 전환 절차 (현재 단계 이해) |
| 5+ | 작업 영역별 | [_rules/domains.md](./_rules/domains.md)·[_rules/team.md](./_rules/team.md)·[_rules/roadmap.md](./_rules/roadmap.md) |

순서대로 읽지 않으면 *재도입 금지* 항목 (§3) 을 놓쳐 잘못된 "개선" 시도가 발생함. 적어도 §2~4 는 작업 전 반드시.

## 3. 절대 하지 말 것 (자동 결정 금지)

### 사용자 명시 승인 없이 변경 금지

- ❌ `_rules/domains.md` enum 추가·삭제 — 도메인 변경은 사업 결정
- ❌ `_rules/team.md` 명단 변경 — 입사·퇴사·이동 사실은 사용자만 안다
- ❌ Capacity 가정 (현재 40명×0.85=34.0) — 부하율 전면 재계산 영향
- ❌ `_rules/` 하위 파일에 `SAMPLE_`/`sample_` prefix 추가 — vocabulary 는 *교체* 되는 것 (ADR-008·010)

### 과거 폐기된 안 재도입 금지

`_rules/decisions.md` 에 *폐기 사유와 함께* 명시됨. 다시 제안하면 사용자가 같은 설명을 반복해야 함.

| ADR | 폐기된 안 | 대신 사용 |
|-----|----------|----------|
| ADR-003 | Plan/Actual 페어 (`{plan: 3.0, actual: 3.2}`) | 단일 값 (시점에 따라 의미 분기) |
| ADR-004 | 분기별 4개 매트릭스 분할 | 12개월 단일 매트릭스 |
| ADR-005 | 월별 members 변동 구조 (`monthly_members`) | 프로젝트 기간 내 고정 |
| ADR-006 | `owner: A스쿼드` 스쿼드명 | 영문 alias 1명 |
| ADR-011 | 두 대시보드 통합 | 내부용(DASHBOARD)·보고용(REPORT) 분리 |
| ADR-013 | 단일 `projects/` 폴더 + status 필터 | status 별 폴더 분리 (`inbox`/`projects`/`pending`/`done`/`drop`) |
| ADR-014 | 단일 DASHBOARD.md 덮어쓰기 | 주차별 스냅샷 파일 + `dashboards/`·`reports/` 아카이브 |
| ADR-015 | 일자 기준 1-7=1w | ISO 8601 (월~일, 첫 목요일 포함 주가 1w) |
| ADR-016 | AI 를 standing 파일에만 두기 / AI 별도 파일들 / 일별 파일 분리 | standings 월별 1파일 + `_action_items.md` cross-file 집계 |
| ADR-018 | `rules/` 일반 폴더명 | `_rules/` (underscore prefix, 가드레일 영역 가시화) |
| ADR-019 | `kenny.k → 상위 조직장 공유` (업 방향) | `kenny.k → finn, emmett 공유` (다운 방향, standing 의 본질에 맞춤) |
| ADR-020 | 장애명 영문 alias / P1·P2 등 SRE 스타일 / 진행상태 필드 | 한글 장애명 (식별 즉각성) + `CRITICAL`/`MAJOR`/`MINOR`/`LOW` enum + post-mortem 만 기록 |

### 표기 규칙

- ❌ 한글 이름 사용 — 영문 alias 만 (ADR-009)
- ❌ frontmatter 빈 셀 또는 무표기 — `0.0` 또는 `-` 명시 (대시보드는 `-`)

## 4. 정합성 동시 갱신 규칙

자동화 미도입 단계. 다음 변경은 **한 MR 안에서 동시** 갱신.

> **대시보드 파일명은 매주 바뀜**: `(SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md` — 아래 표의 "대시보드" 는 root 의 *현재 주차 파일* 을 의미.

| 트리거 | 동시 갱신 대상 |
|--------|---------------|
| 프로젝트 `monthly_mm` 변경 | 대시보드 §1 매트릭스 + §2 부하 표 |
| 프로젝트 `members` 변경 | 대시보드 §3 멤버 매트릭스 + §5 인덱스 |
| 프로젝트 `status` 변경 | (a) frontmatter `status` (b) **파일 위치 폴더 이동** (c) 대시보드 §5 인덱스 (d) 본문 변경 이력 — **4가지 모두** |
| 프로젝트 기간(`start`/`end`) 변경 | 대시보드 §1·§5 + (해당 시) `REPORT_TEMPLATE.md`/현 주차 REPORT Gantt |
| `_rules/team.md` 명단 변경 | 영향받는 모든 프로젝트의 `members` + 대시보드 §3 |
| `_rules/domains.md` enum 변경 | 영향받는 모든 프로젝트의 `domain` + `_rules/team.md` 주 도메인 |
| 새 주차 진입 (월요일 또는 첫 갱신 시) | 대시보드·리포트 새 파일 생성 (root) + 이전 파일 `dashboards/<YYYY-MM>/`·`reports/<YYYY-MM>/` 로 `git mv` |
| standing 신규 AI 도출 | 해당 standing 파일 + `standings/_action_items.md` 집계 — **둘 다** |
| standing AI 종료 (done/cancelled) | standing 파일 상태·종료일 기록 + `_action_items.md` 행 *제거* |
| sub-org-lead 변경 (`team.md` role) | `team.md` `role` 컬럼 + `standings/_TEMPLATE.md` participants + 향후 standing 파일 참석자 섹션 |
| 신규 incident 등록 | `incidents/<YYYY-MM>/<level>-<장애명>-<YYYYMMDD>.md` 파일 추가 + `incidents/_stats.md` (§1·§5 + 비중 재계산) |
| 기존 incident 의 level·emergency_deploy·domain 수정 | `incidents/_stats.md` 영향 셀 모두 재계산 |

### status ↔ 폴더 매핑 (필수 기억)

| status | 폴더 |
|--------|------|
| `planned` | `projects/inbox/` |
| `in-progress` | `projects/` |
| `on-hold` | `projects/pending/<펜딩시작 YYYY-MM>/` |
| `done` | `projects/done/<종료 YYYY-MM>/` |
| `cancelled` | `projects/drop/<취소 YYYY-MM>/` |

⚠️ **폴더만 옮기고 status 안 바꾸기 / status 만 바꾸고 파일 안 옮기기 둘 다 금지**. MR 리뷰에서 즉시 reject.

정합성 누락 시 MR 리뷰에서 reject 됨 (`_rules/conventions.md` 리뷰 기준).

## 5. 막힐 때 (순서대로)

1. `git log --oneline -- <파일>` — 최근 변경 이력
2. 해당 파일 본문의 **"변경 이력" 표** — 사유 명시되어 있음
3. `_rules/decisions.md` — 관련 ADR 검색
4. 그래도 모르면 **사용자에게 질문** — *추측 금지*

## 6. 핵심 컨벤션 (압축)

상세는 `_rules/conventions.md`. 자주 참조하는 것만:

- **이름**: 영문 alias (예: `kenny.k`)
- **프로젝트 ID**: `kebab-case` 영문 소문자 (예: `payment-refactor`)
- **M/M 표기**: 소수점 1자리 (예: `3.5`)
- **미투입**: frontmatter `0.0`, 대시보드 셀 `-`
- **변경 사유**: *왜* 가 보이게 — "수정함" 같은 동어반복 금지
- **MR prefix**: `add:`/`update:`/`chore:`/`team:`/`refactor:`/`docs:`

## 7. 운영 환경

- **저장소**: GitLab
- **렌더링**: GitLab Flavored Markdown + Mermaid v10
- ⚠️ `xychart-beta` 등 v11+ 기능은 렌더 실패 가능 — GitLab 에서 먼저 검증
- **공유 대상**: 내부 40명 + 상위 조직장(`REPORT_TEMPLATE.md` 만 별도)

---

## 신뢰 순서 (모순 발견 시)

데이터·규칙의 정본:

```
_rules/decisions.md (ADR)  >  _rules/conventions.md  >  _rules/{domains,team}.md  >  README.md  >  운영 산출물(DASHBOARD·projects/*)
```

본 파일(CLAUDE.md)은 *agent 작업 가이드*이며, *진실의 소스* 는 `_rules/`. 본 파일과 `_rules/` 가 충돌하면 `_rules/` 가 우선이고, 본 파일을 갱신해야 함.

## 본 파일·AGENTS.md 변경 규칙

- 본 파일은 `AGENTS.md` 와 함께 agent 진입점 — 가드레일 약화는 사용자 명시 승인 필요
- `AGENTS.md` 는 본 파일에 대한 redirect — 내용 분기 방지를 위해 짧게 유지
