# 🔐 리눅스 권한 실습: 아무나 내 문서를 삭제하지 못하게 하기

> 사용자·그룹을 직접 만들고, 파일과 디렉토리의 권한을 바꿔 가며 **"누가 무엇을 할 수 있는지"** 를 실험하고 기록한 미션입니다.

## 📌 1. 미션 소개

- 🎯 **무엇을 하나요?**
  리눅스 서버에서 사용자와 그룹을 만들고, 파일·디렉토리 권한(r, w, x와 숫자 표기)을 바꿔 가며 같은 파일도 **어떤 계정으로 접근하느냐에 따라 결과가 달라지는 것**을 실험합니다. 확인한 내용은 점검 기록으로 남깁니다.
- 🧭 **목적**
  각 계정에 자기 일에 필요한 만큼의 권한만 주는 **최소 권한 원칙**을 직접 체험합니다.
- 💡 **왜 필요한가요?**
  필요 이상의 권한을 주면 한 사람의 실수로 다른 팀원의 결과물까지 사라질 수 있습니다. 또 서버에서 권한 오류가 났을 때, 서비스를 실행할 때 "어떤 계정이 무엇을 할 수 있는지" 읽고 원인을 판단하는 능력이 이후 서버 운영과 문제 해결의 기본이 됩니다.

## 🎓 2. 과제 목표

이 실습을 마치고 아래를 스스로 설명할 수 있습니다.

- 👤 사용자와 그룹을 만들고 계정을 전환한 뒤, 지금 명령을 실행하는 주체를 확인한다.
- 📄 파일과 디렉토리에서 r, w, x가 각각 무엇을 결정하는지 구분한다.
- 👥 공유 디렉토리를 그룹 구성원만 쓰게 설정하고, 그룹 밖 계정이 거부될 때 숫자 권한의 **소유자·그룹·기타 중 어느 자리**가 거부를 만드는지 설명한다.
- 🔁 같은 문구의 거부 메시지가 서로 다른 원인에서 나올 수 있음을 이해한다.
- ⚙️ 프로세스의 실행 계정을 확인해야 하는 이유와 sudo를 써야 하는 범위를 설명한다.

## 📦 3. 최종 결과물

> 👉 항목을 클릭하면 해당 내용으로 바로 이동합니다.

| 산출물 | 내용 | 바로 가기 |
|---|---|---|
| ✅ 계정과 권한 점검 체크리스트 | 항목 / 확인 명령어 / 결과 표 1장 | [docs/checklist.md](docs/checklist.md#1-점검-체크리스트) |
| 🧮 rwx 권한 대응표 | 파일·디렉토리별 r, w, x와 숫자 표기(444, 555) | [docs/checklist.md](docs/checklist.md#2-rwx-권한-대응표) |
| 🗑️ 삭제 두 시도의 결과와 이유 | 읽기 전용 파일이 지워진 경우와 안 지워진 경우 | [docs/checklist.md](docs/checklist.md#3-읽기-전용-파일-삭제-두-시도와-결과가-달랐던-이유) |
| 👥 공유 디렉토리 그룹 경계 | 그룹 소속 계정 성공, 그룹 밖 계정 거부 | [docs/checklist.md](docs/checklist.md#4-공유-디렉토리-거부를-만드는-자리) |
| ⚙️ 프로세스 실행 계정 | 자기 계정 vs sudo 프로세스, kill 거부 | [docs/checklist.md](docs/checklist.md#5-프로세스-실행-계정과-sudo-사용-범위) |
| 🚫 권한 거부 3종의 재현과 복구 | 읽기·실행·진입 거부의 오류 원문과 복구 명령어 | [docs/failure-recovery.md](docs/failure-recovery.md#1-한눈에-보기) |
| 🔎 같은 메시지, 다른 원인 구분 | `id`와 `namei -l`로 원인을 가린 절차 | [docs/failure-recovery.md](docs/failure-recovery.md#6-같은-메시지-다른-원인-구분-절차) |
| ⭐ 보너스: 계정별 접근 범위 표 | 3개 계정 × 2개 디렉토리 | [docs/bonus.md](docs/bonus.md) |

### 👀 결과 미리보기

문서를 열지 않아도 핵심 결과를 바로 볼 수 있도록 실제 실행 출력을 옮겨 두었습니다.

**① 소유자와 권한을 읽은 목록**

```text
$ ls -ld /srv/practice /srv/practice/locked /srv/practice/shared
drwxr-xr-x 4 learner learner 4096 Dec 18 02:36 /srv/practice
drwxr-xr-x 2 learner learner 4096 Dec 18 02:34 /srv/practice/locked
drwxrws--- 2 devuser devteam 4096 Dec 18 02:37 /srv/practice/shared
$ ls -l /srv/practice/run.sh /srv/practice/secret.txt
-rwxrw-r-- 1 learner learner 19 Dec 18 02:31 /srv/practice/run.sh
-rw-r--r-- 1 learner learner 11 Dec 18 02:30 /srv/practice/secret.txt
```

**② 그룹 소속 확인** (`devuser`는 `devteam`에 속하고, `guestuser`는 속하지 않음)

```text
$ id devuser
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
```

**③ 그룹에 속하지 않은 계정이 공유 디렉토리에 접근했을 때** ❌

```text
$ cat /srv/practice/shared/memo.txt
cat: /srv/practice/shared/memo.txt: Permission denied
$ touch /srv/practice/shared/memo2.txt
touch: cannot touch '/srv/practice/shared/memo2.txt': Permission denied
$ ls -l /srv/practice/shared        # devuser로 확인: memo2.txt는 생기지 않음
total 4
-rw-rw-r-- 1 devuser devteam 14 Dec 18 02:28 memo.txt
```

**④ 실행 권한이 없는 셸 파일을 실행했을 때와 권한을 준 뒤** 🚫 → ✅

```text
$ ls -l run.sh
-rw-rw-r-- 1 learner learner 19 Dec 18 02:31 run.sh
$ ./run.sh
-bash: ./run.sh: Permission denied
$ echo $?
126
$ chmod u+x run.sh
$ ./run.sh
learner
$ echo $?
0
```

**⑤ 읽기 전용 파일 삭제 두 시도** 🗑️

```text
# 시도 1: 상위 디렉토리 755 → 삭제됨
$ rm -f readonly.txt
$ echo $?
0
$ ls -l /srv/practice
total 0

# 시도 2: 상위 디렉토리 555(쓰기 권한 제거) → 삭제 실패
$ rm -f readonly.txt
rm: cannot remove 'readonly.txt': Permission denied
$ ls -l /srv/practice
total 4
-r--r--r-- 1 learner learner 17 Dec 18 02:23 readonly.txt
```

**⑥ 프로세스 실행 계정 확인** ⚙️ (PID 1은 컨테이너를 유지하는 `sleep infinity`)

```text
$ ps -eo user:20,pid,comm | grep sleep
root                       1 sleep
learner                  443 sleep
root                     448 sleep
$ kill 448
-bash: kill: (448) - Operation not permitted
```

## 🛠️ 4. 기능 요구 사항

| 요구사항 | 한 일 | 확인할 곳 |
|---|---|---|
| 📁 실습 디렉토리 | `sudo mkdir /srv/practice` 후 `sudo chown`으로 소유자를 일반 계정으로 변경 | [checklist 증거 ①](docs/checklist.md#-일반-계정-전환과-실습-디렉토리-생성) |
| 👤 계정과 그룹 생성 | 그룹 `devteam`, 사용자 `devuser`(그룹 안), `guestuser`(그룹 밖). `id`로 소속 확인, `su` 후 `whoami`로 전환 확인 | [checklist 1장](docs/checklist.md#1-점검-체크리스트) |
| 🗑️ 읽기 전용 파일 삭제 실험 | 444 파일을 두 번 삭제. 1차는 삭제됨, 2차(상위 디렉토리 쓰기 권한 제거)는 `Permission denied`. 실험 뒤 권한 복구 | [checklist 3장](docs/checklist.md#3-읽기-전용-파일-삭제-두-시도와-결과가-달랐던-이유) |
| 👥 공유 디렉토리 그룹 경계 | `/srv/practice/shared`를 `devuser:devteam`, `2770`으로 설정. devuser는 읽기·쓰기 성공, guestuser는 거부 | [checklist 4장](docs/checklist.md#4-공유-디렉토리-거부를-만드는-자리) |
| 🚫 권한 거부 재현과 복구 | 읽기·실행·진입 거부를 일반 계정으로 재현하고 복구. 실행 거부는 `run.sh`로 종료 코드 126 확인 | [failure-recovery](docs/failure-recovery.md) |
| ⚙️ 프로세스 실행 계정 확인 | `sleep` 두 개(자기 계정, sudo)의 실행 계정을 나란히 확인. 일반 계정의 `kill`은 `Operation not permitted` | [checklist 5장](docs/checklist.md#5-프로세스-실행-계정과-sudo-사용-범위) |
| ✅ 점검 체크리스트 정리 | 항목마다 확인에 쓴 명령어를 함께 기록 | [checklist 1장](docs/checklist.md#1-점검-체크리스트) |

## ⭐ 5. 보너스 과제

**과제 내용**

계정을 바꿔 가며 같은 디렉토리에 접근해 보고, 계정별 접근 범위를 표 한 장으로 정리한다.

- 요구사항 1과 3에서 만든 계정과 디렉토리를 그대로 사용한다.
- 각 계정으로 같은 디렉토리에 접근해 보고, 어디까지 접근할 수 있는지 기록한다.
- 결과는 계정별 접근 범위를 비교할 수 있도록 표 한 장으로 정리한다.
- 칸은 "가능" 또는 거부 메시지 원문으로 채운다.

**확인한 동작**: 📖 목록 읽기(`ls`) · ✍️ 파일 만들기(`touch`) · 🚪 진입(`cd`)

**결과** (자세한 실행 원문은 [docs/bonus.md](docs/bonus.md))

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정 (`learner`) | `/srv/practice` | ✅ 가능 | ✅ 가능 | ✅ 가능 |
| 자기 계정 (`learner`) | `/srv/practice/shared` | ❌ `ls: cannot open directory '/srv/practice/shared': Permission denied` | ❌ `touch: cannot touch '/srv/practice/shared/probe_learner.txt': Permission denied` | ❌ `-bash: cd: /srv/practice/shared: Permission denied` |
| `devuser` | `/srv/practice` | ✅ 가능 | ❌ `touch: cannot touch '/srv/practice/probe_devuser.txt': Permission denied` | ✅ 가능 |
| `devuser` | `/srv/practice/shared` | ✅ 가능 | ✅ 가능 | ✅ 가능 |
| `guestuser` | `/srv/practice` | ✅ 가능 | ❌ `touch: cannot touch '/srv/practice/probe_guestuser.txt': Permission denied` | ✅ 가능 |
| `guestuser` | `/srv/practice/shared` | ❌ `ls: cannot open directory '/srv/practice/shared': Permission denied` | ❌ `touch: cannot touch '/srv/practice/shared/probe_guestuser.txt': Permission denied` | ❌ `bash: cd: /srv/practice/shared: Permission denied` |

💡 **한 줄 해석**: `/srv/practice`(755)는 소유자만 쓸 수 있어 다른 계정은 읽기·진입만 되고, `/srv/practice/shared`(2770)는 소유자·그룹이 아니면 전부 막힙니다.

## 💻 6. 개발 환경

- 🐳 Windows의 Docker Desktop, `ubuntu:22.04` 컨테이너(이름 `practice`)
- 👤 sudo를 쓸 수 있는 일반 계정 `learner`로 시작해 모든 작업을 진행하고, 관리자 권한이 필요한 경우에만 sudo를 사용했습니다. root로 작업하지 않았습니다.
- 📁 실습 디렉토리 `/srv/practice`, 만든 계정 `devuser`(그룹 `devteam` 소속)와 `guestuser`(그룹 밖)

---

📝 명령어와 출력은 스크린샷이 아니라 텍스트 원문이며, 비밀번호와 키 파일은 저장소에 포함하지 않았습니다.
