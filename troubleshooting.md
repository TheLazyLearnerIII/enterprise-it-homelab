# Troubleshooting Log


## Active Directory Issues

### Issue 1 — "Microsoft License Terms" Error on Boot
**Symptom:** Windows installer showed license terms error 
immediately on boot
**Cause:** ISO attached under SATA controller instead of IDE
**Resolution:** 
- Removed ISO from SATA controller
- Added IDE (PIIX4) controller
- Attached ISO to IDE controller
- Kept VHD on SATA (AHCI) controller


### Issue 2 — ISO Boot Loop
**Symptom:** After first restart installer kept looping back 
to beginning instead of continuing installation
**Cause:** VM booting from ISO after restart instead of hard disk
**Resolution:**
- Removed ISO from storage after installation began
- Forced VM to boot from hard disk only


### Issue 3 — Windows Server Core Installed Instead of Desktop Experience
**Symptom:** After installation got command line interface 
with 1-15 menu instead of full GUI desktop
**Cause:** First ISO downloaded was Core-only version
**Resolution:**
- Re-downloaded full evaluation ISO (5.76GB) from Microsoft 
  Evaluation Center
- Reinstalled selecting Desktop Experience option


### Issue 4 — Boot Order Settings Greyed Out
**Symptom:** Could not change boot order in VirtualBox settings
**Cause:** VM was in saved or running state
**Resolution:**
- Powered off VM completely
- Settings became editable after full power off


### Issue 5 — No Disk Options on Screen 5
**Symptom:** Windows installer showed no disk to install to
**Cause:** Virtual hard disk not attached to VM
**Resolution:**
- Added DC01.vdi back to storage controller
- Refreshed disk list in installer


### Issue 6 — Storage Controller Conflicts
**Symptom:** Various boot and installation errors
**Cause:** ISO and VHD on same controller caused conflicts
**Resolution:**
- ISO → IDE controller (PIIX4)
- VHD → SATA controller (AHCI)
- This separation resolved all boot conflicts


### Issue 7 — Failed to Overwrite Machine Folder
**Symptom:** VirtualBox error when trying to delete and recreate VM
**Cause:** Old VM files still locked by VirtualBox process
**Resolution:**
- Closed VirtualBox completely
- Manually deleted VM folder from File Explorer
- Reopened VirtualBox and created fresh VM


### Issue 8 — Client1 Couldn't Ping DC01
**Symptom:** ping 192.168.56.10 returned "destination host 
unreachable" from Client1
**Cause:** DC01 network adapter set to NAT instead of Host-Only
**Resolution:**
- Powered off DC01
- Changed Adapter 1 from NAT to Host-Only Adapter
- Verified both VMs on same Host-Only network


### Issue 9 — Windows 10 Home Couldn't Join Domain
**Symptom:** Domain field greyed out in System Properties
**Cause:** Windows 10 Home edition does not support domain join
**Resolution:**
- Reinstalled with Windows 10 Pro
- Domain field became available after Pro installation


### Issue 10 — Domain Join Credentials Rejected
**Symptom:** "The username or password is incorrect" error
**Cause:** Wrong credential format used
**Resolution:**
- Used `CORP\Administrator` format
- Plain `Administrator` was not recognized for domain join


## Splunk SIEM Issues

### Issue 11 — Splunk Not Accessible on Port 8000
**Symptom:** Browser could not reach Splunk web interface
**Cause:** Permission denied on /opt/splunk directory
**Resolution:**
```bash
chmod -R 777 /opt/splunk
/opt/splunk/bin/splunk start --run-as-root
```


### Issue 12 — Splunk Forwarder Showing as Inactive
**Symptom:** `splunk list forward-server` showed inactive
**Cause:** Forward server not properly configured
**Resolution:**
```bash
splunk remove forward-server 192.168.56.102:9997
splunk add forward-server 192.168.56.102:9997 -auth admin:password
splunk restart
```


### Issue 13 — Client1 Not Sending Logs
**Symptom:** No events from Client1 in Splunk
**Cause:** Missing inputs.conf file
**Resolution:**
- Manually created inputs.conf at:
`C:\Program Files\SplunkUniversalForwarder\etc\system\local\`
- Added WinEventLog stanzas for Security, System, Application


### Issue 14 — Ubuntu DNS Not Resolving
**Symptom:** wget commands failed with "Name or service unknown"
**Cause:** Missing nameserver in resolv.conf
**Resolution:**
```bash
sudo nano /etc/resolv.conf
# Added: nameserver 8.8.8.8
```


### Issue 15 — Splunk Boot-Start Permission Denied
**Symptom:** "Cannot create RC file /etc/init.d/splunk: 
permission denied"
**Cause:** Wrong permissions on /etc/init.d
**Resolution:**
```bash
sudo rm /etc/init.d/splunk
sudo chmod 777 /etc/init.d
/opt/splunk/bin/splunk enable boot-start --run-as-root
```


### Issue 16 — No Data Showing in Splunk Search
**Symptom:** Search returned no results
**Cause:** Time range set too narrow
**Resolution:**
- Changed search time range from Last 15 minutes to All Time
- Events were present but outside the narrow time window


### Issue 17 — WinEventLogInputProcessor Error
**Symptom:** Error in Splunk forwarder logs on Client1
**Cause:** Forwarder monitoring individual .evtx files directly
**Resolution:**
- Changed inputs.conf to use WinEventLog:// stanzas
- Monitored event log channels instead of raw files


## Linux File Server & SSH Hardening Issues

### Issue 18 — sshd_config File Empty
**Symptom:** /etc/ssh/sshd_config had no content
**Cause:** OpenSSH server was not installed
**Resolution:**
```bash
sudo apt install openssh-server -y
```


### Issue 19 — SSH Not Listening on Port 2222
**Symptom:** ss -tlnp showed no process on port 2222
**Cause:** PubkeyAuthentication and daemon not reloaded
**Resolution:**
```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh
```


### Issue 20 — SSH Service Not Found as sshd
**Symptom:** "Unit sshd.service could not be found"
**Cause:** Ubuntu uses `ssh` not `sshd` as service name
**Resolution:**
```bash
sudo systemctl restart ssh
```


### Issue 21 — Permission Denied on SSH Key Login
**Symptom:** SSH key authentication failed
**Cause:** PubkeyAuthentication was commented out in sshd_config
**Resolution:**
- Uncommented `PubkeyAuthentication yes`
- Uncommented `AuthorizedKeysFile .ssh/authorized_keys`
- Restarted SSH service


### Issue 22 — ssh-keygen Save Path Not Found
**Symptom:** "Saving key failed: No such file or directory"
**Cause:** Windows username contains a space
**Resolution:**
- Used full quoted path:
```bash
ssh-keygen -t jn25519 -C "homelab-key" -f "C:\Users\John Doe\Desktop\homelab-key"
```


### Issue 23 — Failed to Add Samba User
**Symptom:** "Failed to add entry for user" with smbpasswd
**Cause:** User not in Samba database
**Resolution:**
```bash
sudo pdbedit -a -u John
```