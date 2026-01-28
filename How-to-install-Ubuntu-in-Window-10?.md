# WSL2 + Ubuntu Installation Guide (Windows 10 Only)

<img width="45" height="44" alt="WSL logo" src="https://github.com/user-attachments/assets/a1a8eac6-a93e-4234-81b1-32688617f059" />

Installing WSL2 on Windows 10 allows you to easily run real Linux (Ubuntu) within Windows. It's perfect for development, bash scripts, Docker testing, and more. As of 2026, the simplest method is a single-line command.

## Required Checkpoints First, you need Windows 10 version 2004 (Build 19041) or later. Press Win + R and type winver to check.

Virtualization must be enabled. Open Task Manager (Ctrl + Shift + Esc) → Performance tab → CPU → "Virtualization: Enabled." If not, do the following:

## Caution!

* This is a very sensitive operation that touches your system's hardware.

Enable Intel VT-x or AMD-V in the BIOS settings (press the Delete key or F2 key repeatedly) and then reboot.

## Easiest Installation Method (One-click)
Open PowerShell with administrator privileges (search for PowerShell in the Start menu → right-click → Run as administrator).

## Enter the following command and press Enter:
wsl --install

## This command automatically:
- Enables the WSL feature
- Enables the Virtual Machine Platform
- Downloads the latest WSL Linux kernel
- Automatically installs Ubuntu (usually the latest LTS version, such as 24.04) as your default distribution

## Reboot if prompted during installation. After rebooting, an Ubuntu terminal window will automatically open.

Wait for the message "Installing, this may take a few minutes..." and enter your username (e.g., "pro") and password twice. (This can be different from your Windows account password.)

## Verifying the Installation and Basic Settings
Return to PowerShell and check the status with the following commands.

### wsl -l -v
→ Confirm that NAME is Ubuntu and VERSION is 2. (If 1, convert to the command below)
wsl --set-version Ubuntu 2

### wsl --set-default Ubuntu
→ Set Ubuntu as the default distribution (simply typing "wsl" will open Ubuntu)

### wsl --update
→ Update WSL to the latest version

## When you first log into Ubuntu, perform a basic update.
Search for "Ubuntu" in the Start menu and run it, or simply type "wsl" in PowerShell. At the shell prompt (e.g., pro@PC:~$), run the following commands:

sudo apt update && sudo apt upgrade -y

sudo apt install -y git curl wget build-essential unzip zip

Update to the latest Ubuntu version when running.

## How to Share Files with Windows and Ubuntu
Accessing Windows Files from Ubuntu: /mnt/c/ (e.g., /mnt/c/Users/pro/Documents)
Accessing Ubuntu Files in Windows Explorer: Enter \\wsl$\Ubuntu\home\pro\ in the address bar (replace pro with your username).

For best performance, place your projects in your Ubuntu home directory (~). Using /mnt/c may be slower.

## Recommended Additional Settings
Install Windows Terminal (Microsoft Store or winget install Microsoft.WindowsTerminal) → Set the default profile to Ubuntu for convenience.

## To use WSL directly in VS Code:
Install VS Code → Search for "Remote - WSL" in Extensions & install

Click the green < > button in the bottom left corner → "New WSL Window" → Select Ubuntu → Open an Ubuntu project immediately

## Frequently Used WSL Commands (in PowerShell)
wsl → Run Ubuntu
wsl ~ → Start from the home directory
wsl --shutdown → Shut down all WSLs (to save memory)
wsl --list --online → List other available Linux distributions
wsl --install -d Debian → Example of installing other distributions

## Troubleshooting Tips
- If wsl --install doesn't work: Try wsl --install -d Ubuntu
- If the installation is stuck at 0%: Check the internet or try wsl --install --web-download -d Ubuntu
- If VERSION 1 is displayed: Run wsl --set-default-version 2 and restart
- If Ubuntu doesn't open: Try Microsoft Store → Search for Ubuntu → Reinstall/Update apps
