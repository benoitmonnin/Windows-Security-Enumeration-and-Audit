# Windows Security Enumeration and Audit

Hands-on Windows security assessment in an authorized Jedha training environment. The project combines a six-challenge Windows Basics CTF with a read-only SMB configuration review.

**Status:** All six CTF flags successfully discovered and validated by the Jedha training platform (6/6 — 100%). Additional read-only SMB security configuration audit completed. No security configuration changes were performed.

![Lab architecture](docs/architecture.svg)

## Objectives

- Enumerate Windows identity, system directories, local accounts, groups and shares.
- Compare filtered and elevated administrator access tokens using UAC.
- Analyze NTFS ACLs, inheritance and SDDL.
- Review SMB share permissions, protocol versions, signing and encryption policy.
- Record evidence and propose proportionate hardening measures.

## Environment and scope

Personal Windows workstation → RDP → isolated Jedha Windows VM. All inspection commands ran inside the authorized lab. The exact OS build, network exposure and live SMB negotiation were not verified. Flags, lab network identifiers and machine-specific SID data are masked in published evidence. This is a training assessment, not a penetration test of a production system.

## Methodology and results

| Phase | Commands | Observed outcome | Evidence |
|---|---|---|---|
| Remote access | RDP | Certificate trust warning; session established | [00](evidence/00-rdp-certificate-warning.png), [01](evidence/01-rdp-connection-success.png) |
| Host identification | `hostname`, `whoami`, `Get-Location` | Host flag located; current account identified | [02](evidence/02-system-enumeration.png) |
| Filesystem | `dir *.txt`, `cat flag.txt` | File located in SysWOW64 and read | [04](evidence/04-critical-system-directory.png) |
| Local users | `net user alice` | Flag in account comment; standard user membership | [05](evidence/05-local-user-enumeration.png) |
| Local groups | `net localgroup` | Custom group flag located | [06](evidence/06-local-group-enumeration.png) |
| Access control | `whoami /groups`, `icacls`, `Get-Acl` | Non-elevated read denied; elevated read granted; protected ACL | [03](evidence/03-user-security-context.png), [07](evidence/07-protected-file-access-denied.png), [08](evidence/08-ntfs-access-control.png), [09](evidence/09-elevated-powershell.png), [10](evidence/10-protected-file-access-granted.png) |
| SMB enumeration | `net share`, `Get-SmbShare` | Three default shares and one custom share | [11](evidence/11-smb-share-enumeration.png) |
| SMB audit | `Get-SmbShareAccess`, `icacls`, `Get-SmbServerConfiguration` | Broad permissions; signing and global encryption not required; SMBv1 disabled | [12](evidence/12-smb-security-audit.png) |

## Key security findings

| ID | Observation | Preliminary priority |
|---|---|---|
| SMB-01 | Everyone: Full at share level; Authenticated Users: Modify on directory | High, conditional |
| SMB-02 | Server does not require SMB signing | Medium, conditional |
| SMB-03 | Global SMB encryption disabled; per-share policy unverified | Review |
| CTRL-01 | SMBv1 disabled | Positive |
| CTRL-02 | UAC and protected file ACL enforced in the tested context | Positive |

Risk priorities are illustrative, not CVSS scores. No remote write, relay, interception or exploitation test was performed. See the [security assessment](docs/security-assessment.md).

## Technical takeaway

The same local administrator account used a filtered medium-integrity token and an elevated high-integrity token. The protected file was readable only in the tested elevated session, without changing its ACL. This demonstrates the distinction between account membership and effective process privileges.

## Documentation

- [Security assessment and recommendations](docs/security-assessment.md)
- [PowerShell command reference](docs/powershell-command-reference.md)
- [Windows vs Linux comparison](docs/windows-vs-linux.md)
- [Evidence inventory](docs/evidence-checklist.md)

## Ethics

All work was performed in an authorized educational lab. No credentials or flag answers are intentionally published. Recommendations are proposed, not implemented. Review evidence before public release.
