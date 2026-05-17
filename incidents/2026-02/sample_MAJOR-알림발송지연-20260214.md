---
title: 알림발송지연
level: MAJOR
emergency_deploy: false
domain: 알림
incident_commander: jamie.h
occurred_at: 2026-02-14 10:15
detected_at: 2026-02-14 10:28
resolved_at: 2026-02-14 10:58
related_project: notification
wiki_url: https://wiki.example.com/incidents/notification-queue-delay-20260214
---

# 알림발송지연

## 개요

2026-02-14 10:15~10:58 (약 43분간) 알림 발송 큐 정체로 발송 지연 발생. 대기 알림 약 **10만 건** 누적, 평균 발송 지연 22분. 큐 worker 재시작으로 30분 내 해소.

## 상세 내용

상세 타임라인·큐 정체 원인 분석은 wiki 참조: [알림발송 큐 지연 분석 문서](https://wiki.example.com/incidents/notification-queue-delay-20260214)

## 재발방지대책

| 대책 | 담당 | 마감 | 상태 |
|------|------|------|------|
| 큐 길이 모니터링 임계치 하향 (50k → 20k) + 알림 강화 | jamie.h | 2026-02-21 | done |
| Worker 자동 재시작 hook 도입 | brian.ka | 2026-02-28 | done |
| 부하 테스트 시나리오에 대량 알림 케이스 추가 | jamie.h | 2026-03-15 | done |
