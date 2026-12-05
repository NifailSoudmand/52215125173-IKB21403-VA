# Lab 4 - Active Activity

## **1. Introduction**

This lab involved active footprinting, reconnaissance, and vulnerability testing against  Damn Vulnerable Web Application (DVWA) using Kali Linux. Many techniques had been used for this lab work, including host discovery, port scanning, service and version detection, HTTP header enumeration, web technology fingerprinting and directory enumeration. To find the open ports, running services and network connectivity tools were used, such as Ping, Nmap, cURL, Gobuster and others. Vulnerability testing was performed with DVWA, such as SQL Injection and OS Command Injection.
___

## **2. Lab Environment**

Target Machine
<img width="940" height="220" alt="image" src="https://github.com/user-attachments/assets/0dfede09-df71-4c16-b278-8d4b051b8c17" />

Attacker Machine
<img width="941" height="165" alt="image" src="https://github.com/user-attachments/assets/04b16315-7abe-4422-9d5e-d3e08ab4cec2" />
___

## **3. Active Footprinting**

### *3.1 Ping*
<img width="917" height="192" alt="image" src="https://github.com/user-attachments/assets/3d87cafd-b892-4a2c-ac35-a54659af58bf" />

Command used: **`ping -c 4 192.168.56.1`**<br>
To start, I used the `ping` command to verify if there is an established connection between the attacker and the target machine. The `ping` sends a request to the target and sees if it responds back.

### *3.2 Nmap*
<img width="885" height="190" alt="image" src="https://github.com/user-attachments/assets/d942bed9-5200-4c56-b86a-dd1e2fadf584" />

Command used: **`nmap -p 80,443 192.168.56.1`**<br>
Next, I used the `nmap` command because I wanted to identify any open ports in the system and see if there are any available services. The scan identified 2 open ports:
- **Port 80 - HTTP**
- **Port 443 - HTTPS**

This shows that the target has accessible web services on the network.

### *3.3 Checking Service and Version*
<img width="877" height="390" alt="image" src="https://github.com/user-attachments/assets/2a224a46-40b8-486d-9941-6ba6de66368c" />

Command used: **`nmap -sV -sC -p 80,443 192.168.56.1`**<br>
I wanted to see if they are other information from the target I could get, like the software versions and services. Finding them helps me to know whether any of their services are out of date or can be exploited with any vulnerabilities. I was able to find 3 things:<br>
- **Apache 2.4.65**
- **PHP 8.5.12**
- **OpenSSL 3.5.1**

### *3.4 HTTP*
<img width="952" height="257" alt="image" src="https://github.com/user-attachments/assets/c2673fbd-13a4-456f-9f26-4da85a518c00" />

Command used: **`curl -I http://192.168.56.1/dvwa/login.php`**
I wanted to get HTTP response headers from the web server because they reveal information on how the web server will respond to different requests. I used `cURL` to retrieve the HTTP response from the login page of DVWA. `cURL` is good because it retrieves the HTTP response without downloading the whole webpage. It showed that it was using **Apache 2.4.65** and **PHP 8.5.12**. It also showed cookies being used related to the session like **PHPSESSID** and security.

### *3.5 WhatWeb*
<img width="1035" height="152" alt="image" src="https://github.com/user-attachments/assets/e99afca3-c271-45ea-b061-b769ba4faddf" />

Command used: **`whatweb http://192.168.56.1/dvwa/`**
I used `whatweb` to scan for fingerprinting against the DVWA. It identified Apache, OpenSSL, PHP, the technologies used by the login page and cookie information. What it found:

- **Web Server: Apache 2.4.65**
- **Operating Environment: Windows 64-bit**
- **IP Address: 192.168.56.1**
- **PHP Version: 8.5.12**
- **OpenSSL Version: 3.5.1**
- **Application: DVWA**
- **Web Technology: HTML5**
- **Cookies: PHPSESSID and security**
- **Password input field detected.**

These are helpful for security testers to know and understand which components need more of a focus on.

### *3.6 Web Directory Gobuster*
<img width="940" height="572" alt="image" src="https://github.com/user-attachments/assets/3644e3b7-42e7-4edb-919f-fac10e661863" />

Command used: **`gobuster dir -u http://192.168.56.1/dvwa/ -w /usr/share/wordlists/dirb/common.txt`**
For the final finding, I used Gobuster to discover different directories and files that were accessible but also those that were not visible when navigating the website as normal. Different resources had different status codes, such as:
- **200 OK**
- **301 Moved**
- **302 Found**
- **403 Forbidden**
It had completed 4,613 requests with different status codes. This just shows how directory enumeration would help testers identify any potential resources that may be exposed that need focus on.

## **4. Vulnerability Testing**

### *4.1 SQL Injection*
Finding: Using Kali Linux, demonstrated in DVWA SQL Injection successfully <br>
<img width="359" height="409" alt="image" src="https://github.com/user-attachments/assets/018a156d-9749-4ed5-9e98-0cc3a58366a9" />
<img width="388" height="405" alt="image" src="https://github.com/user-attachments/assets/60686290-6dfb-4a8a-85e1-9ad9541f2896" />
<img width="598" height="412" alt="image" src="https://github.com/user-attachments/assets/590a3f6d-0f3f-432f-a52d-03090b660711" />

**Analysis:**
Attackers would use SQL Injection to access database information and queries to change it to their benefit.
In the evidence shown:
- Normal input returned one database record.
- A single quotation mark caused an SQL syntax error.
- 1' OR '1'='1' # returned multiple database records.
Doing this shows how easy it is to modify and retrieve multiple records that shouldn’t be able to get. Attackers could access unauthorised information due to this.
**CWE:** *CWE-89 – Improper Neutralization of Special Elements used in an SQL Command.*

### *4.2 OS Command Injection*
Finding: Using Kali Linux, demonstrated in DVWA OS Command Injection successfully<br> 
Input: 127.0.0.1<br>
<img width="555" height="385" alt="image" src="https://github.com/user-attachments/assets/1931f69e-8b74-4e9b-9e13-5efa3f407413" /> <br>

Input: 127.0.0.1 & whoami <br>
<img width="545" height="377" alt="image" src="https://github.com/user-attachments/assets/06ce9664-8208-458d-a566-807fd6e9065d" />

**Analysis:**
The user was allowed to execute another command to display the Windows account name on the device. Using & as a command separator lets another command be executed. This lets attackers execute commands that are unauthorised in the operating system.
**CWE:** *CWE-78 – Improper Neutralization of Special Elements used in an OS Command.*

### *4.3 Limitations*
1.	This was in an isolated environment with DVWA which is intentionally vulnerable instead of a real website.
2.	Nmap scans are only concentrated on ports 80 and 443 instead of all the ports.
3.	Handful of vulnerabilities could be tested.
4.	DVWA was on Low security level.


## *5 Conclusions*
This lab activity shows how network reconnaissance and testing for vulnerabilities can help identify and secure weaknesses in the web application. Vulnerabilities in SQL Injection and OS Command Injection were successfully shown and shows how attackers can manipulate databases and execute system commands due to insufficient input handling.
