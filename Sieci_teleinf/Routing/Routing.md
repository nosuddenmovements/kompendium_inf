---
title: Routing
tags:
  - routing
  - todo
draft:
---

Trasowanie (*routing*) to proces wyznaczania optymalnej ścieżki dla pakietów danych w sieci komputerowej oraz ich przekazywania od nadawcy do odbiorcy. Routery - urządzenia (lub oprogramowanie) działające głównie na warstwie 3 modelu OSI (warstwa sieciowa) - podejmują decyzje o przekazywaniu pakietów na podstawie adresów IP w nagłówkach.

Kluczowe elementy:

- **Tablica routingu** (*routing table*) - zawiera informacje o znanych sieciach i najlepszej drodze do nich.
- **Metryka** - wartość liczbowa określająca „koszt” trasy (np. liczba przeskoków, opóźnienie, obciążenie łącza, szerokość pasma).
- **TTL (*Time To Live*)** - licznik w pakiecie IP, zmniejszany o 1 na każdym routerze; zapobiega zapętleniom (gdy osiągnie 0, pakiet jest odrzucany).
- **Dystans administracyjny** (*Administrative Distance*) - wartość 0-255 określająca wiarygodność źródła informacji o trasie. Używany, gdy router otrzymuje informacje o tej samej sieci z różnych protokołów (niższy = bardziej wiarygodny).
  
Routing może być:

- **Statyczny** - administrator ręcznie wpisuje trasy (prosty, ale nie skaluje się dobrze).
- **Dynamiczny** -  routery automatycznie wymieniają informacje o dostępności sieci za pomocą protokołów routingu. 

---
## System Autonomiczny (AS - Autonomous System)

System autonomiczny to zbiór sieci IP pod wspólną kontrolą administracyjną, stosujący spójną politykę routingu. Każdy AS identyfikowany jest unikalnym numerem ASN (pierwotnie 16-bitowy, od 2007 r. także 32-bitowy).

AS-y są podstawą routingu w Internecie - protokoły IGP działają wewnątrz AS, a protokoły EGP (głównie BGP) między nimi.

---
## Protokoły routingu - podział

**[[IGP]]** (*Interior Gateway Protocol*) - wewnętrzne protokoły bramy.
Używane wewnątrz jednego systemu autonomicznego do wymiany informacji o trasach między routerami organizacji. Zapewniają szybką konwergencję (proces uzgadniania spójnego widoku topologii sieci).

**[[EGP]]** (*Exterior Gateway Protocol*) - zewnętrzne protokoły bramy Używane pomiędzy różnymi systemami autonomicznymi. Główny aktualny protokół: [[BGP]].

Protokoły multicastowe - np. DVMRP (do routingu ruchu grupowego).

---
## Dystans administracyjny

Wskaźnik wiarygodności źródła informacji o trasie.
Jest używany, gdy router dowiaduje się o drodze do celu z różnych
protokołów jednocześnie. Każdy protokół domyślnie posiada inny dystans
administracyjny. Przyjmuje wartość 0 - 255


| Protokół                                             | DA (ang. *AD*) |
| ---------------------------------------------------- | -------------- |
| Bezpośrednio połączone                               | 0              |
| Trasa statyczna                                      | 1              |
| DMNR (Dynamic Mobile Network Routing)                | 3              |
| [[EIGRP]] (trasa podsumowana)                        | 5              |
| eBGP (zewnętrzna trasa)                              | 20             |
| EIGRP (wewnętrzna trasa)                             | 90             |
| [[IGRP]]                                             | 100            |
| [[OSPF]]                                             | 110            |
| [[IS-IS]]                                            | 115            |
| [[RIP]]                                              | 120            |
| [[EGP]]                                              | 140            |
| ODR (On-Demand Routing)                              | 160            |
| EIGRP (zewnętrzna trasa)                             | 170            |
| iBGP (wewnętrzna trasa)                              | 200            |
| NHRP                                                 | 250            |
| Niezaufane, nie ma ich wpisów <br>w tablicy routingu | 255            |

