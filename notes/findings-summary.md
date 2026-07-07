# Findings Summary

## Live Hosts Discovered

| IP Address | Host Type | Role | Discovery Method |
|---|---|---|---|
| 10.10.10.5 | Kali Linux | Scanner | Local interface validation |
| 10.10.10.4 | Windows | Target | Nmap host discovery |
| 10.10.10.6 | Linux | Target | Nmap host discovery |

---

## Windows Target Findings

| Port | Service | Description | Risk Note |
|---|---|---|---|
| 135 | MSRPC | Microsoft RPC service | Common Windows management service |
| 139 | NetBIOS | Windows file/printer sharing | Should be restricted to trusted networks |
| 445 | SMB | Windows file sharing | Requires SMB hardening and credentialed vulnerability scanning |
| 3389 | RDP | Remote Desktop | Should be restricted and protected with VPN/MFA |

---

## Linux Target Findings

| Port | Service | Description | Risk Note |
|---|---|---|---|
| 21 | FTP | File transfer service | Cleartext protocol; review anonymous access |
| 22 | SSH | Remote administration | Validate strong authentication and patch level |
| 23 | Telnet | Remote access | Insecure cleartext protocol |
| 80 | HTTP | Web service | Requires web service review and vulnerability scanning |
| 139 | NetBIOS | File sharing | Should be limited to trusted networks |
| 445 | SMB | File sharing | Requires SMB configuration review |
| 3306 | MySQL | Database service | Should not be exposed unnecessarily |

---

## Attack Surface Summary

The Windows target exposed common Windows management and file-sharing services. These services should be reviewed during future authenticated vulnerability scanning.

The Linux target exposed multiple network services, including remote access, web, file transfer, and database services. Several of these services may present risk if exposed outside a trusted network.

## Recommended Next Steps

1. Perform authenticated vulnerability scanning with Nessus.
2. Prioritize findings based on severity, exploitability, and asset criticality.
3. Create remediation tickets.
4. Rescan after remediation to validate closure.
