# Windows Process Management

Reference for inspecting, starting, stopping, and monitoring Windows processes using CMD and PowerShell.

## 1. Understanding Processes

A process is an instance of a running program.

Important concepts:

| Concept | Description |
|---|---|
| PID | Process Identifier |
| Parent PID | Identifier of the process that created another process |
| Executable | Program file associated with a process |
| Command Line | Arguments used to start a process |
| Process Tree | Hierarchical relationship between processes |
| Handle | Reference to a system resource used by a process |

## 2. Listing Processes

### CMD

```cmd
tasklist
tasklist /V
tasklist /SVC
tasklist /FI "IMAGENAME eq notepad.exe"
tasklist /FI "PID eq 1234"
```

Useful options:

| Option | Description |
|---|---|
| `/V` | Display detailed information |
| `/SVC` | Display services hosted by each process |
| `/FI` | Apply a filter |
| `/FO` | Specify output format |
| `/M` | Display loaded modules |
| `/S` | Specify remote computer |

### PowerShell

```powershell
Get-Process
Get-Process -Name notepad
Get-Process -Id 1234
```

Sort by CPU usage:

```powershell
Get-Process | Sort-Object CPU -Descending
```

Display selected properties:

```powershell
Get-Process | Select-Object Id, ProcessName, CPU, WorkingSet
```

## 3. Process Details

### CMD

```cmd
tasklist /V
tasklist /FI "PID eq 1234"
```

### PowerShell

```powershell
Get-Process -Id 1234 | Format-List *
```

Retrieve executable path and command line:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
```

Find a specific process:

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'notepad.exe'"
```

## 4. Starting Processes

### CMD

```cmd
start notepad.exe
start "" "C:\Program Files\Example\app.exe"
```

### PowerShell

```powershell
Start-Process notepad.exe
Start-Process notepad.exe -PassThru
Start-Process notepad.exe -Wait
```

Run a process with another account:

```powershell
Start-Process powershell.exe -Credential (Get-Credential)
```

## 5. Terminating Processes

### CMD

```cmd
taskkill /PID 1234
taskkill /IM notepad.exe
taskkill /F /PID 1234
taskkill /F /IM notepad.exe
```

Useful options:

| Option | Description |
|---|---|
| `/PID` | Specify process ID |
| `/IM` | Specify process image name |
| `/F` | Force termination |
| `/T` | Terminate child processes |
| `/S` | Specify remote computer |

### PowerShell

```powershell
Stop-Process -Id 1234
Stop-Process -Name notepad
Stop-Process -Name notepad -Force
```

**Important:** Forcefully terminating a process can result in lost data or interrupted operations.

## 6. Parent and Child Processes

Understanding process relationships is useful during system administration and security investigations.

### CMD

```cmd
wmic process get Name,ProcessId,ParentProcessId
```

**Note:** WMIC is deprecated. Prefer PowerShell and CIM for modern Windows systems.

### PowerShell

```powershell
Get-CimInstance Win32_Process |
    Select-Object Name, ProcessId, ParentProcessId
```

Find child processes:

```powershell
$parentId = 1234

Get-CimInstance Win32_Process |
    Where-Object ParentProcessId -eq $parentId
```

## 7. Process Monitoring

### CMD

```cmd
tasklist /V
tasklist /SVC
```

Open the graphical Task Manager:

```cmd
taskmgr
```

### PowerShell

```powershell
Get-Process | Sort-Object CPU -Descending
Get-Process | Sort-Object WorkingSet -Descending
Get-Process | Measure-Object
```

Monitor a process:

```powershell
Get-Process -Name notepad -ErrorAction SilentlyContinue
```

## 8. Process and Security Investigation

Useful commands for investigating suspicious processes:

```powershell
Get-CimInstance Win32_Process |
    Select-Object Name, ProcessId, ParentProcessId, ExecutablePath, CommandLine
```

Inspect a process executable:

```powershell
Get-Process -Name notepad | Select-Object Name, Id, Path
```

Calculate an executable hash:

```powershell
Get-FileHash "C:\Path\program.exe" -Algorithm SHA256
```

Check digital signature:

```powershell
Get-AuthenticodeSignature "C:\Path\program.exe"
```

**Note:** A suspicious process name alone does not establish malicious activity. Investigate its path, command line, parent process, signature, network activity, and behavior.

## Quick Reference

| Goal | CMD | PowerShell |
|---|---|---|
| List processes | `tasklist` | `Get-Process` |
| Find process by name | `tasklist /FI "IMAGENAME eq NAME"` | `Get-Process -Name NAME` |
| Find process by PID | `tasklist /FI "PID eq PID"` | `Get-Process -Id PID` |
| Start process | `start PROGRAM` | `Start-Process PROGRAM` |
| Kill by PID | `taskkill /PID PID` | `Stop-Process -Id PID` |
| Force kill | `taskkill /F /PID PID` | `Stop-Process -Id PID -Force` |
| Process details | `tasklist /V` | `Get-Process \| Format-List *` |
| Parent PID | `wmic process get ParentProcessId` | `Get-CimInstance Win32_Process` |
| Task Manager | `taskmgr` | `Start-Process taskmgr` |

## References

- [Microsoft Learn - tasklist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tasklist)
- [Microsoft Learn - taskkill](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/taskkill)
- [Microsoft Learn - Get-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process)
- [Microsoft Learn - Win32_Process](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process)
