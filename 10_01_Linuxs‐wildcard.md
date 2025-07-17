## 1. 와일드카드란 무엇인가?

### 1.1 정의
**와일드카드(Wildcard)**는 파일명이나 경로명에서 특정 패턴을 나타내는 특수 문자입니다. 하나 이상의 문자를 대신하여 파일이나 디렉터리를 효율적으로 선택할 수 있게 해줍니다.

### 1.2 왜 와일드카드를 사용하는가?
- **효율성**: 여러 파일을 한 번에 처리
- **편의성**: 복잡한 파일명 패턴을 간단히 표현
- **생산성**: 반복적인 작업을 자동화
- **유연성**: 다양한 조건으로 파일 선택

### 1.3 와일드카드 vs 정규표현식
- **와일드카드**: 파일명 패턴 매칭에 특화
- **정규표현식**: 텍스트 패턴 매칭에 더 강력하고 복잡

---

## 2. 기본 와일드카드 문자

| 와일드카드 | 의미 | 예시 |
|-----------|------|------|
| `*` | 0개 이상의 모든 문자 | `*.txt` |
| `?` | 정확히 1개의 문자 | `file?.txt` |
| `[]` | 대괄호 안의 문자 중 하나 | `[abc].txt` |
| `{}` | 중괄호 안의 패턴 중 하나 | `{file1,file2}.txt` |

---

## 3. 별표(*) 와일드카드

### 3.1 기본 개념
`*`는 **0개 이상의 모든 문자**를 의미합니다.

### 3.2 사용 예시

```bash
# 모든 파일 목록
ls *

# 모든 .txt 파일
ls *.txt

# file로 시작하는 모든 파일
ls file*

# .log로 끝나는 모든 파일
ls *.log

# 중간에 특정 문자열이 포함된 파일
ls *report*

# 확장자가 없는 파일들
ls *[!.]*
```

### 3.3 실습 예제

```bash
# 실습 환경 구성
touch report.txt data.csv backup.tar
touch file1.txt file2.txt file3.doc
touch image.jpg photo.png

# 다양한 * 패턴 테스트
ls *           # 모든 파일
ls *.txt       # .txt 파일만
ls file*       # file로 시작
ls *.*         # 확장자가 있는 파일
ls *[0-9]*     # 숫자가 포함된 파일
```

---

## 4. 물음표(?) 와일드카드

### 4.1 기본 개념
`?`는 **정확히 1개의 문자**를 의미합니다.

### 4.2 사용 예시

```bash
# 정확히 한 글자가 다른 파일
ls file?.txt     # file1.txt, file2.txt, filea.txt

# 두 글자가 다른 파일
ls file??.txt    # file01.txt, file02.txt, fileAB.txt

# 특정 위치의 한 글자만 다른 파일
ls test?.log     # test1.log, test2.log, testA.log

# 확장자의 한 글자가 다른 파일
ls image.jp?     # image.jpg, image.jpeg의 일부
```

### 4.3 실습 예제

```bash
# 실습 환경 구성
touch file1.txt file2.txt file10.txt
touch test1.log test2.log testA.log
touch data1.csv data22.csv

# ? 패턴 테스트
ls file?.txt     # file1.txt, file2.txt (file10.txt 제외)
ls test?.log     # test1.log, test2.log, testA.log
ls data?.csv     # data1.csv만 (data22.csv 제외)
```

---

## 5. 대괄호([]) 와일드카드

### 5.1 기본 개념
`[]`는 **대괄호 안의 문자 중 하나**를 의미합니다.

### 5.2 문자 범위 지정

```bash
# 특정 문자들 중 하나
ls file[123].txt     # file1.txt, file2.txt, file3.txt

# 문자 범위 지정
ls file[1-3].txt     # file1.txt, file2.txt, file3.txt
ls file[a-z].txt     # filea.txt, fileb.txt, filec.txt
ls file[A-Z].txt     # fileA.txt, fileB.txt, fileC.txt

# 숫자 범위
ls data[0-9].csv     # data0.csv ~ data9.csv
ls backup[0-9][0-9].tar  # backup01.tar ~ backup99.tar
```

### 5.3 부정 패턴 (!)

```bash
# 특정 문자가 아닌 것
ls file[!123].txt    # file1.txt, file2.txt, file3.txt가 아닌 것
ls file[!a-z].txt    # 소문자가 아닌 것
ls *[!0-9].txt       # 숫자로 끝나지 않는 .txt 파일
```

### 5.4 실습 예제

```bash
# 실습 환경 구성
touch file1.txt file2.txt file3.txt filea.txt fileb.txt
touch data1.csv data2.csv data5.csv dataA.csv
touch backup01.tar backup02.tar backup99.tar

# [] 패턴 테스트
ls file[1-3].txt     # file1.txt, file2.txt, file3.txt
ls file[a-b].txt     # filea.txt, fileb.txt
ls file[!1-3].txt    # filea.txt, fileb.txt
ls data[1-9].csv     # data1.csv, data2.csv, data5.csv
ls backup[0-9][0-9].tar  # backup01.tar, backup02.tar, backup99.tar
```

---

## 6. 중괄호({}) 확장

### 6.1 기본 개념
`{}`는 **중괄호 안의 패턴 중 하나**를 의미합니다. (Brace Expansion)

### 6.2 사용 예시

```bash
# 여러 파일명 지정
ls {file1,file2,file3}.txt

# 여러 확장자 지정
ls report.{txt,doc,pdf}

# 여러 디렉터리 지정
ls {home,tmp,var}/*

# 숫자 범위 (Bash 4.0+)
ls file{1..5}.txt        # file1.txt ~ file5.txt
ls backup{2020..2024}.tar  # backup2020.tar ~ backup2024.tar

# 문자 범위 (Bash 4.0+)
ls file{a..z}.txt        # filea.txt ~ filez.txt
```

### 6.3 중첩 사용

```bash
# 중괄호 중첩
ls {file,data}{1,2}.{txt,csv}
# 결과: file1.txt, file1.csv, file2.txt, file2.csv, 
#       data1.txt, data1.csv, data2.txt, data2.csv

# 복잡한 패턴
ls {backup,archive}_{2023,2024}.{tar,zip}
```

### 6.4 실습 예제

```bash
# 실습 환경 구성
touch file1.txt file2.txt file3.txt
touch report.txt report.doc report.pdf
touch backup_2023.tar backup_2024.tar

# {} 패턴 테스트
ls {file1,file2}.txt     # file1.txt, file2.txt
ls report.{txt,doc,pdf}  # report.txt, report.doc, report.pdf
ls file{1..3}.txt        # file1.txt, file2.txt, file3.txt
ls backup_{2023,2024}.tar  # backup_2023.tar, backup_2024.tar
```

---

## 7. 와일드카드 조합 활용

### 7.1 복합 패턴

```bash
# * + ? 조합
ls file?*.txt           # file1.txt, file1a.txt, file2_backup.txt

# * + [] 조합
ls *[0-9]*.txt          # 숫자가 포함된 .txt 파일

# ? + [] 조합
ls file[1-3]?.txt       # file1a.txt, file2b.txt, file3c.txt

# 모든 조합
ls *[!0-9]*.{txt,log}   # 숫자가 없는 .txt, .log 파일
```

### 7.2 실제 활용 예제

```bash
# 로그 파일 관리
ls access_*.log         # 접근 로그 파일들
ls error_2024*.log      # 2024년 에러 로그들
ls *[0-9][0-9][0-9][0-9].log  # 4자리 숫자가 포함된 로그

# 백업 파일 관리
ls backup_*_{01..31}.tar    # 월별 백업 파일
ls *backup*.{tar,zip,gz}    # 모든 백업 압축 파일

# 이미지 파일 관리
ls {image,photo,pic}*.{jpg,png,gif}  # 이미지 파일들
ls *_thumb.{jpg,png}        # 썸네일 이미지들
```

---

## 8. 실전 예제와 활용법

### 8.1 파일 관리 작업

```bash
# 특정 확장자 파일 복사
cp *.txt backup_folder/

# 특정 패턴 파일 이동
mv *_temp.* temp_folder/

# 특정 날짜 파일 삭제 (주의!)
rm log_2023*.txt

# 파일 이름 일괄 변경
for file in *.jpeg; do
    mv "$file" "${file%.jpeg}.jpg"
done
```

### 8.2 검색 및 필터링

```bash
# 특정 크기 이상의 파일
ls -la *[0-9]*.txt | awk '$5 > 1000'

# 특정 권한을 가진 파일
ls -la script*.sh

# 최근 수정된 파일
ls -lt *.{txt,log} | head -10
```

### 8.3 아카이브 및 압축

```bash
# 특정 패턴 파일 압축
tar -czf backup.tar.gz *.{txt,doc}

# 로그 파일 아카이브
tar -czf logs_$(date +%Y%m%d).tar.gz *.log

# 이미지 파일 압축
zip images.zip *.{jpg,png,gif}
```

---

## 9. 주의사항과 팁

### 9.1 주의사항

#### 공백이 포함된 파일명
```bash
# 잘못된 예
ls My Document*.txt

# 올바른 예
ls "My Document"*.txt
ls My\ Document*.txt
```

#### 숨김 파일 처리
```bash
# 숨김 파일 포함
ls .*

# 숨김 파일 제외하고 모든 파일
ls *

# 특정 숨김 파일만
ls .config*
```

#### 와일드카드 이스케이프
```bash
# 실제 * 문자가 포함된 파일명 찾기
ls \*important\*

# 와일드카드 문자를 문자 그대로 사용
ls "file*.txt"
```

### 9.2 성능 최적화 팁

```bash
# 불필요한 와일드카드 사용 피하기
ls file1.txt file2.txt    # 더 효율적
ls file[12].txt           # 덜 효율적

# 구체적인 패턴 사용
ls *.txt                  # 좋음
ls *                      # 느림 (많은 파일이 있을 때)
```

### 9.3 디버깅 팁

```bash
# 와일드카드 패턴 테스트
echo *.txt               # 실제 매치되는 파일 확인
echo file[1-3].txt       # 패턴 결과 미리 보기

# 와일드카드 확장 비활성화
set -o noglob
ls *.txt                 # 문자 그대로 출력
set +o noglob
```

---
