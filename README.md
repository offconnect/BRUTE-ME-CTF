🔐 BRUTE-ME CTF Walkthrough

<p align="center">"Platform" (https://img.shields.io/badge/Platform-CTF-blue?style=for-the-badge)
"Difficulty" (https://img.shields.io/badge/Difficulty-Easy-success?style=for-the-badge)
"Category" (https://img.shields.io/badge/Category-Linux-orange?style=for-the-badge)
"Status" (https://img.shields.io/badge/Status-Root_Access_Achieved-red?style=for-the-badge)

</p>---

📖 Overview

BRUTE-ME is a beginner-friendly Linux Capture The Flag (CTF) machine that demonstrates how proper enumeration, directory discovery, credential attacks, and privilege escalation can lead to full system compromise.

The objective was to enumerate the target, discover hidden resources, obtain valid credentials, and escalate privileges to root.

---

🎯 Objectives

- Perform network reconnaissance
- Identify open services
- Enumerate web directories
- Analyze discovered files
- Obtain valid credentials
- Access the target system
- Escalate privileges
- Capture root access

---

🛠️ Tools Used

- Nmap
- Directory Enumeration Tool
- Hydra
- FTP
- Linux Terminal

---

⚙️ Methodology

Phase 1 — Network Enumeration

Started with a network scan using Nmap to identify available services.

Open Ports

Port| Service
21| FTP
80| HTTP

This confirmed that both FTP and the web server were accessible.

---

Phase 2 — Directory Enumeration

Performed directory brute forcing against the web application.

A robots.txt file was discovered.

The file contained a list of words that appeared useful for further enumeration.

---

Phase 3 — Wordlist Preparation

The contents of robots.txt were saved into two separate files:

- users.txt
- pass.txt

These files were used as the username and password lists for authentication testing.

---

Phase 4 — Credential Discovery

A controlled brute-force attack was performed against the FTP service using Hydra.

Hydra successfully identified:

- Valid Username
- Valid Password

The discovered credentials allowed successful authentication.

---

Phase 5 — Initial Access

Logged into the target using the valid credentials.

After gaining shell access, local enumeration was performed to inspect user permissions.

---

Phase 6 — Privilege Escalation

Checked sudo permissions using:

sudo -l

The configuration allowed privilege escalation.

Switched to the root account using:

sudo su

Successfully obtained root access.

---

📊 Attack Flow

Nmap Scan
      │
      ▼
Identify Open Ports
      │
      ▼
Directory Enumeration
      │
      ▼
Discover robots.txt
      │
      ▼
Create Username & Password Lists
      │
      ▼
Hydra Brute Force (FTP)
      │
      ▼
Obtain Valid Credentials
      │
      ▼
Login to Target
      │
      ▼
sudo -l
      │
      ▼
sudo su
      │
      ▼
Root Access Achieved

---

🔍 Skills Practiced

- Network Enumeration
- Service Enumeration
- Directory Enumeration
- robots.txt Analysis
- Wordlist Preparation
- FTP Authentication
- Credential Attacks
- Linux Enumeration
- Sudo Enumeration
- Linux Privilege Escalation

---

📚 Key Learning Outcomes

- Enumeration is the most important phase of penetration testing.
- Publicly exposed files may leak sensitive information.
- Weak credentials remain a common security issue.
- Hydra is effective for testing authentication when used in authorized environments.
- Misconfigured sudo permissions can result in complete system compromise.

---

⚠️ Disclaimer

This repository is created solely for educational purposes.

All activities described were performed inside an authorized Capture The Flag (CTF) environment designed for cybersecurity learning.

Do not use these techniques against systems without explicit permission.

---

👨‍💻 Author

Avinash Patil

Cybersecurity Enthusiast | Ethical Hacking | Penetration Testing | CTF Player

Learning through hands-on labs, real-world scenarios, and Capture The Flag challenges to strengthen practical cybersecurity skills.