# Windows Server Installation and Initial Configuration

## 1. Objective

Install Windows Server, configure the server's basic network settings, assign a static IP address, configure the hostname and prepare the system for infrastructure roles such as Active Directory Domain Services (AD DS), DNS and DHCP.

## 2. Prerequisites

- Windows Server installation ISO.
- Bootable USB or virtual machine.
- Minimum 2 CPU cores recommended for a basic lab.
- Minimum 4 GB RAM recommended for a basic lab.
- Adequate disk space.
- Administrator access.
- Network configuration details (IP address, subnet mask, gateway and DNS).

## 3. Windows Server Installation

### Step 1: Boot from Installation Media

1. Insert the Windows Server installation USB or mount the ISO in the virtual machine.
2. Boot the system using the installation media.
3. Select the appropriate language.
4. Select the time and currency format.
5. Select the keyboard layout.
6. Click Next.
7. Click Install Now.

### Step 2: Select Windows Server Edition

1. Select the required Windows Server edition.
2. For a graphical administration environment, select the Desktop Experience edition.
3. Click Next.

Note: The Desktop Experience option provides the graphical user interface (GUI). Server Core provides a command-line-based administration environment.

### Step 3: Accept the License Agreement

1. Read the Microsoft Software License Terms.
2. Select the checkbox to accept the agreement.
3. Click Next.

### Step 4: Select Installation Type

1. Select Custom: Install Microsoft Server Operating System Only.
2. Select the target disk.
3. Create or select the required partition.
4. Click Next.

### Step 5: Complete Installation

1. Allow Windows Setup to copy installation files.
2. Wait for installation and automatic restarts.
3. Set the Administrator password when prompted.
4. Log in using the Administrator account.

## 4. Initial Server Configuration

### Step 6: Configure the Computer Name

1. Open Server Manager.
2. Select Local Server.
3. Click the existing computer name.
4. Select Change.
5. Enter the required server hostname.

Example:

DC01

6. Click OK.
7. Restart the server to apply the hostname.

### Step 7: Configure Static IP Address

1. Open Control Panel.
2. Navigate to Network and Internet.
3. Open Network and Sharing Center.
4. Select Change adapter settings.
5. Right-click the Ethernet adapter.
6. Select Properties.
7. Select Internet Protocol Version 4 (TCP/IPv4).
8. Click Properties.
9. Select Use the following IP address.
10. Enter the required network settings.

Example configuration:

| Parameter | Example |
|---|---|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| Preferred DNS | 192.168.10.10 |

11. Click OK.
12. Close the remaining network configuration windows.

Note: The IP addresses above are illustrative. The DNS address shown is intended for a server that will subsequently host DNS. Before DNS is installed, initial DNS resolution may require a temporary appropriate DNS resolver.

### Step 8: Configure Date and Time

1. Open Settings.
2. Navigate to Time & Language.
3. Select Date & Time.
4. Verify the date, time and time zone.
5. Configure time synchronization according to the intended server environment.

### Step 9: Install Windows Updates

1. Open Settings.
2. Navigate to Windows Update.
3. Check for available updates.
4. Install applicable updates.
5. Restart the server if required.

### Step 10: Verify Server Configuration

Open PowerShell as Administrator.

Check the computer name:

```powershell
hostname
```

Check IP configuration:

```powershell
ipconfig /all
```

Check network connectivity:

```powershell
ping 192.168.10.1
```

Check Windows version:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

Check network adapter status:

```powershell
Get-NetAdapter
```

Check IP address:

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

## 5. Expected Result

At the completion of this procedure:

- Windows Server is installed.
- Administrator access is configured.
- Server hostname is assigned.
- Static IPv4 configuration is applied.
- Date and time settings are verified.
- Applicable Windows updates are installed.
- Network configuration is verified.

## 6. Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| Server cannot access network | Incorrect IP or gateway | Verify network configuration |
| Duplicate IP warning | IP already assigned to another device | Select an available IP |
| DNS resolution failure | Incorrect DNS configuration | Verify DNS server settings |
| Server hostname not updated | Restart pending | Restart the server |
| Windows Update failure | Network or update service issue | Check connectivity and update services |

## 7. Security Considerations

- Use strong Administrator credentials.
- Avoid unnecessary administrator accounts.
- Install applicable security updates.
- Disable unnecessary services and features.
- Restrict remote administration to authorized systems.
- Configure Windows Defender Firewall.
- Use a static IP address for infrastructure servers.
- Maintain regular system backups.

## 8. Next Task

Proceed to:

**Task 02 – Active Directory Domain Services (AD DS) Installation and Domain Controller Configuration**

This task covers adding the AD DS role, promoting the server to a Domain Controller and creating a new Active Directory domain.

---

Documentation status: Reference implementation guide. Configuration examples are illustrative and have not been independently executed as part of this documentation exercise.