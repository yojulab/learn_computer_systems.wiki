### 프롬프트와 터미널
- **프롬프트 구성 요소**
  ```bash
  [user@hostname current_directory]$
  ```
- **터미널 환경**
  - 물리적 터미널 vs 가상 터미널
  - 터미널 에뮬레이터

### 명령어 기본 구조
```mermaid
graph LR
    A[Command] --> B[Options]
    B --> C[Arguments]
    D[ls] --> E[-l -a]
    E --> F["/home/user"]
```

### 명령어 편집 기능
- **커맨드 라인 편집**
  - Ctrl+A: 행의 시작으로 이동
  - Ctrl+E: 행의 끝으로 이동
  - Ctrl+U: 커서 앞 내용 삭제
  - Ctrl+K: 커서 뒤 내용 삭제

- **자동 완성과 명령 이력**
  - Tab 키를 이용한 자동 완성
  - 위/아래 화살표로 명령 이력 탐색
  - `history` 명령어 활용

### 1. **`ls`**: 디렉터리의 파일과 폴더 목록을 출력합니다.
```bash
# 현재 디렉터리의 파일과 폴더 목록 보기
ls

# 모든 파일(숨김 파일 포함)과 자세한 정보(권한, 소유자, 크기 등) 보기
ls -la
```
### 2. **`pwd`: 현재 경로 확인**

```bash
pwd
```

- 현재 작업 중인 디렉토리의 절대 경로를 확인.


3. **`cd`**: 현재 작업 디렉터리를 변경합니다.
```bash
# 홈 디렉터리로 이동
cd ~

# 상위 디렉터리로 이동
cd ..

# 특정 디렉터리로 이동
cd /usr/local/bin
```

### 4. **`mkdir`: 디렉토리 생성**

```bash
mkdir new_directory
```

- 새로운 디렉토리를 생성하려면 `mkdir` 명령어를 사용.

### 5. **`cat`: 파일 내용 출력**

```bash
cat file.txt
```

- 파일의 내용을 출력하려면 `cat` 명령어를 사용.

### 6. **`cp`: 파일 복사**

```bash
cp file.txt /path/to/destination
```

- 파일을 다른 위치로 복사하려면 `cp` 명령어를 사용.

```bash
cp -r dir/ /path/to/destination
```

- 디렉토리를 복사하려면 `-r` 옵션을 사용.

### 7. **`mv`: 파일 이동 또는 이름 변경**

```bash
mv file.txt /path/to/destination
```

- 파일을 이동하려면 `mv` 명령어를 사용.

```bash
mv old_name.txt new_name.txt
```

- 파일의 이름을 변경하려면 `mv` 명령어를 사용.


### 시스템 관리 명령어
1. **`sudo`**: 관리자 권한으로 명령을 실행합니다.
```bash
# 관리자 권한으로 패키지 설치
sudo apt install git

# 시스템 파일 수정 (관리자 권한이 필요)
sudo nano /etc/hosts
```
2. **`apt`**: 패키지 설치, 업데이트, 삭제 등 패키지 관리를 수행합니다.
```bash
# 패키지 목록 업데이트
sudo apt update

# 패키지 설치
sudo apt install vim

# 패키지 삭제
sudo apt remove vim
```