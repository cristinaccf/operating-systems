# Windows Permissions and Access Control

Reference for understanding and managing Windows file permissions, NTFS access control lists (ACLs), ownership, and security privileges.

## 1. Understanding Windows Permissions

Windows uses Access Control Lists (ACLs) to define which users and groups can access objects.

An ACL contains Access Control Entries (ACEs), which specify permissions granted or denied to security principals.

Important concepts:

| Concept | Description |
|---|---|
| ACL | Access Control List |
| DACL | Defines who can access an object and what they can do |
| SACL | Defines which access events are audited |
| ACE | Individual access control entry |
| SID | Security Identifier identifying a user or group |
| Owner | Security principal that owns an object |
| Inheritance | Permissions inherited from parent objects |

## 2. Common NTFS Permissions

| Permission | Description |
|---|---|
| Full Control | Read, write, modify, delete, change permissions, and take ownership |
| Modify | Read, write, execute, and delete |
| Read & Execute | Read files and execute programs |
| List Folder Contents | List directory contents |
| Read | View file contents and attributes |
| Write | Create files and modify contents |
| Special Permissions | Custom permission combinations |

**Important:** Effective access depends on the combination of permissions, inheritance, group membership, and applicable deny entries. Share permissions and NTFS permissions are separate layers.

## 3. Viewing Permissions

### CMD

Use `icacls` to inspect NTFS permissions.

```cmd
icacls C:\Temp
icacls C:\Users
icacls C:\Temp\file.txt
```

Useful options:

| Option | Description |
|---|---|
| `/T` | Process files and subdirectories recursively |
| `/C` | Continue despite errors |
| `/Q` | Suppress success messages |
| `/L` | Operate on a symbolic link itself |
| `/save` | Save ACLs to a file |
| `/restore` | Restore previously saved ACLs |

Example:

```cmd
icacls C:\Temp /T
```

### PowerShell

```powershell
Get-Acl C:\Temp
Get-Acl C:\Temp\file.txt | Format-List *
```

Display access entries:

```powershell
(Get-Acl C:\Temp).Access
```

Display owner:

```powershell
(Get-Acl C:\Temp).Owner
```

## 4. Modifying Permissions

### CMD

Grant permissions:

```cmd
icacls C:\Temp\file.txt /grant USER:R
icacls C:\Temp\file.txt /grant USER:W
icacls C:\Temp\file.txt /grant USER:M
icacls C:\Temp\file.txt /grant USER:F
```

Common permission codes:

| Code | Permission |
|---|---|
| `F` | Full Control |
| `M` | Modify |
| `RX` | Read and Execute |
| `R` | Read |
| `W` | Write |
| `D` | Delete |

Other operations:

```cmd
icacls C:\Temp\file.txt /remove USER
icacls C:\Temp\file.txt /inheritance:d
icacls C:\Temp\file.txt /inheritance:e
```

| Option | Description |
|---|---|
| `/grant` | Grant permissions |
| `/grant:r` | Replace existing explicit granted permissions for the specified user |
| `/deny` | Explicitly deny permissions |
| `/remove` | Remove ACEs for a user |
| `/inheritance:d` | Disable inheritance and copy inherited ACEs |
| `/inheritance:r` | Disable inheritance and remove inherited ACEs |
| `/inheritance:e` | Enable inheritance |

### PowerShell

Use `Get-Acl` to inspect permissions and `Set-Acl` to apply a modified ACL.

Example:

```powershell
$path = "C:\Temp\file.txt"

$acl = Get-Acl $path
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "DOMAIN\User",
    "Read",
    "Allow"
)

$acl.AddAccessRule($rule)
Set-Acl -Path $path -AclObject $acl
```

Remove an access rule:

```powershell
$acl = Get-Acl $path
$acl.RemoveAccessRule($rule)
Set-Acl -Path $path -AclObject $acl
```

**Note:** ACL modifications require appropriate permissions. Always inspect the existing ACL before changing it.

## 5. Ownership

### CMD

```cmd
takeown /F C:\Temp\file.txt
takeown /F C:\Temp /R /D Y
```

| Option | Description |
|---|---|
| `/F` | Specify file or directory |
| `/R` | Process recursively |
| `/D` | Default answer for confirmation prompts |

### PowerShell

Inspect ownership:

```powershell
(Get-Acl C:\Temp\file.txt).Owner
```

Changing ownership can be performed through the .NET security classes or `icacls`/`takeown` from PowerShell.

Example:

```powershell
takeown.exe /F C:\Temp\file.txt
```

## 6. User and Group Security Information

### CMD

```cmd
whoami
whoami /user
whoami /groups
whoami /priv
whoami /all
```

| Command | Description |
|---|---|
| `whoami` | Current identity |
| `whoami /user` | User SID |
| `whoami /groups` | Group memberships |
| `whoami /priv` | User privileges |
| `whoami /all` | Complete security information |

### PowerShell

```powershell
whoami /all
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember -Group "Administrators"
```

## 7. Execution Policy and Script Security

PowerShell execution policies control the conditions under which scripts are allowed to run.

```powershell
Get-ExecutionPolicy
Get-ExecutionPolicy -List
```

Common policies:

| Policy | Description |
|---|---|
| Restricted | Prevents scripts from running |
| AllSigned | Requires scripts to be signed by a trusted publisher |
| RemoteSigned | Requires downloaded scripts to be signed |
| Unrestricted | Allows scripts, with warnings for downloaded files |
| Bypass | No blocking or warnings from the execution policy |

**Security note:** Execution policy is not a security boundary and does not replace proper access control or application security.

## 8. Useful Security Checks

Inspect permissions on sensitive directories:

```cmd
icacls C:\Windows
icacls C:\Program Files
```

PowerShell:

```powershell
Get-Acl C:\Windows | Format-List
Get-Acl C:\Program Files | Select-Object -ExpandProperty Access
```

Check current user privileges:

```cmd
whoami /priv
```

Check group memberships:

```cmd
whoami /groups
```

## Quick Reference

| Goal | CMD | PowerShell |
|---|---|---|
| View permissions | `icacls PATH` | `Get-Acl PATH` |
| View owner | `icacls PATH` | `(Get-Acl PATH).Owner` |
| Grant read | `icacls PATH /grant USER:R` | `Set-Acl` with an access rule |
| Grant full control | `icacls PATH /grant USER:F` | `Set-Acl` with an access rule |
| Remove user ACEs | `icacls PATH /remove USER` | `Set-Acl` with a modified ACL |
| Take ownership | `takeown /F PATH` | `takeown.exe /F PATH` |
| Current user | `whoami` | `whoami` |
| User privileges | `whoami /priv` | `whoami /priv` |
| Group memberships | `whoami /groups` | `whoami /groups` |

## References

- [Microsoft Learn - icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft Learn - Access Control](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control)
- [Microsoft Learn - Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl)
- [Microsoft Learn - Set-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-acl)
