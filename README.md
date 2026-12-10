# MCP pwnable 학생 실습 키트

Ubuntu x86_64 VMware VM에서 Cline과 MCP로 pwnable 문제를 단계적으로 분석하는 실습 자료입니다. AI는 관찰과 검증 방향을 안내하고, 학생은 직접 풀이를 작성합니다.

## 현재 배포: v0.1.0

v0.1.0 설치기는 처음 세팅할 때 Ubuntu VM에 `python3-venv`를 설치합니다. 이전 압축본으로 설치했다면 새 압축본을 내려받고 아래 설치 명령을 다시 실행하세요. VM의 일반 Python에서 pwntools를 사용해 외부 CTF 서버용 스크립트를 실행할 수 있습니다.

이미 rc1 설치가 `unknown flag: --progress`에서 멈췄다면 Ubuntu VM 터미널에서 다음 두 줄을 실행해 이어갈 수 있습니다. Docker를 다시 설치할 필요는 없습니다.

```bash
sed -i 's/docker build --progress=plain/docker build/' "$HOME/pwnlab-installer/vm-kit/provision.sh"
sudo PWNLAB_USER="$USER" bash "$HOME/pwnlab-installer/vm-kit/bootstrap.sh"
```

**MCP 첫 호출:** `list_files`의 인자를 생략하거나 `None`을 전달해도 실습 폴더 최상위를 사용합니다. 연결 확인에서는 `subdir="."`를 명시해 호출을 쉽게 확인하세요. `.`은 실습 폴더의 최상위입니다.

## 0. VMware에 Ubuntu Desktop 설치

VMware Workstation이 설치된 PC에서 시작합니다.

1. PC 브라우저에서 [Ubuntu 24.04 LTS 공식 이미지 목록](https://releases.ubuntu.com/24.04/)을 열고 이름에 `desktop-amd64.iso`가 들어간 Ubuntu Desktop 설치 이미지를 받습니다.
2. VMware Workstation에서 **Create a New Virtual Machine → Typical → Installer disc image file (.iso)** 순서로 선택하고 받은 ISO를 지정합니다. 운영체제 선택 화면이 나오면 **Linux / Ubuntu 64-bit**를 고릅니다.
3. VM 하드웨어를 **가상 CPU 2개, RAM 6GB 권장(여유가 있으면 8GB), 가상 디스크 40GB 이상, 네트워크 NAT**로 설정합니다.
4. VM을 켜서 Ubuntu 설치 안내를 따릅니다. 새 VM의 가상 디스크에 설치하고 일반 사용자 이름과 암호를 만든 뒤 재시작·로그인합니다.
5. Ubuntu VM에서 터미널을 열고 `uname -m`의 결과가 `x86_64`인지 확인합니다. VM 브라우저에서 GitHub 페이지가 열리는지도 확인합니다.

아래 GitHub 다운로드와 설치 명령은 **Ubuntu VM 안에서** 진행합니다.

## 1. GitHub에서 실습 파일 받기

1. **Ubuntu VM의 브라우저**에서 [pwnlab-vm-kit.tar.gz 바로 다운로드](https://github.com/fault2000/mcp-pwnable-student-kit/releases/download/v0.1.0/pwnlab-vm-kit.tar.gz)를 엽니다.
2. 브라우저가 저장 위치를 물으면 `~/Downloads`를 선택합니다. VM 터미널에서 파일이 있는지 확인합니다.

```bash
ls -lh "$HOME/Downloads/pwnlab-vm-kit.tar.gz"
```

파일의 버전·설명·SHA-256은 [v0.1.0 릴리스 페이지](https://github.com/fault2000/mcp-pwnable-student-kit/releases/tag/v0.1.0)에서 확인할 수 있습니다.

VM 브라우저에서 받기 어려우면 터미널에서 아래 명령으로 같은 파일을 받을 수 있습니다.

```bash
sudo apt-get update && sudo apt-get install -y curl
mkdir -p "$HOME/Downloads"
curl -fL "https://github.com/fault2000/mcp-pwnable-student-kit/releases/download/v0.1.0/pwnlab-vm-kit.tar.gz" -o "$HOME/Downloads/pwnlab-vm-kit.tar.gz"
```

## 2. 설치

인터넷 연결과 sudo 권한이 필요합니다. VM 터미널에서 다음 한 줄을 실행합니다. 이 명령이 Docker(필요한 경우), VM의 Python용 pwntools, VS Code, Cline 확장, `pwn-server` MCP 설정과 실습 파일을 자동으로 준비합니다. 첫 설치에는 다운로드와 Docker 이미지 빌드로 시간이 걸립니다.

```bash
install_dir="$HOME/pwnlab-installer"; mkdir -p "$install_dir" && tar -xzf "$HOME/Downloads/pwnlab-vm-kit.tar.gz" -C "$install_dir" && sudo PWNLAB_USER="$USER" bash "$install_dir/vm-kit/bootstrap.sh"
```

설치 끝에 `PASS: VM runtime is ready`가 나와도 **Ubuntu에서 로그아웃했다가 다시 로그인하세요(또는 VM을 재부팅하세요).** Docker 그룹 권한이 새 로그인 세션에 적용되어야 Cline이 MCP 컨테이너를 실행할 수 있습니다. 재로그인한 뒤 애플리케이션 메뉴에서 **Pwn Lab**을 엽니다.

VS Code에서 Cline을 활성화하고 수업용 모델의 API 키를 설정합니다. **MCP Servers → pwn-server** 행을 펼쳐 초록색 연결 표시와 **Tools** 목록의 `list_files`를 확인합니다. **새 Cline 작업(+)**에서 “`pwn-server`의 `list_files`를 `subdir="."`로 호출해 줘. 터미널 명령은 사용하지 마”라고 입력합니다. Cline 기록에 실제 MCP 도구 호출과 `bof`, `bof.c`, `unlink/unlink`, `unlink/unlink.c` 목록이 있어야 연결 시험을 통과합니다. `ls -R`의 셸 출력이나 설명만으로는 통과하지 않습니다. `~/pwnlab/START_HERE.md`와 `~/pwnlab/workspace/WORKBOOK.md`를 순서대로 읽습니다. 실습 순서는 **BOF → unlink**입니다.

Cline의 `pwn-server`에 `MCP error -32000: Connection closed`가 표시되면 VM 터미널에서 `id -nG`와 `docker ps`를 확인하세요. `docker` 그룹이 없거나 권한 오류라면 로그아웃 후 다시 로그인하고 Cline에서 **Retry Connection**을 누르세요. 계속 실패하면 `python3 /opt/pwnlab/check_mcp.py /usr/local/bin/pwnlab-mcp`의 마지막 오류를 강사에게 보여 주세요.

`AI_NoSuchToolError`의 `Available tools`에 `pwn-server`가 없다면 기존 작업에서 MCP 도구가 등록되지 않은 상태입니다. **MCP Servers**에서 Tools 목록을 확인하고 **Retry Connection** 뒤 **새 Cline 작업(+)**에서 다시 시험하세요. 여전히 같으면 VS Code 명령 팔레트(`Ctrl+Shift+P`)의 **Developer: Reload Window** 후 새 작업에서 시험하세요.

설치 오류가 나면 `pwnlab-doctor`의 `[FAIL]` 출력을 강사에게 보여 주세요. 설치를 다시 실행해도 기존 `~/pwnlab/workspace` 파일은 덮어쓰지 않습니다.

## 3. 외부 CTF 서버 연결

원격 CTF 문제의 스크립트는 `workspace/`에 저장해도 됩니다. **Ubuntu VM 터미널에서** `python3 ~/pwnlab/workspace/solve.py`처럼 실행하세요. `pwnlab-container`는 네트워크가 차단된 수업용 로컬 환경이므로 외부 서버 연결에 사용하지 않습니다. `pwnlab-doctor`의 `VM host pwntools` 항목이 `[OK]`인지 확인할 수 있습니다.

## 배포 상태

이 버전은 **정식 릴리스**입니다. 기존 압축본과 비교해 30개 파일 중 VM 호스트의 패키지 설치 스크립트 한 개가 바뀌었습니다. 패키지 설치 여부에 따른 분기와 압축본 체크섬을 확인했습니다. 깨끗한 새 Ubuntu VM에서 전체 설치를 다시 실행한 결과까지 검증한 것은 아닙니다.

`pwnlab-vm-kit.tar.gz` SHA-256: `8E6D039AB20E1C84EF4951DD60255CA397BC076B9065225475B58514FCE6AED3`

문제 출처: [pwnable.kr](https://pwnable.kr/) · [공식 unlink 배포 파일](https://pwnable.kr/downloads/unlink.zip). 이 수업은 VM 안의 로컬 분석과 재현을 목표로 합니다.
