---
title: <장애명 — 한글 가능, 본문 # 헤더와 일치>
level: <CRITICAL | MAJOR | MINOR | LOW>     # _rules/conventions.md "장애기록" 섹션 enum
emergency_deploy: false                       # true = 긴급배포 발생, false = 미발생
domain: <_rules/domains.md enum 중 하나>     # 관련 도메인 (선택)
incident_commander: <영문 alias>             # _rules/team.md 영문 alias
occurred_at: 2026-MM-DD HH:MM                 # 발생 일시 (분 단위까지)
detected_at: 2026-MM-DD HH:MM                 # 인지 일시
resolved_at: 2026-MM-DD HH:MM                 # 해결 일시
related_project: <project-id 또는 비움>       # 선택, projects/ 의 id 또는 done/drop 의 id
wiki_url: https://wiki.example.com/...        # 상세 분석 위키 URL
---

# <장애명>

> 사용법: 본 파일을 복사 → `incidents/<발생 YYYY-MM>/<level>-<장애명>-<YYYYMMDD>.md` 로 저장.
> 샘플 단계는 `sample_` prefix.
> 신규 생성 시 `incidents/_stats.md` 의 월별 표·레벨별 비중·도메인별 분포도 *동시 갱신*.

## 개요

<2~3줄 요약: 무엇이 / 언제 / 영향 범위>

## 상세 내용

상세 타임라인·근본원인·영향 분석은 wiki 참조: <위 frontmatter `wiki_url` 의 링크 노출>

## 재발방지대책

| 대책 | 담당 | 마감 | 상태 |
|------|------|------|------|
| <대책 내용> | <영문 alias> | YYYY-MM-DD | open / in-progress / done / cancelled |

> 대책 항목은 본 파일 내에만 추적 (현재). cross-file 집계 도입은 `_rules/roadmap.md` 보류 항목 참조.
