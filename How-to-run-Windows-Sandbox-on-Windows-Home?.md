# How to run Windows Sandbox on Windows Home?

## Caution!
The method for forcing Windows Sandbox to run may not be accurate and may contain malware.
* This script modifies system packages which may cause system instability.
* Use at your own risk.
* Since this is not an official technology, we don't know what impact it will have on your system.

<img width="640" height="400" alt="image" src="https://github.com/user-attachments/assets/f6065f51-6a35-4d3c-b0e9-cd346c1f2e20" />

* Windows Sandbox is a program that runs another Windows instance within Windows and executes suspicious or questionable exe files.

## Basic Setup

* To run Windows Sandbox, you must enable virtualization.

* How to check:
1. Open Task Manager (Ctrl + Shift + Esc).

2. Go to CPU.
3. Check if virtualization is enabled.

## What if virtualization is not enabled?

* This requires a somewhat sensitive task.

1. Restart your computer.
2. Before turning on your computer, press Delete or F2 to open the BIOS.
3. In the BIOS, change Intel Virtualization Technology or VT-x to Enabled.

## Installation Instructions

1. Open Notepad. 2. Copy and paste the following:

```@echo off
pushd "%~dp0"
dir /b %SystemRoot%\servicing\Packages\*Containers*.mum >sandbox.txt
for /f %%i in ('findstr /i . sandbox.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
del sandbox.txt
Dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
Dism /online /enable-feature /featurename:Containers-DisposableClientVM /all /norestart
pause
```

3. Save the note as "sandbox.bat."
4. Run the saved file with administrator privileges. 5. Once the installation is complete, close all currently running programs except the sandbox.bat file.
6. When prompted to reboot in Terminal, enter Y.
7. After the reboot is complete, search for "Windows Sandbox" in the Start menu.
8. Launch Sandbox.

## Exceptions

1. Sandbox may not appear when you search for "Windows Sandbox." In that case, follow these steps:

1-1. Search for "Turn Windows features on or off" in the Start menu.
1-2. Check "Window Sandbox" in the Features menu.
1-3. Search for "Window Sandbox" again in the Start menu.
1-4. When you run it, you can launch Sandbox on Windows Home editions.

2. If Sandbox is not listed in "Turn Windows features on or off":

2-1. The installation may have been incorrect in Terminal.
2-2. If the installation is successful but the checkbox is blocked, open Task Manager and check if virtualization is enabled.