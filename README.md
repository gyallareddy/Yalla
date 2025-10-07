# 💰 Expense Application Deployment Guide

A complete **3-tier architecture** project using **MySQL (Database)**, **Node.js (Backend)**, and **Nginx (Frontend)** on Linux servers.

---

## 🧩 Architecture Overview

```
User → Nginx (Frontend) → Node.js (Backend) → MySQL (Database)
```

| Layer    | Component | DNS / Hostname          | Purpose                             |
| -------- | --------- | ----------------------- | ----------------------------------- |
| Frontend | Nginx     | frontend.yallareddy.sbs | Serves static website & proxies API |
| Backend  | Node.js   | app.yallareddy.sbs      | Runs API logic & connects to DB     |
| Database | MySQL     | db.yallareddy.sbs       | Stores all persistent data          |

---

## ⚙️ 1. Database Setup (MySQL)

**Install and Configure MySQL 8.0:**

```bash
dnf install mysql-server -y
systemctl enable --now mysqld
mysql_secure_installation --set-root-pass ExpenseApp@1
```

**Verify Installation:**

```bash
mysql -uroot -pExpenseApp@1
show databases;
```

---

## 🧱 2. Backend Setup (Node.js API)

**Install Node.js 20:**

```bash
dnf module disable nodejs -y
dnf module enable nodejs:20 -y
dnf install nodejs -y
node -v
```

**Create Application User and Directory:**

```bash
useradd expense
mkdir /app
```

**Download and Setup Application:**

```bash
curl -o /tmp/backend.zip https://expense-joindevops.s3.us-east-1.amazonaws.com/expense-backend-v2.zip
cd /app
unzip /tmp/backend.zip
npm install
```

**Create SystemD Service:**

```bash
vim /etc/systemd/system/backend.service
```

**Add the following:**

```
[Unit]
Description=Backend Service

[Service]
User=expense
Environment=DB_HOST="db.yallareddy.sbs"
ExecStart=/bin/node /app/index.js
SyslogIdentifier=backend

[Install]
WantedBy=multi-user.target
```

**Start and Enable Service:**

```bash
systemctl daemon-reload
systemctl enable --now backend
```

**Load Database Schema:**

```bash
dnf install mysql -y
mysql -h db.yallareddy.sbs -uroot -pExpenseApp@1 < /app/schema/backend.sql
systemctl restart backend
```

---

## 🌐 3. Frontend Setup (Nginx Web Server)

**Install and Start Nginx:**

```bash
dnf install nginx -y
systemctl enable --now nginx
```

**Remove Default Content:**

```bash
rm -rf /usr/share/nginx/html/*
```

**Download Frontend Files:**

```bash
curl -o /tmp/frontend.zip https://expense-joindevops.s3.us-east-1.amazonaws.com/expense-frontend-v2.zip
cd /usr/share/nginx/html
unzip /tmp/frontend.zip
```

**Configure Reverse Proxy:**

```bash
vim /etc/nginx/default.d/expense.conf
```

**Add the following:**

```
proxy_http_version 1.1;

location /api/ {
  proxy_pass http://app.yallareddy.sbs:8080/;
}

location /health {
  stub_status on;
  access_log off;
}
```

**Restart Nginx:**

```bash
systemctl restart nginx
```

Now, you can access your web app at:

```
http://yallareddy.sbs
```

---

## 🔒 4. Security Group Configuration (AWS / Cloud)

| Server                | Inbound Ports | Source      | Purpose                |
| --------------------- | ------------- | ----------- | ---------------------- |
| **Frontend (Nginx)**  | 22            | Admin IP    | SSH Access             |
|                       | 80 / 443      | 0.0.0.0/0   | HTTP/HTTPS Web Traffic |
| **Backend (Node.js)** | 22            | Admin IP    | SSH Access             |
|                       | 8080          | Frontend SG | API Access             |
| **Database (MySQL)**  | 22            | Admin IP    | SSH Access             |
|                       | 3306          | Backend SG  | MySQL Access           |

**Outbound:** Allow all traffic (default).
**Best Practice:** Use Security Group referencing (SG-to-SG) instead of hardcoded IPs.

---

## 🧠 Verification Checklist

| Component | Check         | Command                                 |
| --------- | ------------- | --------------------------------------- |
| MySQL     | Running       | `systemctl status mysqld`               |
| Backend   | Running       | `systemctl status backend`              |
| Nginx     | Running       | `systemctl status nginx`                |
| API Test  | From Frontend | `http://app.yallareddy.sbs:8080/health` |
| Website   | Browser       | `http://frontend.yallareddy.sbs`        |

---

## 🧰 Key Learnings

* Deployed **multi-tier app** with Nginx + Node.js + MySQL
* Managed backend using **systemd** for reliability
* Implemented **DNS-based communication** across tiers
* Configured **reverse proxy & SG isolation** for secure networking

---

## 👨‍💻 Author

**Yallareddy Gundladurthi**
Cloud & DevOps Enthusiast | AWS | Linux | Node.js | Nginx | MySQL
🔗 [LinkedIn](https://www.linkedin.com/in/yallareddy-g-4a1aa617a/)

---

