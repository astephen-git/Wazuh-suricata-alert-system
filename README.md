# 🚀 Wazuh + Suricata Security Alerting System  

![Built with Wazuh](https://img.shields.io/badge/Built%20with-Wazuh-blue?style=for-the-badge&logo=security)  
![Powered by Suricata](https://img.shields.io/badge/Powered%20by-Suricata-red?style=for-the-badge&logo=suricata)  
![Open Source](https://img.shields.io/badge/Open%20Source-Yes-green?style=for-the-badge&logo=github)  
![Status](https://img.shields.io/badge/Project-Active-success?style=for-the-badge)  

A **custom-built enterprise security alerting system** that integrates **Wazuh SIEM** with **Suricata IDS** for real-time threat detection, monitoring, and email notifications.  

---

## 📑 Table of Contents  
- [🔎 What is Wazuh (SIEM)?](#-what-is-wazuh-siem)  
- [🔎 What is Suricata (IDS)?](#-what-is-suricata-ids)  
- [⚙️ How the System Works (Scenario)](#️-how-the-system-works-scenario)  
- [❓ Why Use This System?](#-why-use-this-system)  
- [🛠️ Basic Setup Overview](#️-basic-setup-overview)  
- [📈 Features](#-features)  
- [📩 Future Plans](#-future-plans)  
- [📸 Demo & Screenshots](#-demo--screenshots)  
- [🔗 Repository & Resources](#-repository--resources)  
- [🤝 Contributing](#-contributing)  
- [📜 License](#-license)  

---

## 🔎 What is Wazuh (SIEM)?  
Wazuh is an **open-source Security Information and Event Management (SIEM)** solution that centralizes security monitoring, log collection, and threat analysis.  

✨ **Highlights**:  
- 📊 Centralized **dashboard** to view all alerts.  
- ⚡ Real-time **log analysis & monitoring**.  
- 📩 Built-in **email alerting**.  
- 🔐 Supports **compliance and incident response**.  

In this project:  
- **Wazuh Manager** runs on a server (Kali Linux VM).  
- **Wazuh Agents** are deployed on client systems (Ubuntu VM).  
- Alerts from Suricata are collected, analyzed, and displayed in the Wazuh dashboard.  
- Critical alerts are also **sent via email** to administrators.  

---

## 🔎 What is Suricata (IDS)?  
Suricata is an **open-source Intrusion Detection System (IDS)** and **Intrusion Prevention System (IPS)**. It monitors network traffic in real time and uses **rule sets** to detect attacks.  

✨ **Highlights**:  
- 🕵️ Detects **port scans, exploits, brute force, malware traffic**.  
- 📡 Performs **deep packet inspection** for accuracy.  
- ⚙️ Supports **custom rules** for enterprise use cases.  
- 🌐 Uses **Emerging Threats ruleset** for up-to-date threat coverage.  

In this project:  
- Suricata runs alongside **Wazuh Agents** on client machines.  
- When it detects suspicious activity (e.g., **Nmap scan**), it generates logs.  
- Wazuh forwards these logs to the central Manager.  
- The threat appears in the **dashboard** and an **email alert** is sent.  

⚠️ **Note:** Suricata requires rules to function effectively.  
This project uses **handmade Emerging Threat rules** to maximize detection capabilities.  

---

## ⚙️ How the System Works 
📌 **Example Workflow**:  

1. An attacker uses **Nmap** from a Kali VM against an Ubuntu client VM.  
2. **Suricata**, integrated with the Wazuh Agent, detects the scan.  
3. The Wazuh Agent forwards this detection log to the **Wazuh Manager**.  
4. The alert is shown in the **Wazuh Dashboard** in real-time.  
5. An **Email Notification** is instantly sent to the security admin.  

✅ This system is not limited to Nmap detection.  
Thanks to the **Emerging Threats rules**, it can detect multiple categories of attacks including malware communications, exploit attempts, and brute force.  

---

## ❓ Why Use This System?  
- ✅ **Centralized monitoring** for enterprise networks.  
- ✅ Detects a **wide range of threats** (scans, exploits, malware, brute force).  
- ✅ Real-time **dashboard + email alerts**.  
- ✅ **Scalable** across many endpoints.  
- ✅ **Open-source and customizable**.  

---

## 🛠️ Basic Setup Overview  
- Install **Wazuh Manager** on a server (Kali Linux VM).  
- Deploy **Wazuh Agents** on client machines (Ubuntu VM).  
- Install and configure **Suricata IDS** with custom rules.  
- Integrate **Emerging Threats rule sets**.  
- Configure **Wazuh Email Alerts** for admins.  

---

## 📈 Features  
✨ Centralized **SIEM Dashboard**.  
✨ Integrated **Suricata IDS** with custom rules.  
✨ Real-time **email alerting**.  
✨ Scalable across multiple machines.  
✨ Detects **Nmap scans + broader attack categories**.  

---

## 📩 Future Plans  
🚀 Expand Suricata rule sets for **advanced detection**.  
🤖 Automate incident **response actions**.  
🔗 Integrate with **SIEM/SOAR platforms** for enterprise use.  

---

## 🤝 Contributing  
Contributions are welcome!  
- Fork the repo  
- Create your feature branch  
- Submit a pull request  

---

## 📜 License  
This project is licensed under the **MIT License** – free to use, modify, and distribute.  

---
