# Secure Networks & Operating Systems

# Deadlock Avoidance & Secure E-Ticketing Systems

A collaborative university coursework project exploring operating system resource management, secure network communication and applied cryptography through 2 practical implementations in C and Python.

## Project Overview

The project consists of two systems designed to demonstrate the application of operating system algorithms and network security mechanisms. 

The primary objectives were to:

- Implement reliable resource allocation and deadlock avoidance mechanisms.
- Apply cryptographic techniques to secure digital transactions.
- Protect network communication against unauthorised access.
- Integrate individual implementations into functional systems.
- Evaluate the system functionality, security and resilience through testing.

---

## Activity 1: Secure Resource Allocation Service

A C-based implementation of Banker's Algorithm integrated with a TLS-secured resource-request service. 

## Features

- Need matrix calculation
- System state validation
- Safe-state and safe-sequence detection
- Resource request and release operations
- Resource allocation rollback
- TLS-encrypted client-server communication
- Certificate and hostname verification
- Token-based authentication
- Request validation
- Interactive command-line interface

The system separates network authentication from resource allocation decisions, ensuring that authenticated requests must still satisfy operating system safety constraints. 

---

## Activity 2: Secure E-Ticketing System

A Python-based electronic ticketing system designed for a simulated university Summer Ball. 

## Features

- Ed25519 digital signatures
- Digital ticket generation and verification
- Ticket tampering detection
- QR code generation and scanning
- Time-based one-time password (TOTP)
- TLS-secured communication
- HMAC-SHA256 message authentication
- Multi-gate entry synchronisation
- Automated functional and security testing

---

## Technologies Used

| Technology | Application |
| --- | --- |
| C | Operating system algorithms and resource management |
| Python | Secure ticketing and network programming |
| OpenSSL | TLS communication |
| Ed25519 | Digital signatures |
| SHA-256 | Cryptographic hashing |
| HMAC | Message authentication |
| TOTP | Time-based authentication |
| OpenCV | QR code scanning |
| Socket Programming | Client-server communication |
| GCC | C compilation |

## Running the project

### Activity 1: C Implementation

**Requirements:**

- GCC
- OpenSSL Development Libraries

**Compile:**

```bash
gcc -std=c11 -Wall -Wextra bankersalgo.c -o bankersalgo -lssl -lcrypto
```

**Run the local resource management interfaces:**

```bash
./bankersalgo
```

## Activity 2: Python Implementation

**Install the required dependencies:**

```bash
pip install cryptography "qrcode[pil]" opencv-python
```

**Run the application:**

```bash
python summer_ball_gate.py
```

The application includes 16 built-in tests covering system functionality and security mechanisms.

---

## Documentation

The accompanying coursework report provides further information regarding system architecture, implementation decisions, security mechanisms, testing and collaborative development. 

---

## Learning Outcomes

Through this project, I developed practical experience in:

- Operating system resource management
- Deadlock avoidance algorithms
- Secure network programming
- Applied cryptography
- Authentication and data integrity
- Software testing and validation
- Collaborative software development
- Technical documentation

This repository is intended to demonstrate academic development and practical technical skills. The implementations are educational prototypes rather than production-ready security systems.
