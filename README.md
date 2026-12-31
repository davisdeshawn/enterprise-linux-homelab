# Enterprise Linux Homelab

## Project Overview

A hands-on enterprise Linux homelab designed to develop and
demonstrate practical systems administration, infrastructure
management, virtualization, networking, security, and
troubleshooting skills.

This project uses Red Hat Enterprise Linux (RHEL) 10.3
and VMware Workstation Pro to simulate an enterprise
Linux server environment.

The lab also serves as a practical training environment
for the Red Hat Certified System Administrator (RHCSA)
certification.

## Technical Environment

| Component | Configuration |
|---|---|
| Physical Host | Lenovo ThinkPad |
| Host Operating System | Windows 11 Pro |
| Processor | Intel Core i7-8565U |
| Host Memory | 8 GB |
| Hypervisor | VMware Workstation Pro 26H2 |
| Guest Operating System | RHEL 10.3 |
| Architecture | x86_64 |
| Server Hostname | rhel10-srv01 |
| Virtual CPUs | 2 |
| Virtual Memory | 3 GB |
| Virtual Storage | 40 GB |
| Networking | NAT |
| Default Boot Target | multi-user.target |
| SELinux | Enforcing |

## Infrastructure Architecture

```text
Physical Host (Lenovo ThinkPad)
│
├── Windows 11 Pro
│
└── VMware Workstation Pro
    │
    └── RHEL10-SRV01
        ├── Red Hat Enterprise Linux 10.3
        ├── 2 vCPUs
        ├── 3 GB RAM
        ├── 40 GB Virtual Disk
        ├── NAT Networking
        ├── CLI Administration
        └── SELinux Enforcing
```

## Technical Documentation

| Phase | Documentation | Status |
|---|---|---|
| 01 | [Host Preparation](documentation/01-host-preparation.md) | Complete |
| 02 | [Virtual Machine Provisioning](documentation/02-virtual-machine-provisioning.md) | Complete |
| 03 | [RHEL Deployment](documentation/03-rhel-deployment.md) | Complete |
| 04 | [Network Troubleshooting](documentation/04-network-troubleshooting.md) | Complete |
| 05 | [System Baseline](documentation/05-system-baseline.md) | Complete |

## Skills Demonstrated

- Enterprise Linux deployment
- VMware virtualization
- PowerShell administration
- ISO integrity verification using SHA-256
- Virtual hardware provisioning
- Linux command-line administration
- Systemd configuration
- Hostname management
- Network troubleshooting
- NAT configuration
- DNS and HTTPS connectivity validation
- DNF package management
- System patch management
- Kernel version validation
- SELinux status verification
- System recovery using VMware snapshots
- Technical documentation

## Troubleshooting Case Study

During deployment, the virtual machine experienced network
connectivity failures after the physical host transitioned
to a different wireless network.

The issue was resolved by transitioning the virtual network
adapter from bridged networking to NAT.

Connectivity was subsequently validated through network
interface inspection, routing verification, ICMP testing,
DNS resolution, and HTTPS requests.

[View full troubleshooting documentation](documentation/04-network-troubleshooting.md)

## Deployment Evidence

The following screenshot demonstrates the final validated
Linux server baseline, including the persistent hostname,
updated kernel, command-line boot target, memory utilization,
and SELinux enforcing mode.

![Final System Baseline](screenshots/19-final-system-baseline-validation.png)

[View all deployment evidence](screenshots/)

## Project Roadmap

### Phase 1 — Infrastructure Deployment

- [x] Physical host preparation
- [x] Hypervisor installation
- [x] RHEL virtual machine provisioning
- [x] Command-line server configuration
- [x] Network troubleshooting
- [x] Software repository validation
- [x] System patching
- [x] Baseline snapshot
- [x] Technical documentation

### Phase 2 — Linux Systems Administration

- [ ] File and directory management
- [ ] User and group administration
- [ ] Permissions and ownership
- [ ] Process management
- [ ] System services
- [x] SSH configuration and remote administration
- [x] SSH public key authentication
- [x] SSH security hardening
- [ ] Storage management and LVM
- [ ] File system administration
- [ ] Scheduled tasks
- [ ] Firewall administration
- [ ] SELinux administration
- [ ] Bash scripting
- [ ] System troubleshooting

### Phase 3 — Infrastructure Expansion

- [ ] Multi-server Linux environment
- [ ] Infrastructure automation with Ansible
- [ ] Advanced Bash scripting
- [ ] Container administration
- [ ] Infrastructure monitoring
- [ ] Centralized logging

## Professional Background

My background includes systems administration within the
United States Air National Guard, cybersecurity experience,
and a bachelor's degree in Business Analytics and
Information Systems from the University of Mississippi.

This project builds upon my existing IT infrastructure
experience by developing practical enterprise Linux
administration skills.

## Certification Objective

Red Hat Certified System Administrator (RHCSA) — In Progress

## Project Status

Active — Enterprise Linux infrastructure deployment,
secure remote administration, and SSH security hardening
completed.

Linux systems administration training and RHCSA
certification preparation are in progress.
## Phase 2 — SSH Remote Administration and Security Hardening

**Status: Completed**

Configured, troubleshot, and hardened secure remote
administrative access to a RHEL 10.3 enterprise Linux server.

### Implementation Highlights

- OpenSSH server and client package validation
- Systemd service management
- Firewalld configuration validation
- Windows-to-Linux remote administration using PuTTY and OpenSSH
- SSH host key fingerprint verification
- Network and authentication troubleshooting
- ED25519 public key authentication
- SSH file permissions and SELinux context validation
- Disabled password-based SSH authentication
- Disabled direct remote root login
- Post-hardening authentication testing
- VMware hardened system recovery snapshot

### Security Validation

| Validation | Result |
|---|---|
| SSH service active and enabled | Passed |
| SSH configuration syntax | Passed |
| Public key authentication | Passed |
| Password authentication rejection | Passed |
| Remote root login disabled in configuration | Passed |
| Hardened recovery snapshot | Completed |


## Technical Documentation

| Phase | Documentation | Status |
|---|---|---|
| 01 | [Host Preparation](documentation/01-host-preparation.md) | Complete |
| 02 | [Virtual Machine Provisioning](documentation/02-virtual-machine-provisioning.md) | Complete |
| 03 | [RHEL Deployment](documentation/03-rhel-deployment.md) | Complete |
| 04 | [Network Troubleshooting](documentation/04-network-troubleshooting.md) | Complete |
| 05 | [System Baseline](documentation/05-system-baseline.md) | Complete |
| 06 | [SSH Remote Access and Security Hardening](documentation/02-ssh-remote-access-and-hardening.md) | Complete |

### Implementation Evidence

![Hardened SSH Authentication](screenshots/30b-hardened-ssh-key-authentication.png)

![Password Authentication Rejection](screenshots/30c-ssh-password-authentication-denied.png)
