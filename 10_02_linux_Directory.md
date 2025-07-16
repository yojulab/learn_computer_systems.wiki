### 3.1 리눅스 파일 시스템 구조
- **계층적 디렉터리 구조**

```mermaid
graph TD;
    root["/"]
    root --> bin["/bin"]
    root --> etc["/etc"]
    root --> home["/home"]
    root --> usr["/usr"]
    root --> var["/var"]
    root --> tmp["/tmp"]
    root --> dev["/dev"]
    root --> proc["/proc"]
    home --> user1["/home/user1"]
    home --> user2["/home/user2"]
```

### 3.2 주요 디렉터리 설명
- **시스템 디렉터리**
  - `/bin`: 기본 명령어
  - `/etc`: 설정 파일
  - `/home`: 사용자 홈 디렉터리
  - `/usr`: 사용자 프로그램
  - `/var`: 가변 데이터
  - `/tmp`: 임시 파일

### 3.3 경로 개념
- **절대 경로 vs 상대 경로**
  ```bash
  # 절대 경로
  /home/user/documents/file.txt
  
  # 상대 경로
  ./documents/file.txt
  ../user/documents/file.txt
  ```

### 3.4 디렉터리 이동과 탐색
- **기본 탐색 명령어**
  ```bash
  pwd                 # 현재 위치 확인
  cd /home/user      # 절대 경로로 이동
  cd documents       # 상대 경로로 이동
  cd ..              # 상위 디렉터리로 이동
  cd ~               # 홈 디렉터리로 이동
  cd -               # 이전 디렉터리로 이동
  ```

### 3.5 파일 목록 확인
- **ls 명령어 활용**
  ```bash
  ls                 # 기본 목록
  ls -l              # 상세 정보
  ls -a              # 숨김 파일 포함
  ls -la             # 상세 정보 + 숨김 파일
  ls -lh             # 파일 크기를 읽기 쉽게
  ls -R              # 하위 디렉터리까지 재귀적 표시
  ```
