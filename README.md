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
- [x] 경로(절대/상대) 및 권한 핵심 개념 문서화

### 2. Docker 설치 및 기본 컨테이너 운영
- [x] Docker 설치 및 데몬 상태 점검 (`docker --version`, `docker info`)
- [x] Docker 기본 운영 명령 수행 (`images`, `ps -a`, `logs`, `stats`)
- [x] `hello-world` 컨테이너 실행 검증
- [x] `ubuntu` 컨테이너 진입 후 명령 수행 및 종료/유지(exit vs detach) 차이 정리

### 3. Dockerfile 빌드 및 네트워크(포트 매핑)
- [x] 베이스 이미지 선정 및 커스텀 Dockerfile 작성
- [x] Dockerfile 커스텀 이미지 빌드 및 실행 (`docker build`, `docker run`)
- [x] 포트 매핑 접속 검증 2회 (브라우저 주소창/curl 응답 캡처 및 로그 남기기)

### 4. 데이터 저장 및 영속성 (Mount & Volume)
- [x] 바인드 마운트 설정 및 호스트 파일 수정 전/후 실시간 반영 비교 검증
- [x] Docker 볼륨 생성, 컨테이너 연결 및 컨테이너 삭제 전/후 데이터 영속성 검증

### 5. Git & GitHub 연동
- [x] Git 사용자 정보 및 기본 브랜치 설정 (`git config --list`)
- [x] VSCode와 GitHub 계정 연동 및 원격 저장소 푸시 완료
- [x] Git vs GitHub 역할 차이 정리

### 6. 문제 해결 및 보안
- [x] 트러블슈팅 기록 2건 이상 작성 (문제 → 원인 가설 → 확인 → 해결)
- [x] 민감 정보(인증 토큰, 개인정보 등) 마스킹 점검 완료
---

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
![생성된 hungry 디렉토리](images/mkdir_prc.png)

✅ cp

-> copy의 약자  
-> cp 원본파일명 복사될파일경로 
-> 경로 뒤에 적힌 이름으로 복사된 파일 이름이 설정됩니다.

```
$ cp test1.py test2.py  
```
![복사된 파일](images/cp_prc.png)

✅ mv

-> move의 약자  
-> 파일이나 디렉토리를 이동하거나 이름을 바꾸는데 사용되는 명령어  
-> mv 파일명 이동할경로
```
$ mv test1.py /Users/jih199840248/hungry2 
```
![이동된 파일](images/mv_prc.png)

✅ rm

-> remove의 약자  
-> 파일이나 디렉토리를 삭제하는 명령어  
-> rm 파일명  
```
$ rm /Users/jih199840248/hungry2/test1.py
```
![이동된 파일](images/rm_prc.png)

✅ cat  

-> 리눅스/유닉스 운영체제에서 파일의 내용을 터미널에 출력하기 위한 명령어  
-> python의 print와 비슷하다고 생각하자.  
-> cat 파일명  
```
$ cat test2.py
# i'm hungry%  
```
![출력될 파일](images/cat_prc.png)  

✅ touch  
-> 리눅스/유닉스 운영체제에서 새로운 파일을 생성하거나, 기존의 파일 날짜 정보를 업데이트 할 때 사용하는 명령어  
-> 주로 빈파일을 생성하는데 사용  
-> touch 파일명  
```
$ cd /Users/jih199840248/hungry2
$ touch test1.py
```
![생성된 빈파일](images/touch_prc.png)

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

1.3. 경로(절대/상대) 및 권한 핵심 개념 문서화  

✅ Path 절대 경로 vs 상대 경로
- 리눅스 파일 시스템은 최상위 디렉토리인 루트(/)를 기준으로 모든 파일과 폴더가 트리 구조를 가집니다.

🍎 절대 경로  
- 최상위 디렉토리에서부터 시작해 목적지까지의 전체 경로를 명시
- 항상 / 로 시작

🍎 상대 경로
- 현재 위치를 기준으로 목적지 파일/폴더의 위치를 명시
- . : 현재 위치, .. : 상위 디렉토리, ~ : 로그인한 사용자의 홈 디렉토리

### 2. Docker 설치 및 기본 컨테이너 운영

2.1. Docker 설치 및 데몬 상태 점검 (`docker --version`, `docker info`)  
✅ Docker 데몬 상태 및 상세 정보 점검  
- docker의 정보를 보면 크게 2가지(Client와 Server)로 나뉘어져 있습니다.  
- Server(도커 데몬): 실제 컨테이너를 생성 및 실행  
- Server: 사용자가 터미널에서 명령어를 내리는 환경과 CLI 도구들의 정보  
    - Version: 도커의 CLI 버전
    - Contetxt: 도커 클라이언트가 현재 연결하여 명령을 보내고 있는 대상 도커 데몬의 컨텍스트
    - Plugins: 도커 CLI 확장 플러그인 목록

🙀 아키텍처가 뭔가요?
- CPU(컴퓨터의 뇌)가 명령어를 알아듣는 언어 체계 (컴퓨터 하드웨어 기준)
- x86_64 (amd 64) : intel 및 AMD processor가 쓰는 명령어 체계
- arm64 (aarch64) : 전력 효율화된 명령어 체계

```
$ docker info
Client:
 🍏 Version:    28.5.2
 🍏 Context:    orbstack
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.29.1
    Path:     /Users/jih199840248/.docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v2.40.3
    Path:     /Users/jih199840248/.docker/cli-plugins/docker-compose

Server:
 🍏 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 28.5.2
 Storage Driver: overlay2
  Backing Filesystem: btrfs
  Supports d_type: true
  Using metacopy: false
  Native Overlay Diff: true
  userxattr: false
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Swarm: inactive
 Runtimes: io.containerd.runc.v2 runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: 1c4457e00facac03ce1d75f7b6777a7a851e5c41
 runc version: d842d7719497cc3b774fd71620278ac9e17710e0
 init version: de40ad0
 Security Options:
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.17.8-orbstack-00308-g8f9c941121b1
 Operating System: OrbStack
 OSType: linux
 🍏 Architecture: x86_64
 🍏 CPUs: 6
 🍏 Total Memory: 15.67GiB
 Name: orbstack
 ID: e2ca9c32-f25b-44b7-9bef-8bd5f39c80de
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Experimental: false
 Insecure Registries:
  ::1/128
  127.0.0.0/8
 Live Restore Enabled: false
 Product License: Community Engine
 Default Address Pools:
   Base: 192.168.97.0/24, Size: 24
   Base: 192.168.107.0/24, Size: 24
   Base: 192.168.117.0/24, Size: 24
   Base: 192.168.147.0/24, Size: 24
   Base: 192.168.148.0/24, Size: 24
   Base: 192.168.155.0/24, Size: 24
   Base: 192.168.156.0/24, Size: 24
   Base: 192.168.158.0/24, Size: 24
   Base: 192.168.163.0/24, Size: 24
   Base: 192.168.164.0/24, Size: 24
   Base: 192.168.165.0/24, Size: 24
   Base: 192.168.166.0/24, Size: 24
   Base: 192.168.167.0/24, Size: 24
   Base: 192.168.171.0/24, Size: 24
   Base: 192.168.172.0/24, Size: 24
   Base: 192.168.181.0/24, Size: 24
   Base: 192.168.183.0/24, Size: 24
   Base: 192.168.186.0/24, Size: 24
   Base: 192.168.207.0/24, Size: 24
   Base: 192.168.214.0/24, Size: 24
   Base: 192.168.215.0/24, Size: 24
   Base: 192.168.216.0/24, Size: 24
   Base: 192.168.223.0/24, Size: 24
   Base: 192.168.227.0/24, Size: 24
   Base: 192.168.228.0/24, Size: 24
   Base: 192.168.229.0/24, Size: 24
   Base: 192.168.237.0/24, Size: 24
   Base: 192.168.239.0/24, Size: 24
   Base: 192.168.242.0/24, Size: 24
   Base: 192.168.247.0/24, Size: 24
   Base: fd07:b51a:cc66:d000::/56, Size: 64

WARNING: DOCKER_INSECURE_NO_IPTABLES_RAW is set
```
2.2. Docker 기본 운영 명령 수행 (`images`, `ps -a`, `logs`, `stats`)  

✅ images
- 현재 로컬 컴퓨터에 저장된 Docker 이미지들의 목록을 출력
```
$ docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
```

✅ ps -a
- 모든 컨테이너 목록 확인 (실행 및 종료된 컨테이너들)
- process status 
- -a는 all을 의미
```
$ docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

✅ logs
- 컨테이너 로그 확인
- 실행된(종료된) 컨테이너 내부에서 발생한 표준 출력/에러 로그를 확인
- -f를 붙이면 실시간으로 출력되는 로그를 계속 모니터링 가능
- f는 follow를 의미
```
$ docker logs <컨테이너이름_또는_컨테이너ID>
```

✅ stats (status 아님!!)
- 컨테이너 리소스 사용량 실시간 확인
- MEM: 메모리, NET I/O: 네트워크 트래픽, BLOCK I/O: 디스크 입출력, PIDS: 프로세스 개수
```
$ docker stats
CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT   MEM %     NET I/O   BLOCK I/O   PIDS 
```

2.3. `hello-world` 컨테이너 실행 검증  
✅ hello-world 컨테이너 실행  
🙀 도커파일로 빌드한 뒤 이미지를 Run해야되지 않나요?
-> hello-world는 도커 중앙저장소(hub)에 기본적으로 존재하는 테스트 이미지입니다.

```
$ docker run hello-world
🍏 Unable to find image 'hello-world:latest' locally
🍏 latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete 
Digest: sha256:c3cbe1cc1aa588a64951ac6286e0df7b27fe2e6324b1001c619bb358770c0178
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

2.4. `ubuntu` 컨테이너 진입 후 명령 수행 및 종료/유지(exit vs detach) 차이 정리  
✅ 컨테이너 생성
- it: 인터랙티브/터미널 옵션, i옵션과 t옵션은 합쳐서 쓴 것. interactive + tty로 키보드와 화면을 컨테이너 내부 터미널과 실시간으로 연결
- bash: 우분투 컨테이너가 띄워지자마자 실행할 첫 명령어
```
$ docker run -it ubuntu bash
root@0d8ff874e7c4:/#
```

✅ exit vs detach 차이
| 구분 | exit | Detach |
| --- | --- | --- |
| 컨테이너 상태 | 종료됨 | 백그라운에서 계속 실행 |
| 작동 원리 | 컨테이너를 지탱하던 메인 프로세스(bash)를 완전히 종료시킴 | 메인 프로세스를 살려둔 채, 터미널 입출력 연결만 끊음 |
| 비유 | 컴퓨터 강제종료 | 프로그램을 켜둔채 창최소화 |
| 조회 방법 | docker ps -a | docker ps |
| 다시 들어갈 때 | docker start <ID> 후 docker attach | docker attach <ID> (바로 재진입 가능) |

🍎 docker start: 꺼져 있는 컨테이너 전원을 다시 켬  
🍎 docker stop: 현재 실행 중인 컨테이너를 안전하게 끔

🙀 exit나 docker stop이나 같은 거 아닌가요?  
-> exit는 컨테이너 내부에서, stop은 컨테이너 외부에서 사용하는 명령어입니다.

### 3. Dockerfile 빌드 및 네트워크(포트 매핑)
3.1 베이스 이미지 선정 및 커스텀 Dockerfile 작성  
✅ 작업 디렉토리 생성  
```
$ mkdir docker-test && cd docker-test
$ touch Dockerfile
```
![Dockerfile생성](images/mkdir_dockerfile.png)  

✅ Dockerfile 작성
🍎 Nginx란?
- 고성능 웹 서버이자 리버스 프록시 소프트웨어
- 주로 프론트엔드 정적파일(HTML, CSS, JS)을 클라이언트에게 보여주는 웹서버로 쓰이거나, 백엔드 서버 앞단에서 요청을 나눠주는 로드 밸런서/프록시 용도로 활용.

🍎 로드 밸런서란?
백엔드 API 서버에 다수의 요청이 들어올 때 분산시켜서 전달하는 기능  

🍎 프록시란?
클라이언트와 서버 사이에서 주고받는 모든 네트워크 요청을 대신 받아 전달

🙀 그러면 리버스 프록시는 뭔가요?  
일반적인 프록시는 클라이언트 바로 앞에 위치해 있다면, 리버스 프록시는 서버를 위한 프록시로 서버 바로 앞에 붙어 있습니다.  

🍎 Alphine(알파인)
- 경량 Linux

```
# 1. 기반이 될 베이스 이미지 지정 (Nginx 웹 서버)
FROM nginx:alpine

# 2. 컨테이너 내부로 복사할 텍스트 파일이나 설정 (선택사항)
# 간단한 메인 페이지를 만들기 위해 index.html 생성
RUN echo "<h1>Hello, Docker Wordl!</h1>" > /usr/share/nginx/html/index.html

# 3. 컨테이너가 사용할 포트 명시 (문서화 용도)
EXPOSE 80
```
3.2 Dockerfile 커스텀 이미지 빌드 및 실행 (`docker build`, `docker run`)  

✅ docker build로 나만의 웹 서버 이미지 생성  
- 도커 빌드 엔진은 Dockerfile 설계도 자체와 Context(빌드할 때 쓸 소스 파일 재료)를 별개 항목으로 분리해서 전송한다.  
- > : 결과물을 오른쪽 경로 파일에 저장해라.

🙀 sha256이 뭔가요?  
-> 16진수 암호화 해시값입니다.  
-> 해시값은 단방향성으로 복호화가 불가능합니다. 

🙀 도커에서 단방향성 암호화 해시함수가 왜 필요한가요?
해시값은 데이터의 동일성과 변조 여부를 검증하는데 사용됩니다.
-> 내용이 바뀌면 해시값이 완전히 다른 값으로 바뀜
-> 도커 엔진은 다운로드 받거나 빌드한 레이어의 해시값을 비교하여, 원본과 토시 하나 안틀린지 검증하고
이미 존재하는 동일 레이어는 재사용합니다.
-> 한 단어로 정리하면 캐시!

🙀 도커 로그를 보면, => ==> 이렇게 적혀있는 건 뭔가요?
-> 상위작업과 하위작업을 의미합니다.
```
$ docker build -t my-web-server:1.0 .
[+] Building 6.9s (6/6) FINISHED                                docker:orbstack
 => [internal] load build definition from Dockerfile                       0.1s
 => => transferring dockerfile: 423B                                       0.0s
 🍏 => [internal] load metadata for docker.io/library/nginx:alpine            2.7s
 => [internal] load .dockerignore                                          0.1s
 => => transferring context: 2B                                            0.0s
 => [1/2] FROM docker.io/library/nginx:alpine@sha256:4a73073bd557c65b7595  2.9s
 => => resolve docker.io/library/nginx:alpine@sha256:4a73073bd557c65b7595  0.1s
 => => sha256:4a73073bd557c65b759505da037898b61f1be6cbc 10.33kB / 10.33kB  0.0s
 => => sha256:f0ba77f796e57c6fa89ae7f4fdad1665d6fcbd8e3 12.32kB / 12.32kB  0.0s
 => => sha256:1223f016b4e4a2c21f7c49d4837fbfd47a9da6436b51169 627B / 627B  0.3s
 => => sha256:1d40e3eb3bf4f138de1d67193f2aa5309fcaf343eb5 2.50kB / 2.50kB  0.0s
 => => sha256:55afa1ecc21d2bb5e5045f32dafee56272ffd89860b 3.85MB / 3.85MB  0.6s
 => => sha256:3cd534fe98c64d68a1f4f1c83abb8d5cba7ecfd7be8 1.89MB / 1.89MB  0.7s
 => => sha256:62bec68d7c31c4c8a19d812d84da5f7748e54690c037979 957B / 957B  0.7s
 => => extracting sha256:55afa1ecc21d2bb5e5045f32dafee56272ffd89860bac26f  0.1s
 => => sha256:46f977ee452f4399c208714afa034868d6056864f8a0cf3 404B / 404B  0.8s
 => => extracting sha256:3cd534fe98c64d68a1f4f1c83abb8d5cba7ecfd7be88e592  0.1s
 => => sha256:d0008c891db48b5f526d914bce9e8d889fe1a9d1f08 1.21kB / 1.21kB  1.0s
 => => sha256:390dc935348d8070e695fbaae2a4bb114fb9e69c59f 1.40kB / 1.40kB  1.0s
 => => sha256:46519e7231d2eb5604df229beb44d59719a489eaa 20.31MB / 20.31MB  1.4s
 => => extracting sha256:1223f016b4e4a2c21f7c49d4837fbfd47a9da6436b511690  0.0s
 => => extracting sha256:62bec68d7c31c4c8a19d812d84da5f7748e54690c0379799  0.0s
 => => extracting sha256:46f977ee452f4399c208714afa034868d6056864f8a0cf3c  0.0s
 => => extracting sha256:d0008c891db48b5f526d914bce9e8d889fe1a9d1f08291ae  0.0s
 => => extracting sha256:390dc935348d8070e695fbaae2a4bb114fb9e69c59f628e7  0.0s
 => => extracting sha256:46519e7231d2eb5604df229beb44d59719a489eaa7aca529  0.4s
 🍏 => [2/2] RUN echo "<h1>Hello, Docker Wordl!</h1>" > /usr/share/nginx/htm  0.4s
 🍏 => exporting to image                                                     0.2s
 🍏 => => exporting layers                                                    0.2s
 🍏 => => writing image sha256:2e6e746ca9e27c02f27be4cc071155fd762793a6e32db  0.0s
 => => naming to docker.io/library/my-web-server:1.0                       0.0s

```

✅ 포트 매핑(-p) 옵션을 사용하여 컨테이너 실행  
- -d: detached 백그라운드 실행
- -p 8080:80 포트 매핑 (호스트 포트: 컨테이너 내부 포트)
- --name 컨테이너 이름 지정
- my-web-server:1.0 사용할 이미지명:태그  
```
$ docker run -d -p 8080:80 --name my-app my-web-server:1.0
5129256ecd91502e44c889f11fdbc7413c8e16d6fedf5db04e781de34f64bfd7
```

3.3 포트 매핑 접속 검증 2회 (브라우저 주소창/curl 응답 캡처 및 로그 남기기)  

✅ 웹 브라우저에서 접속 검증 및 동작 원리 확인  
```
$ curl http://localhost:8080
<h1>Hello, Docker Wordl!</h1>
```
![포트매핑](images/port_mapping_prc.png)

### 4. 데이터 저장 및 영속성 (Mount & Volume)
4.1. 바인드 마운트 설정 및 호스트 파일 수정 전/후 실시간 반영 비교 검증  

✅ 컨테이너 데이터 영속성 (Data Persistence)
- 컨테이너는 Stateless한 특징을 가짐
- 따라서 DB 데이터나 웹 소스 코드를 안전하게 보존하기 위해 바인드 마운트 or 도커 볼륨을 사용

✅ 바인드 마운트
- 내 컴퓨터의 특정 폴더를 컨테이너 내부 폴더와 실시간 1:1 직결

✅ 내 컴퓨터에 테스트용 HTML 파일 만들기
```
$ mkdir html
echo "<h1>Hello from Bind Mount!</h1> > html/index.html
```

✅ 바인드 마운트 옵션(-v)으로 컨테이너 실행
- 내 컴퓨터의 html 폴더 경로를 컨테이너의 Nginx의 웹경로로 연결
```
$ docker run -d -p 8081:80 --name mount-app -v $(pwd)/html:/user/share/nginx/html nginx:alpine
8970145abb0263a1df36d98eebe171502c450faad9e9eaaebe9d9926a5663e7d
```

✅ 실시간 반영 검증 (수정 전 / 수정 후)
수정 전 검증: 
```
$ curl http://localhost:8081
<h1>Hello from Bind Mount</h1>
```

수정 후 검증: 
```
$ curl http://localhost:8081
<h2>Hello from Bind Mount</h2>
```

4.2. Docker 볼륨 생성, 컨테이너 연결 및 컨테이너 삭제 전/후 데이터 영속성 검증  

✅ 도커 볼륨 생성 및 생성 결과 확인  
```
🙀 DRIVER가 뭔가요?
-> 이 볼륨을 "어떤 종류의 저장소 기술로 관리할 것인가?"

# 1. 'my-db-data' 도커 볼륨 생성
$ docker volume create my-db-data
my-db-data

# 2. 볼륨이 정상 생성되었는지 목록 확인
$ docker volume ls
DRIVER    VOLUME NAME
local     724399cf161b4d7cdffca00363f08de9dec1d8cbf78f8763edde7c89985bc20e
local     my-db-data
```

✅ 생성한 볼륨을 연결하여 컨테이너 실행
```
docker run -d -p 8082:80 --name volume-app -v my-db-data:/usr/share/nginx/html nginx:alpine
```

✅ 컨테이너 내부에서 테스트 데이터 생성  
🙀 sh가 뭔가요?
-> 리눅스 컨테이너 내부에서 명령어를 실행해주는 명령어 쉘
```
#1. 컨테이너 내부 볼륨 위치에 테스트 문구 생성
$ docker exec volume-app sh -c "echo '<h1>Persistent Data in Volume</h1>' > /usr/share/nginx/html/index.html"

#2. curl로 데이터가 잘 들어갔는지 접속 검증
$ curl http://localhost:8082
<h1>Persistent Data in Volume</h1>
```

✅ 컨테이너 삭제 전/후 데이터 영속성 검증
```
# 1. 기존 컨테이너 중지 및 강제 삭제
$ docker rm -f volume-app

# 2. 삭제 확인
$ docker ps
| CONTAINER ID | IMAGE | COMMAND | CREATED | STATUS | PORTS | NAMES |
| --- | --- | --- | --- | --- | --- | --- |
| **`8970145abb02`** | `nginx:alpine` | `"/docker-entrypoint.…"` | 32 minutes ago | Up 32 minutes | `0.0.0.0:8081->80/tcp`, `[::]:8081->80/tcp` | `mount-app` |
| **`5129256ecd91`** | `my-web-server:1.0` | `"/docker-entrypoint.…"` | 2 hours ago | Up 2 hours | `0.0.0.0:8080->80/tcp`, `[::]:8080->80/tcp` | `my-app` |

# 3. 똑같은 볼륨('my-db-data')를 연결하여 새로운 컨테이너 실행 
$ docker run -d -p 8083:80 --name volume-app-new -v my-db-data:/usr/share/nginx/html nginx:alpine

# 4. 새 컨테이너에서 이전 데이터가 그대로 남아있는지 검증
$ curl http://localhost:8083
<h1>Persistent Data in Volume</h1>
```

### 5. Git & GitHub 연동
5.1. Git 사용자 정보 및 기본 브랜치 설정 (`git config --list`)
```
# 1. 사용자 이름 설정
$ git config --global user.name "사용자이름"

# 2. Github 계정과 동일한 이메일 설정
$ git config --global user.email "사용자이메일"

# 3. 기본 브랜치를 main으로 설정
$ git config --global init.defaultBranch main

# 4. 설정 내용 확인
$ git config --list

```

5.2. VSCode와 GitHub 계정 연동 및 원격 저장소 푸시 완료  
로컬 저장소 생성 및 푸시  
```
# 프로젝트 폴더로 이동 후 Git 초기화
git init

# 저장할 파일 스테이징 및 첫 커밋
git add .
git commit -m "feat: initial commit"

# Github 원격 저장소 주소 연결
git remote add origin https://github.com/사용자이름/리포지토리이름.git

# 기본 브랜치명 확인 후 원격 저장소로 푸시
git branch -M main
git push -u origin main
```

5.3. Git vs GitHub 역할 차이 정리  
✅ Git : 버전관리도구  
- 내 컴퓨터 내부 파일의 변경 이록을 기록/관리

✅ GitHub : 원격 저장소  
- Git기반 프로젝트를 클라우드에 올리고 팀원들과 공유 협업

### 6. 문제 해결 및 보안

6.1. 트러블 슈팅

- Dockerfile 명령어 오타 및 빌드 경로 오류

✅ 문제 : Dockerfile 작성 후 빌드 및 실행 과정에서 index.html 파일 경로를 지정할 때 /usr/share/nginx/htm으로 오타가 발생하여, 브라우저 접속 시 변경한 HTML 파일이 적용되지 않고 Nginx 기본 페이지가 출력됨.

✅ 원인 가설 : Nginx의 기본 웹 루트 경로는 /usr/share/nginx/html인데, 끝의 l이 누락되거나 파일명(index.html)이 빠진 경로에 echo 결과를 리다이렉션했기 때문에 Nginx 프로세스가 해당 파일을 기본 메인 페이지로 읽어오지 못했을 것이다.

✅ 확인 : Dockerfile 스크립트 구문을 재검토하여 /usr/share/nginx/htm으로 오타가 적혀있음을 확인.

✅ 해결 : Dockerfile을 수정하여 올바른 경로인 /usr/share/nginx/html/index/html로 정정 후, docker build -t my-web-server:1.0 . 명령어로 이미지를 재빌드하고 컨테이너를 재실행하여 정상 문구가 출력됨을 확인.

- 컨테이너 포트 중복 충돌

✅ 문제 : 새로운 컨테이너를 실행하려고 docker run -p 8080:80 ... 명령어를 입력했으나, bind: address already in use 에러가 발생하며 컨테이너가 실행되지 않음.

✅ 원인 가설 : 이전 실습에서 백그라운드로 실행해둔 컨테이너가 호스트의 8080번 포트를 점유하고 있어서, 동일한 포트로 새 컨테이너를 바인딩하려고 할 때 포트 충돌이 발생했을 것이다.

✅ 확인 : docker ps 명령어를 실행해 현재 8080번 포트를 사용 중인 실행 중인 컨테이너 존재 확인.

✅ 해결 : 기존 컨테이너를 중지 및 삭제 (docker rm -f)하거나, 새로 실행하는 컨테이너의 호스트 포트 번호를 다른 포트로 변경하여 실행함으로써 해결함.

6.2. 민감 정보(인증 토큰, 개인정보 등) 마스킹 점검 완료

---