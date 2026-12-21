# 05 — Enterprise Linux System Baseline

## Objective

Establish a registered, updated, validated, and recoverable
enterprise Linux server baseline.

## Red Hat Subscription Registration

Registered the server using a Red Hat Developer Subscription
to enable access to official software repositories.

```bash
sudo subscription-manager register
```

## Repository Validation

```bash
sudo dnf repolist
```

Verified the availability of:

- RHEL 10 BaseOS
- RHEL 10 AppStream

## System Patch Management

Checked for available software updates and installed
updated system packages.

```bash
sudo dnf check-update
sudo dnf upgrade -y
sudo reboot
```

The update transaction completed successfully and included
kernel, OpenSSH, OpenSSL, Python, Podman, Vim, RPM, and
system logging packages.

## Recovery Snapshot

Created a VMware snapshot named:

RHEL10-Clean-Baseline

The snapshot establishes a recovery point before performing
additional Linux administration exercises.

## Final System Validation

```bash
hostnamectl --static
uname -r
systemctl get-default
cat /etc/redhat-release
free -h
getenforce
```

## Baseline Results

| Component | Verified Result |
|---|---|
| Hostname | rhel10-srv01 |
| Operating System | RHEL 10.3 |
| Architecture | x86_64 |
| Kernel | 6.12.0-264.28.1.el10_3.x86_64 |
| Default Boot Target | multi-user.target |
| Memory Usage | 535 MiB |
| Available Memory | 2.1 GiB |
| Swap | 3 GiB |
| SELinux | Enforcing |
| Software Repositories | BaseOS and AppStream |
| Network Connectivity | Verified |
| Recovery Snapshot | Created |

## Outcome

Established a functional enterprise Linux server baseline
with official repository access, updated system packages,
persistent configuration, and a recovery snapshot.

## Skills Demonstrated

- Red Hat subscription management
- DNF package management
- Linux patch management
- Kernel version validation
- System configuration baselining
- SELinux validation
- Virtual machine recovery planning

## Supporting Evidence

### Red Hat Repository Validation

![Repository Validation](../screenshots/16-rhel-repository-validation.png)

### System Package Updates

![Package Updates](../screenshots/17-system-package-update.png)

### VMware Recovery Snapshot

![Baseline Snapshot](../screenshots/18-baseline-snapshot.png)

### Final System Baseline Validation

![Final System Validation](../screenshots/19-final-system-baseline-validation.png)
