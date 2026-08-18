# 👫 프로젝트 개요 (미션 목표 요약)
개발은 환경을 세팅하는 것이 가장 기초적인 부분이다!

이번 프로젝트 미션에서는 터미널로 작업 디렉토리와 권한을 정리한 뒤,
Docker를 설치 및 점검한다. 또한 간단한 웹서버를 Dockerfile로 컨테이너화하고,
포트 매핑으로 접속을 확인하며, 바인드 마운트/볼륨으로 "변경 반영"과 "데이터 영속성"을 직접 검증한다.

🚨 단순히 따라치는 것이 아닌 실행 결과(로그/접속/데이터 유지)로 핵심 흐름을 확인하자!

-> 이미지와 컨테이너의 분리, 격리된 실행 환경, 포트-스토리지 연결 방식이라는 구조적 원칙을 적용해
"왜 이런 설계가 필요한지" 설명 할 수 있어야 한다.

# 🖥️ 실행 환경
## OS/쉘/터미널/Docker
### OS
```
$ sw_vers
ProductName:		macOS
ProductVersion:		15.7.4
BuildVersion:		24G517
```
### 쉘
- echo: 출력하라는 의미
- bin: 바이너리의 줄임말로, 실행 가능한 프로그램들이 모여있는 폴더
- 맨 앞에 있는 \$는 프롬프트를 의미하지만 단어 바로 앞에 붙은 $는 변수의 값을 의미
```
$ echo $SHELL
/bin/zsh
```
### 터미널
- mac-os 기본 터미널

### Docker
- sudo를 통한 관리자 실행이 불가능하여, orbstack 실행 후 터미널에서 명령어 입력
- build 뒤의 문자는 커밋 해시를 의미
```
$ docker --version
Docker version 28.5.2, build ecc6942
```

## Git 버전
```
$ git --version
git version 2.53.0
```
# 📌 수행 항목 체크리스트

### [1. 터미널 조작 및 권한 관리](01-terminal-permissions/README.md)
- [x] 터미널 기본 조작 (pwd, ls, cd, mkdir, cp, mv, rm, cat, touch)
- [x] 파일 권한 변경 실습 및 전/후 비교 (chmod, 755/644 의미 파악)
- [x] 경로(절대/상대) 및 권한 핵심 개념 문서화

### [2. Docker 설치 및 기본 컨테이너 운영](02-docker-basics/README.md)
- [x] Docker 설치 및 데몬 상태 점검 (`docker --version`, `docker info`)
- [x] Docker 기본 운영 명령 수행 (`images`, `ps -a`, `logs`, `stats`)
- [x] `hello-world` 컨테이너 실행 검증
- [x] `ubuntu` 컨테이너 진입 후 명령 수행 및 종료/유지(exit vs detach) 차이 정리

### [3. Dockerfile 빌드 및 네트워크(포트 매핑)](03-dockerfile-network/README.md)
- [x] 베이스 이미지 선정 및 커스텀 Dockerfile 작성
- [x] Dockerfile 커스텀 이미지 빌드 및 실행 (`docker build`, `docker run`)
- [x] 포트 매핑 접속 검증 2회 (브라우저 주소창/curl 응답 캡처 및 로그 남기기)

### [4. 데이터 저장 및 영속성 (Mount & Volume)](04-data-persistence/README.md)
- [x] 바인드 마운트 설정 및 호스트 파일 수정 전/후 실시간 반영 비교 검증
- [x] Docker 볼륨 생성, 컨테이너 연결 및 컨테이너 삭제 전/후 데이터 영속성 검증

### [5. Git & GitHub 연동](05-git-github/README.md)
- [x] Git 사용자 정보 및 기본 브랜치 설정 (`git config --list`)
- [x] VSCode와 GitHub 계정 연동 및 원격 저장소 푸시 완료
- [x] Git vs GitHub 역할 차이 정리

### [6. 문제 해결 및 보안](06-troubleshooting/README.md)
- [x] 트러블슈팅 기록 2건 이상 작성 (문제 → 원인 가설 → 확인 → 해결)
- [x] 민감 정보(인증 토큰, 개인정보 등) 마스킹 점검 완료
---
