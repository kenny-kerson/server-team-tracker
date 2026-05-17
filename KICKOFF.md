# KICKOFF — 실 운영 시작 즉시 ToDo

> **현재 상태**: 🚧 초기 셋업 (모든 운영 파일이 *샘플 데이터*)
> **목표**: 3~4일 내 실 운영 도구로 전환
> **상세 절차**: [`_rules/transition.md`](./_rules/transition.md) 의 5단계 (본 파일은 *우선순위 체크리스트* — 상세는 transition 참조)
> **완료 후**: 본 파일을 *archive* (예: `_rules/kickoff-history.md` 로 이동) 또는 삭제

---

## Step 1: Vocabulary 실데이터로 교체 (예상 30분~1시간)

**왜 먼저**: 이게 안 되면 어떤 프로젝트도 frontmatter 검증 불가. 모든 데이터의 *기반*.

- [ ] `_rules/domains.md` 의 enum 을 실 운영 도메인 8~12개로 교체
- [ ] 헤더의 샘플 경고(`⚠️ 아래 목록은 샘플`) 제거
- [ ] `_rules/team.md` 의 샘플 17명을 실 팀원 40명으로 교체 (영문 alias + 주 도메인)
- [ ] `role` 컬럼에 sub-org-lead 만 표기 (현재 finn·emmett 자리)
- [ ] 헤더 "샘플 데이터" 표기 제거 + 인원 17 → 40 갱신 + 도메인별 분포 재계산
- [ ] MR 제목: `refactor: _rules vocabulary 실데이터 적용`

**완료 정의**: `grep -r '샘플' _rules/{team,domains}.md` 결과 0건

---

## Step 2: 현재 진행·예정 프로젝트 1차 인벤토리 (예상 1~2일)

**왜 두 번째**: vocabulary 가 확정돼야 frontmatter 검증이 의미 있음. 실 프로젝트가 등록돼야 대시보드·standing 의 가치가 생김.

- [ ] **진행 중 프로젝트 전수조사** → 각각 `projects/<id>.md` 생성
- [ ] **확정된 예정 프로젝트** → 각각 `projects/inbox/<id>.md` 생성
- [ ] (선택) **회고용 과거 종료/취소 프로젝트** → `projects/done/<종료월>/` 또는 `projects/drop/<취소월>/`
- [ ] 각 파일: `projects/_TEMPLATE.md` 복사 → frontmatter 6필드 + 본문 5섹션 채움
  - `domain`·`owner`·`members` 는 Step 1 의 vocabulary 와 일치
  - `monthly_mm` 은 과거=실투입 / 미래=현 시점 예상치
- [ ] 프로젝트 1개당 MR 1개 (`add: <id> - <한 줄 설명>`)
- [ ] 샘플 프로젝트 제거 (`projects/sample_*` · `projects/done/2026-02/sample_notification.md`)

**완료 정의**: 모든 활성 프로젝트가 git 등록 + `sample_*` 파일 0건

**팁**:
- 인벤토리 단계는 finn·emmett 과 함께 검토 → `owner`·`members` 정확도↑
- 과거 프로젝트는 *나중에 회고가 필요한 것만* 등록 (전부 다 X)

---

## Step 3: 첫 주 운영 사이클 + 팀 공유 (예상 1~2시간 + 지속 운영)

**왜 세 번째**: 데이터만 있고 *리듬*이 없으면 자료가 됨. 실 운영 사이클을 *시작* 해야 함.

### (a) 첫 주차 대시보드
- [ ] 현 주차(ISO 8601) 계산 (예: 2026-05-2w)
- [ ] `git mv SAMPLE_DASHBOARD_<원래주차>.md DASHBOARD_<현재주차>.md`
- [ ] §1·§2·§3·§5 를 실 프로젝트 기준으로 재계산
- [ ] 모든 `SAMPLE_DASHBOARD` 참조를 `DASHBOARD` 로 갱신 (README·CLAUDE·`_rules/*` 등)
- [ ] MR: `refactor: SAMPLE_DASHBOARD → DASHBOARD 실운영 전환`

### (b) 첫 standing 가동
- [ ] `standings/standing-<당월>.md` 생성 (샘플 prefix 제거 또는 새 파일)
- [ ] 내일부터 finn·emmett 와 매일 standing — 그날 일별 섹션 추가
- [ ] 첫 Action Item 도출 → `standings/_action_items.md` 에 *즉시* 반영 (이중 트래킹 습관 확립)
- [ ] 샘플 standing 제거 (`standings/sample_standing-2026-05.md`)

### (c) 팀 공유
- [ ] GitHub 권한: 서버개발팀 read/write, 상위 조직장 read
- [ ] 팀에 1회 안내: README 의 "디렉터리 구조" + "AI agent 협업 시" 섹션 공유
- [ ] 슬랙 `#server-team-leads` 채널에 repo 링크 pin
- [ ] (선택) 첫 보고 시점에 `REPORT_TEMPLATE.md` 복사해 `REPORT_<현재주차>.md` 생성

### (d) 샘플 마무리·운영 박스 갱신
- [ ] `incidents/_stats.md` 의 §1 표·§5 인덱스 초기화 (실 incident 가 들어올 때까지 0건)
- [ ] 샘플 incident 파일 제거 (`incidents/2026-{02,05}/sample_*`)
- [ ] README 상단 "현재 단계" 박스: `🚧 초기 셋업` → `🟢 운영 중 (시작일: YYYY-MM-DD)`
- [ ] MR: `chore: 샘플 일괄 제거 + 운영 박스 갱신`

**완료 정의**: 첫 주 월요일 대시보드 갱신 + 매일 standing 기록이 **2주 이상 무중단** 지속

---

## ⚠️ 의도적으로 *나중*에 할 것 (지금은 손대지 말 것)

| 항목 | 도입 시점 | 사유 |
|------|----------|------|
| 자동집계 스크립트 ([roadmap 보류 ①](./_rules/roadmap.md)) | 운영 6개월 후 | ADR-012 — 컨벤션 안정화 전 자동화는 잦은 수정 비용 |
| CI 검증 ([보류 ②](./_rules/roadmap.md)) | 자동집계 이후 | 검증 룰은 운영 오류 패턴 관찰 후 정의해야 의미 |
| Gantt 월간 보고 ([보류 ③](./_rules/roadmap.md)) | 첫 보고 시점 (월말/분기 마감) | 데이터가 쌓여야 보고할 게 있음 |
| 장애기록 첫 등록 | 실제 장애 발생 시 | 미리 만들 필요 X — 사고는 알아서 옴 |
| 재발방지대책 cross-file 집계 | incidents 10건+ 누적 후 | 사례가 적으면 개별 파일 추적으로 충분 |

---

## 완료 후 본 파일 처리

- 옵션 A: `_rules/kickoff-history.md` 로 이동 (조직 기억으로 보존)
- 옵션 B: 단순 삭제 (git history 에 남음)

→ 권장: **옵션 A** (다음 신규 멤버 합류나 유사 트래커 도입 시 참조 가능)
