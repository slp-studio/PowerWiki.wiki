# WSL2 + Ubuntu 설치 가이드 (Windows 10 전용)

<img width="45" height="44" alt="WSL logo" src="https://github.com/user-attachments/assets/a1a8eac6-a93e-4234-81b1-32688617f059" />

Windows 10에 WSL2를 설치하면 Windows 환경에서 실제 Linux(Ubuntu)를 간편하게 실행할 수 있습니다. 개발, bash 스크립트 실행, Docker 테스트 등에 매우 유용합니다. 현재 가장 간단한 설치 방법은 단 한 줄의 명령어로 완료할 수 있습니다.

## 필수 확인 사항 먼저 Windows 10 버전 2004(빌드 19041) 이상이 필요합니다. Win + R 키를 누르고 winver를 입력하여 확인하세요.

가상화가 활성화되어 있어야 합니다. 작업 관리자(Ctrl + Shift + Esc)를 열고 성능 탭 → CPU → "가상화: 사용"을 선택하세요. 그렇지 않은 경우, 아래 작업을 하십시오.

## 주의!

* 시스템의 하드웨어를 건드리는 매우 민감한 작업입니다.

BIOS 설정(Delete 키 또는 F2 키를 반복해서 누름)에서 Intel VT-x 또는 AMD-V를 활성화한 다음 재부팅하십시오.

## 가장 쉬운 설치 방법(원클릭)
관리자 권한으로 PowerShell을 엽니다(시작 메뉴에서 PowerShell을 검색 → 마우스 오른쪽 버튼 클릭 → 관리자 권한으로 실행).

## 다음 명령어를 입력하고 Enter 키를 누릅니다.
wsl --install

## 이 명령어는 자동으로 다음을 수행합니다.
- WSL 기능 활성화
- 가상 머신 플랫폼 활성화
- 최신 WSL Linux 커널 다운로드
- Ubuntu(일반적으로 24.04와 같은 최신 LTS 버전)를 기본 배포판으로 자동 설치

## 설치 중에 재부팅하라는 메시지가 표시되면 재부팅하십시오. 재부팅 후 Ubuntu 터미널 창이 자동으로 열립니다.

"설치 중입니다. 몇 분 정도 소요될 수 있습니다..."라는 메시지가 표시되면 사용자 이름(예: "pro")과 암호를 두 번 입력합니다. (Windows 계정 암호와 다를 수 있습니다.)

## 설치 및 기본 설정 확인
PowerShell로 돌아가서 다음 명령어를 사용하여 설치 상태를 확인합니다.

### wsl -l -v
→ NAME이 Ubuntu이고 VERSION이 2인지 확인합니다. (1인 경우 아래 명령으로 변경합니다.)
wsl --set-version Ubuntu 2

### wsl --set-default Ubuntu
→ Ubuntu를 기본 배포판으로 설정합니다(단순히 "wsl"을 입력하면 Ubuntu가 실행됩니다).

### wsl --update
→ WSL을 최신 버전으로 업데이트합니다.

## Ubuntu에 처음 로그인할 때 기본 업데이트를 수행합니다.

시작 메뉴에서 "Ubuntu"를 검색하여 실행하거나 PowerShell에서 "wsl"을 입력합니다. 셸 프롬프트(예: pro@PC:~$)에서 다음 명령을 실행합니다.

sudo apt update && sudo apt upgrade -y

sudo apt install -y git curl wget build-essential unzip zip

실행 시 최신 Ubuntu 버전으로 업데이트됩니다.

## Windows 및 Ubuntu와 파일 공유 방법
Ubuntu에서 Windows 파일에 액세스하는 방법: /mnt/c/ (예: /mnt/c/Users/pro/Documents)
Windows 탐색기에서 Ubuntu 파일에 액세스하는 방법: 주소 표시줄에 \\wsl$\Ubuntu\home\pro\를 입력합니다(pro를 사용자 이름으로 바꾸세요).

최적의 성능을 위해 프로젝트 파일을 Ubuntu 홈 디렉터리(~)에 두세요. /mnt/c를 사용하면 속도가 느릴 수 있습니다.

## 권장 추가 설정
Windows 터미널을 설치하세요(Microsoft Store 또는 winget install Microsoft.WindowsTerminal) → 편의를 위해 기본 프로필을 Ubuntu로 설정하세요.

## VS Code에서 WSL을 직접 사용하는 방법:
VS Code 설치 → 확장 프로그램에서 "Remote - WSL"을 검색하여 설치

왼쪽 하단의 녹색 < > 버튼 클릭 → "새 WSL 창" → Ubuntu 선택 → Ubuntu 프로젝트를 즉시 열기

## 자주 사용하는 WSL 명령어 (PowerShell)
wsl → Ubuntu 실행
wsl ~ → 홈 디렉토리에서 시작
wsl --shutdown → 모든 WSL 종료 (메모리 절약)
wsl --list --online → 다른 Linux 배포판 목록 표시
wsl --install -d Debian → 다른 배포판 설치 예시

## 문제 해결 팁
- wsl --install이 작동하지 않으면: wsl --install -d Ubuntu를 시도해 보세요.
- 설치가 0%에서 멈추면: 인터넷 연결을 확인하거나 wsl --install --web-download -d Ubuntu를 시도해 보세요.
- 버전 1이 표시되면: wsl --set-default-version 2를 실행하고 다시 시작하세요.
- Ubuntu가 열리지 않으면: Microsoft Store → Ubuntu 검색 → 앱 재설치/업데이트를 시도해 보세요.