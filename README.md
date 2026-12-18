
# IKB21403 - VULNERABILITY ANALYSIS
## Chapter 5: Enumeration Technical Report

### Student Information

| Information | Details |
|---|---|
| Name | MUHAMMAD ZHOFRI DINIE BIN JAFNI |
| Student ID | 52215226011 |
| Group | L01-B03 |
| Programme | Cybersecurity |
| University | Universiti Kuala Lumpur MIIT |
| Course | IKB21403 - Vulnerability Analysis |

---

## 1.0 Introduction

Enumeration is an important process in vulnerability analysis used to collect detailed information about a target system. It helps identify network services, user accounts, shared directories, operating systems and software versions.

In this laboratory exercise, Kali Linux was used as the attacker machine, while Metasploitable 2 was used as the victim machine. Ten enumeration challenges were performed in a controlled virtual laboratory environment.

---

## 2.0 Objectives

- To identify open ports and network services.
- To enumerate user accounts and shared directories.
- To identify operating systems and software versions.
- To discover potential security weaknesses.
- To recommend suitable security improvements.

---

## 3.0 Laboratory Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Attacker OS | Kali Linux |
| Attacker IP | 192.168.159.129 |
| Victim OS | Metasploitable 2 |
| Victim IP | 192.168.159.130 |
| Subnet Mask | 255.255.255.0 |
| Network | 192.168.159.0/24 |

### 3.1 Attacker IP Configuration

Command:

```bash
ip -br addr
ifconfig
```

![Kali Linux IP](images/01-kali-ip.png)

*Figure 1: Kali Linux Attacker IP Address Configuration.*

The commands were used to identify the network configuration of Kali Linux. The active eth0 interface was assigned the IP address 192.168.159.129.

### 3.2 Victim IP Configuration

Command:

```bash
ifconfig
```

![Victim IP](images/02-victim-ip.png)

*Figure 2: Metasploitable 2 Victim IP Address Configuration.*

The victim machine was assigned the IP address 192.168.159.130. Both machines were configured within the same IP subnet.

### 3.3 Network Connectivity Test

Command:

```bash
ping -c 4 192.168.159.130
```

![Connectivity Test](images/03-connectivity-test.png)

*Figure 3: Network Connectivity Test Between Attacker and Victim Machines.*

The ping command successfully verified communication between both machines. Four packets were transmitted and received with 0% packet loss.

---

## 4.0 Enumeration Challenges

## 4.1 Challenge 1 - NetBIOS Enumeration

### Objective

To identify the hostname, workgroup and NetBIOS services of the victim machine.

### Command

```bash
nmblookup -A 192.168.159.130
```

### Result

![NetBIOS Enumeration](images/04-netbios-enumeration.png)

*Figure 4: NetBIOS Enumeration Using Nmblookup.*

| Parameter | Finding |
|---|---|
| Hostname | METASPLOITABLE |
| Workgroup | WORKGROUP |
| NetBIOS 00 | Hostname |
| NetBIOS 03 | Messenger service |
| NetBIOS 20 | File server service |

### Explanation

The nmblookup command was used as a Linux alternative to the Windows nbtstat command. It successfully identified the hostname, workgroup and active NetBIOS services.

### Security Recommendation

Disable unnecessary NetBIOS services and restrict SMB access to trusted devices.

---

## 4.2 Challenge 2 - Fast Nmap Scan

### Objective

To identify open TCP ports and available network services.

### Command

```bash
nmap -F 192.168.159.130
```

### Result

![Fast Nmap Scan](images/05-fast-nmap-scan.png)

*Figure 5: Fast Port Scanning Using Nmap.*

| Port | State | Service |
|---|---|---|
| 21 | Open | FTP |
| 22 | Open | SSH |
| 23 | Open | Telnet |
| 25 | Open | SMTP |
| 53 | Open | DNS |
| 80 | Open | HTTP |
| 111 | Open | RPCbind |
| 139 | Open | NetBIOS |
| 445 | Open | SMB |
| 513 | Open | Login |
| 514 | Open | Shell |
| 2049 | Open | NFS |
| 2121 | Open | CCProxy-FTP |
| 3306 | Open | MySQL |
| 5432 | Open | PostgreSQL |
| 5900 | Open | VNC |
| 6000 | Open | X11 |
| 8009 | Open | AJP13 |

### Explanation

The fast scan identified 18 open TCP ports and 82 closed TCP ports. The number of exposed services increases the potential attack surface of the victim machine.

### Security Recommendation

Close unnecessary ports and configure firewall rules to restrict network access.

---

## 4.3 Challenge 5 - TTL OS Fingerprinting

### Objective

To estimate the operating system based on the TTL value.

### Command

```bash
ping -c 4 192.168.159.130
```

### Result

![TTL Fingerprinting](images/06-ttl-fingerprinting.png)

*Figure 6: Operating System Fingerprinting Using TTL Values.*

| Parameter | Result |
|---|---|
| TTL | 64 |
| Estimated OS | Linux / Unix |
| Packet Loss | 0% |
| Average Response Time | 0.490 ms |

### Explanation

The ping response returned a TTL value of 64, which is commonly associated with Linux-based operating systems. However, TTL alone cannot confirm the exact operating system.

### Security Recommendation

Restrict unnecessary ICMP traffic where appropriate and maintain updated operating systems.

---

## 4.4 Challenge 9 - FTP Banner

### Objective

To identify the FTP software version running on the victim machine.

### Command

```bash
nc 192.168.159.130 21
```

### Result

![FTP Banner](images/07-ftp-banner.png)

*Figure 7: FTP Banner and Service Version Enumeration Using Netcat.*

| Parameter | Result |
|---|---|
| Port | 21 |
| Service | FTP |
| Software | vsFTPd |
| Version | 2.3.4 |
| Response Code | 220 |

### Explanation

Netcat successfully connected to the FTP service and retrieved the server banner. The banner revealed that the server was running vsFTPd version 2.3.4.

### Security Recommendation

Update outdated FTP software and use secure file transfer protocols such as SFTP.

---

## 4.5 Challenge 10 - Anonymous FTP Login

### Objective

To determine whether the FTP server allows anonymous access.

### Commands

```bash
ftp 192.168.159.130
```

Username:

```text
anonymous
```

FTP commands:

```text
ls
bye
```

### Result

![Anonymous FTP](images/08-anonymous-ftp.png)

*Figure 8: Anonymous FTP Login and Directory Enumeration.*

| Parameter | Result |
|---|---|
| Username | anonymous |
| Login Response | 230 Login successful |
| Remote System | UNIX |
| Directory Listing | Successful, no entries displayed |
| Anonymous Access | Enabled |

### Explanation

The FTP server allowed anonymous login without requiring a registered user account. The directory listing command was successful, although no files or directories were displayed.

### Security Recommendation

Disable anonymous FTP access unless required and restrict access using proper authentication.

---

## 4.6 Challenge 11 - SMB NSE Enumeration

### Objective

To identify operating system information and exposed SMB user accounts.

### Commands

```bash
nmap --script smb-os-discovery -p445 192.168.159.130
```

```bash
nmap --script smb-enum-users -p445 192.168.159.130
```

### Result

![SMB OS Discovery](images/09-smb-os-discovery.png)

*Figure 9: SMB Operating System Discovery Using Nmap NSE.*

![SMB User Enumeration](images/10-smb-enum-users.png)

*Figure 10: SMB User Enumeration Using Nmap NSE.*

| Parameter | Result |
|---|---|
| SMB Port | 445 |
| Operating System | Unix |
| Samba Version | 3.0.20-Debian |
| Computer Name | metasploitable |
| Domain | localdomain |
| FQDN | metasploitable.localdomain |
| User Enumeration | No usernames returned |

### Explanation

The SMB operating system discovery script successfully identified the Samba version, hostname and domain information. However, the SMB user enumeration script did not return any usernames.

### Security Recommendation

Update Samba, disable SMBv1 and restrict SMB connections to authorized devices.

---

## 4.7 Challenge 12 - Enum4linux

### Objective

To enumerate user accounts, shared directories and SMB configuration.

### Command

```bash
enum4linux -a 192.168.159.130
```

### User Enumeration

![Enum4linux Users](images/11-enum4linux-users.png)

*Figure 11: Enum4linux User Enumeration.*

Examples of discovered user accounts:

| Username | RID |
|---|---|
| backup | 0x42c |
| msfadmin | 0xbb8 |
| telnetd | 0x4c8 |
| postfix | 0x4bc |
| service | 0xbbc |
| ftp | 0x4be |
| tomcat55 | 0x4c4 |

### SMB Share Enumeration

![Enum4linux Shares](images/12-enum4linux-shares.png)

*Figure 12: Enum4linux SMB Share Enumeration.*

| Share | Mapping | Listing |
|---|---|---|
| print$ | Denied | N/A |
| tmp | OK | OK |
| opt | Denied | N/A |
| IPC$ | N/A | N/A |
| ADMIN$ | Denied | N/A |

### Password Policy Enumeration

![Password Policy](images/13-enum4linux-policy.png)

*Figure 13: Enum4linux Password Policy Enumeration.*

The password policy enumeration was attempted. The final password policy findings require verification from the captured screenshot.

### Explanation

Enum4linux successfully discovered multiple user accounts and SMB shares. The tmp share allowed mapping and directory listing, which indicates a potential information disclosure risk. Write access was not confirmed.

### Security Recommendation

Restrict anonymous SMB enumeration and configure appropriate permissions for shared directories.

---

## 4.8 Challenge 13 - NFS Exports

### Objective

To identify directories exported through the NFS service.

### Command

```bash
showmount -e 192.168.159.130
```

### Result

![NFS Exports](images/14-nfs-exports.png)

*Figure 14: NFS Shared Directory Enumeration Using Showmount.*

| Parameter | Result |
|---|---|
| Exported Directory | / |
| Allowed Clients | * |
| Service | NFS |

### Explanation

The showmount command revealed that the root directory was exported through NFS to any client. This configuration could expose sensitive system files depending on the configured access permissions.

### Security Recommendation

Restrict NFS exports to authorized IP addresses and avoid exporting the entire root directory.

---

## 4.9 Challenge 16 - Version Detection

### Objective

To identify network services and their software versions.

### Command

```bash
nmap -sV 192.168.159.130
```

### Result

![Version Detection](images/15-version-detection.png)

*Figure 15: Network Service Version Detection Using Nmap.*

| Port | Service | Version |
|---|---|---|
| 21 | FTP | vsFTPd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 139, 445 | SMB | Samba 3.X - 4.X |
| 2049 | NFS | Version 2-4 |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | 5.0.51a |
| 5432 | PostgreSQL | 8.3.0 - 8.3.7 |
| 5900 | VNC | Protocol 3.3 |
| 6667 | IRC | UnrealIRCd |
| 8180 | HTTP | Apache Tomcat/Coyote 1.1 |

### Explanation

The version detection scan identified 23 open TCP ports and 977 closed TCP ports. Several outdated software versions were discovered, indicating potential security weaknesses that require further assessment.

### Security Recommendation

Apply security patches, upgrade outdated software and remove unnecessary services.

---

## 4.10 Challenge 17 - OS Detection

### Objective

To identify the victim operating system using Nmap fingerprinting.

### Command

```bash
sudo nmap -O 192.168.159.130
```

### Result

![OS Detection](images/16-os-detection.png)

*Figure 16: Operating System Detection Using Nmap Fingerprinting.*

| Parameter | Result |
|---|---|
| Estimated OS | Linux 2.6.X / 2.4.X |
| Match Confidence | 97% |
| Network Distance | 1 hop |
| Open TCP Ports | 23 |
| Closed TCP Ports | 977 |
| Exact OS Match | Not identified |

### Explanation

Nmap identified Linux as the most likely operating system with a 97% match confidence. Although no exact operating system match was obtained, the findings supported the earlier TTL fingerprinting results.

### Security Recommendation

Upgrade outdated operating systems and apply the latest available security patches.

---

## 5.0 Summary of Findings

| Challenge | Finding | Status |
|---|---|---|
| 1 | Hostname and workgroup discovered | Completed |
| 2 | 18 open TCP ports discovered | Completed |
| 5 | TTL 64 indicates Linux / Unix | Completed |
| 9 | vsFTPd 2.3.4 identified | Completed |
| 10 | Anonymous FTP login enabled | Completed |
| 11 | SMB system information discovered; no users returned | Completed |
| 12 | User accounts and SMB shares discovered | Completed |
| 13 | Root directory exported through NFS | Completed |
| 16 | Outdated service versions identified | Completed |
| 17 | Linux OS fingerprint with 97% match | Completed |

Total challenges performed: 10/10.

---

## 6.0 Security Risk Assessment

The following risk levels are preliminary estimates based on the enumeration findings.

| Security Finding | Estimated Risk | Recommended Mitigation |
|---|---|---|
| Root directory exported through NFS | High | Restrict NFS exports |
| Outdated software versions | High | Update and patch software |
| Anonymous FTP access | Medium | Disable anonymous login |
| SMB information disclosure | Medium | Restrict SMB permissions |
| Multiple exposed services | Medium | Configure firewall rules |
| Operating system disclosure | Low | Reduce unnecessary information exposure |

---

## 7.0 Discussion

The enumeration process successfully collected detailed information about the Metasploitable 2 victim machine. Different tools provided different types of information, including open ports, service versions, operating system details, user accounts and shared directories.

The results revealed several insecure configurations, particularly anonymous FTP access, accessible SMB shares and unrestricted NFS export configuration. These findings demonstrate the importance of enumeration in identifying potential security weaknesses before further vulnerability assessment.

Some enumeration methods did not return complete results. For example, the SMB NSE user enumeration script did not discover usernames, while Enum4linux successfully identified several user accounts. This demonstrates the benefit of using multiple enumeration tools.

---

## 8.0 Conclusion

In conclusion, all ten selected enumeration challenges were performed using Kali Linux and Metasploitable 2. The laboratory exercise improved my understanding of network enumeration, service identification, operating system fingerprinting and security assessment.

The findings showed that outdated software and insecure network configurations can increase security risks. Proper authentication, firewall configuration, software updates and access control should be implemented to improve system security.

All activities were performed for educational purposes within an authorized virtual laboratory environment.

---

## 9.0 References

1. IKB21403 Vulnerability Analysis - Chapter 5 Enumeration Laboratory Manual.
2. Nmap Documentation: https://nmap.org/book/man.html
3. Kali Linux Tools: https://www.kali.org/tools/
4. Metasploitable 2: https://www.vulnhub.com/entry/metasploitable-2,29/

---

**END OF REPORT**
