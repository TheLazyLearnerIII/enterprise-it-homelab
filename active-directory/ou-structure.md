# Active Directory OU Structure

## Domain: corp.local
```
corp.local
├── IT
│   ├── jsmith (John Smith)
│   └── IT-Admins (Security Group)
├── HR
│   ├── sjones (Sarah Jones)
│   ├── mbrown (Mike Brown)
│   └── HR-Users (Security Group)
├── Finance
│   ├── ldavis (Lisa Davis)
│   ├── twilson (Tom Wilson)
│   └── Finance-Users (Security Group)
├── Workstations
│   └── Client1
└── Servers
    └── DC01
```

## Security Groups

| Group | OU | Members |
|-------|----|---------|
| IT-Admins | IT | jsmith |
| HR-Users | HR | sjones, mbrown |
| Finance-Users | Finance | ldavis, twilson |


## User Accounts

| Full Name | Username | OU | Group |
|-----------|----------|----|-------|
| John Smith | jsmith | IT | IT-Admins |
| Sarah Jones | sjones | HR | HR-Users |
| Mike Brown | mbrown | HR | HR-Users |
| Lisa Davis | ldavis | Finance | Finance-Users |
| Tom Wilson | twilson | Finance | Finance-Users |


## GPOs Linked to OUs

| OU | GPO Applied |
|----|-------------|
| Domain (corp.local) | Password Policy |
| Workstations | Desktop Lockout Policy |
| HR | Restrict Control Panel |
| Finance | Restrict Control Panel |