# Configuration security assessment

Scope: local Windows VM and observed SMB configuration, read-only inspection except legitimate UAC process elevation. No production exposure or exploitability assessment.

## SMB-01 — Broad access permissions (High, conditional)

Evidence 12: share ACL grants Everyone Full; the directory ACL grants Authenticated Users Modify, Users Read and Execute, Administrators and SYSTEM Full Control. The inherited entries include an inherit-only rule for child objects. Network access is constrained by both share and NTFS ACLs, authentication, and object-specific rules. Potential unauthorized changes or deletion if the share is intended to be restricted. Remote access and write permissions were not tested.

Recommendation: define authorized roles, restrict share and NTFS ACLs, review child inheritance, and validate access with representative accounts. Avoid making changes before confirming business requirements.

## SMB-02 — Signing not required (Medium, conditional)

Evidence 12: RequireSecuritySignature=False. EnableSecuritySignature=False is a legacy setting ignored by SMB 2/3. Signing may still be negotiated if the client requires it. Lack of enforcement can increase relay or tampering risk under relevant conditions. No actual unsigned session was observed.

Recommendation: require signing where compatible; validate client/server policy and negotiated sessions.

## SMB-03 — Global encryption not enforced (Review)

Evidence 12: EncryptData=False on server configuration. Share-specific encryption and negotiated encryption were not checked. Sensitive data may require stronger transport protection.

Recommendation: assess data classification and require SMB encryption for sensitive shares where supported; verify per-share configuration and live sessions.

## Positive controls

- SMBv1 disabled; SMB2/3 enabled (configuration evidence, not dialect negotiation).
- UAC: Administrators SID deny-only in medium-integrity token, enabled in high-integrity token after elevation.
- Protected file DACL: Administrators Full Control, owner Administrators, inheritance protected. Non-elevated read and ACL inspection denied; elevated read succeeded. This does not establish protection against all privileged identities or all possible operations.

## RDP trust observation

The client displayed an untrusted certificate warning. This is common in labs but the certificate chain was not independently validated. In production, use trusted certificates and verify remote identity. The certificate also exposed a machine name.

## Limitations

No OS build verification, no network reachability testing for SMB, no remote access or modification test, no per-share encryption check, no remediation, no retest. Severity depends on network exposure, authentication, business requirements and data sensitivity. Platform flag submission acceptance was not independently verified.
