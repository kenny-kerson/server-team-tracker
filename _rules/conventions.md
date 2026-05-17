# 작성 규칙 및 산정 가정

## M/M(Man-Month) 정의

- **1 M/M = 1명이 1개월 풀타임 투입한 작업량**
- 부분 투입은 소수점으로 표기 (예: 한 달의 절반 투입 = `0.5`)
- 한 사람이 여러 프로젝트에 분산 투입되는 경우 각각의 비율 합이 1.0 이하여야 함

## 팀 Capacity 가정

| 항목 | 값 | 비고 |
|------|-----|------|
| 팀 인원 | 40명 | 2026년 기준 |
| 가동률 | 0.85 | 휴가·교육·코드리뷰·온콜·일반 회의 차감분 반영 |
| **월간 가용 M/M** | **34.0** | 40 × 0.85 |

> 가동률 가정이 바뀌면 이 문서에서 한 번에 수정하고 root 의 최신 대시보드 (`(SAMPLE_)DASHBOARD_YYYY-MM-Nw.md`) 의 부하 표를 재계산한다.

### 월별 보정이 필요한 경우

- **설/추석 등 장기 연휴가 낀 달**: 해당 월만 별도 가동률 적용 (예: 2월 0.80, 9월 0.80)
- **신규 입사자**: 입사 첫 달은 0.5로 산정 (온보딩 비용 반영)
- **퇴사 예정자**: 마지막 달은 0.5로 산정

월별 보정값은 root 의 최신 대시보드 (`(SAMPLE_)DASHBOARD_YYYY-MM-Nw.md`) 의 부하 표 주석에 명시.

## 표기 규칙

| 상황 | 표기 | 예시 |
|------|------|------|
| 정상 수치 | 소수점 1자리 | `3.5` |
| 투입 없음 | `-` 또는 `0.0` | frontmatter는 `0.0`, 대시보드 셀은 `-` |
| 과부하 경고 | 행 끝 이모지 | `⚠️` (100% 초과 시) |

### M/M 값의 시점 의미

같은 `monthly_mm` 필드여도 시점에 따라 의미가 다르다:

| 시점 | 의미 | 갱신 주기 |
|------|------|----------|
| 과거 월 (지난 달 이전) | **실투입 M/M** | 월초 정기 갱신 시 확정 |
| 당월 | **현재까지 투입 + 잔여 예상** | 수시 |
| 미래 월 | **현 시점 예상 투입 M/M** | 계획 변경 시마다 |

미래 예상치가 변경되면 본문 "변경 이력"에 사유를 반드시 1줄 남긴다.

## 프로젝트 상태 값 & 폴더 매핑

status 필드와 *파일 위치* 가 **항상 동기화** 돼야 함. 둘 다 사람이 명시적으로 갱신 (이중 소스이지만 git diff 에서 의도가 명확히 보이도록).

| 상태 | 의미 | 폴더 위치 |
|------|------|----------|
| `planned` | 일정 확정 전·예정 | `projects/inbox/<id>.md` |
| `in-progress` | 진행 중 | `projects/<id>.md` |
| `on-hold` | 일시 중단 | `projects/pending/<YYYY-MM>/<id>.md` (`YYYY-MM` = **펜딩 시작월**) |
| `done` | 완료 | `projects/done/<YYYY-MM>/<id>.md` (`YYYY-MM` = **종료월**) |
| `cancelled` | 취소 | `projects/drop/<YYYY-MM>/<id>.md` (`YYYY-MM` = **취소월**) |

### 상태 전환 시 동시 갱신

상태 전환은 다음 3가지를 **한 MR 에서** 함께 수행:
1. frontmatter `status` 값 변경
2. 파일을 새 폴더로 `git mv`
3. 본문 "변경 이력" 표에 *어느 폴더에서 어느 폴더로* + 사유 1줄

> ⚠️ 폴더만 옮기고 status 안 바꾸기 / status 만 바꾸고 파일 안 옮기기 — 둘 다 금지. MR 리뷰에서 reject.

## frontmatter 필드 규칙

### `domain` (필수)

- 값은 [`_rules/domains.md`](./domains.md) 의 enum 중 하나만 허용
- 한 프로젝트가 여러 도메인에 걸치면 *대표 도메인* 1개 선택, 상세는 본문 개요에 기술
- 신규 도메인 필요 시 `_rules/domains.md` 를 먼저 갱신하는 MR을 분리

### `owner` (필수, 1명)

- **실제 실무 리드 개발자 1명**의 이름
- 반드시 `team.md` 명단에 존재하는 이름
- 스쿼드명·팀명·조직명 ❌ → 항상 개인
- 리드 교체 시 본문 "변경 이력"에 사유 1줄 필수

### `members` (필수, 1명 이상)

- **owner 를 포함한** 프로젝트 참여 개발자 전원
- 프로젝트 *기간 내 고정* — 중도 교체 시 본문 변경 이력에 `+신규`/`-제외` 명시
- 멤버 1명도 [`team.md`](./team.md) 명단에 없으면 안 됨
- 유휴 리소스 산출의 기준 → 누락·중복 금지

### `monthly_mm` 와 `members` 의 관계

| 필드 | 의미 | 산출 기준 |
|------|------|----------|
| `monthly_mm` | 월별 총 투입량 | 가동률 가중 합 (예: 4명이 평균 80% 가동 → 3.2) |
| `members` | 참여자 명단 | 0~100% 어느 비율이든 *참여 사실*만 표기 |

따라서 같은 4명이라도 가동률에 따라 M/M은 1.6~4.0 사이로 달라질 수 있다.

### `stakeholders` (선택, 0명 이상)

- 프로젝트의 *외부* 이해관계자 — 요청 조직·연관 팀
- `team.md` 의 개발자가 아닌 **조직·팀명** 으로 기술 (예: `결제팀`, `마케팅팀`, `CRM팀`)
- 누락 가능하나, 외부 의존이 있는 프로젝트는 권장
- 활용: 일정 변경·조율 협의 시 알림 대상 식별

### `goal` (필수, 1줄)

- 프로젝트의 핵심 목표 1줄. 산출물 중심 (예: ✅ "PG 추상화 레이어 도입" / ❌ "결제 시스템 개선")
- 보고용으로 그대로 인용 가능한 표현 — 외부 공개 가능 수준

### `start` / `end` (필수)

- 형식: `YYYY-MM` (월 단위 정밀도)
- `end` 미정 시 값 `TBD`
- 변경 시 본문 "변경 이력" 표에 사유 1줄 필수

### `status` 전환 트리거 & 폴더 이동

| From | To | 트리거 | 폴더 이동 |
|------|-----|--------|----------|
| `planned` | `in-progress` | 첫 commit·MR 발생 또는 PRD/기획 확정 | `projects/inbox/` → `projects/` |
| `in-progress` | `done` | 모든 마일스톤 ✅ 또는 완료 정의 충족 | `projects/` → `projects/done/<종료월 YYYY-MM>/` |
| `in-progress` | `on-hold` | 외부 의존·인력 이슈로 *재개 예정*인 1개월 이상 중단 | `projects/` → `projects/pending/<펜딩 시작월 YYYY-MM>/` |
| `on-hold` | `in-progress` | 보류 사유 해소 | `projects/pending/<...>/` → `projects/` |
| `planned`/`in-progress`/`on-hold` | `cancelled` | 의사결정으로 폐기 | (각 폴더) → `projects/drop/<취소월 YYYY-MM>/` |

상태 전환 시 본문 변경 이력 행 1줄 추가 (폴더 이동도 명시) + 이후 월의 `monthly_mm` 조정.

## 프로젝트 본문 구조 (frontmatter 이후)

| 섹션 | 필수성 | 내용 |
|------|--------|------|
| `## 개요` | 필수 | 프로젝트가 무엇을 해결하는지 2~3줄 |
| `## 주요 마일스톤` | 필수 | 일자·마일스톤·상태(이모지) 표 |
| `## 월별 M/M 요약` | 권장 | frontmatter `monthly_mm` 의 사람 가독 버전 + 비고 |
| `## 변경 이력` | **필수** | M/M·members·일정·status 변경 사유 1줄씩 |
| `## 참고자료` | 권장 | PRD·RFC·관련 MR·위키 링크 |

### 마일스톤 상태 이모지

| 이모지 | 의미 |
|--------|------|
| ✅ | 완료 |
| ⏳ | 진행 중 또는 예정 |
| 🟡 | 지연·주의 |
| ❌ | 취소·실패 |

### 변경 이력 행 형식

| 컬럼 | 형식 | 예시 |
|------|------|------|
| 일자 | `YYYY-MM-DD` | `2026-02-10` |
| 변경 내용 | 무엇을·얼마나 (수치 변화·폴더 이동 명시) | `2026-02 M/M 3.0 → 4.5 (+1.5)` / `status: in-progress → done, 파일 위치 projects/ → projects/done/2026-02/` |
| 사유 | 1줄, 외부 사실·결정 인용 | `결제 게이트웨이사 정책 변경` |
| 작성자 | 영문 alias | `kenny.k` |

사유는 *왜* 가 보이게. "수정함" 같은 동어반복 금지.

## 대시보드·리포트 파일명·아카이브 규칙

### 파일명

- **대시보드**: `DASHBOARD_YYYY-MM-Nw.md` (실데이터) / `SAMPLE_DASHBOARD_YYYY-MM-Nw.md` (샘플)
- **리포트**: `REPORT_YYYY-MM-Nw.md` (실데이터) / `SAMPLE_REPORT_YYYY-MM-Nw.md` (샘플)
- 템플릿(`REPORT_TEMPLATE.md`) 은 주차 suffix 없이 root 에 상시 보존

### `Nw` (주차) 정의

**ISO 8601** — 월요일~일요일이 한 주이며, *해당 월의 첫 목요일을 포함하는 주가 그 월의 1w*.

| 월 | 1w | 2w | 3w | 4w | 5w (해당 시) |
|----|-----|-----|-----|-----|------|
| 2026-05 | Mon 05-04 ~ Sun 05-10 | Mon 05-11 ~ Sun 05-17 | Mon 05-18 ~ Sun 05-24 | Mon 05-25 ~ Sun 05-31 | — |

주차 계산 보조: `date +"%Y-%m-%V"` (ISO 주 번호) — 다만 월별 Nw 는 위 정의 따름.

### 아카이브 동작

- **현재 주차 스냅샷만** root 에 존재 (대시보드·리포트 각 1개)
- 새 주차 진입 시:
  1. 새 파일 `<TYPE>_<YYYY-MM-Nw>.md` 를 root 에 생성 (이전 파일 복사 후 갱신)
  2. 이전 파일을 `dashboards/<YYYY-MM>/` 또는 `reports/<YYYY-MM>/` 로 `git mv`
  3. MR 제목: 대시보드는 `chore: 2026-MM-Nw dashboard snapshot`, 리포트는 `chore: 2026-MM-Nw report snapshot` (각각 분리)

### 갱신 주기

| 산출물 | 주기 | 트리거 |
|--------|------|--------|
| 대시보드 | **주 1회** (주차 초) + 프로젝트 변경 시 수시 | 매주 월요일 또는 주요 변경 발생 시 |
| 리포트 | **주 1회** (대시보드와 동일 주차) | 주차 마감 시점 (목·금 권장) |

> 한 주에 여러 번 갱신이 필요하면 같은 파일을 *수정* (덮어쓰기) — 파일 추가 X.

## 스탠딩 회의 기록 (standings) 운영 규칙

매일 진행되는 Tech Manager ↔ sub-org-lead(`role = sub-org-lead` in `team.md`) 스탠딩 회의 기록.

### 파일·폴더 구조

```
standings/
├── _TEMPLATE.md                  ← 월별 파일 템플릿 (주차 suffix 없음)
├── _action_items.md              ← 미해결 AI cross-file 집계
├── standing-<YYYY-MM>.md         ← 실데이터 월별 기록
└── sample_standing-<YYYY-MM>.md  ← 샘플 데이터 (실데이터 도입 시 제거)
```

월별 1파일. 일별 섹션(`## YYYY-MM-DD (요일)`)으로 구성.

### 일별 섹션 구조 (필수 항목)

| 섹션 | 내용 |
|------|------|
| `### kenny.k → finn, emmett 공유` | Tech Manager 가 sub-org-lead(finn, emmett) 에게 *공유·전달·요청* 할 내용 (다운 방향) |
| `### finn → kenny.k 공유` | finn 이 Tech Manager 에게 공유한 내용 |
| `### emmett → kenny.k 공유` | emmett 이 Tech Manager 에게 공유한 내용 |
| `### 이슈` | watch list — action 까지는 아닌, 인지·논의 필요 항목 |
| `### Action Items (당일 도출)` | 당일 도출된 AI 표 |
| `### Action Items 진척` | 기존 AI 의 진척 업데이트 |

> sub-org-lead 가 늘면 그 인원의 섹션을 *추가*. 빠지면 섹션 *제거* (참석자 frontmatter 도 동기).

### Action Item (AI) 규칙

- **ID 형식**: `AI-<YYYY-MM>-<NN>` — NN 은 해당 월 내 시퀀스 (2자리 zero-padding, 01부터)
- **필수 필드**: 내용 · 소유자(영문 alias) · 마감일(`YYYY-MM-DD`) · 상태(`open`/`in-progress`/`done`/`cancelled`)
- **소유자**: `team.md` 에 존재하는 영문 alias. `kenny.k` 도 owner 가능
- **상태 전환**:
  - 신규 도출: `open` (즉시 `_action_items.md` 집계에도 추가)
  - 작업 시작: `in-progress`
  - 완료: `done` + 종료일 기록 → 본 standing 파일에는 보존, `_action_items.md` 집계에서 *제거*
  - 폐기: `cancelled` + 사유 1줄 → 동일하게 집계에서 제거

### 미수행일 처리

스탠딩이 열리지 않은 날(주말·공휴일·외부 일정 등)은 해당 일자 섹션을 **생략**. 빈 섹션을 만들지 말 것.

### MR 컨벤션 (standing 전용)

| 변경 유형 | 제목 prefix |
|----------|-------------|
| 일별 standing 기록 추가 | `standing: 2026-MM-DD 기록` |
| AI 상태 변경(다수) | `standing: AI 상태 정리 (YYYY-MM)` |
| AI 종료에 따른 집계 제거 | `standing: AI-YYYY-MM-NN 종료` |
| 월별 신규 파일 생성 | `standing: 2026-MM 월별 파일 생성` |

### 정합성 동시 갱신

| 트리거 | 동시 갱신 대상 |
|--------|---------------|
| 신규 AI 도출 | 해당 standing 파일 + `_action_items.md` |
| AI 상태 변경 (open → in-progress) | 위 둘 모두 |
| AI 종료 (done/cancelled) | standing 파일 상태·종료일 기록 + `_action_items.md` 행 *제거* |
| sub-org-lead 변경 (입사·이동) | `team.md` `role` 컬럼 + `_TEMPLATE.md` participants + 향후 standing 파일 참석자 섹션 |

## 장애기록 (incidents) 운영 규칙

장애 발생 시 post-mortem 형식의 기록을 git 으로 추적.

### 파일·폴더 구조

```
incidents/
├── _TEMPLATE.md                                ← incident 파일 템플릿
├── _stats.md                                   ← 월별·레벨별·도메인별 통계 집계
└── <YYYY-MM>/                                  ← 장애 *발생월* 기준
    └── (sample_)<LEVEL>-<장애명>-<YYYYMMDD>.md
```

### 파일명 규칙

- 형식: `<LEVEL>-<장애명>-<YYYYMMDD>.md`
- `LEVEL`: 아래 enum (대문자 그대로)
- `장애명`: **한글 그대로 사용** (예: `결제PG장애`). 다른 파일명 컨벤션과 다른 *예외* — 장애 식별의 즉각성 우선 (ADR-020)
- `YYYYMMDD`: 발생일 (frontmatter `occurred_at` 의 날짜 부분)
- 샘플 단계: `sample_` prefix 추가 (예: `sample_CRITICAL-결제PG장애-20260513.md`)

### 장애레벨 enum

| 레벨 | 의미 |
|------|------|
| `CRITICAL` | 서비스 중단·매출 직접 영향·외부 가시 |
| `MAJOR`    | 주요 기능 장애·다수 사용자 영향, 일시적 회피 가능 |
| `MINOR`    | 일부 기능·소수 사용자 영향, 운영 우회 가능 |
| `LOW`      | 내부 영향만, 사용자 미인지 |

새 레벨 추가는 ADR 로 처리.

### frontmatter 필수 필드

| 필드 | 의미 | 형식 |
|------|------|------|
| `title` | 장애명 (본문 # 헤더와 일치) | 한글 자유 |
| `level` | enum 중 하나 | `CRITICAL`/`MAJOR`/`MINOR`/`LOW` |
| `emergency_deploy` | 긴급배포 발생 여부 | `true` / `false` |
| `domain` | 관련 도메인 (선택, `domains.md` enum) | 한글 |
| `incident_commander` | 책임자 영문 alias (`team.md`) | `kenny.k` 등 |
| `occurred_at` | 발생 일시 | `YYYY-MM-DD HH:MM` |
| `detected_at` | 인지 일시 | 동일 형식 |
| `resolved_at` | 해결 일시 | 동일 형식 |
| `related_project` | 관련 프로젝트 ID (선택) | `projects/` 또는 `done/drop` 의 id |
| `wiki_url` | 상세 분석 위키 URL | 절대 URL |

### 본문 섹션 구조

| 섹션 | 필수성 | 내용 |
|------|--------|------|
| `# <장애명>` | 필수 | frontmatter `title` 과 일치 |
| `## 개요` | 필수 | 2~3줄 — 무엇이·언제·영향 범위 |
| `## 상세 내용` | 필수 | 본문에는 wiki 링크만, 상세는 wiki 에 |
| `## 재발방지대책` | 필수 | 대책·담당·마감·상태 표. 본 파일 내에서만 추적 (cross-file 집계 X) |

### 정합성 동시 갱신

| 트리거 | 동시 갱신 대상 |
|--------|---------------|
| 신규 incident 파일 추가 | `incidents/_stats.md` 의 §1 월별 표 + §5 인덱스 + §2·§3·§4 비중 |
| 기존 incident 의 `level`·`emergency_deploy`·`domain` 수정 | `_stats.md` 의 영향 셀 모두 재계산 |
| 재발방지대책 표의 상태 변경 (open → done 등) | 해당 incident 파일 내에서만 (집계에 영향 없음) |

### 운영 규칙

- incident 파일 **삭제 금지** — 잘못 등록 시 메타 수정 + 본문에 정정 사유 명시
- 한 사건에 여러 도메인 영향 시: 가장 큰 도메인 1개를 `domain` 에 명시, 본문 개요에 상세
- `related_project` 는 incident 가 *특정 프로젝트 작업과 직결* 된 경우만. 일반 운영 장애는 비움

### MR 컨벤션

| 변경 유형 | 제목 prefix |
|----------|-------------|
| 신규 incident 등록 | `incident: <LEVEL> <장애명> <YYYY-MM-DD>` |
| 기존 incident 수정 (재발방지 진척 등) | `incident: update <장애명> - <변경 요약>` |
| _stats.md 만 갱신 (월말 정합성) | `incident: stats 갱신 <YYYY-MM>` |

## 폴더 구조 (status 별)

데이터 파일은 status 에 따라 다음 위치 — `projects/inbox/` → `projects/` → `projects/done/`/`projects/pending/`/`projects/drop/` 흐름:

```
projects/inbox/                    ← planned
projects/                 ← in-progress (활성)
projects/pending/<YYYY-MM>/        ← on-hold (펜딩 시작월)
projects/done/<YYYY-MM>/           ← done (종료월)
projects/drop/<YYYY-MM>/           ← cancelled (취소월)
```

`<YYYY-MM>` 하위 폴더는 *해당 월에 status 가 변경된* 프로젝트 모음. 동월 변경 다수면 같은 폴더에 함께.

## 프로젝트 ID 규칙

- `kebab-case` 영문 소문자
- 짧고 직관적이게 (`payment-refactor` O, `prj-2026-001-payment` X)
- 한 번 정한 ID는 변경 금지 (git history 추적성 보전)

## MR(Merge Request) 컨벤션

| 변경 유형 | 제목 prefix |
|----------|-------------|
| 신규 프로젝트 추가 | `add: <project-id> - <한 줄 설명>` |
| 기존 프로젝트 수정 | `update: <project-id> - <변경 요약>` |
| 월별 정기 갱신 | `chore: 2026-MM monthly update` |
| 팀 명단 변경 (입사·이동·퇴사) | `team: +<신규>` / `team: -<퇴사>` / `team: <이름> 도메인 변경` |
| 도메인 enum 변경 | `refactor: domain enum 추가 - <도메인명>` |
| 컨벤션·구조 변경 | `refactor: <변경 요약>` |
| 문서 수정 | `docs: <변경 요약>` |

## 리뷰 기준

- M/M 증감이 있는 경우 **본문 "변경 이력"에 사유 명시 필수**
- root 의 최신 대시보드 (`(SAMPLE_)DASHBOARD_YYYY-MM-Nw.md`) 합계·부하율·멤버 가동 매트릭스가 개별 프로젝트 수정과 일치하는지 확인
- 부하율 100% 초과 월이 발생하면 슬랙 #server-team-leads 채널에 공유
- members 변경 시 root 의 최신 대시보드 (`(SAMPLE_)DASHBOARD_YYYY-MM-Nw.md`) §3 멤버 가동 매트릭스도 함께 갱신됐는지 확인
- 도메인별 유휴 0명 + 동일 도메인 신규 프로젝트 동시 발생 시 우선순위 합의
