# Wait!

The PS1 code may contain malware. Do not run it without permission. Even if it's from PowerWiki, don't trust it.

# Automatic Download Folder Cleanup Script

## Description
From the user's Downloads folder (or a designated folder),

- Targets only files with specific extensions
- Finds and deletes files last modified more than X days ago.

Preview with the `-WhatIf` option!

## Main Purpose
- Solves the problem of the Downloads folder becoming cluttered
- Automatically cleans up unnecessary installation files/compressed files such as .zip, .exe, .msi, and .tmp
- Frees up disk space + automates the process (recommended for registering with Task Scheduler)

## Basic Script
```powershell
# === Settings ===
$targetPath = "$env:USERPROFILE\Downloads" # Default: Downloads folder (change if necessary)
$daysOld = 30 # Files older than 30 days
$extensions = @("*.zip", "*.rar", "*.7z", "*.exe", "*.msi", "*.tmp", "*.iso") # Extensions to clean up (add/remove freely)

# === Execution ===
Get-ChildItem -Path $targetPath -Recurse -File | Where-Object {
$_.Extension -like ($extensions -join "|") -and
$_.LastWriteTime -lt (Get-Date).AddDays(-$daysOld)
} |
ForEach-Object {
Write-Host "Scheduled for deletion: $($_.FullName) (Last modified: $($_.LastWriteTime))"
Remove-Item -Path $_.FullName -Force -WhatIf
}

# To actually delete, remove -WhatIf from the Remove-Item line above!