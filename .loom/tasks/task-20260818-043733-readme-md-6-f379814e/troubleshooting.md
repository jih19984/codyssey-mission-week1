# 트러블슈팅

## 문제: `loom task run` 실행 시 develop 브랜치 전환 실패

- 문제: `loom task run task-20260818-043733-readme-md-6-f379814e` 최초 실행 시 "현재 `main` 브랜치에 커밋되지 않은 변경이 있어 `develop` 브랜치로 전환할 수 없습니다" 오류로 실행이 차단됨.
- 원인 가설: `main` 브랜치에 Loom 초기화 산출물(`.loom/`, `AGENTS.md`, `CLAUDE.md`)이 미추적 상태로 남아 있었고, Workspace Policy(`Dirty branch switch: blocked`)가 이를 감지해 브랜치 전환을 막았을 것이다.
- 확인: `git status`로 해당 3개 항목이 미추적 파일임을 확인.
- 해결: 사용자에게 처리 방식(커밋 vs stash)을 확인한 뒤, 사용자가 선택한 "main에 커밋 후 진행" 방식에 따라 해당 파일들을 `main`에 커밋(`b04619c`)한 뒤 `loom task run`을 재실행해 정상적으로 `develop` 브랜치로 전환되고 세션이 열림.

이 외 Task 수행 중 추가 실패나 블로커는 없었습니다.
