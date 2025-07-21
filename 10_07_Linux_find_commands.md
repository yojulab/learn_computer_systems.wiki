## 기본 문법
```bash
find [검색경로] [검색조건] [액션]
```

## 주요 검색 조건

**파일명으로 검색:**
```bash
find /home -name "*.txt"          # .txt 확장자 파일 검색
find . -name "config*"            # config로 시작하는 파일
find / -iname "README*"           # 대소문자 구분 없이 검색
```

**파일 타입으로 검색:**
```bash
find /var -type f                 # 일반 파일만 검색
find /home -type d                # 디렉토리만 검색
find /dev -type l                 # 심볼릭 링크만 검색
```

**크기로 검색:**
```bash
find . -size +100M                # 100MB보다 큰 파일
find /tmp -size -1k               # 1KB보다 작은 파일
find . -size 50c                  # 정확히 50바이트 파일
```

**시간으로 검색:**
```bash
find . -mtime -7                  # 7일 이내 수정된 파일
find /var/log -atime +30          # 30일 이상 접근되지 않은 파일
find . -ctime -1                  # 1일 이내 생성/변경된 파일
```

**권한으로 검색:**
```bash
find /home -perm 755              # 755 권한을 가진 파일
find . -perm -644                 # 최소 644 권한을 가진 파일
find /tmp -perm /022              # 그룹이나 기타 사용자가 쓰기 가능한 파일
```

## 주요 액션

**기본 출력:**
```bash
find . -name "*.log" -print       # 찾은 파일 경로 출력 (기본값)
```

**파일 삭제:**
```bash
find /tmp -name "*.tmp" -delete   # 찾은 파일 삭제
find . -type f -empty -delete     # 빈 파일 삭제
```

**명령 실행:**
```bash
find . -name "*.txt" -exec cat {} \;           # 각 파일에 대해 cat 실행
find /home -name "*.bak" -exec rm -f {} \;     # 백업 파일 삭제
find . -type f -exec chmod 644 {} \;           # 모든 파일 권한을 644로 변경
```

**xargs와 함께 사용:**
```bash
find . -name "*.log" | xargs grep "error"      # 로그 파일에서 "error" 검색
find /var -type f -name "*.tmp" | xargs rm     # 임시 파일 삭제
```

## 복합 조건

**AND 조건:**
```bash
find . -name "*.txt" -size +1M                 # .txt이면서 1MB보다 큰 파일
find /home -type f -mtime -7 -user john        # john이 소유하고 7일 이내 수정된 파일
```

**OR 조건:**
```bash
find . \( -name "*.txt" -o -name "*.log" \)    # .txt 또는 .log 파일
find . -type f \( -name "*.bak" -o -name "*.tmp" \)
```

**NOT 조건:**
```bash
find . -type f ! -name "*.txt"                 # .txt가 아닌 파일
find /home ! -user root                        # root가 소유하지 않은 파일
```

## 실용적인 예제

```bash
# 큰 파일 찾기 (100MB 이상)
find / -type f -size +100M 2>/dev/null

# 최근 변경된 설정 파일 찾기
find /etc -name "*.conf" -mtime -1

# 빈 디렉토리 찾아서 삭제
find . -type d -empty -delete

# 특정 확장자 파일의 총 개수
find . -name "*.py" | wc -l

# 권한이 잘못 설정된 파일 찾기
find /var/www -type f ! -perm 644

# 심볼릭 링크가 깨진 파일 찾기
find /usr -type l ! -exec test -e {} \; -print
```