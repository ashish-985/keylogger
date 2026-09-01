# Keylogger — Defensive Security Lab

A Python-based keyboard event logging project built for cybersecurity learning and controlled laboratory environments.

## Purpose

This project demonstrates how keyboard input monitoring works at a technical level so that defenders can study the security and privacy risks associated with keylogging software.

**Use only on systems you own or have explicit permission to test.**

## Current Implementation

- Python-based keyboard event listener using `pynput`
- Local text-file logging
- Intended for controlled security research and demonstrations

## Security Notes

This repository is intentionally focused on authorised laboratory use. It does not include credential exfiltration, persistence, covert deployment, or evasion functionality.

## Requirements

Python 3.9+

Install dependencies:

```bash
pip install -r requirements.txt
```

## Learning Objectives

- Understand keyboard-hook/event-listener concepts
- Examine the risks posed by keylogging malware
- Practise secure handling of locally generated security telemetry
- Build detection and defensive controls around suspicious input-monitoring behaviour

## Future Improvements

- Structured JSON event logging
- Configurable lab sessions
- Log rotation
- Automated tests
- Detection-oriented telemetry
- MITRE ATT&CK technique mapping

## Disclaimer

For educational and authorised security-testing purposes only. Do not use this software to monitor another person's device or collect credentials without explicit permission.
