# TryHackMe: Simple CTF — Writeup

- **Platform:** TryHackMe
- **Room:** Simple CTF
- **Difficulty:** Easy
- **OS:** Linux (Ubuntu)
- **Tools Used:** `nmap`, `ftp`, `gobuster`, `python3`, `ssh`, `vim`
- **Key Techniques:** Service Enumeration, Directory Brute-Forcing, CVE-2019-9053 (SQL Injection), GTFOBins (`sudo vim`) Privilege Escalation

---

## 1. Reconnaissance

Started with an Nmap service and default script scan against the target machine:

```bash
nmap -sC -sV -10.49.184.224

Found: 

Port,State,Service,Version / Notes
21/tcp,Open,FTP,vsftpd 3.0.3 (Anonymous login enabled)
80/tcp,Open,HTTP,Apache httpd 2.4.18 (Ubuntu)
2222/tcp,Open,SSH,OpenSSH 7.2p2 (Non-standard SSH port)

## 2. Web Enumeration
Browsing directly to http:10.49.184.224 loaded the default Apache2 Ubuntu page without revealing application details.

Next, ran gobuster with the medium wordlist to enumerate hidden directories on the web server:
gobuster dir -u http:10.49.184.224 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt


Navigating to http:10.49.184.224/simple revealed a default CMS Made Simple site, with the bottom corner showing version 2.2.8.

## 3. Vulnerability Research

Searching online for CMS Made Simple 2.2.8 exploit returned a matching Exploit-DB entry detailing an unauthenticated SQL injection vulnerability tracked as CVE-2019-9053.

## 4. Exploitation & Initial Access

Copied the Python exploit script from Exploit-DB into the AttackBox and saved it as exploit.py.

Python 3 Compatibility Fix: Because the original script was written in Python 2, running it directly with Python 3 throws syntax errors. Updated every line starting with print to use parentheses—for example:

print("[+] Specify an url target")

Executed exploit.py against http://10.49.184.224/simple along with a password wordlist:

python3 exploit.py -u http://10.49.184.224/simple --crack -w /usr/share/wordlists/rockyou.txt

The exploit extracted the username mitch and cracked the password secret.

Using these credentials, connected to the target machine over SSH on port 2222:

ssh mitch@10.49.184.224 -p 2222

Once logged in, read user.txt to capture the user flag and listed /home to check for other user accounts, discovering sunbath.

## 5. Privilege Escalation

Checked sudo privileges assigned to mitch:

sudo -l

The output confirmed that mitch can execute /usr/bin/vim as root without a password (NOPASSWD).

Referenced GTFOBins for vim and used its interactive shell escape to spawn a privileged root shell:

sudo vim -c ':!/bin/sh'

With root access confirmed, read /root/root.txt to complete the room:

cat /root/root.txt

---

## 6. Conclusion

This challenge demonstrated a complete end-to-end attack path—progressing from initial port scanning to full `root` access by chaining web application enumeration, a known CMS vulnerability, and an overly permissive `sudo` configuration:

1. **Reconnaissance & Enumeration:** Nmap identified SSH running on a non-standard port (`2222`) alongside HTTP (`80`), and `gobuster` uncovered the hidden `/simple` directory running **CMS Made Simple 2.2.8**.
2. **Exploitation & Initial Access:** Updating the public Exploit-DB proof-of-concept for **CVE-2019-9053** to Python 3 allowed an unauthenticated SQL injection attack to recover `mitch`'s credentials, providing SSH access and the user flag.
3. **Privilege Escalation:** Checking `sudo -l` revealed passwordless `sudo` access to `/usr/bin/vim`, making it possible to spawn a root shell via GTFOBins and capture the final flag.

### Key Takeaways & Remediation
- **Patch Outdated Software:** Upgrade CMS Made Simple to version `2.2.10` or newer to remediate CVE-2019-9053.
- **Enforce Strong Passwords:** Replace dictionary-crackable passwords (`secret`) with strong, unique passphrases.
- **Restrict `sudo` Permissions:** Avoid granting `NOPASSWD` `sudo` rights to interactive editors like `vim` that allow shell escapes.
