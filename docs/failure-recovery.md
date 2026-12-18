# 권한 관련 실패 3종의 재현과 복구 기록

- 실행 환경: Windows의 Docker Desktop, `ubuntu:22.04` 컨테이너, 일반 계정 `learner`로 진행. 모든 재현은 `/srv/practice` 안에서 일반 계정으로 수행했고, 홈 디렉토리와 시스템 경로는 건드리지 않았다.
- 표기: 명령어 줄은 `$`로 줄여 적었고, 출력은 터미널에서 복사한 원문이다.

## 1. 한눈에 보기

| 구분 | 재현 방법 | 오류 메시지 원문 | 복구 명령어 |
|---|---|---|---|
| 읽기 거부 | `chmod 000 secret.txt` 후 `cat secret.txt` | `cat: secret.txt: Permission denied` | `chmod 644 secret.txt` |
| 실행 거부 | x 권한이 없는 `run.sh`를 `./run.sh`로 실행 | `-bash: ./run.sh: Permission denied` (종료 코드 126) | `chmod u+x run.sh` |
| 디렉토리 진입 거부 | `chmod 000 locked` 후 `cd locked` | `-bash: cd: locked: Permission denied` | `chmod 755 locked` |

## 2. 읽기 거부

원인 확인: `ls -l`로 파일 권한이 `----------`임을 확인하고, `id`로 현재 계정이 소유자(`learner`)임을 확인했다. 소유자 칸이 `---`이므로 읽기가 막힌다. 복구는 `chmod 644 secret.txt`로 했고, 복구 후 상태는 5장의 확인 출력(`-rw-r--r--`, `cat`이 `top secret` 출력)으로 확인했다.

```text
$ cd /srv/practice
$ echo 'top secret' > secret.txt
$ chmod 000 secret.txt
$ cat secret.txt
cat: secret.txt: Permission denied
$ echo $?
1
$ ls -l secret.txt
---------- 1 learner learner 11 Dec 18 02:30 secret.txt
$ id
uid=1000(learner) gid=1000(learner) groups=1000(learner),27(sudo)
$ chmod 644 secret.txt
```

## 3. 실행 거부

`/srv/practice/run.sh`는 자기 계정 이름을 출력하는 2줄짜리 셸 파일이다(`#!/bin/bash`, `whoami`). 실행 직후 `echo $?`로 종료 코드를 읽었다.

- 실행 권한이 없을 때: `Permission denied`, 종료 코드 **126**
- `chmod u+x` 후: 계정 이름 `learner` 출력, 종료 코드 **0**
- 다시 `chmod u-x` 후: 같은 `Permission denied`, 종료 코드 **126**
- 참고로 `sudo -u learner run.sh`처럼 sudo로 실행하면 `sudo: run.sh: command not found`, 종료 코드 **1**이 나온다. sudo는 현재 디렉토리가 아니라 정해진 검색 경로(PATH)에서 명령을 찾기 때문이다. 권한 거부와는 메시지와 종료 코드가 달라서 구분된다.

```text
$ printf '#!/bin/bash\nwhoami\n' > run.sh
$ cat run.sh
#!/bin/bash
whoami
$ ls -l run.sh
-rw-rw-r-- 1 learner learner 19 Dec 18 02:31 run.sh
$ ./run.sh
-bash: ./run.sh: Permission denied
$ echo $?
126
$ chmod u+x run.sh
$ ls -l run.sh
-rwxrw-r-- 1 learner learner 19 Dec 18 02:31 run.sh
$ ./run.sh
learner
$ echo $?
0
$ chmod u-x run.sh
$ ls -l run.sh
-rw-rw-r-- 1 learner learner 19 Dec 18 02:31 run.sh
$ ./run.sh
-bash: ./run.sh: Permission denied
$ echo $?
126
$ chmod u+x run.sh
$ sudo -u learner run.sh
sudo: run.sh: command not found
$ echo $?
1
```

## 4. 디렉토리 진입 거부

디렉토리의 x가 없어 `cd`가 막힌 경우다. `ls -ld locked`에서 `d---------`를 확인했고, 복구는 `chmod 755 locked`로 했다. 복구 후 상태는 5장 확인 출력(`drwxr-xr-x`)으로 확인했다.

```text
$ mkdir locked
$ echo inside > locked/a.txt
$ chmod 000 locked
$ cd locked
-bash: cd: locked: Permission denied
$ echo $?
1
$ ls -ld locked
d--------- 2 learner learner 4096 Dec 18 02:34 locked
$ chmod 755 locked
```

## 5. 복구 후 상태 확인

복구에 쓴 명령어는 `chmod 644`, `chmod u+x`, `chmod 755`뿐이며 sudo는 쓰지 않았다. root나 sudo로는 읽기 거부와 진입 거부가 나오지 않기 때문에 세 거부는 모두 일반 계정으로 재현했다.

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

## 6. 같은 메시지, 다른 원인: 구분 절차

세 상황 모두 `Permission denied`라는 같은 문구가 나올 수 있다. 문구만으로는 원인을 알 수 없어서 아래 순서로 확인했다.

1. **오류 메시지에 찍힌 경로를 확인한다.** 어떤 파일 또는 디렉토리에서 막혔는지 본다.
2. **`id`로 지금 실행 중인 계정과 소속 그룹을 확인한다.** 소유자, 그룹, 기타 중 어느 부류에 해당하는지 판단하는 기준이다.
3. **`namei -l <전체 경로>`로 경로의 구성요소를 위에서 아래로 본다.** 구성요소마다 소유자, 그룹, 권한이 한 줄씩 나오고, 막힌 지점에는 `- Permission denied`가 붙는다. 파일 자체가 문제인지, 상위 디렉토리가 문제인지 여기서 갈린다.
4. **막힌 구성요소에서 해당 부류를 고른다.** 권한 검사는 소유자, 그룹, 기타 가운데 처음 맞는 부류 하나에서 끝난다. 소유자가 맞으면 그룹 칸이 열려 있어도 소유자 칸만 본다.
5. **필요한 만큼만 `chmod` 하고 같은 명령을 다시 실행해 확인한다.**

| 상황 | 같은 메시지 | 구분 근거 | 원인 |
|---|---|---|---|
| A. `chmod 000 secret.txt` | `cat: secret.txt: Permission denied` | `namei -l`에서 마지막 구성요소 `secret.txt`가 `----------` | 파일 자체의 r이 없음 |
| B. 파일은 644, 상위 `locked`는 `000` | `cat: locked/a.txt: Permission denied` | `namei -l`에서 `locked`가 `d---------`, 그 아래 `a.txt - Permission denied`. `ls -l locked/a.txt`가 `cannot access`로 거부됨 | 상위 디렉토리의 x가 없음 |
| C. `chmod 070 trap.txt` (그룹 칸 rwx, 소유자 칸 ---) | `cat: trap.txt: Permission denied` | `ls -l`이 `----rwx---`, `id`로 내가 소유자(`learner`)임을 확인 | 그룹 칸은 열려 있지만 처음 맞는 부류가 소유자라서 거기서 거부 |

```text
(상황 A)
$ chmod 000 secret.txt
$ cat secret.txt
cat: secret.txt: Permission denied
$ namei -l /srv/practice/secret.txt
f: /srv/practice/secret.txt
drwxr-xr-x root    root    /
drwxr-xr-x root    root    srv
drwxr-xr-x learner learner practice
---------- learner learner secret.txt
$ chmod 644 secret.txt

(상황 B)
$ chmod 000 locked
$ cat locked/a.txt
cat: locked/a.txt: Permission denied
$ ls -l locked/a.txt
ls: cannot access 'locked/a.txt': Permission denied
$ ls -ld locked
d--------- 2 learner learner 4096 Dec 18 02:34 locked
$ namei -l /srv/practice/locked/a.txt
f: /srv/practice/locked/a.txt
drwxr-xr-x root    root    /
drwxr-xr-x root    root    srv
drwxr-xr-x learner learner practice
d--------- learner learner locked
                           a.txt - Permission denied
$ chmod 755 locked

(상황 C)
$ echo trap > trap.txt
$ chmod 070 trap.txt
$ ls -l trap.txt
----rwx--- 1 learner learner 5 Dec 18 02:35 trap.txt
$ id
uid=1000(learner) gid=1000(learner) groups=1000(learner),27(sudo)
$ cat trap.txt
cat: trap.txt: Permission denied
$ namei -l /srv/practice/trap.txt
f: /srv/practice/trap.txt
drwxr-xr-x root    root    /
drwxr-xr-x root    root    srv
drwxr-xr-x learner learner practice
----rwx--- learner learner trap.txt
$ chmod 644 trap.txt
$ cat trap.txt
trap
$ rm -f trap.txt
```
