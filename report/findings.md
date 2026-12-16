# Detailed Findings: DVWA 1.0.7 Penetration Test

## 1. Executive summary
A black-box test of DVWA 1.0.7 found four high-risk issues: two reachable externally without credentials and two in the authenticated area. Together they allow credential theft, data exfiltration and command execution on the server. Immediate remediation is recommended.

## 2. Findings

### F1: Unauthenticated phpMyAdmin access (Critical, external)
- **Discovery:** Nmap showed web services on the target. Nikto flagged an exposed `/phpmyadmin/` path.
- **Issue:** The database admin console was reachable without authentication, exposing the application's user table. Passwords were stored as unsalted MD5 hashes, which were trivially recoverable.
- **Impact:** Full read/write access to the database, credential theft, and a path to application login and further compromise.
- **Remediation:**
  - Require authentication (e.g. Apache `AuthType Basic` + `Require valid-user`) and restrict by source IP.
  - Move the console off the default URL, or remove it from production.
  - Use least-privilege database accounts and MFA for admin access.
  - Store passwords with bcrypt/Argon2.

### F2: Exposed server configuration and VCS metadata (High, external)
- **Discovery:** Nikto reported `/server-status` and `/server-info`. `.svn/entries` was also reachable.
- **Issue:** Full Apache configuration, module list, file paths, live request data and repository metadata were publicly readable. Versions shown were end-of-life: Apache 2.2.14, OpenSSL 0.9.8l and PHP 5.3.1.
- **Impact:** Gives an attacker an exact map of the software stack and filesystem, which enables targeted exploits.
- **Remediation:**
  - `<Location "/server-info|/server-status"> Require local </Location>`
  - Remove `.svn` directories from the web root and deny `\.svn` paths with `DirectoryMatch`.
  - Set `Options -Indexes`.
  - Upgrade Apache, PHP and OpenSSL to supported releases.

### F3: SQL injection (High, internal/authenticated)
- **Issue:** The user ID parameter was concatenated into a SQL query, so crafted input changed the query logic and returned every user record.
- **Impact:** Unauthorized data access, possible modification of records, and a route to deeper database compromise.
- **Remediation:** Use prepared statements (`$mysqli->prepare(... WHERE user_id = ?)` + `bind_param`), validate input types, use least-privilege DB users, add WAF rules and DB activity monitoring, and review query construction in code reviews.

### F4: OS command injection (Critical, internal/authenticated)
- **Issue:** The "ping" feature passed user input to a shell without sanitization, so chained commands ran as the web server user.
- **Impact:** Arbitrary command execution, file access, system enumeration, possible persistence, and pivoting into the internal network.
- **Remediation:**
  - Validate strictly, e.g. `filter_var($ip, FILTER_VALIDATE_IP)`.
  - Avoid shell calls and use language-native functions. If a shell is unavoidable, use an absolute path plus `escapeshellarg()`.
  - Allow-list the commands that may run.
  - Run the web service under a dedicated low-privilege account.

## 3. Risk assessment
| Finding | Likelihood | Impact | Overall |
|---|---|---|---|
| F1 Unauthenticated phpMyAdmin | High | Critical | **Critical** |
| F2 Exposed configuration | High | High | **High** |
| F3 SQL injection | Medium | High | **High** |
| F4 Command injection | Medium | Critical | **Critical** |

## 4. Strategic recommendations
- **Application:** input validation, output encoding, parameterized queries, and secure session cookies.
- **Server:** patch management, remove unused modules and services, lock down admin interfaces.
- **Identity:** strong password policy and hashing, account lockout, MFA, and periodic access reviews.
- **Network:** WAF, segmentation, IDS/IPS, firewall rules, and rate limiting.
- **Monitoring and IR:** centralized logging, alerting, an incident response plan, and scheduled re-testing.

## 5. Conclusion
Small configuration mistakes (an exposed admin console and leftover debug/status pages) gave the initial foothold, and insecure coding then turned it into server compromise. Fixing both the configuration and the code is needed. Neither alone is enough.
