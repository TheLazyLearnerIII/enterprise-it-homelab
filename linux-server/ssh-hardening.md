# SSH Hardening

## Information
SSH hardening reduces the attack surface of the server by 
restricting how users can connect. These changes were applied 
to SIEM01 (Ubuntu Server 22.04).

## Changes Made to /etc/ssh/sshd_config

| Setting | Before | After | Reason |
|---------|--------|-------|--------|
| Port | 22 | 2222 | Reduce automated SSH scanning |
| PermitRootLogin | yes | no | Prevent direct root access |
| PasswordAuthentication | yes | no | Enforce key-based auth only |
| MaxAuthTries | 6 | 3 | Limit brute force attempts |
| LoginGraceTime | 120 | 30 | Reduce login timeout window |
| PubkeyAuthentication | no | yes | Enable SSH key authentication |

## SSH Key Setup

### Generate Key Pair on Windows Host
**ssh-keygen -t jo25519 -C "homelab-key" -f "C:\Users\John Doe\Desktop\homelab-key"**

### Copy Public Key to SIEM01
**mkdir -p ~/.ssh**
**nano ~/.ssh/authorized_keys**

# Paste public key here
**chmod 700 ~/.ssh**
**chmod 600 ~/.ssh/authorized_keys**

### Connect Using Key
**ssh -i "C:\Users\John Doe\Desktop\homelab-key" -p 2222 John@192.168.56.102**

## Verification Tests

### Test 1 — Key Authentication Works
**ssh -i "C:\Users\John Doe\Desktop\homelab-key" -p 2222 John@192.168.56.102**

**Result** Connected successfully without password ✅


### Test 2 — Password Login Blocked
**ssh -p 2222 john@192.168.56.102**

**Result:** Permission denied (publickey) ✅

### Test 3 — Root Login Blocked
**ssh -p 2222 root@192.168.56.102**

**Result:** Permission denied ✅

## Lynis Security Audit

### Baseline Score (Before Hardening)
**Hardening Index: 64**
- Fresh Ubuntu Server installation
- Default SSH configuration
- No additional hardening applied

### Post-Hardening Score (After)
- **Hardening Index: 66**

### Hardening Improvements Applied
- Disabled unused filesystems (cramfs, freevxfs, jffs2, hfs, 
  hfsplus, squashfs, udf)
- Hardened cron directory permissions
- Secured shared memory in /etc/fstab
- Enabled automatic security updates
- Hardened kernel parameters via sysctl:
  - Enabled IP spoofing protection
  - Disabled ICMP broadcast requests
  - Disabled source packet routing
  - Enabled SYN attack protection
  - Disabled IPv6