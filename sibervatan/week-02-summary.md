# Siber Vatan 2027 — Week 2 Summary

**Topics:** Network Fundamentals, Cryptography, LLM Security, OSINT, Web Basics
My own notes to review later. Simple words, my own understanding.

---

## 1) Network Fundamentals

- **OSI model (7 layers)** and **TCP/IP model (4 layers)** describe how data moves. Each layer has one job and adds its own header (encapsulation). OSI layers: Physical, Data Link, Network, Transport, Session, Presentation, Application.
- **IP address:** the logical address of a device on a network (IPv4 = 32-bit, IPv6 = 128-bit).
- **MAC address:** the physical hardware address of a network card. IP can change, MAC usually stays.
- **Subnetting:** splitting a big network into smaller ones. A subnet mask (like `/24` = 255.255.255.0) says which part is the network and which part is the host. Good for organizing and isolating networks.
- **Protocol and port:** a protocol is the "language" (HTTP, FTP, SSH). A port is the "door number" for a service (80 HTTP, 443 HTTPS, 22 SSH).

---

## 2) Cryptography

- **Cryptography** protects data: confidentiality (hide it), integrity (not changed), authentication (who sent it).
- **Symmetric encryption:** one single key for both encrypt and decrypt (AES). Fast, good for lots of data. Problem: how to share the key safely.
- **Asymmetric encryption:** a key pair, public + private (RSA, ECC). You encrypt with the public key, only the private key can decrypt. Solves the key-sharing problem but is slower.
- **Hash functions (SHA-256, etc.):** turn data into a fixed-size fingerprint. One-way (cannot go back) and the same input always gives the same hash. Used for integrity checks and storing passwords. A tiny change in input changes the whole hash.
- **Digital signatures:** sign data with the private key; anyone can check it with the public key. Proves who sent it (authentication) and that it was not changed (integrity).
- In real life, systems mix these: asymmetric to share a key safely, then symmetric for the actual data (this is how HTTPS/TLS works).

---

## 3) LLM Security (my main interest)

### How an LLM works (short)
- An LLM predicts the **next token** from patterns in its training data. It does not "understand" or have a built-in ethics; its refusals come from **alignment training**, which in principle can be bypassed.
- Built on the **Transformer** architecture (2017, "Attention Is All You Need"). Key idea: **self-attention** lets the model look at all tokens at once and decide which are related. Steps: tokenization → embedding → positional encoding → self-attention (Query, Key, Value) → multi-head attention → feed-forward → stacked layers → output.
- **Why this matters for security:** the model treats everything in its **context window equally** — there is no "privileged memory" like a CPU's kernel vs user space. So user input mixed with the system prompt can change how the model behaves. This is the root of prompt injection.

### OWASP Top 10 for LLM (the list)
- **LLM01 Prompt Injection:** attacker makes the model ignore its system prompt. **Direct** (bad instructions typed in) or **Indirect** (bad instructions hidden in data the model reads, like a web page).
- **LLM02 Sensitive Information Disclosure:** the model leaks private data it memorized or was given.
- **LLM03 Supply Chain:** risk from pre-trained models, datasets, plugins. Example: a model file in pickle format can run code when loaded (`torch.load`).
- **LLM04 Data and Model Poisoning:** bad data put into training/fine-tuning to create hidden backdoors.
- **LLM05 Improper Output Handling:** trusting model output blindly (it can cause XSS, command injection downstream).
- **LLM06 Excessive Agency:** giving the model too many permissions/tools, so it can do damage (for example DB DELETE rights).
- **LLM07 System Prompt Leakage:** the model reveals its hidden system prompt.
- **LLM08 Vector/Embedding Weaknesses**, **LLM09 Misinformation**, **LLM10 Unbounded Consumption** (resource abuse / DoS).

### Extra
- **System prompt extraction:** tricks to make the model print its hidden instructions.
- **AI Red Teaming:** testing an AI system like an attacker to find these weaknesses before real attackers do.

---

## 4) OSINT (Open Source Intelligence)

- Collecting info from public sources, no direct contact with the target.
- **Google Dorking:** special search operators to find exposed files/info (for example `site:` + `filetype:pdf`).
- **OSINT frameworks/tools:** organized collections of tools for emails, subdomains, social media, leaks.
- This is the "Reconnaissance" step from the Cyber Kill Chain (week 1) in practice.

---

## 5) Web Basics

- **Client–server model:** the client (browser) asks, the server answers.
- **HTTP:** the protocol for web requests. Methods like GET (read) and POST (send data), status codes (200 OK, 404 Not Found, 500 server error). HTTPS = HTTP + TLS encryption.
- **DNS:** turns a domain name into an IP address (see my TryHackMe note for the full resolve order).

---

## What I want to remember
- Symmetric = one key (fast); Asymmetric = public/private pair (safe key sharing); Hash = one-way fingerprint.
- HTTPS mixes both: asymmetric to exchange a key, then symmetric for the data.
- LLM security root cause: **no privileged memory** — system prompt and user input share the same context, so prompt injection is possible.
- OWASP LLM #1 is **Prompt Injection** (direct and indirect).
- OSINT = passive recon from public sources (Google dorks, frameworks).
