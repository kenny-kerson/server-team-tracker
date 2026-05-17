---
month: 2026-05
participants:
  - kenny.k         # Tech Manager
  - finn            # sub-org-lead (인프라)
  - emmett          # sub-org-lead (지급결제)
---

# 서버개발팀 스탠딩 기록 — 2026-05 (샘플)

> 매일(평일) 진행되는 sub-org-lead 스탠딩 기록. 미수행일은 섹션 생략.
> AI 도출 시 [`_action_items.md`](./_action_items.md) 집계에 동시 반영.

---

## 2026-05-13 (수)

### kenny.k → finn, emmett 공유
- payment-refactor 4월 마일스톤 지연 우려 — emmett 사이드에서 위험 신호 있으면 *즉시 공유* 요청
- 지급결제 도메인 4명 풀가동 상태 인지. Q3 신규 지급결제 프로젝트 가능성 검토 시작 — emmett 의 우선순위 의견 필요
- notification 종료 후 jamie.h·brian.ka 유휴 — 알림/인증 관련 일감 후보 있으면 양 lead 제안 받음
- (다음 주) 캐파 미팅 일정 조율 시작. 도메인별 우선순위 합의 필요

### finn → kenny.k 공유
- 인프라 운영 안정. 지난 주 인시던트 0건
- DB 클러스터 메트릭이 부족해 부하 증가 시 사전 감지가 어려움 — 추가 모니터링 보강 필요

### emmett → kenny.k 공유
- payment-refactor PG 추상화 PoC 진행 중
- 외부 PG사 연동 문서가 부실해 peter.c 가 작성 중인 내부 문서가 PoC 의존성 — 마감 영향 가능

### 이슈
- 지급결제 도메인 풀가동 상태가 Q2 내내 지속될 가능성 → 캐파 모니터링 강화

### Action Items (당일 도출)

| AI ID | 내용 | 소유자 | 마감 | 상태 |
|-------|------|--------|------|------|
| AI-2026-05-01 | DB 클러스터 모니터링 메트릭 추가 (Grafana 대시보드) | finn | 2026-05-20 | open |
| AI-2026-05-02 | PG 연동 문서 보강 (payment-refactor PoC 대상) | emmett | 2026-05-23 | open |

---

## 2026-05-14 (목)

### kenny.k → finn, emmett 공유
- Q3 신규 프로젝트 도메인 매핑 초안 작성 시작 — 각 lead 가 본인 영역 후보 일감/리스크 목록을 다음 주까지 정리해 공유 부탁
- 어제 도출 AI 2건 진척 양호 — 일정대로 진행 시 다음 주 두 건 모두 클로즈 예상
- 인사평가 시즌 진입. 면담 일정 공유 예정 (각 lead 의 sub-org 멤버 일정 조율 협조 요청)

### finn → kenny.k 공유
- AI-2026-05-01: Prometheus 메트릭 후보 정리 중 (DB lag·connection pool·slow query)
- 다음 주 PR 예상

### emmett → kenny.k 공유
- AI-2026-05-02: peter.c 와 문서 작성 시작 — 외부 PG 4종 모두 커버
- 다음 주 초 완료 예상

### 이슈
- (없음)

### Action Items (당일 도출)

| AI ID | 내용 | 소유자 | 마감 | 상태 |
|-------|------|--------|------|------|
| AI-2026-05-03 | Q3 신규 프로젝트 도메인 매핑 초안 (캐파 매칭 포함) | kenny.k | 2026-05-30 | open |

### Action Items 진척 (기존 AI 업데이트)

| AI ID | 업데이트 | 상태 |
|-------|---------|------|
| AI-2026-05-01 | 메트릭 후보 정리 — DB lag·connection·slow query 식별 | in-progress |
| AI-2026-05-02 | peter.c 와 외부 PG 4종 문서화 착수 | in-progress |

---

## 2026-05-15 (금)

### kenny.k → finn, emmett 공유
- 다음 주 캐파 미팅 일정 확정: **2026-05-21 (목) 14시**, finn·emmett 참석 필수
- 각 lead 의 Q3 도메인 매핑 초안을 미팅 전까지(즉 화요일까지) 본인 슬랙으로 공유 부탁
- 상위 조직장 회의 결과: 지급결제 신규 일감은 *현재 payment-refactor 종료 후 착수* 로 합의 — emmett 사이드 일정 안정

### finn → kenny.k 공유
- AI-2026-05-01: Grafana 대시보드 초안 완료 — 다음 주 월요일 PR 예정

### emmett → kenny.k 공유
- AI-2026-05-02: peter.c 와 PG 4종 문서 PR 작성 완료 → 리뷰 대기

### 이슈
- Q3 캐파 미팅 전까지 지급결제 신규 프로젝트 우선순위 논의 필요 (상위 조직장과 정렬)

### Action Items (당일 도출)
(없음)

### Action Items 진척

| AI ID | 업데이트 | 상태 |
|-------|---------|------|
| AI-2026-05-01 | Grafana 대시보드 초안 완료, 다음 주 PR | in-progress |
| AI-2026-05-02 | PR 작성 완료, 리뷰 대기 (이르면 다음 주 초 done) | in-progress |

---

<!-- 차주 일자 섹션은 여기에 추가 -->
