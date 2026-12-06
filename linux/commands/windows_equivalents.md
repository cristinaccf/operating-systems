# Linux & Windows Command Equivalents

Quick reference guide with equivalent commands between Linux (Bash) and Windows (CMD).

## 1. File and Directory Management

| Action | Linux (Bash) | Windows (CMD) |
|---|---|---|
| List files | `ls` | `dir` |
| Change directory | `cd` | `cd` |
| Show current directory | `pwd` | `cd` |
| Create directory | `mkdir` | `mkdir` |
| Remove empty directory | `rmdir` | `rmdir` |
| Remove file | `rm` | `del` |
| Copy file | `cp` | `copy` |
| Copy directory | `cp -r` | `xcopy /E` |
| Move file | `mv` | `move` |
| Rename file | `mv` | `ren` |
| Display file contents | `cat` | `type` |
| Read file page by page | `less` | `more` |
| Search for files | `find` | `dir /S /B` |
| Clear terminal | `clear` | `cls` |

## 2. Processes and System Administration

| Action | Linux (Bash) | Windows (CMD) |
|---|---|---|
| Show current user | `whoami` | `whoami` |
| Show processes | `ps aux` | `tasklist` |
| Kill process by PID | `kill PID` | `taskkill /PID PID /F` |
| Show environment variables | `env` | `set` |
| Show system information | `uname -a` | `systeminfo` |
| Show command history | `history` | `doskey /history` |
| Run command as another user | `sudo` | `runas` |
| Get command help | `man command` | `command /?` |

## 3. Networking

| Action | Linux (Bash) | Windows (CMD) |
|---|---|---|
| Show IP configuration | `ip addr` | `ipconfig` |
| Show routing table | `ip route` | `route print` |
| Show ARP table | `ip neigh` | `arp -a` |
| Show network connections | `ss -tulnp` | `netstat -ano` |
| Test connectivity | `ping` | `ping` |
| DNS lookup | `nslookup` | `nslookup` |
| Show network interfaces | `ip link` | `ipconfig /all` |

## 4. Search and Permissions

| Action | Linux (Bash) | Windows (CMD) |
|---|---|---|
| Search text in files | `grep` | `findstr` |
| Change file permissions | `chmod` | `icacls` |
| Display file permissions | `ls -l` | `icacls` |
| List users | `cat /etc/passwd` | `net user` |
| List groups | `cat /etc/group` | `net localgroup` |

## 5. Disk and Memory

| Action | Linux (Bash) | Windows (CMD) |
|---|---|---|
| Show disk usage | `df -h` | `wmic logicaldisk get size,freespace` |
| Show directory size | `du -sh` | `dir` |
| Show memory information | `free -h` | `systeminfo` |

## Important Notes

- Windows CMD and PowerShell are different shells. PowerShell has its own commands and syntax.
- Some commands have approximate equivalents, not identical behaviour.
- `sudo` has no direct CMD equivalent. `runas` executes a process under another account, but does not work exactly like Linux privilege elevation.
- `wmic` is deprecated in modern Windows versions. PowerShell offers more modern alternatives.
- Linux commands may vary depending on the distribution and installed utilities.

## Useful PowerShell Equivalents

| Action | PowerShell |
|---|---|
| List files | `Get-ChildItem` |
| Show processes | `Get-Process` |
| Show services | `Get-Service` |
| Show network connections | `Get-NetTCPConnection` |
| Show IP configuration | `Get-NetIPConfiguration` |
| Read file contents | `Get-Content` |
| Search text | `Select-String` |
| Stop process | `Stop-Process` |
| Show current user | `whoami` |

---

**Purpose:** Quick reference for switching between Linux and Windows command-line environments during system administration and cybersecurity labs.
