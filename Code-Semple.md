# Waring!! 
The PS1 code may contain malware. Do not run it without permission. Even if it's from PowerWiki, don't trust it.

## **Name Semple**

`$name = Read-Host "What is your name"
Write-Host "Nice to meet you $name ."`

## **AssemblyName Semple**

1. Add-Type -AssemblyName System.Windows.Forms
2. Add-Type -AssemblyName Microsoft.VisualBasic

`Add-Type -AssemblyName System.Windows.Forms`
<br>
`Add-Type -AssemblyName Microsoft.VisualBasic`

`$Question = [Microsoft.VisualBasic.Interaction]::InputBox("What is your name","");`
<br>
`$meet = [System.Windows.Forms.MessageBox]::Show("Nice to meet you $Question .")`

* # Automatically delete old files (over 30 days old)

## Description
Finds and deletes files in a specified folder and its subfolders whose last modification date is over 30 days ago.

The `-WhatIf` option allows you to preview the deletion beforehand.

## Purpose
- Cleans up the Temp folder
- Cleans the Downloads folder
- Automatically manages log files
- Automated disk space reclamation

## Script
```powershell
# Target folder path (change as needed)
$targetPath = "C:\Temp"

# Delete files over 30 days old (including WhatIf for testing)
Get-ChildItem -Path $targetPath -Recurse -File |
Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-30) } |
Remove-Item -Force -WhatIf

# Remove -WhatIf to actually delete files.
# Remove-Item -Force

