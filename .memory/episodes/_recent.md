# Recent Episodes (rolling 7-day)

<!-- last_updated: 2026-05-31 -->

## Daily Index

- [2026-05-30](daily/2026-05-30.md) — Sprint 79-89 완료 (통합 테스트 시리즈 +46 tests; HwpxFixture 다중 섹션)
- [2026-05-31](daily/2026-05-31.md) — Sprint 90-97 + 프로젝트 마무리 (CI 구성, GitHub push, Sprint Completion Gate 전역 규칙)

## Still Open

- 없음. hwp2md는 이슈가 들어올 때까지 대기 상태.
- [2026-05-22] 관(subsection) 감지 — BLOCKER 유지 (픽스처 확보 시 재개)

## Key Findings (2026-05-31)

- **Sprint Completion Gate 전역 규칙 추가** (`~/.claude/rules/agents.md`): 동일 유형 3회 연속 → 중단, 목표 도달 → 릴리즈 전환
- hwp2md Sprint 79-97: 19개 스프린트 중 대부분 패딩 — 이 사례가 규칙의 Why 근거
- conversion-bug CI: issue template + GitHub Actions 자동 검증 구성 완료
