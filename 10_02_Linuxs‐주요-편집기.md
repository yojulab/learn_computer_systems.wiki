- 주요 편집기 : nano, vim, emacs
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
