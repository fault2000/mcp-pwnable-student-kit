# MCP pwnable 학생 실습 키트

Ubuntu x86_64 VMware VM에서 Cline과 MCP로 pwnable 문제를 단계적으로 분석하는 실습 자료입니다. AI는 관찰과 검증 방향을 안내하고, 학생은 직접 풀이를 작성합니다.

## 시작하기

1. 인터넷에 연결된 Ubuntu Desktop x86_64 VM과 sudo 권한이 있는 일반 계정을 준비합니다.
2. [학생용 사전 릴리스 v0.1.0-rc1](https://github.com/fault2000/mcp-pwnable-student-kit/releases/tag/v0.1.0-rc1)의 **Assets**에서 `pwnlab-vm-kit.tar.gz`를 VM의 `~/Downloads`에 저장합니다.
3. VM 터미널에서 다음 한 줄을 실행합니다. 첫 설치에는 Docker 이미지 빌드와 VS Code·Cline 다운로드로 시간이 걸립니다.

```bash
install_dir="$HOME/pwnlab-installer"; mkdir -p "$install_dir" && tar -xzf "$HOME/Downloads/pwnlab-vm-kit.tar.gz" -C "$install_dir" && sudo PWNLAB_USER="$USER" bash "$install_dir/vm-kit/bootstrap.sh"
```

4. 마지막에 `PASS: VM runtime is ready`가 나오면 애플리케이션 메뉴에서 **Pwn Lab**을 열고 Cline 모델 계정에 로그인합니다. **MCP Servers**에서 `pwn-server`를 확인하고 “`list_files`를 호출해 줘”라고 입력합니다.
5. `~/pwnlab/START_HERE.md`와 `~/pwnlab/workspace/WORKBOOK.md`를 순서대로 읽습니다. 실습 순서는 **BOF → unlink**입니다.

설치 오류가 나면 `pwnlab-doctor`의 `[FAIL]` 출력을 강사에게 보여 주세요. 설치를 다시 실행해도 기존 `~/pwnlab/workspace` 파일은 덮어쓰지 않습니다.

## 배포 상태

이 버전은 **사전 릴리스**입니다. 압축본 무결성과 풀이 파일 제외 여부를 확인했으며, 깨끗한 새 VM의 전체 설치와 Cline 화면에서의 실제 MCP 호출은 아직 검증 중입니다.

`pwnlab-vm-kit.tar.gz` SHA-256: `AB8B28F6314959B8615469F870B438806EB7066C2D4688A7B8F5A724F027FA66`

문제 출처: [pwnable.kr](https://pwnable.kr/) · [공식 unlink 배포 파일](https://pwnable.kr/downloads/unlink.zip). 이 수업은 VM 안의 로컬 분석과 재현을 목표로 합니다.
