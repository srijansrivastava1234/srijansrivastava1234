# Hi there, I'm Srijan Srivastava 👋

### Python Backend & Application Security Engineer

B.Tech Computer Science & Engineering undergraduate at **Babu Banarasi Das University** (Lucknow, India) focused on **Python backend engineering**, **application security**, and **network anomaly detection**. I build production-hardened FastAPI microservices, automated web security auditors, and low-level packet analysis pipelines.

- 🛡️ **Technical Lead / Core Member** at **College Coding & Cyber Club — BBDU** *(Core Java, DSA, Linux CLI & internal CTF contests)*
- 🏆 **Smart India Hackathon (SIH 2026)** — Shortlisted Team Member *(Internal SIH Hackathon, IEEE Student Branch, BBDU)*
- 📜 **Simulations & Training:** Tata & JPMorgan Chase Cybersecurity Analyst Simulations (Forage)
- 💻 **Problem Solving:** **250+ DSA problems** solved on [LeetCode](https://leetcode.com/u/srijansrivastava_26/) *(50+ Days Streak Badge)*

---

## 🛠️ Technical Stack

### Languages
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)

### Frameworks, Databases & Infrastructure
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

> **Libraries Used in Repositories:** `Scapy`, `httpx`, `Requests`, `BeautifulSoup`, `cryptography`, `Alembic`, `SlowAPI`, `bcrypt`, `Rich`, `Vitest`

---

## 🔐 Featured Security & Backend Projects

* 🔐 **[secure-auth-service](https://github.com/srijansrivastava1234/secure-auth-service)** — *Secure RESTful Identity & RBAC Microservice*
  `Python` · `FastAPI` · `PostgreSQL 15` · `Redis 7` · `Alembic` · `PyJWT` · `Docker`
  Production-hardened authentication service featuring stateless HS256 JWT authorization (`jti` claims), `bcrypt` password hashing, opaque 64-byte rotating refresh tokens (`SHA-256` persistence with reuse breach containment), fail-closed Redis `jti` revocation on `/logout`, SlowAPI rate limiting, and granular RBAC (`ADMIN`, `AUDITOR`, `USER`) verified with `pytest` and GitHub Actions CI against live PostgreSQL.

* 🛡️ **[vuln-scanner-cli](https://github.com/srijansrivastava1234/vuln-scanner-cli)** — *Automated Web Security Header & Endpoint Audit Engine*
  `Python` · `httpx` · `asyncio` · `BeautifulSoup` · `cryptography` · `Streamlit` · `Rich` · `pytest`
  Automated web security auditor combining a two-stage TLS/SSL X.509 probe, directive-level HTTP security header checks (`HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`), raw `Set-Cookie` flag auditing, a bounded async endpoint crawler with Canary soft-404 filtering, FIRST CVSS v3.1 base severity scoring, CI/CD `--fail-grade` / `--json` gating, and a Streamlit telemetry dashboard.

* 📡 **[packet-sniffer-detector](https://github.com/srijansrivastava1234/packet-sniffer-detector)** — *Real-Time Network Packet Sniffer & Anomaly Detector*
  `Python` · `Scapy` · `SQLite (WAL)` · `Rich` · `pytest`
  Decoupled producer-consumer packet capture and intrusion detection pipeline (`queue.Queue(maxsize=10000)`) decoding Ethernet, ARP, IPv4, TCP, UDP, and ICMP frames, with calibrated heuristics for ARP poisoning, TCP SYN floods (`< 10%` ACK completion ratio), and TCP port scans (`> 25` unique ports in 5s), batched SQLite WAL forensic alert logging with hex dumps, and offline PCAP replay + live capture CLI.

### Other Public Repositories
* 🤖 **[AI-RESUME-ANALYSER](https://github.com/srijansrivastava1234/AI-RESUME-ANALYSER)** — ATS scoring compiler and resume auditing dashboard using FastAPI, React 19, and the Gemini API.
* 🏏 **[-ipl-auction-software](https://github.com/srijansrivastava1234/-ipl-auction-software)** — Real-time IPL player auction platform built with Spring Boot 3.x & MySQL featuring pessimistic locking, JWT, and RBAC.

---

## ⚡ GitHub Analytics

<p align="left">
  <img src="./profile/stats.svg" alt="Srijan's GitHub Stats" height="155" />
  <img src="./profile/top-langs.svg" alt="Srijan's Top Languages" height="155" />
</p>
<p align="left">
  <img src="./profile/streak.svg" alt="Srijan's GitHub Streak" width="495" />
</p>

---

## 📬 Connect with Me

* 💼 **LinkedIn:** [Srijan Srivastava](https://www.linkedin.com/in/srijan-srivastava-320980338/)
* 💻 **LeetCode:** [srijansrivastava_26](https://leetcode.com/u/srijansrivastava_26/)
* ✉️ **Email:** [srivastavasrijan258@gmail.com](mailto:srivastavasrijan258@gmail.com)
