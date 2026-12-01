# Active Directory Domain Services (AD DS) Installation and Domain Controller Configuration

## 1. Objective

Install Active Directory Domain Services (AD DS), promote a Windows Server to a Domain Controller (DC), and establish a new Active Directory domain for centralized user, computer and resource management.

## 2. Prerequisites

- Windows Server installed.
- Administrator privileges.
- Static IP address configured.
- Server hostname configured.
- Network connectivity verified.
- Domain name selected.

Example environment:

| Parameter | Example |
|---|---|
| Server Name | DC01 |
| IP Address | 192.168.10.10 |
| Domain Name | corp.example.com |
| NetBIOS Name | CORP |
| DNS Server | 192.168.10.10 |

Note: These are illustrative lab values.

## 3. Install Active Directory Domain Services

### Step 1: Open Server Manager

1. Log in to Windows Server using the Administrator account.
2. Open Server Manager.
3. Select Manage.
4. Click Add Roles and Features.

### Step 2: Select Installation Type

1. Select Role-based or feature-based installation.
2. Click Next.

### Step 3: Select Destination Server

1. Select the local server from the server pool.
2. Verify the server hostname.
3. Click Next.

### Step 4: Select AD DS Role

1. Locate Active Directory Domain Services.
2. Select the checkbox.
3. Click Add Features when prompted.
4. Click Next.
5. Review the additional features.
6. Click Next.

### Step 5: Install the Role

1. Review the installation selections.
2. Click Install.
3. Wait for installation to complete.
4. Do not close Server Manager.

Note: Installing the AD DS role does not automatically make the server a Domain Controller.

## 4. Promote Server to Domain Controller

### Step 6: Start Domain Controller Promotion

1. In Server Manager, click the notification flag.
2. Select Promote this server to a domain controller.

### Step 7: Select Deployment Configuration

1. Select Add a new forest.
2. Enter the Root domain name.

Example:

```text
corp.example.com
```

3. Click Next.

### Step 8: Configure Domain Controller Options

1. Select the required Forest Functional Level.
2. Select the required Domain Functional Level.
3. Ensure Domain Name System (DNS) server is selected.
4. Ensure Global Catalog (GC) is selected.
5. Leave Read Only Domain Controller (RODC) unchecked for the first Domain Controller.
6. Enter the Directory Services Restore Mode (DSRM) password.
7. Click Next.

Note: Select functional levels supported by the Windows Server version and the intended domain environment.

### Step 9: Configure DNS Options

1. Review the DNS delegation warning, if displayed.
2. For a new forest without an existing parent DNS zone, this warning is normally expected.
3. Click Next.

### Step 10: Configure Additional Options

1. Verify the NetBIOS domain name.

Example:

```text
CORP
```

2. Click Next.

### Step 11: Specify Database and SYSVOL Paths

Review the default paths:

| Component | Default Location |
|---|---|
| Database | C:\Windows\NTDS |
| Log Files | C:\Windows\NTDS |
| SYSVOL | C:\Windows\SYSVOL |

Use the defaults for a basic deployment unless storage requirements dictate otherwise.

Click Next.

### Step 12: Review and Install

1. Review all configuration selections.
2. Run the prerequisite check.
3. Resolve any blocking errors.
4. Click Install.
5. Allow the server to restart automatically.

## 5. Verify Domain Controller Installation

### Step 13: Log In to the Domain

After the server restarts:

1. Select Other User if necessary.
2. Log in using the domain Administrator account.

Example:

```text
CORP\Administrator
```

### Step 14: Verify Domain Information

Open PowerShell as Administrator.

Check domain information:

```powershell
Get-ADDomain
```

Check forest information:

```powershell
Get-ADForest
```

Check Domain Controller details:

```powershell
Get-ADDomainController -Filter *
```

### Step 15: Verify Active Directory Services

Check the AD DS service:

```powershell
Get-Service NTDS
```

Check DNS service:

```powershell
Get-Service DNS
```

Check SYSVOL and NETLOGON shares:

```powershell
net share
```

Verify that SYSVOL and NETLOGON are published.

### Step 16: Run Domain Controller Diagnostics

Execute:

```powershell
dcdiag
```

For DNS diagnostics:

```powershell
dcdiag /test:dns
```

Review the output for failures.

## 6. Verify Using Administrative Tools

Open the following tools:

| Tool | Purpose |
|---|---|
| Active Directory Users and Computers | Manage users, groups and computers |
| Active Directory Domains and Trusts | Manage domain and trust configuration |
| Active Directory Sites and Services | Manage sites and replication topology |
| DNS Manager | Manage DNS zones and records |
| Group Policy Management | Manage domain Group Policies |

These tools are available through Server Manager → Tools.

## 7. Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| AD DS promotion fails | Incorrect server configuration | Verify hostname and network settings |
| DNS delegation warning | No existing parent DNS zone | Review whether the warning is expected for a new forest |
| Domain login fails | DNS or domain configuration issue | Verify DNS client settings and domain services |
| SYSVOL unavailable | SYSVOL initialization or replication issue | Check DFS Replication and domain controller diagnostics |
| AD DS service failure | Service or database issue | Review Event Viewer logs |

## 8. Security Considerations

- Use strong Administrator credentials.
- Protect the DSRM password.
- Restrict Domain Administrator membership.
- Use dedicated administrative accounts.
- Configure regular System State backups.
- Keep Windows Server updated.
- Monitor Active Directory security events.
- Restrict access to Domain Controllers.

## 9. Expected Result

At the completion of this procedure:

- AD DS role is installed.
- Server is promoted to Domain Controller.
- New Active Directory forest and domain are created.
- DNS integration is configured.
- SYSVOL and NETLOGON shares are available.
- Active Directory administrative tools are accessible.
- Domain Controller diagnostics are performed.

## 10. Next Task

**Task 03 – DNS Server Configuration and Management**

Topics include DNS zones, forward lookup zones, reverse lookup zones, resource records, forwarders, client DNS configuration and DNS troubleshooting.

---

Documentation status: Technical implementation guide. Example domain and network values are illustrative and should be adapted to the actual environment.