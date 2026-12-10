# 학생용 VMware 실습 키트 v0.1.0

Ubuntu VM용 설치기를 갱신했습니다. 처음 세팅할 때 확장 실습의 Python 가상환경에 필요한 `python3-venv`를 자동으로 설치합니다. 이미 설치한 VM에서는 새 압축본을 받아 아래 설치 명령을 다시 실행하면 됩니다.

## 포함 내용

- Ubuntu x86_64 VM에서 Docker, VS Code, Cline, `pwn-server` MCP 및 BOF·unlink 실습 파일을 준비하는 설치 스크립트
- VM의 일반 Python에서 외부 CTF 서버에 접속할 수 있는 `python3-pwntools` 설치 및 `pwnlab-doctor` 점검
- 풀이 정답을 포함하지 않는 학생용 설명, 단계형 힌트 규칙, 문제 바이너리와 제공 소스

## 설치

Ubuntu VM에서 릴리스 자산 `pwnlab-vm-kit.tar.gz`를 `~/Downloads`에 저장한 뒤 실행합니다.

```bash
install_dir="$HOME/pwnlab-installer"; mkdir -p "$install_dir" && tar -xzf "$HOME/Downloads/pwnlab-vm-kit.tar.gz" -C "$install_dir" && sudo PWNLAB_USER="$USER" bash "$install_dir/vm-kit/bootstrap.sh"
```

설치 후 Ubuntu에서 다시 로그인하거나 재부팅하여 Docker 그룹 권한을 적용합니다. 원격 CTF 스크립트는 `workspace/`에 두어도 되지만, 네트워크가 차단된 컨테이너 밖의 VM 터미널에서 `python3 ~/pwnlab/workspace/solve.py`로 실행합니다.

SHA-256 (`pwnlab-vm-kit.tar.gz`): `8E6D039AB20E1C84EF4951DD60255CA397BC076B9065225475B58514FCE6AED3`

## 검증 범위

압축본에는 기존과 같은 30개 파일이 들어 있습니다. `vm-kit/provision.sh`만 변경했습니다. 풀이·강사용 파일이 제외된 것과 설치 스크립트 문법·압축본 체크섬을 확인했습니다. 새 Ubuntu VM에서 전체 설치를 다시 실행한 결과까지 이 릴리스의 검증으로 주장하지는 않습니다.
