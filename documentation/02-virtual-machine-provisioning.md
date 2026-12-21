# 02 — Virtual Machine Provisioning
 
## Objective

Provision an enterprise Linux virtual server using VMware
Workstation Pro for hands-on Linux systems administration,
infrastructure management, and RHCSA preparation.

## Virtual Machine Specifications

| Component | Configuration |
|---|---|
| Virtual Machine Name | RHEL10-SRV01 |
| Hypervisor | VMware Workstation Pro 26H2 |
| Guest Operating System | RHEL 10.3 |
| Architecture | x86_64 |
| Virtual CPUs | 2 |
| Allocated Memory | 3 GB |
| Virtual Disk | 40 GB |
| Disk Controller | NVMe |
| Hardware Compatibility | Workstation 25H2 or later |
| Initial Network Mode | Bridged |
| Final Network Mode | NAT |
| Storage Location | C:\VMs\RHEL10-SRV01 |

## Provisioning Procedure

1. Created a new virtual machine using VMware Workstation Pro.
2. Selected Red Hat Enterprise Linux 10 as the guest OS.
3. Assigned CPU, memory, and virtual storage resources.
4. Attached the verified RHEL 10.3 x86_64 DVD ISO.
5. Configured the virtual network adapter.
6. Powered on the virtual machine and initiated installation.

## Resource Allocation

The physical host contains 8 GB of RAM. The virtual machine
was allocated 3 GB of RAM and two virtual CPUs to balance
guest operating system performance with host resource
availability.

A 40 GB virtual disk was provisioned to support operating
system installation, package management, and future
storage administration exercises.

## Infrastructure Architecture

```text
Lenovo ThinkPad
    Windows 11 Pro
        VMware Workstation Pro 26H2
            RHEL10-SRV01
                RHEL 10.3 x86_64
                2 vCPUs
                3 GB RAM
                40 GB Virtual Disk
                NAT Network Adapter
```

## Outcome

Successfully provisioned a virtual server capable of
supporting enterprise Linux administration exercises.

## Skills Demonstrated

- Virtual machine provisioning
- Hypervisor configuration
- Virtual hardware configuration
- CPU and memory resource allocation
- Virtual storage provisioning
- Virtual network configuration
- Enterprise infrastructure deployment

## Supporting Evidence

### VMware Network Adapter Configuration

![VMware NAT Configuration](../screenshots/09-nat-network-configuration.png)
