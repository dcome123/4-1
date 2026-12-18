# 계정과 권한 점검 체크리스트

- 실행 환경: Windows의 Docker Desktop, `ubuntu:22.04` 컨테이너(이름 `practice`), 일반 계정 `learner`(sudo 그룹)로 진행. root로 작업하지 않았다.
- 표기: 아래 증거 출력은 터미널에서 복사한 원문이며, 명령어 줄은 `$`로 줄여 적었다. 비밀번호는 화면에 표시되지 않는다.

## 1. 점검 체크리스트

| 항목 | 확인 명령어 | 결과 (상세 출력은 6장의 증거 번호) |
|---|---|---|
| 일반 계정으로 작업 중인지 | `su - learner` 후 `whoami` | `learner` (증거 ①) |
| 실습 디렉토리 생성과 소유자 변경 | `sudo mkdir /srv/practice`<br>`sudo chown learner:learner /srv/practice`<br>`ls -ld /srv/practice` | `drwxr-xr-x 2 learner learner … /srv/practice` — 소유자가 `learner`로 바뀜 (증거 ①) |
| 그룹 1개, 사용자 2개 생성 | `sudo groupadd devteam`<br>`sudo useradd -m -s /bin/bash -G devteam devuser`<br>`sudo useradd -m -s /bin/bash guestuser`<br>`sudo passwd devuser` / `sudo passwd guestuser` | 오류 없이 생성, `passwd: password updated successfully` (증거 ②) |
| 사용자별 그룹 소속 | `id devuser`<br>`id guestuser`<br>`getent group devteam` | devuser: `groups=1002(devuser),1001(devteam)` / guestuser: `groups=1003(guestuser)` (devteam 없음) / `devteam:x:1001:devuser` (증거 ②) |
| 계정 전환 확인 | `su devuser` → `whoami`<br>`su guestuser` → `whoami` | 각각 `devuser`, `guestuser` 출력, `exit` 후 `learner`로 복귀 (증거 ②) |
| 삭제 시도 1: 읽기 전용 파일 (상위 디렉토리 755) | `chmod 444 readonly.txt`<br>`rm -f readonly.txt`<br>`ls -l /srv/practice` | 메시지 없이 종료(종료 코드 0), 파일 **삭제됨** (`total 0`) (증거 ③) |
| 삭제 시도 2: 같은 파일 + 상위 디렉토리 쓰기 권한 제거 | `chmod u-w /srv/practice`<br>`rm -f readonly.txt`<br>`ls -l /srv/practice` | `rm: cannot remove 'readonly.txt': Permission denied` (종료 코드 1), 파일 **남아 있음** (증거 ③) |
| 상위 디렉토리 쓰기 권한 복구 | `chmod u+w /srv/practice`<br>`ls -ld /srv/practice` | `drwxr-xr-x` 로 복구된 상태 확인 (증거 ⑦) |
| 공유 디렉토리 권한 설정 | `sudo chown devuser:devteam /srv/practice/shared`<br>`sudo chmod 2770 /srv/practice/shared`<br>`ls -ld /srv/practice/shared` | `drwxrws--- 2 devuser devteam … shared` (증거 ⑤) |
| 공유 디렉토리: 그룹 소속 계정(devuser) | `su devuser` 후 `cd /srv/practice/shared`, `echo 'hello devteam' > memo.txt`, `cat memo.txt`, `ls -l` | 진입·쓰기·읽기 모두 **성공** (증거 ⑤) |
| 공유 디렉토리: 그룹 밖 계정(guestuser) | `su guestuser` 후 `cat /srv/practice/shared/memo.txt`, `touch …/memo2.txt`, `cd /srv/practice/shared` | 모두 `Permission denied` **거부**, devuser로 목록을 읽어 `memo2.txt`가 생기지 않았음을 확인 (증거 ⑤) |
| 프로세스 실행 계정 (자기 계정 vs sudo) | `sleep 300 &`<br>`sudo sleep 301 &`<br>`ps -eo user:20,pid,comm \| grep sleep` | 자기 계정으로 띄운 sleep(PID 443)은 `learner`, sudo로 띄운 sleep(PID 448)은 `root` (증거 ⑥) |
| 일반 계정이 sudo 프로세스를 kill | `kill 448` | `-bash: kill: (448) - Operation not permitted` (증거 ⑥) |
| 권한 거부 3종 재현과 복구 | `failure-recovery.md` 참고 | 읽기·실행·진입 거부 재현 후 복구 완료 (증거 ⑦) |

## 2. rwx 권한 대응표

실습에서 설정한 값은 파일 `444`(`-r--r--r--`), 디렉토리 `555`(`dr-xr-xr-x`)이다. 각 칸은 증거 ③, ④의 실행 결과로 확인한 내용이다.

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용을 읽는다. `cat permlab/readonly.txt`가 `read only sample`을 출력 | 내용을 고친다. w가 없으면 `echo more >> …`가 `Permission denied`. **파일을 지우는 권한은 아니다** | 프로그램·스크립트로 실행한다. x가 없으면 `permlab/readonly.txt` 실행이 `Permission denied` | 444 (`r--r--r--`) |
| 디렉토리 | 안에 든 이름 목록을 본다. 디렉토리가 555인 상태에서 `ls -l /srv/practice`가 목록을 출력 | 안에서 항목을 만들고 지우고 이름을 바꾼다. w가 없으면 `rm -f`가 `Permission denied` (파일이 444여도, 777이어도 마찬가지) | 디렉토리에 들어가고, 이름을 아는 항목에 접근한다. 555인 상태에서 `ls -l readonly.txt`가 정상 출력 | 555 (`r-xr-xr-x`) |

## 3. 읽기 전용 파일 삭제 두 시도와 결과가 달랐던 이유

| 시도 | 결과 |
|---|---|
| 1. 실습 디렉토리(755)에 읽기 전용(444) 파일을 만들고 삭제 | `rm -f readonly.txt`가 메시지 없이 끝났고(종료 코드 0), `ls -l`에서 파일이 사라짐 (삭제됨) |
| 2. 같은 이름·같은 444 파일을 다시 만들고, 상위 디렉토리의 쓰기 권한을 제거(555)한 뒤 삭제 | `rm: cannot remove 'readonly.txt': Permission denied`(종료 코드 1), 파일이 그대로 남음 (삭제 실패) |

**결과가 달랐던 이유**

두 시도에서 파일 권한은 똑같이 444였고, 바뀐 것은 상위 디렉토리 `/srv/practice`의 쓰기 권한(755 → 555)뿐이다. 그런데 결과가 달랐으므로 파일 삭제 가능 여부는 파일 자체의 권한이 아니라 **파일이 들어 있는 디렉토리의 권한**이 결정한다. 파일을 지운다는 것은 파일 내용을 바꾸는 일이 아니라, 디렉토리가 가진 이름 목록에서 그 항목을 빼는 일이기 때문이다. 그래서 상위 디렉토리에 쓰기(w)와 진입(x) 권한이 있으면 읽기 전용 파일도 지워지고, 없으면 지워지지 않는다. 파일의 w 권한은 내용 수정(`echo more >> …`)만 막는다. root(sudo)로 삭제하면 상위 디렉토리에 쓰기 권한이 없어도 지워져 두 시도의 결과가 같아지므로, 이 실험은 일반 계정으로 해야 한다.

**수정과 삭제의 차이 (같은 444 파일, 실습 결과)**

| 하고 싶은 일 | 결정하는 권한 | 결과 |
|---|---|---|
| 파일 내용 수정 `echo more >> permlab/readonly.txt` | **파일**의 w (444라서 없음) | `Permission denied` |
| 파일 삭제 `rm -f readonly.txt` (상위 디렉토리 755) | **디렉토리**의 w, x (있음) | 삭제됨 |
| 파일 삭제 `rm -f readonly.txt` (상위 디렉토리 555) | **디렉토리**의 w (없음) | `Permission denied` |

## 4. 공유 디렉토리: 거부를 만드는 자리

공유 디렉토리의 권한은 `2770`(`drwxrws---`), 소유자 `devuser`, 그룹 `devteam`이다.

| 계정 | 해당하는 부류 | 사용하는 숫자 자리 | 결과 |
|---|---|---|---|
| devuser | 소유자 (그룹 devteam에도 속함) | 첫 번째 7 (rwx) | 읽기·쓰기·진입 성공 |
| devteam의 다른 구성원 | 그룹 | 두 번째 7 (rwx) | 성공 (구성원이 devuser 1명이라 실행하지 않음) |
| guestuser, learner | 기타 | **세 번째 0 (---)** | 모두 `Permission denied` |

권한 검사는 소유자, 그룹, 기타 가운데 처음 맞는 부류 하나에서 끝난다. guestuser는 소유자도 아니고 devteam에도 속하지 않아 기타 자리(0)에서 걸려 거부된다. 맨 앞의 `2`(setgid) 덕분에 공유 디렉토리 안에서 만든 파일의 그룹이 `devteam`으로 이어진다(`memo.txt`의 그룹이 `devteam`).

### 4-1. 그룹으로 관리하는 이유와 계정이 늘어날 때의 변화

**관리 편의성.** 공유 디렉토리는 소유자·그룹·기타 세 부류로만 권한을 정한다. 계정마다 권한을 따로 주면 `계정 수 × 디렉토리 수`만큼 설정이 필요하지만, 그룹을 쓰면 디렉토리에는 `devuser:devteam`, `2770`을 **한 번만** 정해 두고 사람은 그룹에 넣고 빼기만 하면 된다. 맨 앞의 `2`(setgid) 덕분에 구성원이 만든 파일의 그룹이 늘 `devteam`으로 이어져, 사람이 늘어도 공유 파일의 권한이 일정하다 (`memo.txt`의 그룹이 `devteam`).

**계정이 늘어날 때의 변화.** 새 계정은 기본적으로 `기타`에 해당하므로 `2770`의 세 번째 자리 `0` 때문에 공유 디렉토리가 **자동으로 막힌다**(기본 거부). 접근이 필요한 사람만 그룹에 넣으면 열린다. 그룹 없이 이 디렉토리를 공유하려면 기타 자리를 열어야 하는데, 그러면 이후 만들어지는 모든 계정이 접근하게 되어 계정이 늘수록 노출 범위가 커진다. 그룹에서 빼면 디렉토리 권한은 그대로 두고도 접근이 막힌다. (그룹에 사람을 넣고 빼는 `usermod -aG`, `gpasswd -d` 명령은 이번 실습에서 실행하지 않았고, 구성원은 처음 만들 때 `-G devteam`으로 넣은 `devuser` 1명이다.)

**권한 제한이 불편해지는 실제 상황.** 공유 디렉토리를 만든 `learner`도 소유자를 `devuser`로 바꾼 뒤에는 기타에 해당해 목록 읽기, 파일 만들기, 진입이 모두 거부됐다(`bonus.md`의 표). 이럴 때 관리자는 `sudo`로 풀어야 하므로, 누가 어떤 그룹에 있어야 하는지 미리 정해 두어야 한다.

**권한 과잉 점검 지점 (실습 출력)**

| 점검 지점 | 확인 출력 | 판단 |
|---|---|---|
| 공유 디렉토리의 기타 권한이 닫혀 있는가 | `drwxrws--- 2 devuser devteam … shared` | 기타 `---`: 그룹 밖 차단 |
| 실습 디렉토리를 아무나 쓸 수 있는가 | `drwxr-xr-x 4 learner learner … /srv/practice` | 기타 `r-x`: 읽기·진입만, 쓰기 불가 |
| 파일이 소유자 외에 열려 있는가 | `-rw-r--r-- 1 learner learner … secret.txt` | 기타 읽기 허용(644): 비밀 파일이면 과잉이므로 600 고려 |

## 5. 프로세스 실행 계정과 sudo 사용 범위

```text
$ ps -eo user:20,pid,comm | grep sleep
root                       1 sleep
learner                  443 sleep
root                     448 sleep
```

- PID 443은 자기 계정으로 실행한 `sleep 300`이라 `learner` 권한으로, PID 448은 `sudo sleep 301`이라 `root` 권한으로 동작한다. PID 1의 `sleep`은 컨테이너를 유지하려고 만들 때 지정한 `sleep infinity`이며 이번 실험과 무관하다.
- 프로세스는 실행한 계정의 권한으로 움직이므로, 실행 계정을 알아야 그 프로세스가 어떤 파일을 읽고 쓸 수 있는지 판단할 수 있다.
- 일반 계정은 root 프로세스를 종료할 수 없다(`Operation not permitted`). root 프로세스를 정리하려면 `sudo kill`이 필요하다.
- 이번 실습에서 sudo를 쓴 곳은 관리자 소유 영역과 계정 관리뿐이다: `/srv` 아래 디렉토리 만들기, `chown`, `groupadd`, `useradd`, `passwd`, 공유 디렉토리 소유자·그룹 지정, root 프로세스 종료, 참고 실험. 일반 파일의 생성, 수정, 삭제, `chmod`는 모두 일반 계정으로 했다. 처음부터 root로 작업하면 권한 거부가 나타나지 않아 실험이 되지 않고, 한 번의 실수가 시스템 전체에 영향을 주기 때문이다.

### 5-1. sudo를 쓴 지점과 쓰지 않은 지점

| 구분 | 실습 지점 | 이유 |
|---|---|---|
| sudo 사용 | `/srv` 아래 디렉토리 만들기, `chown`, `groupadd`, `useradd`, `passwd`, 공유 디렉토리 소유자·그룹 지정, root 프로세스 종료 | 관리자 소유 영역이거나 계정·그룹을 건드리는 작업 |
| **sudo 금지** | 읽기 전용 파일 삭제 두 시도, 읽기·실행·진입 거부 재현, 공유 디렉토리 접근 확인(`su`로 전환) | root는 권한 검사를 받지 않아 거부가 나타나지 않으므로 실험 자체가 되지 않음 |
| sudo 금지 | 자기 소유 파일의 `chmod` | 일반 계정이 소유자라서 필요 없고, 불필요한 관리자 권한은 최소 권한 원칙에 어긋남 |

## 6. 증거 출력 (실행 원문)

### ① 일반 계정 전환과 실습 디렉토리 생성
```text
$ su - learner
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

$ whoami
learner
$ sudo mkdir /srv/practice
[sudo] password for learner:
$ sudo chown learner:learner /srv/practice
$ ls -ld /srv/practice
drwxr-xr-x 2 learner learner 4096 Dec 18 02:13 /srv/practice
```

### ② 그룹·계정 생성, 소속 확인, 계정 전환
```text
$ sudo groupadd devteam
$ sudo useradd -m -s /bin/bash -G devteam devuser
$ sudo useradd -m -s /bin/bash guestuser
$ sudo passwd devuser
New password:
Retype new password:
passwd: password updated successfully
$ sudo passwd guestuser
New password:
Retype new password:
passwd: password updated successfully
$ id devuser
$ id guestuser
$ getent group devteam
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
devteam:x:1001:devuser
$ su devuser
Password:
devuser@5b00d697c3a6:/home/learner$ whoami
devuser
devuser@5b00d697c3a6:/home/learner$ exit
exit
$ su guestuser
Password:
guestuser@5b00d697c3a6:/home/learner$ whoami
guestuser
guestuser@5b00d697c3a6:/home/learner$ exit
exit
```

### ③ 읽기 전용 파일 삭제 실험 (시도 1, 시도 2, 권한 복구)
```text
$ cd /srv/practice
$ echo 'read only sample' > readonly.txt
$ chmod 444 readonly.txt
$ rm -f readonly.txt
$ echo $?
0
$ ls -l /srv/practice
total 0
```
```text
$ echo 'read only sample' > readonly.txt
$ chmod 444 readonly.txt
$ chmod u-w /srv/practice
$ ls -ld /srv/practice
dr-xr-xr-x 2 learner learner 4096 Dec 18 02:23 /srv/practice
$ ls -l readonly.txt
-r--r--r-- 1 learner learner 17 Dec 18 02:23 readonly.txt
$ rm -f readonly.txt
rm: cannot remove 'readonly.txt': Permission denied
$ echo $?
1
$ ls -l /srv/practice
total 4
-r--r--r-- 1 learner learner 17 Dec 18 02:23 readonly.txt
```
상위 디렉토리의 쓰기 권한 복구와 남은 파일 정리 (복구된 상태는 ⑦의 `ls -ld /srv/practice`에서 `drwxr-xr-x`로 확인):
```text
$ chmod u+w /srv/practice
$ rm -f readonly.txt
```

### ④ rwx 대응표 근거 (실험 디렉토리 permlab: 디렉토리 555, 파일 444)
```text
$ mkdir permlab
$ echo 'read only sample' > permlab/readonly.txt
$ chmod 444 permlab/readonly.txt
$ chmod 555 permlab
$ cat permlab/readonly.txt
read only sample
$ echo more >> permlab/readonly.txt
-bash: permlab/readonly.txt: Permission denied
$ permlab/readonly.txt
-bash: permlab/readonly.txt: Permission denied
$ rm -f permlab/readonly.txt
rm: cannot remove 'permlab/readonly.txt': Permission denied
$ ls -l permlab
total 4
-r--r--r-- 1 learner learner 17 Dec 18 02:24 readonly.txt
$ chmod 755 permlab
$ rmdir permlab
$ ls -l /srv/practice
total 0
```

### ⑤ 공유 디렉토리 그룹 경계
```text
$ mkdir /srv/practice/shared
$ sudo chown devuser:devteam /srv/practice/shared
$ sudo chmod 2770 /srv/practice/shared
$ ls -ld /srv/practice/shared
drwxrws--- 2 devuser devteam 4096 Dec 18 02:26 /srv/practice/shared
```
devuser로 전환해 접근 (성공):
```text
$ whoami
$ cd /srv/practice/shared && pwd
$ echo 'hello devteam' > /srv/practice/shared/memo.txt
$ cat /srv/practice/shared/memo.txt
$ ls -l /srv/practice/shared
/srv/practice/shared
hello devteam
total 4
-rw-rw-r-- 1 devuser devteam 14 Dec 18 02:28 memo.txt
```
guestuser로 전환해 접근 (거부), 이어서 devuser로 목록을 읽어 `memo2.txt`가 생기지 않았는지 확인:
```text
$ su guestuser
Password:
$ whoami
$ cat /srv/practice/shared/memo.txt
$ touch /srv/practice/shared/memo2.txt
$ cd /srv/practice/shared
guestuser
cat: /srv/practice/shared/memo.txt: Permission denied
touch: cannot touch '/srv/practice/shared/memo2.txt': Permission denied
bash: cd: /srv/practice/shared: Permission denied
$ exit
exit
$ su devuser
Password:
$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 14 Dec 18 02:28 memo.txt
$ exit
exit
```

### ⑥ 프로세스 실행 계정과 kill 거부
```text
$ sleep 300 &
$ sudo sleep 301 &
$ ps -eo user:20,pid,comm | grep sleep
[1] 443
[2] 444
root                       1 sleep
learner                  443 sleep
root                     448 sleep
$ kill 448
-bash: kill: (448) - Operation not permitted
$ echo $?
1
$ sudo kill 448
$ kill %1
$ ps -eo user:20,pid,comm | grep sleep
root                       1 sleep
[1]-  Terminated              sleep 300
[2]+  Terminated              sudo sleep 301
```

### ⑦ 복구 후 상태
```text
$ ls -ld /srv/practice /srv/practice/locked /srv/practice/shared
drwxr-xr-x 4 learner learner 4096 Dec 18 02:36 /srv/practice
drwxr-xr-x 2 learner learner 4096 Dec 18 02:34 /srv/practice/locked
drwxrws--- 2 devuser devteam 4096 Dec 18 02:37 /srv/practice/shared
$ ls -l /srv/practice/run.sh /srv/practice/secret.txt
-rwxrw-r-- 1 learner learner 19 Dec 18 02:31 /srv/practice/run.sh
-rw-r--r-- 1 learner learner 11 Dec 18 02:30 /srv/practice/secret.txt
$ cat /srv/practice/secret.txt
top secret
```
