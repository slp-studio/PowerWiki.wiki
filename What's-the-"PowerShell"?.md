# PowerShell

<img width="256" height="256" alt="PowerShell_5 0_icon" src="https://github.com/user-attachments/assets/7b53537b-cdd4-4eda-b339-498d8e2a4b8d" />

Windows PowerShell is a command-line interpreter developed by Microsoft that features a CLI shell and scripting language. It is available for Windows XP and later, and is installed by default starting with Windows 7.

PowerShell was based on the .NET Framework up to version 5.1, but changed to .NET Core starting with version 6. From then on, it can be installed and used not only on Windows, but also on Linux and macOS. PowerShell up to version 5.1 is called Windows PowerShell, and PowerShell from version 6 onwards is called PowerShell Core. From version 7 onwards, it is simply called PowerShell. It appears that the "Core" was removed after .NET Core and .NET Framework were merged into .NET.

## Basic commands

Get-Help cmdlet name [-Online] # Help (Most important!)
Get-Command *Keyword* # Search for commands
Get-Command -Noun *Keyword* # Search by noun
Get-Command -Verb *Keyword* # Search by verb

Get-Process | Sort-Object CPU -Desc # Process + sort
Get-Service | Where Status -eq Running # Filter by service
Get-ChildItem -Recurse -File # ls -r (files only)

Invoke-WebRequest -Uri url # Alternative to curl / wget
ConvertTo-Json / ConvertFrom-Json # Handling JSON

Select-Object -First 10 # Top N items
Format-Table -AutoSize # Display nicely
Out-GridView # View in a GUI window (Windows only)

## importance

Many malware operates as PowerShell scripts. This type of malware is called "fileless." Instead of using executable files, it uses a script interpreter to execute the malware as an obfuscated script, avoiding detection by antivirus software. PowerShell, in particular, is pre-installed on Windows and is widely used by malware and ransomware.

Therefore, you should never run random .ps1 files from the internet. Furthermore, there are increasing cases of Unicode being hidden on seemingly legitimate websites, often corrupting AI.