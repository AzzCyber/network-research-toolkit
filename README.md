<div align="center">
  <img src="azzcyber-research-banner.png" width="100%">
</div>

<div align="center">
  <img src="assets/azzcyber-research-banner.png" alt="AzzCyber Network Research Toolkit — Internet Background Radiation, Honeypots and Cyber Threat Intelligence" width="100%" />

  ![Research](https://img.shields.io/badge/RESEARCH-IBR%20%7C%20HONEYPOTS-8848C9?style=for-the-badge)
  ![Focus](https://img.shields.io/badge/FOCUS-NETWORK%20TELEMETRY-5B21B6?style=for-the-badge)
  ![Status](https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-A855F7?style=for-the-badge)
</div>

## Overview

A collection of scripts, tools and methodologies developed for the analysis of **Internet Background Radiation (IBR)**, honeypot telemetry and Cyber Threat Intelligence (CTI).

Initially developed to support my bachelor's thesis, this repository will evolve into a reusable toolkit for future network telescope and honeypot research.

The goal is to make large-scale network traffic analysis efficient, transparent and reproducible.

## Current research

My bachelor's research compares network telescope data from **Brazil and South Africa**, with a CTI enrichment layer to examine similarities and differences in unsolicited network traffic.

Research objectives include:

- Investigating temporal changes in observed malware-family indicators.
- Comparing source IPs and observable network behaviours across sensors.
- Identifying recurring sources and time-based behavioural patterns.
- Correlating observations with contextual threat intelligence.

## Research toolkit scope

| Domain | Analysis focus |
| :--- | :--- |
| **PCAP processing** | Capture merging, filtering, timestamp standardisation and dataset validation |
| **Traffic analysis** | Protocol distributions, ports, packet counts and traffic characteristics |
| **IP analysis** | Source IP frequency, unique addresses and recurring visitors |
| **Temporal analysis** | Activity over time, regularity and cross-sensor comparisons |
| **CTI enrichment** | Contextualisation of network observations with threat intelligence |
| **Honeypot research** | Future analysis of captured interactions, attack patterns and telemetry |
| **Visualisation** | Reproducible charts and comparative research outputs |

## Technology

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![tcpdump](https://img.shields.io/badge/tcpdump-703AB0?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)

## Research workflow

```mermaid
flowchart TD
    A[Network telescope / honeypot telemetry] --> B[Preprocess and validate]
    B --> C[Extract network features]
    C --> D[Temporal and behavioural analysis]
    C --> E[CTI enrichment]
    D --> F[Comparative analysis]
    E --> F
    F --> G[Visualisation and research findings]
```

## Project status

Active development. The repository will grow as the bachelor's research progresses and will serve as a foundation for future IBR and honeypot projects.

Documentation, dependencies and usage examples will be added alongside the tools.

## Research ethics

Intended for defensive security research and authorised datasets. Sensitive capture data, credentials and API keys should not be committed to this repository. Findings should distinguish observed behaviour from intelligence-derived attribution and acknowledge collection and enrichment limitations.

---

<div align="center">
  <sub>Maintained by <a href="https://github.com/AzzCyber">AzzCyber</a> · Capture. Analyse. Correlate.</sub>
</div>
