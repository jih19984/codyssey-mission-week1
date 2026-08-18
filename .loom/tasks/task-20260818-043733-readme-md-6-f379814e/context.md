# Context

## Loom 코드 계약

아래 항목은 Loom 코드에 고정된 runtime 동작 계약입니다. 관련 흐름을 바꾸기 전 `loom contract show <id>`로 확인합니다.

- `task-execution`: Task 실행 전 prompt/context/previous-results에 들어가는 입력 경계입니다. 명령: `loom contract show task-execution`. Source: `loom/application/context_pack.py`, `loom/application/team_policy.py`
- `done-guardrail`: Task를 DONE으로 인정하기 전에 필요한 산출물과 상태 전이를 검증하는 계약입니다. 명령: `loom contract show done-guardrail`. Source: `loom/application/services.py`

## Project Memory

# codyssey-mission-week1

Loom 프로젝트 메모리 루트입니다.

이 파일은 `loom init`으로 생성되며 `loom analyze-repo`로 보강할 수 있습니다.

## Workspace Policy

- Output language: `ko`
- Agent provider: `claude`
- Agent model: `adapter-default`
- Reasoning effort: `adapter-default`
- Required branch: `develop`
- Dirty branch switch: `blocked`
- Commit policy: `manual`
- Include `.loom` metadata in Git: `yes`
- Read-only parallel execution: `allowed`
- Validation environment: `auto`
- Previous Task result limit: `2`
- Workspace required docs: -
- Loom fixed guardrails and verified Team required policies take precedence over this Workspace Policy.

## Job

- Title: README 문서 구조 개편
- Goal: 체크리스트 기반의 단일 README.md를 섹션별 독립 폴더 구조로 재구성하여 각 섹션의 설명과 스크린샷을 함께 관리하고, 문서 탐색성과 유지보수성을 높인다.
- Branch: develop
- Task count: `1`

## Task

- Title: README.md를 6개 체크리스트 섹션별 폴더로 분리하고 이미지 경로 갱신
- Description: 루트 README.md의 6개 체크리스트 섹션(터미널 권한, Docker 기초, Dockerfile/네트워크, 데이터 영속성, Git/GitHub, 트러블슈팅)을 각각 01-terminal-permissions/, 02-docker-basics/, 03-dockerfile-network/, 04-data-persistence/, 05-git-github/, 06-troubleshooting/ 폴더로 이동합니다. 각 폴더에는 해당 섹션 설명과 관련 스크린샷(images/ 하위 파일)을 함께 배치하고, 이미지 참조 경로(예: images/mkdir_prc.png)를 새 폴더 구조에 맞게 전부 갱신합니다. 루트 README.md는 프로젝트 개요와 각 폴더로의 링크만 남기도록 축소합니다.
- Expected output: 1) 6개 섹션 폴더가 모두 생성되고 각 폴더에 해당 섹션 설명 파일(예: README.md)과 관련 스크린샷이 배치됨. 2) 각 폴더 내 문서의 이미지 참조 경로가 새 위치 기준으로 정확히 갱신됨. 3) 루트 README.md가 프로젝트 개요 + 6개 폴더로의 링크 목록으로 축소됨.
- Done condition: 루트 README에서 6개 폴더로의 링크가 모두 정상 동작하고, 각 폴더 문서 내 이미지 링크가 하나도 깨지지 않았으며, 원래 루트 README에 있던 6개 섹션 내용이 대응 폴더로 완전히 이전된 상태.
- In scope: 6개 섹션 내용의 폴더별 분리 이동, 관련 스크린샷 재배치, 이미지 참조 경로 전체 갱신, 루트 README를 개요+링크 형태로 축소.
- Out of scope: 섹션 분리 목적 외의 본문 내용 수정/재작성, 새로운 스크린샷 촬영이나 신규 콘텐츠 추가, CI/빌드/기타 저장소 설정 변경, 이 6개 섹션과 무관한 다른 문서 작업.
- Validation hint: 루트 README.md의 상대경로 링크(각 폴더 README)와 각 폴더 문서 내 이미지 상대경로가 실제 파일 시스템 경로와 일치하는지 확인. 마크다운 링크/이미지 경로를 grep한 뒤 대응 파일이 실제로 존재하는지 대조하고, 가능하면 마크다운 프리뷰나 브라우저에서 렌더링해 깨진 링크가 없는지 육안 확인.
- Required docs: -
- Memory refs: -
- Document outputs: -
- Document output exceptions: -
- Source proposal: `proposal-20260818-043520-readme-md-8a7372e6`
- Status: PENDING
- Assigned agent: -

## Advisor Source Prompt

현재 프로젝트의 폴더 구조를 정의해주세요.

## Inclusion Policy

- Mandatory execution files: `prompt.md`, `context.md`, and `previous-results.md`.
- Always included: project memory, current Job/Task metadata, and Job notes.
- Previous results: up to the latest 2 recorded results from earlier Tasks in this Job.
- Job context refs: explicit Job-scoped references selected by the controlling agent or user.
- Task required docs: mandatory Task-scoped documents; missing refs block validation and execution.
- Task memory refs: mandatory Task-scoped workflow memory references; missing or non-memory refs block validation and execution.
- Repository documents, validation documents, and skill rules: included only through explicit Job context refs, Task required docs, or Task memory refs.
- Verified Team Policy Snapshot: included before Active Memory; required policy cannot be overridden by lower-priority context.
- Active workflow memory with an `always` category is included automatically while its status is `ACTIVE`.
- `task_selected` and `reference_only` memory is included only through explicit Task memory refs.
- Consumed proposals, rejected proposals, resolved memory, superseded memory, and archived memory are excluded.
- Unreferenced repository files and results from other Jobs are not included.
- `AGENTS.md` and `CLAUDE.md` remain session-level controlling-agent entrypoints and are not treated as task context artifacts by default.

## Job Notes

# Notes

## Context References

No explicit context references recorded for this job.

## Required Documents and Memory

No task-level required docs or memory refs recorded.

## Verified Team Policies

No verified Team Policy Snapshot is active.

## Active Workflow Memory

### 미션 문서는 체크리스트 항목 단위 폴더 구조로 구성

- ID: `memory-20260818-043557-memory-cf81b837`
- Type: `principles`
- Category: `principle`
- Source proposal: `proposal-20260818-043520-proposal-46eb1e40`

미션 README의 체크리스트 섹션과 1:1로 매핑되는 폴더 구조(예: 01-xxx/, 02-xxx/ 형태)를 사용하면 채점자나 협업자가 항목별 증거(설명 + 스크린샷)를 빠르게 확인할 수 있습니다. 이후 주차 미션이 추가될 때도 동일한 패턴(체크리스트 섹션 → 번호 매긴 폴더 → 루트 README는 개요/링크만 유지)을 반복 적용합니다.

### README를 미션 체크리스트 6개 섹션 기준 폴더로 분리하기로 결정

- ID: `memory-20260818-043558-readme-6-25824c48`
- Type: `decisions`
- Category: `decision`
- Source proposal: `proposal-20260818-043520-readme-6-063545e7`

Workflow Advisor가 제안한 안 중 '미션 체크리스트 기준 주제별 폴더 분리'를 채택했습니다. 현재 README.md가 터미널/권한, Docker 기본 운영, Dockerfile·네트워크, 데이터 영속성, Git·GitHub, 문제해결 6개 섹션을 하나의 긴 문서에 담고 있어 특정 항목(chmod 실습, 볼륨 영속성 검증 등)을 찾기 어렵다는 문제를 해결하기 위함입니다. 01-terminal-permissions/ ~ 06-troubleshooting/ 폴더를 만들고 각 폴더에 해당 섹션 설명과 관련 스크린샷(images/ 하위)을 배치하며, 루트 README.md는 개요와 각 폴더 링크만 남깁니다. 트레이드오프로 기존 README 라이팅, 이미지 경로(images/mkdir_prc.png 등) 전면 갱신이 필요하고, 폴더가 늘어나 단일 파일 탐색을 선호하는 협업자에게는 탐색 비용이 늘 수 있음을 감수했습니다. 이 변경은 Loom Job/Task나 Memory 계약(workflow-advisor, workflow-memory)에 영향을 주지 않는 순수 로컬 문서/자산 재배치입니다.
