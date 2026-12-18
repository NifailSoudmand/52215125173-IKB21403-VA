# Enumeration Lab – Active Enumeration

## 1. Introduction

This lab involved performing active enumeration against a Metasploitable 2 virtual machine using Kali Linux. The purpose of the lab was to gather information about the target machine, including its network services, open ports, operating system, user accounts and shared resources.

Several enumeration tools and techniques were used, including NetBIOS scanning, Nmap, Ping, FTP, SMB enumeration, Enum4linux and RPC information gathering. These techniques helped identify the services running on the target and collect useful information about its system configuration.

The activities were performed in a controlled virtual lab environment using Kali Linux as the attacker machine and Metasploitable 2 as the target machine.

---

## 2. Lab Environment

### Target Machine – Metasploitable 2

- **Operating System:** Linux
- **IP Address:** `192.168.56.103`
- **Purpose:** Vulnerable target machine used for enumeration.

<img width="736" height="422" alt="image" src="https://github.com/user-attachments/assets/e5a196b4-4d0c-48f3-84fd-096329bc19d9" />


### Attacker Machine – Kali Linux

- **Operating System:** Kali Linux
- **IP Address:** `192.168.56.102`
- **Tools Used:** Nmap, nbtscan, Netcat, FTP, Enum4linux and rpcinfo.

<img width="955" height="435" alt="image" src="https://github.com/user-attachments/assets/a03bbe66-acc3-4002-b651-ab9100e06409" />


Both virtual machines were connected using a VirtualBox Host-only network, allowing them to communicate within the same network.

---

## 3. Active Enumeration

### 3.1 NetBIOS Enumeration – Challenge 1

**Command used:**

`nbtscan 192.168.56.103`

<img width="702" height="130" alt="image" src="https://github.com/user-attachments/assets/e592bfb0-74e3-4c83-b142-d7cbb2f40d32" />


### 3.2 Fast Nmap Scan – Challenge 2

**Command used:**

`nmap -F 192.168.56.103`


Next, I used Nmap with the `-F` option to perform a fast scan of the target. This command checks the 100 most common TCP ports to identify which ports are open and what services are running.

**Findings:**

The scan identified 18 open TCP ports.

| Port | Service | Purpose |
|---|---|---|
| 21 | FTP | File transfer |
| 22 | SSH | Secure remote login |
| 23 | Telnet | Remote login |
| 25 | SMTP | Email transfer |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Web server |
| 111 | RPCbind | RPC service mapping |
| 139 | NetBIOS-SSN | NetBIOS/SMB communication |
| 445 | Microsoft-DS | SMB file sharing |
| 513 | Login | Remote login |
| 514 | Shell | Remote shell |
| 2049 | NFS | Network file sharing |
| 2121 | CCProxy-FTP | FTP-related service |
| 3306 | MySQL | Database service |
| 5432 | PostgreSQL | Database service |
| 5900 | VNC | Remote desktop |
| 6000 | X11 | Graphical display service |
| 8009 | AJP13 | Apache JServ Protocol |

The scan showed that the target has many open ports and network services. This indicates that several services are available for communication with other machines.

**Limitation:** The `-F` option performs a fast scan of the 100 most common TCP ports. Therefore, it does not check every possible port or identify detailed software versions.

<img width="912" height="462" alt="image" src="https://github.com/user-attachments/assets/19c4aac9-40ee-4120-8dc0-112681e7da1b" />


---

### 3.3 TTL OS Fingerprinting – Challenge 5

**Command used:**

`ping -c 4 192.168.56.103`

I used the `ping` command to check network connectivity between the attacker and target machines. The command sends ICMP packets to the target and measures whether it responds.

The returned TTL (Time To Live) value can also provide an initial indication of the target's operating system.

**Findings:**

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- TTL value: 64
- Average response time: Approximately 1.36 ms

The TTL value of 64 commonly indicates a Linux or Unix-based operating system.

**Interpretation:** The target responded successfully to all four requests, confirming that network communication was working. The TTL value also suggested that the target was running Linux or Unix.

**Limitation:** TTL is only an estimate because different operating systems can use similar default TTL values. It cannot confirm the operating system by itself.

<img width="590" height="190" alt="image" src="https://github.com/user-attachments/assets/dd0763ec-b887-4c0a-a0ec-fce121c6bea2" />


---

### 3.4 FTP Banner Enumeration – Challenge 9

**Command used:**

`nc 192.168.56.103 21`

I used Netcat (`nc`) to connect directly to port 21 of the target machine. FTP servers usually display a welcome banner when a connection is established. The banner can reveal the FTP software and its version.

**Findings:**

The server returned:

`220 (vsFTPd 2.3.4)`

This identified the FTP service as vsFTPd version 2.3.4.

**Interpretation:** The FTP banner revealed the software and version running on the target. This information can be used to investigate whether the service has known security weaknesses.

**Limitation:** The banner does not independently confirm that the software version is accurate because service banners can be modified or hidden.

<img width="235" height="46" alt="image" src="https://github.com/user-attachments/assets/ccef860a-ea6c-4fdc-91dd-7e5647f18d85" />


---

### 3.5 Anonymous FTP Login – Challenge 10

**Command used:**

`ftp 192.168.56.103`

After identifying the FTP service, I tested whether the server allowed anonymous login. I entered `anonymous` as the username and pressed Enter without entering a password.

**Findings:**

The FTP server returned:

`230 Login successful.`

Additional information included:

- Username: `anonymous`
- Password: Blank
- Remote system type: UNIX
- Remote directory: `/`
- Directory listing: Completed successfully, but no files or folders were displayed.

**Interpretation:** The server allows users to access the FTP service without providing a personal username or password. This could expose files or information if the anonymous account has access to publicly available directories.

**Limitation:** Although anonymous login was successful, the directory listing was empty. This test did not confirm whether files could be uploaded, modified or deleted.

<img width="498" height="326" alt="image" src="https://github.com/user-attachments/assets/71489106-73f9-4213-ab90-ab13bfc5f769" />


---

### 3.6 SMB NSE Enumeration – Challenge 11

**Commands used:**

`nmap --script smb-os-discovery -p445 192.168.56.103`

`nmap --script smb-enum-users -p445 192.168.56.103`

I used Nmap's SMB scripts to gather information about the target's operating system, Samba version, computer name, domain and user accounts. SMB enumeration is useful for identifying information shared through the Server Message Block service.

**Findings:**

The first command identified:

- Operating System: Unix
- Samba Version: 3.0.20-Debian
- Computer Name: `metasploitable`
- Domain Name: `localdomain`
- FQDN: `metasploitable.localdomain`
- SMB Port: `445`

The second command successfully identified several user accounts, including:

- `msfadmin`
- `user`
- `root`
- `www-data`
- `mysql`
- `postgres`
- `ftp`

The output also indicated that many system accounts were disabled.

**Interpretation:** SMB enumeration revealed information about the target's system and user accounts. Exposing usernames can help attackers understand the system and identify potential accounts for further investigation.

**Limitation:** Discovering an account does not mean that it can be accessed. The enumeration results also showed that many accounts were disabled.

<img width="606" height="332" alt="image" src="https://github.com/user-attachments/assets/b1ac11f8-8631-4306-831b-5921b293ee07" />


<img width="903" height="880" alt="image" src="https://github.com/user-attachments/assets/cee6e6ab-b9a0-406e-a349-1e088bcd1692" />


---

### 3.7 Enum4linux Enumeration – Challenge 12

**Command used:**

`enum4linux -a 192.168.56.103`

Next, I used Enum4linux to perform more detailed enumeration of the SMB service. This tool can collect information about workgroups, user accounts, operating systems and shared folders.

**Findings:**

The command revealed the following information:

- Workgroup: `WORKGROUP`
- Computer Name: `METASPLOITABLE`
- Operating System: Unix
- Samba Version: 3.0.20-Debian
- Anonymous/null session: Allowed
- Multiple user accounts were discovered.

Some of the discovered user accounts included `root`, `msfadmin`, `user`, `www-data`, `postgres`, `mysql` and `ftp`.

The scan also identified several SMB shares:

| Share | Type | Result |
|---|---|---|
| print$ | Disk | Access denied |
| tmp | Disk | Mapping and listing successful |
| opt | Disk | Access denied |
| IPC$ | IPC | Information unavailable |
| ADMIN$ | IPC | Access denied |

The most important result was that the server allowed a connection using an empty username and password. The `tmp` share was also accessible, and its contents could be listed.

**Interpretation:** Enum4linux collected a large amount of information without requiring normal login credentials. The ability to establish a null session and enumerate user accounts and shares may expose information that could help an attacker during further reconnaissance.

**Limitation:** Not every share was accessible. The scan did not confirm write permissions or prove that the discovered user accounts could be used to log in. The OS information retrieval through smbclient also failed, although another method successfully returned server information.

<img width="917" height="720" alt="image" src="https://github.com/user-attachments/assets/2adc383e-5d4a-47c6-b463-cbc33c53c312" />

<img width="862" height="842" alt="image" src="https://github.com/user-attachments/assets/f77ff056-384c-4149-aa15-3eeadca654fa" />

<img width="511" height="536" alt="image" src="https://github.com/user-attachments/assets/1e0aafb7-f62c-456e-bb79-eb9d9d322e38" />

<img width="892" height="582" alt="image" src="https://github.com/user-attachments/assets/1d5c5226-0dfa-48e6-9893-a7d5b3431aab" />

<img width="901" height="632" alt="image" src="https://github.com/user-attachments/assets/3b33e37c-835a-45e1-b90d-beb925daa698" />

<img width="793" height="302" alt="image" src="https://github.com/user-attachments/assets/a16582dc-8e27-4284-b627-480167c68409" />

<img width="882" height="768" alt="image" src="https://github.com/user-attachments/assets/37cc2e20-284d-43fb-8959-672929c6d33f" />

---

### 3.8 Nmap Version Detection – Challenge 16

**Command used:**

`nmap -sV 192.168.56.103`

I used Nmap with the `-sV` option to identify the software and version numbers of services running on the target machine. Unlike the earlier fast scan, this scan attempts to identify the specific applications behind the open ports.

**Findings:**

The scan identified 23 open TCP ports and detected the following software:

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 111 | RPCbind | Version 2 |
| 139, 445 | SMB | Samba smbd 3.X–4.X |
| 512 | exec | netkit-rsh rexecd |
| 513 | login | rlogind |
| 514 | shell | Netkit rshd |
| 1099 | Java RMI | GNU Classpath rmiregistry |
| 1524 | Bindshell | Metasploitable root shell |
| 2049 | NFS | Versions 2–4 |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | 5.0.51a |
| 5432 | PostgreSQL | 8.3.0–8.3.7 |
| 5900 | VNC | Protocol 3.3 |
| 6000 | X11 | Access denied |
| 6667 | IRC | UnrealIRCd |
| 8009 | AJP13 | Apache JServ 1.3 |
| 8180 | HTTP | Apache Tomcat/Coyote |

**Interpretation:** Version detection revealed that the target was running several older service versions, including Apache 2.2.8, OpenSSH 4.7p1, and MySQL 5.0.51a. This information helps identify potentially outdated software and investigate known vulnerabilities.

The scan found 23 open ports, compared with 18 in the earlier fast scan. This is because the fast scan checks a smaller selection of common ports, while the version detection scan checks a larger default selection.

**Limitation:** Nmap's version detection relies on service responses and fingerprint matching. The detected versions may not always be completely accurate, and identifying an older version does not automatically prove that it is vulnerable.
<img width="878" height="547" alt="image" src="https://github.com/user-attachments/assets/bdc5f44f-0b7c-443f-992c-16df8818f9f4" />


---

### 3.9 OS Detection – Challenge 17

**Command used:**

`sudo nmap -O 192.168.56.103`

I used Nmap with the `-O` option to identify the operating system of the target machine. This technique analyses the network responses from the target and compares them with known operating system fingerprints.

**Findings:**

- Target IP: `192.168.56.103`
- Device Type: General purpose
- Detected Operating System: Linux 2.6.X
- Estimated Kernel Range: Linux 2.6.9 – 2.6.33
- Network Distance: 1 hop

**Interpretation:** Nmap identified the target as a Linux machine running a kernel within the 2.6.9–2.6.33 range. This result supports the earlier TTL fingerprinting result, which also suggested that the target was running Linux or Unix.

**Limitation:** OS detection provides an estimate based on network responses. It does not confirm the exact kernel version, and the result can be affected by network configurations.

<img width="796" height="612" alt="image" src="https://github.com/user-attachments/assets/25f52d3e-5c9b-49f4-9593-cb32e9d73a4a" />


---

### 3.10 RPC Information Enumeration – Challenge 19

**Command used:**

`rpcinfo -p 192.168.56.103`

Finally, I used the `rpcinfo` command to identify the Remote Procedure Call (RPC) services registered on the target machine. RPC allows applications and services to communicate with other systems over a network.

**Findings:**

The command identified several RPC services:

| Service | Port | Protocol |
|---|---|---|
| Portmapper | 111 | TCP and UDP |
| NFS | 2049 | TCP and UDP |
| Status | 57593 / 44469 | UDP / TCP |
| Network Lock Manager (nlockmgr) | 51303 / 40259 | UDP / TCP |
| Mount daemon (mountd) | 34122 / 34971 | UDP / TCP |

The scan also identified multiple service versions. For example, NFS supported versions 2, 3 and 4, while mountd supported versions 1, 2 and 3.

**Interpretation:** RPC enumeration revealed the services available on the target, including NFS and supporting services such as portmapper, mountd, status and Network Lock Manager. This information helps identify the network services running on the machine and possible areas for further investigation.

**Limitation:** The command only identifies registered RPC services, their versions, protocols and ports. It does not confirm whether NFS shares are accessible or whether files can be read or modified.

<img width="417" height="387" alt="image" src="https://github.com/user-attachments/assets/53572dc7-c72f-403f-b36d-00aff3234c4f" />


---

## 4. Conclusion

In conclusion, this lab provided practical experience in performing active enumeration against a vulnerable Linux machine using Kali Linux. Different tools were used to identify the target's network information, open ports, running services, software versions, operating system, user accounts, SMB shares and RPC services.

The results showed that Metasploitable 2 had numerous open ports and services, several older software versions, accessible anonymous FTP login and SMB enumeration that allowed a null session. These findings demonstrate how enumeration can reveal useful information about a target before further security testing is performed.

Overall, the lab helped me understand how different enumeration techniques work and how the information gathered can be used to identify potential security weaknesses in a system.
