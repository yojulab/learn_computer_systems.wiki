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

### 4.1 파일과 디렉터리 생성
- **디렉터리 생성**
  ```bash
  mkdir directory_name           # 디렉터리 생성
  mkdir -p parent/child/grandchild  # 중간 디렉터리까지 생성
  mkdir dir1 dir2 dir3          # 여러 디렉터리 동시 생성
  ```

- **파일 생성**
  ```bash
  touch filename.txt            # 빈 파일 생성
  touch file1.txt file2.txt     # 여러 파일 동시 생성
  touch /path/to/file.txt       # 특정 경로에 파일 생성
  ```

### 4.2 파일 내용 확인
- **파일 내용 출력**
  ```bash
  cat filename.txt              # 전체 내용 출력
  less filename.txt             # 페이지 단위로 보기
  head filename.txt             # 처음 10줄 출력
  tail filename.txt             # 마지막 10줄 출력
  head -n 5 filename.txt        # 처음 5줄 출력
  tail -f filename.txt          # 실시간 모니터링
  ```

### 4.3 파일과 디렉터리 복사
- **복사 명령어**
  ```bash
  cp source.txt destination.txt    # 파일 복사
  cp -r source_dir dest_dir       # 디렉터리 복사
  cp *.txt backup/                # 패턴 매칭으로 복사
  cp -i source.txt dest.txt       # 덮어쓰기 확인
  ```

### 4.4 파일과 디렉터리 이동/이름 변경
- **이동 명령어**
  ```bash
  mv oldname.txt newname.txt      # 파일 이름 변경
  mv file.txt /path/to/directory/ # 파일 이동
  mv directory1 directory2       # 디렉터리 이름 변경
  ```

### 4.5 파일과 디렉터리 삭제
- **삭제 명령어**
  ```bash
  rm filename.txt                 # 파일 삭제
  rm -i filename.txt              # 삭제 확인
  rm -r directory_name            # 디렉터리 삭제
  rm -rf directory_name           # 강제 삭제
  rmdir empty_directory           # 빈 디렉터리 삭제
  ```

### 4.6 링크 생성
- **하드 링크와 심볼릭 링크**
  ```bash
  ln original.txt hardlink.txt        # 하드 링크
  ln -s /path/to/original.txt symlink.txt  # 심볼릭 링크
  ```
