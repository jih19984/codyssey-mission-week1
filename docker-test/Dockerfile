# 1. 기반이 될 베이스 이미지 지정 (Nginx 웹 서버)
FROM nginx:alpine

# 2. 컨테이너 내부로 복사할 텍스트 파일이나 설정 (선택사항)
# 간단한 메인 페이지를 만들기 위해 index.html 생성
RUN echo "<h1>Hello, Docker Wordl!</h1>" > /usr/share/nginx/html/index.html

# 3. 컨테이너가 사용할 포트 명시 (문서화 용도)
EXPOSE 80