# OSINT Information Gathering Project

## Overview

This project demonstrates practical Open-Source Intelligence (OSINT) and information gathering techniques using Maltego Community Edition and Shodan.

The work was conducted as part of cybersecurity training and focuses on domain reconnaissance, DNS information discovery, and analysis of internet-exposed device search results.

## Tools Used

- Maltego Community Edition
- Shodan

## Project Tasks

### 1. Domain Reconnaissance Using Maltego

Target domain: `itsecgames.com`

The investigation focused on identifying publicly available domain-related information and mapping relationships between discovered entities.

Key findings included:

- DNS name servers:
  - `ns53.domaincontrol.com`
  - `ns54.domaincontrol.com`
- DNS contact entity displayed in the graph.
- Resolved IP address for `www.itsecgames.com`: `81.82.245.81`
- Domain-related DNS entities and subdomains.

### 2. Internet-Exposed Device Search Using Shodan

Search query:

```text
product:"Hikvision IP Camera" country:SY
```

The search was used to explore Shodan's device discovery capabilities and examine publicly indexed results matching the specified product and country filters.

Results displayed in the captured report: **667**.

This number represents the results displayed in the captured search and does not establish the number of unique or currently active devices.

## Documentation

[Download the OSINT Information Gathering Report (PDF)](information_gathering_osint_results.pdf)

## Repository Structure

```text
osint-information-gathering/
├── README.md
└── information_gathering_osint_results.pdf
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding OSINT methodologies.
- Using Maltego to visualize domain relationships.
- Exploring DNS records and name server information.
- Using Shodan search filters.
- Interpreting publicly indexed internet-facing device information.
- Documenting reconnaissance findings in a structured technical report.

## Ethical Considerations

This project focuses on information gathering and passive reconnaissance for educational purposes.

No unauthorized access, exploitation, or attempts to interact with discovered devices were performed as part of the documented tasks.

## Author

Abdullah Yahya Al-Lahham

Cybersecurity Trainee | Informatics Engineering Student
