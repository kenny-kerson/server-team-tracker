# Server Team Tracker

서버개발팀(40명) 2026년 프로젝트·M/M 관리 저장소.

> 🚧 **현재 단계: 초기 셋업** — 모든 운영 파일이 *샘플 데이터* 로 채워져 있음.
> 👉 **즉시 시행 ToDo**: [`KICKOFF.md`](./KICKOFF.md) 의 3단계 체크리스트 우선. 상세 절차는 [`_rules/transition.md`](./_rules/transition.md).
> 샘플 항목:
> - `SAMPLE_DASHBOARD_2026-05-2w.md` (현재 주차 스냅샷)
> - `projects/sample_payment-refactor.md` (in-progress)
> - `projects/done/2026-02/sample_notification.md` (done — 종료된 샘플)
> - `standings/sample_standing-2026-05.md` + `standings/_action_items.md` (샘플 AI 3건)
> - `incidents/2026-{02,05}/sample_*` + `incidents/_stats.md` (샘플 incident 2건)
> - `_rules/team.md` (샘플 17명 → 실 40명, sub-org-lead 2명 포함)
> - `_rules/domains.md` (샘플 enum 8개)

## 무엇을 관리하는가

- **프로젝트별 월간 투입 M/M** (과거: 실투입 / 미래: 현 시점 예상치)
- **팀 전체 월별 부하율** (Capacity vs Demand)
- **멤버별 가동·유휴 현황** (팀 명단 ↔ 프로젝트 members 매핑)
- **스탠딩 회의 기록·Action Item** (Tech Manager ↔ sub-org-lead 일별 기록, AI cross-file 집계)
- **장애기록·통계** (장애 발생 시 post-mortem 기록, 월별·레벨별·도메인별 통계 집계)
- **변경 이력** — git으로 모든 수정 추적

## 운영 환경

- **저장소**: GitLab — 변경 이력·MR 리뷰·시각화 모두 GitLab UI 기반
- **렌더링**: GitLab Flavored Markdown + Mermaid v10
- **Mermaid 호환 다이어그램**: `flowchart`·`sequence`·`gantt`·`gitGraph`·`ER`·`mindmap` 등 v10 표준 유형
- ⚠️ `xychart-beta` 등 베타·v11+ 기능은 GitLab 환경에 따라 렌더 실패 가능 — 시각화 추가 시 GitLab 에서 먼저 검증
- **공유 대상**: 서버개발팀 내부 40명 + 상위 조직장 (상위 조직장에는 `REPORT_TEMPLATE.md` 기반 월간 보고만 별도 전달)

## 디렉터리 구조

```
server-team-tracker/
├── README.md                              ← 이 문서 — 인간 운영자 진입점
├── CLAUDE.md                              ← **AI agent 진입점** (자동 로드)
├── AGENTS.md                              ← Codex·Cursor 등 타 agent 용 CLAUDE.md redirect
├── KICKOFF.md                             ← 실 운영 시작 즉시 ToDo (초기 셋업 단계에서만 존재)
├── SAMPLE_DASHBOARD_<YYYY-MM-Nw>.md       ← 현재 주차 대시보드 (매주 갱신, root 에 1개만)
├── (SAMPLE_)REPORT_<YYYY-MM-Nw>.md        ← 현재 주차 리포트 (생성 시점부터, root 에 1개만)
├── REPORT_TEMPLATE.md                     ← 리포트 템플릿 (주차 suffix 없음)
│
├── projects/inbox/                                 ← status: planned
├── projects/                              ← status: in-progress (활성)
│   ├── _TEMPLATE.md
│   └── <id>.md
├── projects/pending/<YYYY-MM>/                     ← status: on-hold (펜딩 시작월)
├── projects/done/<YYYY-MM>/                        ← status: done (종료월)
├── projects/drop/<YYYY-MM>/                        ← status: cancelled (취소월)
│
├── dashboards/<YYYY-MM>/                   ← 과거 주차 대시보드 아카이브
├── reports/<YYYY-MM>/                      ← 과거 주차 리포트 아카이브
│
├── standings/                              ← Tech Manager ↔ sub-org-lead 스탠딩 기록
│   ├── _TEMPLATE.md                        ← 월별 standing 파일 템플릿
│   ├── _action_items.md                    ← 미해결 Action Item cross-file 집계
│   └── (sample_)standing-<YYYY-MM>.md      ← 월별 1파일, 일별 섹션
│
├── incidents/                              ← 장애 post-mortem (한글 장애명 허용)
│   ├── _TEMPLATE.md                        ← incident 파일 템플릿
│   ├── _stats.md                           ← 월별·레벨별·도메인별 통계 집계
│   └── <YYYY-MM>/                          ← 발생월 별 폴더
│       └── (sample_)<LEVEL>-<장애명>-<YYYYMMDD>.md
│
└── _rules/
    ├── conventions.md     ← 작성 규칙·M/M 산정·frontmatter 필드·status 폴더 매핑·파일명 규칙
    ├── decisions.md       ← 설계 결정 사유 (ADR) — 신규 참여자·AI agent 필독
    ├── domains.md         ← 도메인 enum 목록
    ├── team.md            ← 팀원 명단 (이름 사전)
    ├── transition.md      ← 샘플 → 실데이터 전환 절차 (5단계)
    └── roadmap.md         ← tracker 개선 로드맵 (자동화·CI 등)
```

## 작업 흐름

### 신규 프로젝트 추가
1. `projects/_TEMPLATE.md` 를 복사해 **status 에 맞는 폴더** 에 `<id>.md` 생성
   - 진행 중이면 `projects/<id>.md`
   - 진행 예정이면 `projects/inbox/<id>.md`
2. frontmatter (`domain`·`owner`·`members`·`status` 포함) 와 본문 채움
   - `domain`: [`_rules/domains.md`](./_rules/domains.md) enum 값
   - `owner`·`members`: [`_rules/team.md`](./_rules/team.md) 영문 alias 와 일치
   - `status`: 폴더 위치와 동기 (`projects/` ↔ `in-progress`, `projects/inbox/` ↔ `planned`)
3. 현재 주차 대시보드의 §1·§2·§3·§5 에 신규 행 반영
4. MR 생성 → 리뷰 → merge

### 주차별 대시보드·리포트 갱신
1. 현 주차(`YYYY-MM-Nw`) 계산 (ISO 8601, `_rules/conventions.md` 참조)
2. root 의 기존 파일명이 이전 주차이면:
   - 기존 파일을 `dashboards/<YYYY-MM>/` 또는 `reports/<YYYY-MM>/` 로 `git mv`
   - 새 파일을 root 에 생성 (이전 파일 복사 후 갱신)
3. §1 매트릭스·§2 부하·§3 멤버 가동 매트릭스·§5 인덱스를 현 시점 데이터로 갱신
4. MR 제목: `chore: 2026-MM-Nw dashboard snapshot` / `chore: 2026-MM-Nw report snapshot`

### 프로젝트 변경 (M/M 증감, 일정 변경, members 교체)
1. 해당 프로젝트 .md 만 수정 (폴더 위치는 그대로)
2. 본문 "변경 이력" 표에 사유 1줄 추가 (members 교체 시 `+신규`/`-제외` 명시)
3. 현재 주차 대시보드 영향 셀 갱신
4. MR 제목: `update: <project-id> - <변경 요약>`

### 프로젝트 상태 전환 (status 변경 시 = 폴더 이동 동반)
1. frontmatter `status` 변경
2. **파일을 새 폴더로 `git mv`** (status ↔ 폴더 매핑은 `_rules/conventions.md`)
   - 예: `in-progress` → `done`: `git mv projects/<id>.md projects/done/<종료 YYYY-MM>/<id>.md`
3. 본문 변경 이력 표: `status: <from> → <to>, 파일 위치 <폴더A> → <폴더B>` + 사유
4. 현재 주차 대시보드 §5 인덱스 행을 해당 상태 섹션으로 이동
5. MR 제목: `update: <id> - status <from> → <to>`

### 팀 명단 변경 (입사·이동·퇴사·도메인 변경·sub-org-lead 변경)
1. `_rules/team.md` 의 명단·도메인·role 갱신
2. 영향받는 모든 폴더(`projects/`·`projects/inbox/`·`projects/pending/*/`·`projects/done/*/`·`projects/drop/*/`) 의 `members` 도 함께 수정 (퇴사·이동 시)
3. sub-org-lead 변경 시: `standings/_TEMPLATE.md` participants + 향후 standing 파일 참석자 섹션도 동기
4. 현재 주차 대시보드 §3 멤버 가동 매트릭스·도메인별 인원 분포 재계산
5. MR 제목: `team: +<신규>` / `team: -<퇴사>` / `team: <이름> 도메인 변경` / `team: <이름> role 변경`

### 일별 스탠딩 기록 (Tech Manager ↔ sub-org-lead)
1. 당월 standing 파일(`standings/standing-<YYYY-MM>.md`)에 `## YYYY-MM-DD (요일)` 일별 섹션 추가
2. 4개 sub-section 작성: `kenny.k → finn, emmett 공유`·`finn → kenny.k 공유`·`emmett → kenny.k 공유`·`이슈`
3. 도출 AI 가 있으면: 동 일자 섹션 `Action Items` 표 + `standings/_action_items.md` 집계 *동시* 추가
4. 기존 AI 진척이 있으면: `Action Items 진척` 표 + 집계 행 상태 갱신
5. AI 종료(done/cancelled) 시: 원본 standing 파일에 상태·종료일 보존 + 집계 파일에서 행 제거
6. MR 제목: `standing: <YYYY-MM-DD> 기록` / `standing: AI-<YYYY-MM-NN> 종료` 등 (자세한 룰은 `_rules/conventions.md` 의 "스탠딩 회의 기록 운영 규칙")

### 월별 신규 standing 파일 생성 (매월 1일)
1. `standings/_TEMPLATE.md` 를 복사 → `standings/standing-<YYYY-MM>.md` (샘플 단계는 `sample_` prefix)
2. frontmatter `month`·`participants` 채움
3. MR 제목: `standing: <YYYY-MM> 월별 파일 생성`

### 장애기록 (incident) 등록
1. `incidents/_TEMPLATE.md` 복사 → `incidents/<발생 YYYY-MM>/<LEVEL>-<장애명>-<YYYYMMDD>.md` (샘플 단계는 `sample_` prefix)
2. frontmatter 필수 메타 채움 (`level`·`emergency_deploy`·`occurred_at`·`detected_at`·`resolved_at`·`incident_commander`·`wiki_url`)
3. 본문 4섹션 작성: `# 장애명`·`## 개요`·`## 상세 내용`(wiki 링크만)·`## 재발방지대책`(표)
4. `incidents/_stats.md` §1 월별 표 + §5 인덱스에 행 추가, §2·§3·§4 비중 재계산
5. MR 제목: `incident: <LEVEL> <장애명> <YYYY-MM-DD>`

### 장애 재발방지대책 진척 갱신
1. 해당 incident 파일의 `## 재발방지대책` 표에서 상태 변경 (open → in-progress → done)
2. `_stats.md` 영향 없음 (대책 진척은 통계와 무관)
3. MR 제목: `incident: update <장애명> - 재발방지 진척`

## 두 대시보드 페이지의 분리 의도

| 파일 | 독자 | 핵심 표현 |
|------|------|----------|
| `(SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md` | 서버개발팀 내부 40명 + 리더 | 매트릭스·부하율·멤버 가동 (**정량 중심**) |
| `(SAMPLE_)REPORT_<YYYY-MM-Nw>.md` (템플릿: `REPORT_TEMPLATE.md`) | 상위 조직장 | Gantt·진척·리스크·요청사항 (**시각·요약 중심**) |

같은 frontmatter 데이터를 기반으로 하지만 *대상 독자에 맞춘 표현* 이 달라 페이지를 분리. 두 파일 통합은 의도적으로 폐기됐음 (`_rules/decisions.md` ADR-011 참조). 둘 다 **주차별 스냅샷**으로 운영 (ADR-014) — root 에 최신 1개, 이전 주차는 `dashboards/`·`reports/` 아카이브. 자동집계(`_rules/roadmap.md` 보류 ①) 도입 시 한 소스에서 두 출력 자동 생성됨.

## 컨벤션

- 자세한 작성 규칙은 [_rules/conventions.md](./_rules/conventions.md) 참조
- 설계 결정 사유는 [_rules/decisions.md](./_rules/decisions.md) 참조
- 프로젝트 ID는 `kebab-case` (예: `payment-refactor`)
- M/M 표기는 소수점 1자리 (예: `3.5`)
- 미정·미투입은 `-` 로 표기 (빈칸 금지)
- 이름은 영문 alias (예: `kenny.k`)

## 향후 개선 계획

본 tracker 자체의 자동화·CI 검증 등 미도입 항목은 [_rules/roadmap.md](./_rules/roadmap.md) 참조.

## AI agent 협업 시

본 저장소에서 AI agent 와 작업할 때는 **[`CLAUDE.md`](./CLAUDE.md) 가 진입점**. Claude Code 는 자동 로드되며, 타 agent(Codex·Cursor 등) 는 [`AGENTS.md`](./AGENTS.md) → `CLAUDE.md` 순서로 안내.

`CLAUDE.md` 에 다음이 모두 정리돼 있음:
- 작업 전 읽기 순서 (_rules/decisions → conventions → transition)
- 자동 결정 금지 영역 (domains·team·Capacity 등)
- 과거 폐기된 안 (재도입 금지 — ADR-003·004·005·006·011)
- 정합성 동시 갱신 트리거 표
- 막힐 때 진단 순서

본 README 의 운영자용 워크플로우와 `CLAUDE.md` 의 agent 가드레일은 **상호 보완** 관계 — 한쪽만 읽고 시작하지 말 것.
