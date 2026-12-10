# Tony the Tiger (TryHackMe)

**Date:** 2026-12-10
**Difficulty:** Easy
**Topic:** Java Deserialization (CVE-2015-7501), Steganography, Linux Privilege Escalation

This was my first full boot-to-root room. It had a web clue, a real CVE exploit,
a user pivot, and a privilege escalation at the end. I write below what I
understood, in my own words, and where I got stuck. No flags here, only the
method.

## What I learned

### Recon can be a trap too
I started with an nmap scan and found the open ports, but I spent too much
time there before moving on. In this room the important part was not the
scan itself, it was what I did with port 8080 (JBoss) and port 80 (a normal
website). Lesson: scan, note the open ports, then move to the next step
quickly instead of staying stuck on recon.

### Steganography (hidden data in images)
Before touching the exploit, there was a small web task: a blog page said
"my photos have a deeper meaning". That was the hint. I downloaded the
image and checked it with `exiftool`, `strings`, and `binwalk` to find data
hidden inside the file itself, separate from what the exploit gave me.

### JBoss and Java Deserialization (CVE-2015-7501)
The target ran an old JBoss Application Server with the JMXInvokerServlet
exposed. This service accepts a serialized Java object and, because of how
old JBoss deserializes it, an attacker can build a malicious object
(a "gadget chain") that runs a command when the server reads it. The tool
`ysoserial` builds this malicious object, and an exploit script sends it to
the target.

### Reverse shells and listeners
I had never set up a listener before. A listener (`nc -lvnp <port>`) is just
my own machine waiting for an incoming connection. The exploit tells the
target to connect back to my IP and port and hand over a shell. The order
matters: the listener has to be running **before** the exploit fires, or the
connection attempt fails with nobody there to catch it.

### Enumeration after getting a shell
The first shell was a low-privilege user. Looking around its home folder
(a to-do style note) pointed me to another local user. That user's home
folder had both a flag and a password hint, which let me log in as that
user directly over SSH with a proper, stable terminal (instead of patching
up the first shell).

### Privilege escalation with `sudo -l` and GTFOBins
Once logged in as the second user, `sudo -l` showed which commands that
user could run as root without a password. One of the allowed commands was
`find`. Normally `find` just searches files, but it also has an `-exec`
option that can launch another program. Since it was allowed to run as
root with no password, I used it to launch `/bin/bash`, which gave me a
full root shell instead of just running `find`.

### Encoding vs. hashing
The final flag file was not plain text. First I had to decode it from
**Base64** (this is just encoding, not security — anyone can reverse it).
What came out after that was an **MD5 hash**, which is different: hashing
is one-way, so I could not just "decode" it back. I had to crack it with
`hashcat` against the `rockyou.txt` wordlist to recover the original text.

## Where I got stuck
- Typed the target IP wrong in Metasploit (missed one digit), so `check`
  kept failing with a connection error that had nothing to do with the
  exploit itself. Always double-check the IP before debugging anything else.
- `ysoserial` failed with a Java reflection error on the first attempt.
  The Kali install had a newer Java version than the old tool expects.
  Installing an older Java (8) and switching to it with
  `update-alternatives` fixed it.
- Ran the exploit before my listener was up, so the first shell attempt
  silently failed. Lesson: start the listener first, confirm it is
  listening, then trigger the exploit.
- Assumed the decoded root flag was the final answer because it looked
  like a random string, but it was actually an MD5 hash that still needed
  cracking.

## The one line I want to remember
Base64 is encoding (reversible by anyone), a hash is one-way (needs
cracking), and `sudo -l` is always worth checking first — it can hand you
root through a completely "boring" command like `find`.
