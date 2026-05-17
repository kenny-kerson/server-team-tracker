# 미해결 Action Items 집계

> 모든 standing 기록 파일의 `open`/`in-progress` AI 를 cross-file 집계.
> AI 가 `done`/`cancelled` 되면 본 파일에서 **제거**. 원본 standing 파일에는 상태와 종료일 그대로 보존.
> 자동화 후보 — `_rules/roadmap.md` 보류 ① 자동집계 시 본 파일도 생성 대상.
>
> 마감 임박순(D-3 이내 강조) + 도출일 역순 정렬.

## 현재 미해결 (open / in-progress)

| AI ID | 도출일 | 소유자 | 마감 | 상태 | 도메인/영역 | 내용 | 원본 |
|-------|--------|--------|------|------|------------|------|------|
| AI-2026-05-03 | 2026-05-14 | kenny.k | 2026-05-30 | open | 캐파 | Q3 신규 프로젝트 도메인 매핑 초안 | [📄](./sample_standing-2026-05.md#2026-05-14-목) |
| AI-2026-05-02 | 2026-05-13 | emmett | 2026-05-23 | in-progress | 지급결제 | PG 연동 문서 보강 (payment-refactor PoC 대상) | [📄](./sample_standing-2026-05.md#2026-05-13-수) |
| AI-2026-05-01 | 2026-05-13 | finn | 2026-05-20 | in-progress | 인프라 | DB 클러스터 모니터링 메트릭 추가 (Grafana 대시보드) | [📄](./sample_standing-2026-05.md#2026-05-13-수) |

## 통계

- 미해결: **3건**
- 소유자별: finn 1 · emmett 1 · kenny.k 1
- 도메인/영역별: 인프라 1 · 지급결제 1 · 캐파 1
- 마감 임박 (D-3 이내, 기준 2026-05-17): 없음
- 마감 초과: 없음

## 운영 규칙

- 신규 AI 도출 시: 원본 standing 파일에 행 추가 + 본 표에도 추가
- 상태 변경(in-progress 등) 시: 원본 + 본 표 모두 갱신
- AI 종료(done/cancelled) 시: 원본에 상태·종료일 기록 → 본 표에서 *행 제거*
- AI ID 형식: `AI-YYYY-MM-NN` (NN = 해당 월 내 시퀀스, 2자리)
