---
title: Routing
aliases:
  - Trasowanie
tags:
  - level/beginner
  - routing
  - networking
draft:
---
%%Jak budowana jest tablica routingu, co jest w niej zawarte itd.%%

**Routing** (trasowanie) to proces wyznaczania optymalnej ścieżki dla pakietów danych w sieci i przekazywania ich z sieci nadawcy do sieci odbiorcy. Zajmują się tym routery (lub oprogramowanie) - urządzenia warstwy 3 [[Modele odniesienia|modelu OSI]], które podejmują decyzje o przekazywaniu pakietów na podstawie informacji zawartych w nagłówkach pakietów IP.

## Pojęcia 
---
**Tablica routingu** (*routing table*) - lista sieci znanych routerowi wraz z informacją, którędy do nich wysyłać pakiety (interfejs wyjściowy lub adres następnego skoku - next hop).

**Trasa domyślna** (*default route*) - trasa `0.0.0.0/0`, używana, gdy żaden inny wpis nie pasuje do adresu docelowego. Zwykle prowadzi w stronę Internetu.

**Metryka** - „koszt” trasy wyznaczany przez protokół routingu, np. liczba przeskoków ([[RIP]]) lub przepustowość łączy ([[OSPF]], [[EIGRP]]). Niższa metryka oznacza lepszą trasę.

**Dystans administracyjny** (*Administrative Distance, AD*) - wiarygodność źródła informacji o trasie. Ma znaczenie, gdy router zna tę samą sieć z kilku źródeł. Niższy AD oznacza bardziej wiarygodne źródło.

**TTL** (*Time To Live*) - licznik w nagłówku pakietu IP, zmniejszany o 1 przez każdy router. Gdy osiągnie 0, pakiet jest odrzucany. Chroni to sieć przed pakietami krążącymi w pętli.

**Konwergencja** - stan, w którym wszystkie routery mają spójny obraz sieci. Czas konwergencji to czas potrzebny na ponowne uzgodnienie tras po zmianie, np. awarii łącza.
  
## Wybór trasy
---
Router wybiera trasę do adresu docelowego w trzech krokach:

1. **Najdłuższe dopasowanie prefiksu** (*longest prefix match*) - wygrywa wpis z najdłuższą maską pasującą do adresu docelowego.
2. **Dystans administracyjny** - jeśli tę samą sieć (z tą samą maską) podaje kilka źródeł, do tablicy trafia trasa z najniższym AD.
3. **Metryka** - jeśli jeden protokół zna kilka tras do tej samej sieci, wybiera tę z najniższą metryką. Przy równych metrykach ruch może być rozkładany na kilka tras (*load balancing*).

>[!example] Przykład najdłuższego dopasowania
>Tablica routingu zawiera trasy 10.0.0.0/8, 10.1.0.0/16 oraz 0.0.0.0/0. Pakiet do 10.1.2.3 pasuje do wszystkich trzech, ale zostanie wysłany trasą 10.1.0.0/16, bo ma najdłuższą maskę. Pakiet do 8.8.8.8 pasuje tylko do trasy domyślnej.

## Routing statyczny i dynamiczny
---

| Rodzaj     | Działanie                                                                                                    | Zastosowanie                                                      |
| ---------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| Statyczny  | Administrator ręcznie wpisuje trasy. Trasy nie zmieniają się same po awarii łącza.                           | Małe sieci, trasa domyślna do dostawcy Internetu, trasy zapasowe. |
| Dynamiczny | Routery same wymieniają informacje o sieciach za pomocą protokołów routingu i przeliczają trasy po zmianach. | Średnie i duże sieci, sieci z łączami zapasowymi.                 |

## System autonomiczny
---
**System autonomiczny** (*Autonomous System*) to zbiór sieci pod wspólną kontrolą administracyjną, stosujący jedną politykę routingu, np. sieć jednego operatora lub dużej firmy. Każdy AS w Internecie ma unikalny numer ASN - pierwotnie 16-bitowy, od 2007 r. również 32-bitowy. Zakres 64512-65534 to numery prywatne, do użytku wewnętrznego.

## Podział protokołów routingu
---
### Ze względu na zasięg:
- [[IGP]] (*Interior Gateway Protocol*) - działają wewnątrz jednego AS. Priorytetem jest szybka konwergencja i optymalne trasy. Przykłady: [[RIP]], [[OSPF]], [[IS-IS]], [[EIGRP]].
- **[[EGP]]** (*Exterior Gateway Protocol*) - działają między systemami autonomicznymi. Priorytetem jest skalowalność i sterowanie ruchem według polityki operatora. Obecnie praktycznie jedynym protokołem EGP jest [[BGP]].
### Ze względu na algorytm:

| Typ                                    | Zasada działania                                                         | Przykład            |
| -------------------------------------- | ------------------------------------------------------------------------ | ------------------- |
| Wektor odległości (*distance vector*)  | Router zna tylko odległość i kierunek do sieci, otrzymane od sąsiadów.   | [[RIP]]             |
| Stan łącza (*link state*)              | Każdy router zna pełną mapę topologii i sam oblicza najkrótsze ścieżki.  | [[OSPF]], [[IS-IS]] |
| Hybrydowy (*advanced distance vector*) | Wektor odległości z mechanizmami zapożyczonymi z protokołów stanu łącza. | [[EIGRP]]           |
| Wektor ścieżki (*path vector*)         | Trasa zawiera listę systemów autonomicznych, przez które prowadzi.       | [[BGP]]             |

## Domyślna wartości dystansu administracyjnego 
---

Wartości domyślne w urządzeniach Cisco. Dystans można zmienić ręcznie, np. aby trasa statyczna służyła jako zapasowa dla protokołu dynamicznego (floating static route).

| Źródło trasy                                             | AD  |
| -------------------------------------------------------- | --- |
| Bezpośrednio połączone                                   | 0   |
| Trasa statyczna                                          | 1   |
| [[EIGRP]] (trasa podsumowana)                            | 5   |
| eBGP                                                     | 20  |
| EIGRP (wewnętrzna trasa)                                 | 90  |
| [[IGRP]]                                                 | 100 |
| [[OSPF]]                                                 | 110 |
| [[IS-IS]]                                                | 115 |
| [[RIP]]                                                  | 120 |
| [[EGP]]                                                  | 140 |
| ODR (*On-Demand Routing*)                                | 160 |
| EIGRP (zewnętrzna trasa)                                 | 170 |
| iBGP (wewnętrzna trasa)                                  | 200 |
| Źródło niezaufane - trasa nie trafia do tablicy routingu | 255 |

## Zobacz też
---
- [[IGP]] i [[EGP]] - przegląd protokołów w obu grupach
- [[IPv4]] - adresy i maski, na których opiera się dopasowanie prefiksu
- [[NAT i PAT]] - translacja adresów na routerze brzegowym