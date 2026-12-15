# Lab 002 - Domain Workstation and User Authentication

## Objective
Configure a Windows 11 Enterprise workstation, integrate it into an Active Directory domain, and troubleshoot network connectivity and user authentication.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Microsoft Hyper-V |
| Domain Controller | CT-DC01 |
| Workstation | CT-PC01 |
| Domain | CondraTech.test |
| Virtual Switch | Condra Lab (Private) |
| Server IP | 192.168.50.10 |
| DHCP Scope | 192.168.50.100 - 192.168.50.200 |

## Tasks Completed

- Installed Windows 11 Enterprise Evaluation.
- Enabled virtual TPM 2.0.
- Installed and authorized the DHCP Server role.
- Configured a DHCP scope using PowerShell.
- Configured DNS options for domain clients.
- Verified network connectivity and DNS resolution.
- Joined CT-PC01 to the Active Directory domain.
- Created an Employees organizational unit.
- Created a domain user account.
- Successfully authenticated as a domain user.

## Troubleshooting

### DHCP Address Assignment Failure
The workstation initially received an APIPA address of 169.254.92.12 because it could not obtain a DHCP lease.

After installing and configuring the DHCP Server role, the workstation successfully obtained 192.168.50.100.

### Remote Desktop Authentication
Hyper-V Enhanced Session Mode caused remote sign-in permission errors for the standard domain user.

Successful domain authentication was subsequently verified using the whoami command.

## Commands Used

- ipconfig /all
- ipconfig /renew
- Get-DhcpServerv4Scope
- Add-DhcpServerv4Scope
- Set-DhcpServerv4OptionValue
- ping
- nslookup
- nltest
- whoami

## Skills Demonstrated

- Active Directory administration
- DHCP and DNS configuration
- Windows workstation deployment
- PowerShell administration
- Network troubleshooting
- Domain authentication
- Technical documentation

## Status

Domain workstation deployment and user authentication completed successfully.

Further security and permissions testing is planned.

## Supporting Evidence

### Active Directory Administration
- [Domain User Creation](lab%20002/01-create-domain-user.png)
- [User Creation Summary](lab%20002/03-user-creation-summary.png)
- [Password Reset](lab%20002/04-reset-user-password.png)
- [Domain User Verification](lab%20002/06-verify-domain-users.png)

### Complete Lab Documentation
The screenshot collection includes workstation deployment, DHCP troubleshooting, DNS verification, domain integration, authentication errors, and successful domain user authentication.

[View All Lab 002 Screenshots](lab%20002/)
