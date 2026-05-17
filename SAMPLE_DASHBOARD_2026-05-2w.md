# 서버개발팀 2026 대시보드 (2026-05 2주차)

> 스냅샷 주차: **2026-05-2w** (ISO 8601, Mon 2026-05-11 ~ Sun 2026-05-17)
> 마지막 갱신: 2026-05-17
>
> 본 문서는 다음의 frontmatter `monthly_mm` 합계와 동기화되어야 함:
> - `projects/*.md` (in-progress) · `projects/inbox/*.md` (planned) · `projects/pending/YYYY-MM/*.md` (on-hold)
> - `projects/done/YYYY-MM/*.md` (완료 시점까지) · `projects/drop/YYYY-MM/*.md` (취소 시점까지)
>
> M/M 값: 과거 월은 실투입, 미래 월은 현 시점 예상치. done·drop 은 종료/취소 이후 월 = 0.0.
>
> **다음 주차 스냅샷 생성 시**: 본 파일은 `dashboards/2026-05/` 로 이동, 새 파일 `SAMPLE_DASHBOARD_2026-05-3w.md` 가 root 에 생성.

---

## 1. 월별 M/M 매트릭스

| 프로젝트 | 1월 | 2월 | 3월 | 4월 | 5월 | 6월 | 7월 | 8월 | 9월 | 10월 | 11월 | 12월 | 합계 |
|---------|-----|-----|-----|-----|-----|-----|-----|-----|-----|------|------|------|------|
| 결제 리팩토링 | 3.2 | 4.5 | 4.0 | 4.0 | 4.0 | 3.0 | 2.0 | 1.0 | -   | -    | -    | -    | 25.7 |
| 알림 신규     | 1.8 | 2.0 | -   | -   | -   | -   | -   | -   | -   | -    | -    | -    |  3.8 |
| **월 합계**   | **5.0** | **6.5** | **4.0** | **4.0** | **4.0** | **3.0** | **2.0** | **1.0** | **-** | **-** | **-** | **-** | **29.5** |

> `-` = 투입 없음(0.0). 가독성을 위해 빈 셀 대신 `-` 사용.

---

## 2. 팀 부하 모니터링 (Capacity vs Demand)

**가정**: 40명 × 가동률 0.85 = **월간 가용 M/M 34.0**
(가정 변경 시 [_rules/conventions.md](./_rules/conventions.md) 의 Capacity 섹션 우선 수정)

| 구분 | 1월 | 2월 | 3월 | 4월 | 5월 | 6월 | 7월 | 8월 | 9월 | 10월 | 11월 | 12월 |
|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|------|------|------|
| Capacity | 34.0 | 34.0 | 34.0 | 34.0 | 34.0 | 34.0 | 34.0 | 34.0 | 34.0 | 34.0 | 34.0 | 34.0 |
| Demand   |  5.0 |  6.5 |  4.0 |  4.0 |  4.0 |  3.0 |  2.0 |  1.0 |  0.0 |  0.0 |  0.0 |  0.0 |
| **부하율** | **15%** | **19%** | **12%** | **12%** | **12%** | **9%** | **6%** | **3%** | **0%** | **0%** | **0%** | **0%** |
| 경고 | | | | | | | | | | | | |

> 부하율 ≥ 100%: `⚠️` 표기 + 리더 채널 공유 필수
> 부하율 ≥ 80%: `🟡` 표기 (사전 경계)
> 위 예시는 샘플 프로젝트 2개 기준이라 부하율이 낮음. 실제 운영 시 다수 프로젝트 합산.

### 부하 추이 시각화 (Mermaid)

```mermaid
%%{init: {'theme':'default'}}%%
gantt
    title 2026년 Demand (참고: 월별 막대 길이는 M/M 비례, Capacity 기준선 34.0)
    dateFormat YYYY-MM
    axisFormat %m월
    section Demand
    1월 5.0 M/M  :d1, 2026-01, 1M
    2월 6.5 M/M  :d2, 2026-02, 1M
    3월 4.0 M/M  :d3, 2026-03, 1M
    4월 4.0 M/M  :d4, 2026-04, 1M
    5월 4.0 M/M  :d5, 2026-05, 1M
    6월 3.0 M/M  :d6, 2026-06, 1M
    7월 2.0 M/M  :d7, 2026-07, 1M
    8월 1.0 M/M  :d8, 2026-08, 1M
```

> 위 Mermaid는 일정 표현용 보조 시각화. 정량 비교는 위 부하율 표를 정본으로 본다.
> (참고: GitLab 환경에 따라 `xychart-beta` 가 렌더링 가능하면 라인+막대 조합이 더 효과적)

---

## 3. 멤버 가동 현황 (유휴 리소스)

> **기준**: 각 월 시점에서 *그 월에 활성이었던* 프로젝트의 `members` 필드. 종료(`done`)·취소(`drop`)된 프로젝트도 활성 기간 동안에는 가동 멤버로 집계.
> **분모**: [_rules/team.md](./_rules/team.md) 의 명단 (현재 샘플 15명, 실제 40명 예정).
>
> 참고: `members` 수 ≠ `monthly_mm`. M/M은 가동률 가중 합계, members는 누가 참여했는지의 명단.

### 월별 가동/유휴 명수

| 구분 | 1월 | 2월 | 3월 | 4월 | 5월 | 6월 | 7월 | 8월 | 9월 | 10월 | 11월 | 12월 |
|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|------|------|------|
| 전체 | 17 | 17 | 17 | 17 | 17 | 17 | 17 | 17 | 17 | 17 | 17 | 17 |
| 가동 |  6 |  6 |  4 |  4 |  4 |  4 |  4 |  4 |  0 |  0 |  0 |  0 |
| 유휴 | 11 | 11 | 13 | 13 | 13 | 13 | 13 | 13 | 17 | 17 | 17 | 17 |
| **가동률** | **35%** | **35%** | **24%** | **24%** | **24%** | **24%** | **24%** | **24%** | **0%** | **0%** | **0%** | **0%** |

> 가동률이 30% 이하로 오래 유지되면 신규 프로젝트 캐파 여유 신호.

### 멤버별 참여 매트릭스

각 셀: 해당 월에 참여 중인 프로젝트 ID. 빈 셀(`-`)이면 유휴.

| 멤버 | 주 도메인 | role | 1월 | 2월 | 3월 | 4월 | 5월 | 6월 | 7월 | 8월 | 9월~12월 |
|------|---------|------|-----|-----|-----|-----|-----|-----|-----|-----|---------|
| finn | 인프라 | sub-org-lead | -   | -   | -   | -   | -   | -   | -   | -   | - |
| emmett | 지급결제 | sub-org-lead | -   | -   | -   | -   | -   | -   | -   | -   | - |
| chris.k | 수신 | | -   | -   | -   | -   | -   | -   | -   | -   | - |
| emma.l | 수신 | | -   | -   | -   | -   | -   | -   | -   | -   | - |
| jay.s | 수신 | | -   | -   | -   | -   | -   | -   | -   | -   | - |
| mike.p | 여신 | | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | - |
| eunice.jo | 여신 | | -   | -   | -   | -   | -   | -   | -   | -   | - |
| susan.j | 지급결제 | | payment-refactor 👑 | payment-refactor 👑 | payment-refactor 👑 | payment-refactor 👑 | payment-refactor 👑 | payment-refactor 👑 | payment-refactor 👑 | payment-refactor 👑 | - |
| peter.c | 지급결제 | | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | - |
| nicole.n | 지급결제 | | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | payment-refactor | - |
| jamie.h | 알림 | | notification 👑 | notification 👑 | -   | -   | -   | -   | -   | -   | - |
| brian.ka | 인증 | | notification | notification | -   | -   | -   | -   | -   | -   | - |
| sophie.y | 검색 | | -   | -   | -   | -   | -   | -   | -   | -   | - |
| daniel.kw | 검색 | | -   | -   | -   | -   | -   | -   | -   | -   | - |
| dale.li | 인프라 | | -   | -   | -   | -   | -   | -   | -   | -   | - |
| henry.b | 인프라 | | -   | -   | -   | -   | -   | -   | -   | -   | - |
| ryan.r | 정산 | | -   | -   | -   | -   | -   | -   | -   | -   | - |

> 👑 = owner(리드). 일반 참여자는 표기 없음. `role` 컬럼이 `sub-org-lead` 인 멤버(finn, emmett)는 standings 참석자 — 프로젝트 직접 투입은 별개.

### 현재 시점(2026-05) 유휴 멤버 명단

도메인별로 묶어 신규 프로젝트 매칭에 활용:

| 도메인 | 유휴 멤버 | 인원 |
|--------|----------|------|
| 수신     | chris.k, emma.l, jay.s | 3 |
| 여신     | eunice.jo | 1 |
| 지급결제 | emmett (sub-org-lead) | 1 |
| 알림     | jamie.h | 1 |
| 인증     | brian.ka | 1 |
| 검색     | sophie.y, daniel.kw | 2 |
| 인프라   | dale.li, henry.b, finn (sub-org-lead) | 3 |
| 정산     | ryan.r | 1 |
| **합계** | | **13** |

> 지급결제 도메인은 4명 중 3명(susan.j, peter.c, nicole.n)이 payment-refactor에 투입. emmett은 sub-org-lead 로 standings·관리 업무 중심이므로 신규 프로젝트 투입 시 일반 멤버 우선.

---

## 4. 빠른 진단 체크리스트

대시보드 갱신 시 다음을 확인:

- [ ] §1 매트릭스의 프로젝트 행이 `projects/` + `projects/done/*/` + `projects/drop/*/` + `projects/pending/*/` + `projects/inbox/` 전체와 일치하는가 (누락 없는지)
- [ ] 모든 프로젝트의 frontmatter 합계가 §1 매트릭스 행과 일치하는가
- [ ] 부하율 100% 초과 월이 있는가 → 있으면 슬랙 공유
- [ ] 부하율 30% 미만 월이 길게 이어지는가 → 신규 프로젝트 캐파 여유 확인
- [ ] 미래 월 예상치가 현 시점 정보와 부합하는가
- [ ] §5 인덱스의 status 가 frontmatter `status` 및 *폴더 위치* 와 일치하는가 (둘 다 동기 — `_rules/conventions.md` 참조)
- [ ] 프로젝트 `members` 가 [_rules/team.md](./_rules/team.md) 의 이름과 정확히 일치하는가 (오타·이동·퇴사 반영)
- [ ] 특정 도메인의 유휴 멤버가 0명이면서 동일 도메인 신규 프로젝트가 대기 중인 경우 우선 처리
- [ ] 본 파일명의 주차(`YYYY-MM-Nw`) 가 ISO 8601 기준 *오늘 주차* 와 일치하는가 (불일치면 새 파일 생성하고 본 파일은 `dashboards/YYYY-MM/` 로 이동)

---

## 5. 프로젝트 인덱스 (상태별)

> 폴더 위치 = 상태. status 필드와 폴더는 항상 동기 (`_rules/conventions.md` 참조).

### 🟢 진행 중 (in-progress) — `projects/`

| ID | 프로젝트명 | 도메인 | Owner | Members (수) | 기간 | 링크 |
|----|----------|--------|-------|--------------|------|------|
| `payment-refactor` (샘플) | 결제 리팩토링 | 지급결제 | susan.j | susan.j, peter.c, nicole.n, mike.p (4) | 2026-01 ~ 2026-08 | [📄](./projects/sample_payment-refactor.md) |

### 🟡 진행 예정 (planned) — `projects/inbox/`

(없음)

### ⏸ 일시중단 (on-hold) — `projects/pending/YYYY-MM/`

(없음)

### ✅ 완료 (done) — `projects/done/YYYY-MM/`

| ID | 프로젝트명 | 도메인 | Owner | Members (수) | 기간 | 위치 | 링크 |
|----|----------|--------|-------|--------------|------|------|------|
| `notification` (샘플) | 알림 신규 채널 도입 | 알림 | jamie.h | jamie.h, brian.ka (2) | 2026-01 ~ 2026-02 | `projects/done/2026-02/` | [📄](./projects/done/2026-02/sample_notification.md) |

### ❌ 취소 (cancelled) — `projects/drop/YYYY-MM/`

(없음)
