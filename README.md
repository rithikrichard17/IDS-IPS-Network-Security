# IDS-IPS-Network-Security

MSc Applied Cyber Security – IDS Evasion and Countermeasure Evaluation using Suricata.

**Author:** Rithik Richard  
**Student ID:** A00083532  
**Institution:** Technological University Dublin  
**Module:** MACSH6011 – Network Security

## Project Overview

This project evaluates Suricata 6.0.4 in a controlled three-VM laboratory environment, investigating intrusion detection, inline prevention, traffic reconstruction and signature-based countermeasures.

## Experimental Techniques

- IP fragmentation and reassembly
- Timing sensitivity using benign workloads
- Application protocol detection anomalies
- TCP segmentation and extended stream inspection
- Application-aware signature countermeasure validation

## Key Results

| Experiment | Observed result |
|---|---|
| IPS repeatability | 3 successful trials |
| ICMP blocking | 30/30 requests blocked |
| Legitimate FTP connectivity | 3/3 successful |
| Legitimate HTTP connectivity | 3/3 successful |
| Offline IP fragmentation | 12 fragments, 6 reassembled datagrams |
| Benign FTP workload | 50 connections, 2 alert events |
| Extended TCP stream | 140 packets, 102,400-byte response |
| Signature countermeasure | One additional content alert |

## Evidence Repository

| Archive | Description |
|---|---|
| gateway-evidence.tar.gz | Gateway configuration and detection logs |
| kali-evidence.tar.gz | Client-side experimental evidence |
| victim-evidence.tar.gz | Target service logs |
| final-project-evidence.tar.gz | Packet captures and offline experiments |
| comparison-evidence.tar.gz | Before-and-after signature evaluation |
| rithik-gateway-final.tar.gz | Repeatability drop logs and IPS configuration |
| rithik-kali-final.tar.gz | Three repeatability trials and connectivity results |

## Limitations

The experiments demonstrate selective IPS enforcement, traffic reconstruction and improved signature coverage under controlled laboratory conditions. They do not establish comprehensive evasion resistance or production-wide detection accuracy.

## Ethical Scope

All experiments were conducted within an isolated, authorised virtual laboratory for academic purposes.
