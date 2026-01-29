#Windows Home에서 그룹 정책 편집기(gpedit.msc)를 강제로 활성화하는 방법

# 주의!

* 이 방법은 시스템을 강제로 활성화하므로 시스템 불안정을 초래할 수 있습니다.

* 아래 스크립트에는 악성 코드가 포함될 수 있습니다.

* 이에 대한 책임은 사용자에게 있습니다.

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/1faeecfc-652d-4f8b-8e7e-c6b29687353b" />

## 참고
* 이 방법은 Home 에디션이 Microsoft 배포 이미지의 통합 관리를 사용하기 때문에 Pro 에디션의 기능이 "비활성화"되어 있다는 점을 이용하여 가능합니다.

## 1. 개요
Pro 에디션과 달리 Windows Home 에디션에는 시스템 설정을 자세히 관리하는 gpedit.msc가 포함되어 있지 않습니다. 하지만 배치 파일(.bat)을 사용하여 Windows에 잠겨 있는 패키지를 강제로 활성화할 수 있습니다.

## 2. 활성화 스크립트(배치 파일)
메모장을 열고 아래 코드를 입력한 다음 파일 형식을 "모든 파일"로 설정하여 gpedit.bat으로 저장합니다.

## 코드 조각
```
@echo off
pushd "%~dp0"

dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~3*.mum >List.txt
dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~3*.mum >>List.txt

for /f %%i in ('findstr /i . List.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
pause
```
## 3. 적용 방법
1. 위에서 생성한 gpedit.bat 파일을 마우스 오른쪽 버튼으로 클릭하여 상황 메뉴를 엽니다.

2. "관리자 권한으로 실행"을 클릭합니다.

3. DISM(배포 이미지 서비스 및 관리) 도구가 패키지를 자동으로 설치합니다.

4. 설치가 완료되면 Win + R 키를 누르고 gpedit.msc를 입력하여 정상 작동을 확인합니다.

## 4. 사용 사례
1. 사용자 계정 컨트롤(UAC) 설정 변경

2. Windows 자동 업데이트 강제 중지

3. 레지스트리보다 더 안전한 시스템 제어(예: 특정 앱 실행 차단 등)