# DNS Investigation – Practical Lab

## Objective
To understand the Domain Name System (DNS), investigate DNS records, identify configured DNS servers, and perform basic DNS troubleshooting using Kali Linux.

## Environment
- Operating System: Kali Linux
- Virtualization: VMware Workstation
- Tools: nslookup, dig, ping, nmcli

## 1. Understanding DNS
DNS (Domain Name System) translates human-readable domain names into IP addresses so that computers can locate services on a network.

## 2. DNS Lookup Using nslookup

Command:
```bash
nslookup google.com
```

Purpose:
- Identify the DNS resolver.
- Resolve a domain name into an IP address.
- Observe DNS response information.

## 3. Investigating Multiple Domains

Commands:
```bash
nslookup google.com
nslookup microsoft.com
nslookup github.com
nslookup openai.com
```

Purpose:
To investigate domain name resolution for multiple websites.

## 4. DNS Record Investigation

### A Record
```bash
dig google.com A
```
Maps a domain to an IPv4 address.

### AAAA Record
```bash
dig google.com AAAA
```
Maps a domain to an IPv6 address.

### MX Record
```bash
dig google.com MX
```
Identifies mail servers for a domain.

### NS Record
```bash
dig google.com NS
```
Identifies authoritative name servers.

### TXT Record
```bash
dig google.com TXT
```
Retrieves text-based DNS information.

## 5. Identifying the Configured DNS Server

Commands:
```bash
cat /etc/resolv.conf
nmcli device show | grep IP4.DNS
```

Purpose:
To inspect DNS resolver configuration on Kali Linux.

## 6. DNS Troubleshooting

Commands:
```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

Purpose:
To compare IP connectivity and domain name resolution.

## 7. Tools Used
- Kali Linux
- nslookup
- dig
- ping
- nmcli

## 8. Learning Outcomes
- Understood DNS resolution.
- Learned different DNS record types.
- Practised domain investigation.
- Identified configured DNS servers.
- Learned basic DNS troubleshooting.

## Conclusion
This practical exercise provided hands-on experience with DNS investigation and basic network troubleshooting using Kali Linux.

**Note:** Actual command outputs and screenshots should be added after performing the practical exercises.
