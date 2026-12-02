# Windows vs Linux: command comparison

| Task | Windows PowerShell | Linux |
|---|---|---|
| Identity | `whoami` | `whoami` |
| Hostname | `hostname` | `hostname` |
| Current directory | `Get-Location` | `pwd` |
| List files | `Get-ChildItem` | `ls` |
| Read file | `Get-Content` | `cat` |
| Account enumeration | `net user` | `getent passwd` (includes NSS sources) |
| Group enumeration | `net localgroup` | `getent group` |
| Token/group context | `whoami /groups` | `id` |
| ACL inspection | `icacls`, `Get-Acl` | `getfacl` |
| Elevation | Run as administrator / UAC | `sudo` (policy dependent) |
| SMB share inventory | `Get-SmbShare` | `smbclient -L localhost` (if Samba configured) |

These are functional comparisons, not identical security models. Windows uses SIDs and access tokens; Linux uses UIDs/GIDs, capabilities and filesystem permissions/ACLs. PowerShell aliases may resemble Linux commands but have different semantics and parameters.
