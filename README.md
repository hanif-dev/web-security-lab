# 🛡️ Web Application Security Lab

Hands-on lab menganalisis dan mengimplementasikan keamanan aplikasi web.
Mencakup HTTP traffic analysis, security headers, CORS, dan authentication flows.

## 📋 Daftar Lab

| Lab | Topik | Tools |
|-----|-------|-------|
| Lab 1 | HTTP Traffic Analysis | Python, DevTools |
| Lab 2 | Security Header Audit | Bash, curl |
| Practice 1 | Security Header Implementation | Flask, securityheaders.com |
| Practice 2 | CORS Configuration | Flask, HTML/JS |
| Practice 3 | Authentication Flow (Session + JWT) | Flask, PyJWT |
| Practice 4 | Traffic Analysis & Documentation | Burp Suite / DevTools |

## 🛠️ Tech Stack

- Python 3 + Flask
- JWT (PyJWT)
- Docker (WebGoat)
- GitHub Codespaces

## 🚀 Cara Menjalankan

```bash
# Clone repo
git clone https://github.com/USERNAME/web-security-lab.git
cd web-security-lab

# Install dependencies
pip install flask flask-cors PyJWT

# Jalankan masing-masing lab
cd practice1 && python3 app.py
```

## 📚 Konsep yang Dipelajari

- Same-Origin Policy (SOP)
- Cross-Origin Resource Sharing (CORS)
- Session-based vs Token-based (JWT) Authentication
- Security Headers: HSTS, CSP, X-Frame-Options, dll
- HTTP Traffic Analysis
- Information Disclosure vulnerabilities

## 📄 Lisensi

MIT — bebas digunakan untuk belajar.
