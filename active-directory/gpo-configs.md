# Group Policy Objects Configuration

## GPO 1 — Password Policy
Linked to: Default Domain Policy (entire domain)
Path: Computer Configuration → Policies → Windows Settings → 
Security Settings → Account Policies

### Settings & Value
- Minimum password length: 12 characters 
- Password complexity: Enabled 
- Account lockout threshold: 5 invalid attempts 
- Account lockout duration: 30 minutes 
- Reset lockout counter after: 30 minutes 

## GPO 2 — Desktop Lockout Policy
Linked to: Workstations OU
Path: User Configuration → Policies → Administrative Templates → 
Control Panel → Personalization

### Settings & Value
- Enable screen saver: Enabled 
- Screen saver timeout: 600 seconds (10 minutes) 
- Password protect screen saver: Enabled 

## GPO 3 — Restrict Control Panel
Linked to: HR OU and Finance OU
Path: User Configuration → Policies → Administrative Templates → 
Control Panel

### Settings & Value
- Prohibit access to Control Panel and PC Settings:  Enabled 

## How to Verify GPOs are Applied
On Client1 open Command Prompt and run: **gpresult /r**
- This shows all GPOs applied to the current user and computer.