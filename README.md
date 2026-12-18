# 리눅스 권한 실습: 아무나 내 문서를 삭제하지 못하게 하기

## 1. 미션 소개

**무엇을 하는 미션인가**
리눅스 서버에서 사용자와 그룹을 직접 만들고, 파일과 디렉토리의 권한을 바꿔 가며 
"같은 파일이라도 어떤 계정으로 접근하느냐에 따라 결과가 달라진다"는 것을 실험하고 기록한다.

**목적**
여러 사람이 함께 쓰는 서버에서 각 계정이 자기 일에 필요한 만큼의 
권한만 갖게 하는 **최소 권한 원칙**을 몸으로 익히는 것이다.

**왜 필요한가**
필요 이상의 권한을 주면 한 사람의 실수로 다른 사람의 파일까지 사라질 수 있다. 
또 서버에서 "권한 오류"가 나거나 서비스를 실행할 때, 어떤 계정이 무엇을 할 수 있는지 
읽고 원인을 판단하는 능력이 이후 서버 운영과 문제 해결의 기본이 된다.

## 2. 과제 목표

이 실습을 마치고 아래를 스스로 설명할 수 있다.

- 사용자와 그룹을 만들고 계정을 전환한 뒤, 지금 명령을 실행하는 주체를 확인한다.
- 파일과 디렉토리에서 r, w, x가 각각 무엇을 결정하는지 구분한다.
- 공유 디렉토리를 그룹 구성원만 쓰게 설정하고, 그룹 밖 계정이 거부될 때 
  숫자 권한의 소유자·그룹·기타 중 **어느 자리**가 거부를 만드는지 설명한다.
- 같은 문구의 거부 메시지가 서로 다른 원인에서 나올 수 있음을 이해한다.
- 프로세스의 실행 계정을 확인해야 하는 이유와 sudo를 써야 하는 범위를 설명한다.

## 3. 최종 결과물 (클릭하면 바로 이동)

| 산출물 | 내용 | 바로 가기 |
|---|---|---|
| 계정과 권한 점검 체크리스트 | 항목 / 확인 명령어 / 결과 표 1장 | [docs/checklist.md](docs/checklist.md#1-점검-체크리스트) |
| rwx 권한 대응표 | 파일·디렉토리별 r, w, x와 숫자 표기(444, 555) | [docs/checklist.md](docs/checklist.md#2-rwx-권한-대응표) |
| 삭제 두 시도의 결과와 이유 | 읽기 전용 파일이 지워진 경우와 안 지워진 경우 | [docs/checklist.md](docs/checklist.md#3-읽기-전용-파일-삭제-두-시도와-결과가-달랐던-이유) |
| 공유 디렉토리 그룹 경계 | 그룹 소속 계정 성공, 그룹 밖 계정 거부 | [docs/checklist.md](docs/checklist.md#4-공유-디렉토리-거부를-만드는-자리) |
| 프로세스 실행 계정 | 자기 계정 vs sudo 프로세스, kill 거부 | [docs/checklist.md](docs/checklist.md#5-프로세스-실행-계정과-sudo-사용-범위) |
| 권한 거부 3종의 재현과 복구 | 읽기·실행·진입 거부의 오류 원문과 복구 명령어 | [docs/failure-recovery.md](docs/failure-recovery.md#1-한눈에-보기) |
| 같은 메시지, 다른 원인 구분 | `id`와 `namei -l`로 원인을 가린 절차 | [docs/failure-recovery.md](docs/failure-recovery.md#6-같은-메시지-다른-원인-구분-절차) |
| 보너스: 계정별 접근 범위 표 | 3개 계정 × 2개 디렉토리 | [docs/bonus.md](docs/bonus.md) |

## 4. 기능 요구 사항

| 요구사항 | 한 일 | 확인할 곳 |
|---|---|---|
| 실습 디렉토리 | `sudo mkdir /srv/practice` 후 `sudo chown`으로 소유자를 일반 계정으로 변경 | [checklist 증거 ①](docs/checklist.md#-일반-계정-전환과-실습-디렉토리-생성) |
| 계정과 그룹 생성 | 그룹 `devteam`, 사용자 `devuser`(그룹 안), `guestuser`(그룹 밖). `id`로 소속 확인, `su` 후 `whoami`로 전환 확인 | [checklist 1장](docs/checklist.md#1-점검-체크리스트) |
| 읽기 전용 파일 삭제 실험 | 444 파일을 두 번 삭제. 1차는 삭제됨, 2차(상위 디렉토리 쓰기 권한 제거)는 `Permission denied`. 실험 뒤 권한 복구 | [checklist 3장](docs/checklist.md#3-읽기-전용-파일-삭제-두-시도와-결과가-달랐던-이유) |
| 공유 디렉토리 그룹 경계 | `/srv/practice/shared`를 `devuser:devteam`, `2770`으로 설정. devuser는 읽기·쓰기 성공, guestuser는 거부 | [checklist 4장](docs/checklist.md#4-공유-디렉토리-거부를-만드는-자리) |
| 권한 거부 재현과 복구 | 읽기·실행·진입 거부를 일반 계정으로 재현하고 복구. 실행 거부는 `run.sh`로 종료 코드 126 확인 | [failure-recovery](docs/failure-recovery.md) |
| 프로세스 실행 계정 확인 | `sleep` 두 개(자기 계정, sudo)의 실행 계정을 나란히 확인. 일반 계정의 `kill`은 `Operation not permitted` | [checklist 5장](docs/checklist.md#5-프로세스-실행-계정과-sudo-사용-범위) |
| 점검 체크리스트 정리 | 항목마다 확인에 쓴 명령어를 함께 기록 | [checklist 1장](docs/checklist.md#1-점검-체크리스트) |

## 5. 보너스 과제

계정을 바꿔 가며 같은 디렉토리에 접근해 보고, 계정별 접근 범위를 표 한 장으로 정리했다. 
칸은 "됨" 또는 거부 메시지 원문으로 채웠다.

- 대상 계정: 자기 계정(`learner`), `devuser`, `guestuser`
- 대상 디렉토리: `/srv/practice`, `/srv/practice/shared`
- 확인 동작: 목록 읽기, 파일 만들기, 진입

결과 표는 [docs/bonus.md](docs/bonus.md)에서 확인할 수 있다.

## 6. 개발 환경

- Windows의 Docker Desktop, `ubuntu:22.04` 컨테이너(이름 `practice`)
- sudo를 쓸 수 있는 일반 계정 `learner`로 시작해 모든 작업을 진행하고, 
  관리자 권한이 필요한 경우에만 sudo를 사용했다. root로 작업하지 않았다.
- 실습 디렉토리 `/srv/practice`, 만든 계정 `devuser`(그룹 `devteam` 소속)와 `guestuser`(그룹 밖)

---

명령어와 출력은 스크린샷이 아니라 텍스트 원문이며, 비밀번호와 키 파일은 저장소에 포함하지 않았다.
