# Cybersecurity_projects
# PCAP Analysis and Visualization

## Overview

This project analyzes network traffic captured in **PCAP files** and provides visual insights into:

- Top IP addresses (source and destination)
- Top MAC addresses
- Top ports and their relationships (source vs destination)
- DNS query domains
- Network communication graph (IP connections)

It is built with **Python**, using libraries like `Scapy`, `Matplotlib`, `NetworkX`, and `Collections`.

---

## Features

1. **IP and MAC Analysis**
   - Counts the most active source and destination IPs.
   - Counts top MAC addresses in the capture.

2. **Port Analysis**
   - Lists top TCP and UDP ports.
   - Visualizes source vs destination port relationships using scatter plots or heatmaps.

3. **DNS Analysis**
   - Extracts queried domain names from DNS packets.
   - Lists the top queried domains.

4. **Network Graph**
   - Creates a network graph showing communication between top IPs.
   - Uses `NetworkX` for visualization.

5. **Customizable Visualization**
   - Bar charts, scatter plots, and heatmaps for easy interpretation.
   - Adjustable top N items for IPs, MACs, ports, and domains.

---

## Requirements

Python 3.x and the following libraries:

```bash
pip install scapy matplotlib networkx

Usage

Place your PCAP file in the project directory.

Update the pcap_file path in main.py (or your main script):

pcap_file = "D:\\Cybersecurity\\automation\\file_0.pcap"


Run the script:

python main.py


The script will generate a 4-panel figure with:

Top IP addresses

Top MAC addresses

Top ports

Top DNS domains

Optional: Include source vs destination port scatter or heatmap.

File Structure
PCAP-Analysis/
│
├─ main.py              # Main analysis script
├─ README.md            # Project documentation
├─ requirements.txt     # Python dependencies
├─ sample.pcap          # Example PCAP file (optional)
└─ output/              # Folder for generated plots (optional)

How it Works

Packet Parsing:
Uses Scapy to read packets from a PCAP file.

Data Extraction:

Source/destination IPs and MACs

TCP/UDP ports

DNS query domains

Data Processing:

Counts occurrences using collections.Counter.

Sorts and filters top N items for visualization.

Visualization:

Bar charts for counts.

Scatter plots or heatmaps for port relationships.

Network graph using NetworkX to visualize IP communications.

Example


This is an example of the generated 4-panel figure.

Future Improvements

Add time-based analysis (packets per minute/hour).

Support multiple PCAP files in batch.

Export results to CSV or Excel.

Interactive dashboard with Plotly or Dash.

Author

Ahmed Abdulla
Email: ahmedabdullamourad@gmail.com
LinkedIn: [https://www.linkedin.com/in/ahmed-abdulla-mourad/]


