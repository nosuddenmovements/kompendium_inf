---
title: DHCP
aliases: dhcpv4
tags:
  - ipv4
  - level/beginner
  - networking
draft: false
---
DHCP (*Dynamic Host Configuration Protocol*) to protokół [[Modele odniesienia|warstwy aplikacji]], który automatycznie przydziela hostom adres IP oraz pozostałe ustawienia sieciowe: maskę, bramę domyślną i serwery DNS. Dzięki niemu nie trzeba konfigurować każdego urządzenia ręcznie, a adresy w sieci nie powtarzają się.
 
Istnieją dwie wersje protokołu: **DHCPv4** dla adresów [[IPv4]] (RFC 2131, następca starszego protokołu BOOTP) oraz **DHCPv6** dla adresów [[IPv6]] (RFC 8415). Ta notatka opisuje DHCPv4. 

 >[!info] Konfigurację serwera w Linuksie opisano w [[Serwer DHCP]].

## Porty
---
DHCP działa na protokole UDP (zobacz [[Porty TCP i UDP]]):
 
| Wersja  | Serwer | Klient |
| ------- | ------ | ------ |
| DHCPv4  | 67     | 68     |
| DHCPv6  | 547    | 546    |
 
Klient wysyła wiadomości z portu 68 na port 67 serwera, a serwer odpowiada z portu 67 na port 68 klienta.
 
## Sposoby przydzielania adresów
---
 
| Sposób          | Działanie                                                                       |
| --------------- | ------------------------------------------------------------------------------- |
| **dynamiczny**  | adres z puli jest wypożyczany na określony czas (**dzierżawa**, *lease*), po którym może trafić do innego hosta - sposób najczęściej stosowany |
| **automatyczny** | adres z puli jest przydzielany na stałe                                        |
| **ręczny** (rezerwacja) | administrator przypisuje konkretny adres do [[adres_MAC\|adresu MAC]] hosta, a serwer zawsze wydaje mu ten adres - stosowany dla drukarek i serwerów |
 
## Komunikaty DHCP
---
 
| Komunikat      | Kierunek          | Znaczenie                                                                      |
| -------------- | ----------------- | ------------------------------------------------------------------------------ |
| `DHCPDISCOVER` | klient → wszyscy  | wyszukanie serwera DHCP                                                        |
| `DHCPOFFER`    | serwer → klient   | propozycja adresu i ustawień                                                   |
| `DHCPREQUEST`  | klient → serwer   | prośba o zaoferowany adres; także potwierdzenie adresu po restarcie klienta i przedłużenie dzierżawy |
| `DHCPACK`      | serwer → klient   | potwierdzenie - klient może używać adresu                                      |
| `DHCPNAK`      | serwer → klient   | odmowa - adres, o który prosi klient, nie może zostać przydzielony (np. klient przeniesiony do innej sieci) |
| `DHCPDECLINE`  | klient → serwer   | odrzucenie adresu, który okazał się zajęty przez inne urządzenie               |
| `DHCPRELEASE`  | klient → serwer   | zwolnienie adresu przed końcem dzierżawy                                       |
| `DHCPINFORM`   | klient → serwer   | prośba o same ustawienia (np. DNS) przez klienta, który ma już adres           |
 
## Uzyskiwanie adresu - DORA
---
Klient uzyskuje adres w czterech krokach, od których pierwszych liter proces nazywa się **DORA**:
 
```mermaid
sequenceDiagram
    participant K as Klient
    participant S as Serwer DHCP
    K->>S: 1. DHCPDISCOVER (rozgłoszenie)
    Note left of K: nadawca 0.0.0.0, odbiorca 255.255.255.255
    S->>K: 2. DHCPOFFER (adres 192.168.100.101)
    K->>S: 3. DHCPREQUEST (rozgłoszenie)
    S->>K: 4. DHCPACK
    Note left of K: klient ustawia adres 192.168.100.101
```
 
1. **Discover** - klient nie ma jeszcze adresu ani nie zna serwera, dlatego wysyła rozgłoszenie z adresu `0.0.0.0` na adres `255.255.255.255`. Otrzymują je wszystkie urządzenia w sieci lokalnej.
2. **Offer** - serwer rezerwuje wolny adres z puli i proponuje go klientowi wraz z pozostałymi ustawieniami.
3. **Request** - klient prosi o zaoferowany adres. Wysyła prośbę **rozgłoszeniowo**, aby inne serwery DHCP, które też złożyły ofertę, wiedziały, że ich propozycja została odrzucona.
4. **Acknowledge** - serwer potwierdza przydział. Klient może jeszcze sprawdzić (przez [[ARP_RARP|ARP]]), czy adres nie jest już używany - jeśli jest, wysyła `DHCPDECLINE`.
 
### Odnawianie dzierżawy
 
| Moment            | Działanie klienta                                                                    |
| ----------------- | ------------------------------------------------------------------------------------ |
| 50% czasu dzierżawy (T1) | wysyła `DHCPREQUEST` bezpośrednio do serwera, który przydzielił adres - zwykle otrzymuje `DHCPACK` i dzierżawa liczy się od nowa |
| 87,5% czasu (T2)  | jeśli serwer nie odpowiedział - wysyła `DHCPREQUEST` rozgłoszeniowo, do dowolnego serwera |
| koniec dzierżawy  | przestaje używać adresu i zaczyna od nowa od `DHCPDISCOVER`                          |
 
## Opcje DHCP
---
Oprócz adresu serwer przekazuje klientowi **opcje** - ponumerowane ustawienia (RFC 2132). Najczęściej używane:
 
| Nr    | Opcja                         | Przykład                     |
| ----- | ----------------------------- | ---------------------------- |
| 1     | maska podsieci                | 255.255.255.0                |
| 3     | brama domyślna (*router*)     | 192.168.100.1                |
| 6     | serwery DNS                   | 192.168.100.1, 8.8.8.8       |
| 15    | nazwa domeny                  | example.com                  |
| 51    | czas dzierżawy                | 86400 (sekund = 1 doba)      |
| 66, 67 | serwer TFTP i plik startowy  | uruchamianie komputerów i telefonów IP przez sieć (PXE) |
 
## DHCP Relay
---
Komunikaty `DHCPDISCOVER` są rozgłoszeniami, a [[Routing|routery]] nie przekazują rozgłoszeń do innych sieci. Bez dodatkowej konfiguracji serwer DHCP obsługuje więc tylko sieć, w której sam się znajduje.
 
Gdy jeden serwer ma obsługiwać kilka sieci (np. kilka VLAN-ów), na routerze każdej z nich włącza się **agenta przekazującego** (*DHCP relay agent*). Router odbiera rozgłoszenie klienta i przesyła je jako zwykły pakiet (unicast) do serwera DHCP, dopisując adres swojego interfejsu w sieci klienta. Na tej podstawie serwer wybiera pulę adresów właściwą dla tej sieci.
 
```
interface GigabitEthernet0/1
 ip helper-address 192.168.100.1     ! Cisco: przekazywanie zapytań DHCP do serwera 192.168.100.1
```
 
## APIPA
---
**APIPA** (*Automatic Private IP Addressing*) to mechanizm, dzięki któremu host ustawiony na automatyczne uzyskiwanie adresu nadaje go sobie sam, gdy nie otrzyma odpowiedzi od serwera DHCP. Adres jest losowany z zakresu **169.254.1.0 - 169.254.254.255** z maską 255.255.0.0 (/16), a host sprawdza przez ARP, czy nikt go nie używa.
 
Adres APIPA pozwala komunikować się tylko z innymi hostami APIPA w tej samej sieci lokalnej - bez bramy i DNS nie ma dostępu do Internetu. Adres `169.254.x.x` na komputerze jest więc sygnałem problemu z serwerem DHCP lub połączeniem z nim (zobacz [[IPv4#Adresy specjalne]]).
 
## Zagrożenia i ochrona
---
 
| Zagrożenie                    | Na czym polega                                                                    |
| ----------------------------- | --------------------------------------------------------------------------------- |
| **nieautoryzowany serwer DHCP** (*rogue DHCP*) | w sieci pojawia się drugi serwer DHCP - przypadkiem (np. domowy router podłączony do sieci firmowej) albo celowo. Klienci otrzymują błędne adresy lub - w przypadku ataku - bramę i serwer DNS wskazane przez atakującego, który może przechwytywać ich ruch (atak *Man-in-the-Middle*, nazywany też *DHCP spoofing*) |
| **wyczerpanie puli** (*DHCP starvation*) | atakujący wysyła masę zapytań z fałszywych adresów MAC, aż serwer wyda wszystkie adresy - nowi klienci nie otrzymują adresu. Często poprzedza uruchomienie fałszywego serwera |
 
Ochrona na przełącznikach:
- **DHCP snooping** - porty przełącznika dzieli się na zaufane (prowadzące do prawdziwego serwera DHCP) i niezaufane. Odpowiedzi serwera DHCP (`DHCPOFFER`, `DHCPACK`) z portów niezaufanych są odrzucane.
- **Port security** - ograniczenie liczby adresów MAC na porcie utrudnia wyczerpanie puli.
 
## Częste pomyłki
---
- **Serwer DHCP z adresem dynamicznym** - serwer musi mieć adres statyczny, bo sam nie może uzyskać go od siebie.
- **Pula obejmująca adresy statyczne** - adresy przypisane ręcznie (brama, serwery, drukarki) trzeba wyłączyć z puli, inaczej serwer wyda je innym hostom i powstanie konflikt adresów.
- **Oczekiwanie, że serwer obsłuży inną sieć** - bez DHCP relay serwer nie otrzyma zapytań zza routera.
- **DHCP w warstwie sieciowej** - choć przydziela adresy IP, DHCP jest protokołem warstwy aplikacji działającym na UDP.
 
## Zobacz też
---
- [[Serwer DHCP]] - konfiguracja isc-dhcp-server w Linuksie
- [[IPv4]] - adresy, maski, adresy specjalne
- [[DNS]] - druga podstawowa usługa sieci lokalnej
- [[VLAN]] - sieci, które obsługuje się przez DHCP relay
 
## Źródła
---
- https://pl.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol
- https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol
- https://pl.wikipedia.org/wiki/Automatic_Private_IP_Addressing
- RFC 2131 - Dynamic Host Configuration Protocol: https://www.rfc-editor.org/rfc/rfc2131
- RFC 2132 - DHCP Options: https://www.rfc-editor.org/rfc/rfc2132
- RFC 3927 - Dynamic Configuration of IPv4 Link-Local Addresses (APIPA): https://www.rfc-editor.org/rfc/rfc3927
- RFC 8415 - DHCPv6: https://www.rfc-editor.org/rfc/rfc8415
