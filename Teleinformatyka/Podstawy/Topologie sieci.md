---
title: Topologie sieci
aliases:
  - Topologie
  - Hierarchiczny model sieci
  - Token Ring
  - Rodzaje topologii
tags:
  - level/beginner
draft: false
---
**Topologia** to układ połączeń między urządzeniami w sieci. Zależy od niej, ile kabla trzeba położyć, co przestanie działać po awarii jednego łącza lub urządzenia i jak łatwo sieć rozbudować.

## Topologia fizyczna i logiczna
---
- **Fizyczna** - jak połączone są ze sobą urządzenia.
- **Logiczna** - jaką drogą faktycznie płyną dane.

Obie mogą się różnić. O fizycznej decyduje sposób położenia kabli, a o logicznej - urządzenie, które je łączy:

| Sieć                                                           | Fizyczna | Logiczna   | Dlaczego                                                                                 |
| -------------------------------------------------------------- | -------- | ---------- | ---------------------------------------------------------------------------------------- |
| Ethernet z [[Urządzenia sieciowe#Przełącznik\|przełącznikiem]] | gwiazda  | gwiazda    | Przełącznik wysyła ramkę tylko do portu odbiorcy.                                        |
| Ethernet z koncentratorem                                      | gwiazda  | magistrala | Koncentrator powtarza sygnał na wszystkich portach, więc urządzenia dzielą jedno medium. |
| Token Ring                                                     | gwiazda  | pierścień  | Urządzenie centralne przekazywało dane od stacji do stacji, po kolei.                    |

Dokumentacja sieci zawiera zwykle dwa schematy: fizyczny (szafy, porty, trasy kabli) i logiczny (podsieci, VLAN-y, adresy IP).

## Porównanie
---

| Topologia                                                  | Układ                                                  | Co się dzieje po awarii                                                    | Gdzie występuje                              |
| ---------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------- | -------------------------------------------- |
| **punkt-punkt**<br>![[pointtopoint_topology.svg]]          | dwa urządzenia połączone jednym łączem                 | Uszkodzone łącze przerywa połączenie.                                      | łącza między routerami, łącza WAN            |
| **gwiazda**<br>![[star_topology.svg]]                      | wszystkie urządzenia podłączone do jednego centralnego | Uszkodzony kabel odcina jedno urządzenie, awaria środka - całą sieć.       | sieci LAN w domach i biurach                 |
| **drzewo** (gwiazda rozszerzona)<br>![[tree_topology.svg]] | wiele gwiazd połączonych poziomami                     | Awaria urządzenia wyższego poziomu odcina całą gałąź.                      | większe sieci LAN, okablowanie strukturalne  |
| **siatka**<br>![[mesh_topology.svg]]                       | urządzenia mają wiele połączeń między sobą             | Ruch omija uszkodzone łącze inną trasą.                                    | sieci operatorów, rdzeń dużych sieci         |
| **pierścień**<br>![[ring_topology.svg]]                    | każde urządzenie połączone z dwoma sąsiadami           | W pojedynczym przerwa zatrzymuje sieć, w podwójnym ruch wraca drugą drogą. | dawniej Token Ring, dziś sieci światłowodowe |
| **magistrala**<br>![[bus_topology.svg]]                    | wszystkie urządzenia na jednym wspólnym kablu          | Przerwa w kablu zatrzymuje całą sieć.                                      | dawny Ethernet na kablu koncentrycznym       |

## Topologie stosowane obecnie
---
### Punkt-punkt

Najprostszy układ: dwa urządzenia i jedno łącze między nimi, np. dwa routery połączone światłowodem lub radiolinia między budynkami. Z takich łączy składają się pozostałe topologie. Na łączach WAN tego typu stosuje się m.in. protokół PPP (zobacz [[PPPoE]]).

### Gwiazda

Każde urządzenie ma własny kabel do urządzenia centralnego - dziś przełącznika, dawniej koncentratora.

- **Zalety:** uszkodzony kabel wyłącza tylko jedno urządzenie, usterkę łatwo znaleźć, a nowe urządzenie dodaje się bez przerywania pracy sieci.
- **Wady:** urządzenie centralne to **pojedynczy punkt awarii** (*single point of failure*), a kabla potrzeba więcej niż w magistrali.

W sieciach WAN ten sam układ nazywa się **hub-and-spoke**: oddziały firmy łączą się tylko z centralą, a ruch między oddziałami przechodzi przez nią.

### Drzewo i gwiazda rozszerzona

Gdy jeden przełącznik nie wystarcza, łączy się kilka gwiazd: przełączniki z poszczególnych pięter podłącza się do przełącznika głównego. Tak zbudowane jest [[Okablowanie strukturalne#Budowa systemu|okablowanie strukturalne]].

Granica między nazwami jest płynna. **Gwiazda rozszerzona** to zwykle gwiazdy połączone z jednym punktem centralnym, a **drzewo** ma wiele poziomów. Na rysunku egzaminacyjnym wystarczy policzyć punkty centralne: jeden oznacza gwiazdę, kilka ułożonych poziomami - drzewo.

### Siatka

W **siatce pełnej** (*full mesh*) każde urządzenie jest połączone z każdym innym. Jest najbardziej odporna na awarie i najdroższa, bo liczba łączy szybko rośnie. Dla *n* urządzeń potrzeba ich:

$$\frac{n(n-1)}{2}$$
Dlatego w praktyce stosuje się **siatkę częściową** (*partial mesh*) - dodatkowe łącza mają tylko najważniejsze urządzenia. Tak zbudowany jest Internet: ruch między routerami może iść różnymi trasami, a wybiera je [[Routing|routing]].

>[!warning] Zapasowe łącza między przełącznikami
>Routery radzą sobie z wieloma trasami, ale przełączniki nie mają mechanizmu usuwania krążących ramek (ramka Ethernet nie ma TTL). Dwa łącza między przełącznikami tworzą **pętlę**, w której rozgłoszenia krążą bez końca i blokują całą sieć (*broadcast storm*). Zapasowe łącza wymagają protokołu [[STP]], który blokuje nadmiarowe, albo [[LACP]], który łączy je w jedno logiczne.

## Topologie historyczne
---
### Magistrala

Wszystkie komputery były podłączone do jednego kabla koncentrycznego. Sygnał docierał do każdego z nich, dlatego naraz mogło nadawać tylko jedno urządzenie, a kolizje obsługiwał mechanizm [[Ethernet#CSMA/CD|CSMA/CD]].

Na obu końcach kabla musiał być **terminator** - rezystor 50 Ω, który pochłaniał sygnał. Bez niego sygnał odbijał się od końca kabla (zobacz [[Linia długa]]) i zakłócał transmisję. Przerwa w dowolnym miejscu dawała ten sam skutek i zatrzymywała całą sieć, a miejsce usterki trudno było znaleźć.

| Standard | Kabel                          | Maksymalna długość segmentu |
| -------- | ------------------------------ | --------------------------- |
| 10BASE5  | gruby koncentryczny            | 500 m                       |
| 10BASE2  | cienki koncentryczny (RG-58), złącza BNC | 185 m             |

### Pierścień

Każde urządzenie jest połączone z dwoma sąsiadami, a dane krążą w jednym kierunku. Najbardziej znany przykład to **Token Ring** (IEEE 802.5), działający z prędkością 4 lub 16 Mb/s. Dostęp do sieci regulowało **przekazywanie tokena** (*token passing*):

1. Po pierścieniu krąży mała ramka - **token**.
2. Stacja, która chce nadawać, czeka na token, przejmuje go i wysyła swoje dane.
3. Odbiorca kopiuje dane i oznacza ramkę jako odebraną.
4. Ramka wraca do nadawcy, który usuwa ją z pierścienia i przekazuje token dalej.

Nadaje tylko posiadacz tokena, więc **nie ma kolizji**, a każda stacja dostaje swoją kolej. Mimo tej zalety Token Ring przegrał z tańszym Ethernetem, w którym kolizje wyeliminowały przełączniki.

>[!info]- Pierścień podwójny i dzisiejsze zastosowania
>Pojedynczy pierścień przestaje działać po przerwaniu w jednym miejscu. **Pierścień podwójny**, znany z sieci FDDI, ma drugą, zapasową drogę: po awarii dane zawracają i płyną w przeciwnym kierunku. Tę samą zasadę wykorzystują dziś miejskie sieci światłowodowe (np. [[PDH i SDH|SDH]]), sieci przemysłowe i stosy przełączników.

## Hierarchiczny model sieci
---
Dużą sieć LAN projektuje się w trzech warstwach. Każda ma inne zadanie, więc można ją rozbudowywać i naprawiać niezależnie od pozostałych:

| Warstwa                          | Zadanie                                                                                                          | Urządzenia                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **rdzenia** (*core*)             | szybkie przesyłanie ruchu między częściami sieci, bez zbędnego przetwarzania                                     | bardzo wydajne przełączniki warstwy 3                                 |
| **dystrybucji** (*distribution*) | łączenie przełączników dostępowych, [[VLAN#Routing między VLAN-ami\|routing między VLAN-ami]], filtrowanie ruchu | [[Urządzenia sieciowe#Przełącznik warstwy 3\|przełączniki warstwy 3]] |
| **dostępu** (*access*)           | podłączanie urządzeń użytkowników                                                                                | przełączniki warstwy 2, często z PoE, punkty dostępowe                |

**Komputery, drukarki, telefony i punkty dostępowe podłącza się do warstwy dostępu.** Przełącznik dostępowy ma zwykle dwa łącza do dwóch przełączników dystrybucji, żeby awaria jednego z nich nie odcięła użytkowników.

![[hierarchical_network_design.svg]]

W mniejszych sieciach, np. w jednym budynku, warstwy rdzenia i dystrybucji łączy się w jedną (*collapsed core*). W małym biurze wystarczy często jeden przełącznik.

>[!info]- Spine-leaf w centrach danych
>W centrach danych większość ruchu odbywa się między serwerami, a nie między użytkownikiem a serwerem. Stosuje się tam układ dwupoziomowy: każdy przełącznik **leaf** (z serwerami) jest połączony z każdym przełącznikiem **spine**. Droga między dowolnymi serwerami ma dzięki temu podobną długość, a przepustowość zwiększa się, dokładając kolejne przełączniki spine.

Sieci bezprzewodowe mają własne topologie (z punktem dostępowym, ad hoc, mesh) - zobacz [[WLAN]] i [[Urządzenia sieciowe#Sposoby pracy]].

## Częste pomyłki
---
- **„Koncentrator to topologia magistrali, więc kable biegną jak w magistrali”** - fizycznie jest to gwiazda, magistralą jest tylko logicznie.
- **Token Ring jako fizyczny pierścień** - kable biegły zwykle do urządzenia centralnego, czyli w gwiazdę. Pierścień tworzyła droga danych.
- **„Gwiazda jest odporna na awarie”** - tylko na uszkodzenie pojedynczego kabla. Awaria przełącznika wyłącza całą sieć.
- **„Siatka oznacza, że każdy jest połączony z każdym”** - to siatka pełna. Najczęściej spotyka się siatkę częściową.
- **Drugi kabel między przełącznikami „na zapas”** - bez STP lub LACP tworzy pętlę i zatrzymuje sieć.
- **Mylenie warstw modelu hierarchicznego z warstwami OSI** - dostęp, dystrybucja i rdzeń opisują miejsce urządzenia w sieci, a nie [[Modele odniesienia|warstwy protokołów]].

## Zobacz też
---
- [[Urządzenia sieciowe]] - koncentrator, przełącznik, router i domeny kolizyjne
- [[Okablowanie strukturalne]] - topologia gwiazdy hierarchicznej w praktyce
- [[Ethernet]] - od magistrali do przełączników
- [[STP]] - ochrona przed pętlami
- [[Projekt sieci LAN]] - dobór topologii i urządzeń

## Źródła
---
- Egzaminy Zawodowe - Topologia drzewa (różnica między gwiazdą a drzewem): https://zawodowe.edu.pl/wiki/inf-07/topologia-drzewa/
- Egzaminy Zawodowe - Hierarchiczny model sieci (zadania warstw): https://zawodowe.edu.pl/wiki/inf-07/hierarchiczny-model-sieci/
- Cisco - Borderless Campus Network: Campus Design Models (model trójwarstwowy i collapsed core): https://www.cisco.com/en/US/docs/solutions/Enterprise/Campus/Borderless_Campus_Network_1.0/BN_Campus_Models.html
- Wikipedia - Token Ring (przekazywanie tokena, prędkości): https://en.wikipedia.org/wiki/Token_Ring
- Wikipedia - 10BASE2 (długość segmentu, terminatory): https://en.wikipedia.org/wiki/10BASE2
- Wireshark Wiki - Ethernet Hardware (długość segmentu 10BASE5): https://wiki.wireshark.org/EthernetHardware