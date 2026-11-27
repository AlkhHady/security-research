# SimpleCTF - TryHackMe

**Tipe:** CMS, Web App<br>
**Difficulty:** Easy<br>
**OS:** Linux<br>

---

## Preview
Websites using CMS Made Simple version 2.2.8 contain an Unauthenticated Blind SQL Injection vulnerability, which exposes usernames, passwords, and email addresses.

## Attack Path Overview
```
Scanning Host -> Enumeration -> Exploitation -> Gain Access -> Privilege Escalation
```

---

## 1. Scanning Host
Scan host using Nmap
```bash
nmap -sV -O -sC -T4 -oN simpleCTF.nmap 10.48.167.186
Not shown: 997 filtered tcp ports (no-response)
PORT     STATE SERVICE VERSION
21/tcp   open  ftp     vsftpd 3.0.3
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
80/tcp   open  http    Apache httpd 2.4.18 ((Ubuntu))
|_http-title: Apache2 Ubuntu Default Page: It works
| http-robots.txt: 2 disallowed entries 
|_/ /openemr-5_0_1_3 
|_http-server-header: Apache/2.4.18 (Ubuntu)
2222/tcp open  ssh     OpenSSH 7.2p2 Ubuntu 4ubuntu2.8 (Ubuntu Linux; protocol 2.0)
```
