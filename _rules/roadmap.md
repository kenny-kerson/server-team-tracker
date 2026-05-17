# 프로젝트 자체 로드맵 (의도적 보류 항목)

본 저장소(tracker) 자체의 개선 항목 — *팀 프로젝트가 아닌* 도구로서의 진화 계획.
현재는 수작업으로 운영하고, 정착 후 단계적으로 도입한다.

## 보류 ① YAML → DASHBOARD 자동 집계 스크립트

**무엇**: 다음 폴더의 모든 `*.md` 의 frontmatter (`monthly_mm`·`members`·`domain`·`status`) 와 `team.md` 를 파싱해 *현재 주차의* 대시보드·리포트 (`(SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md`·`(SAMPLE_)REPORT_<YYYY-MM-Nw>.md`) 의 §1 매트릭스·§2 부하·§3 멤버 가동 매트릭스·§5 인덱스를 자동 생성:
- `projects/*.md` (in-progress)
- `projects/inbox/*.md` (planned)
- `projects/pending/*/*.md` (on-hold)
- `projects/done/*/*.md` (done)
- `projects/drop/*/*.md` (cancelled)

추가로 주차 진입 시 이전 파일을 `dashboards/<YYYY-MM>/`·`reports/<YYYY-MM>/` 로 자동 `git mv`.

**standings 자동 집계 (선택 확장)**: `standings/standing-<YYYY-MM>.md` 의 모든 일별 섹션을 파싱해 미해결 AI 를 `standings/_action_items.md` 에 자동 동기. AI 상태 변경 시 두 파일 정합성 자동 유지 (현재는 수작업).

**incidents 통계 자동 집계 (선택 확장)**: `incidents/*/*.md` 의 frontmatter (`level`·`emergency_deploy`·`domain`·`occurred_at`) 를 파싱해 `incidents/_stats.md` 의 §1 월별 표·§5 인덱스·§2~§4 비중 자동 생성. 추가로 *재발방지대책 cross-file 집계* (현재 incident 파일 내에만) — 자동화 시 별도 `incidents/_open_actions.md` 같은 집계 파일 생성 검토.

**왜 지금은 안 함**:
- 운영 데이터·컨벤션이 굳기 전에 자동화하면 잦은 수정으로 오히려 비용 증가
- 6개월간 수작업으로 운영하며 *실제 발생하는 갱신 패턴* 을 관찰 후 도입

**도입 조건 (= 트리거)**:
- 활성 프로젝트가 10개 이상이 돼서 수작업 합산이 버거워질 때
- 또는 합산 오류로 인한 MR 재작업이 월 2회 이상 발생할 때

**예상 구조**:
```
scripts/
  aggregate.py        # YAML 파싱 → DASHBOARD 섹션 생성
  validate.py         # frontmatter 스키마 검증
```

**예상 출력 흐름**:
1. 사람: `projects/*.md` 의 frontmatter 만 수정
2. 스크립트: 현재 주차의 `(SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md` 의 *자동 생성 영역* 을 재작성
3. MR diff: 사람의 변경 + 자동 갱신 영역이 함께 보임

**도입 시 결정 필요 사항**:
- 언어: Python(생태계 풍부) vs Bash+yq(의존성 적음)
- 실행 시점: pre-commit hook vs MR 시 CI vs 수동
- 자동 생성 영역 표시 방법: HTML 주석 마커 (`<!-- AUTO:BEGIN -->` … `<!-- AUTO:END -->`)

---

## 보류 ② GitLab CI 검증 파이프라인

**무엇**: MR 생성 시 자동으로 다음을 검증:
- 모든 프로젝트 `*.md` 의 frontmatter 스키마 유효성 (`projects/`·`projects/inbox/`·`projects/pending/*/`·`projects/done/*/`·`projects/drop/*/`)
- `domain` 값이 `_rules/domains.md` enum 에 존재
- `owner`·`members` 의 모든 이름이 `team.md` 에 존재
- `members` 에 `owner` 가 포함돼 있는지
- **`status` ↔ 폴더 위치 정합** (status `done` 인데 `projects/` 에 있으면 fail 등)
- **`status` `done`/`on-hold`/`cancelled` 의 폴더 YYYY-MM 이 변경 이력의 전환 월과 일치**
- root 의 대시보드·리포트 파일명 주차가 *현재 ISO 8601 주차* 와 일치
- 매트릭스·합계가 frontmatter 합계와 일치
- 부하율 100% 초과 월 발생 시 경고 코멘트 자동 게시
- 도메인별 유휴 0명 + 동일 도메인 신규 프로젝트 동시 → 경고
- standings: AI ID 중복 / 형식 위반 (`AI-YYYY-MM-NN`) / 소유자가 `team.md` 에 없음 / 마감일 형식 위반 검증
- standing 파일의 open/in-progress AI 와 `_action_items.md` 행 정합성 (누락·중복 행 검출)
- incidents: 파일명 패턴 `<LEVEL>-<장애명>-<YYYYMMDD>.md` 검증 / `level` enum 유효성 / 폴더(`<YYYY-MM>`) 와 `occurred_at` 월 일치 / `incident_commander` 가 `team.md` 에 존재
- `incidents/_stats.md` 통계와 파일들의 실제 분포 일치 (셀 값 mismatch 검출)

**왜 지금은 안 함**:
- 보류 ①(자동 집계)이 먼저 들어가야 검증 대상이 명확해짐
- 검증 없이 운영해보며 *어떤 오류가 자주 나는지* 파악해야 룰이 의미 있음

**도입 조건**:
- 보류 ① 도입 완료 후
- 또는 frontmatter 스키마 위반 MR이 월 1회 이상 발생할 때

**예상 `.gitlab-ci.yml`**:
```yaml
stages: [validate]
validate-tracker:
  stage: validate
  image: python:3.12-slim
  script:
    - pip install pyyaml
    - python scripts/validate.py
    - python scripts/aggregate.py --check  # 재생성 시 diff 없어야 통과
```

---

## 보류 ③ 상위 조직장 보고용 Gantt 차트 (분리 페이지)

**무엇**: 매월 또는 분기마다 상위 조직장 보고용 별도 보고서. Mermaid Gantt 로 프로젝트 일정을 한눈에 보여줌. `REPORT_<연월>.md` 형태로 생성.

**왜 분리 운영**:
- 대시보드는 *팀 내부 운영용* (40명 + 리더), 매트릭스 중심
- 보고서는 *상위 조직장용* — 정량 수치보다 *기간·진척*의 시각적 직관이 중요
- 같은 데이터지만 *대상 독자에 맞춘 표현* 이 다르므로 페이지 분리가 자연스러움

**현재 상태**: 템플릿이 [`REPORT_TEMPLATE.md`](../REPORT_TEMPLATE.md) 에 작성돼 있음. 매월 복사해 사용.

**도입 조건**: 즉시 사용 가능. 첫 보고 주차에 `REPORT_TEMPLATE.md` 를 `(SAMPLE_)REPORT_<YYYY-MM-Nw>.md` 로 복사.

**향후 확장**:
- 보류 ① 자동화 도입 시, frontmatter 의 `start`·`end` 에서 Gantt 자동 생성
- 보고 시점이 정기화되면 보고서 인덱스 페이지(`reports/INDEX.md`) 도입

---

## 도입 순서 권장

```
현재 (수작업)
   ↓ 운영 안정화 6개월
보류 ① 자동 집계 도입
   ↓ 검증 룰이 명확해지면
보류 ② CI 검증 추가
```

보류 ③(Gantt 보고서)는 *언제든 즉시* 시작 가능. 위 순서와 독립적.
