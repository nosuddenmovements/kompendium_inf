---
title: RIP
tags:
  - todo
  - level/beginner
  - routing
---

# Wstęp do RIP

**RIP** (*Routing Information Protocol*) to jeden z najstarszych protokołów routingu dynamicznego. Działa na bazie algorytmu Bellmana-Forda. Jest prosty w konfiguracji i często używany w małych sieciach.

Z biegiem lat protokół RIP ewoluował, przechodząc od wersji RIPv1 do RIPv2, aby sprostać nowym wymaganiom sieciowym.

Podstawowe cechy:
- **Metryka**: Liczba przeskoków (hop count). 
  Maksymalna wartość to 15 (16 = niedostępna sieć – mechanizm zapobiegający pętli).
- **Port UDP**: 520.
- **Czas aktualizacji**: Co 30 sekund (rozgłaszanie całej tablicy routingu).
- **Mechanizmy stabilizacji**: Split Horizon, Route Poisoning, Hold-down timers.
- **Typ protokołu**: Distance Vector (wymienia całe tabele routingu z sąsiadami).

---
## RIPv1

**RIPv1** to oryginalna wersja protokołu RIP zdefiniowana w **RFC 1058**. 

Jego podstawowe cechy to:
- **Routing klasowy** (classful routing) - nie przesyła maski podsieci.
- Nie rozróżnia tras zewnętrznych.
- Aktualizacje poprzez broadcast (255.255.255.255)
- Brak autoryzacji
- Nie wspiera VLSM i CIDR

---
## RIPv2

**RIPv2** został opisany w **RFC 2453** i jest rozszerzoną wersją RIPv1. 

Główne ulepszenia to:
- **Routing bezklasowy** (*classless routing*) – obsługa CIDR i VLSM
- Aktualizacje poprzez multicast (224.0.0.9) - mniejsze obciążenie urządzeń nieuczestniczących.
- Obsługa autoryzacji (proste hasło tekstowe, MD5 w niektórych implementacjach).
- Pole Next Hop - możliwość wskazania lepszego routera następnego skoku.
- Tagi tras zewnętrznych i routing domains.
- Kompatybilność z RIPv1 (przy odpowiedniej konfiguracji)

---
## RIPng (RIP next generation)

Wersja dla IPv6 (RFC 2080). Działa podobnie do RIPv2, ale dostosowana do IPv6 (multicast FF02:\:9).
