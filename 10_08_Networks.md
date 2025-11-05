## 섹터 8: 네트워크와 패키지 관리

### 8.1 네트워크 기본 명령어
- **네트워크 상태 확인**
  ```bash
  ping google.com              # 연결 테스트
  wget http://example.com/file.txt  # 파일 다운로드
  curl -O http://example.com/file.txt  # 파일 다운로드
  netstat -tuln                # 네트워크 연결 상태
  ss -tuln                     # 소켓 상태 확인
  ```

- **SSH 원격 접속**
  ```bash
  ssh username@hostname        # SSH 접속
  ssh -p 2222 user@host        # 포트 지정 접속
  scp file.txt user@host:/path/ # 파일 전송
  rsync -av local/ user@host:remote/  # 동기화
  ```

### 8.2 패키지 관리 시스템
- **Ubuntu/Debian 계열 (APT)**
  ```bash
  sudo apt update              # 패키지 목록 업데이트
  sudo apt upgrade             # 패키지 업그레이드
  sudo apt install package_name # 패키지 설치
  sudo apt remove package_name # 패키지 제거
  sudo apt search keyword      # 패키지 검색
  apt list --installed         # 설치된 패키지 목록
  ```

- **CentOS/RHEL 계열 (YUM/DNF)**
  ```bash
  sudo yum update              # 패키지 업데이트
  sudo yum install package_name # 패키지 설치
  sudo yum remove package_name # 패키지 제거
  yum search keyword           # 패키지 검색
  yum list installed          # 설치된 패키지 목록
  
  # DNF (최신 버전)
  sudo dnf update
  sudo dnf install package_name
  ```

### 8.3 압축과 아카이브
- **tar 명령어**
  ```bash
  tar -czf archive.tar.gz directory/  # 압축 생성
  tar -xzf archive.tar.gz             # 압축 해제
  tar -tzf archive.tar.gz             # 내용 확인
  tar -xzf archive.tar.gz -C /path/   # 특정 경로에 해제
  ```

- **기타 압축 도구**
  ```bash
  gzip file.txt                # gzip 압축
  gunzip file.txt.gz           # gzip 해제
  zip -r archive.zip directory/ # zip 압축
  unzip archive.zip            # zip 해제
  ```

### 8.4 시스템 모니터링
- **시스템 자원 모니터링**
  ```bash
  df -h                        # 디스크 사용량
  du -sh directory/            # 디렉터리 크기
  free -h                      # 메모리 사용량
  iostat                       # I/O 통계
  vmstat                       # 가상 메모리 통계
  ```

- **로그 파일 관리**
  ```bash
  tail -f /var/log/syslog      # 시스템 로그 실시간 모니터링
  journalctl -f                # systemd 로그 실시간 보기
  journalctl -u service_name   # 특정 서비스 로그
  ```

### 8.5 버전 관리 시스템 (Git)
- **Git 기본 설정**
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "your.email@example.com"
  ```

- **Git 기본 명령어**
  ```bash
  git init                     # 저장소 초기화
  git clone repository_url     # 저장소 복제
  git add file.txt             # 파일 스테이징
  git commit -m "message"      # 커밋
  git push origin main         # 원격 저장소에 푸시
  git pull origin main         # 원격 저장소에서 풀
  git status                   # 상태 확인
  git log                      # 커밋 히스토리
  ```

### 8.6 cron을 이용한 작업 스케줄링
- **cron 설정**
  ```bash
  crontab -e                   # cron 편집
  crontab -l                   # cron 목록 확인
  crontab -r                   # cron 삭제
  ```

- **cron 시간 형식**
  ```bash
  # 분 시 일 월 요일 명령어
  0 2 * * *        # 매일 2시
  */5 * * * *      # 5분마다
  0 0 1 * *        # 매월 1일
  0 9 * * 1-5      # 평일 9시
  ```