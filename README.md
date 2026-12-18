# 리눅스 권한 실습: 아무나 내 문서를 삭제하지 못하게 하기

사용자와 그룹을 만들고, 파일·디렉토리 권한(r, w, x와 숫자 표기)을 바꿔 가며 서버가 누구에게 무엇을 허용하는지 확인한 기록입니다.

## 문서

| 문서 | 내용 |
|---|---|
| [docs/checklist.md](docs/checklist.md) | 계정과 권한 점검 체크리스트, rwx 대응표, 삭제 실험 두 시도의 비교와 이유, 공유 디렉토리 그룹 경계, 프로세스 실행 계정 |
| [docs/failure-recovery.md](docs/failure-recovery.md) | 읽기 거부·실행 거부·진입 거부의 재현과 복구, 같은 메시지의 원인을 구분한 절차 |
| [docs/bonus.md](docs/bonus.md) | 계정별 접근 범위 비교표 |

## 환경

- Windows의 Docker Desktop, `ubuntu:22.04` 컨테이너, sudo 가능한 일반 계정으로 진행 (root로 작업하지 않음)
- 실습 디렉토리: `/srv/practice`, 계정: `devuser`(그룹 `devteam` 소속), `guestuser`(그룹 밖)

명령어와 출력은 스크린샷이 아니라 텍스트 원문이며, 비밀번호와 키 파일은 저장소에 포함하지 않았습니다.
