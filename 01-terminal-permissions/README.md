# 1. 터미널 조작 및 권한 관리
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
