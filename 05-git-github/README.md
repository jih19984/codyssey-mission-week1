# 5. Git & GitHub 연동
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
