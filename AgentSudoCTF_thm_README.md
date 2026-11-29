1) Nmap Scan revealed:
  PORT   STATE SERVICE VERSION
  21/tcp open  ftp     vsftpd 3.0.3
  22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
  80/tcp open  http    Apache httpd 2.4.29 ((Ubuntu))
  Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

2) Gobuster found an index.php page only; changed the user agent to c and revisited the page
   and found a user named chris

3) Cracked the password using John with username chris on ftp://<ip>
    Password: crystal

4) FTPed there and found To_agentJ.txt, cute-alien.jpg and cutie.png

5) Extracted all the data to my machine

6) Found a zip archive embedded inside the cutie.png image protected by a password; extracted the zip using binwalk
   and cracked the password using john.
   Password: alien

7) Opened the zip file and found To_agentR.txt, which had a name encoded in base64 which decoded to Area51.

8) Used steghide to extract data and found message.txt, which contained a password and a name written to.
   Password: hackerrules! & User:james

9) SSHed to james and found the user_flag.txt, which had the flag

10) Found he had permission to /bin/bash except root, but had a sudo vulnerability CVE-2019-14287

11) Exploited the vulnerability, gained root access, and captured the flag in root.txt.

