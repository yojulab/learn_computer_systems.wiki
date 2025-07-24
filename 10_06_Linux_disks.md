<html>
<body>

<h2>📌 1. 디스크 용량 확인</h2>
<h3>📂 <code inline="">df</code> (disk free)</h3>
<ul>
<li>
<p><strong>설명</strong>: 파일 시스템의 디스크 사용량을 확인</p>
</li>
<li>
<p><strong>옵션</strong></p>
<ul>
<li>
<p><code inline="">-h</code>: 사람이 읽기 쉬운 형식 (KB, MB, GB 등)</p>
</li>
<li>
<p><code inline="">-T</code>: 파일 시스템 유형 표시</p>
</li>
</ul>
</li>
</ul>
<pre><code class="language-bash">df -hT
</code></pre>
<p><strong>출력 예시</strong></p>
<pre><code>Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/sda1      ext4   20G   15G  4.5G  77% /
</code></pre>
<blockquote>
<p>💡 <code inline="">/</code> 루트 파티션의 용량 부족은 시스템 전체에 영향 → 주기적 확인 필요</p>
</blockquote>
<hr>
<h2>📌 2. 디스크 사용량 분석</h2>
<h3>📁 <code inline="">du</code> (disk usage)</h3>
<ul>
<li>
<p><strong>설명</strong>: 디렉터리나 파일의 실제 디스크 사용량 확인</p>
</li>
<li>
<p><strong>옵션</strong></p>
<ul>
<li>
<p><code inline="">-h</code>: 사람이 읽기 쉬운 형식</p>
</li>
<li>
<p><code inline="">--max-depth=N</code>: N단계까지만 출력</p>
</li>
</ul>
</li>
</ul>
<pre><code class="language-bash">du -h --max-depth=1 /var
</code></pre>
<blockquote>
<p>💡 <code inline="">/var/log</code> 또는 <code inline="">/home</code>에서 많은 용량을 차지할 수 있음</p>
</blockquote>
<hr>
<h2>📌 3. 디스크 파티션 관리</h2>
<h3>🧰 <code inline="">lsblk</code></h3>
<ul>
<li>
<p><strong>설명</strong>: 디스크 및 파티션 구조 확인</p>
</li>
</ul>
<pre><code class="language-bash">lsblk
</code></pre>
<p><strong>출력 예시</strong></p>
<pre><code>NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   40G  0 disk 
├─sda1   8:1    0   20G  0 part /
├─sda2   8:2    0   10G  0 part /home
└─sda3   8:3    0   10G  0 part [SWAP]
</code></pre>
<hr>
<h3>📏 <code inline="">fdisk</code> (MBR 전용) / <code inline="">gdisk</code> (GPT)</h3>
<pre><code class="language-bash">sudo fdisk /dev/sda
</code></pre>
<ul>
<li>
<p><code inline="">m</code>: 도움말</p>
</li>
<li>
<p><code inline="">p</code>: 파티션 보기</p>
</li>
<li>
<p><code inline="">d</code>, <code inline="">n</code>, <code inline="">w</code>: 삭제, 생성, 저장</p>
</li>
</ul>
<blockquote>
<p>⚠️ 실시간 시스템에서는 사용 주의, 데이터 손실 위험</p>
</blockquote>
<hr>
<h2>📌 4. 파일시스템 생성 및 마운트</h2>
<h3>🔨 파일 시스템 생성</h3>
<pre><code class="language-bash">sudo mkfs.ext4 /dev/sdb1
</code></pre>
<h3>📌 마운트 하기</h3>
<pre><code class="language-bash">sudo mkdir /mnt/data
sudo mount /dev/sdb1 /mnt/data
</code></pre>
<h3>🔁 부팅 시 자동 마운트 (fstab)</h3>
<pre><code class="language-bash">sudo nano /etc/fstab
</code></pre>
<p><strong>예시</strong></p>
<pre><code>/dev/sdb1  /mnt/data  ext4  defaults  0  2
</code></pre>
<hr>
<h2>📌 5. 사용량이 큰 디렉터리 찾기 (탑다운 방식)</h2>
<pre><code class="language-bash">sudo du -ah / | sort -rh | head -n 20
</code></pre>
<blockquote>
<p>💡 <code inline="">ncdu</code> 설치 추천 (인터랙티브 CLI 용량 분석 툴)</p>
</blockquote>
<pre><code class="language-bash">sudo apt install ncdu  # Ubuntu
sudo ncdu /
</code></pre>
<hr>
<h2>📌 6. 디스크 상태 확인</h2>
<h3>📊 SMART 상태 확인</h3>
<pre><code class="language-bash">sudo smartctl -a /dev/sda
</code></pre>
<blockquote>
<p><code inline="">smartmontools</code> 패키지 설치 필요</p>
</blockquote>
<hr>
<h2>📌 7. 스왑 공간 확인 및 추가</h2>
<h3>🔍 현재 스왑 상태 확인</h3>
<pre><code class="language-bash">swapon --show
free -h
</code></pre>
<h3>➕ 스왑 파일 생성</h3>
<pre><code class="language-bash">sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
</code></pre>
<h3>🔁 fstab 등록</h3>
<pre><code>/swapfile swap swap defaults 0 0
</code></pre>
<hr>
<h2>🧪 실습 예제</h2>
<h3>[실습 1] 디스크 구조 확인</h3>
<pre><code class="language-bash">lsblk
df -hT
</code></pre>
<h3>[실습 2] 특정 디렉터리 용량 확인</h3>
<pre><code class="language-bash">du -h --max-depth=1 /var
</code></pre>
<h3>[실습 3] 2GB 스왑 파일 추가</h3>
<pre><code class="language-bash"># 위 설명 참조
</code></pre>
<hr>
<h2>🔐 보안 및 운영 팁</h2>

체크 항목 | 설명
-- | --
디스크 90% 이상 사용 금지 | 디스크 가득 차면 로그, 세션, DB 장애 유발
/var/log 주기적 정리 | 로그 증가로 인한 장애 방지 (logrotate 설정 확인)
LVM 사용 고려 | 파티션 크기 유연하게 조정 가능
SMART 주기적 점검 | SSD/HDD 불량 사전 감지 가능 (smartctl -a)


<hr>
<p>필요하시면 다음 항목도 확장해 드릴 수 있습니다:</p>
<ul>
<li>
<p>LVM 논리 볼륨 구성 실습</p>
</li>
<li>
<p>디스크 자동 정리 스크립트 작성</p>
</li>
<li>
<p>SSD 상태 진단 및 수명 예측</p>
</li>
</ul>
<p>원하시는 내용 말씀해 주세요.</p></body></html><!--EndFragment-->
</body>
</html>다음은 **Linux 디스크 관련 강의 자료**입니다. 실무 중심으로 구성하며, 각 파트는 명령어 설명 + 실습 예시 + 팁으로 구성됩니다.

---

# 🧠 Linux 디스크 관리 강의 자료

## 📌 1. 디스크 용량 확인

### 📂 `df` (disk free)

* **설명**: 파일 시스템의 디스크 사용량을 확인
* **옵션**

  * `-h`: 사람이 읽기 쉬운 형식 (KB, MB, GB 등)
  * `-T`: 파일 시스템 유형 표시

```bash
df -hT
```

**출력 예시**

```
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/sda1      ext4   20G   15G  4.5G  77% /
```

> 💡 `/` 루트 파티션의 용량 부족은 시스템 전체에 영향 → 주기적 확인 필요

---

## 📌 2. 디스크 사용량 분석

### 📁 `du` (disk usage)

* **설명**: 디렉터리나 파일의 실제 디스크 사용량 확인
* **옵션**

  * `-h`: 사람이 읽기 쉬운 형식
  * `--max-depth=N`: N단계까지만 출력

```bash
du -h --max-depth=1 /var
```

> 💡 `/var/log` 또는 `/home`에서 많은 용량을 차지할 수 있음

---

## 📌 3. 디스크 파티션 관리

### 🧰 `lsblk`

* **설명**: 디스크 및 파티션 구조 확인

```bash
lsblk
```

**출력 예시**

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   40G  0 disk 
├─sda1   8:1    0   20G  0 part /
├─sda2   8:2    0   10G  0 part /home
└─sda3   8:3    0   10G  0 part [SWAP]
```

---

### 📏 `fdisk` (MBR 전용) / `gdisk` (GPT)

```bash
sudo fdisk /dev/sda
```

* `m`: 도움말
* `p`: 파티션 보기
* `d`, `n`, `w`: 삭제, 생성, 저장

> ⚠️ 실시간 시스템에서는 사용 주의, 데이터 손실 위험

---

## 📌 4. 파일시스템 생성 및 마운트

### 🔨 파일 시스템 생성

```bash
sudo mkfs.ext4 /dev/sdb1
```

### 📌 마운트 하기

```bash
sudo mkdir /mnt/data
sudo mount /dev/sdb1 /mnt/data
```

### 🔁 부팅 시 자동 마운트 (fstab)

```bash
sudo nano /etc/fstab
```

**예시**

```
/dev/sdb1  /mnt/data  ext4  defaults  0  2
```

---

## 📌 5. 사용량이 큰 디렉터리 찾기 (탑다운 방식)

```bash
sudo du -ah / | sort -rh | head -n 20
```

> 💡 `ncdu` 설치 추천 (인터랙티브 CLI 용량 분석 툴)

```bash
sudo apt install ncdu  # Ubuntu
sudo ncdu /
```

---

## 📌 6. 디스크 상태 확인

### 📊 SMART 상태 확인

```bash
sudo smartctl -a /dev/sda
```

> `smartmontools` 패키지 설치 필요

---

## 📌 7. 스왑 공간 확인 및 추가

### 🔍 현재 스왑 상태 확인

```bash
swapon --show
free -h
```

### ➕ 스왑 파일 생성

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

### 🔁 fstab 등록

```
/swapfile swap swap defaults 0 0
```

---

## 🧪 실습 예제

### \[실습 1] 디스크 구조 확인

```bash
lsblk
df -hT
```

### \[실습 2] 특정 디렉터리 용량 확인

```bash
du -h --max-depth=1 /var
```

### \[실습 3] 2GB 스왑 파일 추가

```bash
# 위 설명 참조
```

---

## 🔐 보안 및 운영 팁

| 체크 항목             | 설명                                  |
| ----------------- | ----------------------------------- |
| 디스크 90% 이상 사용 금지  | 디스크 가득 차면 로그, 세션, DB 장애 유발          |
| `/var/log` 주기적 정리 | 로그 증가로 인한 장애 방지 (`logrotate` 설정 확인) |
| LVM 사용 고려         | 파티션 크기 유연하게 조정 가능                   |
| SMART 주기적 점검      | SSD/HDD 불량 사전 감지 가능 (`smartctl -a`) |

---

## 📚 참고 자료

| 주제             | 링크                                                                                                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `df`, `du` 매뉴얼 | `man df`, `man du`                                                                                                                                                  |
| LVM 가이드        | [[RedHat LVM Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/managing_storage_devices/overview-of-lvm_managing-storage-devices)](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/managing_storage_devices/overview-of-lvm_managing-storage-devices) |
| SMART 디스크 검사   | [https://www.smartmontools.org/](https://www.smartmontools.org/)                                                                                                    |
| fstab 설명       | `man fstab`                                                                                                                                                         |

---

