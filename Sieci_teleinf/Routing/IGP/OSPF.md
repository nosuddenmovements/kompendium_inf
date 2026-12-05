---
title: OSPF
tags:
  - routing
  - level/advanced
draft:
---
OSPF (_Open Shortest Path First_) to otwarty, standardowy protokół routingu wewnętrznego ([[IGP]]) typu [[Routing#Podział protokołów routingu|stanu łącza]] (_link-state_). Każdy router zna pełną mapę topologii swojego obszaru i sam oblicza na jej podstawie najkrótsze ścieżki algorytmem Dijkstry (SPF). Aktualizacje wysyła po wykryciu zmian topologii oraz okresowo odświeża ich zawartość. Dzięki temu szybko reaguje na awarie łączy.

OSPF działa bezpośrednio na IP (numer protokołu 89), bez TCP i UDP. Domyślny [[Routing#Pojęcia|dystans administracyjny]] tras OSPF wynosi **110**.

| Wersja | Zastosowanie                                   | RFC      |
| ------ | ---------------------------------------------- | -------- |
| OSPFv2 | IPv4                                           | RFC 2328 |
| OSPFv3 | IPv6 (w nowszych implementacjach również IPv4) | RFC 5340 |
## Działanie w skrócie
---
1. **Wykrywanie sąsiadów** - routery wysyłają pakiety _Hello_ i nawiązują relacje z sąsiadami na wspólnych łączach.
2. **Synchronizacja bazy** - sąsiedzi wymieniają ogłoszenia o stanie łączy (**LSA**). Każdy router w obszarze buduje z nich identyczną bazę **LSDB** (_Link-State Database_), czyli mapę topologii.
3. **Obliczenie tras** - każdy router uruchamia algorytm SPF, stawiając siebie jako korzeń drzewa, i wyznacza najtańszą ścieżkę do każdej sieci.
4. **Tablica routingu** - najlepsze trasy trafiają do [[Routing#Pojęcia|tablicy routingu]].

Po zmianie w topologii (np. awarii łącza) router wysyła nowe LSA, a wszystkie routery w obszarze ponownie przeliczają SPF.

## Router ID
---
Router ID (RID) to unikalny 32-bitowy identyfikator routera, zapisywany jak adres IPv4. Identyfikuje router w pakietach _Hello_, w LSDB i przy wyborze DR/BDR. Duplikat RID w domenie OSPF powoduje błędy w routingu.

Router wybiera RID w następującej kolejności:

1. RID wpisany ręcznie;
2. Najwyższy adres IPv4 spośród aktywnych interfejsów loopback;
3. Najwyższy adres IPv4 spośród aktywnych interfejsów fizycznych.

>[!attention] RID jest wybierany przy starcie procesu OSPF.
>Zmiana adresów lub ręczne wpisanie nowego RID zaczyna działać dopiero po restarcie procesu.
>
## Metryka
---
Metryką OSPF jest **koszt** interfejsu:

$$\text{Koszt} = \frac{\text{Przepustowość referencyjna (Reference BW)}}{\text{Przepustowość interfejsu (Interface BW)}}$$

Koszt **trasy** to suma kosztów **interfejsów wyjściowych** na drodze do sieci docelowej. Wygrywa trasa o najniższym koszcie całkowitym.

Domyślna przepustowość referencyjna wynosi 100 Mb/s, a koszt jest liczbą całkowitą nie mniejszą niż 1. W efekcie łącza 100 Mb/s, 1 Gb/s i 10 Gb/s mają ten sam koszt 1 i OSPF nie odróżnia szybszych łączy od wolniejszych.

| Przepustowość | Koszt (ref. 100 Mb/s) | Koszt (ref. 100 Gb/s) |
| ------------- | --------------------- | --------------------- |
| 10 Mb/s       | 10                    | 10 000                |
| 100 Mb/s      | 1                     | 1 000                 |
| 1 Gb/s        | 1                     | 100                   |
| 10 Gb/s       | 1                     | 10                    |

>[!attention] Zmiana przepustowości referencyjnej
>Przy domyślnej wartości 100 Mb/s wszystkie łącza od 100 Mb/s wzwyż mają koszt 1, dlatego w sieciach z szybszymi łączami przepustowość referencyjną się zwiększa. Trzeba ją ustawić jednakowo na wszystkich routerach w domenie OSPF - inaczej routery liczą koszty w różnych skalach i mogą wybierać nieoptymalne trasy.
## Algorytm Dijkstry (SPF)
---
Służy do znajdowania najkrótszych ścieżek z wybranego węzła do pozostałych węzłów w grafie o nieujemnych kosztach łączy. Algorytm wykorzystuje informacje zawarte w bazie danych stanu łącza (LSDB), która po procesie zalewania (floodingu) jest identyczna na wszystkich routerach w danym obszarze.

Router oblicza trasy na podstawie LSDB, stawiając siebie jako korzeń drzewa najkrótszych ścieżek. Algorytm stopniowo wyznacza najkrótsze ścieżki, wybierając w kolejnych iteracjach węzeł o najmniejszym znanym koszcie dojścia. Wybiera tę trasę, która ma najniższą sumaryczną metrykę (koszt).

>[!example] Przykład
>```mermaid
>graph LR
>	R1 -. Koszt: 3 .->PC2
>	PC1 --> SW1 -- 100 Mb/s --> R1
>	R1 -- 100 Mb/s --> R2 -- 100 Mb/s --> R3
>	R1 -- 10 Mb/s --x R3
>	R3 -- 100 Mb/s --> SW2 --> PC2 
>	R1 -. Koszt: 11 .->PC2
>```
>W tym przypadku router R1 wysyłając pakiet do R3 wybierze drogę przez router R2 ponieważ koszt w takim wypadku wynosi 3, a bezpośrednio do routera R3 koszt wynosi 11.

Po zakończeniu obliczeń najlepsze trasy (zawierające numer podsieci, maskę, interfejs wyjściowy i adres następnego skoku) są dodawane do tablicy routingu.
## Rodzaje pakietów OSPF
---

| Typ | Nazwa pakietu                     | Opis                                                               |
| --- | --------------------------------- | ------------------------------------------------------------------ |
| 1   | Hello                             | Wykrywanie sąsiadów, utrzymanie relacji, wybór DR/BDR.             |
| 2   | Database Description (DBD)        | Przesyła spis zawartości LSDB (same nagłówki LSA), bez szczegółów. |
| 3   | Link-State Request (LSR)          | Żądanie przesłania LSA, których router nie ma lub ma nieaktualne.  |
| 4   | Link-State Update (LSU)           | Przenosi pełne LSA - odpowiedź na LSR lub ogłoszenie zmiany.       |
| 5   | Link-State Acknowledgment (LSAck) | Potwierdza odebranie LSU.                                          |
Adresy multicast używane przez OSPF:

| IPv4      | IPv6    | Odbiorcy                                 |
| --------- | ------- | ---------------------------------------- |
| 224.0.0.5 | FF02::5 | wszystkie routery OSPF (_AllSPFRouters_) |
| 224.0.0.6 | FF02::6 | tylko DR i BDR (_AllDRouters_)           |
## Sąsiedztwo i przyległość
---
**Sąsiedztwo** (_neighbor_) - routery na wspólnym łączu, które wymieniły pakiety _Hello_ i widzą się nawzajem (stan 2-Way).

**Przyległość** (_adjacency_) - sąsiedzi, którzy dodatkowo zsynchronizowali LSDB (stan Full). Tylko przylegli sąsiedzi wymieniają LSA. W sieciach z DR/BDR router DROTHER osiąga stan Full tylko z DR i BDR, a z innymi DROTHER-ami zostaje w stanie 2-Way.

![[packet_hello_ospf.png]]

Aby routery zostały sąsiadami, w pakietach _Hello_ muszą się zgadzać:

- numer obszaru (_Area ID_),
- podsieć i maska na wspólnym interfejsie,
- interwały _Hello_ i _Dead_,
- uwierzytelnianie (jeśli jest włączone),
- flaga obszaru stub,
- a Router ID musi być różny.

>[!warning] Niezgodne MTU 
>Różne MTU na końcach łącza nie blokują sąsiedztwa, ale zatrzymują routery w stanie ExStart/Exchange - przyległość nigdy nie osiąga stanu Full.
### Stany sąsiada

| Stan     | Opis                                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------------ |
| Down     | Stan początkowy, w którym router nie wykrył żadnych pakietów _Hello_ od sąsiada.                                         |
| Attempt  | Tylko w sieciach NBMA - router wysłał _Hello_ do ręcznie zdefiniowanego sąsiada, ale nie dostał odpowiedzi.              |
| Init     | Router odebrał _Hello_ od sąsiada, ale nie ma w nim swojego RID.                                                         |
| 2-Way    | Router widzi swój RID w _Hello_ sąsiada - komunikacja jest dwukierunkowa. W tym stanie odbywa się wybór DR/BDR.          |
| ExStart  | Routery ustalają, który jest nadrzędny (_master_), oraz początkowy numer sekwencyjny pakietów DBD.                       |
| Exchange | Wymiana pakietów DBD ze spisem zawartości LSDB. Dzięki temu wiedzą, jakie informacje o sieci już mają, a jakich brakuje. |
| Loading  | Router pobiera brakujące LSA: wysyła LSR, otrzymuje LSU, potwierdza je LSAck.                                            |
| Full     | Bazy LSDB są zsynchronizowane - routery są przyległe.                                                                    |

```mermaid
sequenceDiagram
    participant R1
    participant R2
    R1->>R2: Hello (widziani sąsiedzi: brak)
    Note right of R2: Init
    R2->>R1: Hello (widziani sąsiedzi: R1)
    Note left of R1: 2-Way
    R1->>R2: Hello (widziani sąsiedzi: R2)
    Note right of R2: 2-Way
    R1->>R2: DBD / LSR / LSU / LSAck
    R2->>R1: DBD / LSR / LSU / LSAck
    Note over R1,R2: Full
```

## Typy sieci
---
Sposób nawiązywania relacji zależy od typu sieci ustawionego na interfejsie:

| Typy sieci          | Przykład                                         | DR/BDR | Sąsiedzi      | Hello/Dead |
| ------------------- | ------------------------------------------------ | ------ | ------------- | ---------- |
| Broadcast           | Ethernet                                         | tak    | automatycznie | 10 / 40 s  |
| Point-to-point      | łącze szeregowe, Ethernet między dwoma routerami | nie    | automatycznie | 10 / 40 s  |
| NBMA                | Frame Relay (historycznie)                       | tak    | ręcznie       | 30 / 120 s |
| Point-to-multipoint | topologia hub-and-spoke                          | nie    | automatycznie | 30 / 120s  |

Interwał _Dead_ to czas oczekiwania na _Hello_, po którym sąsiad zostaje uznany za niedostępny - domyślnie 4 × _Hello_.

>[!tip] Łączenie różnych typów sieci 
>Routery z różnymi typami sieci na końcach łącza nawiążą relację tylko wtedy, gdy oba typy zgadzają się co do wyboru DR (np. broadcast z NBMA albo point-to-point z point-to-multipoint) i mają ręcznie wyrównane interwały _Hello_/_Dead_. W praktyce lepiej ustawić na obu końcach ten sam typ.

## DR i BDR
---
W sieciach broadcast i NBMA każdy router musiałby utrzymywać przyległość z każdym innym. Aby tego uniknąć, w każdym segmencie wybiera się:

- **DR** (_Designated Router_) - router wyznaczony, centralny punkt wymiany LSA w segmencie,
- **BDR** (_Backup Designated Router_) - zapasowy, przejmuje rolę DR po jego awarii,
- **DROTHER** - pozostałe routery, przylegające tylko do DR i BDR.

Mechanizm ten służy optymalizacji wymiany informacji o topologii (LSA) - zamiast tworzyć pełne relacje przyległości między każdym routerem w segmencie, wszystkie urządzenia komunikują się bezpośrednio z DR i BDR.

DROTHER wysyła aktualizacje na adres 224.0.0.6 (odbierają go DR i BDR), a DR rozsyła je dalej do wszystkich na 224.0.0.5.

Kryteria wyboru, w kolejności:
1. **Najwyższy priorytet interfejsu** (0-255, domyślnie 1). Router z priorytetem 0 nigdy nie zostanie DR ani BDR.
2. **Najwyższy Router ID** - przy równych priorytetach. Np. RID 192.168.15.0 jest wyższy niż 13.14.15.1.

>[!info] Brak wywłaszczania 
>Wybrany DR i BDR zachowują role, nawet gdy w segmencie pojawi się router z lepszymi parametrami. Po awarii DR jego rolę przejmuje BDR, a nowy BDR jest wybierany spośród pozostałych. „Lepszy” router zostanie DR dopiero po awarii lub restarcie procesu OSPF na obecnych DR i BDR.

## Obszary
---
Domenę OSPF dzieli się na **obszary** (*areas*). Każdy obszar ma własną LSDB, a szczegóły jego topologii nie wychodzą poza jego granice - do innych obszarów trafiają tylko podsumowania sieci. Zmniejsza to rozmiar LSDB i sprawia, że zmiana w jednym obszarze nie wymusza przeliczania SPF w całej domenie.

**Obszar 0** (*backbone*, zapisywany też jako 0.0.0.0) jest rdzeniem domeny. Każdy inny obszar musi być do niego podłączony, a ruch między obszarami przechodzi przez obszar 0.

>[!info] Połączenie wirtualne (_virtual link_) 
>Obszar bez fizycznego połączenia z obszarem 0 można dołączyć do niego połączeniem wirtualnym przez obszar pośredni. To rozwiązanie awaryjne - nie można go zestawić przez obszar typu stub.

### Role routerów

| Rola                          | Opis                                                                                                             |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Internal Router (IR)          | Wszystkie interfejsy w jednym obszarze.                                                                          |
| Backbone Router (BR)          | Co najmniej jeden interfejs w obszarze 0.                                                                        |
| **Area Border Router** (ABR)  | Interfejsy w obszarze 0 i co najmniej jednym innym. Przekazuje podsumowania sieci między obszarami (LSA 3).      |
| **AS Boundary Router** (ASBR) | Wprowadza do OSPF trasy pochodzące spoza domeny OSPF, np. z BGP, innego protokołu routingu lub tras statycznych. |

### Typy obszarów
Typy specjalne ograniczają liczbę LSA w obszarze i zastępują część tras trasą domyślną. Opłaca się to w obszarach z jednym wyjściem - routery mają mniejsze tablice routingu.

| Typ obszaru    | LSA 3 (sieci z innych obszarów) | LSA 4 i 5 (trasy zewnętrzne) | ASBR w obszarze | Uwagi                                                                                                                |
| -------------- | ------------------------------- | ---------------------------- | --------------- | -------------------------------------------------------------------------------------------------------------------- |
| Standardowy    | tak                             | tak                          | tak             | Brak ograniczeń.                                                                                                     |
| Stub           | tak                             | nie                          | nie             | Trasy zewnętrzne zastępuje trasa domyślna od ABR. Blokuje LSA 4 i 5.                                                 |
| Totally Stubby | nie (oprócz trasy domyślnej)    | nie                          | nie             | Rozszerzenie Cisco. Wszystko spoza obszaru przez trasę domyślną. Blokuje LSA 3, 4 i 5, pozostawiając trasę domyślną. |
| NSSA           | tak                             | nie                          | tak             | ASBR ogłasza trasy zewnętrzne jako LSA 7, ABR zamienia je na LSA 5.                                                  |
| Totally NSSA   | nie (oprócz trasy domyślnej)    | nie                          | tak             | Połączenie Totally Stubby i NSSA. Blokuje LSA 3, 4 i 5, ale dopuszcza LSA 7 wewnątrz obszaru.                        |

Wszystkie routery w obszarze muszą mieć ustawiony ten sam typ obszaru (flaga stub w _Hello_). Obszar 0 nie może być obszarem stub ani NSSA.

## Typy LSA
---
LSA (*Link-State Advertisement*) to rekord ogłoszeń o stanie łączy zawarty w pakiecie LSU, służący do wymiany informacji o topologii sieci i budowy baz LSDB. Routery używają LSA do wymiany informacji o swoich bezpośrednio podłączonych łączach, stanie interfejsów i sąsiadach.

| LSA | Nazwa                      | Tworzy                                            | Zasięg                       | Zawartość                                                                                                                                                                                                                          |
| --- | -------------------------- | ------------------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Router LSA                 | każdy router                                      | obszar                       | Łącza (interfejsy) routera w obszarze, ich stan i koszt.                                                                                                                                                                           |
| 2   | Network LSA                | DR                                                | obszar                       | Lista routerów podłączonych do segmentu multi-access i maska tej sieci.                                                                                                                                                            |
| 3   | Summary LSA<br>Default LSA | ABR                                               | między obszarami             | Sieci z innych obszarów (prefiks, maska, koszt) bez szczegółów topologii. Także trasa domyślna w obszarach stub.                                                                                                                   |
| 4   | ASBR Summary LSA           | ABR                                               | między obszarami             | Informacja, jak dotrzeć do ASBR znajdującego się w innym obszarze.                                                                                                                                                                 |
| 5   | AS External LSA            | ASBR (ABR przekazuje je dalej do innych obszarów) | cała domena (poza stub/NSSA) | Trasy zewnętrzne redystrybuowane z innych protokołów routingu lub instancji OSPF.  <br>  <br>Typ **E2** (domyślny) - metryka zewnętrzna bez kosztu wewnątrz OSPF.  <br>Typ **E1** - metryka zewnętrzna plus koszt dojścia do ASBR. |
| 7   | NSSA External LSA          | ASBR w obszarze NSSA                              | obszar NSSA                  | Trasy zewnętrzne w obszarze NSSA. ABR zamienia je na LSA 5.                                                                                                                                                                        |

Pozostałe typy spotyka się rzadko: LSA 6 (multicast OSPF) jest nieużywany, LSA 9-11 (_opaque_) przenoszą dodatkowe dane, np. dla inżynierii ruchu MPLS, a OSPFv3 ma własne typy dla adresów IPv6.
## Źródła
---
https://www.youtube.com/watch?v=kfvJ8QVJscc
https://www.youtube.com/watch?v=PIMnj2oqYIo
https://pl.wikipedia.org/wiki/Open_Shortest_Path_First
http://maciej.sobieraj.pracownik.put.poznan.pl/PWSZ/W11_2018.pdf
https://netbe.pl/protokol-ospf-serce-ruterow-w-sieciach-autonomicznych/
https://www.networkacademy.io/ccna/ospf/multi-area-ospf-design-terms
https://www.youtube.com/watch?v=b6RIqXo_qvA
https://innasiec.pl/podstawy-ospf-teoria