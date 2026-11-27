# Sizwe Marole

Networking graduate in Johannesburg. I build and document labs, test web applications, and write up the findings the way a client would receive them.

I am looking for entry-level roles in IT support, networking, systems and security.

## Evidence

| What I can do | Where to see it |
|---|---|
| Test a web application and report on it | [web-application-penetration-test](https://github.com/SizweMarole-21389/web-application-penetration-test): a black box assessment with 11 findings (4 High, 1 Medium, 4 Low, 2 Informational). An unrestricted file upload gave remote code execution, and it chained with SQL injection, IDOR and stored XSS to full account takeover. Every finding has reproduction steps, CVSS v3.1, CWE and OWASP mapping, impact and remediation. |
| Chain weaknesses into a full compromise | [web-application-penetration-testing-2](https://github.com/SizweMarole-21389/web-application-penetration-testing-2): a black box assessment of an image marketplace with 28 findings (10 High, 7 Medium, 10 Low, 1 Informational). A file upload and an admin ping tool both gave remote code execution, a weak JWT secret was cracked with hashcat and used to forge an admin token, and an unprotected admin dashboard led to account takeover. Every finding has reproduction steps, evidence, impact and remediation. |
| Detect attacks in a SIEM | [blue-team-soc-lab](https://github.com/SizweMarole-21389/blue-team-soc-lab): Splunk detections for SSH brute force, Nmap scanning and persistence, mapped to MITRE ATT&CK, with PCAP analysis, phishing IOC extraction and threat hunting. Detection rules and scripts are in the repository. |
| Investigate an incident from the logs | [vpn-compromise-investigation](https://github.com/SizweMarole-21389/vpn-compromise-investigation): a blue team challenge where I read VPN, MFA, DNS, SMB and endpoint logs and packet captures, built the timeline of a compromised account (password guessing, then MFA fatigue, then a large file share read), and gave a verdict of compromised at medium confidence, including the evidence that weakens it. I closed with a VPN, ZTNA or hybrid access recommendation. |
| Brute force authentication and explain why it fails | [HydraBruteForceLab](https://github.com/SizweMarole-21389/HydraBruteForceLab): Hydra against a web login form and SSH, a wordlist that needed URL encoding before it would match, and a CSRF token that defeats a normal Hydra run against DVWA, fixed with a small Python script that fetches a fresh token per attempt. |
| Build and harden Windows infrastructure | [hybrid-server-infrastructure-lab](https://github.com/SizweMarole-21389/hybrid-server-infrastructure-lab): Hyper-V, Active Directory, Storage Spaces, FSRM quotas, deduplication and Windows Server Backup, documented step by step with screenshots. |
| Design networks | [enterprise-network-design](https://github.com/SizweMarole-21389/enterprise-network-design) (redundant LAN, data centre and VPN design), [wan-network-design](https://github.com/SizweMarole-21389/wan-network-design) (VLSM addressing plan and an EVE-NG topology) and [telco-network-project](https://github.com/SizweMarole-21389/telco-network-project) (work integrated learning design). |
| Build software in a team | [Qhaphela](https://github.com/Mo-lemi/Qhaphela-Know-before-you-apply): a Chrome extension and FastAPI service that scores job advertisements for recruitment fraud, built with a teammate for the UNESCO Youth Hackathon 2026.|

## Background

- Postgraduate Diploma in Information Technology, Central University of Technology (NQF 8), in progress (distance learning). Results to date: Ethical Hacking 91, Advanced Research Project 83.
- Advanced Diploma in Computer Networking, Central University of Technology, cum laude (NQF 7), 2026. Infrastructure Design 99, Computer Server's Administration 90, Information Security 84. Average 80.9.
- Diploma in Computer Networking, Central University of Technology, cum laude (NQF 6), 2025.
- Microsoft Security, Compliance, and Identity Fundamentals (SC-900), earned 25 November 2026.
- Microsoft Azure Fundamentals (AZ-900), Cisco Networking Academy Network Security and NDG Linux Essentials, all 2024.
- Twelve months as a Computer Networking Intern at Oktiq IOT (Pty) Ltd, 20 Nov 2024 to 20 Nov 2025, placed at Motheo TVET College supporting a live campus network: first and second line support, Cisco and MikroTik equipment, Active Directory and log monitoring.
- MWR CyberSec virtual internship: sixteen weeks of web application security testing and reporting, completed July 2026.

## Practice outside coursework

- SANReN Cyber Security Challenge 2025: placed third in the national Final, with my team.
- PAICTA Cybersecurity4D Student Challenge 2025: first runner up, certificate dated 22 August 2025.
- ITWeb Security Summit 2026 hackathon, 23 June 2026: the CTF blue teaming challenge, with Team N0T0R10S.
- ScaryCon 2026: took part in the capture the flag competition.
- TryHackMe: global top 1 percent, with the Pre Security and Cyber Security 101 paths completed, and The Cyber Trials (certificate, 13 November 2026). Profile: [ketladinna](https://tryhackme.com/p/ketladinna).

## Tracks

- **Penetration testing:** [web-application-penetration-test](https://github.com/SizweMarole-21389/web-application-penetration-test), [web-application-penetration-testing-2](https://github.com/SizweMarole-21389/web-application-penetration-testing-2) and [HydraBruteForceLab](https://github.com/SizweMarole-21389/HydraBruteForceLab).
- **SOC and blue team:** [blue-team-soc-lab](https://github.com/SizweMarole-21389/blue-team-soc-lab) and [vpn-compromise-investigation](https://github.com/SizweMarole-21389/vpn-compromise-investigation).
- **Network engineering:** [enterprise-network-design](https://github.com/SizweMarole-21389/enterprise-network-design), [wan-network-design](https://github.com/SizweMarole-21389/wan-network-design) and [telco-network-project](https://github.com/SizweMarole-21389/telco-network-project).
- **Infrastructure:** [hybrid-server-infrastructure-lab](https://github.com/SizweMarole-21389/hybrid-server-infrastructure-lab).

## Certificates and programmes

- SANReN Cyber Security Challenge 2025: certificate for placing 3rd in the Final, presented by the South African National Research Network.
- Cybersecurity4D Student Challenge 2025: certificate of achievement as 1st Runner-up, issued 22 August 2025 by PAICTA, with the CSIR and IEEE.
- UNESCO Youth Hackathon 2026: certificate of participation, issued 2 November 2026 by UNESCO Media and Information Literacy.
- CyberGame 2026 (SK-CERT, National Cyber Security Centre of Slovakia): player certificate, digitally signed, 1 June 2026.
- TryHackMe The Cyber Trials: certificate of participation, issued 13 November 2026 by TryHackMe.
- ITWeb Security Summit 2026 hackathon: certificate of participation, issued 23 June 2026 by ITWeb and Geekulcha, for the CTF Blue Teaming challenge with Team N0T0R10S.
- MWR CyberSec Virtual Internship: certificate of completion, issued 8 July 2026 after the capstone report was graded.
- CYBR Z Programme (CyberDistro): selected for the international cohort, September 2026.

## Tools I have used

- **Networking:** Cisco routing and switching, VLANs, VLSM, EVE-NG
- **Infrastructure:** Windows Server, Active Directory, Group Policy, Hyper-V, Linux
- **Security testing:** Burp Suite, Nmap, manual SQL injection and XSS testing, JWT analysis
- **Security operations:** Splunk, auditd, Wireshark, tcpdump, MITRE ATT&CK
- **Scripting and development:** Python, FastAPI, Bash, Git

Methods I work to: OWASP Top 10 and WSTG, CVSS v3.1, CWE.

## Contact

[marolesizwe1@gmail.com](mailto:marolesizwe1@gmail.com)

All security testing in these repositories was done in authorised lab environments.
