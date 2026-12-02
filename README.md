# Enterprise Cisco IPsec VPN Infrastructure over VSAT

![Cisco](https://img.shields.io/badge/Cisco-2911_ISR-blue)
![Networking](https://img.shields.io/badge/Networking-Enterprise-green)
![VPN](https://img.shields.io/badge/VPN-IPsec-orange)
![WAN](https://img.shields.io/badge/WAN-VSAT-purple)
![Project](https://img.shields.io/badge/Original_Project-2023-blue)
![Documentation](https://img.shields.io/badge/Documentation-2026-lightgrey)

## 1. Project Overview

This repository documents a real-world enterprise WAN infrastructure project designed and implemented for the Nigerian Civil Aviation Authority (NCAA) through Heritage Worldwide Synergy Ltd.

The project involved connecting six geographically distributed offices using Cisco 2911 Integrated Services Routers, site-to-site IPsec VPN technology and VSAT internet connectivity.

The primary business objective was to enable secure communication between regional offices and headquarters in Lagos, supporting access to customised financial software.

## 2. Project Information

| Parameter | Details |
|---|---|
| Client | Nigerian Civil Aviation Authority (NCAA) |
| Implementation Company | Heritage Worldwide Synergy Ltd |
| Engineering Role | Lead Network Engineer |
| Original Project Year | 2023 |
| Portfolio Documentation | 2026 |
| Headquarters | Lagos, Nigeria |
| Total Locations | 6 |
| Router Platform | Cisco 2911 ISR |
| VPN Technology | Site-to-Site IPsec |
| WAN Technology | VSAT |
| Business Application | Customised Financial Software |

## 3. Project Objectives

- Establish secure connectivity across six locations.
- Enable centralised access to business applications.
- Protect inter-office communications using IPsec encryption.
- Integrate Cisco routing infrastructure with VSAT connectivity.
- Support geographically distributed business operations.
- Provide a manageable enterprise WAN architecture.

## 4. Network Locations

| Site | Location | Role |
|---|---|---|
| SITE-01 | Lagos | Headquarters |
| SITE-02 | Abuja | Regional Office |
| SITE-03 | Kano | Regional Office |
| SITE-04 | Kaduna | Regional Office |
| SITE-05 | Enugu | Regional Office |
| SITE-06 | Port Harcourt | Regional Office |

## 5. Reference Network Architecture

The following diagram represents a reconstructed hub-and-spoke architecture for portfolio and educational purposes.

```mermaid
flowchart TD
    APP["Customised Financial Software"]
    LAN["Lagos Headquarters LAN"]
    HQ["Cisco 2911 ISR - Lagos"]
    WAN(("VSAT Internet"))

    APP --- LAN
    LAN --- HQ
    HQ --- WAN

    WAN <-->|IPsec VPN| ABJ["Cisco 2911 - Abuja"]
    WAN <-->|IPsec VPN| KAN["Cisco 2911 - Kano"]
    WAN <-->|IPsec VPN| KAD["Cisco 2911 - Kaduna"]
    WAN <-->|IPsec VPN| ENU["Cisco 2911 - Enugu"]
    WAN <-->|IPsec VPN| PHC["Cisco 2911 - Port Harcourt"]

    ABJ --- A["Abuja Office LAN"]
    KAN --- B["Kano Office LAN"]
    KAD --- C["Kaduna Office LAN"]
    ENU --- D["Enugu Office LAN"]
    PHC --- E["Port Harcourt Office LAN"]
```

## 6. Reference IP Addressing Scheme

The following IP addresses are illustrative and do not represent the original production network.

| Location | LAN Subnet | Default Gateway |
|---|---|---|
| Lagos | 192.168.10.0/24 | 192.168.10.1 |
| Abuja | 192.168.20.0/24 | 192.168.20.1 |
| Kano | 192.168.30.0/24 | 192.168.30.1 |
| Kaduna | 192.168.40.0/24 | 192.168.40.1 |
| Enugu | 192.168.50.0/24 | 192.168.50.1 |
| Port Harcourt | 192.168.60.0/24 | 192.168.60.1 |

## 7. Technologies and Engineering Concepts

- Cisco Integrated Services Routers
- Cisco IOS
- Site-to-Site IPsec VPN
- VSAT Satellite Connectivity
- Enterprise WAN Architecture
- IPv4 Addressing and Subnetting
- IP Routing
- Network Access Control
- Network Troubleshooting
- Enterprise Application Connectivity

## 8. Engineering Responsibilities

As Lead Network Engineer at Heritage Worldwide Synergy Ltd, my responsibilities included:

- Enterprise WAN infrastructure design.
- Cisco router deployment and configuration.
- IPsec VPN implementation.
- Integration of VSAT WAN connectivity.
- Establishment of inter-office network connectivity.
- Integration of network infrastructure with business application requirements.

## 9. VSAT Engineering Considerations

Satellite-based WAN infrastructure presents several technical considerations:

- High network latency.
- Bandwidth limitations.
- Packet loss and retransmissions.
- IPsec encapsulation overhead.
- Maximum Transmission Unit (MTU).
- TCP Maximum Segment Size (MSS).
- Application response times.
- VPN tunnel stability.

These considerations will be explored in the reference configurations and troubleshooting documentation.

## 10. Network Security

The reconstructed security design will cover:

- Encrypted site-to-site communications.
- VPN peer authentication.
- Restricted network management access.
- Access Control Lists.
- Secure administrative access.
- Protection of internal network resources.

No production credentials, encryption keys or confidential network configurations are included.

## 11. Repository Structure

```text
ncaa-cisco-vsat-vpn-infrastructure/
|
|-- README.md
|-- LICENSE
|
|-- routers/
|   |-- cisco-2911-router-configuration.cfg
|
|-- switches/
|   |-- cisco-lan-switch-template.cfg
|
|-- vsat/
|   |-- vsat-connectivity-and-optimisation.md
|
|-- testing/
    |-- network-troubleshooting-and-validation.md
```

### Technical Documentation

| Component | Configuration and Documentation |
|---|---|
| Cisco 2911 Routers and IPsec VPN | [Router Configuration](routers/cisco-2911-router-configuration.cfg) |
| LAN Switching | [Switch Configuration](switches/cisco-lan-switch-template.cfg) |
| VSAT Connectivity | [VSAT Technical Documentation](vsat/vsat-connectivity-and-optimisation.md) |
| Troubleshooting and Validation | [Network Troubleshooting Guide](testing/network-troubleshooting-and-validation.md) |


## 12. Portfolio Development Status

- [x] Repository creation
- [x] Professional project documentation
- [x] Reference network architecture
- [x] Reference IP addressing scheme
- [x] Consolidated Cisco 2911 router configuration
- [x] Headquarters IPsec VPN configuration
- [x] Regional IPsec VPN configuration template
- [x] Standardised Cisco LAN switch configuration
- [x] VSAT connectivity and optimisation documentation
- [x] Network troubleshooting and validation guide
- [x] Modern infrastructure recommendations
- [ ] Laboratory validation of reconstructed configurations

### Project Status

Original commercial engineering project: 2023.

Technical portfolio documentation: 2026.

Reference configuration documentation: Complete.

Laboratory validation: Pending.

## 13. Modern Infrastructure Recommendations

The Cisco 2911 ISR is a legacy router platform.

A modern implementation could evaluate:

- Cisco Catalyst 8000 Edge Platforms.
- IKEv2-based IPsec VPN.
- Software-Defined WAN (SD-WAN).
- Centralised network monitoring.
- Multiple WAN connections for resilience.
- Modern encryption and authentication standards.

These recommendations represent potential improvements rather than technologies confirmed in the original deployment.

## 14. Project Disclaimer

This portfolio is based on professional engineering experience from a commercial infrastructure project undertaken in 2023.

The technical diagrams, IP addressing schemes and configuration examples developed in 2026 are reconstructed reference materials for professional demonstration and educational purposes.

They are not copies of confidential production configurations.

Reference configurations require laboratory validation before deployment.

This repository is an independent professional portfolio and does not represent an official NCAA publication.

## 15. Author

**Rotiba Oluwafemi David**

Lead Network Engineer

Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development

Ulster University, United Kingdom

### Professional Interests

- Enterprise Network Engineering
- Network Infrastructure
- Network Security
- Telecommunications
- Cloud Infrastructure
- SD-WAN
- Cybersecurity

## License

Original reference materials in this repository are provided under the MIT License.
