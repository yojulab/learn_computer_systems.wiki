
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

### 6.1 사용자와 그룹 관리
- **사용자 정보 확인**
  ```bash
  whoami                       # 현재 사용자
  id                           # 사용자 ID 정보
  groups                       # 소속 그룹 확인
  cat /etc/passwd             # 시스템 사용자 목록
  ```

### 6.2 파일 권한 관리
- **권한 구조**
  ```mermaid
  graph LR
      A[Permission] --> B[User]
      A --> C[Group]
      A --> D[Others]
      
      B --> E[r w x]
      C --> F[r w x]
      D --> G[r w x]
  ```

- **권한 표기법**
  ```bash
  # 기호 표기법
  rwx rwx rwx    # 소유자, 그룹, 기타
  
  # 숫자 표기법
  7 = 4+2+1 = rwx
  6 = 4+2   = rw-
  5 = 4+1   = r-x
  4 = 4     = r--
  ```

- **권한 변경**
  ```bash
  chmod 755 filename.txt       # 숫자로 권한 변경
  chmod u+x filename.txt       # 사용자에게 실행 권한 추가
  chmod g-w filename.txt       # 그룹에서 쓰기 권한 제거
  chmod o=r filename.txt       # 기타 사용자에게 읽기 권한만
  ```

### 6.3 소유권 변경
- **소유자와 그룹 변경**
  ```bash
  chown user:group filename.txt    # 소유자와 그룹 변경
  chown user filename.txt          # 소유자만 변경
  chown :group filename.txt        # 그룹만 변경
  chown -R user:group directory/   # 디렉터리 재귀적 변경
  ```

### 6.4 슈퍼 사용자 권한
- **sudo 사용법**
  ```bash
  sudo command                 # 관리자 권한으로 명령 실행
  sudo -u username command     # 특정 사용자 권한으로 실행
  sudo su                      # 루트 사용자로 전환
  sudo -l                      # 사용 가능한 sudo 명령 확인
  ```
-----------------------------------------------------
## 1. Linux 권한 시스템 개요

### 1.1 권한의 기본 개념
Linux는 멀티유저 시스템으로, 파일과 디렉터리에 대한 접근을 제어하기 위해 권한 시스템을 사용합니다.

### 1.2 권한의 세 가지 유형
- **읽기(Read, r)**: 파일 내용 읽기, 디렉터리 내용 조회
- **쓰기(Write, w)**: 파일 수정, 디렉터리 내 파일 생성/삭제
- **실행(Execute, x)**: 파일 실행, 디렉터리 진입

### 1.3 권한 대상자
- **소유자(Owner, u)**: 파일/디렉터리를 생성한 사용자
- **그룹(Group, g)**: 파일/디렉터리가 속한 그룹의 사용자들
- **기타(Others, o)**: 소유자와 그룹에 속하지 않는 모든 사용자

## 2. 권한 확인 명령어

### 2.1 ls 명령어
```bash
ls -l
```
**출력 예시:**
```
-rw-r--r-- 1 user group 1024 Jan 15 10:30 file.txt
drwxr-xr-x 2 user group 4096 Jan 15 10:25 directory
```

**권한 표시 해석:**
- 첫 번째 문자: 파일 유형 (`-`: 일반파일, `d`: 디렉터리, `l`: 심볼릭 링크)
- 2-4번째 문자: 소유자 권한 (rwx)
- 5-7번째 문자: 그룹 권한 (rwx)
- 8-10번째 문자: 기타 사용자 권한 (rwx)

### 2.2 stat 명령어
```bash
stat filename
```
파일의 상세한 정보와 권한을 확인할 수 있습니다.

## 3. 권한 변경 명령어

### 3.1 chmod 명령어 (권한 변경)

#### 3.1.1 기호 표기법
```bash
chmod [대상][연산자][권한] 파일명
```

**대상:**
- `u`: 소유자 (user)
- `g`: 그룹 (group)
- `o`: 기타 (others)
- `a`: 모든 사용자 (all)

**연산자:**
- `+`: 권한 추가
- `-`: 권한 제거
- `=`: 권한 설정 (기존 권한 덮어쓰기)

**권한:**
- `r`: 읽기
- `w`: 쓰기
- `x`: 실행

**예시:**
```bash
chmod u+x file.txt          # 소유자에게 실행 권한 추가
chmod g-w file.txt          # 그룹에서 쓰기 권한 제거
chmod o=r file.txt          # 기타 사용자에게 읽기 권한만 부여
chmod a+x script.sh         # 모든 사용자에게 실행 권한 추가
chmod u+rw,g+r,o-rwx file.txt  # 복합 권한 설정
```

#### 3.1.2 숫자 표기법 (8진법)
각 권한을 숫자로 표현:
- 읽기(r) = 4
- 쓰기(w) = 2
- 실행(x) = 1

**권한 조합:**
- 0: 권한 없음 (---)
- 1: 실행만 (--x)
- 2: 쓰기만 (-w-)
- 3: 쓰기+실행 (-wx)
- 4: 읽기만 (r--)
- 5: 읽기+실행 (r-x)
- 6: 읽기+쓰기 (rw-)
- 7: 모든 권한 (rwx)

**예시:**
```bash
chmod 755 file.txt          # rwxr-xr-x
chmod 644 file.txt          # rw-r--r--
chmod 777 file.txt          # rwxrwxrwx
chmod 600 file.txt          # rw-------
chmod 444 file.txt          # r--r--r--
```

#### 3.1.3 chmod 옵션
```bash
chmod -R 755 directory/     # 재귀적으로 디렉터리와 하위 파일들 권한 변경
chmod -v 644 file.txt       # 변경 과정을 상세히 출력
chmod --reference=ref_file target_file  # 참조 파일과 동일한 권한 설정
```

### 3.2 chown 명령어 (소유권 변경)

#### 3.2.1 기본 사용법
```bash
chown [옵션] 소유자[:그룹] 파일명
```

**예시:**
```bash
chown user1 file.txt           # 소유자를 user1로 변경
chown user1:group1 file.txt    # 소유자를 user1, 그룹을 group1로 변경
chown :group1 file.txt         # 그룹만 group1로 변경
chown user1: file.txt          # 소유자를 user1로, 그룹을 user1의 기본 그룹으로 변경
```

#### 3.2.2 chown 옵션
```bash
chown -R user1:group1 directory/   # 재귀적으로 디렉터리와 하위 파일들 소유권 변경
chown -v user1 file.txt            # 변경 과정을 상세히 출력
chown --reference=ref_file target_file  # 참조 파일과 동일한 소유권 설정
```

### 3.3 chgrp 명령어 (그룹 변경)

#### 3.3.1 기본 사용법
```bash
chgrp [옵션] 그룹명 파일명
```

**예시:**
```bash
chgrp group1 file.txt          # 그룹을 group1로 변경
chgrp -R group1 directory/     # 재귀적으로 그룹 변경
chgrp -v group1 file.txt       # 변경 과정을 상세히 출력
```

## 4. 특수 권한

### 4.1 SetUID (Set User ID)
파일 실행 시 소유자의 권한으로 실행됩니다.
```bash
chmod u+s file              # SetUID 설정
chmod 4755 file             # 숫자로 SetUID 설정
```

### 4.2 SetGID (Set Group ID)
파일 실행 시 그룹의 권한으로 실행됩니다.
```bash
chmod g+s file              # SetGID 설정
chmod 2755 file             # 숫자로 SetGID 설정
```

### 4.3 Sticky Bit
디렉터리에 설정하면 파일 소유자만 파일을 삭제할 수 있습니다.
```bash
chmod +t directory          # Sticky Bit 설정
chmod 1755 directory        # 숫자로 Sticky Bit 설정
```

## 5. 권한 관련 유틸리티

### 5.1 umask 명령어
새로 생성되는 파일과 디렉터리의 기본 권한을 설정합니다.
```bash
umask                       # 현재 umask 값 확인
umask 022                   # umask 값 설정
umask -S                    # 기호 형태로 umask 값 출력
```

**umask 계산:**
- 파일 기본 권한: 666 - umask
- 디렉터리 기본 권한: 777 - umask

### 5.2 find 명령어로 권한 검색
```bash
find /path -perm 755        # 755 권한을 가진 파일 검색
find /path -perm -644       # 최소 644 권한을 가진 파일 검색
find /path -perm /u+x       # 소유자 실행 권한이 있는 파일 검색
find /path -user username   # 특정 사용자 소유 파일 검색
find /path -group groupname # 특정 그룹 소유 파일 검색
```

## 6. 실습 예제

### 6.1 기본 권한 관리 시나리오
```bash
# 1. 파일 생성 및 권한 확인
touch example.txt
ls -l example.txt

# 2. 소유자에게만 읽기/쓰기 권한 부여
chmod 600 example.txt

# 3. 그룹에 읽기 권한 추가
chmod g+r example.txt

# 4. 실행 스크립트 생성 및 권한 설정
echo '#!/bin/bash' > script.sh
echo 'echo "Hello World"' >> script.sh
chmod 755 script.sh
./script.sh

# 5. 디렉터리 생성 및 권한 설정
mkdir shared_dir
chmod 755 shared_dir
chown user1:group1 shared_dir
```

### 6.2 보안 강화 시나리오
```bash
# 1. 민감한 파일 보호
chmod 600 sensitive_file.txt
chown root:root sensitive_file.txt

# 2. 공유 디렉터리 설정 (Sticky Bit 사용)
mkdir /tmp/shared
chmod 1777 /tmp/shared

# 3. 백업 스크립트 권한 설정
chmod 700 backup_script.sh
chown root:root backup_script.sh
```

## 7. 권한 관리 모범 사례

### 7.1 보안 원칙
- **최소 권한 원칙**: 필요한 최소한의 권한만 부여
- **정기적인 권한 점검**: 불필요한 권한 제거
- **중요 파일 보호**: 민감한 파일은 소유자만 접근 가능하도록 설정

### 7.2 일반적인 권한 설정
```bash
# 일반 파일
chmod 644 file.txt          # 소유자: rw-, 그룹/기타: r--

# 실행 파일
chmod 755 script.sh         # 소유자: rwx, 그룹/기타: r-x

# 디렉터리
chmod 755 directory/        # 소유자: rwx, 그룹/기타: r-x

# 민감한 파일
chmod 600 private_file.txt  # 소유자만: rw-

# 공유 디렉터리
chmod 775 shared_dir/       # 소유자/그룹: rwx, 기타: r-x
```

### 7.3 주의사항
- `chmod 777`과 같은 모든 권한 부여는 보안상 위험
- 시스템 파일의 권한은 함부로 변경하지 않기
- SetUID/SetGID 권한은 신중하게 사용
- 정기적인 권한 감사 실시

## 8. 문제 해결 팁

### 8.1 권한 오류 해결
```bash
# Permission denied 오류 시
ls -l filename              # 권한 확인
chmod +r filename           # 읽기 권한 추가
sudo chmod 644 filename     # 관리자 권한으로 변경

# 소유권 문제 해결
sudo chown $USER:$USER filename  # 현재 사용자로 소유권 변경
```

### 8.2 권한 복구
```bash
# 디렉터리 권한 일괄 복구
find directory/ -type d -exec chmod 755 {} \;  # 디렉터리
find directory/ -type f -exec chmod 644 {} \;  # 파일
```