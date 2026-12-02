---
title: OSPF
tags:
  - routing
  - igp
---

# OSPF
---
OSPF (*Open Shortest Path First*) jest jednym z popularniejszych protokołów IGP typu [[IGP#Typy algorytmów stosowanych w IGP|link-state]]. Nazwa w tłumaczeniu oznacza - "pierwszeństwo ma najkrótsza ścieżka". 

Każdy router tworzy i utrzymuje własną mapę topologii sieci (LSDB) i na jej podstawie oblicza najkrótszą ścieżkę do każdego celu (za pomocą algorytmu Dijkstry), budując drzewo najkrótszych połączeń.

Protokół OSPF używa hierarchicznej struktury sieci z podziałem na obszary, z centralnie umieszczonym obszarem zerowym (*area 0*), który pośredniczy w wymianie tras między wszystkimi obszarami w domenie OSPF.

**LSDB (Link-State Data Base)** - baza danych stanu łącza. Jest to kluczowy element protokołu routingu OSPF (Open Shortest Path First). LSDB przechowuje kompletną mapę topologii sieci, informacje o stanie każdego łącza, co pozwala routerom na obliczanie najlepszych ścieżek

W przeciwieństwie do [[RIP]], protokół OSPF błyskawicznie reaguje na zmiany w topologii sieci (np. awarię łącza), przesyłając aktualizacje LSDB tylko wtedy, gdy nastąpi zmiana. 

Do jego głównych zalet należą: 
- **Skalowalność:** OSPF doskonale radzi sobie z dużymi i złożonymi sieciami.
- **Szybka konwergencja:** Po zmianach w topologii sieci, OSPF szybko oblicza nowe najkrótsze ścieżki.
- **Hierarchia obszarów:** Pozwala na podział sieci na mniejsze obszary, co ułatwia zarządzanie.
- **Wsparcie dla IPv4 i IPv6:** OSPF obsługuje zarówno protokół IPv4, jak i IPv6.
- **Bezpieczeństwo:** OSPF oferuje mechanizmy autentyfikacji, które zapobiegają fałszowaniu informacji.

Domyślny dystans administracyjny (zaufanie do jego tras) to 110

#### Wersje protokołu OSPF

| Wersja | Opis                           | RFC      |
| ------ | ------------------------------ | -------- |
| OSPFv1 | Historyczna, nie używana       |          |
| OSPFv2 | Obsługuje IPv4                 | RFC 2328 |
| OSPV3  | Obsługuje IPv6 i nowe typy LSA | RFC 5340 |
# Metryka
---

$$\text{Koszt} = \frac{\text{Przepustowość referencyja (Referance BW)}}{\text{Przepustowość interfejsu (Interface BW)}}$$
Bazowo przepustowość referencyjna wynosi 100Mbps. W przypadku gdy przepustowość interfejsu wynosi 1Gbps koszt zamiast 0,1 wynosi 1 ze względu na to że może przyjmować wartość całkowitą. Jest to bardzo nie optymalne rozwiązanie dlatego powinno się zwiększać wartość przepustowości referencyjnej.

Obliczony koszt to koszt połączenia. Koszt całkowity jest obliczany sumą kosztów połączeń. Najbardziej wydajną trasą.

## Algorytm Djisktry
---
Służy do znajdowania najkrótszych ścieżek z wybranego węzła do pozostałych węzłów w grafie o nieujemnych kosztach łączy. W protokole OSPF mechanizm obliczania trasy składa się z kilku etapów.

**Analiza bazy danych LSDB** - algorytm wykorzystuje informacje zawarte w bazie danych stanu łącza (LSDB), która po procesie zalewania (floodingu) jest identyczna na wszystkich routerach w danym obszarze. LSDB zawiera szczegółową mapę topologii, w tym listę wszystkich routerów i połączeń między nimi

**Obliczanie tra**s - każdy router niezależnie uruchamia algorytm SPF, stawiając siebie w „centrum” (korzeniu) drzewa topologii

**Kryterium najniższego kosztu** - algorytm analizuje wszystkie możliwe ścieżki do danej podsieci docelowej. Wybiera tę trasę, która ma najniższą sumaryczną metrykę (koszt)

**Sposób liczenia metryki** - koszt trasy to suma kosztów wszystkich interfejsów wyjściowych na drodze do celu. Algorytm nie wlicza kosztów interfejsów wejściowych

**Wynik działania** - po zakończeniu obliczeń najlepsze trasy (zawierające numer podsieci, maskę, interfejs wyjściowy i adres następnego skoku) są dodawane do tablicy routingu IP

#todo
Obliczenia SPF wymagają znacznej mocy procesora, która rośnie wykładniczo wraz z rozmiarem bazy danych topologii. Z tego powodu duże sieci dzieli się na obszary, oraz ogranicza się ilość aktualizacji LSDB, aby zmniejszyć jej rozmiar i częstotliwość przeliczeń algorytmu
# Router ID w OSPF
---
Przed nawiązaniem komunikacji router musi mieć przyporządkowany unikalny 32-bitowy identyfikator Router ID (RID) w formie adresu IPv4. Służy do rozpoznawania urządzeń w sieci, tworzenia sąsiedztwa oraz identyfikacji routera w bazie danych stanu łącza (LSDB). Każdy router w obszarze OSPF musi mieć unikalny RID. Duplikaty mogą prowadzić do błędów w routingu.


RID zostaje wybierany na podstawie poniższej hierarchii:

| Typ                                        | Opis                                                                                                                                                     |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ręczna konfiguracja                        | Ręczne wpisanie RID podczas konfiguracji procesu Routingu                                                                                                |
| Najwyższy adres loopback                   | Jeśli RID nie jest skonfigurowane manualnie to router sam wybiera najwyższy adres IPv4 spośród wszystkich aktywnych (stan: UP) interfejsów typu loopback |
| Najwyższy adres IPv4 fizycznego interfejsu | W przypadku braku interfejsów loopback, router wybiera najwyższy adres IPv4 za wyszystkich pozostałych aktywnych interfejsów fizycznych                  |
W protokole OSPF RID pełni kilka krytycznych funkcji:
- **Tworzenie sąsiedztwa** - routery wymieniają swoje RID w pakietach **Hello**
- **Budowanie bazy LSDB** - każda porcja informacji o stanie łącza zawiera RID routera, który ją wygenerował, co pozwala na zbudowanie mapy sieci
- **Wybory DR/BDR** - jeśli priorytety routerów w sieci Ethernet są identyczne, router z wyższym Router ID wygrywa wybory i zostaje wyznaczonym routerem (Designated Router - DR)
# Rodzaje pakietów OSPF
---

| Typ | Nazwa pakietu                     | Opis                                                                                                            |
| --- | --------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| 1   | Hello                             | Służy do wyrywania sąsiadów i tworzenia relacji przylegania pomiędzy nimi.                                      |
| 2   | Database Description (DBD lub DD) | Służy do synchronizacji tablic  pomiędzy routerami. Nie zawiera szczegółów bazy danych tylko ogólne informacje. |
| 3   | Link-State Reqest (LSR)           | Żąda przesłania informacji o stanie konkretnych łączy między routerami                                          |
| 4   | Link-State Update (LSU)           | Wysyła informacji o stanie konkretnych łączy między routerami.                                                  |
| 5   | Link-State Acknowledgment (LSAck) | Potwierdza odebranie pakietów innego typu                                                                       |
Komunikaty Hello są przesyłane na adres multicast 224.0.0.5.
# Stany operacyjne routerów, relacja przyległości i sąsiedztwa
---
W protokole OSPF proces nawiązywania relacji między routerami jest wieloetapowy i prowadzi do powstania dwóch rodzajów powiązań: sąsiedztwa oraz przyległości.

**Sąsiedztwo (*Neighbor Relationship*)** dotyczy wszystkich routerów na tym samym łączu, które pomyślnie przeszły weryfikację parametrów i osiągnęły co najmniej stan 2-Way. 

Warunkami sąsiedztwa jest:
- zgodny obszar (area)
- zgodna autentyfikacja
- należenie do tej samej podsieci
- zgodne timery
- zgodne flagi Stub
- zgodne MTU (Maximum Transfer Unit), w przypadku niezgodności MTU relacja zatrzyma się na stanie ExStart/Exchange

**Przyległość (*Adjacency*)** to zaawansowana relacja, w której routery przeszły przez wszystkie etapy wymiany baz danych i osiągnęły stan Full. Tylko przyleglisąsiedzi wymieniają ze sobą informacje o topologii sieci. W stan Full przechodzi DR, BDR, oraz DROTHER w relacji z DR lub BDR.  Relacja DROTHER - DROTHER kończy się na relacji sąsiedztwa (stan 2-Way)

Routery przechodzą przez szereg stanów, zanim zaczną wymieniać trasy. Proces ten inicjowany jest przez wysyłanie pakietów Hello na adres multicastowy 224.0.0.5 lub FF02:\:5.

Stany kolejności chronologicznej:

| Stan     | Opis                                                                                                                                                                                                                                                                      |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Down     | Stan początkowy, w którym router nie wykrył żadnych sąsiadów na danym łączu.                                                                                                                                                                                              |
| Attempt  | Występuje tylko w sieci [[OSPF#Sieci typu non-broadcast multiaccess (NBMA)\|NBMA]] gdy router wysłał pakiet *Hello* do sąsiada, a od niego nie otrzymał.                                                                                                                  |
| Init     | Router otrzymał pakiet *Hello* od sąsiada, w którym na liście widzianych sąsiadów nie znalazł swojego RID                                                                                                                                                                 |
| 2-Way    | Router otrzymał pakiet *Hello* od sąsiada, w którym jego RID. Komunikacja jest dwukierunkowa. Na tym etapie wybierani są DR i BDR, pozostałe routery zostają DROTHER i wchodzą w relację sąsiedztwa.                                                                      |
| ExStart  | Routery ustalają relację nadrzędny/podrzędny (Master/Slave) i określają początkowy numer sekwencyjny dla pakietów [[OSPF#Rodzaje pakietów OSPF\|DBD]]                                                                                                                     |
| Exchange | Routery wymieniaja pakiety DBD, które zawierają nagłówki baz LSDB. Dzięki temu wiedzą, jakie informacje o sieci już mają, a jakich brakuje.                                                                                                                               |
| Loading  | Routery przesyłają żądania [[OSPF#Rodzaje pakietów OSPF\|LSR]] o szczegółowe informacje na temat nowo odkrytych tras, odpowiedzą są pakiety [[OSPF#Rodzaje pakietów OSPF\|LSU]]. Po poprawnym otrzymaniu LSU zostaje wysłany pakiet [[OSPF#Rodzaje pakietów OSPF\|LSAck]] |
| Full     | Bazy danych LSDB obu sąsiadów są w pełni zsynchronizowane. Sąsiedztwo jest w pełni ustanowione, a routery mogą obliczać trasy za pomącą algorytmu SPF. Routery wchodzą w fazę przylegania                                                                                 |

# Role routerów w OSPF
---
Ze względu na specyfikę protokołu OSPF, wewnątrz jego struktury możemy wyróżnić wiele różnych ról pełnionych przez pracujące w nim routery. Klasyfikujemy je na dwie grupy, ze względu na:

#### Role wynikające z lokalizacji w hierarchii:

**Internal Router (IR)** - *router wewnętrzny*, ma relacje sąsiedzkie OSPF tylko z urządzeniami znajdującymi się na tym samym obszarze. Wszystkie jego interfejsy należą do tego samego obszaru

**Backbone Router (BR)** - *router szkieletowy*, posiada przynajmniej jedden interfejs w obszarze szkieletowym (area 0). Wszystkie routery w obszarze 0 są routerami szkieletowymi

**Area Border Router (ABR)** - *router graniczny strefy*, który utrzymuje relacje sąsiedzkie OSPF z urządzeniami w wielu obszarach OSPF. Routery ABR zbierają informacje o topologii z połączonych obszarów i dystrybuują je do obszaru szkieletowego

**Autonomous System Boundary Router (ASBR)**- *router graniczny [[Routing#System Autonomiczny (AS - Autonomous System)|systemu autonomicznego]]*, który odpowiada za redystrybucję tras zewnętrznych do domeny OSPF, czyli podłącza się do więcej niż jednego protokołu routingu i wymienia między nimi informacje o routingu

#### Role wynikające z pełnionej funkcji w segmentach

**Designated Router (DR)** - *router wyznaczony*, który pełni rolę centralnego punktu wymiany informacji w danym segmencie sieci. Wszystkie inne routery przesyłają swoje aktualizacje do DR, a on rozsyła je do pozostałych.

**Backup Designated Router (BDR)** - *zapasowy router wyznaczony*, monitoruje działanie DR i przejmuje jego rolę w przypadku awarii.

**Designated Router Other (DROTHER)** - router w segmencie, który nie został wybrany na DR ani BDR. Nawiązują one pełną relację sąsiedztwa (Full) tylko z DR i BDR.
# Wybór DR, BDR
---
W sieciach typu broadcast (takich jak Ethernet), protokół OSPF wybiera jednego wyznaczonego routera DR (Designated Router) oraz jednego zapasowego wyznaczonego routera BDR (Backup Designated Router). Mechanizm ten służy
optymalizacji wymiany informacji o topologii (LSA) - zamiast tworzyć pełne relacje przyległości między każdym routerem w segmencie, wszystkie urządzenia komunikują się bezpośrednio z DR i BDR. DR i BDR porozumiewają się za pomocą multicastu 224.0.0.6 lub FF02:\:6

#### Routery wybierają DR i BDR na podstawie parametrów zawartych w pakietach *Hello* w kolejności:

**Najwyższy priorytet interfejsu OSPF** - główny parametr, który może przyjmować wartości od 0 do 255. Domyślnie na interfejsach Ethernet wynosi on 1. Router z priorytetem ustawionym na 0 nigdy nie zostanie wybrany na DR ani BDR

**Najwyższy Router ID** - w przypadku remisu w priorytetach (co jest sytuacją domyślną), zwycięża router o najwyższej wartości identyfikatora Router ID. Przykład: RID1 - 13.14.15.1, RID2 - 192.168.15.0. RID2 jest wyższy

W przeciwieństwie do protokołu STP, OSPF nie pozwala nowemu routerowi na automatyczne przejęcie roli DR/BDR, nawet jeśli ma on lepsze parametry (wyższy priorytet lub RID). Gdy DR i BDR zostaną już wybrani, pozostają w swoich rolach tak długo, aż ulegną awarii lub ich proces OSPF zostanie zrestartowany.

Jeśli DR ulegnie awarii, BDR automatycznie awansuje na rolę DR, a następnie odbywają się nowe wybory, aby wyłonić nowego BDR. Nowy, "lepszy" router w sieci zwiększa swoje szanse na zostanie DR dopiero w momencie, gdy obecny DR i BDR przestaną funkcjonować
# Rodzaje stref w OSPF
---
>[!info] 
>strefa (obszar) OSPF - logiczne zgrupowanie routerów i sieci w protokole OSPF, mające na celu optymalizację i organizację routingu, redukcję obciążenia oraz wielkości tablic routingu. Wszystkie routery wewnątrz obszaru wymieniają się pełnymi informacjami o stanie łączy (LSA), tworząc identyczną bazę topologii

OSPF operuje w obrębie pojedynczego systemu autonomicznego (AS), który można podzielić na mniejsze jednostki nazywane obszarami. Fundamentem struktury jest obszar 0, zapisywany zazwyczaj w formacie adresu IPv4 jako 0.0.0.0. Może on funkcjonować samodzielnie lub pełnić rolę szkieletu (backbone), do którego muszą być podłączone pozostałe obszary.

Każdy obszar posiada własną bazę danych stanu łączy (LSDB). Szczegółowa topologia danego obszaru jest ukryta przed pozostałymi częściami sieci, co znacząco redukuje ruch związany z aktualizacją tablic routingu i odciąża
procesory routerów. Wymiana informacji między obszarami odbywa się w formie podsumowań (summaries), za które odpowiadają routery brzegowe łączące poszczególne strefy (ABR)

#### Backbone Area, Area 0

Inaczej obszar 0 lub 0.0.0.0. Stanowi rdzeń sieci OSPF. Wszystkie pozostałe obszary są z nim połączone, a cały ruch między nimi musi przez niego przechodzić. Cały routing między obszarami jest dystrybuowany przez obszar szkieletowy. Chociaż wszystkie pozostałe obszary OSPF muszą łączyć się z obszarem szkieletowym, połączenie to nie musi być bezpośrednie i może być nawiązane za pomocą łącz wirtualnych (logicznych). W nim rozsyłane są wszystkie rodzaje pakietów LSA, a pakiet typu 7 LSA jest konwertowany na typ 5 LSA.

#### Standard Area 

Jest połączony z obszarem 0. Każdy router w Standard Area posiada pełną wiedzę o topologii obszaru, do którego należy oraz bazę topologii.

%%W normalnym obszarze OSPF nie ma żadnych ograniczeń, obszar ten może przenosić wszystkie typy tras i wszystkie rodzaje komunikatów. Routery w tej strefie znają pełną topologię sieci i wszystkie trasy zewnętrzne (np. z Internetu) %%

#### Stub Area

#todo
Obszar, w którym nie akceptuje się informacji o podsieciach pochodzących z redystrybucji - routery ABR blokują informacje o trasach zewnętrznych LSA 5. Zamiast tysięcy tras zewnętrznych, routery wewnątrz strefy Stub dostają od ABR jedną trasę domyślną (0.0.0.0/0), czyli sam router ABR. **W obszarze stub nie powinien występować ASBR.**

#### Totally Stubby Area

Obszar, który nie akceptuje żadnych pakietów LSA zawierających zsumaryzowane informacje o innych podsieciach (pakietów LSA 3, 4, 5) spoza obszaru TSA. Pakiety kierowane do podsieci spoza obszaru OSPF są przesyłane za pomocą trasy domyślnej.
#### Not-So-Stubby Area (NSSA)

#todo
Obszar blokuje informacje z redystrybucji (blokada LSA 4, 5). Dozwolone są jednak informacje zsumaryzowane (LSA Type 7). Informacje o trasach z obszaru NSSA do innych obszarów są przesyłane tylko przez routery ABR po konwersji na typ 5 LSA. **W przeciwieństwie do obszaru stub, w NSSA może występować ASBR**.

Obecnie stosowanie obszarów typu STUB i NSSA wynika częściej z chęci uproszczenia tablicy routingu niż z technicznych ograniczeń. Jeśli obszar ma tylko jeden punkt wyjścia, administratorzy wolą widzieć jedną trasę domyślną (0.0.0.0/0) zamiast setek szczegółowych wpisów, mimo że współczesne routery bez problemu radzą sobie z dużymi bazami danych LSDB, które dawniej wymuszały stosowanie tych typów obszarów

Obszary typu **Stub** oraz **Totally Stub** nie akceptują pakietów typu 5 LSA. Dlatego nałożone są na nie pewne ograniczenia.

**Niedozwolone są następujące działania:**

- Przekazywanie informacji o trasach spoza danego obszaru
- Tworzenie wirtualnych połączeń (virtual links)
- Redystrybucja tras z innych protokołów routingu do innych
- Brak routerów działających jako ASBR
- Wszystkie routery w tym obszarze muszą być typu stub
- Obszary te nie mogą być obszarami 0 (obszarem głównym)
# Komunikaty LSA, wymiana informacji
---
LSA (Link-State Advertisement) - rekord ogłoszeń o stanie łączy (zawarty w pakiecie LSU), służące do wymiany informacji o topologii sieci i budowy bazy LSDB. Routery używają LSA do wymiany informacji o swoich bezpośrednio podłączonych łączach, stanie interfejsów i sąsiadach.

OSPF obsługuje 11 głównych typów LSA, ale w praktyce najczęściej używane są 1-5, oraz 7.

| LSA                     | Nazwa                      | Opis                                                                                                                                                                                                                                                                                                                                      |
| ----------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Type 1                  | Router LSA                 | Podstawowy typ ogłoszenia generowany przez każdy router w obrębie jednego obszaru. Opisuje stan interfejsów (up/down) routera oraz listę wszystkich sąsiadów (adresację IPv4 oraz maski podsieci). Te LSA są przesyłane wyłącznie w granicach obszaru w którym powstały                                                                   |
| Type 2                  | Network LSA                | Generowany wyłącznie przez router DR w sieciach typu multi-access, takich jak Ethernet. Zawiera listę wszystkich routerów w danym obszarze, dla których działa jako DR i z którymi nawiązał sąsiedztwo. Podobnie jak Typ 1, nie opuszcza swojego obszaru                                                                                  |
| Type 3                  | Summary LSA<br>Default LSA | Generowane przez ABR. Służą do ogłaszania informacji o podsieciach między obszarami. Nie zawierają szczegółowej topologii (tylko podsieć, maska i koszt). ABR wysyła osobne informacje o jednej podsieci w LSA typu 3.<br><br>Default LSA informuje, że jeśli router nie posiada trasy docelowej w LSDB to ma przesłać ja do routera ABR. |
| Type 4                  | ASBR Summary LSA           | Generowane przez ABR, informują inne obszary jak dotrzeć do routera ASBR. Jest to niezbędne, gdy ASBR znajduje się w innym obszarze niż pozostałe routery.                                                                                                                                                                                |
| Type 5                  | AS External LSA            | Generowane przez ASBR. Opisują trasy zewnętrzne redystrybuowane z innych protokołów sieciowych lub instancji OSPF.  Wyróżniamy 2 podtypy<br><br>Typ 1 - metryka jest sumą kosztu dojścia po OSPF oraz metryki zewnętrznego protokołu<br>Typ 2 - metryka obejmuje jedynie koszt zewnętrznego protokołu                                     |
| Type 7                  | NSSA External LSA          | Używane w obszarach NSSA (Not-So_Stubby Area). Umożliwiają redystrybucję tras zewnętrznych wewnątrz obszaru NSSA (gdzie Typ 5 nie jest dozwolony). Na granicy NSSA-ABR są konwertowane na Typ 5                                                                                                                                           |
| Type 6                  | Group Membreship LSA       | Nieużywane obecnie, istniało w rozszerzeniu Multicast OSPF (MOSPF)                                                                                                                                                                                                                                                                        |
| Type 8                  | Link-Local LSA             | W OSPFv3 używany do informowania o adresach IPv6 link-local                                                                                                                                                                                                                                                                               |
| Type 9, 10,11<br>OSPFv2 | Elastyczne LSA             | Używane do przenoszenia informacji wykraczających poza standardowy routing (np. inżynieria ruchu MPLS). Różnią się zasięgiem typ 9 - link-local, typ 10 - area-local, typ 11 AS-wide                                                                                                                                                      |
| Type 9<br>OSPFv3        | Intra-Area Prefix          |                                                                                                                                                                                                                                                                                                                                           |

# Komunikat Hello
---
![[r1_r2.png]]

Po wyznaczeniu RID, router wysyła swoim sąsiadom komunikat "Hello" na adres multicast 224.0.0.5 dla IPv4 oraz FF02::5 dla IPv6 (wszystkie routery OSPF) w celu wykrycia sąsiadów. Służy też jako informacja o tym, że router wciąż działa poprawnie. Domyślnie jest wysyłany co 10 sekund w sieciach wielodostępowych i typu punkt-punkt.

Router, który otrzymał taki pakiet sprawdza czy poniższe informacje są takie same:
- Area ID
- Podsieć
- Komunikaty *Hello* i *Dead* muszą mieć ten sam interwał czasowy.
  Komunikat *Dead* to czas jaki router czeka bez otrzymania komunikatu *Hello* zanim uzna, że sąsiad jest nieaktywny.
- Uwierzytelnianie (Authentication), jeśli włączone to musi się zgadzać
- Flaga strefy *Stub*
- Unikalny [[#Router ID w OSPF|RID]]

Gdy informacje w pakiecie *Hello* się zgadzają to odbiorca R2 przechodzi w stan *Init* przesyła swój komunikat *Hello* z RID R1 w polu listy sąsiadów. R1 przechodzi w stan 2-Way. Przesłany jest kolejny komunikat *Hello* od R1 do R2 z RID R2 w polu listy sąsiadów, wtedy R2 przechodzi w stan 2-Way.

![[packet_hello_ospf.png]]

## Interwały *Hello* i *Dead*

Interwał ***Hello*** jest podawany w sekundach, wysyłany przez multicast. Wymagana zgodność interwałów do nawiązania relacji sąsiedztwa

Interwał ***Dead*** podawany w sekundach, jest to czas jaki sąsiad czeka dopóki nie uzna, że interfejs sąsiada jest nieaktywny. Jest czterokrotnie większy od interwału *Hello*.
# Topologie sieci OSPF
---
Komunikacja pomiędzy urządzeniami zależy od fizycznego medium, które je łączy. Wyróżniamy 5 rodzajów topologii:

#### Sieci typu punkt-punkt

O sieciach punkt-punkt mówimy, gdy dwa routery są połączone bezpośrednio (np. łącze szeregowe, bezpośredni kabel Ethernet). Medium transmisyjne jest wykorzystywane jedynie do komunikacji między nimi. Z uwagi na jednoznaczną relację przylegania, nie ma potrzeby przeprowadzania elekcji DR i BDR. Pakiety *Hello* są wysyłane na adres multicastowy 224.0.0.5

#### Sieci typu punkt-wielopunkt

Sieci punkt-wielopunkt występują, gdy jeden interfejs łączy się z wieloma innymi (np. topologia hub-and-spoke). Taka grupa połączeń jest traktowana jako zbiór połączeń punkt-punkt zawartych w jednym interfejsie. W tym przypadku również nie ma konieczności wyboru DR i BDR. Pakiety *Hello* są rozsyłane na adres multicastowy 224.0.0.5 co 30 sekund.

#### Sieci typu broadcast multiaccess

Do sieci wielodostępnych zaliczamy między innymi sieci Ethernet. W takim modelu możliwe jest rozsyłanie informacji do wszystkich hostów w sieci, a medium jest współdzielone. W związku z tym niezbędny jest wybór DR oraz BDR, aby zapobiec nadmiernemu tworzeniu się połączeń przylegania. Pakiety *Hello* są rozsyłane co 10 sekund na adres multicastowy 224.0.0.5 (do wszystkich) i 224.0.0.6 (do DR/BDR)

#### Sieci typu non-broadcast multiaccess (NBMA)

Sieci, które umożliwiają połączenie wielu urządzeń (multiaccess), ale nie wspierają rozsyłania pakietów broadcastowych i multicastowych, nazywamy sieciami typu non-broadcast (NBMA). Fizycznie taka sieć nie jest realizowana w połączeniach punkt-punkt, lecz właśnie jako "wielodostęp bez rozgłoszeń". Konieczne jest przeprowadzenie wyboru DR i BDR oraz manualne zdefiniowanie sąsiadów, a pakiety *Hello* są rozsyłane co 30 sekund. Pakiety LSA rozsyłane są na adresy unicastowe.

#### Połączenia wirtualne (Virtual Links)

Każdy obszar w danej sesji OSPF powinien przylegać bezpośrednio do obszaru 0 (obszaru backbone). Jeśli obszar nie ma takiej możliwości (brak fizycznego połączenia z Area 0), należy utworzyć połączenie wirtualne poprzez obszary pośredniczące, tak aby ostatecznie osiągnąć logiczną relację przylegania z obszarem backbone

## Możliwe połączenia między topologiami

- Broadcasr - Broadcast
- Non-Broadcast - Non-broadcast
- Punkt-Punkt - Punkt-punkt
- Broadcast - Non-broadcast (wymaga ustawienia interwałów *Hello*)
- Punkt-Punkt - Punkt-Wielopunkt (wymaga ustawienia interwałów *Hello*)
## Sources OSPF:
---
https://www.youtube.com/watch?v=kfvJ8QVJscc
https://www.youtube.com/watch?v=PIMnj2oqYIo
https://pl.wikipedia.org/wiki/Open_Shortest_Path_First
http://maciej.sobieraj.pracownik.put.poznan.pl/PWSZ/W11_2018.pdf
https://netbe.pl/protokol-ospf-serce-ruterow-w-sieciach-autonomicznych/
https://www.networkacademy.io/ccna/ospf/multi-area-ospf-design-terms
https://www.youtube.com/watch?v=b6RIqXo_qvA
https://innasiec.pl/podstawy-ospf-teoria