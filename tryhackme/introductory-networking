# Introductory Networking (TryHackMe)

**Date:** 2026-12-08
**Difficulty:** Easy
**Topic:** Networking basics and basic networking tools

This was my first TryHackMe room. I learned how a network works and the basic tools.
Below I wrote what I understood in my own words.

## What I learned

### OSI and TCP/IP models
Network communication is split into layers. OSI has 7 layers, TCP/IP is shorter.
When data leaves a computer, each layer adds its own info (encapsulation).
On the other side it is opened in reverse order.
The idea: each layer has one job, so when there is a problem it is easier to find which layer it is in.

### ping
It tests if a target can be reached. The flags I learned:
- `-i` → change the time (in seconds) between the sent requests
- `-4` → force IPv4 (`-6` is for IPv6)
- `-v` → more detailed (verbose) output

### traceroute
It shows the stops (hops) my packet passes through on the way to the target.
- `-i` → choose which network interface to use

Note: in ping `-i` means interval, in traceroute `-i` means interface. Same letter, different job.

### whois
It looks up the registration info of a domain (owner, date, contact).
I noticed something important here: most domains now hide their registration info
(after GDPR it says "REDACTED FOR PRIVACY"). So if I cannot find the info, it is not a mistake,
it is hidden on purpose. This is also part of OSINT: sometimes you take the address
and look around it on a map to learn more.

### dig (DNS)
DNS = Domain Name System. It turns domain names into IP addresses.
The order when resolving a domain:
1. First the **hosts file** (a file on the computer where you can write IP-domain pairs by hand)
2. Then the local cache
3. Then the **recursive** server (the helper that follows the answer for you)
4. The recursive server walks the **root → TLD → authoritative** chain

- **TLD (Top-Level Domain)** servers are split by extension (.com, .co.uk ...)
- **TTL (Time To Live)** is in seconds. For example 24 hours = 86400 seconds.
  It says how long the record is kept in cache.

## Where I got stuck
On the question "Where is the very first place your computer would look to find the IP of a domain?"
I first said "local cache", but that was wrong. The correct answer is the **hosts file**.
The hosts file comes before DNS. This matters for security, because malware can change
this file and send a person to fake websites.

## The one line I want to remember
When a computer resolves a domain it checks in order:
**hosts file → cache → recursive → root → TLD → authoritative.**
