# Ethical Hacking Lab 01: Reconnaissance and Enumeration

Hands-on lab from my **Ethical Hacking** course (ICT University, YaoundÃ©). I ran every command from the course exercise *"Ethical hacking first step: command line"* on **my own virtual lab** and wrote down the **real results**, with screenshots and a simple interpretation of each one.

> Recon and enumeration is the **first phase of any penetration test**: before attacking, you find out **which machines exist**, **which ports are open**, **which services and versions run**, and **what information leaks**.

All of this was done in an **isolated lab** that I own. Never scan machines you don't have permission to test.

---

## Lab setup

| Machine | Role | IP address |
|---|---|---|
| **pfSense** | Firewall / gateway / DHCP server | LAN `10.10.10.1` |
| **Kali Linux** | Attacker (analysis machine) | `10.10.10.100` |
| **Ubuntu Server + DVWA** | Vulnerable web application | `10.10.10.101` |
| **Metasploitable 2** | Vulnerable Linux server | `10.10.10.104` |
| **Windows Server 2022** | Windows machine / domain controller role | given by pfSense DHCP |

Hypervisor: **VirtualBox**. Lab network: an internal network called `labnet`, range **`10.10.10.0/24`**.

### Difference from the course PDF
The PDF assumes a **Host-Only** network `192.168.56.0/24` with no gateway. My lab uses an **internal network behind pfSense**:
- **pfSense hands out the IPs** (DHCP), so addresses are dynamic (`.100` to `.150`).
- The targets are still on **one subnet**, so Kali reaches them **directly at layer 2**, without passing through a router.
- pfSense is only needed to reach **another** network, such as the internet.

**Start order:** pfSense first (it gives out the IPs), then Kali, then the targets.

### Topology (star, through the hypervisor's virtual switch)
```
                Internet
                    |
              WAN (NAT)
              [ pfSense ]  10.10.10.1  (gateway + DHCP + firewall)
                    |
   ========= labnet 10.10.10.0/24 (virtual switch) =========
        |               |                 |              |
     [Kali]      [Ubuntu + DVWA]   [Metasploitable 2] [Windows Server]
     .100            .101              .104             (DHCP)
   attacker         target            target            target
```

---

## Part 1: Verify Kali's configuration

**Goal:** check the attacker machine before using it. *Where am I? Which network am I on? How do I reach the targets?*

### `ip a`: show network cards and IP addresses
![ip a](screenshots/part1-ip-a.png)

| Card | Result | Meaning |
|---|---|---|
| `lo` | `127.0.0.1/8` | loopback: the machine talking to itself |
| `eth0` | UP, no IPv4 | internet card (VirtualBox NAT), not in use, so Kali is isolated |
| **`eth1`** | **`inet 10.10.10.100/24`** `dynamic` | **Kali's lab IP**, given by pfSense DHCP |
| `docker0` | `172.17.0.1/16`, DOWN | Docker's virtual network, unused |

**Interpretation:** Kali has the address **10.10.10.100/24**, so it belongs to the network **10.10.10.0/24** and is correctly connected to the lab. The address was assigned dynamically by the pfSense DHCP server.

### `ip route`: show the routing table
![ip route](screenshots/part1-ip-route.png)

```
10.10.10.0/24 dev eth1 proto kernel scope link src 10.10.10.100 metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
```

**Interpretation:** the local route to **10.10.10.0/24** exists (through eth1). There is **no `default` route**, which confirms the network is **isolated**: Kali only reaches the lab, not the internet. No gateway is needed because all the machines are on the **same subnet**.

---

## Part 2: Basic connectivity test

**Goal:** Kali has an IP. Can it actually **talk** to a target?

`ping` sends **ICMP echo requests**; a live machine answers with **echo replies**. `-c 4` sends 4 packets.

```bash
for ip in 10.10.10.101 10.10.10.102 10.10.10.150; do ping -c 4 -W 1 $ip; echo; done
```
![ping](screenshots/part2-ping.png)

**Positive result (10.10.10.101):**
```
64 bytes from 10.10.10.101: icmp_seq=1 ttl=64 time=3.83 ms
4 packets transmitted, 4 received, 0% packet loss
```
The machine answers ICMP, so it is **active and reachable** from Kali. `ttl=64` suggests a **Linux** system (Windows usually uses 128).

**Negative result (10.10.10.102 and 10.10.10.150):**
```
From 10.10.10.100 icmp_seq=1 Destination Host Unreachable
4 packets transmitted, 0 received, +3 errors, 100% packet loss
```
Kali itself reports the error: it asked the network "who has 10.10.10.102?" (ARP) and **nobody answered**. Either the machine is off, not on this network, or it filters ICMP. Connectivity is **not confirmed**.

**Lesson:** ping only tests addresses you **guess**. I guessed `.102`, but Metasploitable was really at `.104`. That's why we need a **discovery** tool (Part 3).

---

## Part 3: Discover active hosts

**Goal:** find **every** live machine on the network automatically.

`netdiscover` sends **ARP requests** ("who has 10.10.10.X? tell me your MAC") to every address. On a local network every running machine must answer ARP, **even if it blocks ping**.

```bash
sudo netdiscover -i eth1 -r 10.10.10.0/24 -P
```
![netdiscover](screenshots/part3-netdiscover.png)

```
 IP            At MAC Address     Count  Len  MAC Vendor / Hostname
 10.10.10.1    08:00:27:df:bb:2b    1    60   PCS Systemtechnik GmbH
 10.10.10.101  08:00:27:8a:30:98    1    60   PCS Systemtechnik GmbH
 10.10.10.104  08:00:27:0d:1d:a8    1    60   PCS Systemtechnik GmbH
-- Active scan completed, 3 Hosts found.
```

| IP | Machine |
|---|---|
| 10.10.10.1 | pfSense (gateway) |
| 10.10.10.101 | Ubuntu + DVWA |
| 10.10.10.104 | **Metasploitable 2** |

"PCS Systemtechnik GmbH" and MACs starting with `08:00:27` are **VirtualBox** virtual cards. Kali doesn't list itself.

**Interpretation:** 3 active hosts were found with ARP. The lab is correctly configured and the targets are online.

**Mistake I made (and learned from):** without `-i eth1`, netdiscover listened on `eth0` (the unused card) and found **0 hosts**. With several network cards, **always choose the interface**.

---

## Part 4: Global scan with Nmap

**Goal:** the same question (who is alive?) with **nmap**, the tool used for everything after. `-sn` means **no port scan**, host discovery only: fast and quiet.

```bash
nmap -sn 10.10.10.0/24
```
![nmap -sn](screenshots/part4-nmap-sn.png)

```
Nmap scan report for pfSense.home.arpa (10.10.10.1)   Host is up
Nmap scan report for 10.10.10.101                      Host is up
Nmap scan report for 10.10.10.104                      Host is up
Nmap scan report for 10.10.10.100                      Host is up
Nmap done: 256 IP addresses (4 hosts up) scanned in 2.28 seconds
```

**Interpretation:** 4 hosts are up: the gateway, two targets, and Kali itself (nmap counts the scanning machine). This **confirms** the netdiscover result.

**Why two tools?** netdiscover uses only ARP, so it works only on the local network. nmap combines several methods (ARP, ICMP, TCP), so it also works across routers. Two tools agreeing is a **cross-check**.

---

## Part 5: Metasploitable 2 enumeration

**Goal:** study **one target in depth**: open ports â†’ services and versions â†’ known vulnerabilities â†’ leaked users and shares.

A **network service** is a program waiting on a port for visitors: an FTP server (port 21), a web server (80), a database (3306). Picture a building: the IP is the address, the **ports are the doors**, the **services are the shops behind them**.

### `sudo nmap -A 10.10.10.104`
`-A` (aggressive) = port scan + **version detection** (`-sV`) + **OS detection** (`-O`, needs sudo) + **default scripts** (`-sC`) + traceroute.

![nmap -A](screenshots/part5-nmap-A.png)

**23 open TCP ports** (977 closed), scanned in 32 seconds:

| Port | Service | Version | Why it matters |
|---|---|---|---|
| 21 | FTP | **vsftpd 2.3.4** | known **backdoor** version; `Anonymous FTP login allowed` |
| 22 | SSH | OpenSSH 4.7p1 | very old |
| 23 | **Telnet** | Linux telnetd | remote login with **no encryption** |
| 25 | SMTP | Postfix | `VRFY` enabled, which lets you check which usernames exist |
| 53 | DNS | ISC BIND 9.4.2 | old |
| 80 | HTTP | Apache 2.2.8 | web server ("Metasploitable2 - Linux") |
| 111, 2049 | RPC, **NFS** | | network file sharing |
| 139, 445 | **SMB (Samba)** | **3.0.20** | version with a known remote code execution flaw |
| 512â€“514 | rexec / rlogin / rsh | | ancient, weak authentication |
| 1099 | Java RMI | | known to be exploitable |
| **1524** | **bindshell** | **"Metasploitable root shell"** | **open door to a root command line** |
| 2121 | FTP | ProFTPD 1.3.1 | second FTP server |
| 3306 | MySQL | 5.0.51a | database exposed to the network |
| 5432 | PostgreSQL | 8.3 | database exposed |
| 5900 | VNC | protocol 3.3 | remote desktop |
| 6000 | X11 | access denied | graphical display server |
| 6667 | IRC | **UnrealIRCd 3.2.8.1** | version shipped with a **backdoor** |
| 8009, 8180 | AJP, Tomcat 5.5 | | Java web server, admin pages |

Other useful lines: `OS details: Linux 2.6.9 - 2.6.33` (old kernel), `Computer name: metasploitable`, `message_signing: disabled (dangerous, but default)`, `Network Distance: 1 hop` (same network, no router in between), `SSLv2 supported` (broken encryption).

**Interpretation:** the target exposes **23 network services**, many of them **outdated versions with known vulnerabilities**, insecure protocols (Telnet, rsh), anonymous FTP and an **open root shell on port 1524**. This is typical of a deliberately vulnerable server. **Positive result:** the attack surface is very large. (The PDF's simulated result showed 10 ports; the real scan found 23.)

### `nmap --script vuln 10.10.10.104`
Runs nmap's **vulnerability-checking scripts** against each open service (5.5 minutes).

![nmap vuln](screenshots/part5-nmap-vuln.png)

| Port | Finding | ID |
|---|---|---|
| 21 | **vsFTPd 2.3.4 backdoor: VULNERABLE (Exploitable)** | CVE-2011-2523 |
| 1099 | Java RMI default configuration: **remote code execution** | |
| 25, 5432 | SSL **POODLE** information leak | CVE-2014-3566 |
| 25, 5432 | weak / anonymous Diffie-Hellman, CCS injection (man-in-the-middle) | |
| 8180 | **Slowloris** denial of service: likely vulnerable | CVE-2007-6750 |
| 80, 8180 | exposed paths: `/admin/`, `/manager/html` (Tomcat), `/webdav/`, upload forms | |

**Interpretation:** script scanning **confirms several real vulnerabilities**, including an **exploitable FTP backdoor**, plus exposed admin and upload paths. **Positive result.**

### `enum4linux 10.10.10.104`
Asks the **SMB/Samba** service for information: users, shares, groups, password policy.

![enum4linux](screenshots/part5-enum4linux.png)

- **35 users**, including `root`, `msfadmin`, `user`, `service`, `backup`, `postgres`, `mysql`, `ftp`
- **Shares:** `tmp` (comment *"oh noes!"*), `opt`, `print$`, `IPC$`, `ADMIN$`
- **Password policy:** minimum length 5, **complexity disabled**, **no account lockout**

**Interpretation:** SMB reveals the **user list**, **shares** and a **weak password policy** (no lockout means passwords can be brute-forced). This is very valuable information for an attacker. **Positive result.**

---

## Part 6: Web application enumeration (DVWA, 10.10.10.101)

**Goal:** focus on **one service, the website**: what's on it, how badly it's configured, and what hidden pages exist.

### `nmap -sV -p 80,443 10.10.10.101`
```
80/tcp  open   http   Apache httpd 2.4.68 ((Ubuntu))
443/tcp closed https
```
**Interpretation:** port 80 is open, so a **web server is running** (Apache 2.4.68). Port 443 is closed: **no HTTPS**, so logins travel **unencrypted**.

### `nikto -h http://10.10.10.101`
A **web server scanner**: thousands of test requests looking for misconfigurations.

![nmap + nikto](screenshots/part6-nmap-nikto.png)

8046 requests in 55 seconds, **4 findings**:

| Finding | Simply |
|---|---|
| `X-Frame-Options` header missing | the site can be put in a hidden frame: **clickjacking** |
| `X-Content-Type-Options` header missing | browsers may guess file types wrongly |
| inode leak via ETags (CVE-2003-1418) | small information leak about server files |
| methods `HEAD, GET, POST, OPTIONS` | normal, no dangerous PUT/DELETE (**good**) |

**Interpretation:** the server has a **weak configuration** (missing security headers, small info leak). Not critical alone, but the server is not hardened. nikto checked only the site root `/`, so it did not see DVWA, which lives in a sub-folder.

### `gobuster dir -u http://10.10.10.101 -w /usr/share/wordlists/dirb/common.txt`
**Guesses hidden folders** by trying each word of a wordlist (about 4,600 words).

![gobuster root](screenshots/part6-gobuster.png)

On the root it found only `index.html` (200) and protected files `.htaccess`, `.htpasswd`, `server-status` (403 = exists but forbidden). **Lesson:** gobuster only finds what is **in its wordlist**, and `dvwa` is not in `common.txt`.

### Follow-up: confirm DVWA and scan inside it
```bash
curl -s -o /dev/null -w '%{http_code}' http://10.10.10.101/dvwa/login.php    # 200
gobuster dir -u http://10.10.10.101/dvwa/ -w /usr/share/wordlists/dirb/common.txt
```
![gobuster dvwa](screenshots/part6-gobuster-dvwa.png)

| Path | Status | Meaning |
|---|---|---|
| `/dvwa/login.php` | 200 | **DVWA detected** |
| **`/dvwa/.git/HEAD`** | **200** | **Git folder is public**: the whole source code and history can be downloaded. Serious leak. |
| `/config/`, `/database/` | 301 | config and database folders visible |
| `/php.ini` | 200 | PHP settings file readable |
| `/phpinfo.php` | 302 â†’ login | phpinfo page exists (behind login) |
| `/docs/`, `/tests/`, `/external/`, `/robots.txt` | 301 / 200 | extra folders; robots.txt lists paths to hide |

Status codes: **200** found, **301/302** redirect, **403** forbidden, **404** not found (hidden by gobuster).

**Interpretation:** **hidden paths are discovered**, including an exposed `.git` folder and readable configuration. **Positive result.**

---

## Part 7: Windows enumeration (Windows Server 2022, 10.10.10.103)

The Windows machine was found with an **ARP** scan (`sudo nmap -sn 10.10.10.0/24`). It **does not answer ping** (Windows Firewall), which shows why ARP discovery matters.

### `sudo nmap -Pn -sV -p- 10.10.10.103`
`-p-` = **all 65,535 ports**. `-Pn` = don't ping first (Windows blocks ping, so nmap would think the host is down).

![windows nmap](screenshots/part7-windows-nmap.png)

```
Not shown: 65533 filtered tcp ports (no-response)
5357/tcp open  http  Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
5985/tcp open  http  Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
Service Info: OS: Windows
```

- **65,533 ports `filtered`**: the **Windows Firewall silently drops** the probes (no answer at all). That's different from `closed`, which means the port answers "nothing here".
- **5357**: Web Services for Devices (network discovery).
- **5985**: **WinRM**, Windows remote management (PowerShell remoting). A real entry point if an attacker gets valid credentials.

**Interpretation:** the server is **well protected by its firewall**: only 2 services are visible. Compared with the PDF (135, 139, 445, 3389 open), SMB and RDP are **not exposed** here.

### `enum4linux 10.10.10.103`
![windows enum4linux + AD ports](screenshots/part7-8-windows.png)

```
[+] Got domain/workgroup name: WORKGROUP
WIN-PVKDQVIMV9N <00>  Workstation Service
WIN-PVKDQVIMV9N <20>  File Server Service
[E] Server doesn't allow session using username '', password ''.  Aborting remainder of tests.
```
**Interpretation:** a little leaks through NetBIOS: the **computer name `WIN-PVKDQVIMV9N`** and the workgroup `WORKGROUP`. But the server **refuses anonymous ("null") sessions**, so **no users or shares** are revealed. This is mostly a **negative result**, and it shows a correctly hardened default.

---

## Part 8: Active Directory enumeration

### `nmap -Pn -sV -p 53,88,135,139,389,445,464,636,3268,3269 10.10.10.103`
These are the ports a **domain controller** normally opens:

| Port | Service | Role in AD |
|---|---|---|
| 53 | DNS | finding domain machines |
| 88 | **Kerberos** | login tickets |
| 135 | RPC | remote management |
| 139 / 445 | NetBIOS / SMB | file sharing, policies |
| **389 / 636** | **LDAP / LDAPS** | the user and group directory |
| 464 | kpasswd | password changes |
| 3268 / 3269 | Global Catalog | forest-wide search |

**Result:** **all 10 are `filtered`**.

### `ldapsearch -x -H ldap://10.10.10.103 -s base`
**Result:** `Can't contact LDAP server` (the connection timed out).

**Interpretation (negative result):** my Windows Server is **not promoted to a domain controller yet** (it is in `WORKGROUP`), and its firewall hides these ports. On a real DC (like the PDF's `dc01` / `lab.local`), you would see 53, 88, 389, 445 **open**, `ldapsearch` would return the **domain name** and **hostname**, and `enum4linux` would list **domain users** (Administrator, krbtgtâ€¦) and **groups** (Domain Admins, Domain Users).

**Next step for the lab:** install the **AD DS** role and promote the server to a domain controller, then repeat Part 8.

---

## Part 9: Wireshark and Burp Suite

| Tool | What it does | When I'd use it here |
|---|---|---|
| **Wireshark** (`wireshark`) | captures and shows **every packet** on a network card | watch the ARP requests of Part 3, the ping ICMP packets of Part 2, or the plain-text Telnet/FTP passwords of Metasploitable |
| **Burp Suite** (`burpsuite`) | a **proxy** between the browser and a website: see and modify each HTTP request | intercept DVWA's login form, change parameters, test SQL injection and XSS |

**Interpretation:** Wireshark observes **network traffic**; Burp Suite analyzes **web requests**.

---

## Part 10 and 12: Summary by machine

| Machine | Represents | What I found |
|---|---|---|
| **Metasploitable 2** | vulnerable Linux server | 23 open services, backdoors (vsftpd, UnrealIRCd), root shell on 1524, 35 users, weak password policy |
| **DVWA** | vulnerable web application | Apache on HTTP only, missing security headers, exposed `.git`, config and `php.ini` |
| **Windows Server 2022** | Windows server / workstation | firewall blocks almost everything; only WinRM and WSD open; null sessions refused |
| **Active Directory** | enterprise infrastructure | not a DC yet: AD ports filtered, no LDAP answer |

---

## Part 11: Positive and negative results

- **Positive result:** gives **useful information** (open ports, versions, users, hidden directories). Examples: Metasploitable `nmap -A`, `enum4linux` users, gobuster's `.git`.
- **Negative result:** gives **no useful data** (no reply, filtered ports, access refused). Examples: ping to `.102`, Windows AD ports filtered, `ldapsearch` timeout.

A negative result is **still information**: it tells you the host is off, protected or misidentified, and what to try next.

---

## Part 13: Exam answer example

> The command `nmap -A 10.10.10.104` identifies open ports, services, versions and the operating system. The result shows **23 exposed services**, many outdated with known vulnerabilities (vsftpd 2.3.4 backdoor, Samba 3.0.20) and an open root shell on port 1524, indicating a **highly vulnerable system**. This is a **positive result**.

---

## Part 14: Conclusion

This lab practised **reconnaissance and enumeration** in a controlled environment:
1. **Check the attacker** (IP, network, routes).
2. **Test connectivity** (ping).
3. **Discover hosts** (ARP with netdiscover, nmap `-sn`).
4. **Enumerate each target** (nmap versions and scripts, enum4linux, nikto, gobuster, ldapsearch).
5. **Interpret** every result as positive or negative.

The goal is to **understand the systems and identify their exposure** before any attack. A deliberately vulnerable server (Metasploitable) shows a huge attack surface, while a default Windows Server behind its firewall shows almost nothing.

---

## Abbreviations

| Short | Meaning |
|---|---|
| ARP | Address Resolution Protocol (IP â†’ MAC) |
| DHCP | Dynamic Host Configuration Protocol (hands out IPs) |
| DVWA | Damn Vulnerable Web Application |
| ICMP | Internet Control Message Protocol (ping) |
| SMB | Server Message Block (Windows file sharing; Samba on Linux) |
| LDAP | Lightweight Directory Access Protocol (AD directory) |
| AD / DC | Active Directory / Domain Controller |
| WinRM | Windows Remote Management |
| CVE | Common Vulnerabilities and Exposures (vulnerability ID) |
| TTL | Time To Live (64 â‰ˆ Linux, 128 â‰ˆ Windows) |
| CIDR /24 | network size: 254 usable addresses |
| NAT | Network Address Translation |

*Author: Fanyi Charllson, Software Engineering, ICT University. Lab run and write-up done with the help of Claude (Anthropic).*
