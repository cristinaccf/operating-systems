# Windows Variables Cheat Sheet

A practical reference for working with environment variables and shell variables in Windows using **CMD** and **PowerShell**.

## 1. Environment Variables

Environment variables store information about the system, user, or current environment. They are commonly used to reference paths, configuration values, and system directories.

### CMD

| Command | Description |
|---|---|
| `echo %PATH%` | Display the PATH variable |
| `echo %USERNAME%` | Display the current username |
| `echo %USERPROFILE%` | Display the user profile directory |
| `echo %COMPUTERNAME%` | Display the computer name |
| `echo %TEMP%` | Display the temporary directory |
| `set` | List all environment variables |
| `set VARIABLE` | Display variables starting with a specific name |

### PowerShell

| Command | Description |
|---|---|
| `$env:PATH` | Display the PATH variable |
| `$env:USERNAME` | Display the current username |
| `$env:USERPROFILE` | Display the user profile directory |
| `$env:COMPUTERNAME` | Display the computer name |
| `$env:TEMP` | Display the temporary directory |
| `Get-ChildItem Env:` | List all environment variables |
| `Get-Item Env:PATH` | Display a specific environment variable |

## 2. Common Windows Environment Variables

| Variable | Description |
|---|---|
| `%PATH%` | Directories searched for executable files |
| `%PATHEXT%` | File extensions treated as executable |
| `%USERNAME%` | Current username |
| `%USERDOMAIN%` | User's domain |
| `%USERPROFILE%` | Current user's profile directory |
| `%HOMEDRIVE%` | Drive containing the user profile |
| `%HOMEPATH%` | Path to the user profile |
| `%COMPUTERNAME%` | Computer name |
| `%SYSTEMROOT%` | Windows installation directory |
| `%WINDIR%` | Windows directory |
| `%TEMP%` / `%TMP%` | Temporary files directory |
| `%APPDATA%` | Roaming application data |
| `%LOCALAPPDATA%` | Local application data |
| `%PROGRAMFILES%` | Program Files directory |
| `%PROGRAMFILES(X86)%` | 32-bit Program Files directory |
| `%PUBLIC%` | Public user profile directory |
| `%ALLUSERSPROFILE%` | Shared application data directory |

**Examples:**

```cmd
echo %SYSTEMROOT%
echo %APPDATA%
echo %PATH%
```

```powershell
$env:SYSTEMROOT
$env:APPDATA
$env:PATH
```

## 3. Creating and Modifying Variables

### CMD

```cmd
:: Create a variable
set MYVAR=Hello

:: Display its value
echo %MYVAR%

:: Modify a variable
set MYVAR=NewValue

:: Remove a variable
set MYVAR=

:: Create a variable for the current session
set TEMP_VAR=Test

:: Create a persistent user environment variable
setx MYVAR "Hello"
```

**Important:**
- `set` modifies variables only in the current CMD process and its child processes.
- `setx` saves a variable persistently for future command sessions.
- Changes made with `setx` do not update the current CMD session.
- Avoid using `setx` to rewrite the entire PATH variable, as it can truncate or damage it.

### PowerShell

```powershell
# Create a session variable
$MyVar = "Hello"

# Display its value
$MyVar

# Modify a variable
$MyVar = "NewValue"

# Remove a variable
Remove-Variable MyVar

# Create an environment variable for the current process
$env:MYVAR = "Hello"

# Remove an environment variable
Remove-Item Env:MYVAR

# Create a persistent user environment variable
[Environment]::SetEnvironmentVariable("MYVAR", "Hello", "User")

# Create a persistent system environment variable
[Environment]::SetEnvironmentVariable("MYVAR", "Hello", "Machine")
```

**Environment variable scopes:**

| Scope | Description |
|---|---|
| `Process` | Current process only |
| `User` | Current Windows user, persistent |
| `Machine` | All users, persistent; generally requires administrator privileges |

Example:

```powershell
# Read a persistent user variable
[Environment]::GetEnvironmentVariable("MYVAR", "User")

# Remove a persistent user variable
[Environment]::SetEnvironmentVariable("MYVAR", $null, "User")
```

## 4. PATH Variable

The `PATH` variable contains a list of directories where Windows searches for executable files.

### CMD

```cmd
:: Display PATH
echo %PATH%

:: Add a directory temporarily
set PATH=%PATH%;C:\Tools

:: Search for an executable
where.exe nmap
```

### PowerShell

```powershell
# Display PATH
$env:PATH

# Split PATH into individual directories
$env:PATH -split ';'

# Add a directory temporarily
$env:PATH += ";C:\Tools"

# Search for an executable
Get-Command nmap

# Find an executable using where.exe
where.exe nmap
```

**Note:** Changes made directly to PATH using `set` or `$env:PATH` affect only the current process and its child processes.

## 5. Variables in Scripts

### CMD Batch Files (.bat / .cmd)

```cmd
@echo off

set USER=admin
set DIRECTORY=C:\Users\%USER%

echo Current user: %USER%
echo Directory: %DIRECTORY%
```

**Variable syntax:**

| Syntax | Description |
|---|---|
| `%VAR%` | Access a variable |
| `set VAR=value` | Assign a variable |
| `set VAR=` | Remove a variable |
| `%%A` | Loop variable inside a batch file |
| `%A` | Loop variable directly in CMD |

### PowerShell Scripts (.ps1)

```powershell
# Assign variables
$user = "admin"
$directory = "C:\Users\$user"

# Display values
Write-Output "Current user: $user"
Write-Output "Directory: $directory"
```

**Variable syntax:**

| Syntax | Description |
|---|---|
| `$var` | Access a variable |
| `$var = "value"` | Assign a variable |
| `Remove-Variable var` | Remove a variable |
| `$env:VAR` | Access an environment variable |
| `${var}` | Explicit variable name delimitation |

## 6. Useful Commands

| CMD | PowerShell | Description |
|---|---|---|
| `set` | `Get-ChildItem Env:` | List environment variables |
| `echo %VAR%` | `$env:VAR` | Display a variable |
| `set VAR=value` | `$env:VAR = "value"` | Set a temporary environment variable |
| `set VAR=` | `Remove-Item Env:VAR` | Remove an environment variable |
| `where.exe program` | `Get-Command program` | Locate a command or executable |

## 7. Quick Reference

```cmd
:: CMD
set
echo %USERNAME%
echo %USERPROFILE%
echo %PATH%
set MYVAR=Hello
set MYVAR=
where.exe notepad
```

```powershell
# PowerShell
Get-ChildItem Env:
$env:USERNAME
$env:USERPROFILE
$env:PATH
$env:MYVAR = "Hello"
Remove-Item Env:MYVAR
Get-Command notepad
```

## References

- [Microsoft Learn - Environment Variables](https://learn.microsoft.com/en-us/windows/deployment/usmt/usmt-recognized-environment-variables)
- [Microsoft Learn - PowerShell Environment Provider](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_provider)
- [Microsoft Learn - Environment.SetEnvironmentVariable](https://learn.microsoft.com/en-us/dotnet/api/system.environment.setenvironmentvariable)
