# Cryptonite Taskphase — CTF Writeups

This repository serves as a log of my security writeups, exploit scripts, and conceptual breakdowns developed during my **Cryptonite Taskphase** at MIT Manipal. 

It documents my methodology and solutions for various Capture The Flag (CTF) competitions across critical cybersecurity domains, with a primary focus on Cryptography, Reverse Engineering, and Binary Exploitation.

--

The challenges are categorized by their respective CTF events and target areas:

* **`/picoCTF`** — Foundational security exercises covering general skills, cryptography basics, and web exploitation frameworks.
* **`/niteCTF2025`** — Intermediate to advanced challenges hosted by Cryptonite, covering intricate cryptographic puzzles and reverse engineering.
* **`/TrustCTF2025` & `/v11CTF2025`** — Comprehensive event logs targeting algorithmic vulnerabilities, script automation, and deep protocol analysis.
* **`/Challs` & `/STPfin`** — Core taskphase assignments, milestone proofs, and localized sandbox challenge scripting.

---

## 🧠 Core Competencies Developed

Through analyzing and cracking these challenges, I focused heavily on:
1. **Mathematical Cryptography:** Dissecting implementations of public-key systems (RSA parameters, factorizations), stream ciphers, and custom mathematical properties.
2. **Scripting & Automation:** Utilizing **Python 3** alongside libraries like `pwntools`, `pycryptodome`, and native bitwise math to design automated remote socket connection interactions and automated solvers.

---

## 🛠️ Tooling & Sandbox Environment

All scripts and solutions were compiled, audited, and deployed within a native environments utilizing standard tools:
* **Scripting Language:** Python 3.x
* **Cryptography Core:** PyCryptodome, SageMath
* **Exploitation Toolkit:** Pwntools, Netcat (`nc`), Wireshark
