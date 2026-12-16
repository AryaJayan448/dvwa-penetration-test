# Web Application Penetration Test: DVWA 1.0.7

A black-box penetration test of a deliberately vulnerable web application (DVWA 1.0.7) in an isolated VirtualBox lab, written up as a professional assessment report: findings, risk ratings and remediation.

> MSc Cybersecurity, Dublin Business School. Module: Penetration Testing & Business Continuity Management (2025).
> Team project with **Madhu Balakrishnan Bashyam**.

---

## Scope

| Item | Detail |
|---|---|
| Target | DVWA 1.0.7 (intentionally vulnerable), isolated VirtualBox network |
| Approach | Black box, without the application's default admin credentials |
| Attacker platform | Kali Linux |
| Deliverable | Pentest report with risk assessment and remediation plan |

## Methodology

1. **Reconnaissance:** host discovery and network mapping
2. **Enumeration:** port scanning and service/version detection (Nmap)
3. **Vulnerability discovery:** web server scanning (Nikto)
4. **Manual verification:** confirming each finding and assessing its real impact
5. **Reporting:** evidence collection, risk rating and remediation

## Findings

| # | Finding | Type | Severity |
|---|---|---|---|
| 1 | phpMyAdmin reachable without authentication, exposing the user table and weak (MD5) password hashes | External | **Critical** |
| 2 | Apache `/server-status`, `/server-info` and `.svn` metadata publicly exposed, revealing outdated versions (Apache 2.2.14, PHP 5.3.1, OpenSSL 0.9.8l) | External | **High** |
| 3 | SQL injection in the user ID lookup | Internal (authenticated) | **High** |
| 4 | OS command injection in the ping utility | Internal (authenticated) | **Critical** |

### Risk matrix

| Finding | Likelihood | Impact | Overall |
|---|---|---|---|
| Unauthenticated phpMyAdmin | High | Critical | Critical |
| Exposed server configuration | High | High | High |
| SQL injection | Medium | High | High |
| Command injection | Medium | Critical | Critical |

**Attack chain:** the external findings gave a foothold into the authenticated area, where the injection flaws allowed data access and command execution on the host. This shows how low-effort misconfigurations can escalate to full compromise.

## Remediation summary

- **Admin interfaces:** put phpMyAdmin behind authentication and IP allow-listing, move it off the default path, and use least-privilege DB accounts.
- **Information disclosure:** restrict `server-status`/`server-info` to localhost, remove `.svn` directories from the web root, deny VCS paths and disable directory listing.
- **Patching:** upgrade Apache, PHP and OpenSSL to supported versions.
- **SQL injection:** use parameterized queries/prepared statements, validate input, and add WAF rules.
- **Command injection:** validate input strictly (e.g. `filter_var(..., FILTER_VALIDATE_IP)`), avoid shell calls, use `escapeshellarg()` where unavoidable, and run the service with least privilege.
- **Authentication:** replace MD5 with bcrypt/Argon2, enforce password policy and lockout, and add MFA for admins.
- **Monitoring:** centralized logging, alerting and regular re-testing.

Full write-up: [`report/findings.md`](report/findings.md)

## Evidence

| | |
|---|---|
| ![Nmap](screenshots/01-nmap-port-scan.png) | ![Service versions](screenshots/02-nmap-service-versions.png) |
| Port scan | Service and version detection |
| ![Nikto](screenshots/03-nikto-scan.png) | ![Server info](screenshots/06-server-info-status-exposed.png) |
| Nikto scan | Exposed server-info/status |
| ![SQLi](screenshots/08-sql-injection.png) | ![Command injection](screenshots/10-command-injection-ls.png) |
| SQL injection confirmed | Command injection confirmed |

## Tools

`Nmap` · `Nikto` · `John the Ripper` · `Hydra` · `cURL` · `Kali Linux` · `VirtualBox`

## Skills demonstrated

Black-box web testing · OWASP Top 10 (A01, A03, A05, A06, A07) · vulnerability validation · risk rating · writing remediation guidance for developers and sysadmins · technical reporting

---

> ⚠️ **Disclaimer:** all testing was done on an intentionally vulnerable application in an isolated lab for academic purposes. Do not test systems you do not own or have written permission to assess.
