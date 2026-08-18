# 2. Docker 설치 및 기본 컨테이너 운영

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
