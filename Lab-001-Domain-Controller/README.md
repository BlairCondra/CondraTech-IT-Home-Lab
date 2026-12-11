# Lab 001: Domain Controller Deployment and DNS Configuration

**Date:** December 10, 2026  
**Project:** CondraTech IT Home Lab  
**Status:** Operational, with follow-up diagnostics pending

## Objective

Deploy and configure a Windows Server domain controller in a virtualized enterprise lab environment. Establish Active Directory, configure DNS services, and verify domain controller functionality.

## Lab Configuration

| Component | Configuration |
|---|---|
| Hypervisor | Microsoft Hyper-V |
| Operating System | Windows Server 2022 |
| Server Name | CT-DC01 |
| Domain | Condratech.test |
| Static IP Address | 192.168.50.10 |
| Subnet Mask | 255.255.255.0 |
| Server Roles | AD DS and DNS |

## Tasks Completed

- Configured a static IPv4 address.
- Installed Active Directory Domain Services.
- Promoted Windows Server to a domain controller.
- Established a new Active Directory forest and domain.
- Configured forward and reverse DNS lookup zones.
- Created a PTR record.
- Verified forward and reverse IPv4 DNS resolution.
- Diagnosed and corrected time synchronization issues.
- Verified SYSVOL and NETLOGON shares.
- Confirmed normal local DFS Replication status.

## Diagnostic Commands

| Command | Purpose |
|---|---|
| `ipconfig /all` | Verify network configuration |
| `nslookup` | Test DNS resolution |
| `nltest /dsgetdc:condratech.test` | Locate the domain controller |
| `dcdiag /q` | Identify domain controller errors |
| `dcdiag /test:DNS` | Verify DNS health |
| `w32tm /query /status` | Verify time synchronization |
| `net share` | Verify available network shares |

## Troubleshooting

### Time Synchronization

Identified an unsynchronized Windows Time Service reporting Leap Indicator 3. Investigated the Hyper-V host and virtual machine time synchronization configuration.

Verified successful synchronization with Leap Indicator 0.

### DNS Resolution

Verified successful forward and reverse IPv4 lookups. Investigated an IPv6 loopback reverse lookup timeout. Active Directory DNS diagnostics passed successfully, although the loopback timeout remains under investigation.

### DFS Replication

Investigated DFS Replication warnings recorded during initial server deployment. Confirmed SYSVOL and NETLOGON shares were available and SYSVOL reported State 4 (normal operation).

Historical event warnings require follow-up verification.

## Skills Demonstrated

- Windows Server administration
- Active Directory deployment
- DNS administration
- IPv4 networking
- Virtualization
- Command-line diagnostics
- Technical troubleshooting
- System health verification
- Technical documentation

## Results

Successfully established a functional Active Directory domain controller with verified DNS resolution, time synchronization, and essential domain shares.

This lab provides a foundation for future user management, organizational units, Group Policy, workstation integration, and cybersecurity exercises.
## Supporting Evidence

[View Lab 001 Screenshot Gallery](Screenshots/README.md)
