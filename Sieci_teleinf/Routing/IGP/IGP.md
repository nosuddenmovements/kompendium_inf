# Wstęp do IGP

**IGP** (*Interior Gateway Protocol*) to wewnętrzny protokół bramy (lub protokół routingu wewnętrznego). Jest to grupa protokołów routingu dynamicznego używanych do wymiany informacji o trasach wyłącznie wewnątrz jednego [systemu autonomicznego (AS)](Routing.md).

Głównym zadaniem IGP jest automatyczne budowanie i utrzymywanie tablic routingu między routerami należącymi do tej samej organizacji lub infrastruktury, zapewniając szybką i optymalną komunikację wewnętrzną.

---
# Kluczowe cechy IGP

- Działa **wewnątrz jednego AS**.
- Zapewnia **szybką konwergencję** - proces uzgadniania spójnego widoku topologii sieci po zmianach (np. awaria łącza).
- Optymalizuje trasy wewnątrz sieci według różnych metryk (liczba hopów, koszt, obciążenie, opóźnienie itp.).
- Umożliwia automatyczne dostosowanie routingu do awarii i zmian topologii.

___
# Typy algorytmów stosowanych w IGP

- **Distance Vector** (wektor odległości) Routery wymieniają pełne tablice routingu z sąsiadami. Przykład: RIP, IGRP.
- **Link State** (stan łącza) Routery budują kompletną mapę topologii sieci i samodzielnie obliczają najkrótsze ścieżki (algorytm Dijkstry). Przykłady: OSPF, IS-IS.
- **Hybrid / Advanced Distance Vector** Łączy zalety obu podejść. Przykład: EIGRP.

---
# Główne protokoły IGP

[**RIP** (Routing Information Protocol)](RIP.md) - najprostszy, metryka = liczba hopów (max 15).
[**OSPF** (Open Shortest Path First)](OSPF.md) - link-state, bardzo popularny, obszary (areas), szybki.
[**IS-IS** (Intermediate System to Intermediate System)](IS-IS.md) - link-state, często używany w sieciach operatorów.
[**EIGRP**](EIGRP.md) - hybrydowy, szybki, efektywny.