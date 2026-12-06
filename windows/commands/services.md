# Windows Services

Reference for listing, inspecting, starting, stopping, and configuring Windows services using CMD and PowerShell.

## 1. Understanding Windows Services

A Windows service is a background process that provides functionality to the operating system or applications.

Important concepts:

| Concept | Description |
|---|---|
| Service Name | Internal service identifier |
| Display Name | Friendly name shown to users |
| Service Status | Running, Stopped, or another state |
| Startup Type | Determines when a service starts |
| Service Account | Account under which the service runs |
| Service Path | Executable associated with the service |
| Service Dependencies | Other services required for operation |

Common startup types:

| Startup Type | Description |
|---|---|
| Automatic | Starts automatically during system startup |
| Automatic (Delayed Start) | Starts automatically after other startup activities |
| Manual | Starts when requested |
| Disabled | Cannot be started until reconfigured |

## 2. Listing Services

### CMD

```cmd
sc.exe query
sc.exe query state= all
net start
```

| Command | Description |
|---|---|
| `sc.exe query` | Display active services |
| `sc.exe query state= all` | Display services in all states |
| `net start` | Display running services |

### PowerShell

```powershell
Get-Service
Get-Service -Name Spooler
Get-Service -DisplayName "Print Spooler"
```

Filter by status:

```powershell
Get-Service | Where-Object Status -eq Running
Get-Service | Where-Object Status -eq Stopped
```

Sort services:

```powershell
Get-Service | Sort-Object Status, Name
```

## 3. Inspecting Service Configuration

### CMD

```cmd
sc.exe qc Spooler
sc.exe queryex Spooler
```

| Command | Description |
|---|---|
| `sc.exe qc` | Display service configuration |
| `sc.exe queryex` | Display extended service status and PID |
| `sc.exe qdescription` | Display service description |
| `sc.exe enumdepend` | List dependent services |

### PowerShell

```powershell
Get-Service -Name Spooler | Format-List *
```

For detailed configuration, including executable path and service account:

```powershell
Get-CimInstance Win32_Service -Filter "Name = 'Spooler'" |
    Select-Object Name, DisplayName, State, StartMode, StartName, PathName, ProcessId
```

List all service configurations:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartMode, StartName, PathName
```

## 4. Starting and Stopping Services

### CMD

```cmd
sc.exe start Spooler
sc.exe stop Spooler
```

Alternative commands:

```cmd
net start Spooler
net stop Spooler
```

### PowerShell

```powershell
Start-Service -Name Spooler
Stop-Service -Name Spooler
Restart-Service -Name Spooler
```

Check status:

```powershell
Get-Service -Name Spooler
```

## 5. Changing Startup Type

### CMD

Use `sc.exe config`:

```cmd
sc.exe config Spooler start= auto
sc.exe config Spooler start= demand
sc.exe config Spooler start= disabled
```

| Value | Startup Type |
|---|---|
| `auto` | Automatic |
| `delayed-auto` | Automatic (Delayed Start) |
| `demand` | Manual |
| `disabled` | Disabled |

**Important:** There must be a space after `start=`.

### PowerShell

```powershell
Set-Service -Name Spooler -StartupType Automatic
Set-Service -Name Spooler -StartupType Manual
Set-Service -Name Spooler -StartupType Disabled
```

## 6. Creating and Removing Services

### CMD

Create a service:

```cmd
sc.exe create MyService binPath= "C:\Path\service.exe" start= demand
```

Delete a service:

```cmd
sc.exe delete MyService
```

### PowerShell

Create a service:

```powershell
New-Service -Name "MyService" -BinaryPathName "C:\Path\service.exe"
```

Remove a service:

```powershell
sc.exe delete MyService
```

**Note:** Creating or deleting services requires administrative privileges. Removing a service can affect applications or system functionality.

## 7. Service Dependencies

### CMD

```cmd
sc.exe enumdepend Spooler
sc.exe qc Spooler
```

### PowerShell

```powershell
(Get-Service -Name Spooler).ServicesDependedOn
(Get-Service -Name Spooler).DependentServices
```

## 8. Service Investigation and Security

Services are important during Windows security assessments because their configuration and permissions can affect system security.

Inspect:

- Service executable path.
- Service account.
- Startup type.
- Service status.
- Dependencies.
- Permissions on the service executable and its directories.

Example:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, StartMode, PathName, State
```

Inspect a particular service:

```powershell
Get-CimInstance Win32_Service -Filter "Name = 'Spooler'" |
    Format-List *
```

Check permissions on its executable directory:

```cmd
icacls "C:\Path\To\Service"
```

**Security note:** An incorrectly configured service or writable executable path may create security risks. Always verify the actual permissions and execution context before drawing conclusions.

## Quick Reference

| Goal | CMD | PowerShell |
|---|---|---|
| List running services | `net start` | `Get-Service \| Where-Object Status -eq Running` |
| List all services | `sc.exe query state= all` | `Get-Service` |
| Inspect service | `sc.exe qc NAME` | `Get-Service -Name NAME` |
| Detailed configuration | `sc.exe qc NAME` | `Get-CimInstance Win32_Service` |
| Start service | `sc.exe start NAME` | `Start-Service NAME` |
| Stop service | `sc.exe stop NAME` | `Stop-Service NAME` |
| Restart service | Stop and start | `Restart-Service NAME` |
| Change startup type | `sc.exe config NAME start= auto` | `Set-Service NAME -StartupType Automatic` |
| Delete service | `sc.exe delete NAME` | `sc.exe delete NAME` |

## References

- [Microsoft Learn - sc.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc)
- [Microsoft Learn - Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service)
- [Microsoft Learn - Win32_Service](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service)
