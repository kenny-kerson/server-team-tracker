# 서버개발팀 명단

> 마지막 갱신: 2026-05-17
> 현재 인원: **17명 (샘플 데이터)** — 실제 40명으로 교체 예정.
>
> 본 파일은 프로젝트 frontmatter 의 `owner`·`members` 필드 값을 통제하는 **이름 사전**. (`domains.md` 와 동일한 역할)
> 추가·이동·퇴사 발생 시 MR 로 갱신. 갱신 후 root 의 현 주차 대시보드 (`(SAMPLE_)DASHBOARD_<YYYY-MM-Nw>.md`) 의 §3 멤버 가동 현황을 재계산한다.
> 주 도메인 값은 [`domains.md`](./domains.md) 의 enum 만 사용.
> 이름은 팀 컨벤션에 따라 영문 alias (예: `kenny.k`) 로 표기.
> `role` 컬럼은 선택 — 비어 있으면 일반 멤버.

## 멤버 명단

| 이름 | 주 도메인 | role |
|------|----------|------|
| finn | 인프라 | sub-org-lead |
| emmett | 지급결제 | sub-org-lead |
| chris.k | 수신 | |
| emma.l | 수신 | |
| jay.s | 수신 | |
| mike.p | 여신 | |
| eunice.jo | 여신 | |
| susan.j | 지급결제 | |
| peter.c | 지급결제 | |
| nicole.n | 지급결제 | |
| jamie.h | 알림 | |
| brian.ka | 인증 | |
| sophie.y | 검색 | |
| daniel.kw | 검색 | |
| dale.li | 인프라 | |
| henry.b | 인프라 | |
| ryan.r | 정산 | |

> `role` = `sub-org-lead` 인 멤버는 **standings 회의 참석자**. 자세한 standings 운영은 [`conventions.md`](./conventions.md) 의 "스탠딩 회의 기록 (standings) 운영 규칙" 참조.

## 도메인별 인원 분포 (자동 산출용 참고)

| 도메인 | 인원 |
|--------|------|
| 수신 | 3 |
| 여신 | 2 |
| 지급결제 | 4 |
| 알림 | 1 |
| 인증 | 1 |
| 검색 | 2 |
| 인프라 | 3 |
| 정산 | 1 |
| **합계** | **17** |

## sub-org 구조 (현재)

| sub-org-lead | 주관 도메인 영역 |
|--------------|------------------|
| finn         | 인프라·플랫폼 계열 |
| emmett       | 지급결제·비즈니스 도메인 계열 |
