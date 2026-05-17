---
title: 결제PG장애
level: CRITICAL
emergency_deploy: true
domain: 지급결제
incident_commander: susan.j
occurred_at: 2026-05-13 14:32
detected_at: 2026-05-13 14:35
resolved_at: 2026-05-13 16:10
related_project: payment-refactor
wiki_url: https://wiki.example.com/incidents/payment-pg-outage-20260513
---

# 결제PG장애

## 개요

2026-05-13 14:32~16:10 (약 1시간 38분간) 결제 PG 외부 시스템 응답 지연으로 결제 시도 실패율 최대 **35%** 발생. 약 12,000건 결제 실패, 매출 영향 추정 약 2.3억원.

## 상세 내용

상세 타임라인·근본원인 분석·복구 절차는 wiki 참조: [결제PG장애 분석 문서](https://wiki.example.com/incidents/payment-pg-outage-20260513)

## 재발방지대책

| 대책 | 담당 | 마감 | 상태 |
|------|------|------|------|
| PG fallback 라우팅 자동 전환 구현 (현재 수동) | susan.j | 2026-05-30 | in-progress |
| 외부 의존성 응답시간 모니터링 임계치 추가 | finn | 2026-06-15 | open |
| PG 장애 대응 runbook 갱신·훈련 | emmett | 2026-06-30 | open |
