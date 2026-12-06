---
draft: true
title: 'SQ1: The Unwinnable Game'
ctf: ''
platform: TryHackMe
date: 2026-12-06
image: ''
description: ''
ctf_link: ''
difficulty: ''
---

```
~ ❯ nmap -sV -sC 10.81.140.174
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-06 11:15 +0100
Nmap scan report for 10.81.140.174
Host is up (0.020s latency).
Not shown: 998 closed tcp ports (conn-refused)
PORT      STATE SERVICE VERSION
22/tcp    open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.5 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 9a:60:32:a0:0c:78:fb:0c:d1:db:1a:69:4d:8a:60:ed (ECDSA)
|_  256 a9:4d:70:90:2f:40:bc:5b:02:88:a7:c2:50:bc:dd:3c (ED25519)
31337/tcp open  http    Werkzeug httpd 3.1.9 (Python 3.12.3)
|_http-server-header: Werkzeug/3.1.9 Python/3.12.3
|_http-title: Cypher Creek Ransom Portal
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 7.81 seconds
```



http://10.81.140.174:31337/
