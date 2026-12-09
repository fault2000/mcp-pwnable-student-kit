# 학생용 VMware 실습 키트 v0.1.0-rc5 사전 릴리스

학생 작업 공간에 `bof.c`를 추가했습니다. 첫 번째 BOF 실습에서도 `unlink`처럼 원본 소스와 배포 바이너리를 함께 볼 수 있습니다.

## 변경 사항

- `~/pwnlab/workspace/bof.c`에 pwnable.kr BOF 원본 소스를 배치합니다. Cline의 MCP `read_text`로 입력 함수와 분기 조건을 살펴볼 수 있습니다.
- 방어 상태와 실행 결과는 함께 배포되는 `bof` 바이너리에서 확인하도록 워크북을 수정했습니다. `bof.c`를 직접 다시 컴파일하면 다른 바이너리가 만들어질 수 있습니다.
- 기존 VM에서 재설치할 때 `bof.c`가 없는 작업 공간에만 파일을 보충합니다. 학생이 이미 만든 같은 이름의 파일은 덮어쓰지 않습니다.
- `pwnlab-doctor`가 MCP 파일 목록과 `read_text(path="bof.c")`를 확인합니다.

## 설치

Ubuntu x86_64 VM에서 릴리스 자산 `pwnlab-vm-kit.tar.gz`를 `~/Downloads`에 저장하고 다음 명령을 실행합니다.

```bash
install_dir="$HOME/pwnlab-installer"; mkdir -p "$install_dir" && tar -xzf "$HOME/Downloads/pwnlab-vm-kit.tar.gz" -C "$install_dir" && sudo PWNLAB_USER="$USER" bash "$install_dir/vm-kit/bootstrap.sh"
```

기존 rc 버전이 설치된 VM에서도 같은 명령으로 새 파일을 보충할 수 있습니다. 설치 뒤 새 Cline 작업에서 `bof.c`가 목록에 보이는지 확인하고, 해당 파일의 내용을 MCP 도구로 읽어 보세요.

SHA-256 (`pwnlab-vm-kit.tar.gz`): `A08487771D122738CEADBAB515F1954DBDEA517855419A77B5F73DBB568AAEB3`

## 검증 상태

압축본 30개 파일과 첨부 `bof.c`의 SHA-256 일치, 풀이·강사용 파일 제외 여부를 확인했습니다. 새 Ubuntu VM에서 전체 설치와 Cline 호출은 아직 재검증하지 못했으므로 사전 릴리스입니다.

문제 출처: [pwnable.kr](https://pwnable.kr/) · [공식 unlink 배포 파일](https://pwnable.kr/downloads/unlink.zip).

