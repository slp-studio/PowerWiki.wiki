# Windows Home에서 Windows Sandbox를 실행하는 방법은 무엇인가요?

## 주의!
Windows Sandbox를 강제로 실행하는 이 방법은 정확하지 않을 수 있으며 악성코드가 포함될 수 있습니다.

* 이 스크립트는 시스템 패키지를 수정하여 시스템 불안정을 초래할 수 있습니다.

* 사용 시 발생하는 모든 위험은 사용자 본인이 감수해야 합니다.

* 이 기술은 공식적인 방법이 아니므로 시스템에 어떤 영향을 미칠지 알 수 없습니다.

<img width="640" height="400" alt="image" src="https://github.com/user-attachments/assets/f6065f51-6a35-4d3c-b0e9-cd346c1f2e20" />

* Windows Sandbox는 Windows 내에서 또 다른 Windows 인스턴스를 실행하고 의심스러운 실행 파일(exe)을 테스트하는 프로그램입니다.

## 기본 설정

* Windows Sandbox를 실행하려면 가상화를 활성화해야 합니다.

* 확인 방법:
1. 작업 관리자(Ctrl + Shift + Esc)를 엽니다.

2. CPU 탭으로 이동합니다.

3. 가상화가 활성화되어 있는지 확인합니다.

## 가상화가 활성화되어 있지 않은 경우 어떻게 해야 하나요?

* 이 경우, 다소 민감한 작업이 필요합니다.

1. 컴퓨터를 재시작합니다.

2. 컴퓨터를 켜기 전에 Delete 키 또는 F2 키를 눌러 BIOS를 엽니다.

3. BIOS에서 Intel Virtualization Technology(VT-x)를 활성화로 변경합니다.

* 시스템의 영향을 주지 않도록 사용해야합니다.

## 설치 방법

1. 메모장을 엽니다. 2. 다음 내용을 복사하여 붙여넣으세요.

```
@echo off
pushd "%~dp0"
dir /b %SystemRoot%\servicing\Packages\*Containers*.mum >sandbox.txt
for /f %%i in ('findstr /i . sandbox.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
del sandbox.txt
Dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
Dism /online /enable-feature /featurename:Containers-DisposableClientVM /all /norestart
pause
```

3. 이 파일을 "sandbox.bat"으로 저장하세요.

4. 저장된 파일을 관리자 권한으로 실행하세요. 
5. 설치가 완료되면 sandbox.bat 파일을 제외한 현재 실행 중인 모든 프로그램을 닫습니다.
6. 터미널에서 재부팅하라는 메시지가 나타나면 Y를 입력합니다.
7. 재부팅이 완료되면 시작 메뉴에서 "Windows Sandbox"를 검색합니다.

8. Sandbox를 실행합니다.

## 예외 사항

1. "Windows Sandbox"를 검색해도 Sandbox가 나타나지 않을 수 있습니다. 이 경우 다음 단계를 따르세요.

1-1. 시작 메뉴에서 "Windows 기능 켜기/끄기"를 검색합니다.

1-2. 기능 메뉴에서 "Windows Sandbox"를 선택합니다.

1-3. 시작 메뉴에서 "Windows Sandbox"를 다시 검색합니다.

1-4. 실행하면 Windows Home 에디션에서 Sandbox를 실행할 수 있습니다.

2. "Windows 기능 켜기/끄기"에 Sandbox가 표시되지 않는 경우:

2-1. 터미널에서 설치가 잘못되었을 수 있습니다.

2-2. 설치는 성공했지만 확인란이 비활성화된 경우, 작업 관리자를 열고 가상화가 활성화되어 있는지 확인하십시오.