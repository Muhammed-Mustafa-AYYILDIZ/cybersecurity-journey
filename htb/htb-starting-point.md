# HTB Starting Point — Learning Log

Short notes about what I used and learned on each box.
No flags here, only the tools and ideas.

## Meow (Tier 0)

- **Service / port:** Port 23 open -> Telnet.
- **How I got in:** Connected with `telnet <target-ip>`.
  The login asked for a username. I tried `root` and it worked
  without a real password.
- **What was tricky:** I did not know how to "find" the password.
  I just guessed a common one (`root`).
- **What I learned:** Telnet has no encryption and sends data in
  plain text. If a machine allows weak or default logins like
  `root`, you can get in by trying common usernames. This is why
  default credentials are a real security risk.
- **Tools / commands:** `nmap`, `telnet`, `ls`, `cat`.

## Fawn (Tier 0)

- **Service / port:** Port 21 open -> FTP.
- **How I got in:** Connected with `ftp <target-ip>` and logged in as
  the `anonymous` user (no password needed).
- **What I did:** Used `ls -a` to list files, found the flag file,
  downloaded it with `get <file>`, then read it on my machine.
- **What I learned:** FTP can allow "anonymous login". If the server
  is set up this way, anyone can connect without a password and read
  files. This is a misconfiguration, not a real password bypass.
- **Tools / commands:** `nmap`, `ftp`, `ls -a`, `get`.

## Appointment (Tier 1)

- **Service / port:** Port 80 open -> a web login page.
- **How I got in:** Scanned with `nmap -sV` first to see what service
  was running. Found a login form, then used SQL Injection in the
  username field: `admin'#` (with any password) to bypass the login.
- **What I learned:** The login query was probably built by joining
  the username directly into SQL text. Adding `'` breaks out of the
  string, and `#` comments out the rest of the query (including the
  password check), so the database just checks if a user named
  `admin` exists and logs you in.
- **Tools / commands:** `nmap -sV`, browser, SQL injection payload
  in the login form.
