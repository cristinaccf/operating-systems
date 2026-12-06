# Windows Networking

Reference for network configuration, connectivity testing, DNS resolution, connections, and network troubleshooting using CMD and PowerShell.

## 1. IP Configuration

### CMD

| Command | Description |
|---|---|
| `ipconfig` | Display IP configuration |
| `ipconfig /all` | Display detailed configuration |
| `ipconfig /release` | Release DHCP address |
| `ipconfig /renew` | Renew DHCP address |
| `ipconfig /flushdns` | Clear DNS cache |
| `ipconfig /displaydns` | Display DNS cache |

Examples:

```cmd
ipconfig
ipconfig /all
```

### PowerShell

| Cmdlet | Description |
|---|---|
| `Get-NetIPConfiguration` | Display IP configuration |
| `Get-NetIPAddress` | Display IP addresses |
| `Get-NetAdapter` | List network adapters |
| `Get-NetIPInterface` | Display IP interfaces |
| `Get-DnsClient` | Display DNS client configuration |
| `Get-DnsClientServerAddress` | Display configured DNS servers |

Examples:

```powershell
Get-NetIPConfiguration
Get-NetIPAddress
Get-NetAdapter
Get-DnsClientServerAddress
```

## 2. Connectivity Testing

### CMD

| Command | Description |
|---|---|
| `ping HOST` | Test connectivity |
| `ping -n 5 HOST` | Send five echo requests |
| `ping -t HOST` | Ping continuously until interrupted |
| `tracert HOST` | Trace network route |
| `tracert -d HOST` | Avoid resolving IP addresses |
| `pathping HOST` | Analyze route and packet loss |

Examples:

```cmd
ping 8.8.8.8
tracert example.com
pathping example.com
```

### PowerShell

| Cmdlet | Description |
|---|---|
| `Test-Connection` | Test connectivity using ICMP |
| `Test-NetConnection` | Test connectivity and TCP ports |

Examples:

```powershell
Test-Connection 8.8.8.8
Test-NetConnection example.com
Test-NetConnection example.com -Port 443
```

## 3. DNS Resolution

### CMD

| Command | Description |
|---|---|
| `nslookup DOMAIN` | Query DNS records |
| `nslookup -type=MX DOMAIN` | Query MX records |
| `nslookup -type=NS DOMAIN` | Query NS records |
| `ipconfig /displaydns` | Display DNS cache |
| `ipconfig /flushdns` | Clear DNS cache |

Examples:

```cmd
nslookup example.com
nslookup -type=MX example.com
```

### PowerShell

| Cmdlet | Description |
|---|---|
| `Resolve-DnsName` | Resolve DNS records |
| `Get-DnsClientCache` | Display DNS cache |
| `Clear-DnsClientCache` | Clear DNS cache |

Examples:

```powershell
Resolve-DnsName example.com
Resolve-DnsName example.com -Type MX
Get-DnsClientCache
Clear-DnsClientCache
```

## 4. Network Connections and Listening Ports

### CMD

```cmd
netstat -ano
netstat -an
netstat -ano | findstr LISTENING
netstat -ano | findstr :443
```

| Option | Description |
|---|---|
| `-a` | Display all connections and listening ports |
| `-n` | Display addresses and ports numerically |
| `-o` | Display associated process ID (PID) |
| `-b` | Display executable involved (may require administrative privileges) |

### PowerShell

```powershell
Get-NetTCPConnection
Get-NetTCPConnection -State Listen
Get-NetUDPEndpoint
```

Find the process associated with a TCP connection:

```powershell
Get-NetTCPConnection -LocalPort 443 |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

Resolve the PID to a process:

```powershell
Get-Process -Id 1234
```

## 5. ARP and Neighbor Information

### CMD

| Command | Description |
|---|---|
| `arp -a` | Display ARP cache |
| `arp -d *` | Delete ARP cache entries |
| `getmac` | Display MAC addresses |
| `getmac /v` | Display detailed adapter information |

### PowerShell

```powershell
Get-NetNeighbor
Get-NetNeighbor -AddressFamily IPv4
Get-NetAdapter
```

## 6. Routing Table

### CMD

```cmd
route print
route print -4
route print -6
```

| Command | Description |
|---|---|
| `route print` | Display routing table |
| `route print -4` | Display IPv4 routes |
| `route print -6` | Display IPv6 routes |
| `route add` | Add a route |
| `route delete` | Delete a route |

### PowerShell

```powershell
Get-NetRoute
Get-NetRoute -AddressFamily IPv4
Get-NetRoute -DestinationPrefix 0.0.0.0/0
```

## 7. Network Firewall

### CMD

```cmd
netsh advfirewall show allprofiles
netsh advfirewall show currentprofile
```

### PowerShell

```powershell
Get-NetFirewallProfile
Get-NetFirewallRule
Get-NetFirewallRule -Enabled True
```

Inspect firewall rules:

```powershell
Get-NetFirewallRule -Enabled True |
    Select-Object DisplayName, Direction, Action
```

## 8. Network Shares

### CMD

| Command | Description |
|---|---|
| `net share` | Display shared resources |
| `net use` | Display network connections |
| `net use Z: \\SERVER\Share` | Map network share |
| `net use Z: /delete` | Remove mapped drive |
| `net view` | Display network resources |

### PowerShell

```powershell
Get-SmbShare
Get-SmbMapping
Get-SmbConnection
```

List accessible shares on a remote server:

```powershell
Get-SmbShare -CimSession SERVER
```

## 9. Useful Troubleshooting Workflow

1. Check IP configuration.
2. Test connectivity to the default gateway.
3. Test connectivity to an external IP.
4. Test DNS resolution.
5. Inspect active connections and listening ports.
6. Check routes and firewall rules.

Example:

```cmd
ipconfig /all
ping 192.168.1.1
ping 8.8.8.8
nslookup example.com
netstat -ano
route print
```

PowerShell equivalent:

```powershell
Get-NetIPConfiguration
Test-Connection 192.168.1.1
Test-Connection 8.8.8.8
Resolve-DnsName example.com
Get-NetTCPConnection
Get-NetRoute
```

## Quick Reference

| Goal | CMD | PowerShell |
|---|---|---|
| IP configuration | `ipconfig /all` | `Get-NetIPConfiguration` |
| Network adapters | `getmac /v` | `Get-NetAdapter` |
| Test connectivity | `ping HOST` | `Test-Connection HOST` |
| Test TCP port | `telnet HOST PORT` (if available) | `Test-NetConnection HOST -Port PORT` |
| Trace route | `tracert HOST` | `Test-NetConnection HOST -TraceRoute` |
| DNS lookup | `nslookup DOMAIN` | `Resolve-DnsName DOMAIN` |
| DNS cache | `ipconfig /displaydns` | `Get-DnsClientCache` |
| Active connections | `netstat -ano` | `Get-NetTCPConnection` |
| ARP cache | `arp -a` | `Get-NetNeighbor` |
| Routing table | `route print` | `Get-NetRoute` |
| Firewall profiles | `netsh advfirewall show allprofiles` | `Get-NetFirewallProfile` |
| Network shares | `net share` | `Get-SmbShare` |

## References

- [Microsoft Learn - Windows Networking Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft Learn - NetTCPIP Module](https://learn.microsoft.com/en-us/powershell/module/nettcpip/)
- [Microsoft Learn - DNS Client Module](https://learn.microsoft.com/en-us/powershell/module/dnsclient/)
