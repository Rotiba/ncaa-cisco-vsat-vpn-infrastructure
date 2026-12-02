# VSAT WAN Connectivity and Performance Optimisation

## 1. Project Information

- Client: Nigerian Civil Aviation Authority (NCAA)
- Implementation Company: Heritage Worldwide Synergy Ltd
- Role: Lead Network Engineer
- Original Project Year: 2023
- Portfolio Documentation: 2026
- Router Platform: Cisco 2911 ISR
- WAN Technology: VSAT
- VPN Technology: Site-to-Site IPsec
- Total Locations: 6

## 2. Overview

The original project utilised VSAT connectivity and Cisco
2911 routers to establish secure communication between
six geographically distributed offices.

The network supported access to customised financial
software through an IPsec VPN infrastructure.

## 3. Reference VSAT Architecture

```mermaid
flowchart LR
    A["Regional Office LAN"]
    B["Cisco 2911 ISR"]
    C["VSAT Modem"]
    D["Satellite Terminal"]
    E(("Satellite"))
    F["Provider Ground Station"]
    G["WAN Network"]
    H["Lagos HQ VPN Router"]
    I["Financial Application"]

    A --- B
    B --- C
    C --- D
    D <--> E
    E <--> F
    F --- G
    G --- H
    H --- I
```

## 4. VSAT Infrastructure Components

| Component | Function |
|---|---|
| Satellite Dish | Transmits and receives satellite signals |
| BUC | Converts and amplifies outgoing radio signals |
| LNB | Receives and converts incoming satellite signals |
| VSAT Modem | Processes satellite communication traffic |
| Cisco 2911 ISR | Routing and IPsec VPN termination |
| LAN Switch | Local network connectivity |
| Application Server | Centralised business application |

The component list represents a typical VSAT architecture.
Specific historical equipment models are not documented.

## 5. Satellite WAN Challenges

Satellite-based connectivity can introduce:

- High round-trip latency.
- Limited available bandwidth.
- Packet loss.
- Weather-related signal degradation.
- Network congestion.
- IPsec encapsulation overhead.
- Application response delays.
- Packet fragmentation.

Geostationary satellite connections commonly experience
round-trip latency of approximately 500 to 700 milliseconds,
although actual performance depends on the provider,
satellite system and network conditions.

## 6. MTU and MSS Optimisation

Maximum Transmission Unit (MTU) determines the maximum
IP packet size supported by an interface or network path.

Maximum Segment Size (MSS) determines the maximum TCP
payload size advertised during TCP connection establishment.

IPsec encapsulation introduces additional packet overhead.

An illustrative Cisco IOS configuration is:

```text
interface GigabitEthernet0/1
 ip tcp adjust-mss 1360
```

The MSS value of 1360 is a reference starting point.
The appropriate value must be determined through actual
path MTU testing and encapsulation requirements.

## 7. IPsec VPN Connectivity Requirements

Depending on the VPN configuration and provider network,
the following protocols may require connectivity:

| Protocol | Port or Number | Purpose |
|---|---|---|
| IKE | UDP 500 | VPN negotiation |
| NAT Traversal | UDP 4500 | IPsec through NAT |
| ESP | IP Protocol 50 | Encrypted IPsec traffic |

The VSAT provider must support the required VPN traffic.

Carrier-grade NAT, restrictive firewall policies and
unreachable VPN peer addresses can prevent tunnel
establishment.

## 8. WAN Performance Monitoring

Recommended monitoring parameters include:

- Round-trip latency.
- Packet loss percentage.
- Interface utilisation.
- Available bandwidth.
- Interface errors.
- VPN tunnel availability.
- IPsec packet counters.
- Application response times.
- Satellite signal quality.

## 9. Cisco IOS Verification Commands

```text
show ip interface brief
show interfaces GigabitEthernet0/0
show ip route
show crypto isakmp sa
show crypto ipsec sa
show crypto session
show logging
```

## 10. Connectivity Testing

Example WAN connectivity test:

```text
ping 203.0.113.10
```

Example VPN connectivity test from Lagos:

```text
ping 192.168.20.1 source 192.168.10.1
```

Example route investigation:

```text
traceroute 203.0.113.20
```

Use extended ping with the Don't Fragment option to
investigate the supported path MTU.

All addresses are illustrative laboratory addresses.

## 11. Troubleshooting Methodology

| Problem | Possible Cause | Investigation |
|---|---|---|
| WAN unavailable | Modem or satellite link failure | Check modem and WAN interface |
| High latency | Satellite propagation or congestion | Measure RTT and utilisation |
| VPN unavailable | IKE policy or peer mismatch | Check IKE security associations |
| Tunnel established but no traffic | Incorrect traffic selectors | Check ACLs and IPsec counters |
| Slow application | Latency or bandwidth limitations | Test application response |
| Large packets fail | MTU or fragmentation issues | Perform path MTU testing |
| Intermittent connectivity | Signal degradation | Check modem signal statistics |
| One-way traffic | Routing or policy mismatch | Review routes and VPN selectors |

## 12. Performance Optimisation Recommendations

- Validate available bandwidth.
- Monitor WAN latency and packet loss.
- Implement appropriate TCP MSS adjustment.
- Evaluate application traffic prioritisation.
- Monitor IPsec tunnel stability.
- Review satellite provider service availability.
- Consider alternative WAN connectivity for resilience.
- Evaluate modern IKEv2 VPN platforms.

These recommendations are not claims of features
implemented during the original project.

## 13. Documentation Disclaimer

This document is based on the original 2023 engineering
project and general VSAT networking principles.

The architecture, configuration examples and troubleshooting
procedures are reconstructed reference materials.

No historical performance measurements, confidential
provider information or production credentials are included.

Laboratory validation remains pending.

## Author

Rotiba Oluwafemi David

Lead Network Engineer

Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development

Ulster University, United Kingdom
