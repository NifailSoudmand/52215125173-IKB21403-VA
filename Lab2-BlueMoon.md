# Lab2-BlueMoon

## **1. Introduction**
This lab work was to perform system hacking against a vulnerable BlueMoon machine using Kali Linux. The main objective was to identify the target machine, any services that are available to discover, gain access, escalate privileges and to retrieve three flags.
Several techniques were used:
Network reconnaissance
Port and service scanning
Directory enumeration
FTP enumeration
Password cracking
SSH access
Linux privilege escalation
Docker privilege

The Attacker Machine: Kali Linux
Target Machine: BlueMoon
Network: VirtualBox host-only Network
Tools: Netdiscover, Nmap, Gobuster, Hydra, FTP, SSH, Docker

## **2. Reconnaissance**
### *2.1 Checking the Kali Linux IP Address*
<img width="941" height="409" alt="image" src="https://github.com/user-attachments/assets/32c227d2-a8d0-42b1-b948-52518ec00896" /> <br>
The first step was to check the IP address of my Kali Linux machine by using the `ip a` command. This shows the network interfaces and their assigned IP addresses. The screenshot shows that the assigned IP address is 192.168.56.102. This was to identify the IP address of the attacker.

### *2.2 Other Devices on Network*
<img width="944" height="343" alt="image" src="https://github.com/user-attachments/assets/8f0da122-546e-42a9-9571-13a2546ff0fb" /> <br>
The second step was to use `netdiscover` to identify any other devices that may be connected to the same network as the attacker. `Netdiscover` will send ARP requests to discover devices that might be active and will display their IP and MAC addresses.
The scan had identified 2 addresses:
192.168.56.100
192.168.56.101
During further scanning, 192.168.56.101 was identified as the BlueMoon target machine. Using the `netdiscover` command helped to find out the target machine's IP address so that I can continue to do the lab work.

## **3. Scanning and Enumeration**
### *3.1 Scanning for Open Ports and Services*
<img width="1143" height="523" alt="image" src="https://github.com/user-attachments/assets/ffc2cca0-4ffd-44fb-8d2d-7b1a74aa4b6b" /> <br>
After I had identified the target's IP address, I then used Nmap scanning to find and identify any open ports and running services on the machine.
For the command that was used:
- `-sC`: **It runs Nmap's defaults to gather more information.**
- `-sV`: **Detects what versions of the services are running on the open ports.**
- `-Pn`: **Skips the host discovery and will treat the target as online.**
- `-vv`: **Shows more information regarding the scanning.**

Once the scan was completed, it had identified 3 open ports:
- **Port - 21, Service - FTP**
- **Port - 22, Service - SSH**
- **Port - 80, Service - HTTP**

I did this scan to identify which services were accessible and options for entry points for enumeration. The scan also gave more information to confirm the target was indeed BlueMoon.

### *3.2 Target Website* <br>
<img width="780" height="683" alt="image" src="https://github.com/user-attachments/assets/00dea4fa-e689-4f84-9aa4-54c2f525f165" /> <br>
When I found out that port 80 was open, I input the target IP address through Firefox in Kali Linux. A website had popped up with a "Welcome" title. It then said "Are you ready to play?" with an image showing "The Game Begins". This confirms that a web server was used and running on the target machine. I later inspected the website in case any hidden information was able to be identified, but I could not find anything.

### *3.3 Using Gobuster*
<img width="935" height="351" alt="image" src="https://github.com/user-attachments/assets/6cc24397-8bb1-48c8-be76-f45303952e21" /> <br>
Gobuster tests with a list of the most used directory and file names against websites to identify any resources that may or may not be directly linked from the homepage. I used Gobuster to perform enumeration against the web server. The scan had identified a directory called hidden_text.

After discovering the hidden_text directory, I opened it again in Firefox through Kali Linux. A webpage popped up.
<img width="723" height="324" alt="image" src="https://github.com/user-attachments/assets/80f4fb91-8fac-4e8c-99c6-cb207a1d185d" /> <br>

I noticed the "Thank You..." was in blue font colour and clicked on it, to be then redirected to a QR code. I scanned the QR Code and discovered a script that had contained FTP connection information. <br>

<img width="313" height="317" alt="image" src="https://github.com/user-attachments/assets/fe1d828e-7382-4a2e-be32-73ea591712bc" /> <br>
The information had included the FTP server address, the username and password. This allows me to begin the FTP enumeration stage.

## 4. Gaining Access
### *4.1 FTP Server*
<img width="894" height="322" alt="image" src="https://github.com/user-attachments/assets/c8afc1d7-b7c6-457e-b18d-488516302234" /> <br>
Using the FTP credentials from the QR code I found, I used the command to connect to the target machine. I then entered the username and password, and the server confirmed that the login was successful. Once connected, I accessed the FTP server to try and investigate  the files that are available on the target machine using the command `ls`. Two files were displayed:
information.txt
p_lists.txt

These files could contain helpful information for identifying a system user. I downloaded both of the files using the `get` command. The get command transfers the files from the FTP server to my own local Kali Linux machine. To close the FTP connection, I used the `bye` command.
<img width="947" height="235" alt="image" src="https://github.com/user-attachments/assets/082a9fe9-cd3f-444f-bedd-ea52cb56e3ab" />

Using the `cat` command, I inspected the information.txt file which had the name robin, which I assumed to be a username. 
<img width="947" height="102" alt="image" src="https://github.com/user-attachments/assets/06939ebc-b529-4eda-b984-b10ab55bad7f" /> <br>

For p_lists.txt, it contained possible passwords. <br>
<img width="456" height="500" alt="image" src="https://github.com/user-attachments/assets/76a95629-6f47-4fe9-ba0f-5bfc7aac5342" />

I had obtained a possible username and potential password within the list I obtained.

### *4.2 Cracking Robin's SSH Password*
<img width="1000" height="215" alt="image" src="https://github.com/user-attachments/assets/4c1ecfd5-3f6a-4784-98aa-03b6c5d1a46e" /> <br>
After identifying the possible username and password, I used Hydra to test the listed passwords against the target's SSH service. Hydra tested the passwords until it identified a valid password for the account.
The command that I used:
- `-l robin`: **It specifies the username to test.**
- `-P p_lists.txt`: **It specifies the file containing the possible passwords.**
- `ssh://192/168.56.101`: **It specifies the target SSH service.**

This itself shows how weak and vulnerable passwords can be discovered by an attacker once they have a list of possible passwords. The password that was identified was 'k4rv3ndh4nh4ck3r'.

### *4.3 First Flag* <br>
<img width="914" height="586" alt="image" src="https://github.com/user-attachments/assets/9a75e83e-94cd-4997-9cdd-82181105b93d" /> <br>
After getting the valid credentials for SSH, I had connected to the BlueMoon machine using SSH. It provides more secure remote access using the command-line interface. Using robin to successfully log in as robin, I then searched for available directories and files. I found a file named user1.txt and displayed its contents using the `cat` command. The file had then revealed the first flag. 

## 5. Privilege Escalation
### *5.1 Checking Sudo*
<img width="936" height="102" alt="image" src="https://github.com/user-attachments/assets/28d5f397-a0e2-42c2-aaa7-5de48a249fbb" /> <br>
I performed this check to help identify any possible privilege escalation opportunities. It showed that I could investigate the feedback script by accessing another user account. The sudo `-l` command shows the commands that the current user is allowed to run. It showed another user jerry being able to execute a script named feedback.sh.

### *5.2 Investigating the Feedback Script*
<img width="932" height="305" alt="image" src="https://github.com/user-attachments/assets/8358095b-4098-41ba-9bb4-d1bf725a5d6f" /> <br>
I inspected the contents of feedback.sh. It requested a name and feedback from the user themself. I noticed that the feedback input could be used to execute /bin/bash. This was important because it showed me that there is a way to get a shell with the user privileges for the script.

### *5.3 Second Flag*
<img width="944" height="556" alt="image" src="https://github.com/user-attachments/assets/dbc84164-89db-436c-b9d4-4fbfb2c7983e" /> <br>
The command I used next was: 'sudo -u jerry /home/robin/porject/feedback.sh'
The `-u jerry` tells sudo to run the command under the user 'jerry ', not 'robin'. When it asked for feedback, I entered `/bin/bash` which I mentioned previously allowed for a shell to run with 'jerry' privileges. I inspected the directory and found user2.txt. I used `cat` to display its content. The file showed the second flag.

## 6. Finding the Third Flag with Docker
<img width="877" height="615" alt="image" src="https://github.com/user-attachments/assets/e0f921fd-2d40-4a1c-a52f-eba21d984da1" /> <br>
Docker lets the user run and manage containers. Docker lets users have access to the daemon and can provide effective privileges over the host machine. The host's root filesystem was mounted into the container, which allowed me to use the command to access the host file system. I was able to access the root directory and check the available files

I discovered a file named root.txt. Using the `cat` command to check the content. It revealed the third and last flag in this lab work.

## 7. Conclusion
I have completed this lab work using reconnaissance, scanning, enumeration, initial access and privilege escalation against BlueMoon. It showed how easily vulnerabilities can be exploited. This lab gave me a good view on how attackers are able to use and find the security weaknesses using different techniques.


