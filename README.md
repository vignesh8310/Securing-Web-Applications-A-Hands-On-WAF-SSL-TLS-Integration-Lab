# Securing-Web-Applications-A-Hands-On-WAF-SSL-TLS-Integration-Lab
A hands-on defensive security lab demonstrating enterprise-grade WAF deployment, SSL/TLS termination, and real-time mitigation of OWASP Top 10 threats.


## 📌 Project Overview

This project focuses on building a controlled cybersecurity lab to demonstrate the deployment, configuration, and effectiveness of a Web Application Firewall (WAF).

Using **SafeLine WAF**, the system successfully protects a **Damn Vulnerable Web Application (DVWA)** against common **OWASP Top 10 attacks**, including:

* SQL Injection (SQLi)
* HTTP Flood (DoS)

---

## 🏗️ Architecture & Topology

The lab environment was built using virtualization with the following components:

* **Hypervisor:** VirtualBox
* **Attacker Machine:** Kali Linux 
* **Victim Server:** Ubuntu Server 
* **Security Layer:** SafeLine WAF (Docker-based deployment)
* **Networking:** Bridged Adapter (real-world network simulation)

---

## 🛠️ Tools & Technologies

* **SafeLine WAF** – Traffic inspection and attack mitigation
* **DVWA (Damn Vulnerable Web App)** – Security testing platform
* **Apache2** – Web server hosting DVWA
* **OpenSSL** – SSL/TLS certificate generation
* **Docker** – Containerization for WAF deployment

---

## 🚀 Implementation Steps

### 1️⃣ WAF Deployment

```bash
sudo curl -fsSL https://safeline.com/install.sh | sudo bash
```

**Explanation:**

* `curl -fsSL` → Downloads installation script
* `|` → Pipes output to next command
* `sudo bash` → Executes script with admin privileges

---

### 2️⃣ Local DNS Configuration

```bash
sudo nano /etc/hosts
```

**Explanation:**

* Edits local DNS mapping
* Example entry:

```bash
192.168.0.217 webserver.max
```

* Maps domain to local server IP

---

### 3️⃣ Securing Traffic with SSL/TLS

```bash
openssl genrsa -out priv.key 4096
openssl req -new -key priv.key -out priv.csr
openssl x509 -req -days 365 -in priv.csr -signkey priv.key -out priv.crt
```

**Explanation:**

* `genrsa` → Generates private key
* `req -new` → Creates CSR
* `x509` → Generates self-signed certificate

---

## 🛡️ Security Testing & Mitigation

### 🔐 SQL Injection (SQLi)

* **Attack:**
  `' OR 1=1 --`

* **Result:**

  * WAF detected malicious input
  * Blocked request with **403 Forbidden**
  * Attack never reached database

---

### 🌊 HTTP Flood (Rate Limiting)

* **Rule:**
  Block IP if >3 requests in 10 seconds

* **Result:**

  * Attacker IP automatically blocked
  * Demonstrated DoS protection

---

### 🚫 Custom IP Access Control

* **Rule:**
  Manual deny rule for attacker IP

* **Result:**

  * All traffic blocked at WAF level
  * No request processed

---

## 📈 Key Learnings

* 🔄 Understanding Reverse Proxy traffic flow
* 🔐 SSL/TLS termination and certificate handling
* ⚖️ WAF modes (Strict vs Balanced)
* 📊 Monitoring logs and detecting attack patterns
* 🧠 Real-world simulation of OWASP threats

---

## 🚀 Future Improvements

* Add automated alert system (Email/SMS)
* Integrate AI-based anomaly detection
* Deploy on cloud infrastructure (AWS/Azure)
* Build dashboard for real-time visualization

---

<img width="1920" height="1080" alt="Screenshot (247)" src="https://github.com/user-attachments/assets/d99ada5f-37c5-4d3a-9864-d198576b4b50" />
<img width="1920" height="1080" alt="Screenshot (248)" src="https://github.com/user-attachments/assets/82096345-b744-4fb1-a617-8f7703cf68db" />
<img width="1920" height="1080" alt="Screenshot (246)" src="https://github.com/user-attachments/assets/4699fe41-c129-4de4-8625-f1cdee417395" />
<img width="752" height="610" alt="Screenshot (249)" src="https://github.com/user-attachments/assets/1e7d36ed-a97b-44c2-957b-f746817beba9" />
