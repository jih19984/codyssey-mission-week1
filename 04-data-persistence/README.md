# 4. 데이터 저장 및 영속성 (Mount & Volume)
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
