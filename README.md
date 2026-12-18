# Lab 7 — Enumeration
### Student Information

| Information | Details |
|---|---|
| Name | MUHAMMAD ZHOFRI DINIE BIN JAFNI |
| Student ID | 52215226011 |
| Group | L01-B03 |
| Programme | Cybersecurity |
| University | Universiti Kuala Lumpur MIIT |
| Course | IKB21403 - Vulnerability Analysis |

----

## 1. Introduction

This lab investigates network services and information exposure using Kali Linux and Metasploitable 2 in VMware. All active target scans were limited to the authorized virtual lab. Public DNS queries used example.com. The objective was to identify services, interpret results and recommend mitigations.

## 2. Lab environment

| Component | Details |
|---|---|
| Attacker | Kali Linux — 192.168.159.129 |
| Target | Metasploitable 2 — 192.168.159.130 |
| Network | 192.168.159.0/24 |
| Tools | Nmap, Netcat, dig, enum4linux, Wireshark and protocol clients |

```bash
ip -br addr
ifconfig
ping -c 4 192.168.159.130
```

The target responded to all four ICMP requests. Keep the vulnerable VM isolated from external networks.

![Figure 1: Kali network configuration](01-kali-ip.png.png)

*Figure 1: Kali network configuration.*

![Figure 2: Target network configuration](02-victim-ip.png.png)

*Figure 2: Target network configuration.*

![Figure 3: Connectivity test](03-connectivity-test.png.png)

*Figure 3: Connectivity test.*

## Section A — Basic Enumeration

### Challenge 1 — NetBIOS Enumeration

**Command(s):**

```bash
nmblookup -A 192.168.159.130
```

**Explanation and result:** I used the Linux alternative to nbtstat. METASPLOITABLE and WORKGROUP were returned; the 20 suffix indicates a file server service.

![Figure 4: NetBIOS results](04-netbios-enumeration.png.png)

*Figure 4: NetBIOS results.*

### Challenge 2 — Fast Nmap Scan

**Command(s):**

```bash
nmap -F 192.168.159.130
```

**Explanation and result:** The fast scan found 18 open TCP ports and 82 closed ports among the 100 scanned.

![Figure 5: Fast port scan](05-fast-nmap-scan.png.png)

*Figure 5: Fast port scan.*

### Challenge 3 — DNS Records

**Command(s):**

```bash
nslookup example.com
dig ANY example.com
dig MX example.com
```

**Explanation and result:** A and AAAA records were returned along with Cloudflare name servers. The MX record was 0 ., a null MX indicating no mail acceptance.

![Figure 6: DNS lookup](17-nslookup.png)

*Figure 6: DNS lookup.*

![Figure 7: DNS records](18-dns-records.png)

*Figure 7: DNS records.*

![Figure 8: MX record](19-dns-mx.png)

*Figure 8: MX record.*

### Challenge 4 — SNMPwalk

**Command(s):**

```bash
snmpwalk -v1 -c public 192.168.159.130
sudo nmap -sU -p161 192.168.159.130
```

**Explanation and result:** The query timed out and UDP 161 was closed. No system information was retrieved.

![Figure 9: SNMP availability](20a-snmp-timeout.png)

*Figure 9: SNMP availability.*

![Figure 10: SNMP package check](20b-snmp-service.png)

*Figure 10: SNMP package check.*

### Challenge 5 — TTL OS Fingerprinting

**Command(s):**

```bash
ping -c 4 192.168.159.130
```

**Explanation and result:** All four replies had TTL 64, consistent with Linux or Unix but not definitive.

![Figure 11: TTL ping](06-ttl-fingerprinting.png.png)

*Figure 11: TTL ping.*

### Challenge 6 — Anonymous LDAP Query

**Command(s):**

```bash
nmap -p389 192.168.159.130
ldapsearch -x -H ldap://192.168.159.130 -b "dc=example,dc=com"
```

**Explanation and result:** TCP 389 was closed and LDAP could not be contacted. No anonymous bind was verified.

![Figure 12: LDAP query](21-22-ldap-enumeration.png)

*Figure 12: LDAP query.*

### Challenge 7 — SMTP VRFY / EXPN

**Command(s):**

```bash
nc 192.168.159.130 25
# SMTP session commands:
VRFY root
EXPN admin
QUIT
```

**Explanation and result:** Postfix returned 252 for VRFY root, which does not confirm a valid mailbox. EXPN returned 502.

![Figure 13: SMTP manual query](23-smtp-enumeration.png)

*Figure 13: SMTP manual query.*

### Challenge 8 — NTP Enumeration

**Command(s):**

```bash
ntpq -p 192.168.159.130
sudo nmap -sU -p123 192.168.159.130
```

**Explanation and result:** No peers were returned. UDP 123 was closed and the target had ntpdate but no ntpd binary.

![Figure 14: NTP port scan](24-ntp-port.png)

*Figure 14: NTP port scan.*

### Challenge 9 — FTP Banner

**Command(s):**

```bash
nc 192.168.159.130 21
```

**Explanation and result:** The banner identified vsFTPd 2.3.4.

![Figure 15: FTP banner](07-ftp-banner.png.png)

*Figure 15: FTP banner.*

### Challenge 10 — Anonymous FTP Login

**Command(s):**

```bash
ftp 192.168.159.130
# Login as anonymous, then ls and bye
```

**Explanation and result:** Anonymous login returned 230. Directory listing completed but no entries were displayed.

![Figure 16: Anonymous FTP session](08-anonymous-ftp.png.png)

*Figure 16: Anonymous FTP session.*

## Section B — Intermediate Enumeration

### Challenge 11 — SMB NSE Enumeration

**Command(s):**

```bash
nmap --script smb-os-discovery -p445 192.168.159.130
nmap --script smb-enum-users -p445 192.168.159.130
```

**Explanation and result:** Samba 3.0.20-Debian and localdomain were identified. The user script returned no usernames.

![Figure 17: SMB OS discovery](09-smb-os-discovery.png.png)

*Figure 17: SMB OS discovery.*

![Figure 18: SMB user script](10-smb-enum-users.png.png)

*Figure 18: SMB user script.*

### Challenge 12 — Enum4linux

**Command(s):**

```bash
enum4linux -a 192.168.159.130
```

**Explanation and result:** The output listed accounts including backup, msfadmin and ftp, and shares print$, tmp, opt, IPC$ and ADMIN$. The tmp share allowed listing; writing was not verified.

![Figure 19: SMB user enumeration](11-enum4linux-users.png.png)

![Figure 20: SMB users and shares](12-enum4linux-shares.png.png)

![Figure 21: SMB password policy attempt](13-enum4linux-policy.png.png)

*Figure 21: SMB users and shares.*

### Challenge 13 — NFS Exports

**Command(s):**

```bash
showmount -e 192.168.159.130
```

**Explanation and result:** The root directory / was exported to wildcard clients (*). Actual file access was not tested.

![Figure 22: NFS exports](14-nfs-exports.png.png)

*Figure 22: NFS exports.*

### Challenge 14 — SNMP NSE

**Command(s):**

```bash
sudo nmap -sU -p161 --script=snmp-sysdescr 192.168.159.130
sudo nmap -sU -p161 --script=snmp-processes 192.168.159.130
```

**Explanation and result:** Both tests found UDP 161 closed; no descriptions or processes were returned.

![Figure 23: SNMP description scan](26-snmp-sysdescr.png)

*Figure 23: SNMP description scan.*

![Figure 24: SNMP process scan](27-snmp-processes.png)

*Figure 24: SNMP process scan.*

### Challenge 15 — DNS Zone Transfer

**Command(s):**

```bash
nmap -p53 192.168.159.130
dig 192.168.159.130 localdomain SOA
dig axfr localdomain 192.168.159.130
```

**Explanation and result:** DNS was reachable, but localdomain returned NXDOMAIN and AXFR failed. This does not establish that all zones reject transfers. No dnsrecon evidence was available.

![Figure 25: DNS port](28-dns-port.png)

*Figure 25: DNS port.*

![Figure 26: SOA query](28b-dns-soa.png)

*Figure 26: SOA query.*

![Figure 27: Zone transfer](29-dns-zone-transfer.png)

*Figure 27: Zone transfer.*

### Challenge 16 — Version Detection

**Command(s):**

```bash
nmap -sV 192.168.159.130
```

**Explanation and result:** 23 TCP ports were open. Versions included OpenSSH 4.7p1, Apache 2.2.8, vsFTPd 2.3.4 and MySQL 5.0.51a.

![Figure 28: Service versions](15-version-detection.png.png)

*Figure 28: Service versions.*

### Challenge 17 — OS Detection

**Command(s):**

```bash
sudo nmap -O 192.168.159.130
```

**Explanation and result:** Linux 2.6 or 2.4 was suggested at 97% confidence, but no exact match was found.

![Figure 29: OS fingerprint](16-os-detection.png.png)

*Figure 29: OS fingerprint.*

### Challenge 18 — Finger Enumeration

**Command(s):**

```bash
nmap -p79 192.168.159.130
finger @192.168.159.130
```

**Explanation and result:** TCP 79 was closed and the connection was refused.

![Figure 30: Finger port](30-finger-port.png)

*Figure 30: Finger port.*

![Figure 31: Finger query](31-finger-enumeration.png)

*Figure 31: Finger query.*

### Challenge 19 — RPC Info

**Command(s):**

```bash
nmap -p111 192.168.159.130
rpcinfo -p 192.168.159.130
```

**Explanation and result:** Portmapper, status, NFS, nlockmgr and mountd were identified.

![Figure 32: RPC port](32-rpc-port.png)

*Figure 32: RPC port.*

![Figure 33: RPC services](33-rpc-enumeration.png)

*Figure 33: RPC services.*

### Challenge 20 — DNSSEC Enumeration

**Command(s):**

```bash
dig +dnssec example.com
dig DNSKEY example.com
dig DS example.com
```

**Explanation and result:** DNSKEY and DS records were retrieved. This alternative demonstrates DNSSEC records, not the required NSEC chain enumeration; no NSEC disclosure was verified.

![Figure 34: DNSSEC query](34-dnssec.png)

*Figure 34: DNSSEC query.*

![Figure 35: DNSKEY records](35-dnskey.png)

*Figure 35: DNSKEY records.*

![Figure 36: DS record](36-ds-record.png)

*Figure 36: DS record.*

## Section C — Advanced Enumeration

### Challenge 21 — Windapsearch LDAP

**Command(s):**

```bash
which windapsearch
nmap -p389,636 192.168.159.130
```

**Explanation and result:** Windapsearch was not installed and both LDAP ports were closed. Privileged groups were not enumerated.

![Figure 37: LDAP prerequisites](37-windapsearch-check.png)

*Figure 37: LDAP prerequisites.*

### Challenge 22 — Correlation Table

**Command(s):**

```bash
sudo nmap -sV -O 192.168.159.130
```

**Explanation and result:** I correlated earlier SMB, SMTP, LDAP and SNMP evidence. Only SMB yielded explicit account names; the required three sources of identity data were not achieved.

![Figure 38: Combined service scan](38-correlation-scan.png)

*Figure 38: Combined service scan.*

| Source | Account | Group | Notes |
|---|---|---|---|
| SMB | msfadmin | Not verified | Account listed |
| SMTP | root | Not verified | VRFY 252, not confirmed |
| LDAP | Not retrieved | Not retrieved | Closed |
| SNMP | Not retrieved | Not retrieved | Closed |

### Challenge 23 — DNS Cache Snooping

**Command(s):**

```bash
dig 192.168.159.130 example.com A +norecurse
dig 192.168.159.130 example.com A
dig 192.168.159.130 example.com A +norecurse
```

**Explanation and result:** Initially the nonrecursive query returned root referrals and no answer. After a recursive query, the nonrecursive query returned two A records with TTL decreasing from 300 to 286 and response time from 48 to 4 ms. This is consistent with cached records.

![Figure 39: Initial nonrecursive query](39-dns-norecurse.png)

*Figure 39: Initial nonrecursive query.*

![Figure 40: Recursive DNS query](40-dns-recursive.png)

*Figure 40: Recursive DNS query.*

![Figure 41: Cached DNS response](41-dns-cache.png)

*Figure 41: Cached DNS response.*

### Challenge 24 — Wireshark OS Detection

**Command(s):**

```bash
ping -c 4 192.168.159.130
```

**Explanation and result:** Wireshark captured ICMP on eth0. The target reply (packet 8) had TTL 64, consistent with Linux. TCP SYN/ACK and window size evidence required by the brief was not captured.

![Figure 42: Wireshark capture](42-wireshark-capture.png)

*Figure 42: Wireshark capture.*

![Figure 43: Target TTL](43-wireshark-ttl.png)

*Figure 43: Target TTL.*

### Challenge 25 — IKE Scan VPN Fingerprinting

**Command(s):**

```bash
sudo nmap -sU -p500 192.168.159.130
sudo ike-scan 192.168.159.130
```

**Explanation and result:** UDP 500 was closed; zero handshakes and notifications were returned. No VPN algorithms were identified.

![Figure 44: IKE port](44-ike-port.png)

*Figure 44: IKE port.*

![Figure 45: IKE scan](45-ike-scan.png)

*Figure 45: IKE scan.*

### Challenge 26 — Full Enumeration Profile

**Command(s):**

```bash
sudo nmap -sV -O -p- 192.168.159.130 -oN full-enumeration.txt
```

**Explanation and result:** The full TCP scan found 30 open and 65,505 closed ports. Exact OS matching failed. The profile below combines previous results.

![Figure 46: Full enumeration scan](46-full-enumeration.png)

*Figure 46: Full enumeration scan.*

| Category | Finding |
|---|---|
| Ports | 30 open TCP |
| OS | Linux likely; exact match unavailable |
| Versions | Apache, Samba, vsFTPd, OpenSSH |
| SMB | Accounts and shares listed |
| DNS | BIND 9.4.2; caching observed |
| LDAP | Unavailable |
| NFS | Root export |
| SNMP | Unavailable |
| NTP | Unavailable |
| RPC | Five service types |

### Challenge 27 — IPv6 Discovery

**Command(s):**

```bash
ifconfig eth0
# On Kali:
ping -6 -c 4 fe80::20c:29ff:fec1:6ab4%eth0
sudo nmap -6 -O -e eth0 fe80::20c:29ff:fec1:6ab4%eth0
```

**Explanation and result:** The target link-local address responded with zero packet loss. Four of the 1,000 scanned TCP ports were open: 22, 53, 2121 and 5432. No exact OS match.

![Figure 47: IPv6 address](47-ipv6-address.png)

*Figure 47: IPv6 address.*

![Figure 48: IPv6 ping](48-ipv6-ping.png)

*Figure 48: IPv6 ping.*

![Figure 49: IPv6 scan](49-ipv6-nmap.png)

*Figure 49: IPv6 scan.*

### Challenge 28 — NTP Trace

**Command(s):**

```bash
sudo nmap -sU -p123 192.168.159.130
ntptrace 192.168.159.130
```

**Explanation and result:** UDP 123 was closed. The screenshot shows the trace command started but no hierarchy or final trace output was captured.

![Figure 50: NTP port verification](50-ntp-port.png)

![Figure 51: NTP trace attempt](51-ntp-trace.png)

*Figure 51: NTP trace attempt.*

### Challenge 29 — SMTP Enumeration via Nmap

**Command(s):**

```bash
nmap -sV -p25 192.168.159.130
nmap --script smtp-commands -p25 192.168.159.130
nmap --script smtp-enum-users -p25 192.168.159.130
nmap -p25 --script=smtp-open-relay 192.168.159.130
```

**Explanation and result:** Postfix supported VRFY and STARTTLS. User enumeration returned an unhandled RCPT status code. All open relay tests failed; the server did not appear to be an open relay.

![Figure 52: SMTP version](52-smtp-version.png)

*Figure 52: SMTP version.*

![Figure 53: SMTP commands](53-smtp-commands.png)

*Figure 53: SMTP commands.*

![Figure 54: SMTP users](54-smtp-users.png)

*Figure 54: SMTP users.*

![Figure 55: SMTP open relay](55-smtp-open-relay.png)

*Figure 55: SMTP open relay.*

### Challenge 30 — Final CTF Enumeration

The following table consolidates the evidence from the previous challenges.

| Category | Result |
|---|---|
| OS | Linux consistent with lab VM |
| TCP ports | 30 open |
| SMB | Accounts and shares listed |
| SNMP | Closed |
| DNS zone transfer | Failed for tested zone |
| LDAP | Closed |
| NFS | Root export |
| SMTP | Commands identified; usernames not confirmed |
| IKE | Closed |
| IPv6 | Responding; four scanned ports open |
| NTP | Closed |
| FTP | Anonymous login successful |
| RPC | Five service types identified |

## Security recommendations

- Upgrade outdated software and disable unnecessary services.
- Restrict SMB and NFS access to authorized clients; remove anonymous FTP access.
- Restrict DNS recursion and zone transfers to authorized clients.
- Apply firewall policies consistently to IPv4 and IPv6.
- Replace plaintext remote access protocols with secure alternatives.

## Conclusion

All 30 challenge topics were addressed, but several tests were unsuccessful or only partially fulfilled. The lab demonstrated how enumeration identifies exposed services and configuration weaknesses. Missing LDAP, SNMP, NTP and IKE services limited the findings. The final CTF full-mark threshold of 10 successfully identified categories cannot be confirmed.

## References

- IKB21403, Lab - C5 Enumeration, course handout.
- [Nmap documentation](https://nmap.org/book/man.html)
- [Wireshark documentation](https://www.wireshark.org/docs/)
