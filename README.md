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
