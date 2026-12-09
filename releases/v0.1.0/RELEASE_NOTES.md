# 학생용 VMware 실습 키트 v0.1.0

rc6 설치 압축본을 변경 없이 정식 버전으로 게시합니다. 기존 rc6은 사전 릴리스 이력으로 남깁니다.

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

SHA-256 (`pwnlab-vm-kit.tar.gz`): `83C684435386E83571143F868D5C06C8E24106DBF2BF4C1BBEB4641108EC2F70`

## 검증 범위

rc6과 동일한 30개 파일의 압축본을 사용합니다. 풀이·강사용 파일이 제외된 것과 설치 스크립트 문법·압축본 체크섬을 확인했습니다. 새 Ubuntu VM에서 전체 설치를 다시 실행한 결과까지 이 릴리스의 검증으로 주장하지는 않습니다.

