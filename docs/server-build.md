
# Enterprise Linux Server Build

## 1. Project Overview

This project demonstrates the deployment, configuration,
security, and administration of an enterprise Linux server
designed to support an internal business application.

## 2. Lab Environment

| Component | Specification |
|---|---|
| Operating System | Rocky Linux 10.1 |
| Platform Compatibility | Red Hat Enterprise Linux 10 |
| Hostname | serverb |
| Architecture | x86_64 |
| Kernel | 6.12.0-124.8.1.el10_1.x86_64 |
| CPU | 1 vCPU |
| Available System Memory | 1.7 GiB total usable RAM |
| Primary Disk | 20 GiB |
| Swap | 2 GiB |
| Storage Management | LVM |

## 3. Initial System Assessment

Before implementing configuration changes, an initial
system assessment was performed to establish the server's
operating environment and resource utilization.

### Commands Executed

```bash
hostname
id
pwd
cat /etc/os-release
uname -r
lscpu
free -h
lsblk
df -h
```

### Filesystem Utilization

| Mount Point | Capacity | Utilization |
|---|---|---|
| / | 17 GiB | 12% |
| /boot | 960 MiB | 21% |
| /projects | 536 MiB | 8% |
| /reports | 845 MiB | 1% |

### Assessment Results

- Operating system and kernel successfully identified.
- CPU and memory resources verified.
- Existing LVM storage identified.
- Mounted filesystems verified.
- No immediate storage capacity concerns identified.
- No immediate memory pressure observed.


## 4. Network Configuration and Verification

The existing network configuration was assessed and
validated using NetworkManager and Linux networking tools.

### Network Configuration

| Component | Configuration |
|---|---|
| Hostname | serverb |
| Primary Interface | enp0s3 |
| Primary IPv4 | 10.0.2.15/24 |
| Secondary Interface | enp0s8 |
| Secondary IPv4 | 192.168.56.104/24 |
| Default Gateway | 10.0.2.2 |
| Network Manager | NetworkManager |

### Verification Results

- Both Ethernet interfaces are operational.
- Default gateway connectivity verified.
- External network connectivity verified.
- DNS name resolution verified.
- All ping tests completed with 0% packet loss.
- Existing network configuration required no changes.

### Verification Evidence

![Network Verification](../screenshots/02-network-configuration.png)



## 5. Package and Repository Management

The server's software repositories were assessed and
validated using DNF and RPM package management tools.

### Enabled Repositories

- Rocky Linux 10 - BaseOS
- Rocky Linux 10 - AppStream
- Rocky Linux 10 - Extras

### Verification Results

- Repository metadata successfully refreshed.
- Package information successfully retrieved.
- Apache HTTP Server installation verified.
- Installed release: 2.4.63-4.el10_1.3
- Available release: 2.4.63-13.el10_3.9
- Available Apache update identified for deployment.

### Verification Evidence

![Package Management](../screenshots/03-package-management.png)


## 6. User and Group Administration

Implemented role-based access control using Linux user
accounts, supplementary groups, directory ownership,
and filesystem permissions.

### User and Group Configuration

| User | Group | Role |
|---|---|---|
| sysadmin | itadmins | System administrator |
| developer | appdevelopers | Application developer |
| auditor | auditors | Read-only auditor |

### Directory Permissions

| Directory | Group | Mode |
|---|---|---|
| /srv/admin | itadmins | 2770 |
| /srv/application | appdevelopers | 2770 |
| /srv/audit | auditors | 2750 |

The setgid bit was configured to ensure newly created
files inherit the appropriate directory group.

### Verification Results

- User accounts and group memberships verified.
- Directory ownership and permissions verified.
- Authorized file creation successful.
- Auditor write access correctly denied.
- Unauthorized directory access correctly denied.
- Group ownership inheritance verified.

These configurations demonstrate the principle of
least privilege by restricting access according to
assigned business roles.

### Verification Evidence

![User Administration](../screenshots/04-user-administration.png)

![Directory Permissions](../screenshots/04b-directory-permissions.png)

![Access Verification](../screenshots/04c-access-verification.png)  ## 


7. Administrative Access and SSH Security

Implemented secure remote administration and role-based administrative access.

### Configuration

- Configured group-based sudo privileges for the `itadmins` group.
- Validated sudoers configuration using `visudo`.
- Restricted administrative privileges for developer and auditor accounts.
- Configured Ed25519 SSH key-based authentication.
- Applied appropriate file permissions, ownership, and SELinux contexts.
- Disabled direct root SSH login.
- Disabled password and keyboard-interactive SSH authentication.

### Verification

- Validated and reloaded the SSH configuration.
- Confirmed the SSH service was active.
- Successfully established a remote connection from Windows PowerShell.
- Verified administrative privilege escalation using `sudo whoami`.

### Screenshot Evidence

**SSH Security Configuration**

![SSH Security](../screenshots/05-ssh-security.png)

**Remote SSH and Sudo Verification**

![SSH Verification](../screenshots/05b-ssh-verification.png).  

**Status: Complete** 

 
## 8. Storage and LVM Configuration

Configured dedicated application storage using
Logical Volume Manager (LVM).

### Configuration

- Utilized the existing vgprojects volume group.
- Created a 1 GB logical volume named lvapplication.
- Formatted the logical volume with XFS.
- Mounted the filesystem at /srv/appdata.
- Configured persistent mounting using UUID in /etc/fstab.

### Verification

- Verified logical volume allocation using lvs.
- Verified the active mount using findmnt.
- Confirmed filesystem capacity and type using df -hT.
- Verified the persistent mount configuration.

### Screenshot Evidence

![Storage Configuration](../screenshots/06-storage-configuration.png)

**Status: Complete** 


## 9. Web Server Deployment

Deployed an Apache HTTP server on Rocky Linux.

### Configuration

- Installed the Apache HTTP server package.
- Enabled the service to start automatically at boot.
- Configured the ServerName directive.
- Created a custom HTML landing page.

### Troubleshooting

- Identified an HTTP 403 Forbidden error.
- Reviewed Apache error logs and file permissions.
- Corrected index.html permissions from 640 to 644.
- Resolved the issue without disabling SELinux.

### Verification

- Validated Apache configuration syntax.
- Confirmed the service was enabled and active.
- Verified HTTP port 80 was listening.
- Confirmed successful local HTTP access using curl.

### Screenshot Evidence

![Web Server Deployment](../screenshots/07-web-server-deployment.png)

**Status: Complete**


## 10. Firewall and SELinux Configuration

Verified network access and SELinux security controls
for the Apache web server.

### Configuration and Verification

- Confirmed firewalld was active.
- Verified HTTP access in the public firewall zone.
- Confirmed the HTTP firewall rule was permanent.
- Verified SELinux was operating in enforcing mode.
- Confirmed the httpd_sys_content_t security context.
- Successfully accessed the web server from Windows.

### Screenshot Evidence

**Firewall and SELinux Verification**

![Security Verification](../screenshots/08-firewall-selinux.png)

**Remote Web Server Access**

![Remote Web Access](../screenshots/08b-remote-web-access.png)

**Status: Complete** 


## 11. Troubleshooting and Issue Resolution

Identified, diagnosed, and resolved technical issues
encountered during server deployment.

### Incident 1: SSH Authentication Timeout

- Issue: Initial SCP connection timed out.
- Diagnosis: Reviewed SSH service logs using journalctl.
- Resolution: Retried authentication within the
  configured login grace period.
- Verification: Successfully transferred the public key
  and established key-based SSH access.

### Incident 2: Apache ServerName Warning

- Issue: Apache could not determine its fully
  qualified domain name.
- Resolution: Configured the ServerName directive
  in /etc/httpd/conf.d/servername.conf.
- Verification: Apache configuration returned Syntax OK.

### Incident 3: HTTP 403 Forbidden

- Issue: Apache denied access to the custom webpage.
- Diagnosis: Reviewed Apache error logs, file
  permissions, and SELinux contexts.
- Root Cause: index.html permissions were set to 640,
  preventing Apache from reading the file.
- Resolution: Corrected file permissions to 644.
- Verification: Confirmed successful local and remote
  HTTP access while maintaining SELinux enforcement.

**Status: Complete**  


## 12. Final System Verification

Completed final operational verification of the
enterprise Linux server deployment.

### Verification Results

- Operating system: Rocky Linux 10.1.
- SSH, Apache, and firewalld active and enabled.
- SELinux operating in enforcing mode.
- Application storage successfully mounted.
- Permanent HTTP firewall access verified.
- HTTP response status: 200 OK.
- Zero failed systemd services.

### Final Issue Resolution

Identified a kdump service failure caused by
unreserved crash kernel memory. Disabled kdump
because crash-dump collection was outside the
scope of this lab deployment.

### Screenshot Evidence

![Final System Verification](../screenshots/10-final-system-verification.png)

**Status: Complete**




## 13. Deployment Objectives

- [x] Initial system assessment
- [x] Hostname and network configuration
- [x] Package and repository management
- [x] User and group administration
- [x] Administrative access configuration
- [x] Storage and persistent mount validation
- [x] Apache web server deployment
- [x] Firewall and SELinux configuration
- [x] Service troubleshooting
- [x] Final system verification

## 14. Project Status

**Status: Complete**

All deployment objectives have been completed
and verified successfully.
