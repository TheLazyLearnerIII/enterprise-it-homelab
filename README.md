# Enterprise IT Home Lab

A multi-VM enterprise environment built to simulate real-world 
IT infrastructure including Active Directory, DNS, DHCP, SIEM 
monitoring, and Linux file server administration.

## Architecture

| VM | OS | Role | IP Address |
|----|----|------|------------|
| DC01 | Windows Server 2022 | Domain Controller, DNS, DHCP | 192.168.56.10 |
| Client1 | Windows 10 Pro | Domain Member Workstation | 192.168.56.101 |
| SIEM01 | Ubuntu Server 22.04 | Splunk SIEM + File Server | 192.168.56.102 |

**Network:** VirtualBox Host-Only Network `192.168.56.0/24`


## Technologies Used
- VirtualBox 7.0
- Windows Server 2022 Standard Evaluation
- Windows 10 Pro
- Ubuntu Server 22.04
- Active Directory Domain Services
- DNS & DHCP
- Group Policy Objects (GPO)
- Splunk Enterprise (Free)
- Splunk Universal Forwarder
- Samba
- Lynis
- OpenSSH

## What Was Built

### Phase 1 — Active Directory Environment
- Deployed Windows Server 2022 domain controller
- Created domain `corp.local` with AD DS, DNS, and DHCP
- Structured Active Directory with OUs: IT, HR, Finance, 
  Workstations, Servers
- Created user accounts and security groups across departments
- Configured Group Policy Objects:
  - Password policy (12 char min, lockout after 5 attempts)
  - Screen lock policy for workstations (10 min timeout)
  - Control Panel restriction for HR and Finance users
- Joined Windows 10 Pro client to domain and validated 
  user authentication

### Phase 2 — Splunk SIEM Monitoring
- Deployed Ubuntu Server 22.04 as dedicated SIEM server
- Installed Splunk Enterprise and configured receiving on port 9997
- Deployed Splunk Universal Forwarder on DC01 and Client1
- Configured Windows Event Log monitoring across all endpoints
- Validated detection of:
  - Failed logins (EventCode 4625)
  - Account lockouts (EventCode 4740)
  - New user creation (EventCode 4720)

### Phase 3 — Linux File Server & SSH Hardening
- Configured Samba file server on Ubuntu for cross-platform 
  file sharing between Linux and Windows machines
- Verified file share access from Windows 10 domain client
- Hardened SSH configuration:
  - Changed default port from 22 to 2222
  - Disabled root login
  - Enforced key-based authentication only
  - Set MaxAuthTries to 3
  - Set LoginGraceTime to 30 seconds
- Generated ED25519 SSH key pair on host machine
- Successfully connected to SIEM01 via SSH key from Windows PC
- Ran Lynis security audit achieving baseline score of 64
- Implemented security hardening improvements
- Re-ran Lynis audit confirming improved score of 66


## Skills Demonstrated

**Active Directory & Windows Server**
- Installed and configured Windows Server 2022 with Desktop Experience
- Promoted server to Domain Controller and created forest/domain
- Designed OU structure mirroring a real enterprise organization
- Created users, security groups, and role-based access controls
- Configured and enforced Group Policy Objects
- Joined Windows client to Active Directory domain
- Configured DNS and DHCP on Windows Server

**SIEM & Security Monitoring**
- Deployed Splunk Enterprise on Linux as centralized SIEM
- Configured Universal Forwarders on Windows endpoints
- Created Windows Event Log inputs for security monitoring
- Detected and validated real security events in Splunk
- Simulated failed logins, account lockouts, and privilege changes

**Linux Administration**
- Installed and configured Ubuntu Server 22.04
- Managed file permissions with chmod
- Configured network interfaces and DNS resolution
- Installed and managed services via command line
- Configured Samba for cross-platform file sharing
- Hardened SSH configuration and implemented key-based auth
- Performed security auditing with Lynis

**Virtualization & Networking**
- Built and managed multiple VMs in VirtualBox
- Configured Host-Only networking for isolated lab environment
- Troubleshot storage controller conflicts (SATA vs IDE)
- Configured static IPs and network adapters across VMs

## Project Structure
```
homelab/
├── README.md
├── network-diagram.png
├── troubleshooting.md
├── active-directory/
│   ├── setup-guide.md
│   ├── gpo-configs.md
│   ├── ou-structure.md
│   └── screenshots/
├── splunk-siem/
│   ├── setup-guide.md
│   ├── splunk-queries.md
│   └── screenshots/
└── linux-server/
    ├── samba-setup.md
    ├── ssh-hardening.md
    └── screenshots/
```

## Resume Bullet Points
```
Enterprise IT Home Lab
VirtualBox · Windows Server 2022 · Active Directory · Splunk · Ubuntu · Samba

- Designed and deployed a multi-VM enterprise environment with Active 
  Directory domain controller, Windows 10 client, and Ubuntu SIEM/file 
  server on a segmented Host-Only network

- Configured Active Directory with OUs, security groups, and GPOs 
  enforcing password policies, account lockout, screen lock, and 
  Control Panel restrictions for standard users

- Deployed Splunk Enterprise SIEM on Ubuntu Server with Universal 
  Forwarders on all endpoints, enabling centralized log monitoring 
  and validated detection of failed logins (4625), account lockouts 
  (4740), and new user creation (4720)

- Configured Samba file server on Ubuntu enabling cross-platform file 
  sharing between Linux and Windows domain machines

- Hardened Ubuntu SSH by changing default port, disabling root login, 
  enforcing key-based authentication, and improving Lynis security 
  audit score from 64 to 66

- Documented full environment on GitHub including architecture, 
  configuration guides, and troubleshooting log covering 23 real-world 
  issues resolved during build
```