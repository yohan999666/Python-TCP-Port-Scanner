# Python TCP Port Scanner

## Overview
A simple Python-based network port scanner that uses **Nmap** to identify the status of ports on a target IP address.

The script allows users to specify an IP address and a range of ports to scan, then displays the results directly in the terminal.

## Features
- IP address input and basic format validation.
- Customizable port range.
- TCP port scanning.
- Port status detection (open, closed, or other reported states).
- Terminal-based interface with ASCII art.
- Error handling for ports that cannot be scanned.

## Technologies Used
- **Python 3** – Main programming language.
- **Nmap** – Network scanning engine.
- **Python-nmap** – Python library for interacting with Nmap.
- **Regular Expressions** – Input validation.

## Requirements
- Linux (Kali Linux recommended).
- Python 3.
- Nmap.
- Python-nmap library.

## Installation

Install the required dependencies:

```bash
sudo apt update
sudo apt install nmap python3-pip
pip install python-nmap
```

## Usage

Run the script:

```bash
python3 port_scanning3.py
```

Enter the target IP address when prompted:

```text
Please enter the ip address that you want to scan:
```

Enter the desired port range:

```text
Enter port range: 20-100
```

The script will scan the specified TCP ports and display their reported status.

## Example Output

```text
Port 20 is closed
Port 21 is open
Port 22 is open
Port 23 is closed
```

## Learning Objectives
This project demonstrates:
- Basic network reconnaissance.
- TCP port scanning fundamentals.
- Using Nmap through Python.
- Python modules and exception handling.
- User input validation.

## Disclaimer
This tool is intended for educational purposes and authorized network testing only.

Only scan systems and networks you own or have explicit permission to test.
