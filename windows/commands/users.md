# Windows Users and Groups

Reference for managing local users, groups, account information, memberships, and user privileges using CMD and PowerShell.

## 1. Understanding Windows Accounts

Windows supports local accounts and domain accounts.

| Account Type | Description |
|---|---|
| Local User | Account stored on the local computer |
| Domain User | Account managed by Active Directory |
| Local Group | Group defined on a local computer |
| Domain Group | Group managed by Active Directory |
| Built-in Account | Predefined Windows account, such as Administrator or Guest |

Important concepts:

- **SID (Security Identifier):** Unique identifier assigned to a user or group.
- **Group Membership:** Determines which groups a user belongs to.
- **Privileges:** System-level rights assigned to a security context.
- **UAC:** User Account Control, which helps limit administrative actions.

## 2. Displaying Current User Information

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
| `whoami` | Display current username |
| `whoami /user` | Display user SID |
| `whoami /groups` | Display group memberships |
| `whoami /priv` | Display user privileges |
| `whoami /all` | Display complete security information |

Other useful commands:

```cmd
echo %USERNAME%
echo %USERDOMAIN%
echo %USERPROFILE%
```

### PowerShell

```powershell
whoami
$env:USERNAME
$env:USERDOMAIN
$env:USERPROFILE
```

Display current Windows identity:

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent()
```

## 3. Listing Local Users

### CMD

```cmd
net user
net user Administrator
net user USERNAME
```

| Command | Description |
|---|---|
| `net user` | List local user accounts |
| `net user USERNAME` | Display account information |
| `net user /domain` | List domain user accounts, when available |

### PowerShell

```powershell
Get-LocalUser
Get-LocalUser -Name Administrator
Get-LocalUser | Select-Object Name, Enabled, LastLogon, SID
```

Useful filters:

```powershell
Get-LocalUser | Where-Object Enabled -eq True
Get-LocalUser | Where-Object Enabled -eq False
```

**Note:** `Get-LocalUser` belongs to the Microsoft.PowerShell.LocalAccounts module and is not available in every Windows environment.

## 4. Creating and Managing Users

### CMD

Create a user:

```cmd
net user testuser * /add
```

The `*` prompts for a password instead of exposing it directly in the command.

Modify a user:

```cmd
net user testuser /active:yes
net user testuser /active:no
```

Delete a user:

```cmd
net user testuser /delete
```

| Option | Description |
|---|---|
| `/add` | Create an account |
| `/delete` | Delete an account |
| `/active:yes` | Enable an account |
| `/active:no` | Disable an account |
| `/domain` | Perform operation in a domain, where supported |

### PowerShell

Create a user:

```powershell
$password = Read-Host "Enter password" -AsSecureString

New-LocalUser -Name "testuser" -Password $password
```

Disable or enable:

```powershell
Disable-LocalUser -Name testuser
Enable-LocalUser -Name testuser
```

Modify account information:

```powershell
Set-LocalUser -Name testuser -Description "Test account"
```

Delete a user:

```powershell
Remove-LocalUser -Name testuser
```

## 5. Listing Local Groups

### CMD

```cmd
net localgroup
net localgroup Administrators
net localgroup Users
```

| Command | Description |
|---|---|
| `net localgroup` | List local groups |
| `net localgroup GROUP` | Display group members |

### PowerShell

```powershell
Get-LocalGroup
Get-LocalGroup -Name Administrators
Get-LocalGroupMember -Group Administrators
```

List members of a specific group:

```powershell
Get-LocalGroupMember -Group "Remote Desktop Users"
```

## 6. Adding and Removing Group Members

### CMD

Add a user to a group:

```cmd
net localgroup Administrators testuser /add
```

Remove a user:

```cmd
net localgroup Administrators testuser /delete
```

### PowerShell

Add a user:

```powershell
Add-LocalGroupMember -Group Administrators -Member testuser
```

Remove a user:

```powershell
Remove-LocalGroupMember -Group Administrators -Member testuser
```

**Important:** Adding a user to the local Administrators group grants significant privileges. Only perform this when explicitly required and authorized.

## 7. Password Management

### CMD

Change a user's password interactively:

```cmd
net user testuser *
```

Display account information:

```cmd
net user testuser
```

### PowerShell

Set a new password:

```powershell
$password = Read-Host "Enter new password" -AsSecureString

Set-LocalUser -Name testuser -Password $password
```

## 8. Domain Account Information

On domain-joined systems, some commands can retrieve information about domain accounts.

### CMD

```cmd
net user /domain
net user USERNAME /domain
whoami /fqdn
whoami /groups
```

### PowerShell

```powershell
$env:USERDOMAIN
$env:USERDNSDOMAIN
whoami /all
```

If the Active Directory PowerShell module is available:

```powershell
Get-ADUser -Filter *
Get-ADUser -Identity USERNAME -Properties *
Get-ADGroup -Filter *
Get-ADGroupMember -Identity "Domain Admins"
```

**Note:** Active Directory cmdlets require the appropriate module and permissions. They are not the same as the local account cmdlets.

## 9. User Privileges and Security Investigation

Useful commands during Windows administration and authorized security assessments:

```cmd
whoami /all
net user
net localgroup Administrators
```

PowerShell:

```powershell
Get-LocalUser
Get-LocalGroupMember -Group Administrators
whoami /priv
whoami /groups
```

Things to investigate:

- Current username and SID.
- Local group memberships.
- Domain group memberships.
- Enabled and disabled accounts.
- Administrative privileges.
- Accounts with unusual configurations.
- Last logon information, where available.

**Security note:** Group membership and privileges should be interpreted in context. Membership alone does not always mean a user has unrestricted access to every resource.

## Quick Reference

| Goal | CMD | PowerShell |
|---|---|---|
| Current user | `whoami` | `$env:USERNAME` |
| Current user SID | `whoami /user` | `whoami /user` |
| User privileges | `whoami /priv` | `whoami /priv` |
| Group memberships | `whoami /groups` | `whoami /groups` |
| List local users | `net user` | `Get-LocalUser` |
| Display user | `net user USER` | `Get-LocalUser -Name USER` |
| Create user | `net user USER * /add` | `New-LocalUser` |
| Disable user | `net user USER /active:no` | `Disable-LocalUser USER` |
| Enable user | `net user USER /active:yes` | `Enable-LocalUser USER` |
| Delete user | `net user USER /delete` | `Remove-LocalUser USER` |
| List groups | `net localgroup` | `Get-LocalGroup` |
| List group members | `net localgroup GROUP` | `Get-LocalGroupMember GROUP` |
| Add group member | `net localgroup GROUP USER /add` | `Add-LocalGroupMember` |
| Remove group member | `net localgroup GROUP USER /delete` | `Remove-LocalGroupMember` |

## References

- [Microsoft Learn - net user](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-user)
- [Microsoft Learn - net localgroup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-localgroup)
- [Microsoft Learn - LocalAccounts Module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/)
- [Microsoft Learn - ActiveDirectory Module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
