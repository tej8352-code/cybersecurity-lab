# Day 02 – Computer Networking Fundamentals

## Training Objective
Learn how computer networks work and understand the networking concepts used in cybersecurity.

## 1. Network Interfaces

A network interface is a connection point that allows a computer to communicate with other devices.

### Interfaces observed in Kali Linux

| Interface | Purpose |
|---|---|
| lo | Loopback interface |
| eth0 | Main Ethernet/virtual network interface |
| docker0 | Docker virtual network bridge |

Command:

```bash
ip addr
```

## 2. IP Address

An IP address is a logical address used to identify a device on an IP network.

Example:
`192.168.178.133`

### IPv4
- Uses 32-bit addressing.
- Written in dotted-decimal notation.
- Example: 192.168.1.10.

### IPv6
- Uses 128-bit addressing.
- Written in hexadecimal notation.
- Example: 2001:db8::1.

### CIDR

CIDR represents the network prefix length.

Example: `/24`

Subnet mask: `255.255.255.0`

## 3. MAC Address

MAC means Media Access Control.

It is a link-layer address associated with a network interface.

Example:
`00:0c:29:4d:cb:d0`

MAC addresses are used for communication within a local network.

## 4. Loopback

The loopback address for IPv4 is `127.0.0.1`.

The IPv6 loopback address is `::1`.

Loopback allows a computer to communicate with itself.

## 5. DNS

DNS means Domain Name System.

It translates domain names into IP addresses.

Example:
`google.com` → IP address.

Common DNS records:

- A: IPv4 address.
- AAAA: IPv6 address.
- MX: Mail server.
- CNAME: Domain alias.
- NS: Name server.
- TXT: Text information.

Command:

```bash
nslookup google.com
```

## 6. DHCP

DHCP means Dynamic Host Configuration Protocol.

It automatically provides network configuration to devices.

DORA process:

1. Discover.
2. Offer.
3. Request.
4. Acknowledgement.

## 7. Default Gateway and Routing

A default gateway forwards traffic towards destinations outside the local network.

Command:

```bash
ip route
```

My observed default gateway: `192.168.178.2`

## 8. TCP and UDP

### TCP
Transmission Control Protocol.

- Connection-oriented.
- Reliable and ordered delivery.
- Uses acknowledgements and retransmission.
- Uses a three-way handshake.

TCP handshake:

1. SYN.
2. SYN-ACK.
3. ACK.

### UDP
User Datagram Protocol.

- Connectionless.
- No delivery guarantee at the protocol level.
- Lower protocol overhead.
- Useful for latency-sensitive applications.

## 9. Network Ports

A port identifies an application or service endpoint.

TCP and UDP each have port numbers from 0 to 65535.

Important ports:

| Port | Service |
|---|---|
| 20/21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 443 | HTTPS |
| 445 | SMB |
| 3306 | MySQL |
| 3389 | RDP |
| 5432 | PostgreSQL |

## 10. OSI Model

The OSI model contains seven conceptual layers.

1. Physical.
2. Data Link.
3. Network.
4. Transport.
5. Session.
6. Presentation.
7. Application.

It helps understand network communication and troubleshoot problems systematically.

## 11. TCP/IP Model

The commonly taught TCP/IP model has four layers:

1. Network Access.
2. Internet.
3. Transport.
4. Application.

It describes the architecture used for internet communication.

## 12. ARP

ARP means Address Resolution Protocol.

It maps IPv4 addresses to MAC addresses on a local network.

Command:

```bash
ip neigh show
```

ARP spoofing is an attack involving deceptive ARP messages.

## 13. NAT

NAT means Network Address Translation.

It translates network addresses between networks.

Types:

- Static NAT.
- Dynamic NAT.
- PAT.

Private IPv4 ranges:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

## 14. HTTP, HTTPS and SSH

- HTTP: Web communication, commonly TCP port 80.
- HTTPS: HTTP protected using TLS, commonly TCP port 443.
- SSH: Secure remote administration, commonly TCP port 22.

## 15. Firewalls

A firewall filters network traffic according to security policies.

Examples:

- Packet-filtering firewall.
- Stateful firewall.
- Proxy firewall.
- Next-generation firewall.
- Web Application Firewall.

Check UFW status:

```bash
sudo ufw status
```

## 16. Nmap

Nmap means Network Mapper.

It is used for network discovery and security auditing.

Check installation:

```bash
nmap --version
```

Scan your own machine:

```bash
nmap 127.0.0.1
```

Common scan results:

- Open.
- Closed.
- Filtered.

Only scan systems you own or have permission to assess.

## 17. Practical Commands

```bash
ip addr
ip route
ip link show
ip neigh show
ip -br addr
nslookup google.com
ping -c 4 google.com
traceroute google.com
cat /etc/resolv.conf
sudo ufw status
nmap 127.0.0.1
```

## 18. Practical Learning Outcome

In this training session, I learned:

- Network interfaces.
- IPv4 and IPv6.
- MAC addresses.
- DNS and DHCP.
- Routing and gateways.
- TCP and UDP.
- Port numbers.
- OSI and TCP/IP models.
- ARP and NAT.
- Firewalls and Nmap.

## 19. Cybersecurity Applications

These networking concepts are important for:

- SOC Analyst.
- Penetration Tester.
- Network Security Engineer.
- Cloud Security Engineer.
- Digital Forensics Analyst.
- Security Operations.

## 20. Learning Status

Day 02 – Networking Fundamentals.

Practical work and assessments are being completed in a Kali Linux virtual machine.
