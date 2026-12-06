# Windows CMD - Commands Resume

A quick reference for commonly used Windows Command Prompt (CMD) commands.

## 1. Navigation and Directories

| Command | Description | Example |
|---|---|---|
| `cd` | Display or change current directory | `cd C:\Users` |
| `cd ..` | Move to parent directory | `cd ..` |
| `cd \` | Move to root directory | `cd \` |
| `cd /d` | Change drive and directory | `cd /d D:\Tools` |
| `dir` | List files and directories | `dir` |
| `tree` | Display directory structure | `tree /F` |
| `mkdir` / `md` | Create a directory | `mkdir Projects` |
| `rmdir` / `rd` | Remove a directory | `rmdir Projects` |
| `rmdir /S` | Remove directory and contents | `rmdir /S Projects` |

Useful options for `dir`:

| Option | Description |
|---|---|
| `/A` | Display files with specified attributes |
| `/B` | Bare format (names only) |
| `/S` | Include subdirectories |
| `/O` | Sort output |
| `/P` | Pause after each screen |

Example:

```cmd
dir /A /S
```

## 2. File Management

| Command | Description | Example |
|---|---|---|
| `copy` | Copy files | `copy file.txt D:\Backup` |
| `xcopy` | Copy files and directories | `xcopy source destination /E` |
| `robocopy` | Robust file and directory copy | `robocopy source destination /E` |
| `move` | Move files | `move file.txt D:\Backup` |
| `del` / `erase` | Delete files | `del file.txt` |
| `ren` / `rename` | Rename files | `ren old.txt new.txt` |
| `type` | Display file contents | `type file.txt` |
| `more` | Display output page by page | `type file.txt \| more` |
| `fc` | Compare two files | `fc file1.txt file2.txt` |
| `attrib` | View or change file attributes | `attrib +h file.txt` |

Useful options:

| Option | Description |
|---|---|
| `copy /Y` | Overwrite without confirmation |
| `xcopy /E` | Copy directories and subdirectories, including empty ones |
| `xcopy /H` | Copy hidden and system files |
| `robocopy /E` | Copy subdirectories, including empty ones |
| `robocopy /MIR` | Mirror a directory tree |
| `del /F` | Force deletion of read-only files |
| `del /Q` | Quiet mode |
| `attrib +H` | Set hidden attribute |
| `attrib -H` | Remove hidden attribute |
| `attrib +R` | Set read-only attribute |
| `attrib -R` | Remove read-only attribute |

**Note:** `robocopy /MIR` can delete files in the destination that are not present in the source. Use it carefully.

## 3. System Information

| Command | Description |
|---|---|
| `systeminfo` | Display detailed system information |
| `hostname` | Display computer name |
| `ver` | Display Windows version |
| `whoami` | Display current user |
| `whoami /all` | Display user, groups and privileges |
| `set` | Display environment variables |
| `echo %USERNAME%` | Display current username |
| `echo %USERPROFILE%` | Display user profile path |
| `echo %PATH%` | Display PATH variable |
| `driverquery` | List installed drivers |
| `msinfo32` | Open System Information |

## 4. Process Management

| Command | Description | Example |
|---|---|---|
| `tasklist` | List running processes | `tasklist` |
| `tasklist /FI` | Filter process list | `tasklist /FI "IMAGENAME eq notepad.exe"` |
| `tasklist /SVC` | Display services hosted by processes | `tasklist /SVC` |
| `taskkill` | Terminate a process | `taskkill /PID 1234` |
| `taskkill /IM` | Terminate by image name | `taskkill /IM notepad.exe` |
| `start` | Start a program or command | `start notepad.exe` |

Useful options for `taskkill`:

| Option | Description |
|---|---|
| `/PID` | Specify process ID |
| `/IM` | Specify process image name |
| `/F` | Force termination |
| `/T` | Terminate child processes |
| `/S` | Specify remote computer |

Example:

```cmd
taskkill /F /IM notepad.exe
```

## 5. User and Group Management

| Command | Description |
|---|---|
| `net user` | List local user accounts |
| `net user USERNAME` | Display user information |
| `net user USERNAME *` | Change user password interactively |
| `net user USERNAME /add` | Create a local user |
| `net user USERNAME /delete` | Delete a local user |
| `net localgroup` | List local groups |
| `net localgroup GROUP` | Display group members |
| `net localgroup GROUP USER /add` | Add user to a local group |
| `net localgroup GROUP USER /delete` | Remove user from a local group |

Example:

```cmd
net user testuser /add
net localgroup "Users" testuser /add
```

**Note:** Administrative privileges are required for many account and group management operations.

## 6. Services

| Command | Description |
|---|---|
| `sc query` | List service status |
| `sc query SERVICE` | Query a specific service |
| `sc qc SERVICE` | Display service configuration |
| `sc start SERVICE` | Start a service |
| `sc stop SERVICE` | Stop a service |
| `net start` | List running services |
| `net start SERVICE` | Start a service |
| `net stop SERVICE` | Stop a service |

Example:

```cmd
sc query Spooler
sc qc Spooler
```

## 7. Networking

| Command | Description |
|---|---|
| `ipconfig` | Display IP configuration |
| `ipconfig /all` | Display detailed network configuration |
| `ipconfig /release` | Release DHCP IP address |
| `ipconfig /renew` | Renew DHCP IP address |
| `ipconfig /flushdns` | Clear DNS cache |
| `ping HOST` | Test connectivity |
| `tracert HOST` | Trace network route |
| `nslookup DOMAIN` | Query DNS records |
| `netstat -ano` | Display connections and listening ports with PIDs |
| `arp -a` | Display ARP cache |
| `route print` | Display routing table |
| `getmac` | Display MAC addresses |
| `hostname` | Display computer name |

Examples:

```cmd
ipconfig /all
ping 8.8.8.8
tracert example.com
nslookup example.com
netstat -ano
```

## 8. Disk and Storage Management

| Command | Description |
|---|---|
| `wmic logicaldisk get name,size,freespace` | Display logical disk information (legacy) |
| `vol` | Display volume label and serial number |
| `chkdsk` | Check a disk for errors |
| `chkdsk C: /F` | Fix filesystem errors |
| `diskpart` | Open disk partition management utility |
| `fsutil volume diskfree C:` | Display available disk space |
| `mountvol` | Manage volume mount points |

**Note:** `diskpart` is a powerful administrative utility. Commands such as `clean` can erase partition information.

## 9. Permissions and Security

| Command | Description |
|---|---|
| `icacls FILE` | Display file or directory permissions |
| `icacls FILE /grant USER:R` | Grant read permission |
| `icacls FILE /grant USER:F` | Grant full control |
| `icacls FILE /remove USER` | Remove explicit permissions for a user |
| `icacls FILE /inheritance:d` | Disable inheritance and copy inherited permissions |
| `takeown /F FILE` | Take ownership of a file |
| `cipher /C FILE` | Display encryption information |
| `runas /user:USER PROGRAM` | Run a program as another user |
| `gpresult /r` | Display applied Group Policy information |

Example:

```cmd
icacls C:\Temp
```

## 10. Text Processing and Search

| Command | Description | Example |
|---|---|---|
| `find` | Search for a text string | `find "error" log.txt` |
| `findstr` | Search text using patterns | `findstr /I "error" log.txt` |
| `sort` | Sort text lines | `sort file.txt` |
| `fc` | Compare files | `fc file1.txt file2.txt` |
| `clip` | Copy command output to clipboard | `ipconfig /all \| clip` |
| `echo` | Display text or write to output | `echo Hello` |
| `>` | Redirect output (overwrite) | `dir > files.txt` |
| `>>` | Redirect output (append) | `echo Test >> log.txt` |
| `\|` | Pipe output to another command | `tasklist \| findstr chrome` |

Useful `findstr` options:

| Option | Description |
|---|---|
| `/I` | Case-insensitive search |
| `/S` | Search current directory and subdirectories |
| `/N` | Display line numbers |
| `/R` | Use regular expressions |
| `/C:"TEXT"` | Search for an exact string |

## 11. Command-Line Utilities

| Command | Description |
|---|---|
| `cls` | Clear screen |
| `help` | Display available commands |
| `COMMAND /?` | Display command help |
| `doskey /history` | Display command history |
| `where PROGRAM` | Locate executable files |
| `start` | Launch programs |
| `shutdown /s /t 0` | Shut down immediately |
| `shutdown /r /t 0` | Restart immediately |
| `shutdown /a` | Abort scheduled shutdown |
| `exit` | Close CMD |

## 12. Useful CMD Operators

| Operator | Description | Example |
|---|---|---|
| `&` | Execute commands sequentially | `dir & whoami` |
| `&&` | Execute next command if previous succeeds | `mkdir test && cd test` |
| `\|\|` | Execute next command if previous fails | `cd missing \|\| echo Failed` |
| `\|` | Pipe output | `tasklist \| findstr chrome` |
| `>` | Redirect output, overwrite | `dir > output.txt` |
| `>>` | Redirect output, append | `echo Done >> output.txt` |
| `<` | Redirect input | `sort < names.txt` |

## 13. Quick Reference

| Goal | Command |
|---|---|
| Current directory | `cd` |
| List files | `dir` |
| Show directory tree | `tree /F` |
| Create directory | `mkdir DIR` |
| Delete file | `del FILE` |
| Copy file | `copy SOURCE DEST` |
| Move file | `move SOURCE DEST` |
| Display file contents | `type FILE` |
| Current user | `whoami` |
| System information | `systeminfo` |
| Running processes | `tasklist` |
| Kill process | `taskkill /F /PID PID` |
| Network configuration | `ipconfig /all` |
| Active connections | `netstat -ano` |
| DNS lookup | `nslookup DOMAIN` |
| File permissions | `icacls FILE` |
| Search text | `findstr "TEXT" FILE` |
| Command help | `COMMAND /?` |

---

**References**

- [Microsoft Learn - Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft Learn - Command Prompt](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-prompt)
