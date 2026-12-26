
# 🔐 DocuSafe – Secure Document Vault

## Overview
DocuSafe is a password-protected secure document management web application developed as a semester project for CSC-252 – Information Security at Namal University, Mianwali.

The application protects confidential documents through encryption, authentication, access control, and integrity verification.

## ✨ Key Features

- AES-256-GCM authenticated file encryption.
- Argon2id password hashing.
- JWT-based authentication and session revocation.
- SHA-256 file integrity verification.
- Owner-based file access control.
- Secure document upload and download.
- Trash, restore, and permanent deletion.
- Audit logging of security-related activities.
- Detection and rejection of modified encrypted files.

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Python FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Encryption | AES-256-GCM |
| Password Hashing | Argon2id |
| Key Derivation | PBKDF2-HMAC-SHA256 |
| Authentication | JWT (HS256) |
| Integrity | SHA-256 |
| Testing | Pytest, HTTPX, Postman |

## 🔒 Security Implementation

- Files are encrypted before being saved in the vault.
- Each file uses a randomly generated 256-bit Data Encryption Key (DEK).
- AES-GCM provides confidentiality and authentication.
- Passwords are stored as Argon2id hashes.
- JWT tokens are signed and time-limited.
- File ownership is checked before download.
- SHA-256 and GCM authentication checks help detect tampering.

## ⚙️ Main Functionalities

1. User Registration and Login
2. Secure Document Upload
3. File Encryption and Storage
4. Authorized File Download and Decryption
5. File Integrity Verification
6. Audit Logs
7. Trash and File Restoration
8. Secure Logout and Token Revocation

## 🧪 Testing

The project passed 9 automated test cases covering:
- Registration and login
- Encrypted file storage
- Document recovery
- Invalid login rejection
- Unauthorized file access
- File tampering detection
- Logout and token revocation
- Trash and restoration

## 👩‍💻 Project Team

- Sadia
- Rabia

## 👨‍🏫 Instructor

Dr. Mudassar Raza

Department of Computer Science  
Namal University, Mianwali


**Screenshot:**


<img width="519" height="273" alt="image" src="https://github.com/user-attachments/assets/d6a3082a-de6d-4c6d-99ae-8b41556b5a78" />
<img width="519" height="273" alt="image" src="https://github.com/user-attachments/assets/f7d455a4-264e-482e-a661-e596ecdc2f55" />
<img width="519" height="273" alt="image" src="https://github.com/user-attachments/assets/cc8bf3a2-7074-4e61-b4f4-efe3ee447ce9" />
<img width="519" height="273" alt="image" src="https://github.com/user-attachments/assets/104592f9-65f1-4047-a2a0-24ffe0d69945" />



## ⚠️ Project Status

This project is an academic prototype developed for learning and demonstration purposes. Additional improvements such as HTTPS deployment, rate limiting, stronger key management, and production security hardening are required before real-world deployment.

## 🎓 Academic Information

Course: CSC-252 – Information Security  
Project: DocuSafe – Secure Document Vault  
Institution: Namal University, Mianwali
