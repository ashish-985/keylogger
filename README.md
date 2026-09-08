# Keylogger — Defensive Security Lab

A Python-based keyboard event logging project built for **cybersecurity education, defensive research, and authorised laboratory environments**.

## Overview

This project demonstrates how keyboard input monitoring works at a technical level. It is designed to help security learners understand the privacy and security risks associated with keylogging software and explore defensive controls.

> **Authorisation notice:** Use this project only on systems you own or on systems where you have explicit permission to perform security testing.

## Current Implementation

- Python-based keyboard event listener using `pynput`
- Local text-file logging
- Designed for controlled lab demonstrations
- Simple structure suitable for cybersecurity experimentation

## Security Scope

This repository intentionally avoids offensive or covert capabilities such as:

- Credential exfiltration
- Persistence mechanisms
- Covert deployment
- Evasion techniques
- Remote command-and-control

The focus is on understanding the behaviour of input-monitoring software from a **defensive security perspective**.

## Requirements

- Python 3.9+

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Learning Objectives

By working with this project, you can learn about:

- Keyboard hooks and event listeners
- Privacy risks associated with keylogging malware
- Secure handling of locally generated security telemetry
- Detection opportunities for suspicious input-monitoring behaviour
- Defensive security controls and monitoring concepts

## Future Improvements

- Structured JSON event logging
- Configurable laboratory sessions
- Log rotation
- Automated tests
- Detection-oriented telemetry
- MITRE ATT&CK technique mapping
- Improved documentation and defensive analysis examples

## Disclaimer

This project is intended strictly for educational and authorised security-testing purposes. Do not use it to monitor another person's device or collect credentials without explicit permission.
