---
title: ICMP
aliases:
  - ICMPv4
  - ICMPv6
  - Internet Control Message Protocol
  - PMTUD
tags:
  - level/beginner
  - ipv4
  - ipv6
draft: false
---
**ICMP** (*Internet Control Message Protocol*) to protokół [[Modele odniesienia#Warstwa 3 - sieciowa|warstwy sieciowej]], którym hosty i routery informują się o problemach z dostarczaniem pakietów i sprawdzają łączność. Sam protokół IP nie zgłasza błędów - gdy router odrzuci pakiet, nadawca może się o tym dowiedzieć właśnie z komunikatu ICMP. Z ICMP korzystają m.in. polecenia `ping` i `tracert`.

## Działanie
---
ICMP tylko **informuje** - nie naprawia błędów i nie wysyła ponownie utraconych danych. Komunikat trafia do nadawcy pakietu, który sprawił problem, i to nadawca decyduje, co dalej, np. zmniejsza rozmiar pakietów albo zgłasza błąd użytkownikowi.
 
Komunikaty dzielą się na dwie grupy:
 
- **komunikaty o błędach** - wysyłane, gdy pakietu nie udało się dostarczyć,
- **komunikaty informacyjne** - zapytania i odpowiedzi, np. żądanie echa i odpowiedź echa używane przez `ping`.
 
Każda wersja IP ma własną wersję protokołu: **ICMPv4** dla [[IPv4]] i **ICMPv6** dla [[IPv6]]. Zasada działania jest taka sama, różnią się głównie numery komunikatów i zakres zadań (zobacz [[#ICMPv4 a ICMPv6]]).

### Budowa komunikatu
 
Komunikat ICMP jest umieszczany bezpośrednio w pakiecie IP, bez TCP i UDP. Dlatego ICMP **nie używa portów** - rodzaj komunikatu określają dwie liczby: typ i kod.

![icmp_header](icmp_header.svg)

%% Grafika wiersz 1: typ (8 bitów), kod (8), suma kontrolna (16); wiersz 2: pole zależne od typu (32); wiersz 3: dane; nazwa: icmp_header.svg %%

| Pole                 | Rozmiar  | Znaczenie                                              |
| -------------------- | -------- | ------------------------------------------------------ |
| typ (*type*)         | 8 bitów  | rodzaj komunikatu, np. 3 - cel nieosiągalny            |
| kod (*code*)         | 8 bitów  | uściślenie typu, np. 1 - nieosiągalny jest host        |
| suma kontrolna       | 16 bitów | wykrywanie uszkodzeń komunikatu                        |
| pole zależne od typu | 32 bity  | np. identyfikator i numer kolejny żądania echa         |
| dane                 | zmienny  | w komunikacie o błędzie - początek odrzuconego pakietu |
 
Komunikat o błędzie zawiera nagłówek IP odrzuconego pakietu i co najmniej 8 bajtów jego danych. W tych 8 bajtach mieszczą się [[Porty TCP i UDP|porty]] TCP lub UDP, więc nadawca wie, którego połączenia dotyczy błąd.

>[!info]- ICMP a PAT
>[[NAT i PAT|PAT]] rozróżnia połączenia po portach, których ICMP nie ma. Dla żądań echa router używa zamiast portu **identyfikatora** z nagłówka ICMP, a komunikat o błędzie dopasowuje do połączenia na podstawie fragmentu odrzuconego pakietu.
 
>[!info]- Kiedy komunikat o błędzie nie jest wysyłany
>- W odpowiedzi na inny komunikat o błędzie ICMP - inaczej dwa urządzenia mogłyby bez końca zgłaszać sobie błędy.
>- W odpowiedzi na pakiet rozgłoszeniowy lub multicast - inaczej na jeden pakiet odpowiedziałyby naraz wszystkie hosty. W IPv6 wyjątkiem jest m.in. komunikat „pakiet za duży”.
>- Dla dalszych fragmentów podzielonego pakietu - błąd zgłasza się tylko dla pierwszego.

## Najważniejsze komunikaty
---
 
| Komunikat                                             | Typ ICMPv4 | Typ ICMPv6 | Kiedy jest wysyłany                                                       |
| ----------------------------------------------------- | ---------- | ---------- | ------------------------------------------------------------------------- |
| *Echo Request* - żądanie echa                         | **8**      | 128        | przez `ping` i `tracert`                                                  |
| *Echo Reply* - odpowiedź echa                         | **0**      | 129        | w odpowiedzi na żądanie echa                                              |
| *Destination Unreachable* - cel nieosiągalny          | **3**      | 1          | pakietu nie da się dostarczyć - przyczynę podaje kod                      |
| *Time Exceeded* - przekroczony czas                   | **11**     | 3          | [[Routing#Pojęcia\|TTL]] (w IPv6 *Hop Limit*) spadł do 0                  |
| *Packet Too Big* - pakiet za duży                     | 3, kod 4   | 2          | pakiet jest większy niż MTU łącza i nie wolno go podzielić                |
| *Redirect* - przekierowanie                           | 5          | 137        | router wskazuje hostowi lepszą bramę do danego celu                       |
| *Router Solicitation / Advertisement*                 | 10 / 9     | 133 / 134  | host szuka routera / router się ogłasza; w IPv4 rzadko używane            |
| *Neighbor Solicitation / Advertisement*               | - ([[ARP]]) | 135 / 136 | ustalanie adresu MAC sąsiada w IPv6                                       |
 
>[!tip] Co zapamiętać na początek
>W ICMPv4 cztery typy: **8** - żądanie echa, **0** - odpowiedź echa, **3** - cel nieosiągalny, **11** - przekroczony czas. To na nich opierają się `ping` i `tracert`.

### Kody „cel nieosiągalny”
 
Kod wskazuje, na którym etapie dostarczanie się nie powiodło:
 
| Znaczenie                      | Kod ICMPv4 | Kod ICMPv6   | Typowa przyczyna                                                            |
| ------------------------------ | ---------- | ------------ | --------------------------------------------------------------------------- |
| sieć nieosiągalna              | 0          | 0            | router nie ma trasy do sieci docelowej                                      |
| host nieosiągalny              | 1          | 3            | pakiet dotarł do właściwej sieci, ale host nie odpowiada na [[ARP]] lub NDP |
| port nieosiągalny              | 3          | 4            | host działa, ale na danym porcie UDP nic nie nasłuchuje                     |
| wymagana fragmentacja          | 4          | osobny typ 2 | pakiet jest większy niż MTU łącza (zobacz [[#Wykrywanie MTU ścieżki - PMTUD]]) |
| zablokowane przez administratora | 9, 10, 13 | 1            | pakiet odrzuciła zapora lub lista kontroli dostępu                          |
 
Zamknięty port TCP host zgłasza inaczej - segmentem `RST` (zobacz [[TCP i UDP#TCP]]).

## Ping
---
`ping` sprawdza, czy host jest osiągalny. Wysyła żądanie echa, a host odsyła odpowiedź z tymi samymi danymi. Czas między wysłaniem żądania a odebraniem odpowiedzi to **RTT** (*Round-Trip Time*) - czas drogi w obie strony.
 
```mermaid
sequenceDiagram
    participant K as Komputer
    participant H as Host docelowy
    K->>H: Echo Request (typ 8)
    H->>K: Echo Reply (typ 0)
    Note over K: RTT = czas od żądania do odpowiedzi
```

### Odczytywanie wyniku
 
```
Odpowiedź z 203.0.113.10: bajtów=32 czas=14ms TTL=54
```
 
- **bajtów** - rozmiar danych w żądaniu. Windows domyślnie wysyła 32 bajty, Linux 56 (wyświetla 64, bo dolicza 8 bajtów nagłówka ICMP).
- **czas** - RTT. Duże wahania między kolejnymi odpowiedziami wskazują na przeciążenie lub słabe łącze, np. Wi-Fi.
- **TTL** - ile zostało z początkowego TTL **odpowiedzi**. Każdy router po drodze odjął 1.
 
Początkowy TTL zależy od systemu, zwykle jest to 64 (Linux), 128 (Windows) lub 255 (routery Cisco). Można więc oszacować liczbę routerów na drodze powrotnej: najbliższa większa wartość początkowa minus TTL z wyniku. Dla powyższego przykładu 64 − 54 = 10 routerów.

### Gdy ping nie działa
 
Rodzaj błędu wskazuje, gdzie szukać problemu:
 
| Komunikat                                                                  | Kto odpowiada              | Co oznacza                                                                                         |
| -------------------------------------------------------------------------- | -------------------------- | -------------------------------------------------------------------------------------------------- |
| `Upłynął limit czasu żądania` (Linux: brak odpowiedzi, `100% packet loss`) | nikt                       | Host jest wyłączony, zapora blokuje echo albo odpowiedź nie ma drogi powrotnej.                    |
| `Host docelowy jest nieosiągalny` (`Destination Host Unreachable`)         | własny komputer lub router | Zwykle host nie odpowiada na ARP. Jeśli zgłasza to własny komputer, problem jest w sieci lokalnej. |
| `Destination net unreachable`                                              | router                     | Router nie ma trasy do sieci docelowej.                                                            |
| `Network is unreachable` (Linux)                                           | własny komputer            | Komputer nie ma trasy do celu - najczęściej brakuje bramy domyślnej.                               |
| `TTL expired in transit` (Linux: `Time to live exceeded`)                  | router                     | Pakiet krąży w pętli routingu albo ustawiono za mały TTL.                                          |

>[!warning] 0% strat nie zawsze oznacza sukces
>Windows liczy odpowiedź „Host docelowy jest nieosiągalny” jako pakiet odebrany, więc w statystyce może pokazać 0% strat, mimo że host nie działa. Trzeba patrzeć na treść odpowiedzi i adres, z którego przyszła, a nie tylko na podsumowanie.
 
>[!warning] Brak odpowiedzi nie oznacza wyłączonego hosta
>Wiele zapór blokuje żądania echa - m.in. domyślnie Zapora Windows (zobacz [[Firewall UFW#Sprawdzanie]]). Host może działać i udostępniać usługi, choć nie odpowiada na `ping`.
 
Opcje polecenia w obu systemach zebrano w [[Polecenia diagnostyczne]], a kolejność sprawdzania połączenia w [[Konfiguracja sieci#Diagnostyka sieci]].

## Traceroute
---
Traceroute pokazuje kolejne routery na drodze do celu. Wykorzystuje to, że router, który zmniejszy TTL do 0, odrzuca pakiet i odsyła komunikat *Time Exceeded* - a jego adres źródłowy zdradza, który to router.
 
Program wysyła pakiety z rosnącym TTL. Pakiet z TTL=1 odrzuca pierwszy router, z TTL=2 - drugi, i tak dalej, aż pakiet dotrze do celu:
 
```mermaid
sequenceDiagram
    participant K as Komputer
    participant R1 as Router 1
    participant R2 as Router 2
    participant C as Cel
    K->>R1: TTL=1
    R1-->>K: Time Exceeded
    K->>R2: TTL=2
    R2-->>K: Time Exceeded
    K->>C: TTL=3
    C-->>K: Echo Reply
```

Windows i Linux wysyłają domyślnie inne pakiety:
 
|                        | `tracert` (Windows)   | `traceroute` (Linux)                                         |
| ---------------------- | --------------------- | ------------------------------------------------------------ |
| co wysyła              | żądania echa ICMP     | datagramy UDP na porty od 33434 (`-I` - ICMP, `-T` - TCP)    |
| jak rozpoznaje cel     | *Echo Reply*          | *Destination Unreachable*, kod „port nieosiągalny”           |
| próby na każdy skok    | 3                     | 3                                                            |
| domyślny limit skoków  | 30                    | 30                                                           |
 
Zapora może przepuszczać jeden rodzaj pakietów, a blokować drugi, dlatego wyniki obu poleceń dla tego samego celu mogą się różnić.

### Odczytywanie wyniku
 
```
  1    <1 ms    <1 ms    <1 ms  192.168.1.1
  2     9 ms     8 ms     9 ms  198.51.100.1
  3     *        *        *     Upłynął limit czasu żądania.
  4    14 ms    14 ms    13 ms  203.0.113.10
```
 
- **Skok 1** to brama domyślna, a **skok 2** w sieci domowej - pierwszy router dostawcy.
- **`* * *`** oznacza, że router nie odesłał *Time Exceeded*. Jeśli dalsze skoki odpowiadają, trasa działa - ten router po prostu nie wysyła komunikatów lub ogranicza ich liczbę.
- **Same gwiazdki do końca** - pakiety lub odpowiedzi giną za ostatnim widocznym routerem albo blokuje je zapora celu.
- **Większy czas tylko na jednym skoku** nie jest problemem - routery obsługują ICMP z niższym priorytetem niż zwykły ruch. O opóźnieniu świadczy dopiero wzrost, który utrzymuje się na wszystkich kolejnych skokach.
- **Powtarzające się na zmianę adresy** oznaczają pętlę routingu.
 
Wynik pokazuje tylko drogę **do** celu. Droga powrotna może prowadzić przez inne routery.

## Wykrywanie MTU ścieżki - PMTUD
---
Każde łącze ma swoje [[Ethernet#Budowa ramki|MTU]] - największy pakiet, jaki może przesłać. Nadawca zna tylko MTU własnej karty, a dalej na trasie może być łącze o mniejszym MTU, np. [[PPPoE]] (1492 bajty). **PMTUD** (*Path MTU Discovery*) pozwala ustalić największy pakiet, który przejdzie całą trasę bez dzielenia:
 
1. Nadawca wysyła pakiety o rozmiarze MTU swojej karty i zakazuje ich dzielenia - w IPv4 bitem **DF** (*Don't Fragment*). W IPv6 routery nigdy nie dzielą pakietów, więc bit DF nie istnieje.
2. Router, dla którego pakiet jest za duży, odrzuca go i odsyła komunikat ICMP z MTU następnego łącza.
3. Nadawca zmniejsza pakiety do podanej wartości. Jeśli dalej jest łącze z jeszcze mniejszym MTU, proces się powtarza.

```mermaid
sequenceDiagram
    participant K as Komputer (MTU 1500)
    participant R as Router (dalej MTU 1492)
    participant S as Serwer
    K->>R: pakiet 1500 B, DF=1
    R-->>K: ICMP: pakiet za duży, MTU 1492
    K->>R: pakiet 1492 B, DF=1
    R->>S: pakiet 1492 B, DF=1
```

>[!warning] Zablokowane ICMP i „zawieszające się” połączenia
>Jeśli zapora blokuje komunikaty „pakiet za duży”, nadawca nie wie, że ma zmniejszyć pakiety. Objaw jest mylący: `ping` działa i połączenie TCP się nawiązuje, bo korzystają z małych pakietów, ale strona się nie wczytuje, a przesyłanie pliku staje, bo duże pakiety przepadają (*black hole*).

>[!example] Sprawdzanie MTU poleceniem ping
>Ping z zakazem fragmentacji i rosnącym rozmiarem danych pokazuje, jaki pakiet jeszcze przechodzi:
>- Windows: `ping -f -l 1472 203.0.113.10`
>- Linux: `ping -M do -s 1472 203.0.113.10`
>
>Podaje się rozmiar samych danych, bez nagłówków: 1472 + 8 (ICMP) + 20 (IPv4) = **1500** bajtów. W IPv6 nagłówek ma 40 bajtów, więc dla tego samego MTU będzie to 1452.

>[!info]- PMTUD bez ICMP
>Zapory często blokują ICMP, dlatego powstała odmiana **PLPMTUD** (*Packetization Layer PMTUD*). Protokół transportowy, np. TCP, sam próbuje pakietów o różnych rozmiarach i sprawdza, które zostały potwierdzone. Komunikaty ICMP nie są wtedy potrzebne.

## ICMPv4 a ICMPv6
---
W IPv4 ICMP jest protokołem pomocniczym, a w IPv6 przejął zadania kilku osobnych protokołów i bez niego sieć nie działa:
 
| Cecha                                | ICMPv4                               | ICMPv6                                                               |
| ------------------------------------ | ------------------------------------ | -------------------------------------------------------------------- |
| numer protokołu w nagłówku IP        | 1                                    | 58                                                                   |
| numeracja typów                      | bez podziału na grupy                | 0-127: błędy, 128-255: informacyjne                                  |
| pakiet za duży                       | typ 3, kod 4                         | osobny typ 2                                                         |
| ustalanie adresu MAC                 | osobny protokół [[ARP]]              | [[IPv6#NDP - Neighbor Discovery Protocol\|NDP]] - komunikaty NS i NA |
| automatyczna konfiguracja            | osobny protokół [[DHCP]]             | komunikaty RS i RA (SLAAC), ewentualnie DHCPv6                       |
| członkostwo w grupach multicast      | osobny protokół [[IGMP]]             | MLD - część ICMPv6                                                   |
| suma kontrolna obejmuje              | tylko komunikat ICMP                 | komunikat i adresy IP, bo nagłówek IPv6 nie ma własnej sumy          |
| skutek zablokowania całego protokołu | nie działa `ping`, `tracert` i PMTUD | nie działa komunikacja w sieci lokalnej                              |
 
>[!info] IGMP to nie ICMP
>**IGMP** (*Internet Group Management Protocol*) ma podobny skrót, ale inne zadanie: hosty IPv4 zgłaszają nim routerowi, do których grup [[IPv4#Rodzaje transmisji|multicast]] należą, np. przy odbieraniu telewizji IP. Nie zgłasza błędów i nie służy do diagnostyki.

## ICMP na zaporze
---
Blokowanie całego ICMP „dla bezpieczeństwa” psuje więcej, niż chroni. Lepiej filtrować wybrane komunikaty:
 
| Komunikat                                 | Zalecenie                              | Dlaczego                                                                           |
| ----------------------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------- |
| cel nieosiągalny, pakiet za duży          | Przepuszczać.                          | Bez nich nie działa PMTUD, a programy czekają na odpowiedź zamiast od razu zgłosić błąd. |
| przekroczony czas                         | Przepuszczać.                          | Bez niego nie działa `tracert`.                                                    |
| żądanie i odpowiedź echa                  | Przepuszczać w sieci lokalnej, z Internetu można ograniczyć. | Ułatwia diagnostykę. Blokada utrudnia wykrycie hosta, ale go nie zabezpiecza. |
| przekierowanie                            | Zwykle blokować lub ignorować.         | Fałszywym komunikatem atakujący może skierować ruch przez swój komputer.           |
| NS, NA, RS, RA (tylko IPv6)               | Zawsze przepuszczać w sieci lokalnej.  | Bez nich hosty IPv6 nie ustalą adresów MAC ani bramy domyślnej.                     |
 
Żądania echa można też wykorzystać do zalania hosta ruchem (*ping flood*, zobacz [[Zagrożenia sieciowe]]). Ochroną jest ograniczenie liczby komunikatów na sekundę, a nie blokada całego protokołu.

## Częste pomyłki
---
- **„Trzeba otworzyć port dla pinga”** - ICMP nie używa portów. W zaporze przepuszcza się protokół ICMP i jego typ, np. żądanie echa.
- **ICMP w warstwie transportowej** - komunikaty są przenoszone w pakietach IP tak jak TCP i UDP, ale ICMP nie przesyła danych aplikacji. Należy do warstwy sieciowej.
- **„Ping działa, więc usługa działa”** - `ping` sprawdza tylko warstwy 1-3. Serwer WWW może być wyłączony, mimo że host odpowiada (zobacz [[Modele odniesienia#Diagnozowanie warstwami]]).
- **TTL jako czas** - mimo nazwy (*Time To Live*) to licznik routerów, a nie sekund.
- **TTL z wyniku pinga jako liczba routerów** - to wartość, która **pozostała**. Liczbę routerów daje dopiero odjęcie jej od wartości początkowej.
- **Mylenie ICMP z IGMP** - ICMP służy do diagnostyki i zgłaszania błędów, IGMP do obsługi grup multicast.
 
## Zobacz też
---
- [[IPv4]] i [[IPv6]] - protokoły, które obsługuje ICMP
- [[NDP]] - wykrywanie sąsiadów oparte na ICMPv6
- [[ARP]] - ustalanie adresów MAC w IPv4
- [[Routing]] - TTL, trasy i brama domyślna
- [[Polecenia diagnostyczne]] - opcje `ping`, `tracert` i innych poleceń
- [[Wireshark]] - podgląd komunikatów ICMP w ruchu sieciowym
 
## Źródła
---
- RFC Editor - RFC 792, Internet Control Message Protocol (budowa i typy ICMPv4): https://www.rfc-editor.org/rfc/rfc792
- RFC Editor - RFC 1122, Requirements for Internet Hosts (kiedy nie wysyła się komunikatów o błędach): https://www.rfc-editor.org/rfc/rfc1122
- RFC Editor - RFC 4443, ICMPv6 (budowa i typy ICMPv6): https://www.rfc-editor.org/rfc/rfc4443
- IANA - ICMP Parameters (typy i kody ICMPv4): https://www.iana.org/assignments/icmp-parameters/icmp-parameters.xhtml
- RFC Editor - RFC 1191, Path MTU Discovery (PMTUD w IPv4): https://www.rfc-editor.org/rfc/rfc1191
- RFC Editor - RFC 8201, Path MTU Discovery for IP version 6 (PMTUD w IPv6, black hole, PLPMTUD): https://www.rfc-editor.org/rfc/rfc8201
- RFC Editor - RFC 4890, Recommendations for Filtering ICMPv6 Messages in Firewalls (ICMPv6 na zaporze): https://www.rfc-editor.org/rfc/rfc4890
- RFC Editor - RFC 5508, NAT Behavioral Requirements for ICMP (ICMP a PAT): https://www.rfc-editor.org/rfc/rfc5508
- RFC Editor - RFC 9776, Internet Group Management Protocol, Version 3 (zadanie IGMP): https://www.rfc-editor.org/rfc/rfc9776
- Microsoft Learn - ping (domyślne wartości i opcje): https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping
- Microsoft Learn - tracert (działanie i domyślne wartości): https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tracert
- man7.org - ping(8) (domyślne wartości i opcje w Linuksie): https://man7.org/linux/man-pages/man8/ping.8.html
- man7.org - traceroute(8) (działanie i domyślne wartości w Linuksie): https://man7.org/linux/man-pages/man8/traceroute.8.html
- RIPE Labs - Ping and Traceroute (priorytet ICMP na routerach, droga powrotna): https://labs.ripe.net/author/ggm/ping-and-traceroute
- JumpCloud - What Is Time-to-Live (domyślne wartości TTL): https://jumpcloud.com/blog/what-is-time-to-live-ttl
