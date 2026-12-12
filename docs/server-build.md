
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

## 4. Deployment Objectives

- [x] Initial system assessment
- [ ] Hostname and network configuration
- [ ] Package and repository management
- [ ] User and group administration
- [ ] Administrative access configuration
- [ ] Storage and persistent mount validation
- [ ] Apache web server deployment
- [ ] Firewall and SELinux configuration
- [ ] Service troubleshooting
- [ ] Final system verification

## 5. Project Status

In Progress
