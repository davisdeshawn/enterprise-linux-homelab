# 01 — Host Preparation

## Objective 

Prepare a physical Windows workstation to host an enterprise
Linux virtual machine for systems administration training
and RHCSA certification preparation.

## Physical Host Specifications

| Component | Specification |
|---|---|
| Manufacturer | Lenovo ThinkPad |
| Processor | Intel Core i7-8565U |
| Architecture | x86-64 |
| Memory | 8 GB |
| Storage | 477 GB usable capacity |
| Operating System | Windows 11 Pro |
| Hypervisor | VMware Workstation Pro 26H2 |

## Host Preparation

- Reviewed available hardware resources.
- Evaluated virtualization platform options.
- Troubleshot VMware installation conflicts.
- Installed VMware Workstation Pro.
- Organized installation media and virtual machine storage
  using PowerShell.

## Directory Provisioning

Created dedicated directories for ISO installation media
and virtual machine files.

​```powershell
New-Item -ItemType Directory -Path C:\ISOs, C:\VMs -Force
​```

## Installation Media Management

Located downloaded ISO files using PowerShell.

​```powershell
Get-ChildItem "$HOME\Downloads\*.iso"
​```

Moved the RHEL installation media into the dedicated
ISO directory.

​```powershell
Move-Item "$HOME\Downloads\rhel-10.3-x86_64-dvd.iso" -Destination "C:\ISOs\"
​```

## ISO Integrity Verification

Verified the SHA-256 checksum of the RHEL installation
media against the vendor-provided checksum.

​```powershell
Get-FileHash "C:\ISOs\rhel-10.3-x86_64-dvd.iso" -Algorithm SHA256
​```

## Outcome

Successfully prepared a Windows-based virtualization host
with organized installation media, verified RHEL installation
files, and VMware Workstation Pro.

## Skills Demonstrated

- Windows workstation administration
- PowerShell
- File and directory management
- Software installation troubleshooting
- SHA-256 integrity verification
- Virtualization host preparation
