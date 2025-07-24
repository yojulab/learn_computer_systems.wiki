## 1. 프로세스 개념과 기본 이해

### 1.1 프로세스란?
프로세스는 **실행 중인 프로그램**을 의미합니다. 메모리에 적재되어 CPU의 할당을 받을 수 있는 상태가 된 프로그램입니다.

### 1.2 프로세스 vs 프로그램
- **프로그램**: 디스크에 저장된 실행 가능한 파일 (정적 개체)
- **프로세스**: 메모리에 적재되어 실행되는 프로그램의 인스턴스 (동적 개체)

### 1.3 프로세스의 구성 요소
- **코드 영역 (Text Segment)**: 실행할 프로그램 코드
- **데이터 영역 (Data Segment)**: 전역 변수, 정적 변수
- **힙 영역 (Heap)**: 동적 메모리 할당 공간
- **스택 영역 (Stack)**: 지역 변수, 함수 호출 정보

## 2. 프로세스 상태 (Process States)

### 2.1 기본 프로세스 상태
```
생성(New) → 준비(Ready) → 실행(Running) → 종료(Terminated)
                ↑              ↓
               대기(Waiting/Blocked)
```

### 2.2 각 상태별 설명
- **New**: 프로세스가 생성되는 중
- **Ready**: CPU 할당을 기다리는 상태
- **Running**: CPU를 할당받아 실행 중인 상태
- **Waiting/Blocked**: I/O 작업 등을 기다리는 상태
- **Terminated**: 실행이 완료된 상태

### 2.3 Linux에서의 프로세스 상태
- **R (Running)**: 실행 중 또는 실행 가능
- **S (Sleeping)**: 인터럽트 가능한 대기 상태
- **D (Uninterruptible Sleep)**: 인터럽트 불가능한 대기 상태
- **T (Stopped)**: 정지된 상태
- **Z (Zombie)**: 좀비 프로세스

## 3. 프로세스 식별자 (PID)

### 3.1 PID (Process ID)
- 각 프로세스는 고유한 번호인 PID를 가집니다
- PID 1번은 init 프로세스 (시스템의 첫 번째 프로세스)
- PID 0번은 스케줄러 프로세스 (커널)

### 3.2 PPID (Parent Process ID)
- 부모 프로세스의 PID
- 모든 프로세스는 부모-자식 관계를 형성

### 3.3 프로세스 트리 구조
```
init (PID 1)
├── systemd-logind
├── bash (PID 1234)
│   ├── vim (PID 5678)
│   └── ls (PID 5679)
└── sshd
```

## 4. 프로세스 생성과 실행

### 4.1 fork() 시스템 콜
```c
#include <unistd.h>
#include <sys/types.h>

pid_t pid = fork();

if (pid == 0) {
    // 자식 프로세스 코드
    printf("자식 프로세스: PID = %d\n", getpid());
} else if (pid > 0) {
    // 부모 프로세스 코드
    printf("부모 프로세스: PID = %d, 자식 PID = %d\n", getpid(), pid);
} else {
    // fork() 실패
    perror("fork failed");
}
```

### 4.2 exec() 계열 함수
```c
// execl() 예제
execl("/bin/ls", "ls", "-l", NULL);

// execv() 예제
char *args[] = {"ls", "-l", NULL};
execv("/bin/ls", args);
```

### 4.3 wait() 시스템 콜
```c
#include <sys/wait.h>

int status;
pid_t child_pid = wait(&status);

if (WIFEXITED(status)) {
    printf("자식 프로세스가 정상 종료됨: 종료 코드 %d\n", WEXITSTATUS(status));
}
```

## 5. 프로세스 관리 명령어

### 5.1 프로세스 조회
```bash
# 현재 터미널의 프로세스 표시
ps

# 모든 프로세스 표시 (상세 정보)
ps aux

# 프로세스 트리 형태로 표시
ps axjf
pstree

# 실시간 프로세스 모니터링
top
htop

# 특정 프로세스 검색
ps aux | grep process_name
pgrep process_name
```

### 5.2 프로세스 종료
```bash
# 정상 종료 신호 (SIGTERM)
kill PID
kill -15 PID

# 강제 종료 신호 (SIGKILL)
kill -9 PID
kill -KILL PID

# 프로세스 이름으로 종료
killall process_name
pkill process_name
```

### 5.3 백그라운드 프로세스
```bash
# 백그라운드에서 실행
command &

# 포어그라운드 프로세스를 백그라운드로 이동
Ctrl+Z  # 일시정지
bg      # 백그라운드에서 계속 실행

# 백그라운드 프로세스를 포어그라운드로 이동
fg

# 작업 목록 확인
jobs
```

## 6. 시그널 (Signals)

### 6.1 주요 시그널
| 시그널 | 번호 | 설명 |
|--------|------|------|
| SIGHUP | 1 | 터미널 연결 종료 |
| SIGINT | 2 | 인터럽트 (Ctrl+C) |
| SIGQUIT | 3 | 종료 (Ctrl+\) |
| SIGKILL | 9 | 강제 종료 (처리 불가) |
| SIGTERM | 15 | 정상 종료 요청 |
| SIGSTOP | 19 | 일시정지 (처리 불가) |
| SIGTSTP | 20 | 터미널에서 일시정지 (Ctrl+Z) |

### 6.2 시그널 처리
```c
#include <signal.h>

void signal_handler(int sig) {
    printf("시그널 %d를 받았습니다\n", sig);
}

// 시그널 핸들러 등록
signal(SIGINT, signal_handler);

// 시그널 무시
signal(SIGINT, SIG_IGN);

// 기본 동작으로 복원
signal(SIGINT, SIG_DFL);
```

## 7. 데몬 프로세스 (Daemon Process)

### 7.1 데몬 프로세스란?
백그라운드에서 실행되며 사용자의 직접적인 제어를 받지 않는 프로세스입니다.

### 7.2 데몬의 특징
- 부모 프로세스로부터 독립적
- 제어 터미널이 없음
- 시스템 부팅 시 자동 시작
- 보통 'd'로 끝나는 이름 (예: httpd, sshd)

### 7.3 systemd를 통한 데몬 관리
```bash
# 서비스 상태 확인
systemctl status service_name

# 서비스 시작/중지/재시작
systemctl start service_name
systemctl stop service_name
systemctl restart service_name

# 부팅 시 자동 시작 설정
systemctl enable service_name
systemctl disable service_name
```

## 8. 프로세스 우선순위와 스케줄링

### 8.1 Nice 값
- 프로세스의 우선순위를 나타내는 값
- 범위: -20 (highest) ~ +19 (lowest)
- 기본값: 0

```bash
# nice 값으로 프로세스 실행
nice -n 10 command

# 실행 중인 프로세스의 nice 값 변경
renice 5 -p PID
```

### 8.2 프로세스 우선순위 확인
```bash
# ps 명령어로 nice 값 확인
ps -eo pid,ppid,ni,comm

# top에서 nice 값 확인
top
```

## 9. 메모리 관리와 프로세스

### 9.1 가상 메모리
- 각 프로세스는 독립적인 가상 주소 공간을 가짐
- 물리 메모리와 가상 메모리의 매핑은 커널이 관리

### 9.2 메모리 사용량 확인
```bash
# 프로세스별 메모리 사용량
ps aux | sort -k4 -nr | head

# 상세한 메모리 정보
cat /proc/PID/status
cat /proc/PID/maps

# 전체 메모리 상태
free -h
cat /proc/meminfo
```

## 10. 실습 예제

### 10.1 기본 프로세스 조회 실습
```bash
# 1. 현재 실행 중인 프로세스 확인
ps aux

# 2. 특정 사용자의 프로세스만 보기
ps -u username

# 3. CPU 사용률이 높은 프로세스 찾기
ps aux --sort=-%cpu | head -10

# 4. 메모리 사용률이 높은 프로세스 찾기
ps aux --sort=-%mem | head -10
```

### 10.2 프로세스 생성 실습
```bash
# 1. 백그라운드에서 긴 작업 실행
sleep 100 &

# 2. 작업 목록 확인
jobs

# 3. 프로세스 ID 확인
echo $!  # 마지막 백그라운드 프로세스의 PID
```

### 10.3 시그널 실습
```bash
# 1. 무한 루프 프로세스 생성
while true; do echo "실행 중..."; sleep 1; done &

# 2. PID 확인
jobs -l

# 3. SIGTERM으로 종료
kill PID

# 4. 강제 종료 (필요한 경우)
kill -9 PID
```

## 11. 문제 해결 및 디버깅

### 11.1 좀비 프로세스
- 자식 프로세스가 종료되었지만 부모가 wait()하지 않은 상태
- `ps aux | grep defunct`로 확인
- 부모 프로세스를 종료하면 해결

### 11.2 고아 프로세스
- 부모 프로세스가 먼저 종료된 자식 프로세스
- init 프로세스가 새로운 부모가 됨

### 11.3 프로세스 디버깅 도구
```bash
# strace: 시스템 콜 추적
strace -p PID

# lsof: 파일 디스크립터 확인
lsof -p PID

# gdb: 디버거
gdb -p PID
```

## 12. 정리 및 핵심 포인트

### 12.1 기억해야 할 핵심 개념
- 프로세스는 실행 중인 프로그램의 인스턴스
- 모든 프로세스는 PID를 가지며 부모-자식 관계를 형성
- fork(), exec(), wait() 시스템 콜의 역할과 사용법
- 시그널을 통한 프로세스 간 통신 및 제어
- 프로세스 상태와 생명주기 이해

### 12.2 실무에서 중요한 명령어
```bash
ps aux          # 프로세스 조회
kill PID        # 프로세스 종료
jobs, bg, fg    # 작업 제어
top/htop        # 실시간 모니터링
systemctl       # 서비스 관리
```

### 12.3 추가 학습 방향
- 프로세스 간 통신 (IPC): 파이프, 공유 메모리, 세마포어
- 멀티프로세싱과 멀티스레딩
- 컨테이너와 프로세스 격리
- 성능 튜닝 및 최적화