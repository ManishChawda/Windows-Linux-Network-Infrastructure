# DNS Server Configuration and Management

## 1. Objective

Configure and manage DNS (Domain Name System) on a Windows Server Domain Controller to provide name resolution for domain computers, servers and network resources.

## 2. Prerequisites

- Windows Server configured as a Domain Controller.
- DNS Server role installed.
- Static IP address configured.
- Active Directory domain created.
- Administrator privileges.

Example environment:

| Parameter | Example |
|---|---|
| DNS Server | DC01 |
| DNS Server IP | 192.168.10.10 |
| Domain Name | corp.example.com |
| Network | 192.168.10.0/24 |
| Default Gateway | 192.168.10.1 |

## 3. Verify DNS Server Installation

### Step 1: Open DNS Manager

1. Open Server Manager.
2. Select Tools.
3. Click DNS.
4. Expand the server name.

Alternatively, execute:

```powershell
dnsmgmt.msc
```

### Step 2: Verify DNS Service

Open PowerShell as Administrator:

```powershell
Get-Service DNS
```

Verify that the DNS service is running.

## 4. Configure Forward Lookup Zone

A Forward Lookup Zone resolves hostnames into IP addresses.

### Step 3: Verify the Existing Forward Lookup Zone

1. Open DNS Manager.
2. Expand the server.
3. Expand Forward Lookup Zones.
4. Locate the Active Directory domain zone.

Example:

```text
corp.example.com
```

Note: When DNS is installed during Domain Controller promotion, the domain zone is normally created automatically.

### Step 4: Create a Forward Lookup Zone (If Required)

1. Right-click Forward Lookup Zones.
2. Select New Zone.
3. Click Next.
4. Select Primary Zone.
5. Select Store the zone in Active Directory, where applicable.
6. Select the appropriate replication scope.
7. Enter the zone name.

Example:

```text
corp.example.com
```

8. Select the required dynamic update option.
9. Complete the wizard.

Note: Do not create a duplicate domain zone if it already exists.

## 5. Configure Reverse Lookup Zone

A Reverse Lookup Zone resolves IP addresses into hostnames using PTR records.

### Step 5: Create a Reverse Lookup Zone

1. Open DNS Manager.
2. Right-click Reverse Lookup Zones.
3. Select New Zone.
4. Click Next.
5. Select Primary Zone.
6. Select Active Directory integration where appropriate.
7. Select IPv4 Reverse Lookup Zone.
8. Enter the Network ID.

Example:

```text
192.168.10
```

9. Select the required dynamic update option.
10. Complete the wizard.

The reverse lookup zone will be created as:

```text
10.168.192.in-addr.arpa
```

## 6. Configure DNS Resource Records

### Step 6: Create an A Record

An A record maps a hostname to an IPv4 address.

1. Open Forward Lookup Zones.
2. Select the domain zone.
3. Right-click the zone.
4. Select New Host (A or AAAA).
5. Enter the hostname.

Example:

```text
FILESERVER01
```

6. Enter the IPv4 address.

```text
192.168.10.20
```

7. Select Create associated pointer (PTR) record if the corresponding reverse zone exists.
8. Click Add Host.

Expected FQDN:

```text
FILESERVER01.corp.example.com
```

### Step 7: Understand Common DNS Records

| Record | Purpose |
|---|---|
| A | Maps hostname to IPv4 address |
| AAAA | Maps hostname to IPv6 address |
| PTR | Maps IP address to hostname |
| CNAME | Creates an alias for another hostname |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| SRV | Identifies services and their locations |

Active Directory uses SRV records to help clients locate Domain Controllers and other domain services.

## 7. Configure DNS Forwarders

DNS Forwarders send external DNS queries to designated DNS servers when the local DNS server cannot resolve them.

### Step 8: Configure Forwarders

1. Open DNS Manager.
2. Right-click the DNS server.
3. Select Properties.
4. Open the Forwarders tab.
5. Click Edit.
6. Enter the approved upstream DNS server IP addresses.
7. Click OK.
8. Apply the configuration.

Example upstream resolvers:

```text
1.1.1.1
8.8.8.8
```

Note: These are illustrative public resolver addresses. Use approved organizational DNS resolvers where applicable. In an Active Directory environment, domain clients should query the internal DNS server, not public DNS servers directly.

## 8. Configure DNS Client Settings

### Step 9: Configure Domain Controller DNS Settings

1. Open Network Connections.
2. Right-click the network adapter.
3. Select Properties.
4. Open Internet Protocol Version 4 (TCP/IPv4).
5. Set the Preferred DNS server to the Domain Controller's own static IP address.

Example:

```text
192.168.10.10
```

For multiple Domain Controllers, configure an appropriate internal DNS server as the alternate resolver.

### Step 10: Configure Domain Client DNS Settings

On domain-joined computers:

1. Open network adapter properties.
2. Open IPv4 settings.
3. Configure the Preferred DNS server as the internal DNS server.

Example:

```text
192.168.10.10
```

4. Apply the settings.

Do not configure public DNS servers directly on domain clients when they need Active Directory name resolution.

## 9. Verify DNS Configuration

### Step 11: Test Forward Name Resolution

Open Command Prompt:

```cmd
nslookup FILESERVER01.corp.example.com
```

Expected result: The hostname resolves to its configured IPv4 address.

### Step 12: Test Reverse Name Resolution

```cmd
nslookup 192.168.10.20
```

Expected result: The IP address resolves to the associated hostname, provided a PTR record exists.

### Step 13: Test DNS Using PowerShell

```powershell
Resolve-DnsName FILESERVER01.corp.example.com
```

Check the DNS SRV records used for Domain Controller discovery:

```powershell
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.example.com
```

### Step 14: Check DNS Configuration

```cmd
ipconfig /all
```

Verify the configured DNS server addresses.

Clear the local DNS resolver cache:

```cmd
ipconfig /flushdns
```

Register the computer's DNS records:

```cmd
ipconfig /registerdns
```

## 10. Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| Hostname not resolving | Missing or incorrect DNS record | Verify A record |
| Reverse lookup fails | PTR record missing | Create or verify PTR record |
| Domain login problems | Incorrect client DNS settings | Configure internal DNS |
| External names not resolving | Forwarder or upstream connectivity issue | Verify forwarder configuration |
| DNS service unavailable | DNS service stopped | Check and restart DNS service |
| Domain Controller discovery fails | Missing SRV records or DNS registration issue | Verify AD-integrated DNS records |

Useful diagnostic commands:

```cmd
nslookup
```

```powershell
Get-DnsServerZone
```

```powershell
Get-DnsServerForwarder
```

```cmd
dcdiag /test:dns
```

## 11. Security Considerations

- Restrict DNS administration to authorized administrators.
- Use secure dynamic updates for Active Directory-integrated zones.
- Avoid unnecessary DNS zone transfers.
- Configure DNS forwarders according to organizational policy.
- Monitor DNS service and event logs.
- Protect DNS infrastructure with regular backups.
- Restrict external access to DNS services as required.

## 12. Expected Result

At the completion of this procedure:

- DNS Server service is verified.
- Forward Lookup Zone is configured.
- Reverse Lookup Zone is configured where required.
- DNS resource records are managed.
- DNS Forwarders are configured.
- Domain clients use internal DNS.
- Forward and reverse name resolution are tested.
- DNS troubleshooting commands are verified.

## 13. Next Task

**Task 04 – DHCP Server Installation and Configuration**

Topics include DHCP role installation, scope creation, IP address ranges, exclusions, reservations, scope options, lease management and client verification.

---

Documentation status: Technical implementation guide. Example domain names, IP addresses and upstream DNS servers are illustrative.
