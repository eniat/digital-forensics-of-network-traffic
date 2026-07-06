# Digital Forensics Plan and Network Traffic Analysis

## Overview

This repository contains a digital forensics investigation report for a simulated incident at the Asherah Nuclear Power Plant.

The main deliverable is the written report. It explains the investigation plan, evidence handling approach, chain of custody considerations, network traffic findings, attack sequence and recommended security improvements.

The packet capture files are included as supporting evidence. They do not need to be executed; they are there so the traffic analysis can be reviewed in Wireshark if required.

## Repository Contents

```text
.
├── Digital Forensics Report .pdf
├── PCAP files/
│   ├── Business Network Capture.pcap
│   └── Engineering Network Capture.pcap
└── README.md
```

## Report

`Digital Forensics Report .pdf` is the primary artefact in this repository.

The report covers:

- investigation objectives;
- forensic team roles;
- required tools and equipment;
- UK legal and regulatory frameworks;
- target systems and evidence sources;
- chain of custody planning;
- USB evidence-handling implications;
- network traffic findings;
- attack sequence reconstruction;
- security recommendations;
- MITRE ATT&CK mapping.

The aim is to show how a forensic investigation can be planned and communicated using both procedural evidence controls and technical network analysis.

## Evidence Files

The repository includes two packet captures:

```text
Business Network Capture.pcap
Engineering Network Capture.pcap
```

These files act as supporting evidence for the report. They can be opened in Wireshark to review the activity discussed in the technical analysis.

They are included because the report findings are based on observed traffic patterns, including reconnaissance, insecure protocol use, suspicious external communication and possible exfiltration activity.

## Investigation Focus

The investigation focuses on whether the network showed signs of compromise and what evidence should be preserved.

The report considers suspicious traffic, unauthorised removable media handling, attacker reconnaissance, credential exposure, insecure protocols, data transfer, exfiltration indicators and evidence integrity.

## Tools Referenced

| Tool / Framework | Purpose |
|---|---|
| Wireshark | Packet capture inspection and protocol analysis |
| MITRE ATT&CK | Mapping observed behaviour to adversary techniques |
| Hashing tools | Evidence integrity validation |
| FTK Imager | Forensic imaging of storage media |
| Volatility | Memory forensics and process analysis |

## Key Findings

The network traffic analysis identified multiple behaviours consistent with adversarial activity.

Observed activity included:

- ICMP, ARP and TCP-SYN scanning;
- communication with an external public IP address;
- suspicious ZIP transfers containing security/offensive tooling;
- FTP transfers exposing data and credentials in plaintext;
- Telnet use for remote access and command execution;
- PowerShell activity linked to document movement;
- possible data staging and exfiltration;
- SSDP, mDNS and NBNS activity supporting discovery or spoofing.

The report treats these as indicators requiring further investigation rather than as isolated events.

## Attack Sequence Summary

The technical analysis reconstructs a possible attack sequence from the packet captures:

1. External communication is established.
2. Tooling is downloaded or transferred.
3. Reconnaissance is performed using network scanning.
4. FTP traffic is used to transfer files and directories.
5. Telnet sessions expose credentials and enable remote interaction.
6. PowerShell commands are used during suspicious activity.
7. Discovery traffic appears through SSDP, mDNS and NBNS.
8. Additional transfers suggest possible staging or exfiltration.

The report includes Wireshark display filters for reviewing the main traffic patterns.

## Forensic Planning

The report sets out how the investigation should be prepared and controlled, including objectives, team roles, evidence sources, volatility ranking, collection steps and chain of custody requirements.

This matters because technical findings are only useful if the evidence can be trusted, reproduced and defended.

## Chain of Custody

A major part of the report is the handling of a discovered USB device.

The report explains that removing the USB without forensic controls could alter or destroy volatile evidence, contaminate the timeline, weaken confidence in findings and reduce evidential value.

The proposed approach includes unique evidence identifiers, access logging, forensic imaging, hashing and controlled storage.

## Recommendations

Priority actions include:

- isolating compromised systems;
- blocking suspicious external traffic;
- checking logs for accessed or transferred data;
- forcing credential resets where exposure is suspected;
- replacing Telnet with secure remote access;
- replacing FTP with SFTP;
- improving monitoring for scanning and exfiltration;
- training staff on cyber incident and evidence handling.

## How to Review

1. Open `Digital Forensics Report .pdf` first.
2. Read the executive summary and recommendations.
3. Review the technical analysis and attack sequence.
4. Open the `.pcap` files in Wireshark only if you want to validate the traffic evidence.
5. Use the display filters listed in the report to inspect the key findings.

## Skills Demonstrated

Digital forensic planning, packet analysis, Wireshark filtering, chain of custody awareness, evidence documentation, incident analysis, MITRE ATT&CK mapping, remediation advice and communication of findings.

## Limitations

This repository is centred on the final report and supporting PCAP evidence. It does not include automated analysis scripts, forensic images, memory dumps or endpoint logs.

Further investigation would require host-based evidence, verified timelines, log correlation and formal evidence acquisition.

## Evidence notice 

The packet capture files and investigation scenario in this repository are synthetic academic materials created for a simulated forensic investigation. They do not contain real customer data, live organisational traffic, personal data, real credentials, or confidential incident evidence. Any credentials, hostnames, organisations, IP addresses, or attack activity shown in the report or packet captures are fictional and used only for analysis and demonstration.

## Usage Notice

This repository is provided for portfolio and review purposes only.

All rights are reserved. No permission is granted to copy, redistribute, submit, or reuse this work, in whole or in part, for academic coursework, assessment, or commercial purposes.

Where this repository relates to university coursework, it is shared only to demonstrate my own technical work and should not be used by other students as a submission or solution.
