# Project Security – Firewall, IDS & IPS Simulation

## Description
This project is a simple simulation of a network security system.
It demonstrates how a Firewall, an Intrusion Detection System (IDS),
and an Intrusion Prevention System (IPS) work together to protect a network.

## Components
- Firewall: Filters traffic based on IP address, port, and protocol.
- IDS (Intrusion Detection System): Monitors traffic and detects suspicious behavior.
- IPS (Intrusion Prevention System): Automatically blocks malicious IP addresses.

## Technologies Used
- Python 3

## How It Works
1. Network packets are simulated.
2. The Firewall checks each packet.
3. The IDS analyzes traffic frequency.
4. If an attack is detected, the IPS blocks the source IP.

## Example
- Normal traffic is allowed.
- Repeated requests from the same IP are detected as an attack.
- The attacking IP is blocked automatically.

## How to Run
`bash
python security.py
