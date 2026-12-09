# 학생용 VMware 실습 키트 v0.1.0-rc6 사전 릴리스

Ubuntu VM에서 외부 CTF 서버용 pwntools 스크립트를 실행할 수 있도록 호스트 Python 환경을 보완했습니다.

## 변경 사항

- 설치 과정에서 Ubuntu의 `python3-pwntools` 패키지를 VM에 설치합니다. 수업용 Docker 이미지의 pwntools와 별도입니다.
- `pwnlab-doctor`가 VM의 일반 Python에서 `p32`와 `remote`를 불러올 수 있는지 확인합니다.
- 원격 CTF 스크립트는 `workspace`에 저장해도 되지만 `pwnlab-container`가 아닌 Ubuntu VM 터미널에서 `python3 ~/pwnlab/workspace/solve.py`로 실행하도록 안내합니다. 수업용 컨테이너는 네트워크를 차단한 상태로 유지합니다.

## 설치

Ubuntu x86_64 VM에서 릴리스 자산 `pwnlab-vm-kit.tar.gz`를 `~/Downloads`에 저장하고 다음 명령을 실행합니다.

```bash
install_dir="$HOME/pwnlab-installer"; mkdir -p "$install_dir" && tar -xzf "$HOME/Downloads/pwnlab-vm-kit.tar.gz" -C "$install_dir" && sudo PWNLAB_USER="$USER" bash "$install_dir/vm-kit/bootstrap.sh"
```

기존 rc 버전이 설치된 VM에서도 같은 명령을 실행할 수 있습니다. 학생의 기존 `~/pwnlab/workspace` 작업은 덮어쓰지 않습니다. 설치 뒤 `pwnlab-doctor`의 `VM host pwntools` 항목이 `[OK]`인지 확인하세요.

SHA-256 (`pwnlab-vm-kit.tar.gz`): `83C684435386E83571143F868D5C06C8E24106DBF2BF4C1BBEB4641108EC2F70`

## 검증 상태

설치 스크립트 문법과 학생용 압축본 30개 파일의 포함·제외 목록을 확인했습니다. 새 Ubuntu VM에서 전체 설치와 외부 CTF 서버 연결은 아직 재검증하지 못했으므로 사전 릴리스입니다.

