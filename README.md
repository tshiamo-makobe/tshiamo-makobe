<img src="assets/banner.png" alt="Tshiamo Junior Makobe. IT Support and Cybersecurity Student" width="100%">

IT support and cybersecurity student, based in Pretoria.<br>
I'm looking for an IT support or help desk role, or a cybersecurity internship or learnership, where I can put what I've learnt to use and keep building on it.

I worked in tech support at Glu in 2025, helping learners with the app when it wasn't working for them. Since August 2026 I've been studying cybersecurity full time. I mostly do the defensive side. I go through logs in Splunk and on the Linux command line to work out what an attacker did. Right now I'm doing TryHackMe's Cyber Security 101 and studying for AZ-900. Ultimately I want to go into cloud and AI security.

[LinkedIn](https://www.linkedin.com/in/tshiamo-junior-makobe) · [TryHackMe](https://tryhackme.com/p/tshiamomak) · [Certificates](https://drive.google.com/drive/folders/144HN_CQZ_c1JJp2YYl80o4HHw-e9GpVD) · [Microsoft Learn](https://learn.microsoft.com/en-us/users/tshiamojunior-3308/) · [Email](mailto:tshiamojunior10@gmail.com)

---

## Investigations

These are my write-ups. They're all in my [soc-investigations](https://github.com/tshiamo-makobe/soc-investigations) repo.

| Investigation | What I did | Tools |
|---|---|---|
| **[Cerber ransomware (BOTSv1)](https://github.com/tshiamo-makobe/soc-investigations/tree/main/cerber-ransomware-kill-chain)** | A USB drive brought ransomware onto a PC. I followed it in Splunk, stage by stage, using the Cyber Kill Chain | Splunk (SPL), Suricata alerts |
| **[Tomcat web server attack](https://github.com/tshiamo-makobe/soc-investigations/tree/main/tomcat-web-shell-attack)** | I only had the web server's access log. I used it to work out how the attacker scanned the server, guessed the admin password and uploaded a web shell | Linux CLI (grep, pipes, wc) |
| **[Web exploitation: Happy Teeth](https://github.com/tshiamo-makobe/soc-investigations/tree/main/web-exploitation-happy-teeth)** | This one was on the attacker side. I found a hidden login page, cracked the password, then found SQL injection, XSS and directory traversal on the site | Kali, dirb, Hydra |

---

## Certificates

Click a badge to see the certificate.

<p>
<a href="https://drive.google.com/file/d/1RrpBtMjG5qPKAponaDuBeGxKXmvi8Xb0/view"><img src="assets/badges/immersive-dso.png" alt="Immersive Labs Defensive Security Operations, Nov 2026, 68 CPE" width="250"></a>
<a href="https://drive.google.com/file/d/1vAMuN59mYcDdcPkpVNujhGaXji9ah-J5/view"><img src="assets/badges/immersive-fundamentals.png" alt="Immersive Labs Cyber Fundamentals, Oct 2026, 14 CPE" width="250"></a>
<a href="https://drive.google.com/file/d/1YtaxAjnhu1dzilqjfqHQizrlWFNJAsb4/view"><img src="assets/badges/tryhackme-presecurity.png" alt="TryHackMe Pre Security path, Dec 2026" width="250"></a>
</p>
<p>
<a href="https://drive.google.com/file/d/1eJrUhHf70oJKpssHqxki4Y77_qw77M2f/view"><img src="assets/badges/cisco-networking-basics.png" alt="Cisco Networking Academy Networking Basics, Oct 2026" width="250"></a>
<a href="https://drive.google.com/file/d/18kS44d4AYSrEm0n8HL1vMiKmy471b3lo/view"><img src="assets/badges/cisco-intro-cybersecurity.png" alt="Cisco Networking Academy Introduction to Cybersecurity, Sep 2026" width="250"></a>
</p>

The Defensive Security Operations path had labs on Wireshark, Splunk, log analysis, incident response, MITRE ATT&CK, the Cyber Kill Chain, NIST 800-53, the Linux command line, Windows, OWASP Top 10, and hashing and encoding.

---

## What I'm working on now

- TryHackMe Cyber Security 101. I started on 14 Dec 2026 and I'm on Windows and Active Directory Fundamentals now
- AZ-900 Azure Fundamentals on Microsoft Learn. I want to write the exam in January 2027
- My [home lab](https://github.com/tshiamo-makobe/home-lab). It's a small company network with a domain controller, a Windows 11 PC and staff accounts in Active Directory. I've added a help desk ticketing system (osTicket) on a Linux server. A PowerShell script breaks something at random and logs a ticket for it, then I find the problem, fix it and [write it up](https://github.com/tshiamo-makobe/home-lab#tickets). Next comes Wazuh, for the SOC side

---

## Experience

**User Experience and Technical Support Assistant / Task Validator**, Glu (2025)<br>
This was workplace experience during my Business Administration NQF 4 learnership. I did two jobs.

As support assistant:
- I helped learners and facilitators with the Glu App, mostly in person on site. Learners working from home got help from me remotely. The usual problems were app installs, login problems, password or cell number changes, and tasks not showing
- I logged support calls and wrote weekly feedback reports
- New tasks were loaded for us before the learners got them. I went through each one to check it worked and reported anything wrong to the Digital Team
- I phoned learners who had fallen behind and helped them finish their tasks

As task validator:
- I marked learners' tasks using the Q&A sheets we were given, kept a list of who had to redo a task and why, and flagged anything that looked off
- When the app was down for maintenance, I carried on validating through the backend

---

## Qualifications

- End-User Computing NQF 3, SpecCon Holdings (Dec 2025 to Nov 2026). Certificate pending
- Business Administration NQF 4 learnership, Glu (2025)

---

## Tools and frameworks

- **Systems:** Windows Server 2025, Windows 11, Active Directory, Group Policy, DNS and DHCP, Ubuntu Server, Linux command line, PowerShell, VirtualBox
- **Support:** osTicket
- **Security:** Splunk, Wireshark, Kali Linux, dirb, Hydra
- **Frameworks I've worked with in labs:** MITRE ATT&CK, Cyber Kill Chain, NIST 800-53, OWASP Top 10
