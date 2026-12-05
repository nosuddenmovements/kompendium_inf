---
title: DHCP
aliases: dhcpv4
tags:
  - ipv4
  - level/beginner
  - networking
draft: false
---
# DHCP
---
DHCP (*Dynamic Host Configuration Protocol*) to protokół komunikacyjny [[Modele odniesienia|warstwy aplikacji]] przypisujący hostom adresy sieciowe oraz inne dane konfiguracyjne karty sieciowej. Eliminuje to potrzebę manualnego przydzielania adresów IP w sieci, które są niezbędne do komunikacji w sieci. Wyróżniamy dwie wersje serwerów: DHCPv4 (RFC2131 [^1]) dla [[IPv4|adresów IPv4]] (następca [[BOOTP]]) oraz DHCPv6 dla [[IPv6|adresacji IPv6]] (RFC3315[^2])
# Porty
---
DHCP używa [[UDP|protokołu UDP]]. Wszystkie pakiety wysyłane przez klienta mają port źródłowy 68 i port docelowy 67. Pakiety wysyłane przez serwer mają port źródłowy 67 i port docelowy 68. W przypadku DHCPv6 dla adresów [[IPv6]] klient nasłuchuje na 546, a serwer na 547.

# Przydzielanie adresów IP
---
DHCP wspiera trzy mechanizmy przydzielania adresów IP:
- **Automatyczne** — serwer DHCP permanentnie przydziela adres IP
- **Dynamiczne** — adres IP jest przydzielony na określony czas (*lease time*), jako jedyna z metod pozwala na automatyczne użycie adresu ponownie gdy jest on zwolniony przez klienta
- **Manualnie** — administrator ręcznie przydziela adres IP, DHCP w takim wypadku tylko przekazuje przydzielony adres do hosta/klienta. Polega na przypisaniu adresu IP do [[adres_MAC|adresu MAC]] hosta. 
# Komunikaty DHCP
---

| Nazwa        | Opis                                                                                                                                                                                                                                                      |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DHCPDISCOVER | Klient wysyła zapytanie rozgłoszeniowe [[broadcast]], aby zlokalizować serwer DHCP                                                                                                                                                                        |
| DHCPOFFER    | Serwer do klienta, odpowiedź na wiadomość DHCPDISCOVER. Serwer wysyła parametry konfiguracyjne.                                                                                                                                                           |
| DHCPREQUEST  | Wiadomość klienta w przypadku: (a) żądania zaoferowanych parametrów z jednego serwera co sugeruje odrzucenie parametrów od innych, (b) potwierdzenia wcześniej przypisanych parametrów po np. restarcie klienta, (c) przedłużenia czasu dzierżawy adresu. |
| DHCPACK      | Serwer do klienta, potwierdzenie dzierżawy adresu i innych parametrów.                                                                                                                                                                                    |
| DHCPNAK      | Serwer do klienta, w przypadku gdy adres którego żąda klient nie może zostać mu przydzielony.                                                                                                                                                             |
| DHCPDECLINE  | Klient do serwera, gdy klient uzna, że parametry przydzielone przez serwer są nieprawidłowe.                                                                                                                                                              |
| DHCPRELEASE  | Klient do serwera, odrzuca adres IP i anuluje dzierżawę adresu i innych parametrów.                                                                                                                                                                       |
| DHCPINFORM   | Klient do serwera, żądanie pozyskania tylko innych parametrów, gdy klient ma przydzielony adres.                                                                                                                                                          |
# Proces komunikacji z DHCP
---
```mermaid
sequenceDiagram
    Klient->>Serwer DHCP: Client Broadcast DISCOVER
    Serwer DHCP-->>Klient: Serwer Unicast OFFER
    Klient->>Serwer DHCP: Client Broadcast REQUEST
    Serwer DHCP-->>Klient: Serwer Unicast ACKNOWLEDGEMENT
```
# Automatic Private IP Addressing - APIPA
---
Automatic Private IP Addressing (APIPA) to mechanizm, który umożliwia hostowi na automatyczne przypisanie sobie adresu IP, gdy serwer DHCP jest niedostępny lub nie istnieje w danej sieci. Gdy w ustawieniach protokołu [[TCP/IP]] karty sieciowej wybrano opcję *Uzyskaj adres IP automatycznie*, APIPA przydziela adres [[IPv4]] automatycznie z puli 169.254.1.0–169.254.254.255 z domyślną maską 255.255.0.0 (lub /16).
# Zagrożenia DHCP
---
## Rogue DHCP server
Polega na podłączeniu do sieci posiadającej już serwer DHCP kolejnego serwera. Skutkuje to konfliktami adresów IP oraz przekierowywaniem ruchu przez niewłaściwe urządzenia.

## DHCP Spoofing
Intruz uruchamia w sieci posiadającej już serwer DHCP własny serwer, który odpowiada na żądania klientów szybciej niż legalny serwer. Umożliwia to atakującemu przechwycenie ruchu w sieci. Atak typu Man-In-The-Middle.

## DHCP Starvation 
Atakujący wysyła zapytania z fałszywych adresów MAC dopóki pula adresów IP serwera się nie wyczerpie. Spowoduje to brak możliwości przydzielenia adresów nowym legalnym użykownikom. 
# Sources DHCP
---
Dynamic Host Configuration Protocol
	https://pl.wikipedia.org/wiki/Dynamic_Host_Configuration_protocol
	https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol
Automatic Private IP Addressing
	https://pl.wikipedia.org/wiki/Automatic_Private_IP_Addressing
[^1]: RFC2131 https://www.rfc-editor.org/info/rfc3315

[^2]: RFC3315 https://dx.doi.org/10.17487%2FRFC3315
