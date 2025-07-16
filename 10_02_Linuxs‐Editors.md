- 주요 편집기 : nano, vim, emacs

### 5.1 텍스트 에디터 소개
- **텍스트 파일 vs 바이너리 파일**
  - 텍스트 파일: 사람이 읽을 수 있는 형태
  - 바이너리 파일: 컴퓨터가 처리하는 형태


### 편집기 비교표

| 편집기 | 난이도 | 특징 | 주요 용도 |
|--------|--------|------|-----------|
| **nano** | 초급 | 직관적이고 간단한 인터페이스 | 간단한 파일 편집, 초보자용 |
| **vim** | 고급 | 강력한 기능, 모드 기반 편집 | 프로그래밍, 복잡한 텍스트 편집 |
| **emacs** | 고급 | 확장성이 뛰어난 통합 환경 | 프로그래밍, 문서 작성, 다목적 |

### nano
```bash
# 파일 생성 및 열기:
   nano example.txt

# 파일에 텍스트 입력:
   This is a test file.
   Nano is easy to use!

# 파일 저장: Ctrl + O, Enter를 눌러 `example.txt`로 저장.

# Nano 종료:Ctrl + X

# 파일 내용 확인
   cat example.txt
   This is a test file.
   Nano is easy to use!
```
### vim
```bash
# 파일 생성 및 열기:
vim example.txt
```

```bash
# 입력 모드 진입 (편집 모드):
i
```

```bash
# 파일에 텍스트 입력:
This is a test file.
Vim is powerful!
```

```bash
# 입력 모드 종료 (명령 모드로 복귀):
Esc
```

```bash
# 파일 저장 및 종료:
:wq
```

```bash
# 파일 내용 확인:
cat example.txt
This is a test file.
Vim is powerful!
```

### 5.2 Vim 에디터 기초
- **Vim 모드**
  ```mermaid
  graph LR
      A[Normal Mode] --> B[Insert Mode]
      B --> A
      A --> C[Command Mode]
      C --> A
      A --> D[Visual Mode]
      D --> A
  ```

- **기본 Vim 명령어**
  ```bash
  vim filename.txt              # 파일 열기
  
  # Insert Mode 진입
  i                            # 커서 위치에서 입력
  a                            # 커서 다음 위치에서 입력
  o                            # 새 줄에서 입력
  
  # 저장 및 종료
  :w                           # 저장
  :q                           # 종료
  :wq                          # 저장 후 종료
  :q!                          # 강제 종료
  ```

### 5.3 효율적인 Vim 사용법
- **커서 이동**
  ```bash
  h, j, k, l                   # 좌, 하, 상, 우
  w                            # 다음 단어로
  b                            # 이전 단어로
  gg                           # 파일 시작으로
  G                            # 파일 끝으로
  :n                           # n번째 줄로
  ```

- **편집 명령어**
  ```bash
  x                            # 문자 삭제
  dd                           # 줄 삭제
  yy                           # 줄 복사
  p                            # 붙여넣기
  u                            # 실행 취소
  Ctrl+r                       # 재실행
  ```

### 5.4 검색과 치환
- **검색 기능**
  ```bash
  /pattern                     # 패턴 검색
  ?pattern                     # 역방향 검색
  n                            # 다음 검색 결과
  N                            # 이전 검색 결과
  ```

- **치환 기능**
  ```bash
  :s/old/new/                  # 현재 줄에서 첫 번째 치환
  :s/old/new/g                 # 현재 줄에서 모든 치환
  :%s/old/new/g                # 전체 파일에서 모든 치환
  ```

### 5.5 기본 텍스트 처리 도구
- **문자 수 세기**
  ```bash
  wc filename.txt              # 줄, 단어, 바이트 수
  wc -l filename.txt           # 줄 수만
  wc -w filename.txt           # 단어 수만
  wc -c filename.txt           # 바이트 수만
  ```

- **정렬과 중복 제거**
  ```bash
  sort filename.txt            # 정렬
  sort -r filename.txt         # 역순 정렬
  sort -n filename.txt         # 숫자 정렬
  uniq filename.txt            # 중복 제거
  sort filename.txt | uniq     # 정렬 후 중복 제거
  ```

### emacs
```bash
# 파일 생성 및 열기:
emacs example.txt
```

```bash
# 파일에 텍스트 입력:
This is a test file.
Emacs is versatile!
```

```bash
# 파일 저장: 
Ctrl + X, Ctrl + S
```

```bash
# Emacs 종료:
Ctrl + X, Ctrl + C
```

```bash
# 파일 내용 확인:
cat example.txt
This is a test file.
Emacs is versatile!
```
