# ColdBoxEasy — Pentest SOP

**Target:** 
**OS:** 
**Difficulty:** 
**Date started:** 
**Date rooted:** 

## 1. Passive recon
(Skip for isolated lab boxes — live targets only)
[ ] WHOIS / DNS records
[ ] Subdomain enum (subfinder/amass)
[ ] Google dorking
[ ] Wayback Machine / Shodan
[ ] GitHub leaks / tech stack hints

## 2. Active scanning
[ ] nmap -sC -sV -p- -oA initial <IP>
sudo nmap -sC -sV 192.168.205.239                                       

Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-22 23:17 -0500
Nmap scan report for 192.168.205.239
Host is up (0.18s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.18 ((Ubuntu))
|_http-generator: WordPress 4.1.31
|_http-server-header: Apache/2.4.18 (Ubuntu)
|_http-title: ColddBox | One more machine

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 13.34 seconds


[ ] Full port list recorded
[ ] Service versions noted
[ ] Web fingerprint (httpx/whatweb)

## 3. Service enumeration
[ ] HTTP/S — dir busting (ffuf/gobuster)
[ ] robots.txt / view-source checked
[ ] SMB — smbclient / enum4linux
[ ] FTP — anonymous login check
[ ] SSH — version/CVE check
[ ] DB ports — default creds

## 4. Vulnerability identification
[ ] Service versions cross-checked (searchsploit/CVE)
[ ] Auth flow tested
[ ] IDOR tested (swap IDs between accounts)
[ ] Injection points tested
[ ] File upload tested
[ ] Admin panels found

## 5. Exploitation
[ ] Exploit attempted: 
[ ] Exact command/payload logged
[ ] Source of public exploit (if used): 

## 6. Post-exploitation / impact proof
[ ] Flag/root achieved
[ ] Privilege escalation path documented
[ ] Real impact demonstrated (not just theoretical)

## 7. Write-up
[ ] Title
[ ] Target/Scope
[ ] Vulnerability class
[ ] Steps to reproduce (numbered)
[ ] Impact
[ ] Evidence (screenshot/terminal output)
[ ] Remediation suggestion
[ ] Lessons learned

---
**Notes/blockers:**