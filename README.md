# Python Keylogger 

A lightweight keylogger written in Python for the "Introduction to Computer Security" course. This project demonstrates how keystroke capture and automated data exfiltration over SMTP work at a basic level.

> **Disclaimer:** This project is created **strictly for educational purposes** as part of a computer security course. Do not run or deploy this script on any device or network without explicit authorization from the owner. Unauthorized use of keyloggers is illegal and unethical.

---

## Features

- **Real-time Keystroke Capture:** Uses `pynput` to listen for keyboard events in the background.
- **Readable Key Formatting:** Converts space and enter presses into whitespace/newlines and records other special keys by their system names.
- **Periodic Email Reporting:** Uses `threading.Timer` to send captured logs every 15 seconds.
- **TLS-Encrypted SMTP:** Sends logs via Gmail's SMTP server (`smtp.gmail.com:587`) secured with `STARTTLS` and UTF-8 encoding.

---

## Prerequisites

- Python 3.10
- `pynput` library
- A Gmail account with an **App Password** enabled (standard account passwords are not accepted by Google SMTP when 2-Step Verification is active)
