# Hi, I'm Karthikeya Kondepudi 👋

**AI/ML undergrad · Backend developer · Network security enthusiast**
B.Tech in AI & ML at CMR Institute of Technology, Hyderabad (CGPA 8.70, graduating 2028)

I build things where **machine learning meets networks and backend systems**: LSTM-based attack forecasting, VPN traffic analysis, concurrent socket servers, and Django platforms. I also spend a lot of time contributing to open source, mostly CI/CD, core library work and developer experience.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-karthikeya--kondepudi-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/karthikeya-kondepudi)
[![Email](https://img.shields.io/badge/Email-karthikeya20012007@gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:karthikeya20012007@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-Profile-FFA116?style=flat&logo=leetcode&logoColor=white)](https://leetcode.com/)

---

## 🔭 What I'm working on

- 🛡️ Forecasting network attacks with sequence models, with explanations attached to every alert
- 🌱 Backend engineering with Django and PostgreSQL
- 🤝 Open source: 20+ merged PRs across 5 repositories in GSSoC '26 and NSoC '26

---

## 🚀 Featured Projects

### 🧠 [AI-Based Network Attack Forecasting](https://github.com/karthikeya20012007)
`Python` `PyTorch` `LSTM` `Redis` `SHAP` `CICFlowMeter`

A 2-layer LSTM (hidden size 256) trained on **CSE-CIC-IDS2018** that predicts the next network state, attack-risk score and attack family from a rolling window of five one-minute traffic states.
- Redis-backed rolling buffer and state builder that turns CICFlowMeter flow records into per-minute feature vectors for continuous inference
- **SHAP** attribution plus **MITRE ATT&CK** mapping, so each alert says why it was raised and which adversary technique it resembles

### 🔐 [AI-Driven IPsec VPN Protocol Analyzer](https://github.com/karthikeya20012007)
`Shell` `IPsec` `VPN` `Machine Learning`

Classifies IPsec tunnel traffic and runs automated security assessment of VPN protocol behavior. The shell tooling automates the workflow end to end, turning raw captures into repeatable, reviewable findings.

### 💬 [Multi-Client TCP Chat Server](https://github.com/karthikeya20012007)
`Python` `Sockets` `Multithreading` `PostgreSQL`

A real-time multi-client chat server with bcrypt-hashed authentication, PostgreSQL storage and a custom JSON protocol with message framing. It handles concurrent sessions reliably as clients join and leave.

### 🍲 Food-Rescue Platform (1M1B Internship)
`Python` `Django` `PostgreSQL`

A platform connecting donors, volunteers and receivers, with role-based access control and a full donation lifecycle (listing → claim → pickup → delivery).
- Workflow state validation blocks invalid status transitions, and Django Signals trigger automated notifications
- 20+ routes covering dashboards, delivery tracking and Google Maps integration

---

## 🌍 Open Source

**GirlScript Summer of Code '26 (Elite Contributor)** · **Nexus Summer of Code '26 (Vector)**

| Area | Highlights |
|------|-----------|
| **CI/CD & Security** (arnio) | Benchmark regression checks, JSON artifact persistence, automated PR summary comments, notebook and Python 3.14 smoke tests, least-privilege workflow permissions, MSVC fix for Windows wheels |
| **Core Library** (arnio) | `Date` schema field, NUL-byte CSV error handling, `head`/`tail` optimization that avoids full pandas materialization, input validation fixes in `from_dict`, String schemas and DuckDB connections |
| **Frontend & UX** | Accessible global error boundary (reframe), duplicate offline-sync fix (symptom-scribe), deleted-message behavior and state-hydration cleanup (Vector) |

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=for-the-badge&logo=oracle&logoColor=white)

**Also:** LSTM · Time-Series Forecasting · SHAP · REST APIs · TCP/IP · HTTP/HTTPS · DNS · ARP · IPsec/VPN · MITRE ATT&CK · pytest · Ruff · Black

---

## 🏅 Certifications

- OCI Generative AI Professional (92%)
- OCI Foundations Associate
- AWS Cloud Practitioner Essentials

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=karthikeya20012007&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=karthikeya20012007&layout=compact&theme=tokyonight&hide_border=true" />
</p>

---

## 🐍 Contribution Snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/karthikeya20012007/karthikeya20012007/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/karthikeya20012007/karthikeya20012007/output/github-contribution-grid-snake.svg" />
    <img alt="Snake eating my GitHub contributions" src="https://raw.githubusercontent.com/karthikeya20012007/karthikeya20012007/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

---

📫 **Reach me:** [karthikeya20012007@gmail.com](mailto:karthikeya20012007@gmail.com) · 📍 Hyderabad, India

*Open to internships and collaborations in ML, backend and security.*
