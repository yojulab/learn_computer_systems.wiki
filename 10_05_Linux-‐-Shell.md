- **wiki : [Shell_script](https://en.wikipedia.org/wiki/Shell_script)**
### 셸(Shell)이란?
- **셸의 역할과 기능**
  - 사용자와 커널 간의 인터페이스
  - 명령어 해석기
  - 스크립팅 환경 제공

###  로그인 셸 (예: tty, ssh, GUI 로그인 시)
```text
/etc/profile
 └─> ~/.bash_profile
       └─> (또는) ~/.bash_login
       └─> (또는) ~/.profile
```
### 주요 Shell 종류
Shell 이름 | 경로 예시 | 특징 및 설명 | 기본 탑재 여부 | 주요 사용처
-- | -- | -- | -- | --
Bash | /bin/bash | GNU 프로젝트의 Bourne Again Shell. 가장 널리 사용되는 쉘. | 대부분 기본 | Ubuntu, CentOS 등 대부분 Linux
Sh | /bin/sh | 원래 Bourne Shell. 현재는 bash나 dash로 링크되는 경우가 많음. | 기본 포함 | 스크립트 호환용, POSIX 쉘
Zsh | /bin/zsh | Bash보다 강력한 자동완성, 테마, 플러그인 등 지원. 개발자에게 인기 많음. | 선택 설치 | macOS 기본, 개발자 커뮤니티 인기
Dash | /bin/dash | Debian Almquist Shell. 매우 빠르고 가벼움. | Ubuntu 등 기본 | 시스템 부트 스크립트
Ksh | /bin/ksh | Korn Shell. 상용 Unix 시스템에서 많이 사용됨. | 선택 설치 | 상용 서버 환경
Tcsh | /bin/tcsh | C Shell(csh)의 개선판. C언어와 비슷한 문법 제공. | 선택 설치 | 일부 BSD 계열 시스템
Fish | /usr/bin/fish | 사용자 친화적인 쉘. 자동완성과 직관적인 문법 제공. | 선택 설치 | 초보자와 모던 개발 환경

## 1. Shell Script 기본 구조

### 기본 예제
```bash
#!/bin/bash

echo "hello"

exit 100
```

| 구성 요소 | 설명 | 예시 |
|-----------|------|------|
| **Shebang** | 스크립트 해석기 지정 | `#!/bin/bash` |
| **명령어** | 실행할 명령들 | `echo "hello"` |
| **종료 코드** | 스크립트 종료 상태 | `exit 100` |

## 2. 변수와 데이터 타입

### 변수 선언 및 사용

| 변수 유형 | 문법 | 예시 | 설명 |
|-----------|------|------|------|
| **일반 변수** | `변수명=값` | `name="John"` | 공백 없이 선언 |
| **환경 변수** | `export 변수명=값` | `export PATH="/usr/bin"` | 하위 프로세스에서 사용 가능 |
| **읽기 전용** | `readonly 변수명=값` | `readonly PI=3.14` | 수정 불가능한 변수 |
| **변수 참조** | `$변수명` 또는 `${변수명}` | `echo $name` | 변수 값 출력 |

### 특수 변수

| 변수 | 의미 | 설명 |
|------|------|------|
| `$0` | 스크립트 이름 | 실행된 스크립트 파일명 |
| `$1, $2, ...` | 위치 매개변수 | 명령행 인수 |
| `$#` | 매개변수 개수 | 전달된 인수의 수 |
| `$*` | 모든 매개변수 | 하나의 문자열로 결합 |
| `$@` | 모든 매개변수 | 개별 문자열로 분리 |
| `$$` | 프로세스 ID | 현재 스크립트의 PID |
| `$?` | 종료 상태 | 마지막 명령의 종료 코드 |

## 3. 입출력

### 기본 입출력 명령어

| 명령어 | 기능 | 예시 | 설명 |
|--------|------|------|------|
| `echo` | 텍스트 출력 | `echo "Hello World"` | 문자열 출력 |
| `printf` | 형식화된 출력 | `printf "%s %d\n" "Age" 25` | C언어 스타일 출력 |
| `read` | 사용자 입력 | `read name` | 키보드 입력 받기 |
| `read -p` | 프롬프트와 입력 | `read -p "이름: " name` | 메시지와 함께 입력 |

### 리다이렉션

| 연산자 | 기능 | 예시 | 설명 |
|--------|------|------|------|
| `>` | 출력 리다이렉션 | `echo "text" > file.txt` | 파일에 덮어쓰기 |
| `>>` | 추가 리다이렉션 | `echo "text" >> file.txt` | 파일에 추가 |
| `<` | 입력 리다이렉션 | `read line < file.txt` | 파일에서 입력 |
| `2>` | 에러 리다이렉션 | `command 2> error.log` | 에러를 파일로 |
| `&>` | 모든 출력 리다이렉션 | `command &> output.log` | 표준출력과 에러 모두 |

## 4. 조건문

### if 문

| 구조 | 문법 | 예시 |
|------|------|------|
| **기본 if** | `if [ 조건 ]; then ... fi` | ```bash<br>if [ $age -gt 18 ]; then<br>  echo "성인입니다"<br>fi``` |
| **if-else** | `if [ 조건 ]; then ... else ... fi` | ```bash<br>if [ $score -ge 60 ]; then<br>  echo "합격"<br>else<br>  echo "불합격"<br>fi``` |
| **if-elif-else** | `if [ 조건1 ]; then ... elif [ 조건2 ]; then ... else ... fi` | ```bash<br>if [ $grade = "A" ]; then<br>  echo "우수"<br>elif [ $grade = "B" ]; then<br>  echo "양호"<br>else<br>  echo "보통"<br>fi``` |

### 조건 연산자

| 연산자 | 의미 | 예시 | 설명 |
|--------|------|------|------|
| **수치 비교** | | | |
| `-eq` | 같음 | `[ $a -eq $b ]` | a == b |
| `-ne` | 다름 | `[ $a -ne $b ]` | a != b |
| `-gt` | 큼 | `[ $a -gt $b ]` | a > b |
| `-ge` | 크거나 같음 | `[ $a -ge $b ]` | a >= b |
| `-lt` | 작음 | `[ $a -lt $b ]` | a < b |
| `-le` | 작거나 같음 | `[ $a -le $b ]` | a <= b |
| **문자열 비교** | | | |
| `=` | 같음 | `[ "$str1" = "$str2" ]` | 문자열 일치 |
| `!=` | 다름 | `[ "$str1" != "$str2" ]` | 문자열 불일치 |
| `-z` | 빈 문자열 | `[ -z "$str" ]` | 문자열이 비어있음 |
| `-n` | 비어있지 않음 | `[ -n "$str" ]` | 문자열이 비어있지 않음 |
| **파일 테스트** | | | |
| `-f` | 일반 파일 | `[ -f "file.txt" ]` | 파일이 존재하고 일반파일 |
| `-d` | 디렉토리 | `[ -d "dir" ]` | 디렉토리 존재 |
| `-e` | 존재 | `[ -e "path" ]` | 파일/디렉토리 존재 |
| `-r` | 읽기 가능 | `[ -r "file" ]` | 읽기 권한 있음 |
| `-w` | 쓰기 가능 | `[ -w "file" ]` | 쓰기 권한 있음 |
| `-x` | 실행 가능 | `[ -x "file" ]` | 실행 권한 있음 |

## 5. 반복문

### for 문

| 유형 | 문법 | 예시 |
|------|------|------|
| **리스트 반복** | `for 변수 in 리스트; do ... done` | ```bash<br>for name in Alice Bob Charlie; do<br>  echo "Hello $name"<br>done``` |
| **범위 반복** | `for 변수 in {시작..끝}; do ... done` | ```bash<br>for i in {1..5}; do<br>  echo "Number: $i"<br>done``` |
| **C언어 스타일** | `for ((초기화; 조건; 증감)); do ... done` | ```bash<br>for ((i=1; i<=10; i++)); do<br>  echo $i<br>done``` |

### while 문

| 유형 | 문법 | 예시 |
|------|------|------|
| **기본 while** | `while [ 조건 ]; do ... done` | ```bash<br>count=1<br>while [ $count -le 5 ]; do<br>  echo $count<br>  count=$((count + 1))<br>done``` |
| **무한 루프** | `while true; do ... done` | ```bash<br>while true; do<br>  echo "Press Ctrl+C to exit"<br>  sleep 1<br>done``` |

### until 문

| 유형 | 문법 | 예시 |
|------|------|------|
| **until** | `until [ 조건 ]; do ... done` | ```bash<br>count=1<br>until [ $count -gt 5 ]; do<br>  echo $count<br>  count=$((count + 1))<br>done``` |

## 6. 함수

### 함수 정의 및 호출

| 구문 | 문법 | 예시 |
|------|------|------|
| **함수 정의** | `함수명() { ... }` | ```bash<br>greet() {<br>  echo "Hello $1"<br>}``` |
| **함수 호출** | `함수명 인수1 인수2` | `greet "World"` |
| **지역 변수** | `local 변수명=값` | ```bash<br>test_func() {<br>  local var="local"<br>  echo $var<br>}``` |
| **반환값** | `return 값` | ```bash<br>add() {<br>  return $(($1 + $2))<br>}``` |

## 7. 배열

### 배열 사용법

| 작업 | 문법 | 예시 | 설명 |
|------|------|------|------|
| **배열 선언** | `배열명=(값1 값2 ...)` | `fruits=("apple" "banana" "cherry")` | 배열 초기화 |
| **요소 접근** | `${배열명[인덱스]}` | `echo ${fruits[0]}` | 첫 번째 요소 출력 |
| **모든 요소** | `${배열명[@]}` | `echo ${fruits[@]}` | 모든 요소 출력 |
| **배열 길이** | `${#배열명[@]}` | `echo ${#fruits[@]}` | 배열 크기 |
| **요소 추가** | `배열명+=(값)` | `fruits+=("orange")` | 끝에 요소 추가 |

## 8. 문자열 처리

### 문자열 조작

| 작업 | 문법 | 예시 | 결과 |
|------|------|------|------|
| **길이** | `${#문자열}` | `${#name}` | 문자열 길이 |
| **부분 문자열** | `${문자열:시작:길이}` | `${name:0:3}` | 처음 3글자 |
| **패턴 삭제** | `${문자열#패턴}` | `${path#*/}` | 앞에서부터 최소 매치 삭제 |
| **패턴 삭제** | `${문자열##패턴}` | `${path##*/}` | 앞에서부터 최대 매치 삭제 |
| **패턴 삭제** | `${문자열%패턴}` | `${filename%.*}` | �에서부터 최소 매치 삭제 |
| **패턴 삭제** | `${문자열%%패턴}` | `${filename%%.*}` | 뒤에서부터 최대 매치 삭제 |
| **문자열 치환** | `${문자열/패턴/치환}` | `${text/old/new}` | 첫 번째 매치 치환 |
| **전체 치환** | `${문자열//패턴/치환}` | `${text//old/new}` | 모든 매치 치환 |

## 9. 산술 연산

### 산술 연산 방법

| 방법 | 문법 | 예시 | 설명 |
|------|------|------|------|
| **$((...))** | `$((표현식))` | `result=$((a + b))` | 산술 확장 |
| **let** | `let "표현식"` | `let "result = a + b"` | let 명령어 |
| **expr** | `expr 연산식` | `result=$(expr $a + $b)` | expr 명령어 |
| **bc** | `echo "식" \| bc` | `result=$(echo "$a + $b" \| bc)` | 고급 계산기 |

### 산술 연산자

| 연산자 | 의미 | 예시 |
|--------|------|------|
| `+` | 덧셈 | `$((a + b))` |
| `-` | 뺄셈 | `$((a - b))` |
| `*` | 곱셈 | `$((a * b))` |
| `/` | 나눗셈 | `$((a / b))` |
| `%` | 나머지 | `$((a % b))` |
| `**` | 거듭제곱 | `$((a ** b))` |
| `++` | 증가 | `$((++a))` |
| `--` | 감소 | `$((--a))` |

## 10. 실행 제어

### 제어 명령어

| 명령어 | 기능 | 사용 위치 | 예시 |
|--------|------|-----------|------|
| **break** | 루프 종료 | 반복문 내부 | ```bash<br>for i in {1..10}; do<br>  if [ $i -eq 5 ]; then<br>    break<br>  fi<br>  echo $i<br>done``` |
| **continue** | 다음 반복으로 | 반복문 내부 | ```bash<br>for i in {1..5}; do<br>  if [ $i -eq 3 ]; then<br>    continue<br>  fi<br>  echo $i<br>done``` |
| **exit** | 스크립트 종료 | 어디서나 | `exit 0` |

## 11. 파일 처리

### 파일 읽기 방법

| 방법 | 문법 | 예시 |
|------|------|------|
| **한 줄씩 읽기** | `while read line; do ... done < 파일` | ```bash<br>while read line; do<br>  echo "Line: $line"<br>done < file.txt``` |
| **cat과 파이프** | `cat 파일 \| while read line; do ... done` | ```bash<br>cat file.txt \| while read line; do<br>  echo $line<br>done``` |

## 12. 디버깅

### 디버깅 옵션

| 옵션 | 기능 | 사용법 | 설명 |
|------|------|--------|------|
| `-x` | 실행 추적 | `bash -x script.sh` | 실행되는 명령어 출력 |
| `-v` | 상세 모드 | `bash -v script.sh` | 스크립트 내용 출력 |
| `-n` | 문법 검사 | `bash -n script.sh` | 실행 없이 문법만 검사 |
| `set -x` | 추적 시작 | 스크립트 내부에서 | 해당 지점부터 추적 |
| `set +x` | 추적 종료 | 스크립트 내부에서 | 추적 중단 |

## 13. 실용적인 예제

### 파일 백업 스크립트
```bash
#!/bin/bash

# 변수 설정
SOURCE_DIR="/home/user/documents"
BACKUP_DIR="/backup"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_NAME="backup_$DATE.tar.gz"

# 백업 실행
echo "백업 시작: $SOURCE_DIR"
tar -czf "$BACKUP_DIR/$BACKUP_NAME" "$SOURCE_DIR"

if [ $? -eq 0 ]; then
    echo "백업 완료: $BACKUP_DIR/$BACKUP_NAME"
else
    echo "백업 실패!"
    exit 1
fi
```

### 시스템 정보 출력 스크립트
```bash
#!/bin/bash

echo "=== 시스템 정보 ==="
echo "호스트명: $(hostname)"
echo "사용자: $(whoami)"
echo "현재 날짜: $(date)"
echo "업타임: $(uptime)"
echo "디스크 사용량:"
df -h | grep -E "^/dev"
echo "메모리 사용량:"
free -h
```

## 14. 모범 사례

### 좋은 스크립트 작성 규칙

| 항목 | 권장사항 | 예시 |
|------|----------|------|
| **Shebang** | 항상 첫 줄에 작성 | `#!/bin/bash` |
| **변수 인용** | 변수는 따옴표로 감싸기 | `echo "$variable"` |
| **에러 처리** | 종료 상태 확인 | `if [ $? -ne 0 ]; then ... fi` |
| **함수 사용** | 반복 코드는 함수로 | ```bash<br>log_message() {<br>  echo "$(date): $1"<br>}``` |
| **주석 작성** | 코드 설명 추가 | `# 사용자 입력 검증` |
| **들여쓰기** | 일관된 들여쓰기 | 2칸 또는 4칸 공백 |
