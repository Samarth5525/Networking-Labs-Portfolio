# Lab 02 – Static NAT

## Objective
Configure Static Network Address Translation (NAT) in Cisco Packet Tracer to allow access to an internal server through its translated public IP address.

## Network Topology
- 2 Routers
- 2 Switches
- 3 PCs
- 1 Server

## NAT Configuration
| Description | IP Address |
|---|---|
| Inside Local (Server) | 10.10.10.2 |
| Inside Global (Translated) | 30.30.30.1 |
| Router2 LAN | 10.10.10.0 |
| Router2 Serial | 30.30.30.1 |

## Verification
- Static NAT translation verified.
- HTTP access through translated IP verified.
- Ping connectivity verified.
- NAT translations checked using `show ip nat translations`.

## Files
- `Static-NAT.pkt` – Packet Tracer project
- `topology.png` – Network topology
- `verification.png` – NAT verification screenshot
