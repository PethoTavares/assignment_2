# 🧮 Python + PHP Calculation App (AWS EC2 Deployment)

This project is a simple **web-based calculator** deployed on an **AWS EC2 instance**.  
It combines **Python** (calculation logic) and **PHP** (web interface).  

Users can provide three numbers (`a`, `b`, and `c`) through the browser, and the app will run the following calculation:

\[
Result = \Big( \sqrt{c^3} \div a \Big) \times 10 + b
\]

---

## ✨ Features
- ✅ Dynamic input values (`a`, `b`, `c`)
- ✅ Python script that handles math operations
- ✅ PHP script that calls Python and displays results
- ✅ Runs on Apache server inside an AWS EC2 instance
- ✅ Clean HTML output in the browser

---

## 📂 Project Structure
├── calculate.py # Python script with calculation logic
├── index.php # PHP script for the web interface
└── README.md # Project documentation


---

## 🚀 Deployment Details
- **Platform**: AWS EC2  
- **AMI**: Amazon Linux 2  
- **Installed Software**:
  - Apache Web Server
  - PHP
  - Python 3  

Both files (`calculate.py` and `index.php`) are stored in `/var/www/html/` so they can be accessed via the EC2 public IP.

---

## 🔧 Usage
Open the application in your browser using the EC2 public IP:
### Example: http://<your-public-ip>/index.php

