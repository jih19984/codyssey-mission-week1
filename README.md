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

### 1. 터미널 조작 및 권한 관리
- [x] 터미널 기본 조작 (pwd, ls, cd, mkdir, cp, mv, rm, cat, touch)
- [x] 파일 권한 변경 실습 및 전/후 비교 (chmod, 755/644 의미 파악)
- [] 경로(절대/상대) 및 권한 핵심 개념 문서화

### 2. Docker 설치 및 기본 컨테이너 운영
- [] **[]Docker 설치 및 데몬 상태 점검 (`docker --version`, `docker info`)
- [] Docker 기본 운영 명령 수행 (`images`, `ps -a`, `logs`, `stats`)
- [] `hello-world` 컨테이너 실행 검증
- [] `ubuntu` 컨테이너 진입 후 명령 수행 및 종료/유지(exit vs detach) 차이 정리

### 3. Dockerfile 빌드 및 네트워크(포트 매핑)
- [] 베이스 이미지 선정 및 커스텀 Dockerfile 작성
- [] Dockerfile 커스텀 이미지 빌드 및 실행 (`docker build`, `docker run`)
- [] 포트 매핑 접속 검증 2회 (브라우저 주소창/curl 응답 캡처 및 로그 남기기)

### 4. 데이터 저장 및 영속성 (Mount & Volume)
- [] 바인드 마운트 설정 및 호스트 파일 수정 전/후 실시간 반영 비교 검증
- [] Docker 볼륨 생성, 컨테이너 연결 및 컨테이너 삭제 전/후 데이터 영속성 검증

### 5. Git & GitHub 연동
- [] Git 사용자 정보 및 기본 브랜치 설정 (`git config --list`)
- [] VSCode와 GitHub 계정 연동 및 원격 저장소 푸시 완료
- [] Git vs GitHub 역할 차이 정리

### 6. 문제 해결 및 보안
- [] 트러블슈팅 기록 2건 이상 작성 (문제 → 원인 가설 → 확인 → 해결)
- [] 민감 정보(인증 토큰, 개인정보 등) 마스킹 점검 완료

# 📝 검증 방법 (상세 수행 로그 및 증거)
### 1. 터미널 조작 및 권한 관리
1.1. 터미널 기본 조작

✅ pwd

🙀 pwd가 뭔가요?  
-> macOS, Linux와 같은 운영체제에서 현재 내가 위치해 있는 디렉터리의 전체 경로를 보여주는 명령어

```
$ pwd
/Users/jih199840248
```

✅ ls  

🙀 list?의 약자인가요?
-> 네, 맞아여! 현재 경로에 위치한 모든 파일을 보여주는 명령어
-> ls -la 를 통해 숨김 파일까지 확인할 수 있습니다.
```
$ ls -la
total 16
drwxr-x---+ 21 jih199840248  jih199840248   672  7 28 14:09 .
drwxr-xr-x   6 root          admin          192  7 28 11:15 ..
-r--------   1 jih199840248  jih199840248     8  7 28 11:15 .CFUserTextEncoding
drwx------   3 jih199840248  jih199840248    96  7 28 13:03 .copilot
drwxr-xr-x   5 jih199840248  jih199840248   160  7 28 14:09 .docker
drwxr-xr-x  10 jih199840248  jih199840248   320  7 28 14:09 .orbstack
drwxr-xr-x   3 jih199840248  jih199840248    96  7 28 14:09 .ssh
drwx------+  2 jih199840248  jih199840248    64  7 28 11:16 .Trash
drwxr-xr-x   5 jih199840248  jih199840248   160  7 28 12:57 .vscode
-rw-------   1 jih199840248  jih199840248    94  7 28 14:03 .zsh_history
drwx------  10 jih199840248  jih199840248   320  7 28 14:08 .zsh_sessions
drwx------+  3 jih199840248  jih199840248    96  7 28 11:15 Desktop
drwx------+  3 jih199840248  jih199840248    96  7 28 11:15 Documents
drwx------+  3 jih199840248  jih199840248    96  7 28 11:15 Downloads
drwx------@ 80 jih199840248  jih199840248  2560  7 28 14:09 Library
drwx------   3 jih199840248  jih199840248    96  7 28 11:15 Movies
drwx------+  3 jih199840248  jih199840248    96  7 28 11:15 Music
drwx------   4 jih199840248  jih199840248   160  7 28 14:09 OrbStack
drwx------+  4 jih199840248  jih199840248   128  7 28 11:16 Pictures
drwxr-xr-x+  4 jih199840248  jih199840248   128  7 28 11:15 Public
drwxr-xr-x   3 jih199840248  jih199840248    96  7 28 13:17 week_1st
```

✅ cd  

-> change directory의 약자로 디렉토리 위치 변경을 의미합니다.  
-> ..을 이용해 상위 디렉토리로 이동 가능
```
$ cd ..

jih199840248@c6r8s3 ~ % cd ..
jih199840248@c6r8s3 /Users % 
```
✅ mkdir  

-> make directory의 약자로 디렉토리를 생성합니다.  
-> mkdir 폴더명  
```
$ mkdir hungry

jih199840248@c6r8s3 ~ % mkdir hungry
```
![생성된 hungry 디렉토리](week_1st/images/mkdir_prc.png)

✅ cp

-> copy의 약자  
-> cp 원본파일명 복사될파일경로 
-> 경로 뒤에 적힌 이름으로 복사된 파일 이름이 설정됩니다.

```
$ cp test1.py test2.py  
```
![복사된 파일](week_1st/images/cp_prc.png)

✅ mv

-> move의 약자  
-> 파일이나 디렉토리를 이동하거나 이름을 바꾸는데 사용되는 명령어  
-> mv 파일명 이동할경로
```
$ mv test1.py /Users/jih199840248/hungry2 
```
![이동된 파일](week_1st/images/mv_prc.png)

✅ rm

-> remove의 약자  
-> 파일이나 디렉토리를 삭제하는 명령어  
-> rm 파일명  
```
$ rm /Users/jih199840248/hungry2/test1.py
```
![이동된 파일](week_1st/images/rm_prc.png)

✅ cat  

-> 리눅스/유닉스 운영체제에서 파일의 내용을 터미널에 출력하기 위한 명령어
-> python의 print와 비슷하다고 생각하자.
-> cat 파일명  
```
$ cat test2.py
# i'm hungry%  
```
![출력될 파일](week_1st/images/cat_prc.png)  

✅ touch  
-> 리눅스/유닉스 운영체제에서 새로운 파일을 생성하거나, 기존의 파일 날짜 정보를 업데이트 할 때 사용하는 명령어  
-> 주로 빈파일을 생성하는데 사용  
-> touch 파일명  
```
$ cd /Users/jih199840248/hungry2
$ touch test1.py
```
![생성된 빈파일](week_1st/images/touch_prc.png)

1.2. 파일 권한 변경 실습 및 전/후 비교  

개발 및 서버 운용 과정에서 보안과 실행 권한 설정을 위해 필수적으로 알아야 합니다.  

✅ 파일 권한 숫자의 의미  
-> 유닉스 맥 환경에서는 [소유자]/[그룹]/[기타 사용자] 3개 단위로 나뉘어지며, 각 대상에게 부여할 권한을 숫자로 더해서 표기합니다.

💡 권한 별 숫자 값  
r(Read, 읽기): 4 : r  
w(Write, 쓰기): 2 : w   
x(Execute, 실행): 1 : x  
-(권한 없음): 0 : -  

644: 4+2, 4, 4 -> 사용자(읽기, 쓰기), 그룹(읽기), 기타 사용자(읽기)  
755: 4+2+1, 4+1, 4+1 -> 사용자(읽기, 쓰기, 실행), 그룹(읽기, 실행), 기타사용자(읽기, 실행)  

✅ chmod  
-> change mode의 약자  
-> 유닉스 계열 운영체제에서 파일이나 폴더의 읽기/쓰기/실행 권한을 변경할 때 사용하는 명령어  
-> 숫자로 지정하는 방식과 기호로 지정하는 방식이 있으며 보통 숫자로 지정

실습 명령어 전/후 비교
```
#1. 실습 파일 생성 (기본 권한 644)
$ touch script.sh

#2. 변경 전 권한 확인
$ ls -l script.sh  
-rw-r--r--  1 jih199840248  jih199840248  0  7 28 18:32 script.sh

#3. chmod 명령어로 실행 권한 추가 (755로 변경)  
$ chmod 755 script.sh

#4. 변경 후 권한 확인
$ ls -l script.sh
-rwxr-xr-x  1 jih199840248  jih199840248  0  7 28 18:32 script.sh

```

# 😦 트러블 슈팅
