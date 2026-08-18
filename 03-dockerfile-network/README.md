# 3. Dockerfile 빌드 및 네트워크(포트 매핑)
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
