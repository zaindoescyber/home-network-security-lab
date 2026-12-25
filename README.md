# Home Network Security Lab

I built a local virtual lab with Kali Linux as the attacking machine and Metasploitable 2 as the intentionally vulnerable target to get hands-on practice with concepts I studied for CompTIA Security+. For each attack I cover how it works, how to fix it, and how a defender could spot it.

I first ran these exercises while studying for the exam, then re-ran and documented them in December 2026.

**[Read the full report (PDF)](home-network-security-lab-report.pdf)**

> **Safety:** all testing was done strictly on my own hardware, on a host-only network with no internet access, using VM images from official sources. Metasploitable is vulnerable on purpose, so never put it on a real network. Only test systems you own or have permission to test.

## Results

| Attack | Tool | What happened | Main fix |
|---|---|---|---|
| Service scan | Nmap | Found 23 open ports and the software running on them | Close services that aren't needed |
| Telnet sniffing | Wireshark | Read the login password in plain text | Replace Telnet with SSH |
| SQL injection | Browser, DVWA | Dumped every username and password hash | Parameterised queries |
| FTP brute force | Hydra | Found the password in 4 seconds with a six-word list | Account lockout and strong passwords |

## Lab setup

| Machine | Role | IP address |
|---|---|---|
| Kali Linux 2026.2 | Attacker | 192.168.56.101 |
| Metasploitable 2 | Target | 192.168.56.102 |

I used VirtualBox because it is free, isolates the machines well, and has snapshots so I can reset the lab. Both VMs use a **host-only adapter**, which lets them reach each other but not my home network or the internet.

![Kali network adapter set to host-only](screenshots/02-kali-host-only.png)

A ping from Kali confirmed the two machines could talk before I started testing.

![Ping test from Kali to Metasploitable](screenshots/06-ping-test.png)

## 1. Service scan with Nmap

```bash
nmap -sV -n 192.168.56.102
```

A basic port scan only shows which ports are open. Adding `-sV` identifies the software and version behind each one, which is what tells you where the real risk is.

![Nmap scan listing open ports and versions](screenshots/07-nmap-service-scan.png)

The scan found several high-risk services, including the backdoored vsftpd 2.3.4 on port 21. I focused on Telnet (port 23) next, because it is a clear example of an unencrypted protocol.

## 2. Reading a Telnet login with Wireshark

I logged in over Telnet while Wireshark was capturing, then followed the TCP stream. The password `msfadmin` is readable, along with the rest of the session.

![Wireshark TCP stream showing the Telnet password](screenshots/08-wireshark-telnet.png)

**Why it matters:** anyone who can capture the traffic gets the login without guessing or breaking anything.

**Fix:** disable Telnet, block port 23 at the firewall, and use SSH instead.

## 3. SQL injection

The target was the SQL injection page in DVWA (Damn Vulnerable Web Application), on its low security setting.

**Normal query:** entering `1` returns one user, which is the expected behaviour.

![Normal query returning one user](screenshots/09-sqli-normal-query.png)

**Boolean injection:** this makes the `WHERE` condition always true, so every user is returned.

```sql
1' OR '1'='1
```

![Boolean injection returning every user](screenshots/10-sqli-boolean.png)

**UNION injection:** this adds a second query that pulls usernames and password hashes.

```sql
1' UNION SELECT user, password FROM users#
```

![UNION injection returning password hashes](screenshots/11-sqli-union.png)

Two of the users, `admin` and `smithy`, have the same hash. That shows they share a password and that the hashes aren't salted.

**Why it works:** the input is placed straight into the SQL query, so the database runs it as code instead of treating it as data.

**Fix:** use parameterised queries, validate input, run the database under a least-privilege account, and store passwords with a strong salted hash.

## 4. FTP brute force with Hydra

```bash
hydra -l msfadmin -P passwords.txt ftp://192.168.56.102
```

![Hydra finding the FTP password](screenshots/12-hydra-ftp.png)

Hydra found the password in 4 seconds. This was a six-word list that I knew contained the right answer, so it demonstrates the method and not a realistic cracking time.

**Why it works:** the FTP service didn't lock me out or slow me down, and the account uses a weak default password.

**Fix:** lock accounts after a few failed attempts, enforce strong passwords, add multi-factor authentication where possible, and use SFTP so credentials aren't sent in plain text.

## How a defender could spot this

| Attack | What to look for |
|---|---|
| Telnet use | Any traffic on TCP port 23, which is a warning sign on a modern network |
| SQL injection | Quotes and keywords such as `UNION SELECT` in web server access logs, or alerts from a WAF or IDS |
| Brute force | A burst of failed logins in the authentication logs, especially if a success follows |

Brute force attempts don't always come from one IP address, because bots can spread them across many.

## What I learned

- **Protocol choice matters a lot.** Seeing a password in plain text in Wireshark made this much more real than reading about it.
- **Some fixes are small.** Moving from Telnet to SSH removes the whole problem.
- **Prepared statements and least privilege are essential.** One input box exposed the entire user table.
- **Troubleshooting is part of the work.** The VMs used a different keyboard layout from my UK keyboard, so I had to research other ways to type the symbols I needed.

## Limitations and next steps

- Metasploitable is deliberately outdated, so these results don't reflect a hardened modern system.
- The detection section explains what to look for. I didn't collect the target's logs in this lab.
- Next, I plan to build a SIEM project covering log collection and alerting.

## Tools

VirtualBox, Kali Linux, Metasploitable 2, DVWA, Nmap, Wireshark, Hydra
