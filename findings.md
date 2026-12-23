# Security Findings - Metasploitable2 Assessment

## 1. Assessment Overview

| Category | Details |
| -- | -- |
Project | Linux Security Assessment and Hardening Lab
Analyst Machine | Kali Linux (192.168.56.101)
Target Machine | Metasploitable2 (192.168.56.104)
Virtualization | Oracle VirtualBox
Network Configuration | Host-only Network
Assessment Type | Controlled Educational Security Assessment

## 2. Scope and Methodology

This assessment focuses on evaluating the security configuration of a Metasploitable2 Linux system within an isolated VirtualBox Lab.

The assessment covers the following areas:
- Network service exposure and enumeration
- Linux file permissions and access controls
- Authentication and password security
- Software versions and potential outdated components
- Service configurations and privilege separation
- Security hardening and monitoring

The assessment uses network scanning, Linux configuration inspection, service enumeration, and security configuration analysis.

All testing is limited to the authorized local lab.

Detailed commands and their purposes are documented in commands-used.md.

Recommended security improvements and remediation guidance are documented in hardening-recommendations.md.

## 3. Security  Findings

### Finding F-01 — Telnet Service Exposure

**Observation:** Nmap service-version detection identified `Linux telnetd` listening on TCP port 23 on the target machine.

Local inspection of `/etc/inetd.conf` on Metasploitable2 identified an uncommented Telnet service entry invoking `/usr/sbin/in.telnetd` through `/usr/sbin/tcpd`.

The Nmap observation supports that Telnet is exposed on TCP port 23. No Telnet authentication attempt or credential interception was performed.

**Severity:** Medium — Telnet exposes unencrypted communication within the isolated Host-Only network. The potential impact would increase if the service were reachable from less-trusted networks.

**Evidence Confidence:** High — Nmap identified the Telnet service on TCP port 23, local inspection confirmed an enabled Telnet configuration entry, and subsequent socket inspection confirmed a listener on port 23.

**Assessment Limitations:** No Telnet authentication attempt, packet interception, or credential disclosure was performed. Network access restrictions beyond the documented lab configuration were not comprehensively assessed. 

**Potential Impact:** 
- Credentials may be exposed to network interception.
- Remote administrative sessions may be vulnerable to eavesdropping.
- Sensitive information transmitted through Telnet may be disclosed.

**Recommendation:**
- Disable Telnet if it is not required.
- Use SSH for secure remote administration.
- Restrict remote access to authorized systems.

**Evidence Required:**
- Original Nmap scan output showing TCP port 23
- Service detection results confirming the Telnet service.

**Suggested Evidence:** 
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [Legacy Services Configuration](screenshots/legacy-services-configuration.png)
- [Listening Network Sockets Verification](screenshots/ss-listening-ports-verification.png)

**Verification Status:** Nmap confirmed TCP port 23 was open and identified the Telnet service. Local configuration inspection also identified an enabled Telnet entry in `/etc/inetd.conf`. No exploitation or remediation was performed. 

---

### Finding F-02 — Authentication and Password Policy

**Observation:**

The authentication security assessment of the Metasploitable2 target (`192.168.56.104`) identified default credential usage, legacy password-management configurations, and authentication settings requiring security review.

**Account Security and Administrative Authorization**

- AUTH-01: Successful authentication using the default credentials associated with the `msfadmin` account was previously confirmed within the authorized lab.
- The `msfadmin` account is a member of the administrative group and has unrestricted sudo authorization, as documented under Finding F-05.
- The `root` and `msfadmin` accounts have passwords set, with last recorded password changes on 18 May 2010 and 16 March 2010, respectively.
- Both accounts have a maximum password age of 99,999 days.

**PAM Authentication Configuration**

- AUTH-02: Inspection of `/etc/pam.d/common-auth` identified the active directive `auth requisite pam_unix.so nullok_secure`. The `nullok_secure` option represents a legacy conditional allowance for empty-password authentication associated with secure terminals. Its effective behavior was not independently tested.
- AUTH-03: Inspection of `/etc/securetty` identified 261 active terminal entries, including console, serial, virtual, pseudo-terminal, and legacy remote-access entries. Their presence does not independently establish that remote root authentication is permitted.
- AUTH-04: A targeted inspection of `/etc/shadow` returned no account names with empty password fields. Stored password hashes were not displayed or collected.
- No active `pam_tally` or `pam_faillock` directive was observed in the inspected common authentication configuration. Account-lockout controls elsewhere were not comprehensively assessed.

**SSH Authentication Configuration**

- AUTH-05: Inspection of `/etc/pam.d/sshd` confirmed that SSH includes the common PAM authentication, account, session, and password configurations. Inspection of `/etc/ssh/sshd_config` also identified `UsePAM yes`.
- AUTH-06: The SSH configuration contains `PermitRootLogin yes`, indicating that direct root authentication is permitted at the configuration level, subject to applicable authentication requirements.
- AUTH-07: The configuration contains `PermitEmptyPasswords no`, explicitly prohibiting empty-password authentication through the applicable SSH password authentication mechanism.
- The configuration also contains `PubkeyAuthentication yes` and `ChallengeResponseAuthentication no`.
- AUTH-08: No explicit `PasswordAuthentication` directive was identified by the targeted configuration inspection. The installed `sshd_config` manual documents its default value as `yes`. Password authentication is therefore expected to be enabled under the documented default, although effective runtime settings were not independently verified.

**Password Aging Configuration**

- AUTH-09: Inspection of `/etc/login.defs` identified the following password-aging defaults:

| Configuration Directive | Observed Value |
|-------------------------|----------------|
| PASS_MAX_DAYS | 99999 |
| PASS_MIN_DAYS | 0 |
| PASS_WARN_AGE | 7 |

The maximum password age effectively permits extended password validity. These settings represent account-management defaults and do not independently establish the effective password-aging policy of every existing account.

**Password Hashing and Quality Configuration**

Inspection of `/etc/pam.d/common-password` identified the following active directive:

`password requisite pam_unix.so nullok obscure md5`

- AUTH-10: The `md5` option configures legacy MD5-crypt password hashing for applicable password changes. The hashing algorithms used by existing stored passwords were not independently verified.
- AUTH-11: The `obscure` option enables basic password quality checks. The exact requirements and effective enforcement of these checks were not tested.
- AUTH-12: The alternative `pam_cracklib.so` directive is commented out. No explicit minimum password length or password history requirement was identified in the active password-management directive.

The `nullok` option permits changing an existing empty password. Its presence in the password-management configuration does not independently establish an empty-password authentication bypass.

**Severity:** High (Provisional) — Confirmed default credential usage associated with an account having unrestricted sudo authorization presents a significant authentication security concern. Exposed remote services and legacy authentication configurations may increase the potential likelihood and impact of unauthorized access.

The assessed likelihood is Medium and the potential impact is High. The isolated Host-Only lab limits network exposure. Unauthorized remote authentication and successful privilege escalation were not demonstrated.

**Evidence Confidence:** High — Account security information, administrative authorization, PAM configuration, secure terminal entries, empty-password field inspection, SSH configuration, documented SSH defaults, and password-management settings support the identified observations.

Confidence in the provisional risk classification remains Medium because effective runtime authentication behavior, unauthorized remote access, and exploitability were not comprehensively established.

**Assessment Limitations:**

- Actual password strength beyond the confirmed default credential usage was not assessed.
- Existing stored password-hash formats were not inspected.
- Effective behavior of the `nullok_secure` option was not independently tested.
- The secure terminal configuration does not independently establish remote root authentication.
- Effective runtime SSH authentication settings were not independently verified.
- Direct SSH root authentication and empty-password authentication bypass were not tested.
- Account-lockout behavior and authentication controls outside the inspected configurations were not comprehensively assessed.
- Actual password quality enforcement was not tested.
- No password guessing, unauthorized access, privilege escalation, or exploitation was performed.

**Potential Impact:**

- Default credentials may enable unauthorized access if the affected account is reachable through an applicable authentication service.
- Compromise of the `msfadmin` account could provide administrative access through its unrestricted sudo authorization.
- Permissive privileged-account authentication settings may increase the potential impact of credential compromise.
- Legacy password hashing may provide weaker resistance to offline password guessing if stored password hashes are exposed.
- Insufficient password quality controls may increase the likelihood of weak password selection.

**Recommendation:**

- Replace default credentials with strong, unique passwords.
- Review administrative group membership and restrict sudo authorization according to operational requirements.
- Disable direct SSH root authentication where operationally appropriate.
- Prefer securely configured SSH public-key authentication and restrict password-based authentication where feasible.
- Review legacy empty-password allowances and secure terminal configurations.
- Maintain restrictions against empty-password authentication.
- Adopt modern, supported password-hashing algorithms through migration to a maintained operating system.
- Enforce appropriate password quality requirements and review account-lockout or login rate-limiting protections.
- Establish password-aging requirements based on account security risks and operational needs.
- Disable unnecessary legacy remote-access services.  

**Evidence:**

Original assessment evidence:

- [Password Aging Policy](screenshots/password-aging-policy.png)
- [Password Policy Configuration](screenshots/password-policy-configuration.png)
- [Authentication Configuration](screenshots/authentication-configuration.png)

Supplementary authentication evidence:

- [Common PAM Authentication Configuration](screenshots/f02-common-auth.png)
- [Secure Terminal Configuration](scans/f02-securetty.txt)
- [Empty Password Field Check](screenshots/f02-empty-password-check.png)
- [SSH PAM Configuration](screenshots/f02-ssh-pam.png)
- [SSH Authentication Configuration](screenshots/f02-ssh-auth-config.png)
- [SSH Authentication Defaults](screenshots/f02-ssh-auth-defaults.png)
- [Password Aging Configuration Defaults](screenshots/f02-password-aging.png)
- [Password Hashing and Quality Configuration](screenshots/f02-password-quality.png)

Related assessment evidence:

- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [Sudo Privileges Verification](screenshots/sudo-privileges.png)
- [Sudo Policy Verification](screenshots/f05-sudo-policy.png)
- [Administrative Group Membership](screenshots/f05-admin-group.png)
- [Finding F-05 — Privilege Separation](#finding-f-05--privilege-separation)

**Verification Status:**

The supplementary authentication security investigation is complete within the defined assessment scope.

Default credential usage, administrative authorization, selected PAM configurations, secure terminal entries, empty-password field inspection, SSH configuration, documented SSH defaults, and password-management settings were assessed.

Seven supplementary screenshots and one text evidence file were collected. The integrity of the secure terminal configuration evidence was verified through SHA-256 comparisons following its transfer and repository upload.

The finding remains provisional because effective runtime authentication behavior, unauthorized remote access, and exploitability were not comprehensively established.

No remediation or post-remediation validation was performed.

---

### Finding F-03 — Excessive Network Service Exposure

**Observation:** Nmap identified 22 open TCP ports on the Metasploitable2 target (`192.168.56.104`). 

The detected services include FTP, SSH, Telnet, SMTP, SMB, remote login services, database services and web services.

Local service inspection confirmed that `xinetd` was running as root and listening on TCP ports 512, 513, and 514 at the time of inspection.

The `/etc/inetd.conf` configuration contained uncommented service entries for Telnet, TFTP, `rsh,rlogin,rexec`, and `ingreslock`.

The inspected `/etc/hosts.allow` and `/etc/hosts.deny` files contained no active access-control rules. Other access restrictions were not comprehensively assessed.

These observations provide additional evidence of legacy network service exposure. No exploitation or unauthorized access was attempted.

**Severity:** Medium — The target exposes numerous network services, including legacy remote-access protocols. These increase the potential attack surface within the isolated Host-Only network. Risk would increase if unnecessary services were accessible from less trusted networks.

**Evidence Confidence:** High — Nmap identified 22 open TCP ports, while local service and configuration inspections confirmed legacy service entries and listeners on TCP ports 512-514.

**Assessment Limitations:** The operational necessity of each service, effective network access restrictions, and exploitability of individual services were not comprehensively assessed. No exploitation or unauthorized access was attempted.

**Potential Impact:**
- Unnecessary services increase the system's attack surface.
- Exposed services may introduce additional security weaknesses.
- Poorly configured services may provide unauthorized access opportunities.

**Recommendation:**
- Review all exposed services and determine whether they are required.
- Disable services that are not required.
- Restrict access to necessary services through firewall rules.

**Evidence Required:**
- Nmap port scanning results.
- Service enumeration output identifying exposed ports and services.

**Suggested Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [Legacy Services Configuration](screenshots/legacy-services-configuration.png)
- [Listening Network Sockets Verification](screenshots/ss-listening-ports-verification.png)

**Verification Status:** Nmap identified 22 open TCP ports. Local process and listener inspection confirmed `xinetd` running as root and listening on TCP ports 512-514. The legacy service entries in `/etc/inetd.conf` were also verified. No exploitation or remediation was performed.

---

### Finding F-04 — Potentially Outdated Software 

**Observation:**

An Nmap service-version scan of the Metasploitable2 target(`192.168.56.104`) identified several older software versions.

Port | Service | Detected Version
|--|--|--|
|21/tcp | FTP | vsftpd 2.3.4|
|22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1|
|80/tcp | HTTP | Apache HTTP Server 2.2.8|
|2121/tcp |FTP | ProFTPD 1.3.1|
|3306/tcp | MySQL | MySQL 5.0.51a-3ubuntu5|
|5432/tcp | PostgreSQL | PostgreSQL 8.3.0-8.3.7(version range reported by Nmap)|

These results indicate potentially outdated components that require further investigation.

Nmap service-version detection alone does not establish that a component contains an exploitable vulnerability.

---

#### F-04.1 — Apache HTTP Server: Security Update Assessment 

**Operating System:** Ubuntu 8.04 LTS (Hardy)

**Affected Component:** `apache2-mpm-prefork`

**Installed Version:** `2.2.8-1ubuntu0.15`

**Security Fix Version:** `2.2.8-1ubuntu0.21`

**CVE:** CVE-2011-3192

**Ubuntu Security Advisory:** USN-1199-1

**Assessment:**

Local package inspection confirmed that `apache2-mpm-prefork` version `2.2.8-1ubuntu0.15` is installed on the Metasploitable2 target.

Ubuntu Security Notice USN-1199-1 identifies `2.2.8-1ubuntu0.21` as the corrected package version for Ubuntu 8.04.

The installed package predates the documented security update.

`CVE-2011-3192` concerns Apache HTTP Server's handling of overlapping HTTP byte-range requests. A remote attacker may cause excessive resource consumption, potentially resulting in denial of service.

The package comparison supports a finding of a missing documented security update. Exploitability has not been tested, and manually applied patches have not been ruled out.

**Supporting Evidence:**
- [Ubuntu Operating System Version](screenshots/ubuntu-version.png)
- [Apache Package Version Verification](screenshots/apache-package-versions.png)


#### F-04.2 — vsftpd 2.3.4: Binary Verification

**Service:** FTP (TCP port 21)

**Executable:** `/usr/sbin/vsftpd`

**Reported Version:** 2.3.4

**Package Manager Status:** `pn` — no installed vsftpd package recorded by dpkg.

**SHA-256:**

`01c115bd2b95eee4327f08066381121597891e5d9fba9475e1cdb2874aafa205`

**Relevant CVE:** CVE-2011-2523 (applicability unverified)

**Assessment:**

Nmap identified `vsftpd 2.3.4` listening on TCP port 21. Local inspection independently confirmed that `/usr/sbin/vsftpd` reports version 2.3.4.

The executable exists on the target system, but the Debian package manager does not report an installed vsftpd package. File inspection identified it as a stripped, 32-bit ELF executable.

The SHA-256 hash was collected to identify the exact executable examined.

`CVE-2011-2523` concerns a maliciously modified distribution of vsftpd 2.3.4. If this modification is present, unauthorized remote command execution may be possible.

The reported version alone does not establish that the backdoor is present. The executable has not been matched against a trusted reference binary, and no exploitation was performed.

**Supporting Evidence:**
- [vsftpd Binary Verification](screenshots/vsftpd-binary-verification.png)


#### F-04.3 — ProFTPD 1.3.1: Service and Configuration Verification

**Operating System:** Ubuntu 8.04 LTS (Hardy)

**Service:** FTP (TCP port 2121)

**Installed Package:** `proftpd` 

**Installed Version:** `1.3.1-6ubuntu1`

**Executable:** `/usr/sbin/proftpd`

**Executable Version:** 1.3.1

**Relevant CVE:** CVE-2010-4652 (applicability unconfirmed)

**Assessment:**

Nmap identified ProFTPD 1.3.1 on TCP port 2121. Local package and executable inspections independently confirmed the installed package version and executable version.

Process and network-listener inspection confirmed that the ProFTPD daemon (PID 4568 at the time of the initial inspection) was accepting connections on TCP port 2121.

The main configuration includes `/etc/proftpd/modules.conf`, which contains uncommented `LoadModule` directives for `mod_sql.c`, `mod_sql_mysql.c`, and `mod_sql_postgres.c`.

A configuration syntax test completed successfully when executed with privileges.

**Supplementary Verification:**

Compiled-in module inspection identified `mod_dso.c`, confirming support for dynamic module loading. The SQL  modules were not listed among the compiled-in modules.

Subsequent process inspection identified the ProFTPD daemon running under the `proftpd` user, with PID 4554 and parent PID 1 at the time of inspection.

Runtime memory mapping inspection identified the following shared libraries within the running ProFTPD process:

- `/usr/lib/proftpd/mod_sql.so`
- `/usr/lib/proftpd/mod_sql_mysql.so`
- `/usr/lib/proftpd/mod_sql_postgres.so`
- `/usr/lib/libmysqlclient.so.15.0.0`
- `/usr/lib/libpq.so.5.1`

These observations establish the runtime presence of the SQL modules and associated database client libraries.

Package ownership inspection confirmed that all three SQL module files are registered to the  `proftpd` package.

The installed package version was reconfirmed as `1.3.1-6ubuntu1`, with the package status reported as `install ok installed`.

A targeted configuration search did not identify uncommented SQL engine, authentication, database connection, query configuration, or authentication order directives matching the patterns tested within `/etc/proftpd/`.

The direct inclusion of  `/etc/proftpd/sql.conf` in the main configuration was also found to be commented out.

These observations do not conclusively establish that SQL functionality is disabled.

**Security Advisory Assessment:**

CVE-2010-4652 concerns a heap-based buffer overflow in the `sql_prepare_where()` function of ProFTPD's `mod_sql` module.

The vulnerability affects upstream ProFTPD versions before 1.3.3d when the relevant SQL functionality is enabled.

The installed upstream version predates the corrected upstream release.

The Ubuntu security tracker lists Ubuntu 8.04 LTS (Hardy) as end of life for this CVE and does not specify a corrected package version for that release.

The Debian security tracker documents a fix in version `1.3.1-17lenny6` for Debian Lenny. This demonstrates that security fixes may be backported without changing the upstream version. The Debian package version is not a directly applicable security-fix threshold for the installed Ubuntu package.

Inspection of the local Debian package changelog identified historical security fixes and SQL module modifications. However, no explicit reference to CVE-2010-4652 or its affected function was identified in the returned entries.

The absence of a matching changelog entry does not conclusively establish that the relevant security patch is absent.

**Potential Impact:**

If the installed package contains the affected code and the vulnerability prerequisites are satisfied, CVE-2010-4652 may result in:

- Denial of service affecting the FTP service.
- Potential arbitrary code execution within the affected process context.

Actual impact depends on patch applicability, effective SQL configuration, reachable functionality, and process privileges.

**Severity:** Medium (Provisional)

**Evidence Confidence:** Medium — Installed package and executable versions, service exposure, SQL module runtime presence, and package ownership were verified. However, security patch applicability and effective vulnerable functionality remain unconfirmed.

**Assessment Limitations:**

- The installed module binaries were not compared against trusted patched reference binaries.
- Package ownership does not independently establish binary integrity.
- Manually applied security patches have not been ruled out.
- Effective SQL authentication and database functionality were not conclusively established.
- CVE applicability and exploitability remain unconfirmed.
- No exploitation or remediation was performed.

**Supporting Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [ProFTPD Verification](screenshots/proftpd-verification.png)
- [ProFTPD Compiled-in Modules](screenshots/proftpd-compiled-modules.png)
- [ProFTPD Runtime Process Verification](screenshots/proftpd-runtime-process-verification.png)
- [SQL Module Runtime Verification](screenshots/proftpd-sql-module-runtime-verification.png)
- [SQL Module Package Ownership](screenshots/proftpd-sql-module-package-ownership.png)
- [ProFTPD Package Version Verification](screenshots/proftpd-package-version-verification.png)
- [Security Changelog Verification](screenshots/proftpd-security-changelog-verification.png)
- [SQL Configuration Verification](screenshots/proftpd-sql-configuration-verification.png)

**References:**

- [Ubuntu Security Tracker — CVE-2010-4652](https://ubuntu.com/security/CVE-2010-4652)
- [Debian Security Tracker — CVE-2010-4652](https://security-tracker.debian.org/tracker/CVE-2010-4652)
- [NVD — CVE-2010-4652](https://nvd.nist.gov/vuln/detail/CVE-2010-4652)

**Verification Status:**

Service exposure, installed package version, executable version, configuration syntax, SQL module runtime presence, and package ownership were verified.

The supplementary technical investigation was completed within the defined assessment scope.

The installed ProFTPD package is potentially affected by CVE-2010-4652. Security patch applicability, effective vulnerable functionality, and exploitability remain unconfirmed.

No exploitation or remediation was performed.


#### F-04.4 — MySQL 5.0: Security Update Assessment

**Service:** MySQL (TCP port 3306)

**Operating System:** Ubuntu 8.04 LTS (Hardy)

**Installed Package:** mysql-server-5.0

**Installed Version:** 5.0.51a-3ubuntu5

**Server Executable Version:** 5.0.51a-3ubuntu5

**Security Fix Version:** 5.0.51a-3ubuntu5.4

**Ubuntu Security Advisory:** USN-671-1

**Relevant CVEs:**
- CVE-2008-2079
- CVE-2008-3963
- CVE-2008-4097
- CVE-2008-4098

**Assessment:**

An Nmap service-version scan identified MySQL 5.0.51a on TCP port 3306.

Local package inspection confirmed that `mysql-server-5.0` version `5.0.51a-3ubuntu5` is installed on the Metasploitable2 target.

The MySQL server executable independently reported version `5.0.51a-3ubuntu5`.

Network-listener inspection confirmed that the MySQL daemon (PID 4253 at the time of inspection) was listening on `0.0.0.0:3306`, indicating that the service was bound to all available IPv4 interfaces.

Ubuntu Security Notice USN-671-1 identifies `5.0.51a-3ubuntu5.4` as the corrected MySQL server package version for Ubuntu 8.04.

The installed package predates this documented security update.

The advisory addresses multiple security issues involving MySQL table-file handling and improper processing of empty bit-string literals.

**Potential Impact:**

The documented vulnerabilities include:
- Possible bypass of certain database privilege checks by authenticated users through affected table-creation functionality.
- Potential denial of service resulting from improper handling of specially crafted SQL statements.

Actual exploitability depends on the affected functionality, user privileges, configuration, and applicable security fixes.

**Supporting Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [MySQL Version Verification](screenshots/mysql-version-verification.png)

**Verification Status:**
- The installed MySQL package version, server executable version, and listening service (verified).
- The installed package predates the security fix documented in USN-671-1. Manually applied patches and exploitability were not independently verified.
- No exploitation or remediation was performed.


#### F-04.5 — OpenSSH Security Update Assessment

**OpenSSH:** Security Update Assessment.

**Service:** OpenSSH (TCP port 22)

**Installed Package:** openssh-server

**Installed Version:** 1:4.7p1-8ubuntu1

**Executable Version:** OpenSSH_4.7p1 Debian-8ubuntu1

**Installed OpenSSL Library:** libssl0.9.8 version 0.9.8g-4ubuntu3.18

**OpenSSH Security Fix Version:** 1:4.7p1-8ubuntu1.1

**Relevant Security Advisories:**
- USN-612-1 — OpenSSL Security Update
- USN-612-2 — OpenSSH Security Update

**Relevant CVE:** CVE-2008-0166

**Assessment:**

Local package inspection confirmed that the installed OpenSSH server package version 1:4.7p1-8ubuntu1 predates the documented Ubuntu 8.04 security update 1:4.7p1-8ubuntu1.1.

The installed OpenSSL library package version 0.9.8g-4ubuntu3.18 is later than the initial security-fix version 0.9.8g-4ubuntu3.1.

CVE-2008-0166 concerns predictable cryptographic keys generated by affected OpenSSL implementations. Although the OpenSSL package is at a later revision, previously generated SSH keys may still require verification.

The `ssh-vulnkey` utility was not found in the command search path. Package inspection also returned no matching `openssh-blacklist` or `openssh-blacklist-extra` packages.

Consequently, the strength of existing SSH host and authentication keys could not be determined.

**Potential Impact:** If affected weak SSH keys are present, an attacker may be able to compromise SSH authentication or host identity verification.

**Supporting Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [OpenSSH and OpenSSL Package Verification](screenshots/openssh-openssl-package-verification.png)
- [OpenSSH Executable Version Verification](screenshots/openssh-executable-verification.png)
- [SSH Weak-Key Tool Availability Verification](screenshots/openssh-weak-key-tool-availability.png)

**Verification Status:** Package versions and advisory comparisons were completed. Weak-key presence, manually applied patches, and exploitability were not independently verified. No exploitation or remediation was performed. 


#### F-04.6 — PostgreSQL 8.3: Security Update Assessment

**Service:** PostgreSQL (TCP port 5432)

**Operating System:** Ubuntu 8.04 LTS (Hardy)

**Installed Package:** postgresql-8.3

**Installed Version:** 8.3.1-1

**Client Version:** 8.3.1

**Running Server Version:** 8.3.1

**Security Fix Version:** 8.3.7-0ubuntu8.04.1

**Ubuntu Security Advisory:** USN-753-1

**Relevant CVE:** CVE-2009-0922

**Assessment:**

Local package inspection confirmed PostgreSQL package version `8.3.1-1`. The `psql` executable reported version `8.3.1`, and a read-only SQL query independently confirmed that the running server reported `PostgreSQL 8.3.1`.

Network-listener inspection identified the PostgreSQL process listening on `0.0.0.0:5432` and `[::]:5432`, indicating wildcard IPv4 and IPv6 bindings.

Ubuntu Security Notice USN-753-1 identifies `8.3.7-0ubuntu8.04.1` as the security-fix package version for Ubuntu 8.04. The installed package predates that update.

CVE-2009-0922 concerns a potential denial of service condition involving PostgreSQL encoding conversion errors. The advisory describes an attack requiring authenticated access.

**Potential Impact:** An affected PostgreSQL service could experience denial of service if the vulnerability's prerequisites are satisfied.

**Supporting Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [PostgreSQL Package and Server Version Verification](screenshots/postgresql-version-verification.png)
- [PostgreSQL Listener Verification](screenshots/postgresql-listener-verification.png)

**Verification Status:** Installed package version, client version, running server version and listening service were verified. The package predates the documented Ubuntu security update. Manually applied patches and exploitability were not independently verified. No exploitation or remediation was performed.

**Overall Severity:** Medium (Provisional) — Several network facing software components have installed package versions that predate documented Ubuntu security updates. These potential weaknesses increase the system's attack surface, although exposure is limited to the isolated Host-Only lab. The severity may change following further verification of patch applicability, configuration, and exploitability.

**Evidence Confidence:** Medium — Local package and executable inspections, network service verification, and official security advisory comparisons support the identified software version gaps. However, the applicability of certain CVEs, including those associated with vsftpd and ProFTPD, remains unconfirmed.

**Assessment Limitations:** Exploitability was not independently tested. Manually applied security patches have not been ruled out. The vsftpd executable has not been compared against a trusted reference binary. ProFTPD SQL module runtime presence and package ownership were verified, but security patch applicability and effective vulnerable functionality remain unconfirmed. Existing SSH keys were not assessed for weakness. No exploitation or remediation was performed.

**Overall Potential Impact:**

- Unsupported or unpatched network-facing software may expose the system to known vulnerabilities, potentially resulting in denial of service, unauthorized access, or system compromise.
- The actual impact depends on the affected component, configuration and applicable security fixes.

**Recommendation:**
- Verify installed software versions and security patch levels.
- Compare package versions against vendor security advisories and relevant CVEs.
- Replace unnecessary legacy FTP services with supported alternatives, using SFTP where appropriate.
- Replace unsupported operating systems and services with supported alternatives.
- Apply available security updates in an appropriately maintained environment.
- Disable unnecessary network-facing services.

**Evidence Required:**
- Nmap service version detection results identifying exposed services and their reported versions (collected).
- Ubuntu operating system identification (verified; screenshot collected).
- Apache package inventory and advisory comparison (verified; screenshot collected).
- vsftpd executable version and SHA-256 fingerprint (verified; screenshot collected). Binary provenance and CVE applicability remain unverified.
- ProFTPD package version, executable version, configuration syntax, listening-port verification, compiled-in modules, SQL module runtime presence, package ownership, local security changelog, and targeted SQL configuration inspection (verified or inspected as applicable; supplementary screenshots collected). CVE applicability and security patch status remain unconfirmed. 
- MySQL package version, server executable version, listening-port verification, verified with screenshots; security-advisory comparison documented using official Ubuntu security notices.
- OpenSSH and OpenSSL package versions, executable version, verified with screenshots; security advisory comparison documented using official Ubuntu security notices. Existing SSH keys were not assessed for weakness.
- PostgreSQL package, running-server version, listening-port verification, verified with screenshots; security-advisory comparison documented using official Ubuntu security notices.
- Manual patch applicability and exploitability remain unverified for the relevant components.

**Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [Ubuntu Operating System Version](screenshots/ubuntu-version.png)
- [Apache Package Version Verification](screenshots/apache-package-versions.png)
- [vsftpd Binary Verification](screenshots/vsftpd-binary-verification.png)
- [ProFTPD Verification](screenshots/proftpd-verification.png)
- [MySQL Version Verification](screenshots/mysql-version-verification.png)
- [PostgreSQL Package and Server Version Verification](screenshots/postgresql-version-verification.png)
- [PostgreSQL Listener Verification](screenshots/postgresql-listener-verification.png)
- [OpenSSH and OpenSSL Package Verification](screenshots/openssh-openssl-package-verification.png)
- [OpenSSH Executable Version Verification](screenshots/openssh-executable-verification.png)
- [SSH Weak-Key Tool Availability Verification](screenshots/openssh-weak-key-tool-availability.png)

**References:**
- `https://ubuntu.com/security/notices/USN-1199-1`
- `https://ubuntu.com/security/CVE-2011-3192`
- `https://nvd.nist.gov/vuln/detail/CVE-2011-2523`
- `https://nvd.nist.gov/vuln/detail/CVE-2010-4652`
- `https://ubuntu.com/security/notices/USN-671-1`
- `https://ubuntu.com/security/notices/USN-612-1`
- `https://ubuntu.com/security/notices/USN-612-2`
- `https://ubuntu.com/security/notices/USN-753-1`
- `https://ubuntu.com/security/CVE-2010-4652`
- `https://security-tracker.debian.org/tracker/CVE-2010-4652`

**Overall Verification Status:** 

The Ubuntu 8.04 operating system release and installed Apache package versions were verified locally.

**Apache HTTP Server:** The installed `apache2-mpm-prefork` package version `2.2.8-1ubuntu0.15` predates the documented security fix `2.2.8-1ubuntu0.21` for CVE-2011-3192 in Ubuntu Security Notice USN-1199-1.

**vsftpd:** The executable reported version `2.3.4` and its SHA-256 fingerprint were verified. Applicability of CVE-2011-2523 remains unconfirmed because the executable has not been validated against a trusted reference binary.

**ProFTPD:** The installed package version `1.3.1-6ubuntu1` and executable version `1.3.1` and listening service on TCP port 2121 were verified. SQL module runtime presence and package ownership were confirmed. Targeted configuration inspection did not identify explicit SQL authentication or database connection directives matching the patterns tested. Security patch applicability and CVE-2010-4652 exploitability remain unconfirmed.

**MySQL:** The installed server package version `5.0.51a-3ubuntu5` predates the documented security fix `5.0.51a-3ubuntu5.4` in Ubuntu Security Notice USN-671-1. The running MySQL service was confirmed listening on TCP port 3306.

**PostgreSQL:** The installed package version `8.3.1-1`, TCP port 5432 listeners, and comparison against Ubuntu Security Notice USN-753-1 were verified. The installed package predates the documented security update.

**OpenSSH:**  OpenSSH package version 1:4.7p1-8ubuntu1 and OpenSSL library version 0.9.8g-4ubuntu3.18 were also verified and compared against Ubuntu Security Notice USN-612-1 and USN-612-2. The OpenSSH package predates the documented security update, while the OpenSSL package is later than the initial security fix. Existing SSH keys were not assessed for weakness. Exploitability and manually applied patches remain unverified.

---

### Finding F-05 — Privilege Separation 

**Observation:** 

The assessment identified several privilege-separation and least-privilege concerns on the Metasploitable2 target.

**Administrative Privileges**

- The `msfadmin` account has unrestricted sudo privileges, as confirmed by the output of  sudo -l.
- Inspection of /etc/sudoers identified the %admin ALL=(ALL) ALL authorization rule.
- The getent group admin output confirmed that msfadmin is explicitly listed as a member of the administrative group.

**Directory Permissions**

- The inspected system directories /etc, /bin, /sbin, /usr/bin, and /usr/sbin are owned by root:root with permissions of 755.
- The /root directory has permissions of 755, allowing non-root users to list and traverse the directory under the displayed permission bits. Access to individual files within the directory was not assessed.
- The /tmp and /var/tmp directories have permissions of 1777, with the sticky bit enabled.

**Privileged Executables**

- The SUID and SGID inventory identified 44 file paths representing 43 unique inodes on the root filesystem.
- Privileged executables included Nmap and legacy remote-access utilities such as netkit-rsh, netkit-rlogin, netkit-rcp.
- None of the identified privileged executables had group or other write permissions under the displayed file permission bits.
- The operational necessity and integrity of these executables were not established.

**Service Privilege Separation**

- Runtime process inspection identified privilege separation in selected services, including Apache, MySQL, Tomcat, and Postfix, where privileged parent or launcher processes operate alongside non-root service processes.
- Several services, including SSH, Samba, xinetd, and UnrealIRCd, were observed running with an effective UID of 0.
- The /etc/inetd.conf configuration contains legacy remote-access services (rsh, rlogin, and rexec) configured to run as root.
- The ingreslock service is configured to launch /bin/bash as root. Actual execution of this configuration was not tested.

 **Retained Process Privileges**

 - ProFTPD was observed with a real UID of 0, an effective UID of 113, and a saved UID of 0.
 - The atd process was observed with a real UID of 0, an effective UID of 1, and a saved UID of 1.
 - Both processes had empty effective and inheritable capability sets but retained a broad permitted capability set (00000000fffffeff).
 - These observations establish that selected processes operate with reduced effective privileges while retaining other privilege-related attributes. Permanent relinquishment of elevated privileges was not established.

**Account Security Configuration**

- The root and msfadmin accounts have password maximum age settings of 99,999 days, effectively allowing passwords to remain unchanged for an extended period.

**Severity:** Low (Provisional) — The assessment identified several least-privilege hardening opportunities involving administrative authorization, directory permissions, privileged executables, service execution and retained process privileges. However, the operational necessity of these privileges and the existence of exploitable privilege-escalation paths were not established. This classification represents a provisional hardening priority rather than a measured vulnerability severity.

**Evidence Confidence:** High — Administrative authorization, group membership, directory permissions, privileged executable attributes, runtime process identities, and selected process capabilities were directly inspected. Confidence in the provisional risk classification remains Medium because operational requirements and exploitability were not established.

**Assessment Limitations:** 

- The intended administrative responsibilities of msfadmin were not established.
- The operational necessity and integrity of individual SUID and SGID executables were not assessed.
- The privileged executable inventory was restricted to regular files on the root filesystem.
- Runtime process identities and capabilities represented point-in-time observations.
- Access to individual files within /root was not tested.
- Permanent privilege relinquishment and the necessity of retained capabilities were not established.
- No privilege escalation, unauthorized access, or exploitation was attempted.

**Potential Impact:**

- Compromise of the msfadmin account could provide administrative access through its unrestricted sudo authorization.
- Compromise of a service operating with root privileges could result in elevated system access.
- Unnecessary SUID or SGID permissions could increase the potential privilege-escalation attack surface.
- Retained process privileges and permitted capabilities could increase the potential impact of service compromise, depending on process behavior and available privilege transitions.
- Permissive access to the /root directory could expose directory contents or metadata, depending on individual file permissions.
 
**Recommendation:**

- Review administrative group membership and restrict sudo authorization according to operational requirements.
- Restrict /root directory permissions to 700 where appropriate.
- Review the necessity and integrity of SUID and SGID executables before removing unnecessary privileged permission bits.
- Configure services to operate under dedicated, non-root accounts wherever operationally feasible.
- Review retained process privileges and capabilities, removing unnecessary privileges where supported.
- Disable unnecessary legacy remote-access services and prefer SSH for secure remote communication.
- Apply an appropriate password management policy based on account requirements and authentication risks.

**Evidence:** 
- [Sudo Privileges Verification](screenshots/sudo-privileges.png)
- [Legacy Services Configuration](screenshots/legacy-services-configuration.png)
- [Sudo Policy Verification](screenshots/f05-sudo-policy.png)
- [Administrative Group Membership](screenshots/f05-admin-group.png)
- [Directory Permissions Audit](screenshots/f05-directory-permissions.png)
- [SUID and SGID Executable Inventory](screenshots/f05-suid-sgid-inventory.png)
- [Runtime Process Identity Inventory](scans/f05-runtime-identities.txt)
- [Retained Process Privileges and Capabilities](screenshots/f05-retained-privileges.png)

**Verification Status:** 

The supplementary privilege-separation investigation is complete within the defined assessment scope.
Administrative authorization, directory permissions, privileged executable attributes, runtime process identities, and selected retained process privileges were verified.

The integrity of the collected runtime process identity evidence was verified using SHA-256 hash comparisons following its transfer from Metasploitable2 to Kali Linux and the Windows host.

The finding remains provisional because operational privilege requirements and exploitability were not established.
No remediation was performed.

---

### Finding F-06 — Security Hardening Baseline 

**Observation:**

The security hardening baseline assessment consolidates the findings documented under F-01 through F-05 and incorporates supplementary operating system, network security, logging and monitoring investigations performed on the Metasploitable2 target.

_Operating System and Kernel Security_

- The target operating system was identified as Ubuntu 8.04 (Hardy).
- The running Linux kernel release was identified as `2.6.24-16-server`.
- The installed `linux-image-2.6.24-16-server` package version is `2.6.24-16.30`.
-  The `linux-image-server` metapackage version `2.6.24.16.18` is installed.
-  No newer kernel image package appeared in the inspected package inventory.
-  Ubuntu officially confirmed that Ubuntu 8.04 reached end of life on 9 May 2013.
-  Additional software security-update gaps are documented under Finding F-04.

_Network Security and Firewall Configuration_

- The inspected IPv4 and IPv6 filter tables contained no configured filtering rules.
- The INPUT, FORWARD, and OUTPUT chains had default ACCEPT policies in both filter tables.
- IPv6 addresses were configured on the loopback and Ethernet interfaces.
- The Ethernet interface had a link-local IPv6 address. No global-scope IPv6 address appeared in the inspected output.
- IPv4 and IPv6 forwarding were both disabled at runtime.
- Legacy service exposure and other network service findings are documented under F-01 and F-03.

_Authentication and Privilege Management_

- Default credential usage and legacy authentication configurations are documented under F-02.
- Administrative authorization, directory permissions, privileged executables, service execution identities, and retained process privileges are documented under F-05.
- Selected authentication and privilege-separation controls were present, while several configurations require further hardening or operational review.

_Logging and Security Monitoring_

- Inspection of `/etc/syslog.conf` identified dedicated authentication, daemon, kernel, mail, user, and general system logging destinations.
- The inspected authentication, daemon, kernel, and system log files were non-empty and owned by `syslog:adm` with permissions of `0640`.
- The `/var/log` directory was owned by `root:root` with permissions of `0755`.
- The `msfadmin` account was explicitly listed as a member of the `adm` group.
- No SSH authentication outcome messages matching the initial search patterns were identified in the current authentication log during the original investigation.
- Supplementary inspection identified nine matching SSH authentication outcome messages in `/var/log/auth.log.0` and none in `/var/log/auth.log.1.gz`.
- Daily and weekly `sysklogd` rotation scripts were identified, with configured `savelog` rotation cycle counts of seven and four, respectively.
- Archived authentication logs provided evidence consistent with log rotation and compression.
- The original weekly log selection output did not include `/var/log/auth.log`. During subsequent evidence collection, the weekly selection included eleven log files, including `/var/log/auth.log`.
- The installed `syslogd-listfiles` documentation confirmed that the complete inventory and weekly rotation selection are distinct.
- No remote syslog forwarding destination was observed in the inspected logging configuration.  

**Severity:** Not Separately Rated — This finding consolidates verified security control observations and hardening requirements rather than assigning an additional independent vulnerability severity.

**Evidence Confidence:** High — Operating system identification, installed kernel packages, firewall policies, network forwarding settings, logging configuration, log permissions, archived authentication messages, and log rotation directives were directly inspected. Confidence applies to the verified assessment scope and does not establish comprehensive benchmark compliance.

**Assessment Limitations:** 

- No formal CIS Linux Benchmark compliance assessment was performed.
- Individual kernel vulnerability applicability was not assessed.
- Other firewall tables and external network filtering controls were not comprehensively inspected.
- IPv6 service reachability was not tested.
- Persistence of IP forwarding settings across reboots was not verified.
- Complete effective access to security logs was not established.
- Historical SSH authentication message counts do not establish the number of unique authentication attempts or distinguish successful from failed authentication.
- Consistent scheduled log rotation execution and actual retention duration remain unverified.
- External monitoring, centralized log collection and security alerting were not comprehensively assessed.
- No hardening changes were implemented and no exploitation or post-remediation validation was performed.

**Potential Impact:**

- Unsupported operating systems may remain exposed to security weaknesses for which official security updates are unavailable.
- Unrestricted host firewall policies may increase exposure to unnecessary network services.
- Weak authentication and excessive privileges may increase the impact of unauthorized access.
- Insufficient monitoring and centralized log collection may delay the detection and investigation of suspicious activity.

**Recommendation:**

- Migrate production workloads to a supported operating system.
- Implement appropriate IPv4 and IPv6 firewall policies.
- Disable unnecessary and insecure network services.
- Strengthen authentication and privileged-account security.
- Review administrative authorization and service privileges according to operational requirements.
- Maintain restrictive log permissions and appropriate log retention policies.
- Implement centralized security logging, monitoring and alerting where appropriate.
- Develop a formal security hardening baseline using an applicable security benchmark.
- Retain Metasploitable2 within its isolated educational lab environment.

**Evidence:**

_Operating System and Kernel_

- [Running Kernel Identification](screenshots/f06-kernel-release.png)
- [Operating System Release](screenshots/f06-os-release.png)
- [Installed Kernel Packages](screenshots/f06-kernel-packages.png)

_Network Security and Firewall Configuration_

- [IPv4 Firewall Policy](screenshots/f06-ipv4-firewall.png)
- [IPv6 Firewall Policy](screenshots/f06-ipv6-firewall.png)
- [IPv6 Interface Configuration](screenshots/f06-ipv6-interfaces.png)
- [IP Forwarding Configuration](screenshots/f06-ip-forwarding.png)

_Logging and Security Monitoring_

- [System Logging Configuration](screenshots/f06-syslog-config.png)
- [Security Log File Permissions](screenshots/f06-log-file-permissions.png)
- [Log Directory Permissions](screenshots/f06-log-directory-permissions.png)
- [Security Log Access Group](screenshots/f06-log-access-group.png)
- [Authentication Log Archives](screenshots/f06-auth-log-archives.png)
- [Historical SSH Authentication Events](screenshots/f06-historical-ssh-events.png)
- [Log Rotation Mechanism](screenshots/f06-log-rotation-mechanism.png)
- [Log Rotation and Retention Policy](screenshots/f06-log-rotation-policy.png)
- [Weekly Log Rotation Selection](screenshots/f06-weekly-log-selection.png)
- [Daily Log Rotation Selection](screenshots/f06-daily-log-selection.png)
- [Complete Log File Inventory](screenshots/f06-complete-log-inventory.png)
- [Log Selection Documentation](screenshots/f06-log-selection-docs.png)
- [Authentication Log Selection Documentation](screenshots/f06-auth-log-selection-docs.png)

**Vendor Reference:**

- [Ubuntu 8.04 End of Life Announcement — 9 May 2013](https://lists.ubuntu.com/archives/ubuntu-announce/2013-May/000173.html)

**Supporting Documentation:**
- [Security Assessment Summary](#4-assessment-summary)
- [Hardening Recommendations](hardening-recommendations.md)
- [Commands Used](commands-used.md)

**Future Validation Activities:** 

- Develop a formal Linux hardening checklist based on an appropriate security benchmark.
- Implement approved hardening measures in a controlled test environment.
- Capture configuration evidence before and after remediation.
- Verify the effectiveness of implemented controls and document the results. 

**Verification Status:** The supplementary security hardening baseline investigation is complete within the defined assessment scope. Identified security control gaps and existing controls are supported by the collected evidence. Hardening implementation and post-remediation validation remain outstanding.

---

## 4. Assessment Summary

The controlled educational security assessment examined six security areas on the Metasploitable2 (Target VM) and identified exposed legacy network services, authentication and password-policy concerns, software security-update gaps and privilege management configurations requiring further review. Security hardening recommendations were documented separately.

| Finding | Security Area | Severity | Evidence Confidence |
|---------|---------------|----------|---------------------|
| F-01 | Telnet Service Exposure | Medium | High |
| F-02 | Authentication and Password Policy | High (Provisional) | High |
| F-03 | Excessive Network Service Exposure | Medium | High |
| F-04 | Potentially Outdated Software | Medium (Provisional) | Medium |
| F-05 | Privilege Separation | Low (Provisional) | High |
| F-06 | Security Hardening Baseline | Not Separately Rated | High |

**Overall Assessment:**

Severity classifications have been assigned where supported by the available evidence. These ratings reflect the isolated lab environment and may differ from those applicable to production systems.

F-02 remains provisional despite completion of the supplementary authentication security investigation. Confirmed default credential usage and unrestricted administrative authorization support the assigned severity, while effective runtime authentication behavior, unauthorized remote access, and exploitability remain incompletely verified.

F-04 remains provisional because certain vulnerability prerequisites, patch applicability, and exploitability have not been fully verified.

F-05 remains provisional because the operational necessity of the observed privileges and the existence of exploitable privilege-escalation paths were not established, despite completion of the supplementary privilege-separation investigation.

F-06 consolidates the preceding findings and supplementary operating system, firewall, network configuration, and logging investigations into an evidence-based security hardening baseline. It is not assigned a separate vulnerability severity.

No exploitation, security remediation, or post-remediation validation was performed during this assessment.

**Overall Assessment Status:** The initial assessment, risk classification, and supplementary authentication, software security-update, privilege-separation and security hardening baseline investigations have been completed within the defined assessment scope. Selected technical uncertainties, remediation, and post-remediation validation remain outstanding.

## 5. Assessment Limitations

The following limitations apply to this assessment:

- The target is an intentionally vulnerable educational training system.
- Testing is restricted to the authorized local VirtualBox lab.
- Findings are limited to the checks actually performed.
- Risk ratings may change following further investigation.
- Recommendations are not considered implemented until remediation has been performed and validated.

## 6. Conclusion

This Linux Security Assessment and Hardening Lab demonstrates an evidence-based approach to identifying potential security weaknesses in a Linux environment.

The assessment focuses on network service exposure, authentication security, software maintenance, Linux permissions, privilege management, and system hardening.

The findings provide a structured starting point for investigating security risks and developing appropriate defensive recommendations.

Further verification, supporting evidence collection, and remediation testing are required before all findings can be considered confirmed and resolved.

The overall objective is to demonstrate practical cybersecurity skills through systematic assessment, risk identification, defensive configuration, and security validation.

## 7. References

- Nmap Documentation
- CIS Benchmarks
- National Vulnerability Database (NVD)
- MITRE Common Vulnerabilities and Exposure (CVE)
- OpenSSH Documentation

