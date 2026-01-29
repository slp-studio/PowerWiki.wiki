#Forcing the Group Policy Editor (gpedit.msc) to be activated in Windows Home

# Caution!
* This method forces the system to activate, which may cause system instability.
* The script below may contain malicious code.
* I am not responsible for this.

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/1faeecfc-652d-4f8b-8e7e-c6b29687353b" />

## Note
* This technique is possible because the Home edition uses integrated management of Microsoft deployment images, so the features of the Pro edition are "disabled."

## 1. Overview
Unlike the Pro edition, Windows Home does not include gpedit.msc, which manages detailed system settings. However, you can force the activation of the package locked within Windows by calling it with a batch file (.bat).

## 2. Activation Script (Batch File)
Open Notepad, enter the code below, and save it as gpedit.bat, setting the file type to All Files.

## Code Snippet
```
@echo off
pushd "%~dp0"

dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~3*.mum >List.txt
dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~3*.mum >>List.txt

for /f %%i in ('findstr /i . List.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
pause
```
## 3. How to Apply
1. Right-click the gpedit.bat file created above to open the context menu.

2. Click "Run as Administrator".

3. The DISM (Deployment Image Servicing and Management) tool will automatically install the package.

4. Once complete, press Win + R and enter gpedit.msc to verify normal operation.

## 4. Use Cases
1. Changing User Account Control (UAC) settings,

2. Forcefully stopping Windows automatic updates,

3. More secure system control than the registry, such as blocking the execution of specific apps, etc.