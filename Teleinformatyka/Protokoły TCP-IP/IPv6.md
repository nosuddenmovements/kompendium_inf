---
title: IPv6
aliases:
  - Adresacja IPv6
tags:
  - ipv6
  - level/intermediate
draft: false
---
%%
Prefix Delegation (DHCPv6-PD) i delegacja prefiksów
Routing IPv6 (np. trasa domyślna ::/0, OSPFv3, BGP/statyczny)
NDP szerzej (NUD / PMTUD / Privacy Extensions)
Adresy tymczasowe (Privacy Extensions, RFC 4941 / RFC 8981)
Bezpieczeństwo IPv6 w sieci lokalnej (RA Guard / NDP spoofing)
%%

**IPv6** (*Internet Protocol version 6*) to następca [[IPv4]]. Powstał głównie dlatego, że 32-bitowa przestrzeń adresów IPv4 (ok. 4,3 mld adresów) okazała się za mała, a doraźne rozwiązania, takie jak [[NAT i PAT|NAT]], komplikują działanie sieci. Adres IPv6 ma **128 bitów** - adresów jest tak dużo, że każde urządzenie może mieć własny adres publiczny i NAT przestaje być potrzebny.
 
IPv4 i IPv6 to osobne protokoły - nie są ze sobą zgodne i działają w sieci równolegle (zobacz [[#Współistnienie z IPv4]]).
 
## Zapis adresu
---
Adres IPv6 zapisuje się w systemie **szesnastkowym** (cyfry 0-9 i litery a-f; jedna cyfra szesnastkowa to 4 bity) jako **8 grup po 4 cyfry**, oddzielonych dwukropkami. Każda grupa ma 16 bitów.
 
```
2001:0db8:0000:0000:0000:ff00:0042:8329
```
 
### Skracanie
 
Pełny zapis jest długi, dlatego stosuje się dwie zasady skracania:
 
1. **Zera wiodące w grupie można pominąć** - `0db8` → `db8`, `0042` → `42`, `0000` → `0`. Pomija się tylko zera **na początku** grupy: `ff00` zostaje bez zmian.
2. **Jeden ciąg kolejnych grup zerowych można zastąpić `::`** - i to tylko **raz** w adresie. Gdyby `::` wystąpiło dwa razy, nie dałoby się ustalić, ile grup zer kryje się pod każdym z nich.
 
>[!example] Skracanie krok po kroku
>```
>Pełny zapis:          2001:0db8:0000:0000:0000:ff00:0042:8329
>Bez zer wiodących:    2001:db8:0:0:0:ff00:42:8329
>Z ::                  2001:db8::ff00:42:8329
>```
 
Zasady zapisu zalecane przez RFC 5952, które warto stosować:
- `::` zastępuje **najdłuższy** ciąg grup zerowych; przy dwóch równie długich - **pierwszy** z nich,
- `::` nie zastępuje pojedynczej grupy zerowej - zapisuje się ją jako `0`,
- litery pisze się małe.
 
| Pełny zapis                                  | Skrócony                     |
| -------------------------------------------- | ---------------------------- |
| `2001:0db8:0000:0001:0000:0000:0000:0001`    | `2001:db8:0:1::1`            |
| `2001:0db8:0000:0000:0001:0000:0000:0001`    | `2001:db8::1:0:0:1` - dwa ciągi po 2 grupy, skracany pierwszy |
| `fe80:0000:0000:0000:0a00:27ff:fe4e:66a1`    | `fe80::a00:27ff:fe4e:66a1`   |
| `ff02:0000:0000:0000:0000:0000:0000:0001`    | `ff02::1`                    |
| `0000:0000:0000:0000:0000:0000:0000:0001`    | `::1`                        |
 
### Rozwijanie
 
Aby odtworzyć pełny adres, dopisuje się zera wiodące do każdej grupy, a w miejsce `::` wstawia tyle grup `0000`, ile brakuje do ośmiu.
 
>[!example] Rozwiń adres `2001:db8:0:a::5:0`
>1. Widoczne grupy: `2001`, `db8`, `0`, `a`, `5`, `0` - jest ich 6, więc `::` zastępuje **2** grupy.
>2. Wynik: `2001:0db8:0000:000a:0000:0000:0005:0000`
 
>[!info] Adres IPv6 w adresie strony
>W adresach URL adres IPv6 ujmuje się w nawiasy kwadratowe, bo dwukropek oddziela w nich port: `http://[2001:db8::1]:8080/`.
 
## Prefiks i podział adresu
---
Część sieciową adresu IPv6 określa się **prefiksem** w zapisie CIDR, tak jak w IPv4: `2001:db8:abcd:12::1/64`. Maski w postaci dziesiętnej (jak 255.255.255.0) w IPv6 nie ma.
 
Typowy podział globalnego adresu IPv6:
 
```
| prefiks od dostawcy (48 bitów) | podsieć (16 bitów) | identyfikator interfejsu (64 bity) |
  2001:0db8:abcd                   0012                 0000:0000:0000:0001
|<-------------- prefiks sieci /64 ------------------>|
```
 
- **Identyfikator interfejsu** (*interface ID*) - ostatnie **64 bity**, odpowiednik części hosta. Podsieć w sieci lokalnej ma standardowo prefiks **/64** - automatyczna konfiguracja adresów (SLAAC) działa tylko z takim prefiksem.
- **Podsieć** - bity między prefiksem od dostawcy a identyfikatorem interfejsu. Przy prefiksie /48 jest ich 16, co daje 65 536 podsieci /64 dla jednej organizacji.
- **Prefiks od dostawcy** - dostawcy Internetu przydzielają klientom zwykle prefiks /48 lub /56 (256 podsieci /64), czasem /64.
 
>[!info] Delegacja prefiksu (DHCPv6-PD)
>Router klienta otrzymuje od dostawcy nie pojedynczy adres, lecz cały prefiks - mechanizmem **delegacji prefiksu** (*Prefix Delegation*), będącym częścią [[DHCP|DHCPv6]]. Router prosi serwer dostawcy o prefiks (np. `2001:db8:ab00::/56`), a następnie sam wydziela z niego podsieci /64 dla swoich sieci lokalnych lub VLAN-ów (`2001:db8:ab00:1::/64`, `2001:db8:ab00:2::/64`...) i ogłasza je hostom w komunikatach RA. Zmiana prefiksu przez dostawcę zmienia więc adresy wszystkich urządzeń w sieci.
 
W IPv6 nie liczy się hostów w podsieci - podsieć /64 ma 2⁶⁴ adresów, czyli więcej, niż kiedykolwiek będzie urządzeń. Podział na podsieci sprowadza się do numerowania kolejnych sieci /64.
 
## Rodzaje adresów
---
IPv6 ma trzy rodzaje adresów:
 
| Rodzaj        | Odbiorca                                                                                 |
| ------------- | ---------------------------------------------------------------------------------------- |
| **unicast**   | jeden interfejs                                                                          |
| **multicast** | wszystkie interfejsy w grupie                                                            |
| **anycast**   | najbliższy (według routingu) z kilku interfejsów o tym samym adresie - np. serwery DNS   |
 
**W IPv6 nie ma rozgłoszeń (broadcast).** Ich zadania przejęły adresy multicast - np. zamiast rozgłoszenia do wszystkich hostów stosuje się grupę `ff02::1`.
 
### Zakresy adresów
 
| Zakres          | Rodzaj adresu                         | Odpowiednik w IPv4         | Zastosowanie                                                       |
| --------------- | ------------------------------------- | -------------------------- | ------------------------------------------------------------------ |
| `2000::/3`      | **globalny** (*Global Unicast*, GUA)  | adres publiczny            | adresy osiągalne w Internecie; w praktyce zaczynają się od `2` lub `3` |
| `fe80::/10`     | **lokalny dla łącza** (*link-local*)  | APIPA (169.254.0.0/16)     | komunikacja tylko w obrębie jednej sieci lokalnej; nie jest przekazywany przez routery |
| `fc00::/7` (w praktyce `fd00::/8`) | **unikalny lokalny** (*Unique Local*, ULA) | adresy prywatne (RFC 1918) | sieci wewnętrzne, nie są przekazywane w Internecie |
| `::1/128`       | pętla zwrotna (*loopback*)            | 127.0.0.1                  | komunikacja z samym sobą                                           |
| `::/128`        | adres nieokreślony                    | 0.0.0.0                    | host, który nie ma jeszcze adresu                                  |
| `ff00::/8`      | **multicast**                         | 224.0.0.0/4                | grupy odbiorców                                                    |
| `2001:db8::/32` | adresy do dokumentacji                | 192.0.2.0/24 itp.          | przykłady w materiałach - jak w tej notatce                        |
| `::ffff:0:0/96` | adres IPv4 zapisany jako IPv6         | -                          | np. `::ffff:192.0.2.1` - używany wewnątrz systemów obsługujących oba protokoły |
| `64:ff9b::/96`  | NAT64                                 | -                          | dostęp do serwerów IPv4 z sieci tylko IPv6 (zobacz [[NAT i PAT#NAT64]]) |
 
>[!attention] Wiele adresów na jednym interfejsie
>W IPv6 interfejs ma zwykle **kilka adresów jednocześnie**: zawsze adres link-local (`fe80::...`), a do tego jeden lub więcej adresów globalnych lub ULA. Adres link-local powstaje automatycznie na każdym interfejsie z włączonym IPv6, nawet bez routera i serwera DHCP.
 
### Ważniejsze adresy multicast
 
| Adres          | Grupa                                                                |
| -------------- | -------------------------------------------------------------------- |
| `ff02::1`      | wszystkie urządzenia w sieci lokalnej (zastępuje rozgłoszenie)       |
| `ff02::2`      | wszystkie routery w sieci lokalnej                                   |
| `ff02::1:ffxx:xxxx` | *solicited-node* - grupa wyznaczana z 24 ostatnich bitów adresu; używana przez NDP zamiast rozgłoszeń ARP |
| `ff02::5`, `ff02::6` | routery [[OSPF]] (OSPFv3)                                      |
| `ff02::1:2`    | serwery i agenci przekazujący DHCPv6                                 |
 
Prefiks `ff02::` oznacza zasięg lokalny dla łącza - takie pakiety nie opuszczają sieci lokalnej.
 
## Identyfikator interfejsu
---
64-bitowy identyfikator interfejsu może powstać na kilka sposobów:
 
| Sposób                    | Opis                                                                         |
| ------------------------- | ---------------------------------------------------------------------------- |
| **EUI-64**                | wyznaczany z [[adres MAC\|adresu MAC]] karty sieciowej                       |
| **losowy**                | generowany przez system - domyślny w Windows, Androidzie, iOS i większości dystrybucji Linux z pulpitem |
| **ręczny**                | wpisany przez administratora, np. `::1` dla routera                          |
| **z serwera DHCPv6**      | przydzielony przez serwer                                                    |
 
### EUI-64
 
Adres MAC ma 48 bitów, a identyfikator interfejsu - 64. EUI-64 uzupełnia brakujące 16 bitów:
 
1. Podziel adres MAC na połowy i wstaw między nie `ff:fe`.
2. Odwróć **siódmy bit** pierwszego bajtu (bit U/L - określa, czy adres jest globalnie unikalny).
 
>[!example] MAC `00:1a:2b:3c:4d:5e`
>1. Wstawienie `ff:fe`: `00:1a:2b:` **`ff:fe`** `:3c:4d:5e`
>2. Pierwszy bajt `00` = `00000000` → po odwróceniu 7. bitu `00000010` = `02`
>3. Identyfikator: `021a:2bff:fe3c:4d5e`
>4. Adres link-local: `fe80::21a:2bff:fe3c:4d5e`
 
Identyfikator EUI-64 jest stały i zawiera adres MAC, więc urządzenie można rozpoznać w każdej sieci, z którą się łączy - na przykład śledzić, gdzie bywa laptop. Z tego powodu systemy operacyjne domyślnie używają identyfikatorów losowych (zobacz niżej). EUI-64 spotyka się głównie na routerach, przełącznikach i części serwerów Linux.
 
### Adresy stabilne i tymczasowe
 
Zamiast EUI-64 systemy tworzą adresy z losowymi identyfikatorami dwóch rodzajów (tzw. *Privacy Extensions*):
 
| Adres                              | Identyfikator                                                                 | Zastosowanie                                                     |
| ---------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **stabilny** (*stable privacy*, RFC 7217) | losowy, ale stały w danej sieci - po ponownym połączeniu z tą samą siecią jest taki sam, w innej sieci inny | połączenia przychodzące, np. gdy host udostępnia usługę |
| **tymczasowy** (*temporary*, RFC 8981) | losowy, zmieniany co pewien czas (zwykle co dobę); stary adres przez jakiś czas obsługuje jeszcze trwające połączenia | połączenia wychodzące, np. przeglądanie stron - utrudnia śledzenie użytkownika |
 
Komputer w sieci z IPv6 ma więc zwykle co najmniej trzy adresy: link-local, stabilny globalny i tymczasowy globalny. Adresy tymczasowe Windows oznacza w wyniku `ipconfig` jako *Tymczasowy adres IPv6*, a Linux w wyniku `ip -6 a` słowem `temporary`.
 
## Automatyczna konfiguracja adresów
---
Host IPv6 może uzyskać adres na trzy sposoby. O tym, który obowiązuje w sieci, decyduje router - w komunikatach **Router Advertisement** (RA) przekazuje prefiks sieci i flagi określające sposób konfiguracji.
 
| Sposób                    | Adres                                    | Inne ustawienia (DNS)                   | Flagi w RA     |
| ------------------------- | ---------------------------------------- | --------------------------------------- | -------------- |
| **SLAAC**                 | host tworzy sam: prefiks z RA + identyfikator interfejsu | z komunikatu RA (opcja RDNSS)  | M=0, O=0       |
| **bezstanowy DHCPv6** (SLAAC + DHCPv6) | host tworzy sam (SLAAC)     | z serwera [[DHCP\|DHCPv6]]              | M=0, O=1       |
| **stanowy DHCPv6**        | przydziela serwer DHCPv6                 | z serwera DHCPv6                        | M=1            |
 
**SLAAC** (*Stateless Address Autoconfiguration*) - host wysyła zapytanie *Router Solicitation*, router odpowiada komunikatem RA z prefiksem (np. `2001:db8:abcd:12::/64`), a host dopisuje do niego własny identyfikator interfejsu. Nie jest do tego potrzebny żaden serwer.
 
>[!attention] Brama domyślna zawsze z RA
>Niezależnie od sposobu konfiguracji adresu, **bramę domyślną** host poznaje z komunikatu RA - DHCPv6 nie przekazuje bramy. Bramą jest adres **link-local** routera (`fe80::...`), a nie jego adres globalny. Bez komunikatów RA host nie ma bramy domyślnej, nawet jeśli dostał adres z serwera DHCPv6.
 
Nie wszystkie systemy obsługują każdy sposób - np. Android nie obsługuje stanowego DHCPv6 i w sieci bez SLAAC nie uzyska adresu IPv6.
 
## NDP - Neighbor Discovery Protocol
---
**NDP** zastępuje w IPv6 protokół [[ARP]] i wykonuje kilka dodatkowych zadań. Działa na protokole **ICMPv6**, z użyciem adresów multicast zamiast rozgłoszeń.
 
| Komunikat                       | Zadanie                                                                    |
| ------------------------------- | -------------------------------------------------------------------------- |
| *Router Solicitation* (RS)      | host pyta routery o konfigurację sieci                                     |
| *Router Advertisement* (RA)     | router ogłasza prefiks, bramę i sposób konfiguracji - okresowo i w odpowiedzi na RS |
| *Neighbor Solicitation* (NS)    | pytanie o adres MAC dla adresu IPv6 (jak zapytanie ARP) oraz sprawdzanie, czy adres nie jest zajęty |
| *Neighbor Advertisement* (NA)   | odpowiedź z adresem MAC (jak odpowiedź ARP)                                |
| *Redirect*                      | router wskazuje hostowi lepszą bramę do danego celu                        |
 
**DAD** (*Duplicate Address Detection*) - zanim host zacznie używać nowego adresu, wysyła komunikat NS z pytaniem o ten adres. Jeśli ktoś odpowie, adres jest zajęty i nie zostanie użyty.
 
>[!warning] Nie blokuj ICMPv6
>W IPv4 zablokowanie ICMP psuje `ping`, `tracert` i wykrywanie MTU ścieżki (zobacz [[ICMP#Wykrywanie MTU ścieżki - PMTUD]]), ale sieć nadal działa. W IPv6 przez ICMPv6 działają też NDP i autokonfiguracja - zablokowanie całego ICMPv6 uniemożliwia działanie sieci.
 
>[!attention] Fałszywe komunikaty RA
>Komunikaty NDP nie są uwierzytelniane - każde urządzenie w sieci lokalnej może wysłać komunikat RA i podać się za router. Hosty przyjmą wtedy fałszywy prefiks lub bramę, a ruch może trafić do atakującego. Zdarza się to też przypadkiem, np. gdy komputer z włączonym udostępnianiem połączenia zaczyna rozsyłać RA. Ochroną jest funkcja przełączników **RA Guard**, która przepuszcza komunikaty RA tylko z portów prowadzących do prawdziwych routerów - podobnie jak DHCP snooping chroni przed fałszywym serwerem [[DHCP]] w IPv4.
 
## Nagłówek IPv6
---
Nagłówek IPv6 jest prostszy od nagłówka IPv4 - ma stały rozmiar **40 bajtów** i mniej pól.
 
| Pole                     | Rozmiar  | Znaczenie                                                             |
| ------------------------ | -------- | --------------------------------------------------------------------- |
| wersja                   | 4 bity   | wartość 6                                                             |
| klasa ruchu (*Traffic Class*) | 8 bitów | priorytet pakietu na potrzeby QoS                                  |
| etykieta przepływu (*Flow Label*) | 20 bitów | oznaczenie pakietów należących do jednego strumienia danych   |
| długość danych           | 16 bitów | długość danych za nagłówkiem                                          |
| następny nagłówek (*Next Header*) | 8 bitów | co jest dalej: TCP, UDP, ICMPv6 lub nagłówek rozszerzający   |
| limit przeskoków (*Hop Limit*) | 8 bitów | odpowiednik TTL - zmniejszany przez każdy router                 |
| adres źródłowy           | 128 bitów |                                                                      |
| adres docelowy           | 128 bitów |                                                                      |
 
Dodatkowe funkcje (np. fragmentacja, szyfrowanie IPsec) przenoszą opcjonalne **nagłówki rozszerzające**, dołączane tylko wtedy, gdy są potrzebne.
 
Routery IPv6 **nie fragmentują** pakietów. Gdy pakiet jest za duży dla kolejnego łącza, router odrzuca go i odsyła nadawcy komunikat ICMPv6 *Packet Too Big* z dopuszczalnym rozmiarem. Nadawca zmniejsza pakiety - ten mechanizm to **wykrywanie MTU ścieżki** (PMTUD, zobacz [[ICMP]]).
 
## Routing IPv6
---
[[Routing]] w IPv6 działa na tych samych zasadach co w IPv4 - router wybiera trasę o najdłuższym pasującym prefiksie. Różnice:
 
- **trasa domyślna** to `::/0` (odpowiednik `0.0.0.0/0`),
- **następnym skokiem** (*next hop*) jest zwykle adres **link-local** sąsiedniego routera, a nie jego adres globalny,
- protokoły routingu mają osobne wersje dla IPv6: RIPng, [[OSPF|OSPFv3]], EIGRP dla IPv6 oraz rozszerzenie BGP (MP-BGP).
 
Na części urządzeń (np. routerach Cisco i Linuksie pełniącym rolę routera) przekazywanie pakietów IPv6 jest domyślnie wyłączone i trzeba je włączyć osobno.
 
## IPv4 a IPv6
---
 
| Cecha                         | IPv4                                    | IPv6                                                 |
| ----------------------------- | --------------------------------------- | ---------------------------------------------------- |
| długość adresu                | 32 bity                                 | 128 bitów                                            |
| zapis                         | dziesiętny, kropki: `192.168.1.1`       | szesnastkowy, dwukropki: `2001:db8::1`               |
| maska                         | dziesiętna lub CIDR                     | tylko prefiks CIDR, w sieciach lokalnych /64         |
| rozgłoszenia                  | tak                                     | nie - zastąpione przez multicast                     |
| adresy na interfejsie         | zwykle jeden                            | kilka jednocześnie (link-local, globalny, tymczasowy) |
| automatyczna konfiguracja     | DHCP                                    | SLAAC lub DHCPv6                                     |
| adres MAC dla adresu IP       | [[ARP]]                                 | NDP (ICMPv6)                                         |
| NAT                           | powszechny                              | zbędny - każde urządzenie może mieć adres globalny    |
| nagłówek                      | 20-60 bajtów, z sumą kontrolną          | stałe 40 bajtów, bez sumy kontrolnej                 |
| fragmentacja                  | przez nadawcę i routery                 | tylko przez nadawcę; minimalne MTU łącza to 1280 bajtów |
 
>[!info] Bez NAT to nie znaczy bez ochrony
>W IPv6 urządzenia w sieci lokalnej mają adresy globalne, więc są potencjalnie osiągalne z Internetu. Ochronę zapewnia zapora na routerze, która domyślnie blokuje połączenia przychodzące - tak samo jak w IPv4 to zapora, a nie NAT, odpowiada za bezpieczeństwo.
 
## Współistnienie z IPv4
---
Przejście na IPv6 trwa od lat i obie wersje działają równolegle:
 
| Mechanizm             | Działanie                                                                              |
| --------------------- | -------------------------------------------------------------------------------------- |
| **dual stack**        | urządzenie ma jednocześnie adresy IPv4 i IPv6 i używa tego protokołu, który obsługuje druga strona (preferując IPv6) - najczęstsze rozwiązanie |
| **tunelowanie**       | pakiety IPv6 są przesyłane wewnątrz pakietów IPv4 przez sieć obsługującą tylko IPv4 (np. 6in4) |
| **translacja (NAT64)** | sieć działa tylko na IPv6, a dostęp do serwerów IPv4 zapewnia translacja (zobacz [[NAT i PAT#NAT64]]) |
 
## Sprawdzanie adresów
---
 
| Polecenie                                   | System   | Co pokazuje                                     |
| ------------------------------------------- | -------- | ----------------------------------------------- |
| `ip -6 a`                                   | Linux    | adresy IPv6 interfejsów                         |
| `ip -6 r`                                   | Linux    | tablica routingu IPv6 i brama domyślna          |
| `ip -6 neigh`                               | Linux    | sąsiedzi wykryci przez NDP (odpowiednik tablicy ARP) |
| `ipconfig`                                  | Windows  | adresy IPv4 i IPv6, w tym link-local i tymczasowe |
| `netsh interface ipv6 show neighbors`       | Windows  | sąsiedzi wykryci przez NDP                      |
| `ping -6 2001:db8::1`                       | oba      | test łączności po IPv6                          |
 
>[!tip] Ping na adres link-local
>Adres link-local jest ważny tylko na jednym łączu, a komputer z kilkoma kartami sieciowymi ma na każdej adres `fe80::`. Przy pingowaniu adresu link-local trzeba więc wskazać interfejs: `ping fe80::1%eth0` (Linux) lub `ping fe80::1%12` (Windows, numer interfejsu).
 
## Zadania
---
**Zadanie 1.** Skróć adres `2001:0db8:0000:0000:0000:0000:0000:0001`.
 
>[!success]- Rozwiązanie
>`2001:db8::1` - zera wiodące usunięte, sześć grup zerowych zastąpione `::`.
 
**Zadanie 2.** Skróć adres `2001:0db8:00a0:0000:0000:0000:0000:0000`.
 
>[!success]- Rozwiązanie
>`2001:db8:a0::` - w grupie `00a0` usuwa się tylko zera wiodące (zostaje `a0`), a pięć grup zerowych na końcu zastępuje `::`.
 
**Zadanie 3.** Rozwiń adres `fd12:3456:789a:1::25` do pełnej postaci.
 
>[!success]- Rozwiązanie
>Widocznych grup jest 5, więc `::` zastępuje 3 grupy: `fd12:3456:789a:0001:0000:0000:0000:0025`.
 
**Zadanie 4.** Który zapis jest niepoprawny: `2001:db8::5::1`, `2001:db8:0:0:5::1`, `::ffff:192.0.2.1`?
 
>[!success]- Rozwiązanie
>`2001:db8::5::1` - `::` występuje dwa razy, więc nie wiadomo, ile grup zer zastępuje każde z nich. Pozostałe są poprawne (ostatni to adres IPv4 zapisany jako IPv6).
 
**Zadanie 5.** Określ rodzaj adresów: `fe80::1`, `2a02:a31b:2::1`, `fd00::5`, `ff02::1`, `::1`.
 
>[!success]- Rozwiązanie
>- `fe80::1` - link-local
>- `2a02:a31b:2::1` - globalny (zaczyna się od `2`)
>- `fd00::5` - unikalny lokalny (ULA)
>- `ff02::1` - multicast, wszystkie urządzenia w sieci lokalnej
>- `::1` - pętla zwrotna
 
**Zadanie 6.** Wyznacz identyfikator interfejsu EUI-64 i adres link-local dla adresu MAC `08:00:27:4e:66:a1`.
 
>[!success]- Rozwiązanie
>1. Wstawienie `ff:fe`: `08:00:27:ff:fe:4e:66:a1`
>2. Pierwszy bajt `08` = `00001000` → odwrócenie 7. bitu: `00001010` = `0a`
>3. Identyfikator: `0a00:27ff:fe4e:66a1`, adres link-local: **`fe80::a00:27ff:fe4e:66a1`**
 
**Zadanie 7.** Organizacja otrzymała prefiks `2001:db8:abcd::/48`. Ile podsieci /64 może utworzyć i jaki prefiks będzie miała podsieć numer 5 (licząc od 0)?
 
>[!success]- Rozwiązanie
>64 − 48 = 16 bitów na podsieci → 2¹⁶ = **65 536** podsieci. Podsieć nr 5: **`2001:db8:abcd:5::/64`** - numer podsieci wpisuje się w czwartą grupę.
 
## Częste pomyłki
---
- **`::` użyte dwa razy** - dozwolone jest tylko jedno skrócenie ciągu grup zerowych.
- **Usuwanie zer na końcu grupy** - pomija się tylko zera wiodące: `0db8` → `db8`, ale `ff00` zostaje `ff00`.
- **Szukanie adresu rozgłoszeniowego** - w IPv6 nie ma rozgłoszeń.
- **Podsieć mniejsza niż /64 w sieci z hostami** - SLAAC wymaga prefiksu /64; mniejsze podsieci stosuje się tylko np. na łączach między routerami (/127).
- **Brak bramy przy stanowym DHCPv6** - bramę przekazuje router w komunikatach RA, nie serwer DHCPv6.
- **Blokowanie całego ICMPv6 na zaporze** - wyłącza NDP i autokonfigurację.
- **„Adres fe80:: to błąd konfiguracji”** - adres link-local jest na każdym interfejsie z IPv6 i jest potrzebny do działania sieci. W odróżnieniu od APIPA w IPv4 jego obecność nie oznacza problemu.
 
## Zobacz też
---
- [[IPv4]] - poprzednia wersja protokołu
- [[NAT i PAT]] - NAT64 i powody wprowadzenia IPv6
- [[DHCP]] - DHCPv6 jako uzupełnienie SLAAC
- [[ARP]] - odpowiednik NDP w IPv4
- [[Modele odniesienia]] - warstwa sieciowa
 
## Źródła
---
- https://pl.wikipedia.org/wiki/IPv6
- RFC 8200 - Internet Protocol, Version 6 (IPv6) Specification: https://www.rfc-editor.org/rfc/rfc8200
- RFC 4291 - IP Version 6 Addressing Architecture: https://www.rfc-editor.org/rfc/rfc4291
- RFC 5952 - A Recommendation for IPv6 Address Text Representation: https://www.rfc-editor.org/rfc/rfc5952
- RFC 4861 - Neighbor Discovery for IPv6: https://www.rfc-editor.org/rfc/rfc4861
- RFC 4862 - IPv6 Stateless Address Autoconfiguration: https://www.rfc-editor.org/rfc/rfc4862
- RFC 7217 - Stable and Opaque Interface Identifiers (Stable Privacy): https://www.rfc-editor.org/rfc/rfc7217
- RFC 8981 - Temporary Address Extensions for SLAAC: https://www.rfc-editor.org/rfc/rfc8981
- RFC 8415 - DHCPv6 (w tym Prefix Delegation): https://www.rfc-editor.org/rfc/rfc8415
