00_Podstawy_i_Diagnostyka

Idealny punkt startowy dla kogoś zielonego. Tutaj ląduje język sieciowy i podstawowe narzędzia.

    00.01 Wstęp do teleinformatyki i pojęcia bazowe.md (Sygnał, transmisja, analog vs cyfra)

    00.02 Modele odniesienia – OSI vs TCP-IP.md (Porównanie modeli, ogólne omówienie warstw)

    00.03 Narzędzia CLI i diagnostyka sieci.md (Ping, tracert, pathping, tcpdump, podstawowe komendy Windows/Linux)

    00.04 Licencjonowanie i standardy prawne.md (Wspomniane licencje, ETSI/FCC)

01_Warstwa_Fizyczna_i_Sygnały

Wszystko, co można dotknąć, oraz fizyczna magia stojąca za przesyłaniem bitów.

    01.01 Media miedziane i standardy Ethernet.md (Kategorie kabli miedzianych, UTP/STP, standardy 802.3)

    01.02 Media optyczne i sieci światłowodowe.md (Światłowody jednomodowe SM, wielomodowe MM, standardy SFP/QSFP, GPON/PON)

    01.03 Kodowanie, modulacja i multipleksacja.md (Kody liniowe, modulacje QAM/PSK, multipleksacja FDM/TDM/WDM/CDMA)

02_Sieci_Lokalne_LAN_i_Warstwa_2

Jak komputery rozmawiają w tej samej sieci nakkablowej.

    02.01 Adresacja MAC i protokół Ethernet L2.md (Budowa ramki, działanie CSMA/CD)

    02.02 Przełączniki L2 i Tabela MAC.md (Jak działa switch L2, flooding, aging)

    02.03 Wirtualne sieci lokalne (VLAN).md (Koncepcja VLAN, tagowanie 802.1Q, protokół VTP, Inter-VLAN routing)

    02.04 Redundancja pętli – protokoły STP.md (STP, RSTP, MSTP)

    02.05 Agregacja linków (EtherChannel).md (LACP, PAgP, Port bonding, LAG)

03_Protokoły_IP_i_Adresowanie_L3

Serce internetu. Temat rzeka, który dla początkującego musi być rozbity na mniejsze porcje.

    03.01 Protokół IPv4 i Klasy adresów.md (Budowa nagłówka, adresy prywatne/publiczne)

    03.02 Podział sieci na podsieci (Subnetting).md (Projektowanie sieci, FLSM, VLSM, notacja CIDR)

    03.03 Protokół IPv6.md (Budowa nagłówka, typy adresów, przejście z IPv4)

    03.04 Protokoły pomocnicze L3 (ARP i ICMP).md (Działanie ARP, RARP, komunikaty ICMP)

    03.05 Translacja adresów (NAT i PAT).md (Static NAT, Dynamic NAT, PAT / Masquerade)

04_Routing_i_Sieci_WAN

Jak pakiety trafiają na drugi koniec świata. Tu łączymy routery i protokoły.

    04.01 Teoria routingu i routing statyczny.md (Tablica routingu, zasada najdłuższego dopasowania)

    04.02 Routing dynamiczny IGP (RIP, EIGRP, IS-IS).md (Wektor odległości vs stan łącza – podstawy)

    04.03 Protokół OSPF w szczegółach.md (Architektura, Area 0, Typy routerów ABR/ASBR, Typy LSA, Algorytm Dijkstry)

    04.04 Protokół BGP i sieci EGP.md (AS/ASN, peering eBGP/iBGP, Route Reflector, Path Attributes)

    04.05 Dziedzictwo telekomunikacyjne (PSTN, POTS, ISDN).md (Starsze technologie i integracja głosowa)

    04.06 Sieci szkieletowe WAN i MPLS.md (SDH/PDH, ATM, Frame Relay, HDLC, PPP, mechanizm MPLS)

05_Warstwa_Transportowa_i_Połączenia

Kontrola nad przepływem danych i aplikacjami.

    05.01 Protokoły transportu – TCP vs UDP vs SCTP.md (Połączeniowość vs bezpołączeniowość, porównanie)

    05.02 Protokół TCP w szczegółach.md (3-way handshake, okna przesuwne, mechanizmy Congestion Control: Tahoe, Reno, CUBIC)

    05.03 Porty aplikacji i Sockets.md (Czym jest socket, koncepcja IP:Port)

06_Usługi_Sieciowe_i_Aplikacje_L7

To, co użytkownik końcowy widzi i z czego korzysta.

    06.01 Usługa nazw domenowych (DNS).md (Hierarchia, typy rekordów, proces rozwiązywania nazw)

    06.02 Automatyczna konfiguracja (DHCPv4 i DHCPv6).md (Dora/Dora v6, DHCP Relay)

    06.03 Bezpieczny i niebezpieczny transfer (FTP, SFTP, SSH).md (Zasada działania, klucze SSH)

    06.04 Protokoły pocztowe (SMTP, POP3, IMAP).md

    06.05 Uwierzytelnianie i katalogi (LDAP).md

    06.06 Protokoły webowe i zarządzanie (HTTP, HTTPS, SNMP, NTP).md

07_Sieci_Bezprzewodowe_i_Mobilne

Odcinamy kable.

    07.01 Podstawy radiowe i standardy Wi-Fi (802.11).md (Propagacja fal, standardy a/b/g/n/ac/ax/be, kanały, DFS, CCI/ACI)

    07.02 Architektura sieci Wi-Fi i roaming.md (Standalone vs Controller-based, CAPWAP, standardy roamingu 802.11r/k/v)

    07.03 Sieci komórkowe (4G LTE, 5G).md (Architektura, 5G NR SA/NSA, Network Slicing)

    07.04 Protokoły IoT (Bluetooth, ZigBee, LoRaWAN, NFC).md (Topologie, zastosowania w Smart City)

08_Bezpieczeństwo_Sieciowe

Ochrona przed zagrożeniami.

    08.01 Filtrowanie ruchu – ACL i Firewalle.md (Stateful, NGFW, WAF, mechanizm ACL)

    08.02 Bezpieczeństwo L2 i Wi-Fi.md (DAI - Dynamic ARP Inspection, WPA2/WPA3, Enterprise 802.1X z EAP-TLS)

    08.03 Systemy wykrywania intruzów (IDS-IPS).md

    08.04 Szyfrowanie i sieci VPN.md (Kryptografia, IPSec, SSL/TLS VPN)

09_Zarządzanie_i_Zaawansowane_Technologie

Zamykamy całość klamrą administracyjną.

    09.01 Monitorowanie ruchu i QoS.md (NetFlow, sFlow, jakość usług QoS, narzędzia Zabbix/Prometheus)

    09.02 Nowoczesne trendy (SDN, SD-WAN, Cloud).md (Wirtualizacja sieci NFV, sieci nakładkowe overlay)