## Linux Security Hardening Recommendations

### 1. Purpose
This document outlines recommended security improvements based on the assessment areas identified in [Security Findings](findings.md).

The recommendations aim to improve system security, reduce unnecessary exposure, strengthen access controls, and support security monitoring.

These recommendations are proposed actions and should not be considered implemented until the changes have been performed and validated.

---

### 2. Recommended Security Improvements

**2.1 Disable Telnet and Use Secure Remote Administration**

**Related Finding:** [F-01 — Telnet Service Exposure](findings.md)

**Risk Addressed:** Unencrypted remote communication

**Recommendations:** 
- Disable Telnet if it is not required.
- Use SSH for secure remote administration.
- Prefer SSH key-based authentication where supported.
- Restrict remote access to authorized systems.
- Apply appropriate firewall rules to limit unnecessary connections.

**Validation:**
- Check whether Telnet is still listening.
- Confirm SSH is configured and accessible only as intended.
- Verify that unauthorized systems cannot access remote administration services.

**2.2 Strengthen Authentication Security**

**Related Finding:** [F-02 — Authentication and Password Policy](findings.md#finding-f-02--authentication-and-password-policy)

**Risk Addressed:** Unauthorized access through default or weak credentials, permissive privileged-account authentication settings, legacy password hashing, and insufficient authentication security controls.

**Recommendations:**

_Account Security and Administrative Access_

- Replace default credentials with strong, unique passwords.
- Review user accounts and disable unnecessary accounts where operationally appropriate.
- Review administrative group membership and restrict sudo authorization according to operational requirements.
- Implement multifactor authentication where supported.


_SSH Authentication Security_

- Disable direct SSH root authentication where operationally appropriate.
- Prefer securely configured SSH public-key authentication.
- Restrict password-based SSH authentication where feasible, after verifying that authorized key-based access is functional.
- Maintain restrictions against empty-password authentication.
- Restrict remote administrative access to authorized systems and disable unnecessary legacy remote-access services.

_PAM Authentication and Secure Terminal Configuration_

- Review legacy empty-password allowances in the PAM authentication configuration.
- Remove unnecessary empty-password authentication allowances where supported.
- Review secure terminal entries and remove unnecessary entries where operationally appropriate.
- Review account-lockout or login rate-limiting controls to reduce the risk of repeated unauthorized authentication attempts.

_Password Hashing and Quality Controls_

- Adopt modern, supported password-hashing algorithms through migration to a maintained operating system.
- Enforce appropriate password length and quality requirements using supported password-management mechanisms.
- Review password history requirements where applicable.
- Avoid relying solely on legacy password quality controls.

_Password Aging and Credential Management_

- Establish password-aging requirements based on account security risks and operational needs.
- Require credential replacement when default credentials, suspected compromise, or confirmed credential exposure are identified.
- Review effective password-aging settings for existing accounts rather than relying solely on account-management defaults.

**Validation:**

- Verify that default credentials have been replaced without recording or exposing plaintext passwords.
- Review account status, administrative group membership, and sudo authorization.
- Inspect SSH configuration and verify effective authentication settings using methods supported by the installed SSH version.
- Confirm that authorized administrative access remains functional following authentication-related changes.
- Verify that direct SSH root authentication and empty-password authentication are restricted as intended.
- Review PAM authentication and secure terminal configurations following approved changes.
- Verify password hashing and quality configuration without exposing stored password hashes.
- Validate password quality enforcement and authentication rate-limiting controls through controlled testing where supported.
- Review effective password-aging settings for relevant existing accounts.
- Document remediation results, supporting evidence, unsupported controls, and remaining assessment limitations.

All authentication-related changes should be evaluated for compatibility with the legacy Metasploitable2 environment before implementation. Authorized administrative access and a suitable recovery method should be maintained throughout remediation. 

These recommendations remain proposed actions until remediation has been performed and validated.

**2.3 Reduce Unnecessary Network Services**

**Related Finding:** [F-03 — Excessive Network Service Exposure](findings.md)

**Risk Addressed:** Increased attack surface from unnecessary services.

**Recommendations:**
- Identify all running network services.
- Disable services that are not required.
- Restrict necessary services using firewall rules.
- Allow access only from authorized systems.
- Regularly review exposed network ports.

**Validation:**
- Review active listening ports.
- Repeat Nmap scanning after any changes.
- Confirm unnecessary services are no longer exposed.

**2.4 Maintain Software and Security Updates**

**Related Finding:** [F-04 — Potentially Outdated Software](findings.md)

**Risk Addressed:** Exposure to known vulnerabilities in outdated software. 

**Recommendations:**
- Maintain an inventory of installed software.
- Review vendor security advisories.
- Check relevant vulnerabilities using trusted databases such as the National Vulnerability Database.
- Apply security updates where supported.
- Replace unsupported software when necessary.

**Validation:**
- Verify installed software and package versions.
- Compare installed package versions against relevant vendor security advisories.
- Confirm whether applicable security fixes have been installed.
- Investigate any suspected vulnerabilities before concluding that they affect the system.
- If remediation is performed, repeat the relevant checks and document the results.

**2.5 Apply the Principle of Least Privilege**

**Related Finding:** [F-05 — Privilege Separation](findings.md#finding-f-05--privilege-separation) 

**Risk Addressed:** Excessive administrative authorization, unnecessary privileged executables, permissive directory permissions, and excessive service execution privileges.

**Recommendations:**

_Administrative Access_

- Review administrative group membership and the operational necessity of unrestricted sudo privileges.
- Restrict sudo authorization to the commands and responsibilities required by authorized users.
- Use visudo when modifying sudo policy to reduce the risk of configuration errors.
- Review privileged account access periodically.

_Directory Permissions_

- Restrict /root directory permissions to 700 where appropriate.
- Maintain appropriate ownership and permissions on security-sensitive system directories.
- Preserve sticky-bit protection on shared temporary directories such as /tmp and /var/tmp.

_Privileged Executables_

- Maintain an inventory of SUID and SGID executables.
- Review the operational necessity, ownership, permissions, and integrity of privileged executables.
- Remove unnecessary SUID and SGID permission bits only after evaluating application dependencies and operational requirements.
- Prioritize reviewing privileged legacy remote-access utilities and other unnecessary privileged programs.

_Service Privilege Separation_

- Review services operating with an effective UID of 0 to determine whether root privileges are necessary.
- Configure services to operate under dedicated, non-root accounts wherever supported.
- Preserve necessary privileged parent processes where required for legitimate service functionality.
- Disable unnecessary legacy remote-access services and service configurations that permit root-level command execution.

_Retained Process Privileges and Capabilities_

- Review the real, effective, saved, and filesystem identities of security-sensitive processes.
- Assess the operational necessity of retained Linux capabilities, particularly for processes operating with reduced effective privileges.
- Remove unnecessary retained privileges and capabilities where supported by the operating system and application.
- Avoid assuming that a non-root effective UID establishes complete privilege relinquishment.

**Validation:**

- Review sudo authorization using sudo -l and inspect the applicable sudo policy.
- Verify administrative group membership and confirm that access aligns with operational requirements.
- Inspect sensitive directory ownership, permissions, and special permission bits.
- Repeat the SUID and SGID executable inventory and compare the results against the documented baseline.
- Inspect real and effective process identities to verify appropriate service execution privileges.
- Review selected process status attributes and capability sets to confirm that unnecessary retained privileges have been removed.
- Verify that required services remain functional following any privilege-related changes.
- Document remediation results, supporting evidence, and remaining limitations.

All privilege-related changes should be evaluated for compatibility with the legacy Metasploitable2 environment before implementation. These recommendations remain proposed actions until remediation has been performed and validated.

**2.6 Establish a Linux Security Hardening Baseline**

**Related Finding:** [F-06 — Security Hardening Baseline](findings.md#finding-f-06--security-hardening-baseline)

**Risk Addressed:** Unsupported operating system and kernel components, permissive host-based firewall policies and limitations in security logging and monitoring assurance.

**Recommendations:**

_Operating System and Kernel Security_

- Migrate production systems running unsupported Ubuntu releases to a supported Linux distribution.
- Maintain an inventory of installed and running kernel versions.
- Establish a regular security update and vulnerability management process.
- Review applicable vendor security advisories before implementing updates.
- Preserve the intentionally vulnerable Metasploitable2 environment for controlled security training.

_Host-Based Firewall and Network Security_

- Establish restrictive IPv4 and IPv6 firewall policies based on operational requirements.
- Permit only necessary network services and authorized connections.
- Maintain disabled IP forwarding where routing functionality is not required.
- Review IPv6 security configurations independently of IPv4 configurations.
- Ensure approved firewall rules and network security settings persist following system restarts.

_Logging and Security Monitoring_

- Maintain logging for authentication, system, daemon and kernel events.
- Preserve restrictive ownership and permissions on security-sensitive log files.
- Review membership of groups authorized to access security logs.
- Establish appropriate log retention and rotation requirements.
- Verify that scheduled log rotation operates as intended.
- Periodically review current and archived authentication logs for relevant security events.
- Consider centralized logging and security monitoring on supported systems.

_Security Baseline Management_

- Establish a documented, version-appropriate Linux security baseline.
- Incorporate the authentication, service exposure, software security and privilege-separation recommendations documented in Sections 2.1-2.5.
- Use applicable CIS Benchmarks as a reference when assessing supported Linux systems.
- Document configuration exceptions, unsupported controls and residual risks.

**Validation:**

- Verify the operating systems release, running kernel version, installed kernel packages, and vendor support status.
- Inspect IPv4 and IPv6 firewall policies and configured filtering rules.
- Verify authorized connectivity and confirm that unnecessary network access is restricted.
- Review IPv4 and IPv6 forwarding settings and verify their persistence.
- Inspect logging configuration, log file ownership, permissions and authorized group membership.
- Confirm that relevant security events are recorded through controlled testing.
- Verify scheduled log rotation, archived log availability and effective retention.
- Validate centralized logging where implemented.
- Document remediation results, supporting evidence and remaining assessment limitations.

These recommendations remain proposed actions. The F-06 investigation was a scoped security baseline assessment, not a formal CIS Benchmark compliance audit.

No remediation or post-remediation validation has been performed.

---

### 3. Recommended Priorities

**Priority Assessment:** The priorities below indicate the suggested order for investigating and implementing defensive improvements. They are distinct from the finding severity ratings in `findings.md`, which describe the assessed security risk. Remediation priority may also depend on service necessity, operational impact, and available resources.

| Priority | Recommended Action |
| -- | -- |
| High | Disable unnecessary insecure remote access protocols |
| High | Strengthen authentication and privileged access |
| High | Reduce unnecessary network service exposure |
| High | Migrate unsupported operating systems to supported platforms |
| High | Establish restrictive IPv4 and IPv6 firewall policies |
| Medium | Review software versions and security updates |
| Medium | Audit permissions and service privileges |
| Medium | Strengthen security logging, monitoring and log retention |
| Medium | Establish and maintain a documented security hardening baseline |

**Note:** These priorities are preliminary and may be adjusted based on verified assessment findings, supporting evidence, and the severity of identified risks.

---

### 4. Remediation and Validation Process

Recommended security improvements should follow a controlled process.
- Identify and document the security concern.
- Review the relevant assessment evidence.
- Select an appropriate remediation.
- Apply approved changes in a separate controlled test environment or lab clone where appropriate, preserving the original assessment baseline.
- Perform validation checks.
- Record the results and update the related finding.
- Document any remaining security concerns.

Remediation should be performed carefully to avoid disrupting required system functionality.

---

### 5. Environment Limitations

Metasploitable2 is an intentionally vulnerable system designed for security training and testing.

Due to its legacy operating system and software components, some modern security controls, packages, and authentication mechanisms may not be supported.

Where necessary:
- Document unsupported security controls.
- Avoid applying incompatible security updates.
- Record limitations that prevent certain remediation activities.
- Consider demonstrating recommended configurations on a separate supported Linux system.

Metasploitable2 should remain isolated within the authorized lab environment. Where modern security controls cannot be implemented safely or reliably, remediation and validation should be demonstrated using a separate supported Linux system.

---

### 6. Conclusion

These recommendations provide a defensive approach to improving Linux system security.

The proposed controls focus on reducing unnecessary services, strengthening authentication, applying least privilege, maintaining software, and improving security monitoring.

All remediation activities must be documented and validated before being reported as completed.

The overall objective is to demonstrate practical Linux security hardening through systematic remediation planning, configuration improvements, and security validation.
