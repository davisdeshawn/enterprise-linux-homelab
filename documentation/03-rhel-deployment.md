# 03 — Red Hat Enterprise Linux Deployment

## Objective

Deploy and configure Red Hat Enterprise Linux 10.3 as a
command-line enterprise server for systems administration.

## Operating System Installation

- Booted the virtual machine using the verified RHEL DVD ISO.
- Completed installation using the Anaconda installer.
- Created a local administrative user.
- Booted into the installed operating system.
- Verified the operating system release and architecture.

## Command-Line Server Configuration

The initial installation included a graphical desktop
environment. The default boot target was changed to
multi-user.target to establish a command-line server
environment and reduce resource consumption.

```bash
sudo systemctl set-default multi-user.target
```

Verified the default boot target:

```bash
systemctl get-default
```

Expected output:

```text
multi-user.target
```

## Hostname Configuration

Assigned a descriptive hostname to identify the server
within the homelab infrastructure.

```bash
sudo hostnamectl set-hostname rhel10-srv01
```

Verified the configuration:

```bash
hostnamectl --static
```

## Operating System Validation

```bash
whoami
cat /etc/redhat-release
uname -r
free -h
getenforce
```

## Outcome

Successfully deployed RHEL 10.3 with a persistent hostname,
command-line boot configuration, and SELinux enforcing mode.

## Skills Demonstrated

- Enterprise Linux installation
- Linux command-line administration
- Systemd boot target configuration
- Hostname management
- Operating system validation
- Resource utilization monitoring
- SELinux status verification

## Supporting Evidence

### Systemd Boot Target Configuration

![Systemd Boot Target](../screenshots/12-systemd-boot-target-configuration.png)

### Command-Line Environment Validation

![CLI Validation](../screenshots/13-rhel-cli-environment-validation.png)

### Hostname Configuration

![Hostname Configuration](../screenshots/14-hostname-configuration.png)
