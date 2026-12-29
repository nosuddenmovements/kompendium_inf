---
title: ARP
aliases:
  - Address Resolution Protocol
  - Tablica ARP
  - RARP
tags:
  - level/beginner
  - ipv4
draft: false
---
**ARP** (*Address Resolution Protocol*) ustala [[adres MAC]] urządzenia na podstawie jego adresu [[IPv4]]. Jest potrzebny, bo pakiety IP są przesyłane w sieci lokalnej w ramkach [[Ethernet]], a ramkę adresuje się adresem MAC, nie IP. W IPv6 to samo zadanie wykonuje [[IPv6#NDP - Neighbor Discovery Protocol|NDP]].

## Działanie
---
Komputer A (`192.168.1.10`) chce wysłać pakiet do komputera B (`192.168.1.20`) w tej samej sieci:

1. A sprawdza swoją **tablicę ARP**. Jeśli zna już adres MAC komputera B, od razu wysyła ramkę.
2. Jeśli nie zna, wysyła **zapytanie ARP** (*ARP Request*) na adres rozgłoszeniowy `FF:FF:FF:FF:FF:FF`: „Kto ma adres 192.168.1.20?”. Zapytanie odbierają wszystkie urządzenia w sieci lokalnej.
3. **Odpowiedź ARP** (*ARP Reply*) wysyła tylko właściciel adresu - komputer B, bezpośrednio do A. Pozostałe urządzenia nie odpowiadają.
4. A zapisuje adres MAC komputera B w tablicy i wysyła czekający pakiet.

```mermaid
sequenceDiagram
    participant C as Pozostałe urządzenia
    participant A as Komputer A
    participant B as Komputer B
    A->>B: Zapytanie (broadcast): kto ma 192.168.1.20?
    A->>C: to samo zapytanie
    B->>A: Odpowiedź (unicast): 192.168.1.20 ma MAC komputera B
    A->>B: pakiet IP w ramce na MAC komputera B
```
 
Zapytanie musi być rozgłoszeniowe, bo nadawca nie wie jeszcze, do kogo je zaadresować. Odpowiedź może już trafić tylko do A, bo jego adres MAC jest zapisany w zapytaniu. Z tego samego powodu B od razu dopisuje komputer A do swojej tablicy - za chwilę będzie mu odpowiadać i nie musi pytać osobno.

### Gdy cel jest w innej sieci

Zapytanie ARP jest rozgłoszeniem, więc **nie przechodzi przez router**. Nie da się nim ustalić adresu MAC hosta w innej sieci i nie jest to potrzebne - pakiet i tak musi najpierw trafić do bramy domyślnej. Host porównuje adres celu ze swoją maską i na tej podstawie wybiera, o kogo zapytać:

| Cel pakietu    | Czy należy do sieci `192.168.1.0/24` | O czyj adres MAC pyta host         |
| -------------- | ------------------------------------ | ---------------------------------- |
| `192.168.1.20` | tak                                  | odbiorcy - `192.168.1.20`          |
| `10.0.0.20`    | nie                                  | bramy domyślnej - `192.168.1.1`    |

Router powtarza to samo w kolejnej sieci, dlatego adresy MAC zmieniają się na każdym odcinku trasy, a adresy IP nie (zobacz [[adres MAC#Adres MAC a adres IP]]).

## Budowa komunikatu
---
Komunikat ARP jest umieszczany bezpośrednio w ramce Ethernet (EtherType `0x0806`), bez nagłówka IP. ARP leży więc na granicy warstwy 2 i 3 - różne źródła przypisują go do jednej lub drugiej.

![arp_packet](arp_packet.svg)

%% Grafika: komunikat ARP wiersz 1: typ sieci (16 bitów), protokół (16); wiersz 2: długość adresu MAC (8), długość adresu IP (8), operacja (16); dalej: MAC nadawcy (48), IP nadawcy (32), szukany MAC (48), szukany IP (32)  arp_packet.svg %%

Najważniejsze pola na przykładzie komputerów A i B:

| Pole                       | Zapytanie                                | Odpowiedź                 |
| -------------------------- | ---------------------------------------- | ------------------------- |
| adres docelowy ramki       | `FF:FF:FF:FF:FF:FF`                      | MAC komputera A           |
| operacja                   | **1** - zapytanie                        | **2** - odpowiedź         |
| MAC i IP nadawcy           | MAC komputera A, `192.168.1.10`          | MAC komputera B, `192.168.1.20` |
| MAC i IP celu              | nieznany (zwykle zera), `192.168.1.20`   | MAC komputera A, `192.168.1.10` |
 
>[!info]- Pozostałe pola
>Komunikat zaczyna się od pól opisujących rodzaj adresów: typ sieci (1 - Ethernet), protokół (`0x0800` - IPv4) oraz długość adresu MAC (6 bajtów) i IP (4 bajty). Całość ma 28 bajtów, więc w ramce Ethernet jest uzupełniana wypełnieniem do wymaganych 46 bajtów.

## Tablica ARP
---
Host zapisuje poznane pary adres IP - adres MAC w **tablicy ARP** (*ARP cache*). Bez niej musiałby wysyłać rozgłoszenie przed każdym pakietem.
 
| Wpis           | Skąd pochodzi                | Jak długo jest ważny                                                                  |
| -------------- | ---------------------------- | ------------------------------------------------------------------------------------- |
| **dynamiczny** | z komunikatów ARP            | Krótko, bo adres IP może przejść na inne urządzenie, np. po wymianie karty sieciowej. |
| **statyczny**  | wpisany przez administratora | Do usunięcia lub ponownego uruchomienia systemu.                                      |

W Windows i Linuksie wpis dynamiczny jest uznawany za pewny przez losowy czas od 15 do 45 sekund. Potem nie znika od razu, lecz jest oznaczany jako nieaktualny (*stale*) i sprawdzany przy następnym użyciu.

Tablicy ARP nie należy mylić z [[Urządzenia sieciowe#Tablica adresów MAC|tablicą adresów MAC]] przełącznika:

|                 | Tablica ARP           | Tablica adresów MAC           |
| --------------- | --------------------- | ----------------------------- |
| gdzie jest      | w hostach i routerach | w przełącznikach              |
| co łączy        | adres IP → adres MAC  | adres MAC → port przełącznika |
| skąd zna adresy | z komunikatów ARP     | z adresów źródłowych ramek    |

### Polecenia

| Zadanie                | Windows                                  | Linux                                                                                     |
| ---------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| wyświetlenie tablicy   | `arp -a`                                 | `ip neigh`                                                                                |
| usunięcie wpisu        | `arp -d 192.168.1.20`                    | `ip neigh del 192.168.1.20 dev enp0s3`                                                    |
| wyczyszczenie tablicy  | `arp -d *`                               | `ip neigh flush dev enp0s3`                                                               |
| dodanie wpisu statycznego | `arp -s 192.168.1.20 00-1a-2b-3c-4d-5e` | `ip neigh replace 192.168.1.20 lladdr 00:1a:2b:3c:4d:5e dev enp0s3 nud permanent`       |

Zmiana tablicy wymaga uprawnień administratora (w Linuksie `sudo`).

%% Zrzut ekranu: wynik arp -a w Windows z zaznaczonym wpisem bramy domyślnej, obok ip neigh w Linuksie %%

`ip neigh` podaje na końcu wiersza stan wpisu:

- `REACHABLE` - niedawno potwierdzony,
- `STALE` - nieużywany od pewnego czasu, zostanie sprawdzony przy następnym użyciu; to normalny stan, a nie błąd,
- `INCOMPLETE` - trwa oczekiwanie na odpowiedź,
- `FAILED` - host nie odpowiedział,
- `PERMANENT` - wpis statyczny.

>[!tip] Ping nie działa? Sprawdź tablicę ARP
>Gdy host **w tej samej sieci** nie odpowiada na `ping`, wyświetl zaraz potem tablicę ARP:
>- **jest wpis z adresem MAC** - host działa i jest osiągalny w sieci lokalnej, a `ping` blokuje prawdopodobnie zapora,
>- **nie ma wpisu (lub `FAILED`)** - host jest wyłączony, ma inny adres IP albo jest w innym [[VLAN|VLAN-ie]].


## ARP bez pytania o cudzy adres
---
Host używa ARP także do sprawdzania i ogłaszania **własnego** adresu:

- **Sprawdzenie adresu** (*ARP Probe*) - zanim host zacznie używać nowego adresu IP, sam o niego pyta. Jeśli ktoś odpowie, adres jest zajęty. Tak działa m.in. kontrola adresu otrzymanego z [[DHCP]] i adresu [[DHCP#APIPA|APIPA]].
- **Ogłoszenie adresu** (*Gratuitous ARP*, *ARP Announcement*) - host rozgłasza swoją parę IP - MAC, choć nikt o nią nie pytał. Dzięki temu inne urządzenia od razu poprawiają swoje tablice, np. gdy zapasowy router przejmuje adres bramy ([[FHRP]]).

>[!warning] Konflikt adresów IP
>Gdy dwa urządzenia mają ten sam adres IP, oba odpowiadają na zapytania ARP. Do tablic innych hostów trafia raz jeden, raz drugi adres MAC, więc połączenia działają z przerwami. Częsta przyczyna to adres wpisany ręcznie z zakresu, który przydziela serwer DHCP.

>[!info]- Proxy ARP
>Router może odpowiedzieć **własnym** adresem MAC na zapytanie o hosta z innej sieci i przekazać mu pakiety dalej. Mechanizm powstał dla hostów, które nie znały podziału na podsieci. Dziś bywa mylący, bo ukrywa błędną maskę: host działa mimo złej konfiguracji.

>[!info]- RARP - odwrotność ARP
>**RARP** (*Reverse ARP*) działał w drugą stronę: urządzenie znało swój adres MAC i pytało serwer o swój adres IP. Używały go stacje bez dysku, które nie miały gdzie zapisać konfiguracji. Został zastąpiony przez BOOTP, a później [[DHCP]].

## ARP spoofing
---
ARP nie ma żadnego uwierzytelniania - host nie sprawdza, czy odpowiedź naprawdę wysłał właściciel adresu. Wykorzystuje to **ARP spoofing** (*ARP poisoning*): atakujący w tej samej sieci wysyła fałszywe odpowiedzi do obu stron.

- Do ofiary: „adres bramy `192.168.1.1` ma **mój** MAC”.
- Do bramy: „adres ofiary `192.168.1.10` ma **mój** MAC”.

Ruch w obu kierunkach przechodzi wtedy przez komputer atakującego, który może go podsłuchiwać lub zmieniać (atak *Man-in-the-Middle*, zobacz [[Zagrożenia sieciowe]]).

![arp_spoofing](arp_spoofing.svg)

%% Grafika arp_spoofing.svg %%

Atak można rozpoznać po tym, że w tablicy ARP brama domyślna i inny host mają **ten sam adres MAC**.

Sposoby ochrony:

- **Dynamic ARP Inspection** (DAI) - przełącznik porównuje komunikaty ARP z tablicą adresów zebraną przez [[DHCP#Zagrożenia i ochrona|DHCP snooping]] i odrzuca niezgodne (zobacz [[Bezpieczeństwo warstwy 2]]). Hosty z adresem statycznym nie są w tej tablicy, więc trzeba je dopisać ręcznie.
- **Podział na VLAN-y** - ARP działa w obrębie jednego VLAN-u, więc atak nie sięga poza niego.
- **Statyczny wpis bramy** - skuteczny, ale praktyczny tylko w bardzo małych sieciach.
- **Szyfrowanie** ([[SSL i TLS|TLS]], [[VPN]]) - nie zatrzymuje ataku, ale przechwycone dane są nieczytelne.

## Częste pomyłki
---
- **„ARP pyta o MAC serwera w Internecie”** - dla celu w innej sieci host pyta o MAC bramy domyślnej.
- **Mylenie tablicy ARP z tablicą MAC** - tablica ARP łączy adres IP z adresem MAC, a tablica przełącznika adres MAC z portem.
- **„Odpowiedź ARP jest rozgłoszeniowa”** - rozgłoszeniowe jest zapytanie, odpowiedź trafia tylko do pytającego.
- **Zła maska a ARP** - host ze zbyt szeroką maską uznaje odległy cel za sąsiada i pyta o jego MAC zamiast o MAC bramy. Jeśli router nie używa Proxy ARP, nikt nie odpowiada i połączenie nie działa.
- **ARP w IPv6** - w IPv6 nie ma ARP ani rozgłoszeń, używa się NDP.

## Zobacz też
---
- [[adres MAC]] - budowa adresu i jego rola w sieci lokalnej
- [[Urządzenia sieciowe#Domeny kolizyjne i rozgłoszeniowe]] - zasięg rozgłoszeń ARP
- [[ICMP#Gdy ping nie działa]] - błędy pinga, w tym brak odpowiedzi ARP
- [[NDP]] - odpowiednik ARP w IPv6
- [[Konfiguracja sieci#Diagnostyka sieci]] - `ip neigh` i inne polecenia w Linuksie
- [[Wireshark]] - podgląd komunikatów ARP

## Źródła
---
- RFC Editor - RFC 826, An Ethernet Address Resolution Protocol (działanie i budowa komunikatu): https://www.rfc-editor.org/rfc/rfc826
- RFC Editor - RFC 5227, IPv4 Address Conflict Detection (ARP Probe, ogłoszenia, konflikty adresów): https://www.rfc-editor.org/rfc/rfc5227
- RFC Editor - RFC 1027, Using ARP to Implement Transparent Subnet Gateways (Proxy ARP): https://www.rfc-editor.org/rfc/rfc1027
- RFC Editor - RFC 903, A Reverse Address Resolution Protocol (RARP): https://www.rfc-editor.org/rfc/rfc903
- Microsoft Learn - arp (opcje polecenia): https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/arp
- Microsoft Learn - ARP caching behavior (czas ważności wpisów w Windows): https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/address-resolution-protocol-arp-caching-behavior
- man7.org - arp(7) (czas ważności wpisów w Linuksie): https://man7.org/linux/man-pages/man7/arp.7.html
- man7.org - ip-neighbour(8) (polecenia i stany wpisów): https://man7.org/linux/man-pages/man8/ip-neighbour.8.html
- Cisco - Troubleshoot Dynamic ARP Inspection (ARP poisoning i DAI): https://www.cisco.com/c/en/us/support/docs/switches/lan-switch-software/222274-troubleshoot-dynamic-arp-inspection-dai.html
