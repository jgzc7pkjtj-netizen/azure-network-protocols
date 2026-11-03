# Azure Network Security Groups and Packet Analysis

> **Portfolio lab:** Personal training environment; not a production system.

## Overview

A networking lab using a Windows 10 VM and Ubuntu 22.04 VM on the same Azure virtual network. Wireshark and command-line tools were used to inspect traffic and explore how Network Security Group (NSG) rules affect communication.

## Tools and technologies

Microsoft Azure, Windows 10, Ubuntu 22.04, Wireshark, ICMP, SSH, DNS, DHCP, RDP, Network Security Groups

## What I did

1. Deploy Windows and Ubuntu VMs in a shared virtual network and subnet.
2. Verify connectivity and capture network packets with Wireshark.
3. Inspect traffic for ICMP, SSH, DNS, DHCP, and RDP in the lab.
4. Adjust NSG filtering rules and observe differences in connectivity; restore rules after testing.

## Selected evidence

### Network connectivity

![Network connectivity — 1](./ping.png)
![Network connectivity — 2](./ipconfig.png)

### Packet analysis

![Packet analysis — 1](./dns.png)
![Packet analysis — 2](./DHCP.png)

### Security rules

![Security rules — 1](./rule.png)
![Security rules — 2](./timeout.png)

## What I learned

Traffic captures made network protocols more concrete, while NSG testing demonstrated the difference between network reachability and security policy.

## Related work

[Back to portfolio](https://github.com/lukasparmelee/LukasParmelee)

## Security and scope

Screenshots and instructions describe a controlled learning lab. Do not reuse demonstration credentials, expose live secrets, or reproduce permissive firewall settings in production. Verify screenshots and repository history contain no active credentials before publishing.




