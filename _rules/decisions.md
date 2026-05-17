# 설계 결정 기록 (ADR)

본 저장소의 구조·컨벤션 결정 사유. 다른 환경에서 AI agent 또는 신규 참여자가 *왜 이렇게 만들어졌는지* 를 이해하고, 과거 폐기된 접근을 다시 제안하지 않도록 명문화한다.

각 ADR 형식: **결정** / **맥락** / **결과·트레이드오프** / (있으면) **폐기된 대안**.

---

## ADR-001: 구글시트 → Git/Markdown 기반 트래커 전환

- **결정일**: 2026-05-16
- **맥락**: 기존 구글시트는 (a) 이력관리 불가 — 누가 언제 무엇을 바꿨는지 추적 못 함, (b) 현행화 어려움 — 셀 충돌·수식 깨짐.
- **결정**: GitLab 저장소에서 markdown 으로 관리. 변경은 git commit + MR 로 자동 이력화.
- **결과**: 변경 단위가 명확, 비개발자도 GitLab UI 에서 직접 조회. diff 로 정확한 변경 인지.
- **폐기**: Notion (이력 부족), Jira (M/M 표현 빈약), 공유 Excel (이력 한계 동일).

## ADR-002: 5가지 접근 중 1+2+4 조합 선정

- **결정일**: 2026-05-16
- **맥락**: 5가지 검토 — (1) 월별 M/M 매트릭스 (2) 프로젝트별 .md + frontmatter (3) Mermaid Gantt (4) Capacity vs Demand (5) YAML+CI 자동집계.
- **결정**: **1 + 2 + 4 조합** 채택. (3) 은 상위 보고용으로 분리(REPORT_TEMPLATE), (5) 는 6개월 후 도입(roadmap 보류 ①).
- **결과**: 데이터 소스(2) + 종합 뷰(1) + 부하(4) — Tech Manager 의사결정에 필요한 최소 충분 집합.
- **폐기**: 단독 Gantt (M/M 미표현), 단독 매트릭스 (데이터 소스 분리 안 됨).

## ADR-003: M/M 표기 단일값화 (Plan/Actual 페어 폐기)

- **결정일**: 2026-05-16
- **맥락**: 초안에서 `{plan: 3.0, actual: 3.2}` 페어를 제안했으나 frontmatter 비대화·매트릭스 가독성 저하.
- **결정**: 단일 값 `monthly_mm: 2026-01: 3.2`. *시점* 에 따라 의미 분기:
  - 과거 월 = 실투입
  - 당월 = 현재까지 투입 + 잔여 예상
  - 미래 월 = 현 시점 예상치
- **결과**: diff·가독성 향상. 시점 의미는 `conventions.md` 의 "M/M 값의 시점 의미" 표에 명문화.
- **트레이드오프**: 계획 시점 원래 값 추적은 본문 "변경 이력" 표로만 가능.
- **재도입 금지**: Plan/Actual 페어를 다시 제안하지 말 것.

## ADR-004: 12개월 단일 매트릭스 (분기 분할 X)

- **결정일**: 2026-05-16
- **맥락**: 12컬럼 가독성 우려로 분기 4표 분할을 초안 제안했으나, 사용자가 *한눈 비교* 우선.
- **결정**: 현 주차 대시보드 (`(SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md`) §1 은 12개월 단일 표 + 합계 컬럼.
- **결과**: 모든 데이터 한 화면. 와이드 스크롤 감수.
- **재도입 금지**: 분기 분할 매트릭스를 다시 제안하지 말 것.

## ADR-005: members 프로젝트 기간 내 고정 (월별 변동 X)

- **결정일**: 2026-05-17
- **맥락**: 월별 가동 표현(`monthly_members: 2026-01: [...]`) 도 검토했으나 frontmatter 비대화.
- **결정**: `members` 는 프로젝트 시작~종료 *내내 고정*. 중도 교체는 본문 "변경 이력" 표에 `+신규`/`-제외` 표기.
- **결과**: frontmatter 단순. 월별 정밀 유휴 산출은 다소 거침 — 보류 ① 자동화 시 정밀화 재검토.
- **폐기**: monthly_members 구조, per-member-mm 할당.

## ADR-006: owner 는 개인 영문 alias (스쿼드명 X)

- **결정일**: 2026-05-17
- **맥락**: 초안에서 `owner: A스쿼드` 형태였으나 실 책임자 식별·유휴 산출 정확도가 부족.
- **결정**: `owner` 는 `team.md` 의 영문 alias **1명**. 스쿼드 개념 자체를 제거.
- **결과**: 책임 명확. 스쿼드 단위 집계가 필요해지면 *별도 grouping 메타 필드* 로 추가 (현재 미정의).
- **재도입 금지**: 스쿼드명을 owner 로 쓰지 말 것.

## ADR-007: domain controlled vocabulary

- **결정일**: 2026-05-17
- **맥락**: 자유 입력 시 표기 불일치(`수신` vs `수신업무`) 위험.
- **결정**: `_rules/domains.md` 에 enum 유지. 신규 도메인은 *MR 로 추가*.
- **결과**: 도메인별 유휴 집계·필터링 신뢰성 확보. enum 변경 마찰은 의도된 비용.

## ADR-008: SAMPLE_/sample_ prefix 명시 패턴

- **결정일**: 2026-05-17
- **맥락**: 샘플 데이터와 실데이터 혼동 방지.
- **결정**:
  - 대문자 파일명 → `SAMPLE_` prefix (예: `SAMPLE_DASHBOARD_<YYYY-MM-Nw>.md`)
  - 소문자 파일명 → `sample_` prefix (예: `sample_payment-refactor.md`)
  - 실데이터 도입 시 prefix 제거 ([transition.md](./transition.md))
- **결과**: 한눈에 샘플 식별. 단, **`_rules/` 하위 파일은 prefix 미적용** — 내용 자체가 *교체되는* vocabulary 이기 때문.

## ADR-009: 이름은 영문 alias

- **결정일**: 2026-05-17
- **맥락**: 팀 내부 컨벤션 (예: `kenny.k`).
- **결정**: `team.md`·`owner`·`members`·변경 이력 작성자 모두 영문 alias 만 사용. 한글명 사용 금지.
- **결과**: 이메일·Slack 핸들과 일관. 외부 공유 시 한글명 노출 위험 차단.

## ADR-010: 팀 명단 → `_rules/team.md` 위치 (이름 사전 정체성)

- **결정일**: 2026-05-17
- **맥락**: 초안에서 `SAMPLE_TEAM.md` 를 root 에 뒀으나, `domains.md` 와 동일한 *통제 vocabulary* 역할.
- **결정**: `_rules/team.md` 로 이동, `SAMPLE_` prefix 제거.
- **결과**: 디렉터리 의미 명확화:
  - `_rules/` = 사전·정책 (교체되는 vocabulary)
  - `projects/`·`projects/inbox/`·`projects/pending/`·`projects/done/`·`projects/drop/` = 데이터 (status 별)
  - `SAMPLE_DASHBOARD_<YYYY-MM-Nw>.md`/`sample_*.md` = 운영 산출물의 *샘플 인스턴스*

## ADR-011: 두 대시보드 페이지 분리 (내부용 vs 상위 보고용)

- **결정일**: 2026-05-16
- **맥락**: 같은 데이터지만 독자가 다름 — 내부 40명(정량 중심), 상위 조직장(시각·요약 중심).
- **결정**:
  - `(SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md`: 매트릭스·부하·멤버 가동 (정본·내부용)
  - `(SAMPLE_)REPORT_<YYYY-MM-Nw>.md` (템플릿: `REPORT_TEMPLATE.md`): Gantt·진척·리스크·요청사항 (주간 보고)
- **결과**: 각 독자에 맞춘 표현. 데이터 정합성은 두 페이지 모두 갱신해야 함 — 자동집계(roadmap ①) 도입 시 해소.
- **재도입 금지**: 두 파일 통합 제안 금지.

## ADR-012: 자동화·CI 검증 도입 보류 (6개월 운영 후)

- **결정일**: 2026-05-16
- **맥락**: 운영 데이터·컨벤션이 굳기 전 자동화 도입 시 잦은 수정 비용.
- **결정**: 수작업 운영 6개월 → 자동집계(보류 ①) → CI 검증(보류 ②) 순서.
- **결과**: 컨벤션 안정화 후 자동화. 트리거 조건은 [`roadmap.md`](./roadmap.md) 에 명시.

## ADR-013: status 기반 폴더 분리 + status 필드 병행 유지

- **결정일**: 2026-05-17
- **맥락**: 초안에서는 모든 프로젝트가 `projects/` 에 모여 status 필드로만 구분. 활성 프로젝트 식별이 매번 grep 필요 + 종료된 프로젝트가 시각적으로 같이 보임.
- **결정**: status 별 폴더 분리:
  - `projects/inbox/` = `planned`
  - `projects/` = `in-progress` (활성)
  - `projects/pending/<YYYY-MM>/` = `on-hold` (펜딩 시작월)
  - `projects/done/<YYYY-MM>/` = `done` (종료월)
  - `projects/drop/<YYYY-MM>/` = `cancelled` (취소월)
- **`status` 필드는 유지**: 폴더 위치와 함께 *둘 다 명시적으로 갱신*. 이중 소스지만 git diff 에서 의도가 명확.
- **결과**: 활성 프로젝트는 `projects/` 만 보면 됨. 회고용 history 는 `projects/done/`·`projects/drop/` 에 월별 정리. 자동집계(보류 ①) 도입 시 폴더별 glob 패턴으로 파싱.
- **트레이드오프**: status 변경 시 *2가지(폴더 + status 필드) 동시 수정* 필요 → MR 리뷰에서 정합성 강제 (`conventions.md` 리뷰 기준 참조).
- **폐기**: 단일 `projects/` 폴더 + status 필터링 방식.

## ADR-014: 대시보드·리포트 주차별 스냅샷 + 폴더 아카이브

- **결정일**: 2026-05-17
- **맥락**: 단일 `SAMPLE_DASHBOARD.md` 를 매번 덮어쓰면 *어느 시점의 스냅샷인지* 추적 불가. git history 로는 가능하나 직관성 낮음.
- **결정**:
  - 파일명: `(SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md` / `(SAMPLE_)REPORT_<YYYY-MM-Nw>.md`
  - root 에 항상 *최신 1개만*
  - 새 주차 진입 시: 이전 파일을 `dashboards/<YYYY-MM>/` 또는 `reports/<YYYY-MM>/` 로 `git mv`
- **결과**: 시점별 부하·가동 변화 추적 가능. 회고·트렌드 분석에 직접 활용.
- **트레이드오프**: 매주 새 파일 생성·이동 작업 — 자동화(보류 ①) 도입 시 해소.
- **리포트 주기도 주차별**: 초안 검토 시 *월 1회* 도 검토됐으나 대시보드와 동일 주기가 운영·자동화 일관성 면에서 우수.

## ADR-015: 주차 정의 — ISO 8601

- **결정일**: 2026-05-17
- **맥락**: "Nw" 가 무엇을 의미하는지 명확화 필요 (일자 기준 1-7=1w vs ISO 8601 vs 첫 월요일).
- **결정**: **ISO 8601** — 월요일~일요일 한 주, 해당 월의 첫 *목요일* 을 포함하는 주가 그 월의 1w.
- **결과**: 국제 표준. 다수 라이브러리·`date +"%V"` 등에서 호환. 월 경계에 걸친 주는 *목요일이 속한 월* 의 주차로 귀속.
- **폐기**: 일자 기준 1-7/8-14/15-21/22-28 (월요일이 어디 있는지 무시), 첫 월요일 기준 (월 시작일이 화요일 이상이면 1주차 누락).

## ADR-016: 스탠딩 회의 기록 (standings) 운영

- **결정일**: 2026-05-17
- **맥락**: Tech Manager 가 sub-org-lead(finn, emmett) 와 매일 진행하는 스탠딩 회의의 기록·이슈·Action Item 을 git 으로 추적하고 cross-file 집계 필요.
- **결정**:
  - **폴더**: 별도 `standings/`. 월별 1파일 (`standing-<YYYY-MM>.md`, 샘플은 `sample_` prefix). 일별은 파일 *내* 섹션.
  - **참석자 식별**: `team.md` 에 `role` 컬럼 추가, `role = sub-org-lead` 인 멤버가 standings 참석자.
  - **Action Item 관리**: 각 standing 파일 내 섹션 + `standings/_action_items.md` 집계 *둘 다*. 종료 시 집계에서 제거, 원본은 보존.
  - **AI ID 형식**: `AI-<YYYY-MM>-<NN>` (월별 시퀀스).
  - **이슈 vs AI 분리**: 이슈 = watch list (informational), AI = actionable (owner·due 필수).
  - **미수행일 처리**: 섹션 자체 생략 (빈 섹션 X).
- **결과**: 상위 조직장 보고용 컨텐츠 사전 정리 + sub-org 이슈 한눈 파악 + AI 누락 방지(이중 트래킹). 자동집계(보류 ①) 시 `_action_items.md` 도 자동 생성 대상.
- **트레이드오프**: 신규 AI 도출 시 2곳에 동시 기록 필요. 자동화 후 해소.
- **폐기**:
  - AI 를 standing 파일에만 두기 (cross-file 가시성 부족)
  - AI 를 별도 파일들로만 두기 (standing 흐름 끊김)
  - 일별 파일 분리 (월내 트렌드 파악 어려움)

## ADR-017: `team.md` 에 `role` 컬럼 추가 (sub-org-lead 식별)

- **결정일**: 2026-05-17
- **맥락**: 기존 `team.md` 는 이름·주 도메인만. standings 참석자(sub-org-lead) 를 자동 식별할 메타 필요. 별도 파일은 분기 위험.
- **결정**: `team.md` 멤버 표에 `role` 컬럼 추가 (선택값, 비면 일반 멤버). 현재 enum: `sub-org-lead`. 향후 필요 시 추가.
- **결과**: standings 자동화·필터링·문서 생성 시 단일 소스에서 lead 식별 가능. 일반 멤버 행은 컬럼만 비어 있어 가독성 영향 미미.
- **트레이드오프**: team.md 스키마가 *최소 (이름·도메인)* 에서 *role* 까지 확장됨. 단, 컬럼 자체는 옵셔널이라 운영 부담 낮음.
- **폐기**: 별도 `_rules/leads.md` 파일 (분기 위험), free-text 메모 (queryable 하지 않음).

## ADR-018: `rules/` → `_rules/` 폴더명 변경 (가드레일 영역 가시화)

- **결정일**: 2026-05-17
- **맥락**: `rules/` 는 vocabulary·정책·ADR·전환 가이드·로드맵 등 *가드레일* 영역으로, `projects/`·`dashboards/`·`reports/`·`standings/` 같은 일반 운영 데이터 폴더와 *수정 빈도·권한·영향 범위* 가 본질적으로 다름. 파일 리스팅 시 시각적 구분이 약했음.
- **결정**: `rules/` → `_rules/`. underscore prefix 로 파일 리스팅에서 *최상단 정렬* + "다른 영역과 구분되는 메타" 신호.
- **결과**: 가드레일 영역이 한눈에 식별 가능. `_TEMPLATE.md` 와 같은 기존 underscore 컨벤션과도 일관 (= "운영 데이터 아닌 인프라/메타").
- **트레이드오프**: 모든 .md 의 path 참조 일괄 갱신 필요 — perl 일괄 치환으로 처리.
- **폐기**:
  - `.rules/` — 일부 도구에서 hidden 처리되어 가시성 *저하*
  - `config/` — 의미 손실, ADR 등 일부 내용 재해석 필요
  - `@rules/`·`!rules/` — 특수문자 escape·shell 호환성 이슈
- **재도입 금지**: 가드레일 영역 폴더를 일반 영역과 동일 네이밍으로 되돌리지 말 것.

## ADR-019: 스탠딩 대화 방향 — kenny.k → finn, emmett (다운 방향)

- **결정일**: 2026-05-17
- **맥락**: 초기 standing 템플릿은 `kenny.k → 상위 조직장 공유` (= Tech Manager 가 상위로 보고할 내용 정리) 로 설계. 실 운영에서 standing 의 본질은 *Tech Manager ↔ sub-org-lead 양방향* 이며, 상위 보고는 별도 `REPORT_TEMPLATE.md` 가 담당.
- **결정**: standing 일별 섹션의 kenny.k 항목을 `### kenny.k → finn, emmett 공유` 로 변경 — *다운 방향* (Tech Manager 가 sub-org-lead 에게 공유·전달·요청).
- **결과**: standing 페이지는 sub-org 일상 운영에 집중, 상위 보고는 REPORT 페이지에 집중하는 *명확한 분리*.
- **트레이드오프**: 상위 보고할 내용을 어디에 모으는가? — REPORT_TEMPLATE 의 §4·§5 가 그 역할. standing 의 "이슈"·"Action Item" 섹션이 REPORT 의 입력 소재로 활용.

## ADR-020: 장애기록 (incidents) 도입 + 한글 파일명 예외

- **결정일**: 2026-05-17
- **맥락**: 장애 post-mortem 을 git 으로 추적 + 월별·레벨별 통계로 추세 파악 필요. ADR-009 가 *사람 이름* 은 영문 alias 로 통제하나, 장애명은 *식별의 즉각성*(사고 회고 시 검색·인식) 이 우선.
- **결정**:
  - **폴더**: `incidents/<YYYY-MM>/` (발생월 기준)
  - **파일명**: `<LEVEL>-<장애명>-<YYYYMMDD>.md` — **장애명은 한글 그대로** (예: `결제PG장애`). ADR-009 의 영문 alias 컨벤션은 *사람* 에 한정.
  - **레벨 enum**: `CRITICAL` / `MAJOR` / `MINOR` / `LOW` (대문자 그대로 파일명에 포함)
  - **frontmatter 필수 메타**: `level`·`emergency_deploy`·`occurred_at`·`detected_at`·`resolved_at`·`incident_commander`·`wiki_url` + 선택(`domain`·`related_project`)
  - **본문 구조**: `## 개요` / `## 상세 내용`(wiki 링크) / `## 재발방지대책`(표) — 4섹션 미니멀
  - **통계**: `incidents/_stats.md` 별도 집계 (action_items 패턴과 동일)
  - **재발방지대책 추적**: incident 파일 내에만 (cross-file 집계는 roadmap 보류 — 사례 데이터 쌓인 후 도입 판단)
- **결과**: post-mortem 표준 형식 확보, 월·레벨·도메인 별 추세 분석 가능. 한글 파일명으로 사고 직후 검색·식별 즉각.
- **트레이드오프**:
  - 한글 파일명: URL 인코딩 시 길어짐, 일부 도구에서 깨질 수 있음 — git/GitHub/GitLab 은 UTF-8 지원하므로 실 운영 영향 적음
  - level enum 4단계: 운영 시 경계 모호한 사례 발생 가능 — 컨벤션 명시 + 사례별 ADR 보강
- **폐기**:
  - P1/P2/P3/P4 SRE 스타일 (현 팀 문화에 익숙하지 않음)
  - S1/S2/S3 (세분도 부족)
  - 장애명 영문 alias (사고 직후 인식 속도 저하 우려)
  - 진행 상태(`status: open/resolved`) 필드 (post-mortem 만 기록하는 본 모델에는 불필요 — 모든 incident 는 *종료 후 기록*)
- **재도입 금지**: 한 파일에 진행 중 장애와 종료된 장애를 섞지 말 것. incident = 종료된 사건의 회고.

---

## ADR 추가 규칙

새 결정이 발생하면 다음 형식으로 본 파일에 추가:

```
## ADR-NNN: <한 줄 제목>

- **결정일**: YYYY-MM-DD
- **맥락**: 왜 이 결정이 필요해졌는지 1-2줄
- **결정**: 무엇을 정했는지 1-2줄
- **결과**: 트레이드오프 포함 결과 1-2줄
- (선택) **폐기**: 검토 후 폐기된 대안
- (선택) **재도입 금지**: 이후 다시 제안하지 말 것
```

번호는 **순차 증가, 재사용 금지**. 폐기된 ADR 은 삭제하지 말고 상태를 `Superseded by ADR-NNN` 으로 표기.
