# 🔐 BRUTE-ME CTF Walkthrough

<p align="center">

![Platform](https://img.shields.io/badge/Platform-CTF-blue?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-success?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-Linux-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Root_Access_Achieved-red?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-Avinash%20Patil-black?style=for-the-badge)

</p>

---

# 📖 Overview

**BRUTE-ME** is a beginner-friendly Linux Capture The Flag (CTF) machine designed to demonstrate the importance of enumeration, credential attacks, and privilege escalation.

The objective was to identify exposed services, discover hidden resources, obtain valid credentials, and escalate privileges to gain full root access.

---

# 🎯 Objectives

- Perform network reconnaissance
- Enumerate web directories
- Discover hidden resources
- Obtain valid credentials
- Gain initial access
- Enumerate privileges
- Escalate to root
- Document the attack path

---

# 🛠️ Tools Used

| Tool | Purpose |
|------|----------|
| Nmap | Network Enumeration |
| Gobuster / Dirb | Directory Enumeration |
| Hydra | FTP Brute Force |
| FTP | Initial Access |
| Linux Terminal | Privilege Escalation |

---

# ⚙️ Attack Methodology

---

## 🔍 Step 1 — Network Enumeration

Performed an Nmap scan against the target.

### Open Ports

| Port | Service |
|------|----------|
| 21 | FTP |
| 80 | HTTP |

This revealed that the machine exposed both FTP and HTTP services.

---

## 🌐 Step 2 — Directory Enumeration

Performed directory brute forcing on the HTTP service.

A **robots.txt** file was discovered.

The file contained a list of words that could potentially be used for authentication.

---

## 📄 Step 3 — Wordlist Preparation

Created two separate files from the contents of **robots.txt**.

```
users.txt
pass.txt
```

The same discovered words were placed into both files for testing.

---

## 🔓 Step 4 — Credential Discovery

Performed a controlled brute-force attack against the FTP service using **Hydra**.

Hydra successfully identified:

- ✅ Valid Username
- ✅ Valid Password

The discovered credentials provided access to the target machine.

---

## 💻 Step 5 — Initial Access

Authenticated to the FTP service using the discovered credentials.

Performed local enumeration after obtaining access.

---

## 🚀 Step 6 — Privilege Escalation

Enumerated sudo permissions.

```bash
sudo -l
```

The machine contained a sudo configuration that allowed privilege escalation.

Switched to the root account.

```bash
sudo su
```

Successfully obtained **Root Access**.

---

# 📊 Attack Flow

```text
Nmap Scan
      │
      ▼
Open Ports Found
      │
      ▼
Directory Enumeration
      │
      ▼
robots.txt Discovered
      │
      ▼
Create Username & Password Lists
      │
      ▼
Hydra FTP Brute Force
      │
      ▼
Valid Credentials
      │
      ▼
FTP Login
      │
      ▼
sudo -l
      │
      ▼
sudo su
      │
      ▼
Root Access Achieved
```

---

# 📂 Skills Practiced

- Network Enumeration
- Directory Enumeration
- Information Gathering
- Credential Attacks
- FTP Authentication
- Linux Enumeration
- Sudo Enumeration
- Privilege Escalation

---

# 📚 Key Takeaways

- Enumeration is the foundation of penetration testing.
- Hidden files such as `robots.txt` can expose valuable information.
- Weak credentials remain a common security issue.
- Proper sudo configuration is critical to system security.
- Small findings can lead to complete system compromise.

---

# 🧠 Learning Outcomes

- Improved Linux enumeration techniques.
- Practiced credential attacks in a controlled environment.
- Strengthened privilege escalation methodology.
- Reinforced the importance of systematic reconnaissance.

---

# ⚠️ Disclaimer

This repository is intended **solely for educational purposes**.

All techniques demonstrated were performed within an authorized Capture The Flag (CTF) environment.

Do **not** attempt these techniques against systems without explicit authorization.

---

# 👨‍💻 Author

## Avinash Patil

**Cybersecurity Enthusiast | Ethical Hacker | Penetration Tester | CTF Player**

- 🔗 LinkedIn: https://www.linkedin.com/in/your-profile
- 💻 GitHub: https://github.com/your-username

---

<p align="center">

⭐ If you found this walkthrough useful, consider giving the repository a star.

</p>