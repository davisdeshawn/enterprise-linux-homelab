# 04 — Network Configuration and Troubleshooting

## Objective

Establish reliable network connectivity for the RHEL server
and validate external IP, DNS, and HTTPS connectivity.

## Initial Problem

The virtual machine experienced network activation failures
after the physical host moved from a home network to a
public wireless network.

The virtual network adapter was initially configured in
bridged mode.

## Resolution

Changed the VMware virtual network adapter from Bridged
to Network Address Translation (NAT).

NAT allows the virtual machine to access external networks
through the physical host's network connection.

## Network Configuration Validation

```bash
nmcli device status
ip -br addr
ip route
```

These commands were used to verify network interface status,
IP address assignment, and routing configuration.

## Internet Connectivity Testing

```bash
ping -c 4 1.1.1.1
getent hosts redhat.com
curl -s -o /dev/null -w 'HTTP Status: %{http_code}\n' https://www.redhat.com
```

## Validation Results

| Test | Result |
|---|---|
| Network Interface | Connected |
| IP Address Assignment | Successful |
| Default Gateway | Present |
| External IP Connectivity | 0% packet loss |
| DNS Resolution | Successful |
| HTTPS Connectivity | HTTP 301 redirect |

## Troubleshooting Observation

ICMP requests to redhat.com did not receive responses.
However, DNS resolution and HTTPS requests were successful.

This demonstrated that unsuccessful ping requests do not
necessarily indicate a general connectivity failure.

## Outcome

Successfully restored network connectivity by switching
the virtual network adapter to NAT and validating
connectivity through multiple diagnostic methods.

## Skills Demonstrated

- Virtual network configuration
- Network troubleshooting
- NetworkManager administration
- IP addressing and routing validation
- DNS troubleshooting
- ICMP connectivity testing
- HTTPS connectivity validation

## Supporting Evidence

### NAT Network Configuration

![NAT Configuration](../screenshots/09-nat-network-configuration.png)

### Network Configuration Validation

![Network Validation](../screenshots/10-network-configuration-validation.png)

### Internet Connectivity Validation

![Internet Connectivity](../screenshots/15-internet-connectivity-validation.png)
