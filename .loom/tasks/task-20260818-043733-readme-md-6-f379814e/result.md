# 결과

## 요약

루트 `README.md`의 6개 체크리스트 섹션(터미널/권한, Docker 기초, Dockerfile/네트워크, 데이터 영속성, Git/GitHub, 트러블슈팅)을 각각 독립 폴더로 분리했습니다.

## 변경 내용

- 폴더 생성 및 콘텐츠 이전
  - `01-terminal-permissions/README.md` — "1. 터미널 조작 및 권한 관리" 상세 내용 + `images/` (mkdir_prc.png, cp_prc.png, mv_prc.png, rm_prc.png, cat_prc.png, touch_prc.png)
  - `02-docker-basics/README.md` — "2. Docker 설치 및 기본 컨테이너 운영" 상세 내용 (이미지 없음)
  - `03-dockerfile-network/README.md` — "3. Dockerfile 빌드 및 네트워크(포트 매핑)" 상세 내용 + `images/` (mkdir_dockerfile.png, port_mapping_prc.png)
  - `04-data-persistence/README.md` — "4. 데이터 저장 및 영속성 (Mount & Volume)" 상세 내용 (이미지 없음)
  - `05-git-github/README.md` — "5. Git & GitHub 연동" 상세 내용 (이미지 없음)
  - `06-troubleshooting/README.md` — "6. 문제 해결 및 보안" 상세 내용 (이미지 없음)
- 스크린샷은 `git mv`로 루트 `images/`에서 각 섹션 폴더의 `images/`로 이동했으며, 문서 내 상대경로(`images/파일명.png`)는 변경 없이 그대로 유효합니다(파일과 참조가 같은 폴더에 함께 위치하므로).
- 루트 `README.md`는 프로젝트 개요, 실행 환경, 수행 항목 체크리스트만 남기고 상세 검증 로그(구 "📝 검증 방법" 섹션, 원본 79~728행)를 제거했습니다. 체크리스트의 각 섹션 제목이 해당 폴더 `README.md`로의 마크다운 링크로 바뀌었습니다.
- 루트 `images/` 디렉토리는 내용물이 모두 이동해 자연히 사라졌습니다(Git은 빈 디렉토리를 추적하지 않음).

## 검증

- 루트 `README.md`의 6개 링크(`](0N-.../README.md)`) 모두 실제 파일 존재 확인 완료.
- 각 섹션 폴더 내 이미지 링크(`![...](images/...)`) 모두 실제 파일 존재 확인 완료 (`01-terminal-permissions` 6건, `03-dockerfile-network` 2건).
- 원본과 새 구조의 `✅` 마커 개수(63개)가 정확히 일치해 본문 유실이 없음을 확인.
- `docker-test/` 등 6개 섹션과 무관한 파일/디렉토리는 변경하지 않음(범위 외 유지).

## 남은 위험 / 다음 행동

- 스크린샷 촬영이나 신규 콘텐츠 추가는 이번 Task 범위 밖이라 수행하지 않았습니다.
- 브라우저 렌더링 육안 확인은 미수행(파일시스템 경로 대조로 검증을 대체함) — 필요 시 GitHub에서 렌더링 프리뷰로 최종 확인 권장.
