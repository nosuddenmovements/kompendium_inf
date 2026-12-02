---
title: BGP
tags:
  - todo
  - bgp
  - routing
---

**BGP (Border Gateway Protocol)** to zewnętrzny protokół routingu (Exterior Gateway Protocol) typu path-vector. Jest to podstawowy protokół umożliwiający wymianę informacji o trasach i osiągalności sieci pomiędzy różnymi [systemami autonomicznymi](Routing.md) (AS). BGP-4 (obecna wersja) stanowi fundament działania współczesnego Internetu.


---
## Kluczowe cechy BGP

- Aktualizacje przesyłane są przez port **TCP** o numerze 179 (niezawodna transmisja).
- Protokół wektora ścieżki **Path Vector** - przekazuje pełną ścieżkę w atrybucie **AS-PATH** (zapobiega pętlom).
- Pełna tablica routingu wymieniana tylko przy nawiązaniu sesji; później tylko aktualizacje (*incremental updates*).
- Sesje BGP są utrzymywane przez wiadomości typu „*keepalive*” (domyślnie co 60 s).
- Obsługuje CIDR, VLSM, agregację tras i Multiprotocol Extensions (MP-BGP) dla IPv6, VPN, multicast itp.
- Skalowalność: obecnie obsługuje setki tysięcy prefiksów (tabele BGP w rdzeniu Internetu > 900 000 wpisów).
- Długi czas konwergencji w porównaniu do IGP (pobieranie pełnej tablicy może trwać godziny).

---
## Typy sesji BGP

- **eBGP (external BGP)** — sesje między różnymi AS-ami (routery brzegowe).
- **iBGP (internal BGP)** — sesje wewnątrz jednego AS (rozprowadzanie informacji między routerami wewnętrznymi).

Różnice w propagacji tras:
- Trasy z eBGP są rozgłaszane do wszystkich peerów (iBGP i eBGP).
- Trasy z iBGP nie są rozgłaszane do innych iBGP (wymaga full-mesh lub Route Reflectorów / Confederations).

---
## Atrybuty ścieżki BGP

Każdy zestaw ścieżek (tras) przesyłanych przez BGP opisywany jest zestawem atrybutów. Pozwalają one na większą elastyczność i podejmowanie złożonych decyzji dotyczących wyboru najlepszej trasy. Atrybuty BGP są przenoszone w komunikatach aktualizacyjnych (UPDATE) protokołu BGP.

BGP definiuje następujące rodzaje atrybutów ścieżki:

- **standardowe** (*well-known*) lub niestandardowe. Atrybuty standardowe muszą być rozumiane przez wszystkie implementacje BGP.
- **obowiązkowe** lub **opcjonalne**. Niektóre ze standardowych atrybutów są obowiązkowe, tzn. muszą być podane w opisie ścieżki. Wszystkie atrybuty niestandardowe są opcjonalne.
- **przechodnie** lub **nieprzechodnie**. Atrybut przechodni jest przekazywany dalej do innych routerów BGP. Wszystkie parametry standardowe są przechodnie. Atrybuty opcjonalne mogą być przechodnie (wówczas router jest zobowiązany przekazać atrybut do innych routerów, nawet jeżeli jego implementacja protokołu go nie interpretuje) lub nieprzechodnie (wówczas atrybut może zostać zignorowany).


| Nazwa atrybutu                                                              | Kategoria atrybutu               | Opis                                                                                                                                                                                                                                                                                                                                                           |
| --------------------------------------------------------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ORIGIN (Pochodzenie)                                                        | **Standardowy,<br>obowiązkowy**  | Atrybut określa źródło ścieżki; może przybrać jedną z trzech następujących wartości:<br><br>    IGP – pochodzący z wewnątrz danego systemu autonomicznego.<br>    EGP – otrzymany z EGP (ang. External Gateway Protocol, protokół bramy zewnętrznej).<br>    Niepełny (ang. incomplete) – trasa BGP zostaje wykryta przez redystrybucję lub routery statyczne. |
| AS_PATH                                                                     | **Standardowy,<br>obowiązkowy**  | Opisuje ciąg systemów autonomicznych, będących ścieżką do docelowej sieci IP.                                                                                                                                                                                                                                                                                  |
| NEXT_HOP (Następny skok)                                                    | **Standardowy,<br>obowiązkowy**  | #todo                                                                                                                                                                                                                                                                                                                                                          |
| MULTI_EXIT_DISC (Multi Exit <br>Discriminator, Wyróżnik <br>wielowyjściowy) | Niestandardowy, <br>nieprzenośny | Informuje routery równorzędne BGP w innych systemach autonomicznych o ścieżce, którą należy podążać do AS w przypadku istnienia wielu połączonych systemów autonomicznych. Preferowana jest niższa wartość MED.                                                                                                                                                |
| LOCAL_PREF <br>(Lokalna preferencja)                                        | **Standardowy**, <br>opcjonalny  | Wskazuje preferowaną ścieżkę wyjścia z danego AS. Wyższa lokalna preferencja jest zawsze lepsza.                                                                                                                                                                                                                                                               |
| ATOMIC_AGGREGATE <br>(Niepodzielny agregat)                                 | **Standardowy**, <br>opcjonalny  | Informuje routery BGP, że dokonana została agregacja tras. Nieużywany przy wyborze routera.                                                                                                                                                                                                                                                                    |
| AGGREGATOR (Agregator)                                                      | Niestandardowy, <br>przenośny    | Identyfikator routera odpowiedzialnego za agregację; nie używany przy wyborze routera.                                                                                                                                                                                                                                                                         |
| COMMUNITY (Okolica)                                                         | Niestandardowy, <br>przenośny    | Pozwala na znakowanie tras i użycie grup tras o takich samych cechach charakterystycznych.<br><br>ISP zwykle znakuje ruch od klientów oraz niektóre grupy prefiksów.                                                                                                                                                                                           |
| ORIGINATOR_ID (Identyfikator <br>źródła)                                    | Opcjonalny, <br>nieprzenośny     | Służy zapobieganiu powstawaniu pętli.                                                                                                                                                                                                                                                                                                                          |
| Cluster list (Lista klastrów)                                               | Opcjonalny, <br>nieprzenośny     | Lista używana w środowisku route reflectorów. Używana do zapobiegania pętli.                                                                                                                                                                                                                                                                                   |

---
## Algorytm wyboru najlepszej ścieżki

BGP z założenia pracuje w sieciach redundantnych, gdzie istnieje kilka możliwości osiągnięcia sieci docelowej. Gdy protokół BGP otrzyma wiele ścieżek do konkretnego celu w zdalnej sieci, musi wybrać najlepszą ścieżkę. Atrybuty są sprawdzane po kolei, jeżeli dany atrybut ma taką samą wartość we wszystkich ścieżkach (opcjach dojścia do prefiksu), to porównywany jest kolejny atrybut.

BGP zawsze propaguje najlepszą ścieżkę do wszystkich routerów równorzędnych.

Algorytm wyboru trasy stosowany przez routery Cisco:
1. Preferuj najwyższą wagę (ang. _WEIGHT_, lokalny parametr routingu BGP specyficzny dla Cisco, nie przesyłany do innych routerów)
2. Preferuj najwyższy LOCAL_PREF,
3. Preferuj trasy ogłoszone lokalnie przez komendę network lub redistribute.
4. Preferuj ścieżkę z krótszym AS_PATH (mniejsza liczba systemów autonomicznych w ścieżce).
5. Preferuj niższy ORIGIN.
6. Preferuj niższy MED.
7. Preferuj ścieżki z eBGP nad iBGP.
8. Preferuj ścieżki, gdzie koszt IGP do BGP next-hopa jest niższy.
9. Jeżeli włączony jest BGP multipath to zainstaluj trasę w tablicy routingu.
10. Preferuj starszą ścieżkę (otrzymaną wcześniej).
11. Preferuj ścieżkę, która ma niższy router-id.
12. Preferuj ścieżkę, która przyszła od sąsiada (neighbor) z niższym adresem IP.