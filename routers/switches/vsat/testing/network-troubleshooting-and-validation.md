# Enterprise WAN Troubleshooting and Validation

## 1. Project Information

- Client: Nigerian Civil Aviation Authority (NCAA)
- Company: Heritage Worldwide Synergy Ltd
- Role: Lead Network Engineer
- Original Project: 2023
- Portfolio Documentation: 2026
- Platform: Cisco 2911 ISR
- WAN: VSAT
- VPN: Site-to-Site IPsec
- Locations: 6

## 2. Troubleshooting Methodology

The following structured methodology is recommended
for diagnosing enterprise network connectivity issues:

1. Identify the reported problem.
2. Establish the scope of the failure.
3. Verify physical connectivity.
4. Verify Layer 2 connectivity.
5. Verify IP addressing and routing.
6. Verify WAN connectivity.
7. Verify IKE and IPsec negotiation.
8. Verify application connectivity.
9. Implement appropriate corrective actions.
10. Retest and document the outcome.

## 3. Physical Layer Troubleshooting

Verify:

- Router and switch power supply.
- Ethernet cable connectivity.
- Interface link indicators.
- VSAT modem connectivity.
- Satellite terminal status.
- Interface errors and packet drops.

Cisco verification commands:

```text
show ip interface brief
show interfaces
show interfaces counters errors
```

The last command is intended for compatible Cisco switches.

## 4. LAN Connectivity Troubleshooting

Verify:

- Correct VLAN assignment.
- Switch port operational status.
- Workstation IP address.
- Subnet mask.
- Default gateway.
- MAC address learning.
- Port security restrictions.

Cisco switch commands:

```text
show vlan brief
show interfaces status
show mac address-table
show spanning-tree
show port-security
```

## 5. Routing Troubleshooting

Verify the connected networks and default route.

```text
show ip route
show ip interface brief
show arp
```

Confirm that the router has a valid route towards
the remote VPN peer.

## 6. WAN Connectivity Testing

From a regional router, test the Lagos WAN address.

```text
ping 203.0.113.10
traceroute 203.0.113.10
```

These tests require a simulated WAN environment.

ICMP filtering may prevent ping responses even when
the VPN peer is otherwise reachable.

## 7. IKE Phase 1 Troubleshooting

```text
show crypto isakmp policy
show crypto isakmp sa
show crypto session
```

Investigate:

- Incorrect VPN peer address.
- Pre-shared key mismatch.
- Encryption algorithm mismatch.
- Authentication algorithm mismatch.
- Diffie-Hellman group mismatch.
- UDP port 500 or 4500 restrictions.
- WAN connectivity failure.

For the legacy IKEv1 reference configuration,
QM_IDLE is a commonly observed established IKE state.

This state alone does not prove successful application
connectivity.

## 8. IPsec Phase 2 Troubleshooting

```text
show crypto ipsec sa
show crypto map
show access-lists
```

Investigate:

- Incorrect VPN traffic selectors.
- Transform-set mismatch.
- PFS configuration mismatch.
- Incorrect local or remote subnet.
- Crypto map interface assignment.
- ESP or NAT traversal restrictions.

Verify that encapsulation and decapsulation counters
increase when protected traffic is generated.

## 9. Regional VPN Connectivity Tests

| Location | Source Gateway | Destination |
|---|---|---|
| Abuja | 192.168.20.1 | 192.168.10.1 |
| Kano | 192.168.30.1 | 192.168.10.1 |
| Kaduna | 192.168.40.1 | 192.168.10.1 |
| Enugu | 192.168.50.1 | 192.168.10.1 |
| Port Harcourt | 192.168.60.1 | 192.168.10.1 |

Example from Abuja:

```text
ping 192.168.10.1 source 192.168.20.1
```

Example from Lagos:

```text
ping 192.168.20.1 source 192.168.10.1
```

Repeat the tests for each regional office.

## 10. Common Faults and Corrective Actions

| Fault | Possible Cause | Corrective Action |
|---|---|---|
| Interface down | Cable or hardware issue | Check physical connectivity |
| LAN unavailable | Incorrect VLAN | Verify switch port assignment |
| Gateway unreachable | Incorrect IP settings | Review addressing |
| WAN unavailable | VSAT link failure | Check modem and provider status |
| IKE negotiation fails | Policy or PSK mismatch | Compare peer configurations |
| IPsec tunnel fails | Transform-set mismatch | Verify IPsec parameters |
| Tunnel up but no traffic | Incorrect VPN ACL | Review traffic selectors |
| One-way communication | Routing or policy mismatch | Check both endpoints |
| Slow application | Satellite latency or congestion | Measure WAN performance |
| Large packets fail | MTU or fragmentation | Validate path MTU |
| SSH unavailable | ACL or authentication issue | Review management configuration |

## 11. VSAT Performance Validation

Measure and record:

- Round-trip latency.
- Packet loss.
- Available bandwidth.
- Interface utilisation.
- VPN tunnel stability.
- Application response time.
- Satellite signal quality.
- Path MTU.

Performance acceptance thresholds should be based on
provider service agreements and application requirements.

## 12. Application Connectivity Validation

The primary business objective is secure access to
the customised financial application.

Validation should include:

- Application server reachability.
- Application service port availability.
- User authentication.
- Successful application login.
- Transaction processing using authorised test data.
- Application response time.
- Connectivity from all five regional offices.

The original application port numbers and confidential
server details are not included in this repository.

## 13. Validation Test Register

| Test ID | Test Description | Expected Result | Status |
|---|---|---|---|
| T01 | Router interface verification | Interfaces operational | Pending |
| T02 | LAN switch verification | Correct VLAN and port status | Pending |
| T03 | Local gateway connectivity | Gateway reachable | Pending |
| T04 | VSAT WAN connectivity | Remote peer reachable | Pending |
| T05 | Abuja IPsec VPN | Bidirectional protected traffic | Pending |
| T06 | Kano IPsec VPN | Bidirectional protected traffic | Pending |
| T07 | Kaduna IPsec VPN | Bidirectional protected traffic | Pending |
| T08 | Enugu IPsec VPN | Bidirectional protected traffic | Pending |
| T09 | Port Harcourt IPsec VPN | Bidirectional protected traffic | Pending |
| T10 | IPsec packet counters | Counters increase | Pending |
| T11 | Application connectivity | Authorised application access | Pending |
| T12 | SSH management access | Authorised access only | Pending |
| T13 | Path MTU validation | Suitable packet size identified | Pending |
| T14 | WAN performance | Agreed thresholds satisfied | Pending |
| T15 | VPN recovery | Connectivity restored after controlled interruption | Pending |

## 14. Change Management and Recovery

Before implementing configuration changes:

- Obtain appropriate authorisation.
- Record the existing configuration.
- Create a secure configuration backup.
- Establish a maintenance window.
- Define a rollback procedure.
- Verify connectivity after the change.
- Document the results.

Do not clear active VPN security associations or
restart production equipment without authorisation.

## 15. Documentation Disclaimer

This troubleshooting guide accompanies reconstructed
reference configurations based on the original 2023
commercial engineering project.

The validation register describes proposed laboratory
tests and does not represent completed test results.

No confidential production configurations, credentials
or historical performance measurements are included.

## Author

Rotiba Oluwafemi David

Lead Network Engineer

Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development

Ulster University, United Kingdom
