# 표준 입출력과 파이프라인

## 표준 입출력의 개념

### 표준 입출력 스트림

Linux/Unix 시스템에서 모든 프로세스는 기본적으로 세 개의 파일 디스크립터를 갖습니다:

- **stdin (표준 입력, 0)**: 프로그램이 데이터를 읽어오는 기본 입력 스트림
- **stdout (표준 출력, 1)**: 프로그램이 정상적인 결과를 출력하는 스트림
- **stderr (표준 에러, 2)**: 프로그램이 오류 메시지를 출력하는 스트림

```mermaid
graph TD
    A[프로그램]
    B[표준 입력 stdin] --> A
    A --> C[표준 출력 stdout]
    A --> D[표준 에러 stderr]


```

### 기본 동작

```bash
# 표준 입력에서 읽고 표준 출력으로 출력
cat
# 키보드로 입력하면 화면에 그대로 출력

# 표준 출력 확인
echo "Hello World"
# 화면에 "Hello World" 출력

# 표준 에러 확인
# 에러 메시지가 화면에 출력
ls /nonexistent
# 에러 메시지가 파일에 출력
ls /nonexistent 2> error.log
```

## 텍스트 처리 명령어
명령어 | 주요 기능 | 주요 옵션 예시 | 사용 예시
-- | -- | -- | --
wc | 줄/단어/문자 수 확인 | -l, -w, -m, -c | wc -l file.txt
sort | 라인 정렬 | -n, -r, -k, -u, -t | sort -n score.txt
uniq | 연속 중복 제거 | -c, -d, -u | sort file.txt \| uniq -c
grep | 패턴 검색 | -i, -v, -n, -r, -E | grep -rn "error" logs/
cut | 필드 또는 문자 자르기 | -d, -f, -c | cut -d':' -f1 /etc/passwd
tr | 문자 치환/삭제 | 없음 (인자 기반) | tr A-Z a-z, tr -d '\r'
tail | 파일 끝부분 출력 | -n, -f | tail -f /var/log/messages
diff | 파일 내용 비교 | -u, -y | diff -u old.txt new.txt

## 리다이렉션 (Redirection)

### 출력 리다이렉션

출력 스트림을 파일로 보내는 기능입니다.

```bash
# 표준 출력을 파일로 리다이렉션 (덮어쓰기)
echo "Hello" > output.txt

# 표준 출력을 파일로 리다이렉션 (추가)
echo "World" >> output.txt

# 표준 에러를 파일로 리다이렉션
ls /nonexistent 2> error.txt

# 표준 출력과 에러를 모두 파일로 리다이렉션
ls /home /nonexistent > output.txt 2> error.txt

# 표준 출력과 에러를 같은 파일로 리다이렉션
ls /home /nonexistent > all_output.txt 2>&1

# 더 간단한 방법
ls /home /nonexistent &> all_output.txt
```

### 입력 리다이렉션

파일의 내용을 표준 입력으로 보내는 기능입니다.

```bash
# 파일의 내용을 표준 입력으로 제공
cat < input.txt

# Here Document 사용
cat << EOF
This is a multi-line
input example
EOF

# Here String 사용
cat <<< "Single line input"
```

### 리다이렉션 조합 예제

```bash
# 파일에서 읽어서 정렬 후 다른 파일로 저장
sort < unsorted.txt > sorted.txt

# 명령어 실행 결과를 파일로 저장하되 에러는 화면에 출력
ls /home /nonexistent > output.txt 2>&1
```

## 파이프라인 (Pipeline)

### 파이프의 개념

파이프(`|`)는 한 명령어의 표준 출력을 다른 명령어의 표준 입력으로 연결하는 기능입니다.

```mermaid
graph LR
    A[명령어1] -->|stdout| B[출력]
    B -->|stdin| C[명령어2]
    C -->|stdout| D[출력]
    D -->|stdin| E[명령어3]
```

### 기본 파이프 사용법

```bash
# 파일 목록을 정렬하여 출력
ls | sort

# 파일 목록을 정렬하여 페이지 단위로 출력
ls | sort | less

# 현재 디렉토리의 파일 개수 세기
ls | wc -l

# 프로세스 목록에서 특정 프로세스 찾기
ps aux | grep python
```

### 복합 파이프라인 예제

```bash
# 가장 많이 사용되는 명령어 히스토리 Top 10
history | awk '{print $2}' | sort | uniq -c | sort -nr | head -10

# 특정 확장자 파일들의 총 크기 계산
find . -name "*.txt" | xargs ls -l | awk '{sum += $5} END {print sum}'

# 로그 파일에서 에러 라인 수 계산
cat access.log | grep ERROR | wc -l
```

## 필터 명령어

### 텍스트 처리 필터

**grep** - 패턴 매칭 및 검색
```bash
# 특정 문자열이 포함된 라인 찾기
grep "pattern" filename

# 대소문자 구분 없이 검색
grep -i "pattern" filename

# 라인 번호와 함께 출력
grep -n "pattern" filename

# 패턴이 없는 라인 출력
grep -v "pattern" filename
```

**sed** - 스트림 에디터
```bash
# 문자열 치환
sed 's/old/new/g' filename

# 특정 라인 삭제
sed '2d' filename

# 특정 라인만 출력
sed -n '1,5p' filename
```

**awk** - 텍스트 처리 도구
```bash
# 특정 컬럼만 출력
awk '{print $1, $3}' filename

# 조건에 맞는 라인 처리
awk '$3 > 100 {print $1, $3}' filename

# 합계 계산
awk '{sum += $1} END {print sum}' filename
```

### 정렬 및 중복 제거

**sort** - 정렬
```bash
# 기본 정렬
sort filename

# 숫자 정렬
sort -n filename

# 역순 정렬
sort -r filename

# 특정 컬럼 기준 정렬
sort -k2 filename
```

**uniq** - 중복 제거
```bash
# 중복 라인 제거 (정렬된 데이터 필요)
sort filename | uniq

# 중복 횟수 표시
sort filename | uniq -c

# 중복된 라인만 출력
sort filename | uniq -d
```

### 파일 내용 출력

**cat** - 파일 내용 출력
```bash
# 파일 내용 출력
cat filename

# 여러 파일 연결
cat file1 file2 > combined.txt

# 라인 번호와 함께 출력
cat -n filename
```

**head/tail** - 파일 시작/끝 부분 출력
```bash
# 처음 10라인 출력
head filename

# 처음 5라인 출력
head -5 filename

# 마지막 10라인 출력
tail filename

# 실시간 로그 모니터링
tail -f logfile
```

**cut** - 컬럼 추출
```bash
# 특정 컬럼 추출
cut -d',' -f1,3 filename

# 문자 위치 기준 추출
cut -c1-10 filename
```

### 계산 및 통계

**wc** - 라인, 단어, 문자 수 계산
```bash
# 라인 수 계산
wc -l filename

# 단어 수 계산
wc -w filename

# 문자 수 계산
wc -c filename
```

## 실제 활용 예제

### 로그 분석 파이프라인

```bash
# 웹 로그에서 가장 많이 접근된 IP 상위 10개
cat access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head -10

# 특정 시간대의 404 에러 분석
grep "404" access.log | grep "2024-01-15" | awk '{print $7}' | sort | uniq -c
```

### 시스템 모니터링 파이프라인

```bash
# 메모리 사용량이 높은 프로세스 찾기
ps aux | sort -k4 -nr | head -10

# 디스크 사용량 분석
df -h | grep -v "tmpfs" | sort -k5 -nr
```

### 텍스트 데이터 처리

```bash
# CSV 파일에서 특정 조건 데이터 추출
cat data.csv | grep -v "^#" | cut -d',' -f1,3 | sort | uniq

# 단어 빈도 분석
cat text.txt | tr ' ' '\n' | sort | uniq -c | sort -nr | head -20
```

## 고급 기법

### 프로세스 치환

```bash
# 두 명령어의 결과를 비교
diff <(ls dir1) <(ls dir2)

# 여러 파일의 내용을 동시에 처리
paste <(cut -d',' -f1 file1.csv) <(cut -d',' -f1 file2.csv)
```

### 명명된 파이프 (Named Pipe)

```bash
# 명명된 파이프 생성
mkfifo mypipe

# 한 터미널에서 데이터 전송
echo "Hello" > mypipe

# 다른 터미널에서 데이터 수신
cat < mypipe
```

### 에러 처리와 파이프

```bash
# 파이프에서 에러 무시
command1 2>/dev/null | command2

# 파이프 전체의 종료 상태 확인
command1 | command2 | command3
echo ${PIPESTATUS[@]}  # 각 명령어의 종료 상태
```

## 성능 최적화 팁

### 효율적인 파이프라인 설계

```bash
# 비효율적: 전체 파일을 여러 번 처리
cat large_file.txt | grep pattern | sort | uniq

# 효율적: 먼저 필터링하여 데이터 크기 줄이기
grep pattern large_file.txt | sort | uniq
```

### 메모리 고려사항

```bash
# 대용량 파일의 경우 sort 대신 필요시에만 정렬
# 또는 외부 정렬 알고리즘 사용
sort -T /tmp large_file.txt
```

이러한 표준 입출력과 파이프라인 기법을 마스터하면 Linux/Unix 시스템에서 효율적인 데이터 처리와 시스템 관리가 가능합니다. 각 도구의 특성을 이해하고 적절히 조합하여 사용하는 것이 중요합니다.