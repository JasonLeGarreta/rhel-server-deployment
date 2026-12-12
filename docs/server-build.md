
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


## 6. Deployment Objectives

- [x] Initial system assessment
- [x] Hostname and network configuration
- [x] Package and repository management
- [ ] User and group administration
- [ ] Administrative access configuration
- [ ] Storage and persistent mount validation
- [ ] Apache web server deployment
- [ ] Firewall and SELinux configuration
- [ ] Service troubleshooting
- [ ] Final system verification

## 7. Project Status

In Progress
