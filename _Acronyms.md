---
tags: [reference, acronyms, glossary]
created: 2025-05-21
---

# 📋 Acronyms Quick Reference

## General / Models

| Acronym | Full Form | See Also |
|---------|-----------|----------|
| **OSI** | Open Systems Interconnection | [[OSI Model]] |
| **ISO** | International Organization for Standardization | [[Protocols and Standards]] |
| **IEEE** | Institute of Electrical and Electronics Engineers | [[Protocols and Standards]] |
| **IETF** | Internet Engineering Task Force | [[Protocols and Standards]] |
| **ITU-T** | International Telecommunication Union | [[Protocols and Standards]] |
| **TCP/IP** | Transmission Control Protocol / Internet Protocol | [[OSI Model vs TCP IP]] |
| **FQDN** | Fully Qualified Domain Name | [[DNS and DDNS]] |

## Network Layer

| Acronym | Full Form | See Also |
|---------|-----------|----------|
| **IP** | Internet Protocol | [[Logical Addressing IPv4]] |
| **IPv4** | Internet Protocol version 4 | [[Logical Addressing IPv4]] |
| **IPv6** | Internet Protocol version 6 | [[IPv6]] |
| **ICMP** | Internet Control Message Protocol | — |
| **ARP** | Address Resolution Protocol | [[ARP]] |
| **RARP** | Reverse Address Resolution Protocol | [[RARP]] |
| **BOOTP** | Bootstrap Protocol | [[BOOTP and DHCP]] |
| **DHCP** | Dynamic Host Configuration Protocol | [[BOOTP and DHCP]] |
| **NAT** | Network Address Translation | [[Logical Addressing IPv4]] |
| **CIDR** | Classless Inter-Domain Routing | [[Logical Addressing IPv4]] |
| **OSPF** | Open Shortest Path First | [[Delivery Forwarding and Unicast Routing]] |
| **RIP** | Routing Information Protocol | [[Delivery Forwarding and Unicast Routing]] |
| **BGP** | Border Gateway Protocol | [[Delivery Forwarding and Unicast Routing]] |

## Transport Layer

| Acronym | Full Form | See Also |
|---------|-----------|----------|
| **TCP** | Transmission Control Protocol | [[TCP]] |
| **UDP** | User Datagram Protocol | [[UDP]] |
| **SCTP** | Stream Control Transmission Protocol | [[SCTP]] |
| **AIMD** | Additive Increase Multiplicative Decrease | [[Congestion Control]] |
| **MSS** | Maximum Segment Size | [[TCP]] |
| **RTT** | Round Trip Time | [[Packet Delay and Loss]] |
| **RTO** | Retransmission Timeout | [[Congestion Control]] |
| **cwnd** | Congestion Window | [[Congestion Control]] |
| **rwnd** | Receiver Window | [[TCP]] |

## Data Link Layer

| Acronym | Full Form | See Also |
|---------|-----------|----------|
| **CRC** | Cyclic Redundancy Check | [[Cyclic Redundancy Check]] |
| **ARQ** | Automatic Repeat reQuest | [[Flow Control and Error Control]] |
| **GBN** | Go-Back-N | [[Go-Back-N ARQ]] |
| **SR** | Selective Repeat | [[Selective Repeat ARQ]] |
| **MAC** | Media Access Control | [[Random Access Protocols]] |
| **CSMA/CD** | Carrier Sense Multiple Access / Collision Detection | [[CSMA CD]] |
| **CSMA/CA** | Carrier Sense Multiple Access / Collision Avoidance | [[CSMA CA]] |
| **LLC** | Logical Link Control | [[OSI Model]] |
| **NAK** | Negative Acknowledgment | [[Selective Repeat ARQ]] |

## Application Layer

| Acronym | Full Form | See Also |
|---------|-----------|----------|
| **DNS** | Domain Name System | [[DNS and DDNS]] |
| **DDNS** | Dynamic DNS | [[DNS and DDNS]] |
| **HTTP** | Hypertext Transfer Protocol | [[WWW and HTTP]] |
| **HTTPS** | HTTP Secure | [[WWW and HTTP]] |
| **FTP** | File Transfer Protocol | [[FTP]] |
| **SMTP** | Simple Mail Transfer Protocol | [[EMAIL]] |
| **POP3** | Post Office Protocol v3 | [[EMAIL]] |
| **IMAP** | Internet Message Access Protocol | [[EMAIL]] |
| **MIME** | Multipurpose Internet Mail Extensions | [[EMAIL]] |
| **TELNET** | Telecommunication Network | [[TELNET]] |
| **SSH** | Secure Shell | [[TELNET]] |
| **SNMP** | Simple Network Management Protocol | [[SNMP]] |
| **MIB** | Management Information Base | [[SNMP]] |
| **OID** | Object Identifier | [[SNMP]] |
| **NVT** | Network Virtual Terminal | [[TELNET]] |

## Security / QoS

| Acronym | Full Form | See Also |
|---------|-----------|----------|
| **SSL** | Secure Sockets Layer | [[Cryptography Basics]] |
| **TLS** | Transport Layer Security | [[Cryptography Basics]] |
| **AES** | Advanced Encryption Standard | [[Cryptography Basics]] |
| **RSA** | Rivest–Shamir–Adleman | [[Cryptography Basics]] |
| **ECC** | Elliptic Curve Cryptography | [[Cryptography Basics]] |
| **CA** | Certificate Authority | [[Cryptography Basics]] |
| **QoS** | Quality of Service | [[Quality of Service]] |
| **RSVP** | Resource Reservation Protocol | [[Quality of Service]] |
| **DiffServ** | Differentiated Services | [[Quality of Service]] |
| **FIFO** | First In First Out | [[Quality of Service]] |
| **WFQ** | Weighted Fair Queuing | [[Quality of Service]] |

## Important Port Numbers (Remember these!)

| Port | Protocol | Transport | Use |
|:----:|:--------:|:---------:|-----|
| **20** | FTP-Data | TCP | File transfer data |
| **21** | FTP-Control | TCP | File transfer control |
| **22** | SSH | TCP | Secure remote login |
| **23** | TELNET | TCP | Remote login (insecure) |
| **25** | SMTP | TCP | Email sending |
| **53** | DNS | UDP/TCP | Domain name resolution |
| **67/68** | DHCP | UDP | IP address assignment |
| **80** | HTTP | TCP | Web browsing |
| **110** | POP3 | TCP | Email receiving |
| **143** | IMAP | TCP | Email receiving (with folders) |
| **161/162** | SNMP | UDP | Network management |
| **443** | HTTPS | TCP | Secure web browsing |

---

## Related Notes
- [[_Index]]
- [[_HowToUse]]
