# Windows File System

Reference for navigating, managing, searching, and inspecting files and directories in Windows using CMD and PowerShell.

## 1. Drives and Navigation

### CMD

| Command | Description | Example |
|---|---|---|
| `C:` | Switch to drive C | `C:` |
| `D:` | Switch to drive D | `D:` |
| `cd` | Display current directory | `cd` |
| `cd PATH` | Change directory | `cd C:\Users` |
| `cd ..` | Move to parent directory | `cd ..` |
| `cd \` | Move to drive root | `cd \` |
| `cd /d PATH` | Change drive and directory | `cd /d D:\Tools` |
| `dir` | List directory contents | `dir` |
| `tree /F` | Display directory tree and files | `tree /F` |

### PowerShell

| Cmdlet | Description | Example |
|---|---|---|
| `Get-Location` | Display current directory | `Get-Location` |
| `Set-Location` | Change directory | `Set-Location C:\Users` |
| `Get-ChildItem` | List directory contents | `Get-ChildItem` |
| `Get-ChildItem -Force` | Include hidden and system items | `Get-ChildItem -Force` |
| `Get-ChildItem -Recurse` | List contents recursively | `Get-ChildItem -Recurse` |
| `Push-Location` | Save current location and navigate | `Push-Location C:\Temp` |
| `Pop-Location` | Return to previous location | `Pop-Location` |
| `Get-PSDrive` | List available PowerShell drives | `Get-PSDrive` |

## 2. Creating and Removing Directories

### CMD

```cmd
mkdir Projects
mkdir C:\Temp\Logs
rmdir Projects
rmdir /S /Q C:\Temp\OldFolder
```

| Command | Description |
|---|---|
| `mkdir` | Create directory |
| `rmdir` | Remove empty directory |
| `rmdir /S` | Remove directory and all contents |
| `rmdir /Q` | Quiet mode, no confirmation |

### PowerShell

```powershell
New-Item -Path C:\Temp\Projects -ItemType Directory
Remove-Item C:\Temp\Projects
Remove-Item C:\Temp\OldFolder -Recurse -Force
```

| Cmdlet / Parameter | Description |
|---|---|
| `New-Item -ItemType Directory` | Create directory |
| `Remove-Item` | Remove file or directory |
| `-Recurse` | Include subdirectories |
| `-Force` | Include hidden or read-only items where permitted |
| `-WhatIf` | Preview an operation without executing it |

## 3. File Operations

### CMD

| Command | Description | Example |
|---|---|---|
| `copy` | Copy files | `copy file.txt D:\Backup` |
| `xcopy` | Copy files and directories | `xcopy source destination /E` |
| `robocopy` | Robust directory copy | `robocopy source destination /E` |
| `move` | Move files | `move file.txt D:\Backup` |
| `del` | Delete files | `del file.txt` |
| `ren` | Rename files | `ren old.txt new.txt` |
| `type` | Display file contents | `type file.txt` |
| `attrib` | View or change file attributes | `attrib +h file.txt` |

### PowerShell

| Cmdlet | Description | Example |
|---|---|---|
| `Copy-Item` | Copy files and directories | `Copy-Item file.txt D:\Backup` |
| `Move-Item` | Move files and directories | `Move-Item file.txt D:\Backup` |
| `Remove-Item` | Delete files | `Remove-Item file.txt` |
| `Rename-Item` | Rename files | `Rename-Item old.txt new.txt` |
| `Get-Content` | Read file contents | `Get-Content file.txt` |
| `Set-Content` | Create or replace file contents | `Set-Content file.txt "Hello"` |
| `Add-Content` | Append content | `Add-Content file.txt "New line"` |
| `New-Item` | Create a file | `New-Item file.txt -ItemType File` |

## 4. Finding Files and Directories

### CMD

```cmd
dir /S /B *.txt
where.exe notepad.exe
```

| Command | Description |
|---|---|
| `dir /S` | Search recursively |
| `dir /B` | Display names only |
| `where.exe` | Locate executable files in PATH or specified directories |

### PowerShell

```powershell
Get-ChildItem C:\Users -Recurse -Filter *.txt
Get-ChildItem C:\Windows -Recurse -File
Get-ChildItem C:\Temp -Hidden -Force
```

| Cmdlet / Parameter | Description |
|---|---|
| `Get-ChildItem` | List files and directories |
| `-Recurse` | Search subdirectories |
| `-Filter` | Filter by name or pattern |
| `-File` | Return files only |
| `-Directory` | Return directories only |
| `-Hidden` | Return hidden items |
| `-Force` | Include hidden and system items |

## 5. File Attributes and Metadata

### CMD

```cmd
attrib file.txt
attrib +h file.txt
attrib -h file.txt
attrib +r file.txt
attrib -s file.txt
```

| Attribute | Description |
|---|---|
| `+H` / `-H` | Set / remove hidden attribute |
| `+R` / `-R` | Set / remove read-only attribute |
| `+S` / `-S` | Set / remove system attribute |
| `+A` / `-A` | Set / remove archive attribute |

### PowerShell

```powershell
Get-Item file.txt | Format-List *
Get-Item file.txt -Force
(Get-Item file.txt).Attributes
```

Modify attributes:

```powershell
$item = Get-Item file.txt
$item.Attributes = $item.Attributes -bor [System.IO.FileAttributes]::Hidden
```

## 6. File Hashes

Useful for verifying file integrity and identifying files during forensic investigations.

### CMD

```cmd
certutil -hashfile file.exe SHA256
certutil -hashfile file.exe MD5
```

### PowerShell

```powershell
Get-FileHash file.exe
Get-FileHash file.exe -Algorithm SHA256
Get-FileHash file.exe -Algorithm MD5
```

Common algorithms: SHA256, SHA1, MD5.

**Note:** MD5 and SHA1 are not recommended for security-sensitive integrity verification.

## 7. Disk and Volume Information

### CMD

```cmd
wmic logicaldisk get name,size,freespace
vol
fsutil volume diskfree C:
```

### PowerShell

```powershell
Get-Volume
Get-Disk
Get-Partition
Get-PSDrive
```

## 8. Useful Environment Variables

| Variable | Description |
|---|---|
| `%USERPROFILE%` / `$env:USERPROFILE` | Current user's profile directory |
| `%USERNAME%` / `$env:USERNAME` | Current username |
| `%WINDIR%` / `$env:WINDIR` | Windows directory |
| `%TEMP%` / `$env:TEMP` | Temporary directory |
| `%APPDATA%` / `$env:APPDATA` | Roaming application data |
| `%LOCALAPPDATA%` / `$env:LOCALAPPDATA` | Local application data |
| `%PATH%` / `$env:PATH` | Executable search paths |

CMD example:

```cmd
echo %USERPROFILE%
echo %TEMP%
```

PowerShell example:

```powershell
$env:USERPROFILE
$env:TEMP
```

## Quick Reference

| Goal | CMD | PowerShell |
|---|---|---|
| Current directory | `cd` | `Get-Location` |
| List files | `dir` | `Get-ChildItem` |
| Create directory | `mkdir DIR` | `New-Item -ItemType Directory DIR` |
| Remove directory | `rmdir DIR` | `Remove-Item DIR` |
| Copy file | `copy SRC DST` | `Copy-Item SRC DST` |
| Move file | `move SRC DST` | `Move-Item SRC DST` |
| Delete file | `del FILE` | `Remove-Item FILE` |
| Rename file | `ren OLD NEW` | `Rename-Item OLD NEW` |
| Read file | `type FILE` | `Get-Content FILE` |
| Search files | `dir /S /B *.txt` | `Get-ChildItem -Recurse -Filter *.txt` |
| Calculate hash | `certutil -hashfile FILE SHA256` | `Get-FileHash FILE` |

## References

- [Microsoft Learn - Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft Learn - FileSystem Provider](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/about/about_filesystem_provider)
