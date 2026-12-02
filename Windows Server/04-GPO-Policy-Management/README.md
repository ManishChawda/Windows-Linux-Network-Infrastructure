# Group Policy Management (GPO)

## 1. Objective

Configure and manage Group Policy Objects (GPOs) in an Active Directory domain to centrally manage user and computer configurations, security settings and administrative policies.

## 2. Prerequisites

- Windows Server configured as a Domain Controller.
- Active Directory domain operational.
- DNS functioning correctly.
- Administrator privileges.
- Group Policy Management Console (GPMC) installed.

Example environment:

| Parameter | Example |
|---|---|
| Domain | corp.example.com |
| Domain Controller | DC01 |
| Domain | CORP |
| Example OU | Workstations |

## 3. Open Group Policy Management

### Step 1: Launch GPMC

1. Log in to the Domain Controller.
2. Open Server Manager.
3. Select Tools.
4. Click Group Policy Management.

Alternatively, execute:

```powershell
gpmc.msc
```

5. Expand Forest.
6. Expand Domains.
7. Select the Active Directory domain.

## 4. Create a Group Policy Object

### Step 2: Create a New GPO

1. Expand the required domain.
2. Right-click Group Policy Objects.
3. Select New.
4. Enter a descriptive GPO name.

Example:

```text
Workstation-Security-Policy
```

5. Click OK.

The GPO is created but is not yet linked to an OU or domain.

## 5. Configure Group Policy Settings

### Step 3: Edit the GPO

1. Right-click the newly created GPO.
2. Select Edit.
3. Navigate through Computer Configuration and User Configuration.

Example policy location:

Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options.

4. Select the required policy.
5. Configure the appropriate setting.
6. Save and close the Group Policy Management Editor.

Note: Computer Configuration applies to computer accounts, while User Configuration applies to user accounts.

## 6. Link GPO to an Organizational Unit

### Step 4: Create and Link an OU

1. Open Active Directory Users and Computers.
2. Right-click the domain.
3. Select New → Organizational Unit.
4. Enter the OU name.

Example:

```text
Workstations
```

5. Click OK.

### Step 5: Link the GPO

1. Return to Group Policy Management.
2. Right-click the required OU.
3. Select Link an Existing GPO.
4. Select the GPO created earlier.
5. Click OK.

The GPO is now linked to the selected OU.

Note: A GPO can be linked to a site, domain or OU. Its effective application depends on scope, inheritance, filtering and precedence.

## 7. Configure Security Filtering

### Step 6: Apply Security Filtering

1. Select the linked GPO.
2. Locate the Security Filtering section.
3. Review the groups and users permitted to apply the policy.
4. Add the appropriate security group if required.
5. Ensure the required Read and Apply Group Policy permissions are present.

Security filtering controls which authenticated users or computers can apply the GPO.

## 8. Apply Group Policy

### Step 7: Refresh Group Policy

On the target computer, open Command Prompt as Administrator.

Run:

```cmd
gpupdate /force
```

This forces a Group Policy refresh.

If prompted, log off or restart the computer when required.

## 9. Verify Group Policy Application

### Step 8: Check Applied Policies

Run:

```cmd
gpresult /r
```

This displays the applied Group Policy information for the current user and computer.

To generate a detailed HTML report:

```cmd
gpresult /h C:\Temp\GPReport.html
```

Open the generated report in a browser and review the applied policies.

### Step 9: Verify Using Group Policy Management

1. Open Group Policy Management.
2. Select the relevant OU.
3. Review linked GPOs.
4. Use Group Policy Inheritance to inspect inherited policies.
5. Review Group Policy Results for effective policy application.

## 10. Group Policy Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| GPO not applying | GPO not linked | Verify GPO linking |
| Policy not applying to computer | Incorrect OU placement | Check computer account location |
| Access denied | Security filtering or permissions | Verify Read and Apply Group Policy permissions |
| Old policy remains active | Policy refresh pending | Run gpupdate /force |
| Conflicting settings | Multiple GPOs configured | Review precedence and inheritance |
| Domain policy unavailable | DNS or connectivity problem | Verify domain connectivity and DNS |

Useful commands:

```cmd
gpupdate /force
```

```cmd
gpresult /r
```

```cmd
gpresult /h C:\Temp\GPReport.html
```

```cmd
rsop.msc
```

## 11. Security Considerations

- Apply least-privilege access to GPO administration.
- Use descriptive GPO names.
- Avoid unnecessary policies at the domain root.
- Test new policies using a dedicated test OU.
- Review security filtering and delegation.
- Maintain GPO backups.
- Document changes and maintain version control.
- Avoid conflicting policy configurations.

## 12. Expected Result

At the completion of this procedure:

- Group Policy Management Console is accessible.
- A new GPO is created.
- Required policy settings are configured.
- GPO is linked to the intended OU.
- Security filtering is reviewed.
- Group Policy is refreshed on target systems.
- Policy application is verified using gpresult.

## 13. Next Task

**Task 05 – Active Directory User, Group and Organizational Unit Management**

Topics include user creation, group management, OU administration, account properties, password policies, account disabling and centralized user administration.

---

Documentation status: Technical implementation guide. Example domain and OU names are illustrative.