# PowerShell Ultimate Command Encyclopedia

## 1. Base Environment & Discovery

Get-Help: Check command usage (Alias: help)

Get-Command: Search for all available commands (Alias: gcm)

Get-Member: Check object properties and methods (Alias: gm)

Get-Alias: Check the actual command corresponding to an alias (Alias: gal)

Get-Moule: Check loaded modules (Alias: gmo)

Get-Verb: List available verbs in PowerShell

Get-ExecutionPolicy: Check the current script execution policy

Set-ExecutionPolicy: Change the execution policy (e.g., Set-ExecutionPolicy RemoteSigned)

$PSVersionTable: Check PowerShell version information

## 2. Variables & Special Variables

$Variable: Declare a general variable (e.g., $path = "C:\Users")

$null: Represents an empty value (Null).

$true / $false: Boolean values.

$args: Array of arguments passed to a function or script.

$error: Array containing error logs (most recent is $error[0]).

$PWD: Current working directory object.

$HOME: Path to the user's home directory.

$PID: Process ID of the current PowerShell session.

[int]$num = 10: Forces an integer.

[string]$text = "Hello": Forces a string.

## 3. File System & Path Management

Get-ChildItem: Lists (Alias: ls, dir, gci)

Set-Location: Changes to a path (Alias: cd, sl)

Get-Location: Checks the current path (Alias: pwd, gl)

New-Item: Creates a new file/folder (Alias: ni)

Copy-Item: Copy (Alias: cp, copy)

Move-Item: Move/rename (Alias: mv, move)

Remove-Item: Delete (Alias: rm, del)

Rename-Item: Rename only (Alias: ren)

Test-Path: Checks if a path exists

Resolve-Path: Converts a relative path to an absolute path

Split-Path: Separates a file or folder name from a path

Join-Path: Joins multiple path fragments into one

Get-Content: Reads file contents (Alias: cat, gc)

Set-Content: Writes (overwrites) contents (Alias: sc)

Add-Content: Appends (continues) contents (Alias: ac)

Clear-Content: Deletes only file contents

## 4. System and Hardware Information (System & Hardware)

Get-ComputerInfo: Displays detailed system information

Get-CimInstance: Query hardware/OS information (Modern) (method)

Get-WmiObject: Check old-style system information (Alias: gwmi)

Get-HotFix: Check installed Windows updates

Get-LocalUser: Check local user accounts

Get-LocalGroup: Check local groups

Set-LocalUser: Change local user information

Restart-Computer: Restart

Stop-Computer: Shutdown

## 5. Process and Service Control

Get-Process: List running processes (Alias: ps, gps)

Start-Process: Run a program (Alias: saps)

Stop-Process: Forcefully terminate a process (Alias: kill, spps)

Wait-Process: Wait for a process to finish

Get-Service: Check service status (Alias: gsv)

Start-Service: Start a service (Alias: sasv)

Stop-Service: Stop a service (Alias: spsv)

Restart-Service: Restart a service (Alias: resv)

Set-Service: Change service settings (startup type, etc.)

## 6. Network Management (Networking)

Test-NetConnection: Diagnose network and check ports (Alias: tnc)

Get-NetIPAddress: Check IP address information (Alias: gip)

Get-NetRoute: Check the routing table

Get-NetAdapter: Check network adapter status

Resolve-DnsName: Resolve DNS names (replaces nslookup)

Invoke-WebRequest: Web requests (Alias: iwr, wget)

Invoke-RestMethod: REST API communication (including JSON parsing) (Alias: irm)

## 7. Data Processing & Formatting (Data Processing & Formatting)

Pipeline (|): Pass objects

Where-Object: Filtering (Alias: ?, where)

Select-Object: Extract specific attributes (Alias: select)

Sort-Object: Sorting (Alias: sort)

ForEach-Object: Iterating (Alias: %)

Group-Object: Grouping (Alias: group)

Measure-Object: Calculating statistics (Alias: measure)

Select-String: Searching for text patterns (grep replacement) (Alias: sls)

Format-Table: Output in table format (Alias: ft)

Format-List: Output in list format (Alias: fl)

ConvertTo-Json / ConvertFrom-Json: Converting JSON

ConvertTo-Html: Generating HTML reports

Export-Csv / Import-Csv: Managing CSV files

## 8. User Interface and Input/Output (UI & I/O)

Read-Host: Receive input (e.g., $id = Read-Host "ID")

Write-Host: Console output (colorable)

Write-Output: Pipeline output (Alias: echo, write)

Write-Error: Output an error message

Out-File: Save output to a file

Out-GridView: Output to a table window (Alias: ogv)

Out-Null: Hide output (does not display on screen)

## 9. Operators & Control Flow

-eq, -ne: Equal/Not Equal

-gt, -ge, -lt, -le: Size comparison

-like, -notlike: Wildcard matching (using *)

-match, -notmatch: Regular expression matching

-contains, -in: Array inclusion/exclusion

-and, -or, -not, !: Logical operations

if ($cond) { } elseif { } else { }: Conditional statement

foreach ($item in $collection) { }: Looping statement

while ($cond) { }: Conditional iteration

switch ($val) { }: Multiple conditions

try { } catch { } finally { }: Exception Handling

## 10. Advanced Utilities

Invoke-Command: Execute a command on a remote computer (Alias: icm)

New-PSSession: Create a remote session

Start-Job: Start a background job

Get-Job: Check a background job

Receive-Job: Retrieve job results

Test-Connection: Ping test

Get-Date: Check the date and time

New-TimeSpan: Calculate the time difference

## 11. Active Directory / Domain Management

Get-ADUser / New-ADUser / Set-ADUser / Remove-ADUser
Get-ADGroup / New-ADGroup / Add-ADGroupMember
Get-ADComputer / Search-ADAccount
Get-ADObject / Move-ADObject

## 12. Azure / Cloud (Az Modules)

Connect-AzAccount
Get-AzResource / New-AzResourceGroup
Get-AzVM / Start-AzVM / Stop-AzVM
Get-AzStorageAccount / New-AzStorageBlob

## 13. Microsoft 365 / Graph (Microsoft.Graph module)

Connect-MgGraph
Get-MgUser / New-MgUser
Get-MgGroup / Get-MgTeam
Get-MgMessage / Send-MgUserMail

## 14. Registry & Environment Variables

Get-ItemProperty / Set-ItemProperty (HKLM:, HKCU:)
Get-ChildItem Env: / [System.Environment]::SetEnvironmentVariable()

## 15. Compress / Archive

Compress-Archive / Expand-Archive
Get-Archive / New-Archive

 ## 16. Event Log

Get-EventLog / Get-WinEvent
Clear-EventLog / Write-EventLog

## 17. Task Scheduler

Get-ScheduledTask / Register-ScheduledTask
Start-ScheduledTask / Stop-ScheduledTask

## 18. Performance counters

Get-Counter
Get-Counter -Counter "\Processor(_Total)% Processor Time"

## 19. Security/Certificates

Get-Certificate / New-SelfSignedCertificate
Get-TlsCipherSuite / Enable-TlsCipherSuit