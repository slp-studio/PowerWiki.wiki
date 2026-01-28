# Warning
The PS1 code may contain malware. Do not run it without permission. Even if it's from PowerWiki, don't trust it.

# Device Specification Check Script (PC Hardware Specs)

## Description
Checks the main hardware/system specifications of a local PC (or remote PC) at once.

- CPU (number of cores, clock speed, etc.)

- RAM (total capacity, slot information)

- Disk (capacity, free space)

- Motherboard/manufacturer/model
- BIOS serial number
- OS version and build

Works with PowerShell 5.1 or later. It uses a combination of **Get-ComputerInfo** (built-in with PowerShell 5.1+) and CIM/WMI.

## Purpose
- Quickly check specifications when purchasing/replacing a PC
- Collect inventory (create a list of company PCs)
- When diagnosing a problem, ask, "How many GB of RAM does this PC have?" Useful when
- You can add it to Task Scheduler to generate periodic reports.

## Basic Script
```powershell
# === Check device specifications at once ===

# 1. Basic system information (simplest and most powerful: PowerShell 5.1+ recommended)
$info = Get-ComputerInfo

Write-Host "`n=== Basic system information ===" -ForegroundColor Cyan
$info | Select-Object `
WindowsProductName, OsVersion, OsBuildNumber, OsArchitecture, `
CsManufacturer, CsModel, CsSystemType, CsNumberOfProcessors, `
CsTotalPhysicalMemory, CsProcessors | Format-List

# 2. More detailed hardware information (using CIM - also available for remote PCs)
Write-Host "`n=== CPU details ===" -ForegroundColor Green
Get-CimInstance -ClassName Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed, Manufacturer | 
Format-Table-AutoSize

Write-Host "`n=== Memory (RAM) Details ===" -ForegroundColor Yellow
Get-CimInstance -ClassName Win32_PhysicalMemory | 
Select-Object @{Name='CapacityGB';Expression={[math]::Round($_.Capacity/1GB,2)}}, Speed, Manufacturer, PartNumber | 
Format-Table-AutoSize

Write-Host "`n=== Disk Drive ===" -ForegroundColor Magenta
Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DriveType=3" | 
Select-Object DeviceID, @{Name='SizeGB';Expression={[math]::Round($_.Size/1GB,2)}}, 
@{Name='FreeGB';Expression={[math]::Round($_.FreeSpace/1GB,2)}}, 
@{Name='Used%';Expression={[math]::Round(($_.Size - $_.FreeSpace)/$_.Size * 100,1)}} | 
Format-Table-AutoSize

Write-Host "`n=== BIOS & Motherboard ===" -ForegroundColor Blue
Get-CimInstance -ClassName Win32_BIOS | Select-Object Manufacturer, SMBIOSBIOSVersion, SerialNumber | Format-List
Get-CimInstance -ClassName Win32_BaseBoard | Select-Object Manufacturer, Product, SerialNumber | Format-List

#3. Save as CSV (for inventory)
$reportPath = "$$ env:USERPROFILE\Desktop\PC_Specs_ $$(Get-Date -Format yyyyMMdd).csv"
$info | Export-Csv -Path $reportPath -NoTypeInformation -Encoding UTF8
Write-Host "`nReport saved to: $reportPath" -ForegroundColor White