---
title: backbone plan
tags:
  - todo
draft: true
---
1. Architektura i topologia

Hierarchia sieci (Access → Aggregation/Metro → Core → Interconnect)
Topologie szkieletowe (mesh, partial mesh, ring, hub-and-spoke)
Projektowanie sieci rdzeniowej (Core Design)
Sieci wielowarstwowe (IP + Optical)
Peering i transit (IXP, IP Transit)

2. Technologie transmisyjne

DWDM / CWDM i systemy optyczne
ROADM (Reconfigurable Optical Add-Drop Multiplexer)
Coherent Optics (100G, 400G, 800G, 1.6T)
EDFA, Raman amplification
FlexGrid / Super-Channel

3. Protokóły routingu i transportu

MPLS i MPLS-TP
Segment Routing (SR-MPLS, SRv6)
BGP (w tym BGP-LU, eBGP, iBGP, Route Reflectors)
IS-IS i OSPF w sieci rdzeniowej
LDP, RSVP-TE
EVPN, VXLAN w kontekście core

4. Sprzęt i platformy

Routery rdzeniowe (Cisco NCS, Juniper PTX, Nokia 7750/7950, Huawei NE9000)
Przełączniki optyczne i transmisyjne
White Box / Disaggregated Routing
Routery z wysoką skalowalnością (high-scale)

5. Skalowalność i wydajność

Skalowanie do setek Tb/s
Load balancing (ECMP, Unequal Cost)
QoS w sieci szkieletowej
Traffic Engineering (RSVP-TE, SR-TE)
Congestion Management

6. Niezawodność i odporność

Mechanizmy ochrony (Fast Reroute, TI-LFA, MPLS FRR)
Redundancja (1+1, 1:N)
Ochrona na poziomie optycznym (OCh, OMS)
High Availability (Non-Stop Routing/Forwarding)
Disaster Recovery i multi-homing

7. Zarządzanie i automatyzacja

SDN (Software Defined Networking) – kontrolery (Cisco, Juniper Northstar, Nokia NSP)
Orchestration i automatyzacja (Ansible, Python, NETCONF/YANG)
Telemetria (gNMI, streaming telemetry)
Network Assurance i Intent-Based Networking
Monitoring (IPFIX, NetFlow, SNMP)

8. Bezpieczeństwo

DDoS protection w rdzeniu
BGP Security (RPKI, BGPsec)
MACsec / IPsec na poziomie core
Segmentacja i izolacja ruchu
Zero Trust w sieci szkieletowej

9. Aspekty operacyjne

Planowanie pojemności (Capacity Planning)
Migration strategii (np. z MPLS na Segment Routing)
Energy efficiency i zielone sieci szkieletowe
Koszty CAPEX/OPEX

10. Trendy i przyszłość

400G/800G/1.6T Ethernet
OpenZR+ i pluggable coherent optics
AI/ML w optymalizacji sieci rdzeniowej
Convergence IP + Optical (IPoDWDM)
5G/6G transport (xHaul – Midhaul/Backhaul)
Quantum-safe cryptography
Satellite + terrestrial backbone integration

11. Inne ważne zagadnienia

Interconnect z chmurami (Cloud On-Ramp)
Multidomain networking
Regulatory and standards (MEF, IETF, ITU-T)
Testowanie i walidacja sieci (Traffic generators, OTDR)**