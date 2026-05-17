---
# 신규 프로젝트 작성 시 본 파일을 복사. 배치 폴더는 status 에 따라:
#   - status: planned     → projects/inbox/<id>.md
#   - status: in-progress → projects/<id>.md
# 상태 전환 시 폴더 이동도 동반 (_rules/conventions.md "status 값 & 폴더 매핑").
id: <project-id-kebab-case>
name: <프로젝트 한글명>
domain: <_rules/domains.md 의 enum 값 중 하나>
status: planned          # planned | in-progress | on-hold | done | cancelled
owner: <리드 개발자 영문 alias>    # ../_rules/team.md 의 이름 중 하나 (예: kenny.k)
members:                  # 리드 포함 전체 참여 개발자 영문 alias. 프로젝트 기간 내 고정.
  - <리드 영문 alias>
  - <참여 개발자 영문 alias>
stakeholders:
  - <관련 조직/담당자>
start: 2026-MM
end:   2026-MM           # 미정이면 TBD
goal: <한 줄 목표>

# 월별 투입 M/M (프로젝트 총합)
# - 과거: 실제 투입된 M/M
# - 미래: 현 시점의 예상 투입 M/M
# - 투입 없음: 0.0
# - members 수와는 별개. M/M은 가동률 가중 합계, members는 누가 참여했는지의 명단.
monthly_mm:
  2026-01: 0.0
  2026-02: 0.0
  2026-03: 0.0
  2026-04: 0.0
  2026-05: 0.0
  2026-06: 0.0
  2026-07: 0.0
  2026-08: 0.0
  2026-09: 0.0
  2026-10: 0.0
  2026-11: 0.0
  2026-12: 0.0
---

## 개요

<프로젝트가 무엇을 해결하는지 2~3줄로>

## 주요 마일스톤

| 일자 | 마일스톤 | 상태 |
|------|---------|------|
| 2026-MM-DD | <마일스톤> | ⏳ / ✅ / ❌ |

## 월별 M/M 요약

| 월 | M/M | 비고 |
|----|-----|------|
| 2026-01 | - | |
| 2026-02 | - | |

> frontmatter `monthly_mm` 과 동기화. 사람이 읽기 쉽도록 본문에도 둠.

## 변경 이력

| 일자 | 변경 내용 | 사유 | 작성자 |
|------|----------|------|--------|
| YYYY-MM-DD | M/M 증액 +1.0 (2026-MM) | <변경 사유> | <이름> |
| YYYY-MM-DD | members 변경: +<신규>, -<제외> | <사유> | <이름> |

## 참고자료

- [관련 위키/스펙 링크]
- [관련 MR/이슈 링크]
