# Splunk Search Queries

## Basic Searches

### View All Events

**index=main**


### View Events from Specific Host

**index=main host=DC01**
**index=main host=Client1**



## Security Event Searches

### Failed Login Attempts (EventCode 4625)

**index=main EventCode=4625**

What it detects: Failed login attempts on Windows machines
Why it matters: High number of failures may indicate brute force attack

### Account Lockouts (EventCode 4740)

**index=main EventCode=4740**

What it detects: User accounts that have been locked out
Why it matters: Could indicate brute force attack or user issue

### New User Account Created (EventCode 4720)

**index=main EventCode=4720**

What it detects: New user accounts created in Active Directory
Why it matters: Unauthorized account creation could indicate compromise

### User Added to Privileged Group (EventCode 4728)

**index=main EventCode=4728**

What it detects: Users added to security groups
Why it matters: Privilege escalation detection

### Successful Logins (EventCode 4624)

**index=main EventCode=4624**

What it detects: Successful login events
Why it matters: Baseline normal activity

## Windows Event Code Reference

| EventCode | Description | Severity |
|-----------|-------------|----------|
| 4624 | Successful login | Info |
| 4625 | Failed login | Medium |
| 4634 | Account logoff | Info |
| 4720 | New user created | High |
| 4728 | User added to group | High |
| 4740 | Account lockout | High |
| 4756 | Member added to group | High |


## Simulated Incidents

### Incident 1 — Brute Force Simulation

    - Action: Ran **runas /user:CORP\fakeuser cmd** with wrong 
              password 5 times
    - Result: EventCode 4625 appeared in Splunk

    - Search used: **index=main EventCode=4625**

### Incident 2 — Account Lockout

    - Action: Failed login 6 times on domain user jsmith

    - Result: EventCode 4740 appeared in Splunk

    - Search used: **index=main EventCode=4740**

### Incident 3 — New User Creation

    - Action: Created new test user in Active Directory

    - Result: EventCode 4720 appeared in Splunk

    - Search used: **index=main EventCode=4720**