# Siber Vatan 2027 — Week 3 Summary

**Topics:** Linux Basics, Network Traffic Analysis, Nmap, Metasploit
My own notes to review later. Simple words, my own understanding.

---

## 1) Linux Basics

### Shell and permissions
- The **shell** is the program that takes my commands and runs them (for example bash).
- Linux is multi-user, so every file has **permissions** that say who can do what.
- `ls -l` shows permissions like `-rwxr-xr--`. The first char is the type (`-` file, `d` directory). The next 9 chars are 3 groups of `rwx`: **user**, **group**, **others**.
  - `r` = read, `w` = write, `x` = execute. A `-` means that permission is off.
  - For a directory: `r` = list it, `w` = create/delete files in it, `x` = enter it (`cd`).
- Octal numbers: **r=4, w=2, x=1**. So `chmod 755` = owner rwx(7), group r-x(5), others r-x(5). `chmod 644` = owner rw-, group r--, others r--.

---

## 2) Network Traffic Analysis

- **The analysis process:** capture traffic → filter → look at the important packets → understand what happened.
- **tcpdump:** a command-line tool to capture and show packets. Light, good for servers with no GUI.
- **Wireshark:** a GUI tool to capture and read traffic deeply. Two kinds of filter (important to not mix):
  - **Capture filter:** set BEFORE capture, decides what gets recorded (less data).
  - **Display filter:** set AFTER capture, only changes what I see, the data is still there.
- This is the blue-team / defense side: reading traffic to find attacks. It connects to my own Nöbetçi project idea.

---

## 3) Nmap (the big one)

Nmap scans a network to find live hosts, open ports, services and their versions.

### Steps
- **Host discovery:** find which machines are up (ping sweep). `-sn` = only host discovery, no port scan.
- **Port scanning:** find open ports. A port can be **open**, **closed**, or **filtered** (a firewall blocks it, no clear answer).
- **Service/version detection:** `-sV` finds what service and version runs on a port (for example `vsftpd 2.3.4`). `-O` guesses the operating system.

### Scan types (this is the key part)
- **`-sS` SYN scan (stealth / half-open):** sends SYN, gets SYN/ACK, but does NOT finish the connection (sends RST). Fast and leaves less trace. Default when running as root.
- **`-sT` Connect scan:** finishes the full TCP connection. Used when I am not root (no raw packet rights) or for IPv6. Sends more packets, easier to log.
- **`-sU` UDP scan:** scans UDP services (DNS, SNMP, DHCP). Slow, because open UDP ports often do not answer.
- **`-sA` ACK scan:** does NOT find open ports. It maps **firewall rules** — which ports are **filtered** and if the firewall is stateful. A RST answer = unfiltered; no answer or ICMP error = filtered.
- **`-sF` / `-sN` / `-sX` FIN, NULL, Xmas scans:** send odd TCP flag combinations. Closed ports reply RST, open ports stay silent (`open|filtered`). Can slip past some simple/stateless firewalls. Mostly works on Unix systems; some systems break the RFC and answer wrong.
- **`-sI` Idle scan:** scans through a third "zombie" machine, so my own IP never sends a packet to the target. Very stealthy, hides my IP, but needs a good idle zombie and is slow.

### Timing (`-T0` to `-T5`)
From slow/quiet to fast/loud: **paranoid(0), sneaky(1), polite(2), normal(3 = default), aggressive(4), insane(5)**. `-T0/-T1` are for avoiding IDS (very slow). `-T4` is good on a fast, reliable network.

### NSE (Nmap Scripting Engine)
Lets Nmap run scripts for extra jobs: find known vulnerabilities, brute force, deeper service checks. Adds a lot of power on top of basic scanning.

---

## 4) Metasploit Framework

- A big framework to find and use exploits. Opened with **`msfconsole`**.
- Main module types: **exploit** (breaks in using a vulnerability), **payload** (the code that runs after, like a reverse shell), **auxiliary** (scanners, extra tools), **post** (post-exploitation), **encoder** (hides the payload).
- **Meterpreter:** a strong payload that gives a feature-rich session on the target (upload/download files, screenshot, dump info, privilege escalation). Runs in memory, so it is harder to catch.

---

## What I want to remember
- Port states: **open / closed / filtered**.
- `-sS` SYN = fast + stealthy (default as root); `-sT` Connect = full connection, no root needed; `-sU` = UDP (slow).
- `-sA` ACK scan is special: it maps the **firewall**, not open ports.
- Timing: `-T4` for normal fast networks, `-T0/-T1` to hide from IDS.
- Permissions octal: **r=4, w=2, x=1** → `755`, `644`.
- Only scan my own lab or systems I have permission for.
