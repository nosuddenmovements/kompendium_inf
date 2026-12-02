```
**Teleinformatyka
├── Podstawy
│   ├── Definicja i zakres
│   ├── Historia
│   │   ├── Telegraf
│   │   ├── Telefonia analogowa
│   │   ├── Sieci cyfrowe
│   │   ├── ISDN
│   │   └── Internet
│   ├── Kamienie milowe
│   └── Pojęcia podstawowe
│       ├── Sygnały
│       ├── Transmisja
│       ├── Kodowanie
│       └── Modulacja
│
├── Modele odniesienia
│   ├── Model OSI
│   │   ├── Warstwa 1 – Fizyczna
│   │   │   ├── Media transmisyjne
│   │   │   ├── Standardy sygnałów
│   │   │   └── Interfejsy (RJ45, SFP, SFP+, QSFP)
│   │   ├── Warstwa 2 – Łącza danych
│   │   │   ├── Kontrola błędów (CRC, parity)
│   │   │   ├── Kontrola przepływu
│   │   │   ├── HDLC
│   │   │   ├── Ethernet MAC
│   │   │   └── VLAN
│   │   ├── Warstwa 3 – Sieciowa
│   │   │   ├── IP
│   │   │   ├── Routowanie
│   │   │   └── Fragmentacja
│   │   ├── Warstwa 4 – Transportowa
│   │   │   ├── TCP
│   │   │   ├── UDP
│   │   │   └── SCTP
│   │   ├── Warstwa 5 – Sesji
│   │   ├── Warstwa 6 – Prezentacji
│   │   └── Warstwa 7 – Aplikacji
│   ├── Model TCP/IP
│   │   ├── Warstwa dostępu do sieci
│   │   ├── Warstwa internetowa (IP, ICMP, ARP)
│   │   ├── Warstwa transportowa (TCP/UDP/SCTP)
│   │   └── Warstwa aplikacji
│   └── OSI vs TCP/IP
│
├── Urządzenia sieciowe
│   ├── Routery
│   │   ├── Routowanie statyczne
│   │   ├── Routowanie dynamiczne
│   │   │   ├── RIP
│   │   │   ├── OSPF
│   │   │   │   ├── Architektura
│   │   │   │   │   ├── Routery ABR / ASBR / IR
│   │   │   │   │   ├── Area 0 Backbone
│   │   │   │   │   └── Area Types (Stub, Totally Stub, NSSA)
│   │   │   │   ├── Pakiety OSPF
│   │   │   │   │   ├── Hello
│   │   │   │   │   ├── DBD
│   │   │   │   │   ├── LSR
│   │   │   │   │   ├── LSU
│   │   │   │   │   └── LSAck
│   │   │   │   ├── Typy LSA (1–7)
│   │   │   │   └── SPF / Algorytm Dijkstry
│   │   │   ├── IS-IS
│   │   │   └── BGP
│   │   │       ├── AS / ASN
│   │   │       ├── Peering (eBGP/iBGP)
│   │   │       ├── Route Reflector
│   │   │       ├── Path Attributes
│   │   │       └── Communities
│   │   ├── NAT / PAT
│   │   ├── ACL
│   │   ├── QoS
│   │   ├── VRF
│   │   └── Redundancja
│   │       ├── HSRP
│   │       ├── VRRP
│   │       └── GLBP
│   │
│   ├── Switche
│   │   ├── Switch L2
│   │   │   ├── Tabela MAC
│   │   │   ├── VLAN
│   │   │   ├── STP
│   │   │   │   ├── STP
│   │   │   │   ├── RSTP
│   │   │   │   └── MSTP
│   │   │   └── EtherChannel / LACP
│   │   ├── Switch L3
│   │   │   ├── Routing Inter-VLAN
│   │   │   ├── OSPF / EIGRP (jeśli dostępne)
│   │   │   └── ACL / QoS
│   │   └── Protokoły pomocnicze
│   │       ├── CDP
│   │       ├── LLDP
│   │       └── VTP
│   │
│   ├── Access Point
│   │   ├── Tryby pracy (AP/Client/Repeater)
│   │   ├── Roaming
│   │   ├── Bezpieczeństwo Wi-Fi
│   │   └── Kanały / szerokości / DFS
│   │
│   ├── Firewalle
│   │   ├── Stateful Firewall
│   │   ├── NGFW
│   │   ├── IDS/IPS
│   │   └── WAF
│   │
│   ├── Load Balancery
│   │   ├── L4
│   │   ├── L7
│   │   └── Health Checks
│   │
│   ├── Modemy (DSL / DOCSIS / światłowodowe)
│   └── Mosty / Bramki / Huby
│
├── Protokoły sieciowe
│   ├── Warstwa 1
│   │   ├── RS-232
│   │   ├── SONET/SDH
│   │   └── Ethernet PHY
│   ├── Warstwa 2
│   │   ├── Ethernet
│   │   │   ├── 802.3
│   │   │   ├── Fast/Gigabit/10G Ethernet
│   │   │   └── CSMA/CD
│   │   ├── PPP (LCP/NCP/PAP/CHAP)
│   │   ├── Frame Relay
│   │   └── ATM (opcjonalnie)
│   ├── Warstwa 3
│   │   ├── IPv4
│   │   ├── IPv6
│   │   ├── ICMP
│   │   ├── ARP / RARP
│   │   └── Multicast (IGMP/MLD)
│   ├── Warstwa 4
│   │   ├── TCP
│   │   │   ├── 3-way handshake
│   │   │   ├── Congestion Control (Tahoe, Reno, CUBIC)
│   │   │   ├── Okna przesuwne
│   │   │   ├── Retransmisje
│   │   │   └── MSS / MTU
│   │   ├── UDP
│   │   └── SCTP
│   └── Warstwa 7
│       ├── HTTP/HTTPS
│       ├── FTP/SFTP
│       ├── DNS
│       ├── SMTP
│       ├── SNMP
│       ├── DHCP
│       ├── NTP
│       ├── SIP/RTP
│       └── SSH/Telnet
│
├── Transmisja danych
│   ├── Media
│   │   ├── Przewodowe
│   │   │   ├── Miedziane (UTP/STP)
│   │   │   ├── Coax
│   │   │   └── Światłowody (SM/MM)
│   │   └── Bezprzewodowe
│   ├── Multipleksacja (FDM/TDM/WDM/CDMA)
│   ├── Modulacje (QAM/PSK/OFDM)
│   ├── Kodowanie błędów
│   └── Kompresja danych
│
├── Typy sieci
│   ├── LAN
│   ├── MAN
│   ├── WAN
│   ├── Wi-Fi / WLAN
│   ├── Mobilne (2G–5G)
│   ├── IoT
│   ├── Sieci sensorowe
│   └── Sieci przemysłowe
│
├── Sieci bezprzewodowe
│   ├── Podstawy technologii bezprzewodowych
│   │   ├── Propagacja fal radiowych
│   │   │   ├── Tłumienie
│   │   │   ├── Dyfrakcja
│   │   │   ├── Odbicia / Multipath
│   │   │   ├── Crosstalk
│   │   │   └── Interferencje
│   │   ├── Pasma częstotliwości
│   │   │   ├── 2.4 GHz
│   │   │   ├── 5 GHz
│   │   │   ├── 6 GHz (Wi-Fi 6E)
│   │   │   ├── 60 GHz
│   │   │   └── Licencjonowane / nielicencjonowane
│   │   ├── Regulacje prawne (ETSI/FCC)
│   │   └── Parametry radiowe (RSSI/SNR/EIRP/Tx/Rx)
│   │
│   ├── Wi-Fi (IEEE 802.11)
│   │   ├── Standardy (a/b/g/n/ac/ax/be/ad/ay)
│   │   ├── Kanały i szerokości
│   │   │   ├── 20/40/80/160 MHz
│   │   │   ├── DFS
│   │   │   ├── Planowanie kanałów
│   │   │   └── CCI/ACI
│   │   ├── Modulacje i technologie
│   │   │   ├── OFDM
│   │   │   ├── QAM (64/256/1024)
│   │   │   ├── MU-MIMO
│   │   │   ├── Beamforming
│   │   │   ├── TWT
│   │   │   └── OFDMA
│   │   ├── Tryby pracy
│   │   │   ├── AP
│   │   │   ├── Client
│   │   │   ├── Repeater / Mesh
│   │   │   ├── Bridge / WDS
│   │   │   └── Hotspot
│   │   ├── Architektura
│   │   │   ├── Standalone AP
│   │   │   ├── Controller-based
│   │   │   ├── Cloud-managed
│   │   │   └── CAPWAP
│   │   ├── Roaming
│   │   │   ├── 802.11r
│   │   │   ├── 802.11k
│   │   │   ├── 802.11v
│   │   │   └── PMK caching / OKC
│   │   ├── Bezpieczeństwo Wi-Fi
│   │   │   ├── WEP
│   │   │   ├── WPA/WPA2
│   │   │   ├── WPA3/SAE
│   │   │   ├── Enterprise 802.1X
│   │   │   │   ├── EAP-TLS
│   │   │   │   ├── PEAP
│   │   │   │   └── TTLS
│   │   │   ├── Captive Portal
│   │   │   └── WIPS/WIDS
│   │   ├── Analiza Wi-Fi
│   │   │   ├── Site Survey
│   │   │   ├── Heatmapy
│   │   │   ├── Analiza spektrum RF
│   │   │   ├── Packet capture
│   │   │   └── Narzędzia (Ekahau/AirMagnet/Acrylic)
│   │   └── Typowe problemy
│   │       ├── Hidden node
│   │       ├── Sticky clients
│   │       ├── CCI
│   │       ├── ACI
│   │       └── Zbyt duża moc nadajników
│   │
│   ├── Bluetooth
│   │   ├── Classic
│   │   ├── BLE
│   │   ├── Profile
│   │   ├── Piconet / Scatternet
│   │   └── IoT
│   │
│   ├── NFC
│   │   ├── Tryby (Reader/P2P/Card)
│   │   ├── Bezpieczeństwo
│   │   └── Płatności
│   │
│   ├── ZigBee
│   │   ├── Topologie
│   │   ├── 802.15.4
│   │   ├── Pasmo 2.4 GHz
│   │   └── IoT/automatyka
│   │
│   ├── LoRaWAN
│   │   ├── Modulacja LoRa
│   │   ├── Klasy A/B/C
│   │   ├── Gateway
│   │   ├── Serwer sieciowy
│   │   └── Telemetria / Smart City
│   │
│   └── Sieci komórkowe
│       ├── 2G (GSM/EDGE)
│       ├── 3G (UMTS/HSPA)
│       ├── 4G (LTE)
│       ├── 5G (NR – SA/NSA)
│       ├── IMS / VoLTE / VoNR
│       └── Network slicing / mmWave
│
├── Bezpieczeństwo sieciowe
│   ├── Zagrożenia
│   ├── Mechanizmy obrony
│   ├── Szyfrowanie
│   ├── PKI / certyfikaty
│   ├── Autentykacja
│   └── Bezpieczeństwo Wi-Fi
│
├── Zarządzanie sieciami
│   ├── SNMP
│   ├── NetFlow / sFlow
│   ├── Monitoring (Zabbix/Nagios/Prometheus)
│   ├── Analiza ruchu (Wireshark/tcpdump)
│   ├── QoS
│   └── SDN / NFV
│
├── Technologie zaawansowane
│   ├── Chmura
│   ├── Sieci overlay
│   ├── SD-WAN
│   ├── AI/ML
│   ├── Big Data
│   └── Blockchain
│
├── Sieci optyczne
│   ├── SONET/SDH
│   ├── WDM (CWDM/DWDM)
│   ├── Amplifikatory
│   └── GPON
│
├── Sieci satelitarne
│   ├── LEO/MEO/GEO
│   ├── VSAT
│   └── Opóźnienia / QoS
│
└── Telekomunikacja i integracja systemów
    ├── ISDN / B-ISDN
    ├── VoIP
    ├── Unified Communications
    ├── WebRTC
    └── Integracje
**
```