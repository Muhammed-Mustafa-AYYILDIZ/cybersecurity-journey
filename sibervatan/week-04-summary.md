# Siber Vatan 2027 — Week 4 Summary

**Topics:** How Modern Web Works, OWASP Top 10, Directory Scanning, Burp Suite, Web Info Gathering
My own notes to review later. Simple words, my own understanding.

---

## 1) How Modern Web Works

- **Frontend:** what the user sees in the browser (HTML, CSS, JavaScript).
- **Backend:** the server side — logic, authentication, and the database. The user never sees it directly.
- **API:** the way frontend, backend and other services talk to each other. Often REST with JSON. APIs are a big attack surface, because they expose data and actions.
- Also: web server, database server, cloud architecture — many parts, so many places to attack or defend.

---

## 2) OWASP Top 10 (web)

The 10 most critical web app risks. The list order my course used:

- **A01 Broken Access Control:** a user reaches data or actions they should not (for example changing an id in the URL to see someone else's data — IDOR). Very common.
- **A02 Security Misconfiguration:** default passwords, open admin panels, too-detailed error messages, services left on.
- **A03 Software Supply Chain Failures:** a vulnerable or hacked third-party library/component pulls the whole app down with it.
- **A04 Cryptographic Failures:** weak or missing encryption, sensitive data sent or stored in the open.
- **A05 Injection:** untrusted input is run as code or a query. Examples: **SQL Injection**, **XSS**, **Command Injection**. (I saw the ping command-injection example in week 1.)
- **A06 Insecure Design:** the flaw is in the design itself, not just a coding bug. You cannot patch it away, you must redesign.
- **A07 Authentication Failures:** weak login, bad session handling, password/credential stuffing.
- **A08 Software or Data Integrity Failures:** trusting updates or data that were not verified (insecure deserialization, bad CI/CD).
- **A09 Security Logging and Alerting Failures:** not logging attacks or not noticing them, so breaches go undetected.
- **A10 Mishandling of Exceptional Conditions:** bad error/exception handling that leaks info or breaks security.

---

## 3) Burp Suite

A tool that sits between my browser and the web server, to test web apps. Main parts:
- **Proxy:** intercepts requests between browser and server, so I can see and change them before they go.
- **Repeater:** resend one request again and again, changing it each time, to see how the server reacts.
- **Intruder:** automate many requests — fuzzing, brute force, trying lots of payloads in one spot.
- (Also: Decoder, Comparer, Sequencer, Extensions.)

---

## 4) Directory Scanning

Finding hidden folders and files on a web server with a wordlist (admin panels, backups, config files).
- **gobuster**, **ffuf**, **dirb** are the main tools.
- Example idea: `gobuster dir -u http://target -w wordlist.txt`.
- This is part of recon/enumeration on web targets.

---

## 5) Web Info Gathering

- **Subdomain enumeration:** find subdomains of a target (dev.site.com, vpn.site.com). Each subdomain is another possible way in.
- **DNS enumeration:** pull DNS records (A, MX, NS, TXT) to learn about the target's infrastructure.
- Other recon: Google Dorks, Wayback Machine (old versions of a site), meta files (robots.txt), which technologies the site uses.

---

## What I want to remember
- Frontend = what you see, backend = server + database, API = how they talk.
- OWASP #1 is **Broken Access Control** (includes IDOR). Injection (SQLi, XSS) is #5 in my course's list.
- Burp Suite: **Proxy** (intercept), **Repeater** (resend + edit), **Intruder** (automate/brute force).
- Directory scanning (gobuster/ffuf) + subdomain/DNS enumeration = finding more attack surface.
- Only test web apps I own or have written permission for.
