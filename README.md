<div align="center">

# 🔐 Cryptography Notes

### *The Foundation of Secure Communication*

<p align="center">
<img src="https://img.shields.io/badge/Cybersecurity-Cryptography-red?style=for-the-badge&logo=securityscorecard">
<img src="https://img.shields.io/badge/Level-Beginner%20Friendly-black?style=for-the-badge">
<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
<img src="https://img.shields.io/badge/Language-English-blue?style=for-the-badge">
</p>

**📖 Learn the fundamentals of Cryptography with simple explanations, diagrams, and real-world examples.**

</div>

---

# 📑 Table of Contents

- 📖 Introduction
- 🎯 Why Cryptography?
- 🔐 Security Goals
- ⚙️ How Encryption Works
- 🔑 Types of Cryptography
- 🌍 Real-World Applications
- 💾 Data Protection
- 💳 PCI DSS
- 🏥 Compliance Standards
- 📊 Cryptography Overview
- 📚 Quick Revision

---

# 📖 Introduction

> Cryptography is the practice of protecting information by converting **Plaintext** into **Ciphertext**, ensuring that only authorized users can access the data.

### Why is Cryptography Important?

- 🔒 Protects sensitive information
- 🌐 Secures communication over the Internet
- 🛡️ Prevents unauthorized access
- ✅ Verifies user identity
- 📂 Protects stored and transmitted data

---

# 🎯 Security Goals

| Goal | Description |
|------|-------------|
| 🔒 Confidentiality | Prevent unauthorized access to data |
| 🛡️ Integrity | Ensure data is not modified |
| ✅ Authenticity | Verify sender identity |
| ✍️ Non-Repudiation | Prevent denial of performed actions |

---

# ⚙️ How Encryption Works

```mermaid
flowchart LR

A[Plaintext]
-->B[Encryption]
-->C[Ciphertext]
-->D[Decryption]
-->E[Original Plaintext]
```

---

# 🔑 Types of Cryptography

## 🔐 Symmetric Encryption

- Same key is used for Encryption and Decryption.
- Fast and efficient.

### Examples

- AES
- DES
- 3DES

---

## 🔑 Asymmetric Encryption

- Uses Public Key and Private Key.
- More secure than symmetric encryption.

### Examples

- RSA
- ECC

---

## 🔒 Hashing

Hashing converts data into a fixed-length value.

✔ One-way process

✔ Cannot be reversed

Examples:

- SHA-256
- SHA-512

---

# 🌍 Real-World Applications

| Technology | Usage |
|------------|-------|
| 🌐 HTTPS | Secure Browsing |
| 💻 SSH | Secure Remote Login |
| 🏦 Banking | Secure Transactions |
| ☁️ Cloud | Data Protection |
| 📧 Email | Secure Communication |
| 📂 Downloads | File Integrity |
| 💰 Cryptocurrency | Blockchain Security |

---

# 💾 Data Protection

## Data at Rest

Examples

- HDD
- SSD
- Database
- Cloud Storage

Protected using Encryption.

---

## Data in Motion

Examples

- HTTPS
- SSH
- TLS
- VPN

Protects data while travelling across the network.

---

# 💳 PCI DSS

**Payment Card Industry Data Security Standard**

PCI DSS protects payment card information by requiring organizations to:

- Encrypt card data
- Secure payment systems
- Protect stored data
- Secure transmitted data

---

# 🏥 Compliance Standards

| Region | Standard |
|---------|----------|
| 🇺🇸 USA | HIPAA |
| 🇺🇸 USA | HITECH |
| 🇪🇺 Europe | GDPR |
| 🇬🇧 UK | DPA |

---

# 📊 Cryptography Mind Map

```mermaid
mindmap
  root((Cryptography))
    Encryption
      Symmetric
        AES
        DES
      Asymmetric
        RSA
        ECC
    Hashing
      SHA256
      SHA512
    Digital Signature
    Certificates
    TLS
    HTTPS
    VPN
```

---

# 🧠 Quick Revision

| Concept | Remember |
|----------|----------|
| Encryption | Protects Confidentiality |
| Hashing | Ensures Integrity |
| Certificates | Verify Authenticity |
| HTTPS | Secure Website |
| SSH | Secure Remote Access |
| VPN | Secure Tunnel |

---

> [!TIP]
> Always use **HTTPS** instead of **HTTP** to ensure encrypted communication.

> [!IMPORTANT]
> **Encryption** and **Hashing** are different concepts. Encryption is reversible using a key, while Hashing is a one-way process.

> [!WARNING]
> Avoid using **MD5** and **SHA-1** for security-critical applications, as they are considered insecure.

---

# 🚀 Learning Roadmap

```text
Cryptography
│
├── Encryption
│     ├── AES
│     ├── DES
│     └── RSA
│
├── Hashing
│     ├── SHA-256
│     └── SHA-512
│
├── Digital Signatures
│
├── Certificates
│
├── TLS / SSL
│
├── HTTPS
│
└── VPN
```

---

<div align="center">

## ⭐ If you found these notes helpful, consider giving this repository a Star!

Made with ❤️ by **Ujjwal Kumar**

</div>
