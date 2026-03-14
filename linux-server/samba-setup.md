# Samba File Server Setup

## Environment Details

### Settings and Value
- File Server: SIEM01 
- Server IP: 192.168.56.102 |
- Share Name: CompanyShare |
- Share Path: /srv/shares/company 
- Samba User: John Doe 


## Step 1 — Install Samba

**sudo apt install samba -y**


## Step 2 — Create Shared Folder

**sudo mkdir -p /srv/shares/company**
**sudo chmod 777 /srv/shares/company**


## Step 3 — Configure Samba
Edit the Samba configuration file:
**sudo nano /etc/samba/smb.conf**

Added the following at the bottom:
[CompanyShare]
   path = /srv/shares/company
   browseable = yes
   read only = no
   guest ok = no

## Step 4 — Create Samba User

**sudo pdbedit -a -u JohnDoe**

## Step 5 — Restart Samba

**sudo systemctl restart smbd**
**sudo systemctl status smbd**

## Step 6 — Test from Windows Client
1. Open File Explorer on Client1
2. In address bar type:
    \\192.168.56.102\CompanyShare

3. Enter Samba credentials when prompted
4. Verified successful access to shared folder


## Verification
- Successfully accessed CompanyShare from Client1
- Created and deleted test files to confirm read/write access
- Verified Samba service running with systemctl status smbd