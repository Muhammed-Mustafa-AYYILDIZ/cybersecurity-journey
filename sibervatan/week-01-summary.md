# Siber Vatan 2027 — Week 1 Summary

**Topics:** Introduction to Cybersecurity, Cyber Kill Chain
These are my own notes to review later. Simple words, in my own understanding.

---

## 1) Introduction to Cybersecurity

### Basic terms
- **Port:** a connection point for data. Physical ports are hardware (USB, Ethernet, HDMI). Virtual ports are numbers from 0 to 65535 used in network communication.
- Common ports I should know: `21 FTP`, `22 SSH`, `23 Telnet`, `25 SMTP`, `53 DNS`, `80 HTTP`, `443 HTTPS`, `3306 MySQL`, `3389 RDP`.
- **Vulnerability:** a security hole in a system. An attacker can use it to get in or steal data.
- **CVE:** a public list of known vulnerabilities (each one has an ID).
- **CVSS:** a score that shows how serious a vulnerability is.
- **OWASP Top 10:** a list of the most critical web vulnerabilities.
- **Exploit:** code or a technique that abuses a vulnerability.
- **PoC (Proof of Concept):** a small demo that shows a vulnerability can be used.
- **Zero Day:** a vulnerability that has no fix yet and almost nobody knows about.

### Shells
A shell gives a way to run commands on a system.
- **Bind shell:** the attacker opens a port on the target and connects to it.
- **Reverse shell:** the target connects back to the attacker. (Used more, because firewalls block incoming traffic more than outgoing.)
- **Web shell:** a malicious script on a web server that lets the attacker run commands.

### IP address
- **IPv4:** 32-bit, about 4.3 billion addresses.
- **IPv6:** 128-bit, made because IPv4 was not enough.

### Backup and archive
- **Backup:** a copy of data in use, to restore if it is lost. Old backups get deleted after a time.
- **Archive:** old data kept for years for legal reasons, not for daily use.
- Backup types: **Full** (copies everything, easy restore, big and slow), **Incremental** (only changes since the last backup, fast and small, but restore needs the full + all incrementals), **Differential** (all changes since the last full, restore needs full + the last differential).
- **3-2-1 rule:** 3 copies, 2 different media, 1 copy off-site. Against ransomware, at least 1 copy should be offline or cannot be changed (immutable).
- Check backup is not broken with a hash (for example `sha256sum`).

### Penetration testing (pentest)
- A legal, authorized attack to find holes and report them. The tester is an ethical hacker.
- Test types by how much info is given: **White Box** (full info), **Grey Box** (partial info), **Black Box** (no info, most like a real attacker).
- Methodologies (standard ways to test): **OWASP**, **OSSTMM**, **NIST**.
- Phases: 1) Pre-engagement (agree scope + rules, get written permission), 2) Information gathering (passive = no direct contact, active = direct contact), 3) Scanning and vulnerability analysis, 4) Exploitation (prove the hole is real, do not damage), 5) Post-exploitation (privilege escalation, move to other systems, clean up after), 6) Reporting, 7) Retest.
- **The report is the real product.** If it is not clear, the holes do not get fixed.
- A report has: Executive Summary (for managers, simple), Scope and Methodology, Findings (each with severity + CVSS, affected asset, description, proof, steps to reproduce, impact, fix), and Appendices. Passwords and personal data are masked. The report is shared encrypted, only with the right people.

---

## 2) Cyber Kill Chain

The Cyber Kill Chain shows the steps of an attack. If the defender stops one step, the attack can fail.

1. **Reconnaissance (Keşif):** the attacker collects info about the target.
   - **Passive:** no direct contact (OSINT, Google Dorking, Shodan, theHarvester). Very hard to detect.
   - **Active:** direct contact, sends packets (Nmap port scan, banner grabbing, OS fingerprint). Leaves logs.
2. **Weaponization (Silahlanma):** the attacker builds the weapon. **Exploit + Payload = Weapon.** This happens on the attacker's own machine, no contact with target yet. Payloads are hidden in files (Office macros, PDF, HTA/scripts). Tools: Metasploit, msfvenom. Obfuscation (encoding, packing, encryption) hides the payload from antivirus.
3. **Delivery (İletim):** the weapon is sent to the target. Methods: phishing email (bad attachment or link), drive-by download, watering hole, malicious USB (baiting, Rubber Ducky). Email checks: **SPF**, **DKIM**, **DMARC**. This is a big chance for the defender to stop the attack.
4. **Exploitation (Sömürü):** the payload triggers a vulnerability and runs code. This is the attacker's "foot in the door". Examples: OS/service bugs (like EternalBlue / MS17-010), web bugs (SQL Injection, XSS, RCE, Command Injection), client-side bugs (browser, PDF reader).
5. **Installation (Kurulum):** the attacker installs something to stay in the system (backdoor, persistence), so access is not lost after a reboot.
6. **Command and Control (C2 / Komuta ve Kontrol):** the infected machine talks to the attacker's server to get commands and send data.
7. **Actions on Objectives (Hedef Üzeri):** the attacker does the real goal: steal data, encrypt files (ransomware), move to other systems.

**Defense idea:** at every stage there is a way to detect or stop the attack (threat intelligence, sandbox analysis, email gateways, logs, IDS/IPS). The earlier you stop it, the better.

---

## What I want to remember
- **Exploit + Payload = Weapon.**
- Attack order: **Recon → Weaponization → Delivery → Exploitation → Installation → C2 → Actions.**
- Reverse shell is used more because firewalls block incoming more than outgoing.
- The pentest **report** is the real product, not the hack itself.
