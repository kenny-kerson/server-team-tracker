# SAMPLE → 실데이터 전환 가이드

본 트래커는 현재 **샘플 데이터로 셋업된 상태**. 실 운영 시작 전 다음 절차로 전환한다.

## 전환 대상

| 항목 | 현재 | 전환 후 |
|------|------|---------|
| 종합 대시보드 | `SAMPLE_DASHBOARD_<YYYY-MM-Nw>.md` | `DASHBOARD_<YYYY-MM-Nw>.md` (prefix 제거) |
| 프로젝트 파일 | `projects/sample_*.md`, `projects/done/2026-02/sample_*.md` | 실 프로젝트 (상태별 폴더) |
| 팀 명단 | `_rules/team.md` 의 샘플 15명 | 실 팀원 40명 (영문 alias) |
| 도메인 enum | `_rules/domains.md` 의 샘플 8개 | 실 운영 도메인 |
| (선택) 리포트 | 미생성 (템플릿만 존재) | 첫 보고 주차에 `REPORT_<YYYY-MM-Nw>.md` 생성 |
| 스탠딩 기록 | `standings/sample_standing-2026-05.md` + `standings/_action_items.md` (샘플 AI 3건) | `standings/standing-<YYYY-MM>.md` (prefix 제거) + 실 AI 집계 |
| 장애기록 | `incidents/2026-{02,05}/sample_*` (2건) + `incidents/_stats.md` (샘플 통계) | 실 incident 만 (prefix 제거) + 실 통계 |

## 왜 단계적인가

vocabulary(domains·team) 가 먼저 확정돼야 프로젝트 등록 시 frontmatter 검증이 의미 있음. 대시보드는 *프로젝트 등록 후* 갱신돼야 의미 있는 값이 됨.

## 전환 절차

### 1단계: _rules/ vocabulary 정비 (먼저)

1. `_rules/domains.md` 의 enum 을 실 운영 도메인으로 교체. 샘플 경고 문구(`⚠️ 아래 목록은 샘플`) 제거.
2. `_rules/team.md` 의 명단을 실 팀원 40명으로 교체. 헤더의 "샘플 데이터" 표기·인원수·도메인별 분포 갱신.
3. MR: `refactor: rules vocabulary 실데이터 적용`

### 2단계: 실 프로젝트 등록 (상태별 폴더)

1. status 별 폴더에 배치:
   - 진행 중 → `projects/<id>.md`
   - 진행 예정 → `projects/inbox/<id>.md`
   - 일시중단 → `projects/pending/<펜딩시작 YYYY-MM>/<id>.md`
   - 이미 완료된 과거 프로젝트 → `projects/done/<종료 YYYY-MM>/<id>.md`
   - 취소된 과거 프로젝트 → `projects/drop/<취소 YYYY-MM>/<id>.md`
2. 각 파일은 `projects/_TEMPLATE.md` 복사 후 frontmatter 채움:
   - `status` ↔ 폴더 위치 동기 (둘 다 명시)
   - `domain` — 1단계 enum 값
   - `owner`·`members` — 1단계 영문 alias
   - `monthly_mm` — 과거는 실투입, 미래는 예상치, 종료·취소 이후 월은 0.0
3. 프로젝트 1개당 MR 1개 권장 (`add: <id> - <설명>`)

### 3단계: 대시보드 갱신 + 파일명 전환

1. 현 주차 (`YYYY-MM-Nw`) 계산 (ISO 8601, `conventions.md` 참조)
2. `SAMPLE_DASHBOARD_<현재주차>.md` 의 §1·§2·§3·§5 를 실 프로젝트 기준으로 재계산
3. 파일명 변경:
   ```
   git mv SAMPLE_DASHBOARD_<현재주차>.md DASHBOARD_<현재주차>.md
   ```
4. 다음 파일에서 `SAMPLE_DASHBOARD` → `DASHBOARD` 참조 갱신:
   - `README.md`·`CLAUDE.md`·`AGENTS.md`·`REPORT_TEMPLATE.md`·`_rules/*.md`
5. MR: `refactor: SAMPLE_DASHBOARD → DASHBOARD 실운영 전환`

### 4단계: 샘플 프로젝트·standing 제거

1. `projects/sample_*.md`·`projects/done/*/sample_*.md`·`standings/sample_*.md`·`incidents/*/sample_*.md`·기타 `sample_*` 파일 삭제
2. `DASHBOARD_<현재주차>.md` §5 인덱스에서 샘플 행 제거
3. `standings/_action_items.md` 의 샘플 AI 행 제거 (실 AI 가 들어올 때까지 표 비움)
4. `incidents/_stats.md` 의 §1 표·§5 인덱스를 0건/빈 상태로 초기화 (실 incident 가 들어올 때까지)
5. README·CLAUDE.md 디렉터리 트리에서 `sample_<id>.md` 라인 제거
6. MR: `chore: 샘플 프로젝트·standing·incident 제거`

### 5단계 (선택): README "현재 단계" 박스 갱신

- "🚧 초기 셋업 단계" → "🟢 운영 중 (시작일: YYYY-MM-DD)"

## 완료 정의 (체크리스트)

- [ ] `_rules/domains.md` 에 샘플 경고(⚠️) 없음
- [ ] `_rules/team.md` 헤더의 "샘플 데이터" 표기 없음, 인원수 = 실 팀원 수
- [ ] `sample_*` 파일 0개 (`find . -name 'sample_*'` 결과 비어있음)
- [ ] root 에 `DASHBOARD_<YYYY-MM-Nw>.md` 존재, `SAMPLE_DASHBOARD*` 부재
- [ ] `grep -r 'SAMPLE_\|sample_' --include='*.md' .` 결과 0건
- [ ] 모든 프로젝트의 `owner`·`members` 가 `_rules/team.md` 에 존재
- [ ] 모든 프로젝트의 `domain` 이 `_rules/domains.md` 에 존재
- [ ] 모든 프로젝트의 `status` ↔ 폴더 위치 정합 (status `done` 이면 `projects/done/<YYYY-MM>/` 등)
- [ ] README "현재 단계" 박스가 운영 중 상태로 갱신

## 전환 중 주의

- **`_rules/` 하위 파일은 prefix 없음을 유지**. 내용만 교체 (vocabulary 정체성, ADR-008·010).
- 한 MR 에 여러 단계를 묶지 말 것 — 단계별 분리해야 리뷰·롤백 용이.
- 1·2단계 완료 후 3단계 진행 — 순서 역전 금지 (대시보드를 먼저 만들면 빈 데이터 매트릭스가 생김).
- 빈 폴더(`projects/inbox/`, `projects/pending/`, `projects/drop/`, `dashboards/`, `reports/`) 의 `.gitkeep` 은 삭제하지 말 것 (폴더 구조 보존용).
- `standings/_TEMPLATE.md` 의 `participants` 도 실 sub-org-lead 로 교체. `team.md` `role` 컬럼과 정합 유지.
