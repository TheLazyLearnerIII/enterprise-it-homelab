# Active Directory Setup Guide

## Details
Donain Name: corp.local
Domain Controller: DC01
DC01 IP Address: 192.168.56.10
DHCP Range: 192.168.56.100 - 192.168.56.200
DNS Server: 192.168.56.10
Network: 192.168.56.0/24

## Step 1 - Windows Server 2022 Installation 
1. Downloaded evaluation ISO from Microsoft Evaluation Center
2. Created VM in VirtualBox with 2GB RAM, 2 CPUs, 50GB disk
3. Separated ISO to IDE controller, VHD to SATA controller
4. Installed Windows Server 2022 Standard Evaluation (Desktop Experience)
5. Set static IP: 192.168.56.10

## Step 2 — Active Directory Installation
1. Installed ADDS and DNS roles via Server Manager
2. Promoted server to Domain Controller
3. Created new forest with root domain: corp.local
4. Configured DNS to point to 127.0.0.1

## Step 3 — DHCP Configuration
1. Installed DHCP Server role
2. Created scope: 192.168.56.100 – 192.168.56.200
3. Set default gateway: 192.168.56.1
4. Set DNS server: 192.168.56.10
5. Authorized DHCP server in Active Directory

## Step 4 — Organizational Units
Created the following OU structure:
- IT
- HR
- Finance
- Workstations
- Servers

## Step 5 — Users and Security Groups
Name: John Smith, Sarah Jones, Mike Brown, Lisa Davis, Tom Wilson
Username: jsmith, sjones, mbrown, ldavis, twilson
OU: IT, HR, HR, Finance, Finance
Security Group: IT-Admins, HR-Users, HR-Users, Finance-Users, Finance-users

## Step 6 — Group Policy Objects

### Password Policy
- Linked to: Default Domain Policy
- Minimum password length: 12 characters
- Password complexity: Enabled
- Account lockout threshold: 5 attempts
- Account lockout duration: 30 minutes

### Desktop Lockout Policy
- Linked to: Workstations OU
- Screen saver timeout: 600 seconds (10 minutes)
- Password protect screen saver: Enabled

### Restrict Control Panel
- Linked to: HR and Finance OUs
- Prohibit access to Control Panel and PC Settings: Enabled

## Step 7 — Domain Join
1. Created Windows 10 Pro VM (Client1)
2. Set DNS to 192.168.56.10
3. Joined domain corp.local using CORP\Administrator credentials
4. Verified domain login with AD user accounts