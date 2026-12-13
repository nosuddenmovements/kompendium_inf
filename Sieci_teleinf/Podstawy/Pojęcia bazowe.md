---
title: Pojęcia bazowe
aliases:
  - Wprowadzenie do sieci
  - Podstawy sieci
tags:
  - level/beginner
draft: false
---
**Sieć komputerowa** to zbiór urządzeń połączonych ze sobą w celu wymiany danych i współdzielenia zasobów - plików, drukarek, dostępu do Internetu czy usług, takich jak poczta lub telefonia. Ta notatka wprowadza podstawowe pojęcia, na których opierają się pozostałe notatki z działu sieci. Każde z nich jest omówione szerzej w notatce, do której prowadzi link.
 
## Elementy sieci
---
Każda sieć składa się z czterech rodzajów elementów:
 
| Element                       | Rola                                                          | Przykłady                                              |
| ----------------------------- | ------------------------------------------------------------- | ------------------------------------------------------ |
| **urządzenia końcowe** (hosty) | źródło i cel danych - na nich działają programy użytkowników  | komputery, serwery, telefony, drukarki, kamery IP      |
| **urządzenia pośredniczące**  | przekazują dane między urządzeniami końcowymi                 | przełączniki, routery, punkty dostępowe - zobacz [[Urządzenia sieciowe]] |
| **media transmisyjne**        | fizyczna droga sygnału                                        | skrętka, światłowód, fale radiowe - zobacz [[Okablowanie strukturalne]] |
| **protokoły i usługi**        | zasady komunikacji i funkcje udostępniane przez sieć          | [[IPv4\|IP]], [[TCP i UDP\|TCP]], [[DHCP]], [[DNS]]    |
 
**Host** - urządzenie końcowe z adresem IP. 
**Węzeł** - dowolne urządzenie w sieci, także pośredniczące. 
**Interfejs** - punkt podłączenia urządzenia do sieci, np. karta sieciowa lub port routera; jedno urządzenie może mieć wiele interfejsów.
 
## Rodzaje sieci
---
Ze względu na zasięg:
 
| Rodzaj   | Nazwa                                   | Zasięg                         | Przykład                                       |
| -------- | --------------------------------------- | ------------------------------ | ---------------------------------------------- |
| **PAN**  | *Personal Area Network*                 | kilka metrów                   | telefon ze słuchawkami Bluetooth               |
| **LAN**  | *Local Area Network* - sieć lokalna     | budynek, kampus                | sieć w domu, biurze, szkole                    |
| **WLAN** | *Wireless LAN* - bezprzewodowa sieć lokalna | jak LAN                    | sieć Wi-Fi - zobacz [[WLAN]]                   |
| **MAN**  | *Metropolitan Area Network*             | miasto                         | sieć miejska łącząca urzędy i szkoły           |
| **WAN**  | *Wide Area Network* - sieć rozległa     | kraj, kontynent, świat         | sieć operatora łącząca oddziały firmy; Internet |
 
**Internet** - globalna sieć łącząca miliony sieci należących do różnych właścicieli, działająca na protokołach TCP/IP. **Intranet** - wewnętrzna sieć organizacji z usługami podobnymi do internetowych (np. strony WWW), dostępna tylko dla jej pracowników. **Ekstranet** - część intranetu udostępniona wybranym partnerom zewnętrznym.
 
Ze względu na role urządzeń:
 
| Model                  | Działanie                                                                 | Przykład                                    |
| ---------------------- | ------------------------------------------------------------------------- | ------------------------------------------- |
| **klient-serwer**      | serwer udostępnia usługę, a klienci z niej korzystają                     | przeglądarka i serwer WWW, serwer plików     |
| **peer-to-peer** (P2P) | urządzenia są równorzędne - każde może jednocześnie udostępniać i pobierać | sieć BitTorrent, udostępnianie folderów w małej sieci domowej |
 
## Protokoły i standardy
---
**Protokół** to zbiór zasad komunikacji: format wiadomości, ich kolejność i reakcja na błędy. Urządzenia różnych producentów mogą się porozumieć, bo stosują te same protokoły, opisane w **standardach**.
 
| Organizacja | Czym się zajmuje                                    | Przykładowe standardy                       |
| ----------- | --------------------------------------------------- | ------------------------------------------- |
| **IEEE**    | standardy sieci lokalnych (warstwy 1 i 2)           | 802.3 (Ethernet), 802.11 (Wi-Fi), 802.1Q (VLAN) |
| **IETF**    | protokoły Internetu, publikowane jako dokumenty **RFC** | IP, TCP, DHCP, DNS                       |
| **ISO**     | normy międzynarodowe                                | model OSI                                    |
| **ITU-T**   | standardy telekomunikacyjne                         | xDSL, GPON, kodeki mowy                      |
 
Protokoły pracują warstwowo - każdy odpowiada za część zadania. Podział na warstwy opisano w [[Modele odniesienia]], a nazwy jednostek danych w poszczególnych warstwach to:
 
| Warstwa       | Jednostka danych (PDU)                    |
| ------------- | ----------------------------------------- |
| aplikacji     | dane                                      |
| transportowa  | segment (TCP) / datagram (UDP)            |
| sieciowa      | pakiet                                    |
| łącza danych  | ramka                                     |
| fizyczna      | bity                                      |
 
## Adresy w sieci
---
Dane w sieci są adresowane na trzech poziomach - każdy adres odpowiada na inne pytanie:
 
| Adres                     | Warstwa       | Odpowiada na pytanie                         | Przykład              | Notatka            |
| ------------------------- | ------------- | -------------------------------------------- | --------------------- | ------------------ |
| **adres MAC**             | łącza danych  | do którego urządzenia **w tej sieci lokalnej**? | `00:1a:2b:3c:4d:5e` | [[adres MAC]]      |
| **adres IP**              | sieciowa      | do którego hosta **w której sieci**?         | `192.168.1.10`, `2001:db8::10` | [[IPv4]], [[IPv6]] |
| **numer portu**           | transportowa  | do którego **programu** na hoście?           | `443`                 | [[Porty TCP i UDP]] |
 
Adres MAC jest przypisany do karty sieciowej i działa tylko w obrębie sieci lokalnej. Adres IP nadaje się zależnie od sieci, w której urządzenie się znajduje, i pozwala dostarczyć dane przez wiele sieci. Powiązanie adresu IP z adresem MAC zapewnia protokół [[ARP]].
 
**Nazwa domenowa** (np. `www.example.com`) to czytelny dla ludzi odpowiednik adresu IP - na adres zamienia ją usługa [[DNS]].
 
## Sposoby komunikacji
---
Ze względu na odbiorców:
 
| Rodzaj        | Odbiorcy                         | Przykład                                     |
| ------------- | -------------------------------- | -------------------------------------------- |
| **unicast**   | jeden konkretny host             | otwieranie strony WWW                        |
| **broadcast** | wszystkie hosty w sieci lokalnej | zapytanie DHCP lub ARP                       |
| **multicast** | hosty należące do grupy          | telewizja IP, komunikaty protokołów routingu |
 
Ze względu na kierunek transmisji:
 
| Tryb            | Działanie                           | Przykład                                            |
| --------------- | ----------------------------------- | --------------------------------------------------- |
| **simplex**     | tylko w jedną stronę                | radio, telewizja naziemna                           |
| **half duplex** | w obie strony, ale nie jednocześnie | krótkofalówka, koncentrator (*hub*), Wi-Fi          |
| **full duplex** | w obie strony jednocześnie          | rozmowa telefoniczna, przełącznik z kablem Ethernet |
 
## Domeny kolizyjne i rozgłoszeniowe
---
**Domena kolizyjna** - część sieci, w której dwa urządzenia nadające w tym samym czasie zakłócają się nawzajem (występuje **kolizja**). Dotyczy łączy pracujących w trybie half duplex, np. urządzeń podłączonych do koncentratora.
 
**Domena rozgłoszeniowa** - część sieci, do której docierają rozgłoszenia (broadcast) wysłane przez dowolne urządzenie. Jej granice wyznaczają routery i [[VLAN|VLAN-y]].
 
Sposób, w jaki poszczególne urządzenia dzielą sieć na domeny, opisano w [[Urządzenia sieciowe]].
 
## Jednostki
---
**Bit** (b) - najmniejsza jednostka informacji: 0 lub 1. **Bajt** (B) - 8 bitów.
 
Prędkość transmisji podaje się w **bitach** na sekundę (b/s), a rozmiar plików - w **bajtach**. Stąd różnica między prędkością łącza a prędkością pobierania widoczną w przeglądarce:
 
>[!example] Łącze 100 Mb/s
>100 Mb/s ÷ 8 = **12,5 MB/s** - tyle (teoretycznie) wynosi maksymalna prędkość pobierania pliku. Część przepustowości zajmują nagłówki protokołów, więc w praktyce wynik jest nieco niższy.
 
Przedrostki w sieciach są **dziesiętne**: 1 kb/s = 1000 b/s, 1 Mb/s = 1 000 000 b/s, 1 Gb/s = 1 000 000 000 b/s. Rozmiary plików i pamięci bywają podawane w przedrostkach **binarnych**: 1 KiB = 1024 B, 1 MiB = 1024 KiB, 1 GiB = 1024 MiB. To dlatego dysk 1 TB jest w systemie widoczny jako ok. 931 GiB (często opisanych jako „GB”).
 
| Zapis   | Znaczenie                   |
| ------- | --------------------------- |
| `Mb/s`, `Mbps` | megabity na sekundę  |
| `MB/s`  | megabajty na sekundę        |
| `kB`    | 1000 bajtów                 |
| `KiB`   | 1024 bajty                  |
 
## Parametry łącza
---
 
| Parametr                                    | Znaczenie                                                                             | Jednostka        |
| ------------------------------------------- | ------------------------------------------------------------------------------------- | ---------------- |
| **przepustowość** (*bandwidth*)             | maksymalna ilość danych, którą łącze może przesłać w jednostce czasu                  | b/s (Mb/s, Gb/s) |
| **przepływność rzeczywista** (*throughput*) | faktycznie osiągana prędkość - zawsze niższa od przepustowości                        | b/s              |
| **opóźnienie** (*latency*)                  | czas przesłania danych do celu; `ping` mierzy czas w obie strony (RTT)                | ms               |
| **zmienność opóźnienia** (*jitter*)         | różnice opóźnienia między kolejnymi pakietami - ważna dla rozmów VoIP i wideo         | ms               |
| **utrata pakietów** (*packet loss*)         | odsetek pakietów, które nie dotarły do celu                                           | %                |
| **MTU** (*Maximum Transmission Unit*)       | największy pakiet, jaki można przesłać łączem bez dzielenia; w Ethernecie 1500 bajtów | B                |
 
Dla przeglądania stron i pobierania plików najważniejsza jest przepustowość. Dla rozmów głosowych i gier - niskie opóźnienie, mały jitter i brak utraty pakietów. Mechanizmy nadające pierwszeństwo wybranemu ruchowi to **QoS** (*Quality of Service*).
 
## Systemy liczbowe
---
Adresy sieciowe zapisuje się w trzech systemach liczbowych:
 
| Dziesiętny | Binarny | Szesnastkowy |     | Dziesiętny | Binarny | Szesnastkowy |
| ---------- | ------- | ------------ | --- | ---------- | ------- | ------------ |
| 0          | 0000    | 0            |     | 8          | 1000    | 8            |
| 1          | 0001    | 1            |     | 9          | 1001    | 9            |
| 2          | 0010    | 2            |     | 10         | 1010    | a            |
| 3          | 0011    | 3            |     | 11         | 1011    | b            |
| 4          | 0100    | 4            |     | 12         | 1100    | c            |
| 5          | 0101    | 5            |     | 13         | 1101    | d            |
| 6          | 0110    | 6            |     | 14         | 1110    | e            |
| 7          | 0111    | 7            |     | 15         | 1111    | f            |
 
- **binarny** - urządzenia operują na bitach; obliczenia masek i podsieci wykonuje się w zapisie binarnym (zobacz [[IPv4#Zamiana dziesiętny ↔ binarny]]),
- **dziesiętny** - zapis adresów IPv4: `192.168.1.10`,
- **szesnastkowy** - zapis adresów MAC i IPv6. Jedna cyfra szesnastkowa to dokładnie 4 bity, więc dwie cyfry opisują jeden bajt: `ff` = `11111111` = 255.
 
## Topologie
---
**Topologia** to układ połączeń między urządzeniami. **Fizyczna** opisuje, jak biegną kable i gdzie stoją urządzenia, a **logiczna** - jak faktycznie płyną dane. Współczesne sieci lokalne mają zwykle topologię **gwiazdy** (lub gwiazdy rozszerzonej): każde urządzenie jest połączone kablem z przełącznikiem. Pozostałe topologie opisano w [[Rodzaje topologii]].
 
## Najważniejsze skróty
---
 
| Skrót     | Rozwinięcie                                                | Notatka                 |
| --------- | ---------------------------------------------------------- | ----------------------- |
| AP        | *Access Point* - punkt dostępowy                           | [[Urządzenia sieciowe]] |
| ARP       | *Address Resolution Protocol*                              | [[ARP]]                 |
| DHCP      | *Dynamic Host Configuration Protocol*                      | [[DHCP]]                |
| DNS       | *Domain Name System*                                       | [[DNS]]                 |
| ICMP      | *Internet Control Message Protocol*                        | [[ICMP]]                |
| IP        | *Internet Protocol*                                        | [[IPv4]], [[IPv6]]      |
| ISP       | *Internet Service Provider* - dostawca Internetu           |                         |
| MAC       | *Media Access Control* - adres sprzętowy                   | [[adres MAC]]           |
| NAT       | *Network Address Translation*                              | [[NAT i PAT]]           |
| NIC       | *Network Interface Card* - karta sieciowa                  | [[Urządzenia sieciowe]] |
| OSI       | *Open Systems Interconnection*                             | [[Modele odniesienia]]  |
| PoE       | *Power over Ethernet* - zasilanie przez kabel sieciowy     | [[Ethernet]]            |
| QoS       | *Quality of Service*                                       |                         |
| TCP / UDP | *Transmission Control Protocol* / *User Datagram Protocol* | [[TCP i UDP]]           |
| VLAN      | *Virtual LAN* - wirtualna sieć lokalna                     | [[VLAN]]                |
| VoIP      | *Voice over IP* - telefonia internetowa                    |                         |

## Zobacz też
---
- [[Modele odniesienia]] - jak podzielone jest funkcjonowanie sieci
- [[IPv4]], [[IPv6]] - adresowanie urządzeń w sieci
- [[Okablowanie strukturalne]] - okablowanie "miedziane" wykorzystywane do budowy sieci
- [[Ethernet]] - standardy przewodowych sieci lokalnych