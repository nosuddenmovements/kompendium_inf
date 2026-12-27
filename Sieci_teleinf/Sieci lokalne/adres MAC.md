---
title: Adres MAC
aliases:
  - MAC
  - Adres fizyczny
  - EUI-48
  - OUI
tags:
  - level/beginner
draft: false
---
**Adres MAC** (*Media Access Control*) to 48-bitowy identyfikator interfejsu sieciowego, używany w warstwie łącza danych ([[Modele odniesienia|warstwa 2]]). Każda karta sieciowa - przewodowa i bezprzewodowa - ma własny adres MAC, a urządzenia w sieci lokalnej adresują nim ramki [[Ethernet]] i [[WLAN|Wi-Fi]]. Nazywa się go też **adresem fizycznym** lub sprzętowym, a w nomenklaturze IEEE - **EUI-48** (dawniej MAC-48).
 
Adres MAC ma znaczenie tylko **lokalne** - w obrębie jednej sieci (domeny rozgłoszeniowej). Do komunikacji między sieciami służą adresy [[IPv4]] i [[IPv6]].
 
## Zapis
---
Adres MAC ma **6 bajtów** (48 bitów), zapisywanych jako **12 cyfr szesnastkowych**. Spotyka się trzy sposoby zapisu tego samego adresu:
 
| Zapis                 | Gdzie                       |
| --------------------- | --------------------------- |
| `00:1A:2B:3C:4D:5E`   | Linux, macOS, większość dokumentacji |
| `00-1A-2B-3C-4D-5E`   | Windows                     |
| `001a.2b3c.4d5e`      | urządzenia Cisco            |
 
Wielkość liter nie ma znaczenia - `00:1a:2b` i `00:1A:2B` to ten sam adres.

## Budowa
---
Adres dzieli się na dwie połowy:
 
| Część   | Rozmiar | Znaczenie                                                                                       |
| ------- | ------- | ----------------------------------------------------------------------------------------------- |
| **OUI** (*Organizationally Unique Identifier*) | 3 B | identyfikator producenta, przydzielany przez IEEE.         |
| **identyfikator interfejsu** | 3 B | numer nadany przez producenta - unikalny w obrębie jego OUI.                     |
 
Po pierwszych trzech bajtach można więc rozpoznać producenta karty sieciowej - służą do tego wyszukiwarki OUI (np. rejestr IEEE lub wbudowana baza w programie [[Wireshark]]).

![adres MAC|400](https://upload.wikimedia.org/wikipedia/commons/9/94/MAC-48_Address.svg)

*Budowa 48-bitowego adresu MAC: OUI, identyfikator interfejsu oraz bity I/G i U/L w pierwszym bajcie. Inductiveload, CC BY-SA 2.5, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:MAC-48_Address.svg).*`
### Bity specjalne w pierwszym bajcie
 
Dwa najmłodsze bity **pierwszego bajtu** (o wagach 1 i 2, czyli maski `0x01` i `0x02`) mają szczególne znaczenie:
 
| Bit     | Nazwa                           | 0                                       | 1                                          |
| ------- | ------------------------------- | --------------------------------------- | ------------------------------------------ |
| **b0**  | **I/G** (*Individual/Group*)    | adres pojedynczy (**unicast**)          | adres grupowy (**multicast**, broadcast)   |
| **b1**  | **U/L** (*Universal/Local*)     | adres **globalny** - nadany przez producenta | adres **lokalny** - nadany przez administratora lub system |
 
Oba bity widać w **drugiej cyfrze szesnastkowej** adresu:
 
| Druga cyfra         | Rodzaj adresu                              | Przykład             |
| ------------------- | ------------------------------------------ | -------------------- |
| 0, 4, 8, C          | unicast, globalny (fabryczny)              | `00:1A:2B:...`       |
| **2, 6, A, E**      | unicast, **lokalnie administrowany**       | `02:00:00:...`, `DA:...` |
| 1, 3, 5, 7, 9, B, D, F (nieparzysta) | **grupowy** (multicast, w tym broadcast) | `01:00:5E:...`, `FF:FF:...` |

## Rodzaje adresów
---
 
| Rodzaj         | Odbiorca                                  | Przykład                                                          |
| -------------- | ----------------------------------------- | ----------------------------------------------------------------- |
| **unicast**    | jeden interfejs                           | `00:1A:2B:3C:4D:5E`                                               |
| **multicast**  | grupa interfejsów, które się do niej zapisały | `01:00:5E:xx:xx:xx` - multicast IPv4; `33:33:xx:xx:xx:xx` - multicast IPv6; `01:80:C2:00:00:00` - [[STP]] |
| **broadcast**  | **wszystkie** urządzenia w sieci lokalnej | `FF:FF:FF:FF:FF:FF`                                               |
 
Ramkę rozgłoszeniową (broadcast) odbiera każde urządzenie w domenie rozgłoszeniowej - korzystają z niej m.in. [[ARP]] i [[DHCP]]. Router nie przekazuje ramek rozgłoszeniowych do innych sieci.
 
>[!info]- Skąd biorą się adresy multicast
>Adresy grupowe dla [[IPv4]] i [[IPv6]] są wyliczane z adresu IP grupy:
>- **IPv4**: prefiks `01:00:5E` + dolne 23 bity adresu grupy multicast, np. 224.0.0.5 ([[OSPF]]) → `01:00:5E:00:00:05`,
>- **IPv6**: prefiks `33:33` + ostatnie 32 bity adresu, np. ff02::1 → `33:33:00:00:00:01`.
>
>Dzięki temu karta sieciowa może sprzętowo odfiltrować ramki grup, do których nie należy.
 
>[!info]- Zarezerwowane adresy specjalne
>| Adres                         | Zastosowanie                                                                 |
>| ----------------------------- | ---------------------------------------------------------------------------- |
>| `01:80:C2:00:00:00` - `0F`    | zakres zarezerwowany dla protokołów między sąsiednimi urządzeniami - przełączniki **nie przekazują** tych ramek dalej. |
>| `01:80:C2:00:00:00`           | [[STP]] (ramki BPDU).                                                        |
>| `01:80:C2:00:00:02`           | [[LACP]] (tzw. *Slow Protocols*).                                            |
>| `01:80:C2:00:00:0E`           | LLDP ([[LLDP i CDP]]).                                                       |
>| `01:00:0C:CC:CC:CC`           | CDP - protokół wykrywania sąsiadów firmy Cisco.                              |
>| `00:00:5E:00:01:xx`           | wirtualny adres MAC bramy w VRRP ([[FHRP]]); xx - numer grupy.               |
>| `00:00:0C:07:AC:xx`           | wirtualny adres MAC bramy w HSRP ([[FHRP]]).                                 |
>| `00:00:00:00:00:00`           | adres zerowy - np. w zapytaniu [[ARP]] w polu „szukany MAC”, który nie jest jeszcze znany. |

## Adres MAC a adres IP
---
 
|                     | Adres MAC                                   | Adres IP                                            |
| ------------------- | ------------------------------------------- | --------------------------------------------------- |
| Warstwa             | 2 - łącza danych                            | 3 - sieciowa                                        |
| Długość             | 48 bitów                                    | 32 bity (IPv4), 128 bitów (IPv6)                   |
| Nadawany przez      | producenta karty (fabrycznie)               | administratora lub [[DHCP]]                         |
| Zasięg              | jedna sieć lokalna                          | cały Internet (adres publiczny)                     |
| Struktura           | płaska - producent + numer, bez informacji o położeniu | hierarchiczna - część sieci i część hosta |
| Na drodze pakietu   | **zmienia się** na każdym routerze          | **nie zmienia się** (poza [[NAT i PAT\|NAT]])       |
 
Urządzenie, które zna adres IP odbiorcy w swojej sieci, ustala jego adres MAC protokołem [[ARP]] (IPv4) lub NDP ([[IPv6]]). Gdy odbiorca jest w innej sieci, ramka jest adresowana na MAC **bramy domyślnej**.


### Przykład: pakiet przez router
 
```mermaid
flowchart LR
    PC["PC<br>192.168.1.10<br>MAC: AA"] -- segment 1 --> R["Router<br>MAC: B1 | B2"]
    R -- segment 2 --> S["Serwer<br>10.0.0.20<br>MAC: CC"]
```
 
| Segment            | MAC źródłowy | MAC docelowy | IP źródłowy   | IP docelowy |
| ------------------ | ------------ | ------------ | ------------- | ----------- |
| PC → router        | AA (PC)      | B1 (router)  | 192.168.1.10  | 10.0.0.20   |
| router → serwer    | B2 (router)  | CC (serwer)  | 192.168.1.10  | 10.0.0.20   |
 
Adresy IP pozostają te same od nadawcy do odbiorcy, a adresy MAC opisują tylko bieżący „skok” - router zdejmuje ramkę, sprawdza adres IP i buduje nową ramkę z własnym adresem MAC jako źródłowym.
 
%% Rysunek do dodania: ten sam przykład jako schemat w draw.io z ramkami nad każdym segmentem (MAC zmienia się, IP bez zmian). %%

## Gdzie używa się adresu MAC
---
- **Ramki Ethernet i Wi-Fi** - pola adresu docelowego i źródłowego ([[Ethernet#Budowa ramki]]).
- **Przełączniki** - uczą się, pod którym portem jest który adres, i budują **tablicę adresów MAC**; na tej podstawie przekazują ramki tylko na właściwy port ([[Urządzenia sieciowe#Switch]]). Tablica jest prowadzona **osobno dla każdego VLAN-u** - przełącznik szuka adresu tylko w obrębie VLAN-u, z którego przyszła ramka ([[VLAN]]). Kilka portów połączonych w jedno łącze ([[LACP]]) widnieje w tablicy jako **jeden port logiczny**.
- **[[DHCP]]** - serwer rozpoznaje klienta po adresie MAC, co pozwala na **rezerwację** stałego adresu IP dla urządzenia.
- **[[IPv6]]** - w starszym sposobie autokonfiguracji (SLAAC z EUI-64) identyfikator interfejsu powstawał z adresu MAC.
- **Filtrowanie** - punkty dostępowe i przełączniki mogą wpuszczać tylko wybrane adresy MAC (patrz niżej - słabe zabezpieczenie).
 
>[!info]- EUI-64 - adres MAC w adresie IPv6
>Aby z 48-bitowego adresu MAC zrobić 64-bitowy identyfikator interfejsu IPv6:
>1. Podziel adres na połowy i wstaw między nie `FF:FE`: `00:1A:2B` + `FF:FE` + `3C:4D:5E`.
>2. Odwróć bit U/L (drugi najmłodszy bit pierwszego bajtu): `00` → `02`.
>
>Wynik: `021a:2bff:fe3c:4d5e`. Taki adres zdradza fabryczny MAC urządzenia i pozwala je śledzić między sieciami, dlatego systemy używają dziś zwykle losowych identyfikatorów - zobacz [[IPv6]].
 
## Sprawdzanie adresu MAC
---
 
| System  | Własny adres MAC                     | Adresy MAC innych urządzeń (tablica ARP/sąsiadów) |
| ------- | ------------------------------------ | ------------------------------------------------- |
| Windows | `ipconfig /all` (pole „Adres fizyczny”), `getmac` | `arp -a`                             |
| Linux   | `ip link` (pole `link/ether`)        | `ip neigh`                                        |
 
Więcej poleceń sieciowych systemu Linux w [[Konfiguracja sieci]].
 
%% Zrzut ekranu do dodania: wynik ipconfig /all z zaznaczonym adresem fizycznym oraz arp -a. %%
## Zmiana adresu MAC
---
Adres fabryczny (**BIA** - *Burned-In Address*) jest zapisany w pamięci karty sieciowej, ale system operacyjny może go **zastąpić innym** - adres MAC nie jest więc trwałym ani pewnym identyfikatorem urządzenia.
 
| Zastosowanie                            | Opis                                                                                   |
| --------------------------------------- | -------------------------------------------------------------------------------------- |
| **losowy adres prywatny** (Wi-Fi)       | telefony i komputery łączą się z sieciami Wi-Fi z losowym adresem (lokalnie administrowanym), aby utrudnić śledzenie urządzenia między sieciami. |
| **klonowanie MAC** w routerze           | router przyjmuje adres MAC komputera, gdy dostawca Internetu przypisał usługę do konkretnego adresu. |
| **maszyny wirtualne**                   | hiperwizor nadaje każdej maszynie własny adres, np. VirtualBox - prefiks `08:00:27`, VMware - `00:50:56` lub `00:0C:29`, Hyper-V - `00:15:5D`. |
| **kontenery**                           | wirtualne interfejsy kontenerów dostają adresy lokalnie administrowane, np. Docker zwykle używa prefiksu `02:42`. |
>[!warning] Sklonowane maszyny wirtualne
>Przy kopiowaniu maszyny wirtualnej trzeba wygenerować **nowy adres MAC** (VirtualBox proponuje to przy klonowaniu). Dwie maszyny z tym samym adresem w jednej sieci powodują problemy: przełącznik i tablice ARP „przeskakują” między nimi, a serwer DHCP może przydzielić obu ten sam adres IP.
 
>[!warning] Filtrowanie MAC to słabe zabezpieczenie
>Adresy MAC są przesyłane jawnie w każdej ramce - także w zaszyfrowanych sieciach Wi-Fi - więc łatwo je podejrzeć i podszyć się pod dozwolone urządzenie (*MAC spoofing*). Filtrowanie MAC może uzupełniać zabezpieczenia, ale ich nie zastępuje - w Wi-Fi podstawą jest szyfrowanie WPA2/WPA3, a w sieci przewodowej uwierzytelnianie [[802.1X]]. Ataki na przełączniki z użyciem adresów MAC (np. przepełnienie tablicy - *MAC flooding*) i ochronę przed nimi ([[Port security]]) opisuje [[Bezpieczeństwo warstwy 2]].

## Częste pomyłki
---
- **„Adres fizyczny” to adres warstwy fizycznej** - nie, adres MAC należy do warstwy 2 (łącza danych); nazwa pochodzi stąd, że jest przypisany do fizycznej karty.
- **Adres MAC ma 12 bajtów** - ma 6 bajtów (48 bitów); 12 to liczba cyfr szesnastkowych.
- **Adres MAC jest stały i unikalny na zawsze** - system może go zmienić, a telefony same używają losowych adresów.
- **Adres MAC służy do komunikacji przez Internet** - działa tylko w sieci lokalnej; na każdym routerze ramka dostaje nowe adresy MAC.
- **Pakiet do innej sieci adresowany na MAC odbiorcy** - nadawca nie zna MAC odległego hosta; ramka trafia na MAC bramy domyślnej.
- **Filtrowanie MAC jako zabezpieczenie sieci Wi-Fi** - adres łatwo podejrzeć i podrobić.
## Zobacz też
---
- [[Ethernet]] - budowa ramki
- [[ARP]] - ustalanie adresu MAC na podstawie adresu IPv4
- [[Urządzenia sieciowe#Switch]] - tablica adresów MAC
- [[DHCP]] - rezerwacje adresów IP po MAC
- [[IPv6]] - EUI-64, NDP
## Źródła
---
- Wikipedia - MAC address (EUI-48 a MAC-48, OUI, bity I/G i U/L): https://en.wikipedia.org/wiki/MAC_address