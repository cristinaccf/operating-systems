# PowerShell - Commands Resume

A quick reference for commonly used PowerShell commands (cmdlets), useful parameters, and examples.

## 1. Navigation and Directories

| Cmdlet | Description | Example |
|---|---|---|
| `Get-Location` | Display current directory | `Get-Location` |
| `Set-Location` | Change current directory | `Set-Location C:\Users` |
| `Get-ChildItem` | List files and directories | `Get-ChildItem` |
| `New-Item` | Create files or directories | `New-Item -ItemType Directory Projects` |
| `Remove-Item` | Remove files or directories | `Remove-Item file.txt` |
| `Resolve-Path` | Resolve full path | `Resolve-Path .\file.txt` |
| `Test-Path` | Check whether a path exists | `Test-Path C:\Windows` |
| `Push-Location` | Save current location and change directory | `Push-Location C:\Temp` |
| `Pop-Location` | Return to previously saved location | `Pop-Location` |

Useful aliases:

| Alias | Cmdlet |
|---|---|
| `pwd` | `Get-Location` |
| `cd` | `Set-Location` |
| `ls` | `Get-ChildItem` |
| `dir` | `Get-ChildItem` |
| `mkdir` | `New-Item` (PowerShell alias) |
| `rmdir` | `Remove-Item` |

## 2. File Management

| Cmdlet | Description | Example |
|---|---|---|
| `Copy-Item` | Copy files or directories | `Copy-Item file.txt D:\Backup` |
| `Move-Item` | Move files or directories | `Move-Item file.txt D:\Backup` |
| `Remove-Item` | Delete files or directories | `Remove-Item file.txt` |
| `Rename-Item` | Rename a file or directory | `Rename-Item old.txt new.txt` |
| `Get-Content` | Display file contents | `Get-Content file.txt` |
| `Set-Content` | Write or replace file contents | `Set-Content file.txt "Hello"` |
| `Add-Content` | Append content to a file | `Add-Content file.txt "New line"` |
| `New-Item` | Create a new file | `New-Item file.txt -ItemType File` |
| `Get-Item` | Get information about an item | `Get-Item file.txt` |
| `Get-ChildItem` | List files and directories | `Get-ChildItem -Recurse` |

Useful parameters:

| Parameter | Description |
|---|---|
| `-Recurse` | Include subdirectories |
| `-Force` | Include hidden and system items or override certain restrictions |
| `-Filter` | Filter items by name or pattern |
| `-Include` | Include matching items |
| `-Exclude` | Exclude matching items |
| `-Destination` | Specify destination path |
| `-WhatIf` | Preview the intended operation without executing it |
| `-Confirm` | Request confirmation before executing |

Example:

```powershell
Get-ChildItem -Path C:\Users -Recurse -Filter *.txt
```

## 3. System Information

| Cmdlet / Command | Description |
|---|---|
| `Get-ComputerInfo` | Display detailed computer information |
| `hostname` | Display computer name |
| `$PSVersionTable` | Display PowerShell version information |
| `Get-Location` | Display current directory |
| `Get-Date` | Display current date and time |
| `Get-EnvironmentVariable` | No built-in cmdlet; use `$env:VARIABLE` |
| `Get-ChildItem Env:` | List environment variables |
| `$env:USERNAME` | Display current username |
| `$env:USERPROFILE` | Display user profile path |
| `$env:PATH` | Display PATH variable |
| `Get-HotFix` | List installed updates and hotfixes |
| `Get-CimInstance Win32_OperatingSystem` | Retrieve operating system information |
| `Get-CimInstance Win32_ComputerSystem` | Retrieve computer system information |

Examples:

```powershell
Get-ComputerInfo
$PSVersionTable
Get-CimInstance Win32_OperatingSystem
```

## 4. Process Management

| Cmdlet | Description | Example |
|---|---|---|
| `Get-Process` | List running processes | `Get-Process` |
| `Get-Process -Name` | Find process by name | `Get-Process -Name notepad` |
| `Start-Process` | Start a process | `Start-Process notepad.exe` |
| `Stop-Process` | Terminate a process | `Stop-Process -Id 1234` |
| `Wait-Process` | Wait for a process to exit | `Wait-Process -Name notepad` |
| `Get-Service` | List services | `Get-Service` |

Useful parameters:

| Parameter | Description |
|---|---|
| `-Name` | Specify process name |
| `-Id` | Specify process ID |
| `-Force` | Force termination where supported |
| `-PassThru` | Return the process object after starting it |
| `-WhatIf` | Preview an operation |

Example:

```powershell
Get-Process | Sort-Object CPU -Descending
Stop-Process -Name notepad -Force
```

## 5. User and Group Management

| Cmdlet | Description |
|---|---|
| `whoami` | Display current user |
| `whoami /all` | Display user, groups and privileges |
| `Get-LocalUser` | List local user accounts |
| `Get-LocalUser -Name USER` | Display a specific local user |
| `New-LocalUser` | Create a local user |
| `Set-LocalUser` | Modify a local user |
| `Remove-LocalUser` | Delete a local user |
| `Get-LocalGroup` | List local groups |
| `Get-LocalGroupMember` | Display group members |
| `Add-LocalGroupMember` | Add a user to a local group |
| `Remove-LocalGroupMember` | Remove a user from a local group |

Examples:

```powershell
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember -Group "Administrators"
```

Create a local user:

```powershell
$password = Read-Host "Enter password" -AsSecureString

New-LocalUser -Name "testuser" -Password $password
```

**Note:** The LocalAccounts module is not available in every Windows environment, particularly some domain-controller or remote-session configurations. Administrative privileges are required for many account-management operations.

## 6. Services

| Cmdlet | Description |
|---|---|
| `Get-Service` | List services |
| `Get-Service -Name SERVICE` | Get a specific service |
| `Start-Service` | Start a service |
| `Stop-Service` | Stop a service |
| `Restart-Service` | Restart a service |
| `Set-Service` | Modify service configuration |
| `New-Service` | Create a service |
| `Get-CimInstance Win32_Service` | Retrieve detailed service information |

Examples:

```powershell
Get-Service
Get-Service -Name Spooler
Get-CimInstance Win32_Service
```

Display services that are currently running:

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

## 7. Networking

| Cmdlet / Command | Description |
|---|---|
| `Get-NetIPConfiguration` | Display IP configuration |
| `Get-NetIPAddress` | Display IP addresses |
| `Get-NetAdapter` | List network adapters |
| `Get-NetRoute` | Display routing information |
| `Get-NetTCPConnection` | Display TCP connections |
| `Get-NetUDPEndpoint` | Display UDP endpoints |
| `Test-Connection` | Test connectivity (similar to ping) |
| `Test-NetConnection` | Test network connectivity and ports |
| `Resolve-DnsName` | Resolve DNS records |
| `Get-DnsClientCache` | Display DNS cache |
| `Clear-DnsClientCache` | Clear DNS cache |
| `Get-NetNeighbor` | Display neighbor/ARP information |
| `Get-NetFirewallProfile` | Display firewall profile settings |

Examples:

```powershell
Get-NetIPConfiguration
Get-NetAdapter
Test-Connection 8.8.8.8
Test-NetConnection example.com -Port 443
Resolve-DnsName example.com
Get-NetTCPConnection
```

Find listening TCP ports:

```powershell
Get-NetTCPConnection -State Listen
```

## 8. Disk and Storage Management

| Cmdlet | Description |
|---|---|
| `Get-Disk` | List physical disks |
| `Get-Partition` | List disk partitions |
| `Get-Volume` | List volumes |
| `Get-PSDrive` | Display PowerShell drives |
| `Get-PhysicalDisk` | Display physical disk information |
| `Get-FileHash` | Calculate file hashes |
| `Get-StoragePool` | Display storage pools |

Examples:

```powershell
Get-Disk
Get-Partition
Get-Volume
Get-PSDrive
Get-FileHash file.txt -Algorithm SHA256
```

## 9. Permissions and Security

| Cmdlet / Command | Description |
|---|---|
| `Get-Acl` | Display file or directory permissions |
| `Set-Acl` | Modify access control lists |
| `icacls` | Display or modify NTFS permissions |
| `Get-ExecutionPolicy` | Display PowerShell execution policy |
| `Set-ExecutionPolicy` | Change execution policy |
| `Get-AuthenticodeSignature` | Check a file's digital signature |
| `Get-MpComputerStatus` | Display Microsoft Defender status |
| `Get-MpThreat` | Display detected threats |
| `Get-MpPreference` | Display Defender preferences |
| `Get-WinEvent` | Retrieve Windows event logs |

Examples:

```powershell
Get-Acl C:\Temp
Get-ExecutionPolicy -List
Get-AuthenticodeSignature .\script.ps1
Get-MpComputerStatus
```

**Note:** Execution policies are a safety feature, not a complete security boundary. Changing them does not automatically make scripts trustworthy.

## 10. Text Processing and Search

| Cmdlet | Description | Example |
|---|---|---|
| `Select-String` | Search text using patterns | `Select-String "error" log.txt` |
| `Get-Content` | Read file contents | `Get-Content file.txt` |
| `Set-Content` | Write or replace file contents | `Set-Content file.txt "Hello"` |
| `Add-Content` | Append text to a file | `Add-Content file.txt "New line"` |
| `Sort-Object` | Sort objects | `Get-Process \| Sort-Object CPU` |
| `Where-Object` | Filter objects | `Get-Service \| Where-Object Status -eq Running` |
| `ForEach-Object` | Process each pipeline object | `1..5 \| ForEach-Object {$_}` |
| `Measure-Object` | Calculate count, sum, average, etc. | `Get-ChildItem \| Measure-Object` |
| `Group-Object` | Group objects by property | `Get-Process \| Group-Object ProcessName` |
| `Tee-Object` | Write output to a file and pass it along | `Get-Process \| Tee-Object processes.txt` |

Useful search examples:

```powershell
Select-String -Path *.log -Pattern "error"
Get-ChildItem -Recurse -Filter *.txt
Get-Process | Where-Object {$_.CPU -gt 10}
```

## 11. PowerShell Help and Utilities

| Cmdlet / Command | Description |
|---|---|
| `Get-Help` | Display command help |
| `Get-Command` | Find available commands |
| `Get-Alias` | List aliases |
| `Get-Member` | Inspect object properties and methods |
| `Clear-Host` | Clear console |
| `Clear-History` | Clear session command history |
| `Get-History` | Display command history |
| `Start-Transcript` | Record console activity |
| `Stop-Transcript` | Stop recording console activity |
| `Get-ExecutionPolicy` | Display script execution policy |
| `exit` | Close PowerShell |

Examples:

```powershell
Get-Help Get-Process -Full
Get-Command *Net*
Get-Alias
Get-Process | Get-Member
```

## 12. Useful PowerShell Operators

| Operator | Description | Example |
|---|---|---|
| `\|` | Pipeline: pass objects to another command | `Get-Process \| Sort-Object CPU` |
| `>` | Redirect output (overwrite) | `Get-Process > processes.txt` |
| `>>` | Redirect output (append) | `Get-Date >> log.txt` |
| `-eq` | Equal | `$a -eq 10` |
| `-ne` | Not equal | `$a -ne 10` |
| `-gt` | Greater than | `$a -gt 10` |
| `-lt` | Less than | `$a -lt 10` |
| `-like` | Wildcard comparison | `$name -like "admin*"` |
| `-match` | Regular expression matching | `$name -match "^admin"` |
| `-and` | Logical AND | `$a -gt 5 -and $a -lt 20` |
| `-or` | Logical OR | `$a -eq 1 -or $a -eq 2` |
| `-not` | Logical NOT | `-not ($a -eq 10)` |

**Important:** PowerShell pipelines pass objects, not just text. This is one of the main differences between PowerShell and CMD.

## 13. Quick Reference

| Goal | Command |
|---|---|
| Current directory | `Get-Location` |
| List files | `Get-ChildItem` |
| Create directory | `New-Item -ItemType Directory NAME` |
| Delete file | `Remove-Item FILE` |
| Copy file | `Copy-Item SOURCE DEST` |
| Move file | `Move-Item SOURCE DEST` |
| Read file | `Get-Content FILE` |
| Current user | `whoami` |
| System information | `Get-ComputerInfo` |
| Running processes | `Get-Process` |
| Kill process | `Stop-Process -Id PID` |
| List users | `Get-LocalUser` |
| List groups | `Get-LocalGroup` |
| List services | `Get-Service` |
| Network configuration | `Get-NetIPConfiguration` |
| Active TCP connections | `Get-NetTCPConnection` |
| DNS lookup | `Resolve-DnsName DOMAIN` |
| File permissions | `Get-Acl FILE` |
| Search text | `Select-String "TEXT" FILE` |
| Command help | `Get-Help COMMAND` |
| Find commands | `Get-Command *NAME*` |

---

**References**

- [Microsoft Learn - PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Learn - PowerShell Reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/)
- [Microsoft Learn - Windows PowerShell Cmdlets](https://learn.microsoft.com/en-us/powershell/scripting/overview)
