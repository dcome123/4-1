# 보너스: 계정별 접근 범위 비교

- 실행 환경: Windows의 Docker Desktop, `ubuntu:22.04` 컨테이너, 일반 계정 `learner`
- 요구사항 1과 3에서 만든 계정(`devuser`, `guestuser`)과 디렉토리(`/srv/practice`, `/srv/practice/shared`)를 그대로 사용했다.

각 계정으로 같은 디렉토리에서 아래 세 동작을 실행했다.

- 목록 읽기: `ls <디렉토리>`
- 파일 만들기: `touch <디렉토리>/probe_<계정>.txt`
- 진입: `cd <디렉토리> && pwd`

칸은 성공하면 "가능", 거부되면 화면에 나온 메시지 원문이다.

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정 (`learner`) | `/srv/practice` | 가능 | 가능 | 가능 |
| 자기 계정 (`learner`) | `/srv/practice/shared` | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/probe_learner.txt': Permission denied` | `-bash: cd: /srv/practice/shared: Permission denied` |
| `devuser` | `/srv/practice` | 가능 | `touch: cannot touch '/srv/practice/probe_devuser.txt': Permission denied` | 가능 |
| `devuser` | `/srv/practice/shared` | 가능 | 가능 | 가능 |
| `guestuser` | `/srv/practice` | 가능 | `touch: cannot touch '/srv/practice/probe_guestuser.txt': Permission denied` | 가능 |
| `guestuser` | `/srv/practice/shared` | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/probe_guestuser.txt': Permission denied` | `bash: cd: /srv/practice/shared: Permission denied` |

## 해석

| 대상 | 권한 | 소유자 | 그룹 |
|---|---|---|---|
| `/srv/practice` | `755` (`drwxr-xr-x`) | learner | learner |
| `/srv/practice/shared` | `2770` (`drwxrws---`) | devuser | devteam |

- `/srv/practice`는 소유자만 쓸 수 있고(7), 그룹과 기타는 읽기·진입만 된다(5). 그래서 `devuser`와 `guestuser`는 목록 읽기와 진입은 되지만 파일을 만들 수 없다.
- `/srv/practice/shared`는 기타 자리가 0이라 소유자·그룹이 아닌 계정은 목록 읽기, 파일 만들기, 진입이 모두 막힌다. 디렉토리를 만든 `learner`도 소유자가 `devuser`로 바뀌었으므로 기타에 해당해 거부된다. 접근 범위는 "누가 만들었나"가 아니라 "지금 소유자·그룹이 누구인가"로 정해진다.

## 실행 원문

```text
(learner)
$ cd /srv/practice
$ whoami
$ ls /srv/practice
$ touch /srv/practice/probe_learner.txt
$ cd /srv/practice && pwd
$ ls /srv/practice/shared
$ touch /srv/practice/shared/probe_learner.txt
$ cd /srv/practice/shared && pwd
$ cd /srv/practice
learner
locked  run.sh  secret.txt  shared
/srv/practice
ls: cannot open directory '/srv/practice/shared': Permission denied
touch: cannot touch '/srv/practice/shared/probe_learner.txt': Permission denied
-bash: cd: /srv/practice/shared: Permission denied

(devuser)
$ su devuser
Password:
$ whoami
$ ls /srv/practice
$ touch /srv/practice/probe_devuser.txt
$ cd /srv/practice && pwd
$ ls /srv/practice/shared
$ touch /srv/practice/shared/probe_devuser.txt
$ cd /srv/practice/shared && pwd
$ exit
devuser
locked  probe_learner.txt  run.sh  secret.txt  shared
touch: cannot touch '/srv/practice/probe_devuser.txt': Permission denied
/srv/practice
memo.txt
/srv/practice/shared

(guestuser)
$ su guestuser
Password:
$ whoami
$ ls /srv/practice
$ touch /srv/practice/probe_guestuser.txt
$ cd /srv/practice && pwd
$ ls /srv/practice/shared
$ touch /srv/practice/shared/probe_guestuser.txt
$ cd /srv/practice/shared && pwd
$ exit
guestuser
locked  probe_learner.txt  run.sh  secret.txt  shared
touch: cannot touch '/srv/practice/probe_guestuser.txt': Permission denied
/srv/practice
ls: cannot open directory '/srv/practice/shared': Permission denied
touch: cannot touch '/srv/practice/shared/probe_guestuser.txt': Permission denied
bash: cd: /srv/practice/shared: Permission denied
```
