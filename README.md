# MCP pwnable 학생 실습 키트

Ubuntu x86_64 VMware VM에서 Cline과 MCP로 pwnable 문제를 단계적으로 분석하는 실습 자료입니다. AI는 관찰과 검증 방향을 안내하고, 학생은 직접 풀이를 작성합니다.

## 1. GitHub 릴리스 파일 받기

1. **Ubuntu VM의 브라우저**에서 [학생용 사전 릴리스 v0.1.0-rc1](https://github.com/fault2000/mcp-pwnable-student-kit/releases/tag/v0.1.0-rc1)을 엽니다.
2. 릴리스 설명 아래로 내려가 **`pwnlab-vm-kit.tar.gz`라는 파일 이름을 클릭**합니다. 브라우저가 저장 위치를 물으면 `~/Downloads`를 선택합니다.
3. VM 터미널에서 다운로드를 확인합니다.

```bash
ls -lh "$HOME/Downloads/pwnlab-vm-kit.tar.gz"
```

VM 브라우저에서 받기 어려우면 터미널에서 아래 명령으로 같은 릴리스 파일을 받을 수 있습니다.

```bash
sudo apt-get update && sudo apt-get install -y curl
mkdir -p "$HOME/Downloads"
curl -fL "https://github.com/fault2000/mcp-pwnable-student-kit/releases/download/v0.1.0-rc1/pwnlab-vm-kit.tar.gz" -o "$HOME/Downloads/pwnlab-vm-kit.tar.gz"
```

## 2. 설치

인터넷 연결과 sudo 권한이 필요합니다. VM 터미널에서 다음 한 줄을 실행합니다. 이 명령이 Docker(필요한 경우), VS Code, Cline 확장, `pwn-server` MCP 설정과 실습 파일을 자동으로 준비합니다. 첫 설치에는 다운로드와 Docker 이미지 빌드로 시간이 걸립니다.

```bash
install_dir="$HOME/pwnlab-installer"; mkdir -p "$install_dir" && tar -xzf "$HOME/Downloads/pwnlab-vm-kit.tar.gz" -C "$install_dir" && sudo PWNLAB_USER="$USER" bash "$install_dir/vm-kit/bootstrap.sh"
```

마지막에 `PASS: VM runtime is ready`가 나오면 애플리케이션 메뉴에서 **Pwn Lab**을 엽니다. 학생은 설치된 Cline에 수업용 모델 계정을 연결하고, **MCP Servers**에서 `pwn-server`를 확인한 뒤 “`list_files`를 호출해 줘”라고 입력합니다. `~/pwnlab/START_HERE.md`와 `~/pwnlab/workspace/WORKBOOK.md`를 순서대로 읽습니다. 실습 순서는 **BOF → unlink**입니다.

설치 오류가 나면 `pwnlab-doctor`의 `[FAIL]` 출력을 강사에게 보여 주세요. 설치를 다시 실행해도 기존 `~/pwnlab/workspace` 파일은 덮어쓰지 않습니다.

## 배포 상태

이 버전은 **사전 릴리스**입니다. 압축본 무결성과 풀이 파일 제외 여부를 확인했으며, 깨끗한 새 VM의 전체 설치와 Cline 화면에서의 실제 MCP 호출은 아직 검증 중입니다.

`pwnlab-vm-kit.tar.gz` SHA-256: `AB8B28F6314959B8615469F870B438806EB7066C2D4688A7B8F5A724F027FA66`

문제 출처: [pwnable.kr](https://pwnable.kr/) · [공식 unlink 배포 파일](https://pwnable.kr/downloads/unlink.zip). 이 수업은 VM 안의 로컬 분석과 재현을 목표로 합니다.
