## Commands Used — Linux Security Assessment and Hardening Lab

### 1. Purpose

#### Lab Environment and Command Execution

**Analyst VM:** Kali Linux (192.168.56.101)

**Target VM:** Metasploitable2 (192.168.56.104)

This document records the commands used during the Linux Security Assessment and Hardening Lab. 

Kali Linux was used for network discovery, connectivity testing, and Nmap scanning.

Metasploitable2 was used for local package  inspection, service configuration review, user and group inspection, file permission auditing, and process and network-listener verification.

This document distinguishes commands executed during the assessment from commands included as reference material.

All assessment activities were performed within the authorized local VirtualBox lab.

---

### 2. Network Discovery and Scanning

#### 2.1 Identify Network Interfaces

**Executed on:** Kali Linux (Analyst VM)

```
ip a
```

**Purpose:** Displays network interfaces and their assigned IP addresses.

**Usage:** Helps identify the Kali Linux Host-only network interface and verify its network configuration.

#### 2.2 Check Network Connectivity

**Executed on:** Kali Linux (Analyst VM)

```
ping -c 4 192.168.56.104
```

**Purpose:** Sends four ICMP echo requests to the Metasploitable2 target.

**Usage:** Checks basic network connectivity between Kali Linux and the target machine. 

#### 2.3 Scan Target Ports Using Nmap

**Executed on:** Kali Linux (Analyst VM)

```
nmap 192.168.56.104
```

**Purpose:** Performs a basic TCP port scan against the target.

**Usage:** Identifies accessible ports on the target machine.

**Evidence:** No separate output file was retained for this basic scan. The saved service-version scan is documented in Section 2.5.

#### 2.4 Detect Service Versions

**Executed on:** Kali Linux (Analyst VM)

```
nmap -sV 192.168.56.104
```

**Purpose:** Attempts to identify services and their versions on discovered ports.

**Usage:** Helps document exposed services and investigate potentially outdated software.

**Evidence:** [Nmap Service Version Scan](scans/nmap-service-versions.txt)

#### 2.5 Save Nmap Results

**Executed on:** Kali Linux (analyst VM)

```
nmap -sV 192.168.56.104 -oN ~/nmap-service-versions.txt
```

**Purpose:** Performs service-version detection against the Metasploitable2 target and saves the scan output in normal text format.

**Evidence Handling:** The scan was executed on Kali Linux and initially saved as `~/nmap-service-versions.txt`. The output was subsequently uploaded to the GitHub repository as `scans/nmap-service-versions.txt`.

**Verification Status:** Executed; scan output collected.

---

### 3. Linux System Inspection

#### 3.1 Identify Current User

**Executed on:** Metasploitable2 (Target VM)

```
whoami
```

**Purpose:** Displays the currently logged-in username.

#### 3.2 Display User and Group Information

**Executed on:** Metasploitable2 (Target VM)

```
id
```

**Purpose:** Displays the current user's UID, GID, and group memberships.

#### 3.3 Review File Permissions

**Executed on:** Metasploitable2 (Target VM)

```
ls -l
```

**Purpose:** Lists files in the current directory, including their permissions, ownership, and other file details.

#### 3.4 Directory Permission Inspection

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Inspect ownership and permissions of security-sensitive system directories, the root user's home directory, and shared temporary directories.

**Commands used:**

```
ls -ld /etc /bin /sbin /usr/bin /usr/sbin /root /tmp /var/tmp
```

Displays directory ownership, permission bits, and special permission attributes without listing individual directory contents.

**Related Findings:**

- [F-05 — Privilege Separation](findings.md#finding-f-05--privilege-separation)

**Evidence:**

- [Directory Permissions Audit](screenshots/f05-directory-permissions.png)

#### 3.5 Review Running Processes

**Executed on:** Metasploitable2 (Target VM)

```
ps aux
```

**Purpose:** Displays all running processes and their associated users.

**Usage:** Helps inspect process ownership and identify services requiring further review.

#### 3.6 Inspecting Listening Network Sockets

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Identify listening TCP and UDP sockets and verify network service exposure.

**Commands used:**

```
command -v ss
```
Confirmed that the utility is available at `/sbin/ss`

```
ss -tuln
```
Displayed TCP and UDP sockets and completed without errors.

```
ss -tuln | grep -E ':(21|22|23|80|3306|5432)[[:space:]]'
```
Displayed selected listening ports associated with FTP, SSH, Telnet, HTTP, MySQL, and PostgreSQL.

These commands were executed during the final documentation review, rather than during the original network assessment.

**Related Findings:**
- [F-01 — Telnet Service Enabled](findings.md)
- [F-03 — Excessive Service Exposure](findings.md)
- [F-04 — Potentially Outdated Software](findings.md)

**Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [Listening Network Sockets Verification](screenshots/ss-listening-ports-verification.png)

---

### 4. Service and Log Inspection


#### 4.1 — 4.2 — Reserved Sections (Legacy System Compatibility)

The original reference entries for `systemctl` and `journalctl` were removed because Metasploitable2 runs Ubuntu 8.04, which predates systemd. Service and configuration inspection performed in this lab is documented in Section 4.3. 


#### 4.3 Legacy Network Service and Configuration Inspection

**Executed On:** Metasploitable2 (Target VM)

**Purpose:** Inspect legacy network services, their configuration, and the processes responsible for listening on network ports.

**Commands used:**

```
sudo netstat -tulnp | grep -E ':(512|513|514)\b'
``` 
Identifies listening services associated with TCP ports 512, 513, and 514, including process information.

```
ps aux | grep '[x]inetd'
```
Identifies the running `xinetd` process and its process owner.

```
cat /etc/inetd.conf
```
Displays legacy service definitions configured through the inetd-compatible configuration.

```
cat /etc/hosts.allow
cat /etc/hosts.deny
```
Displays TCP Wrappers access control configuration files.

**Related Findings:** F-01 — Telnet Service Exposure, F-03 — Excessive Network Service Exposure.

**Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [Legacy Services Configuration Screenshot](screenshots/legacy-services-configuration.png)


#### 4.4 Apache HTTP Server Version Inspection 

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Identify the operating system release and installed Apache package versions for comparison against Ubuntu security advisories.

**Commands used:**

```
cat /etc/lsb-release
```
Displays the Ubuntu distribution and release information.

```
dpkg -l 'apache2*'
```
Lists Apache-related packages and their package installation states and versions.

**Related Findings:** F-04.1 — Apache HTTP Server.

**Evidence:**
- [Ubuntu Version Screenshot](screenshots/ubuntu-version.png)
- [Apache Package Versions Screenshot](screenshots/apache-package-versions.png)

  
#### 4.5 vsftpd Version and Binary Inspection

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Identify the vsftpd executable version, package installation status, executable type, and SHA-256 fingerprint.

**Commands used:**

```
/usr/sbin/vsftpd -v
```
Displays the version reported by the vsftpd executable.

```
dpkg -l vsftpd
```
Checks whether vsftpd is registered as an installed Debian package.

```
file /usr/sbin/vsftpd
```
Identifies the executable's file format.

```
sha256sum /usr/sbin/vsftpd
```
Calculates the executable's SHA-256 fingerprint for potential comparison against a trusted reference.

**Related Findings:** F-04.2 — vsftpd

**Evidence:**
- [vsftpd Binary Verification Screenshot](screenshots/vsftpd-binary-verification.png)
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)


#### 4.6 ProFTPD Service and Configuration Inspection

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Identify the installed ProFTPD version, listening service and relevant SQL module configuration.

**Commands used:**

```
dpkg -l proftpd
/usr/sbin/proftpd -v
```
Checks the installed package and executable versions.

```
dpkg-query -W -f='${Package} ${Version}\n' proftpd
```
Displays the installed ProFTPD package name and version using a custom output format. 

```
sudo netstat -tlnp | grep proftpd
```
Identifies the ProFTPD listening socket and process.

```
cat /etc/proftpd/proftpd.conf
cat /etc/proftpd/modules.conf
```
Displays the main configuration and module loading directives.

```
grep -R -E 'SQLEngine|SQLAuthenticate|SQLConnectInfo|SQLUserInfo|SQLGroupInfo' /etc/proftpd/
```
Searches configuration files for SQL authentication and connection directives.

```
sudo /usr/sbin/proftpd -t
```
Checks ProFTPD configuration syntax without starting a new service.

**Related Findings:** F-04.3 — ProFTPD

**Evidence:** [ProFTPD Verification Screenshot](screenshots/proftpd-verification.png)


#### ProFTPD Supplementary Runtime and Security Patch Verification

**Executed on:** Metasploitable2

**Purpose:** 

To verify ProFTPD's dynamic module support, SQL module runtime presence, package ownership, installed package version, local security patch history, and relevant SQL configuration as part of the CVE-2010-4652 applicability assessment.

**Commands Used:**

#### Compiled-in Module Inspection

```
/usr/sbin/proftpd -l
```

Lists modules compiled into the ProFTPD executable and identifies support for dynamic module loading.

#### Runtime Process Inspection

```
ps -C proftpd -o pid,ppid,user,args
```

Identifies the running ProFTPD process, process ID, parent process ID, reported process owner, and command.

#### SQL Module Runtime Verification

```
sudo grep -E 'mod_sql|libmysqlclient|libpq' /proc/4554/maps
```

Inspects the running ProFTPD process's memory mappings for SQL module libraries and associated database client libraries.

PID 4554 was the process ID at the time of the supplementary investigation. The current PID should be identified before repeating the command.

#### SQL Module Package Ownership

```
dpkg -S /usr/lib/proftpd/mod_sql.so /usr/lib/proftpd/mod_sql_mysql.so /usr/lib/proftpd/mod_sql_postgres.so
```

Searches the Debian package database to identify the registered package owner of each SQL module file.

#### Exact Package Version Verification

```
dpkg-query -W -f='${Package}\t${Version}\t${Status}\n' proftpd
```

Retrieves the complete package name, distribution-specific version, and installation status.

#### Local Security Patch History Inspection

```
zgrep -inE 'CVE-2010-4652|3536|sql_prepare_where|buffer overflow|mod_sql' /usr/share/doc/proftpd/changelog.Debian.gz
```

Searches the compressed package changelog for references to the relevant CVE, bug identifier, affected function, buffer overflows, and historical SQL module changes.

#### SQL Configuration Inspection

```
sudo grep -rniE '^[[:space:]]*(SQLEngine|SQLAuthenticate|SQLBackend|SQLConnectInfo|SQLUserInfo|SQLGroupInfo|SQLNamedQuery|SQLUserWhereClause|SQLGroupWhereClause|AuthOrder)[[:space:]]' /etc/proftpd/
```

Recursively searches ProFTPD configuration files for uncommented directives associated with SQL engine functionality, authentication, database connections, query configuration, and authentication module order.

**Related Findings:**

- [F-04 — Potentially Outdated Software](findings.md#finding-f-04--potentially-outdated-software)
- [F-04.3 — ProFTPD 1.3.1: Service and Configuration Verification](findings.md#f-043--proftpd-131-service-and-configuration-verification)

**Evidence:**

- [ProFTPD Compiled-in Modules](screenshots/proftpd-compiled-modules.png)
- [ProFTPD Runtime Process Verification](screenshots/proftpd-runtime-process-verification.png)
- [SQL Module Runtime Verification](screenshots/proftpd-sql-module-runtime-verification.png)
- [SQL Module Package Ownership](screenshots/proftpd-sql-module-package-ownership.png)
- [ProFTPD Package Version Verification](screenshots/proftpd-package-version-verification.png)
- [Security Changelog Verification](screenshots/proftpd-security-changelog-verification.png)
- [SQL Configuration Verification](screenshots/proftpd-sql-configuration-verification.png)


#### 4.7 MySQL Server Version and Listener Inspection

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Verify installed MySQL package versions, executable versions and network-listener configuration.

**Commands used:**

```
dpkg -l 'mysql-server*' | grep '^ii'
```
Lists installed MySQL server packages.

```
mysql --version
mysqld --version
```
Displays the MySQL client and server executable versions.

```
sudo netstat -tlnp | grep ':3306'
```
Identifies the process listening on MySQL's TCP port 3306.

**Related Findings:** F-04.4 — MySQL

**Evidence:** [MySQL Version Verification Screenshot](screenshots/mysql-version-verification.png)



#### 4.8 Authentication and Password Policy Inspection

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Inspect local account password status, password-aging settings and PAM authentication configuration.

**Commands used:**

```
sudo passwd -S msfadmin
```
Displays password status and aging information for the `msfadmin` account.

```
cat /etc/login.defs
```
Displays system-wide login and password aging configuration defaults.

```
cat /etc/pam.d/common-auth
cat /etc/pam.d/common-password
```
Displays PAM authentication and password policy configuration.

**Related Findings:**

- [F-02 — Authentication and Password Policy](findings.md#finding-f-02--authentication-and-password-policy)

**Evidence:**
- [Password Aging Policy](screenshots/password-aging-policy.png)
- [Password Policy Configuration](screenshots/password-policy-configuration.png)
- [Authentication Configuration](screenshots/authentication-configuration.png)


#### 4.8.1 Supplementary Authentication Security Verification

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Inspect PAM authentication settings, secure terminal configuration, empty password fields, SSH authentication settings and documented defaults, password-aging configuration, and password quality controls as part of the supplementary authentication security assessment.

**Commands used:**

**Common PAM Authentication Inspection**

```
cat /etc/pam.d/common-auth
```
Displays the common PAM authentication configuration, including active authentication modules, control flags, and module options.

**Secure Terminal Configuration Inspection**

```
cat /etc/securetty
```
Displays terminal entries configured for use by authentication mechanisms that consult the secure terminal configuration.

**Empty Password Field Inspection**

```
sudo awk -F: '$2 == "" {print $1}' /etc/shadow
```
Identifies account names with empty password fields without displaying stored password hashes.

**SSH PAM Configuration Inspection**

```
cat /etc/pam.d/sshd
```
Displays the SSH-specific PAM configuration and its references to common authentication, account, session, and password-management configurations.

**SSH Authentication Configuration Inspection**

```
sudo grep -Ei '^[[:space:]]*(UsePAM|PermitRootLogin|PermitEmptyPasswords|PasswordAuthentication|PubkeyAuthentication|ChallengeResponseAuthentication|AllowUsers|DenyUsers|AllowGroups|DenyGroups)[[:space:]]' /etc/ssh/sshd_config
```
Searches the SSH server configuration for selected uncommented authentication and access-control directives.

This inspection identifies explicit configuration settings rather than independently establishing the effective runtime configuration.

**SSH Authentication Defaults Inspection**

```
man sshd_config | grep -A 8 '^[[:space:]]*PasswordAuthentication'
```

Searches the locally installed SSH server configuration manual for references to password authentication and displays the surrounding documentation.

The documented defaults support interpretation of directives not explicitly present in the inspected configuration.

**Password Aging Configuration Inspection**

```
grep -E '^[[:space:]]*PASS_(MAX_DAYS|MIN_DAYS|WARN_AGE|MIN_LEN)[[:space:]]' /etc/login.defs
```
Identifies selected uncommented password-aging and minimum-length configuration directives.

These settings represent account-management defaults rather than independently establishing the effective policy of every existing account.

**Password Hashing and Quality Configuration Inspection**

```
cat /etc/pam.d/common-password
```
Displays PAM password-management configuration, including active password hashing and quality-checking options and commented-out alternative modules.

**Related Findings:**

- [F-02 — Authentication and Password Policy](findings.md#finding-f-02--authentication-and-password-policy)

**Evidence:**

- [Common PAM Authentication Configuration](screenshots/f02-common-auth.png)
- [Secure Terminal Configuration](scans/f02-securetty.txt)
- [Empty Password Field Check](screenshots/f02-empty-password-check.png)
- [SSH PAM Configuration](screenshots/f02-ssh-pam.png)
- [SSH Authentication Configuration](screenshots/f02-ssh-auth-config.png)
- [SSH Authentication Defaults](screenshots/f02-ssh-auth-defaults.png)
- [Password Aging Configuration Defaults](screenshots/f02-password-aging.png)
- [Password Hashing and Quality Configuration](screenshots/f02-password-quality.png)


#### 4.8.2 Secure Terminal Evidence Integrity Verification

**Executed on:** Metasploitable2 (Target VM), Kali Linux (Analyst VM), and Windows (Host Machine)

**Purpose:** Preserve the complete secure terminal configuration and verify the integrity of the text evidence during transfer from the target VM to the analyst VM, Windows host, and repository.

**Commands used:**

**Source Evidence Collection — Metasploitable2**

```
cat /etc/securetty > ~/f02-securetty.txt
```
Exports the complete secure terminal configuration to a text file without modifying the original configuration.

**Source Evidence Size and Line Count — Metasploitable2**

```
wc -lc ~/f02-securetty.txt
```
Displays the newline count and byte size of the exported evidence file.

**Source Evidence Hash — Metasploitable2**

```
sha256sum ~/f02-securetty.txt
```
Calculates the SHA-256 hash of the original exported evidence file.

**Intermediate and Destination Evidence Verification**

SHA-256 verification was reported on Kali Linux and the Windows host using `sha256sum` and PowerShell's `Get-FileHash`, respectively.

**Evidence Handling:**

The complete secure terminal configuration was retained as text evidence because its length exceeded the practical limits of a single terminal screenshot.

The evidence was transferred from Metasploitable2 to Kali Linux using SCP and subsequently to the Windows host using a temporary HTTP server bound to Kali Linux's Host-Only IP address.

Legacy SSH compatibility options were restricted to the individual transfer command. No permanent SSH configuration changes were made.

The temporary HTTP server served a dedicated evidence transfer directory and was stopped after the download.

The evidence file was uploaded to the repository without manually recreating or modifying its contents.

The SHA-256 hashes reported for the source, intermediate, and destination copies matched.

**Evidence Integrity Metadata:**

| Verification Parameter | Recorded Value |
|------------------------|----------------|
| File Size | 1,964 bytes |
| Newline Count | 277 |
| Hash Algorithm | SHA-256 |

SHA-256:

```
83ea7ab18ab8d804d2d6205ace93eb93d117dc2086e6a431f0431f73a3a6cf5c
```

**Related Findings:**

- [F-02 — Authentication and Password Policy](findings.md#finding-f-02--authentication-and-password-policy)

**Evidence:**

- [Secure Terminal Configuration](scans/f02-securetty.txt)


#### 4.9 User Privileges and File Permission Inspection

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Inspect user identity, administrative privileges, group memberships, and permissions on security-sensitive Linux files.

**Commands used:**

```
whoami
id
```
Displays the current user identity, user ID, group ID, and group memberships.

```
sudo -l
```
Lists the commands the current user is authorized to execute through `sudo`.

```
getent group sudo
getent group admin
```
Checks membership information for the `sudo` and `admin` groups.

```
ls -l /etc/passwd /etc/shadow /etc/sudoers
```
Displays permissions and ownership of security-sensitive account and privilege configuration files.

**Related Findings:** F-05 — Privilege Separation

**Evidence:** [Sudo Privileges Screenshot](screenshots/sudo-privileges.png)

Shows the output of `sudo -l`, confirming the inspected user's sudo privileges.


#### 4.9.1 Supplementary Privilege and Least-Privilege Verification

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Verify administrative authorization, administrative group membership, privileged executable permissions, effective process identities, and retained process privileges as part of the supplementary least-privilege assessment.

**Commands used:**

**Sudo Policy Inspection**

```
sudo cat /etc/sudoers
```
Displays the sudo authorization policy, including administrative group rules and configured privilege assignments.

**Administrative Group Membership Verification**

```
getent group admin
```
Retrieves the administrative group entry from the system's configured group database and displays its explicitly listed members.

**SUID and SGID Executable Inventory**

```
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -ls
```
Identifies regular files with SUID or SGID permission bits on the root filesystem and displays their inode numbers, permissions, ownership, and paths.

The -xdev option restricts the inspection to the starting filesystem.

**Runtime Process Identity Inspection**

```
ps -eo pid,ppid,ruser,euser,egroup,comm
```
Requests process IDs, parent process IDs, real and effective usernames, effective group names, and command names.

A supplementary numeric identity inspection was performed because the effective username column was not displayed in the initial output.

```
ps -eo pid,ppid,ruid,euid,rgid,egid,comm
```
Displays numeric real and effective user and group IDs for running processes, allowing more precise inspection of service privilege separation.

**Retained Process Privileges and Capabilities**

```
sudo grep -E '^(Name|Uid|Gid|CapInh|CapPrm|CapEff):' /proc/4554/status /proc/4568/status
```
Inspects selected process status attributes, including real, effective, saved, and filesystem user and group IDs, together with inheritable, permitted, and effective Linux capability sets.

PIDs 4554 and 4568 corresponded to ProFTPD and atd at the time of the investigation. Current process IDs should be identified before repeating this command.

**Runtime Evidence Collection**

```
ps -eo pid,ppid,ruid,euid,rgid,egid,comm > /tmp/f05-runtime-identities.txt
```
Captures a point-in-time process identity inventory and saves the output to a text file for documentation.

**Related Findings:**

- [F-05 — Privilege Separation](findings.md#finding-f-05--privilege-separation)

**Evidence:**

- [Sudo Policy Verification](screenshots/f05-sudo-policy.png)
- [Administrative Group Membership](screenshots/f05-admin-group.png)
- [SUID and SGID Executable Inventory](screenshots/f05-suid-sgid-inventory.png)
- [Runtime Process Identity Inventory](scans/f05-runtime-identities.txt)
- [Retained Process Privileges and Capabilities](screenshots/f05-retained-privileges.png)


#### 4.9.2 Runtime Evidence Integrity Verification

**Executed on:** Metasploitable2 (Target VM), Kali Linux (Analyst VM), and Windows (Host Machine)

**Purpose:** Verify the integrity of the runtime process identity evidence during transfer from the target VM to the analyst VM and subsequently to the Windows host.

**Commands used:**

**Source Evidence Hash — Metasploitable2**

```
sha256sum /tmp/f05-runtime-identities.txt
```
Calculates the SHA-256 hash of the original runtime evidence file.

**Intermediate Evidence Hash — Kali Linux**

```
sha256sum ~/Downloads/f05-runtime-identities.txt
```
Calculates the SHA-256 hash of the transferred evidence file on the analyst VM.

**Destination Evidence Hash — Windows PowerShell**

```
Get-FileHash -Path "$env:USERPROFILE\Downloads\f05-runtime-identities.txt" -Algorithm SHA256
```
Calculates the SHA-256 hash of the downloaded evidence file on the Windows host.

**Evidence Handling:**

The runtime evidence was transferred from Metasploitable2 to Kali Linux using SCP and subsequently to the Windows host using a temporary HTTP server bound to Kali Linux's Host-Only IP address.

Legacy SSH compatibility options were applied only to the individual SCP command. No permanent SSH configuration changes were made.

The temporary HTTP server served only the dedicated transfer directory and was stopped after the download.

The SHA-256 hashes matched across all three systems.

SHA-256:

```
baa22bbaabf5766b009d83861d1a1a7f34e9b417c322a610e8b0975deac9a0e9
```

**Related Findings:**

- [F-05 — Privilege Separation](findings.md#finding-f-05--privilege-separation)

**Evidence:**

- [Runtime Process Identity Inventory](scans/f05-runtime-identities.txt)


#### 4.10 PostgreSQL Package, Server and Listener Inspection

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Verify installed PostgreSQL packages, the client and running server versions, and the network listener.

**Commands used:**

```
dpkg -l 'postgresql*'
```
Lists PostgreSQL related packages and their installation states.

```
psql --version
```
Displays the PostgreSQL client version.

```
sudo netstat -tlnp | grep ':5432'
```
Identifies the process listening on TCP port 5432.

```
sudo -u postgres psql -c "SELECT version();"
```
Queries the running PostgreSQL server to retrieve its reported version.

**Related Findings:** F-04.6 — PostgreSQL Security Update Assessment.

**Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [PostgreSQL Package and Server Version Verification](screenshots/postgresql-version-verification.png)
- [PostgreSQL Listener Verification](screenshots/postgresql-listener-verification.png)


#### 4.11 OpenSSH Package and Security Verification

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Verify the installed OpenSSH and OpenSSL package versions, inspect the OpenSSH executable version, and determine whether local SSH weak-key assessment utilities are available.

**Commands used:**

```
dpkg-query -W -f='${Package} ${Version}\n' openssh-server
```
Confirms the installed OpenSSH server package and its version.

```
/usr/sbin/sshd -V
```
Attempts to display the OpenSSH server version. The installed version does not support -V, but the resulting error output includes the OpenSSH and OpenSSL version information.

```
dpkg-query -W -f='${Package} ${Version}\n' libssl0.9.8
```
Confirms the installed OpenSSL library package version for comparison against the Ubuntu security advisory.

```
command -v ssh-vulnkey
```
Checks whether `ssh-vulnkey` is available in the shell's command search path. No path was returned.

```
dpkg -l openssh-blacklist openssh-blacklist-extra
```
Checks the local package database for the specified blacklist packages. No matching packages were found.

**Related Findings:** F-04.5 — OpenSSH Security Update Assessment

**Evidence:**
- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [OpenSSH and OpenSSL Package Verification](screenshots/openssh-openssl-package-verification.png)
- [OpenSSH Executable Version Verification](screenshots/openssh-executable-verification.png)
- [SSH Weak-Key Tool Availability Verification](screenshots/openssh-weak-key-tool-availability.png)

**Security References:**
- Ubuntu Security Notice USN-612-1
- Ubuntu Security Notice USN-612-2 


#### 4.12 Operating System and Kernel Baseline Verification

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Identify the operating system release, running kernel and installed kernel packages to establish the system maintenance and security support baseline.

**Commands used:**

_Running Kernel Identification_

```
uname -r

```
Displays the release identifier of the currently running Linux kernel.

_Operating System Release Identification_

```
cat /etc/lsb-release
```
Displays the operating system distribution, release, codename and description. This command was previously used in Section 4.4 and was repeated during the hardening baseline investigation.

_Installed Kernel Package Verification_

```
dpkg-query -W -f='${Package}\t${Version}\t${Status}\n' 'linux-image-*'
```
Retrieves kernel-related package names, versions, and installation statuses from the package database.

**Related Findings:**
- [F-06 — Security Hardening Baseline](findings.md#finding-f-06--security-hardening-baseline)

**Evidence:**
- [Running Kernel Identification](screenshots/f06-kernel-release.png)
- [Operating System Release](screenshots/f06-os-release.png)
- [Installed Kernel Packages](screenshots/f06-kernel-packages.png)

**Security References:**
- [Ubuntu 8.04 End of Life Announcement](https://lists.ubuntu.com/archives/ubuntu-announce/2013-May/000173.html)


#### 4.13 Host Firewall and Network Configuration Verification

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Inspect IPv4 and IPv6 firewall policies, configured IPv6 interfaces, and runtime packet forwarding settings.

**Commands used:**

_IPv4 Firewall Policy Verification_

```
sudo iptables -L -n
```
Displays IPv4 filter table chains, default policies and configured rules without resolving network addresses or service names.

_IPv6 Firewall Policy Verification_

```
sudo ip6tables -L -n
```
Displays IPv6 filter table chains, default policies and configured rules without resolving network addresses or service names.

_IPv6 Interface Configuration Verification_

```
ip -6 addr show
```
Displays configured IPv6 addresses, interface attributes, prefix lengths and address scopes.

_IP Forwarding Configuration Verification_

```
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding
```
Displays the current IPv4 and IPv6 forwarding settings without modifying their values.

**Evidence Handling:**

The Ethernet interface's IPv6 address was redacted from the published screenshot while preserving its prefix length, address scope, and interface information.

**Related Finding:**
- [F-06 — Security Hardening Baseline](findings.md#finding-f-06--security-hardening-baseline)

**Evidence:**
- [IPv4 Firewall Policy](screenshots/f06-ipv4-firewall.png)
- [IPv6 Firewall Policy](screenshots/f06-ipv6-firewall.png)
- [IPv6 Interface Configuration](screenshots/f06-ipv6-interfaces.png)
- [IP Forwarding Configuration](screenshots/f06-ip-forwarding.png)


#### 4.14 Logging and Security Monitoring Verification

**Executed on:** Metasploitable2 (Target VM)

**Purpose:** Inspect local logging configuration, security log permissions, authentication event recording, archived logs, and log rotation mechanisms.

**Commands used:**

_System Logging Configuration_

```
grep -Ev '^[[:space:]]*(#|$)' /etc/syslog.conf
```
Displays logging configuration entries while excluding comments and empty lines.

_Security Log File Ownership and Permissions_

```
sudo ls -l /var/log/auth.log /var/log/syslog /var/log/daemon.log /var/log/kern.log
```
Displays ownership, permissions, file sizes and modification timestamps for selected security-relevant log files.

_Log Directory Permissions_

```
ls -ld /var/log
```
Displays the ownership and permissions of the central log directory.

_Security Log Access Group_

```
getent group adm
```
Retrieves the `adm` group, including its group ID and explicitly listed members.

_Authentication Event Recording Verification_

```
sudo awk '/sshd.*Accepted /{a++} /sshd.*Failed /{f++} END{print "Accepted:",a+0; print "Failed:",f+0}' /var/log/auth.log
```
Counts lines matching the selected successful and failed SSH authentication message patterns.

```
sudo grep -c 'sshd' /var/log/auth.log
```
Counts lines containing the string `sshd`. This search may also include references to SSH within messages generated by other processes.

```
sudo grep -Ec ' sshd(\[[0-9]+\])?: ' /var/log/auth.log
```
Narrows the search to entries matching the conventional SSH daemon process tag.

_Authentication Log Archive Inventory_

```
sudo ls -l /var/log/auth.log*
```
Lists the current and available archived authentication log files, including their ownership and permissions.

_Historical SSH Authentication Events_

```
sudo zgrep -Ec ' sshd(\[[0-9]+\])?: (Accepted|Failed) ' /var/log/auth.log.0 /var/log/auth.log.1.gz
```
Counts matching SSH authentication outcome messages in the selected uncompressed and compressed archived logs without displaying individual log records.

_Log Rotation Mechanism Identification_

```
ls -l /etc/cron.daily/sysklogd /etc/cron.weekly/sysklogd /etc/logrotate.d/sysklogd
```
Checks for the presence and permissions of the specified system log rotation scripts and configuration file.

_Log Rotation and Retention Configuration_

```
grep -nE 'savelog|syslogd-listfiles' /etc/cron.daily/sysklogd /etc/cron.weekly/sysklogd
```
Displays matching log selection and rotation directives, including configured cycle counts, ownership parameters and permission settings.

_Weekly Log Rotation Selection_

```
sudo /usr/sbin/syslogd-listfiles --weekly
```
Displays the log files selected for weekly rotation at the time of execution.

_Daily Log Rotation Selection_

```
sudo /usr/sbin/syslogd-listfiles
```
Displays the default log selection used by the inspected daily rotation script.

_Complete Log File Inventory_

```
sudo /usr/sbin/syslogd-listfiles -a
```
Lists all log files recognized by the utility without applying other selection rules.

_Log Selection Documentation_

```
man syslogd-listfiles | col -b | grep -A 5 -E -- '--all|--weekly'
```
Retrieves relevant descriptions of the complete log inventory and weekly selection options from the installed manual.

_Authentication Log Selection Documentation_

```
man syslogd-listfiles | col -b | grep -A 5 -- '--auth'
```
Retrieves the authentication-related log selection option description and adjacent documentation.

**Evidence Handling:**

Authentication event searches were performed using message counts rather than displaying complete log records to avoid unnecessary disclosure of usernames, network addresses, or authentication activity details.

Log files, timestamps, sizes and rotation selection outputs represent point-in-time observations.
Selected commands were repeated during screenshot collection. Differences between the original investigation and subsequent evidence collection are documented under Finding F-06.

The three preliminary current authentication log searches are documented as executed commands, but no separate screenshots were retained for those searches.

**Related Finding:**
- [F-06 — Security Hardening Baseline](findings.md#finding-f-06--security-hardening-baseline)

**Evidence:**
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

---

### 5. Command Execution Notes
- Commands must be executed only within the authorized local lab.
- Replace generic placeholder paths with actual paths from your environment.
- Some commands may require elevated privileges (`sudo`).

---

### 6. Evidence and Results

The following scan output and screenshots were collected during the Linux Security Assessment and Hardening Lab, including subsequent documentation verification.

**Network Scanning**

- [Nmap Service Version Scan](scans/nmap-service-versions.txt)
- [Listening Network Sockets Verification](screenshots/ss-listening-ports-verification.png)

**Service and Configuration Inspection**

- [Legacy Services Configuration](screenshots/legacy-services-configuration.png)
- [Ubuntu Version](screenshots/ubuntu-version.png)
- [Apache Package Versions](screenshots/apache-package-versions.png)
- [vsftpd Binary Verification](screenshots/vsftpd-binary-verification.png)
- [ProFTPD Verification](screenshots/proftpd-verification.png)
- [MySQL Version Verification](screenshots/mysql-version-verification.png)
- [PostgreSQL Package and Server Version Verification](screenshots/postgresql-version-verification.png)
- [PostgreSQL Listener Verification](screenshots/postgresql-listener-verification.png)
- [OpenSSH and OpenSSL Package Verification](screenshots/openssh-openssl-package-verification.png)
- [OpenSSH Executable Version Verification](screenshots/openssh-executable-verification.png)
- [SSH Weak-Key Tool Availability Verification](screenshots/openssh-weak-key-tool-availability.png)

**Authentication and Privilege Inspection**

- [Sudo Privileges](screenshots/sudo-privileges.png)
- [Password Aging Policy](screenshots/password-aging-policy.png)
- [Password Policy Configuration](screenshots/password-policy-configuration.png)
- [Authentication Configuration](screenshots/authentication-configuration.png)
- [Common PAM Authentication Configuration](screenshots/f02-common-auth.png)
- [Secure Terminal Configuration](scans/f02-securetty.txt)
- [Empty Password Field Check](screenshots/f02-empty-password-check.png)
- [SSH PAM Configuration](screenshots/f02-ssh-pam.png)
- [SSH Authentication Configuration](screenshots/f02-ssh-auth-config.png)
- [SSH Authentication Defaults](screenshots/f02-ssh-auth-defaults.png)
- [Password Aging Configuration Defaults](screenshots/f02-password-aging.png)
- [Password Hashing and Quality Configuration](screenshots/f02-password-quality.png)
- [Sudo Policy Verification](screenshots/f05-sudo-policy.png)
- [Administrative Group Membership](screenshots/f05-admin-group.png)
- [Directory Permissions Audit](screenshots/f05-directory-permissions.png)
- [SUID and SGID Executable Inventory](screenshots/f05-suid-sgid-inventory.png)
- [Runtime Process Identity Inventory](scans/f05-runtime-identities.txt)
- [Retained Process Privileges and Capabilities](screenshots/f05-retained-privileges.png)

**Security Hardening Baseline**

The supplementary F-06 evidence is organized within the corresponding investigation sections:

- [Operating System and Kernel Baseline Evidence](#412-operating-system-and-kernel-baseline-verification)
- [Host Firewall and Network Configuration Evidence](#413-host-firewall-and-network-configuration-verification)
- [Logging and Security Monitoring Evidence](#414-logging-and-security-monitoring-verification)

Detailed observations, security implications, and verification limitations are documented in [Findings](findings.md).

Proposed hardening recommendations are documented in [Hardening Recommendations](hardening-recommendations.md).

No exploitation or remediation was performed.

---

### 7. References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Linux Manual Pages (`man`)](https://man7.org/linux/man-pages/)
