# PowerShell command reference

Run in the authorized lab only. Commands below are read-only except starting or closing a process and changing the working directory. Flag-bearing strings are omitted.

| Command | Purpose |
|---|---|
| `hostname` | Computer name |
| `whoami` | Current identity |
| `whoami /groups` | Token group membership and integrity SID |
| `Get-Location` / `pwd` | Current directory |
| `Clear-Host` / `clear` | Clear display |
| `cd C:\Windows\SysWOW64` | Navigate to 32-bit compatibility binaries on 64-bit Windows |
| `dir *.txt` | Filter text files |
| `Get-Content flag.txt` | Read a file |
| `net user alice` | Local account properties |
| `net localgroup` | List local groups |
| `net localgroup Users` | Inspect group membership |
| `icacls C:\SecretFiles` | Directory ACL |
| `Start-Process powershell.exe -Verb RunAs` | Request legitimate UAC elevation |
| `icacls admin_only_flag.txt` | File ACL |
| `Get-Acl admin_only_flag.txt \| Format-List` | Security descriptor summary |
| `(Get-Acl admin_only_flag.txt).AreAccessRulesProtected` | Check inheritance protection |
| `net share` | Enumerate local shares |
| `Get-SmbShare` | Native SMB share inventory |
| `Get-SmbShareAccess -Name '<LAB_SHARE>'` | Inspect share ACL (replace placeholder) |
| `icacls C:\FlagShare` | Shared directory ACL |
| `Get-SmbServerConfiguration` | Inspect SMB server policy |

Suggested follow-up (not evidenced): `Get-SmbShare \| Format-Table Name, Path, EncryptData, Special -AutoSize`.
