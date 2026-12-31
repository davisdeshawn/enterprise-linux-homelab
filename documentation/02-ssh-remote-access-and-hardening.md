# SSH Remote Access and Security Hardening

## Project Overview

This implementation establishes secure remote administration
of a Red Hat Enterprise Linux (RHEL) 10.3 server from a
Windows administrative workstation.

The objective is to configure, troubleshoot, validate, and
harden OpenSSH in a simulated enterprise Linux environment
while developing practical systems administration skills
and preparing for the RHCSA certification.

## Technical Environment

| Component | Configuration |
|---|---|
| Physical Host | Lenovo ThinkPad |
| Host Operating System | Windows 11 Pro |
| Hypervisor | VMware Workstation Pro |
| Guest Operating System | RHEL 10.3 |
| Server Hostname | rhel10-srv01 |
| Network Configuration | VMware NAT |
| Network Interface | ens160 |
| SSH Port | TCP 22 |
| SSH Clients | PuTTY and Windows OpenSSH |
| Authentication | ED25519 Public Key |
| Firewall | firewalld |
| SELinux | Enforcing |

## 1. OpenSSH Package and Service Validation

Verified the installation of OpenSSH server and client
packages.

    rpm -q openssh-server
    rpm -q openssh-clients

Verified SSH service availability and startup persistence.

    systemctl status sshd
    systemctl is-enabled sshd
    systemctl is-active sshd

Confirmed that the SSH service was active and enabled.

## 2. Firewall and Network Validation

Verified the active firewall configuration and confirmed
that SSH traffic was permitted.

    sudo firewall-cmd --state
    sudo firewall-cmd --get-active-zones
    sudo firewall-cmd --query-service=ssh
    sudo firewall-cmd --list-all

Validated network addressing, routing, and listening ports.

    ip -br addr
    ip route
    sudo ss -tlnp | grep ':22'

Verified TCP connectivity from Windows PowerShell.

    Test-NetConnection 192.168.225.128 -Port 22

## 3. Remote Administration

Successfully established remote administrative sessions
using:

- PuTTY
- Windows PowerShell OpenSSH client

Verified the server's ED25519 host key fingerprint before
accepting the connection.

    sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

Validated remote session identity and connectivity.

    whoami
    hostname
    echo "$SSH_CONNECTION"
    cat /etc/redhat-release

## 4. SSH Troubleshooting

Several connectivity and authentication issues were
encountered during implementation.

### Authentication Timeouts

SSH connections initially experienced authentication
timeouts and temporary source address penalties.

Diagnostic commands included:

    sudo journalctl -u sshd -n 40 --no-pager
    systemctl status sshd
    sudo ss -tlnp
    ssh -v

SSH service logs and verbose client output were used to
investigate connection failures.

Successful remote authentication was subsequently
established.

### VPN-Related Connectivity Issue

Host-to-guest SSH connectivity was interrupted while
using a VPN with restricted LAN access.

Troubleshooting included:

- Network interface validation
- Routing table inspection
- VMware NAT gateway connectivity testing
- External network connectivity testing
- Windows TCP port testing
- SSH service validation

The RHEL server maintained connectivity to its NAT
gateway and external network destinations.

Connectivity between the Windows host and RHEL server
was subsequently restored after changing network and
VPN conditions.

VPN LAN restrictions were identified as a likely
contributing factor, although the root cause was not
independently confirmed.

## 5. ED25519 Public Key Authentication

Generated an ED25519 SSH key pair on the Windows
administrative workstation.

    ssh-keygen -t ed25519 -C "thinkpad-rhel-homelab"

The public key was deployed to the RHEL server.

The private key remained on the Windows workstation
and was protected by a passphrase.

### SSH File Permissions

| Resource | Permission |
|---|---|
| ~/.ssh | 700 |
| ~/.ssh/authorized_keys | 600 |

Verified file ownership, permissions, and SELinux
security contexts.

    ls -ld ~/.ssh
    ls -l ~/.ssh/authorized_keys
    ls -ldZ ~/.ssh
    ls -lZ ~/.ssh/authorized_keys

Successfully validated public key authentication using
the Windows OpenSSH client.

## 6. SSH Security Hardening

Created a dedicated SSH configuration drop-in file
instead of directly modifying the vendor-provided
configuration.

Configuration file:

    /etc/ssh/sshd_config.d/00-hardening.conf

The following security settings were implemented:

    PermitRootLogin no
    PasswordAuthentication no
    PubkeyAuthentication yes
    KbdInteractiveAuthentication no

### Security Configuration Changes

| Setting | Before | After |
|---|---|---|
| Direct Root Login | Without password | Disabled |
| Password Authentication | Enabled | Disabled |
| Public Key Authentication | Enabled | Enabled |
| Keyboard-Interactive Authentication | Disabled | Disabled |
| SSH Port | 22 | 22 |

These changes reduce exposure to password-based attacks
and prevent direct remote root authentication while
maintaining authorized administrative access.

Validated configuration syntax before applying changes.

    sudo sshd -t

Verified the effective SSH configuration.

    sudo sshd -T

Reloaded the SSH service.

    sudo systemctl reload sshd

Existing administrative access was maintained during
the configuration change to reduce the risk of
administrative lockout.

## 7. Post-Hardening Security Validation

### Successful Public Key Authentication

Established a new SSH connection from Windows
PowerShell using public key authentication.

    ssh -o PreferredAuthentications=publickey ddavis@192.168.225.128

Result: Successful authentication.

### Password Authentication Rejection

Attempted an SSH connection with public key
authentication disabled.

    ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password ddavis@192.168.225.128

Result: Permission denied.

The rejection confirmed that password-based SSH
authentication was no longer permitted.

### Validation Summary

| Security Test | Result |
|---|---|
| SSH Service Active | Passed |
| SSH Service Enabled | Passed |
| Configuration Syntax Validation | Passed |
| Public Key Authentication | Passed |
| Password Authentication Rejection | Passed |
| Direct Root Login Disabled in Configuration | Passed |
| Remote Administrative Access | Passed |

## 8. System Recovery and Snapshot Management

Created a VMware snapshot following successful
implementation and validation.

Snapshot name:

    RHEL10-SSH-Hardened

The original baseline snapshot was retained.

### Recovery Points

| Snapshot | Purpose |
|---|---|
| RHEL10-Clean-Baseline | Original configured RHEL environment |
| RHEL10-SSH-Hardened | Validated SSH security configuration |

These snapshots provide recovery points for future
configuration changes and Linux administration labs.

## 9. Implementation Evidence

### SSH Security Hardening Configuration

![SSH Security Hardening](../screenshots/29-ssh-security-hardening-configuration.png)

### SSH Service Reload and Validation

![SSH Service Validation](../screenshots/30a-ssh-service-reload-validation.png)

### Successful Public Key Authentication

![Public Key Authentication](../screenshots/30b-hardened-ssh-key-authentication.png)

### Password Authentication Rejection

![Password Authentication Rejection](../screenshots/30c-ssh-password-authentication-denied.png)

### Hardened System Snapshot

![Hardened VMware Snapshot](../screenshots/31-ssh-hardened-system-snapshot.png)

## 10. Skills Demonstrated

- Enterprise Linux Systems Administration
- OpenSSH Administration
- Remote Server Administration
- ED25519 Public Key Authentication
- Linux File Ownership and Permissions
- SELinux Security Contexts
- Firewalld Administration
- Systemd Service Management
- Network Connectivity Troubleshooting
- System Log Analysis
- SSH Security Hardening
- Configuration Change Validation
- VMware Snapshot Management
- Technical Documentation

## Project Status

**Completed**

Secure Windows-to-Linux remote administration has been
successfully implemented, hardened, and validated.

Future enhancements may include additional administrative
workstations, centralized authentication, automation,
and secure remote connectivity through a private VPN.
