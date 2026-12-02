---
title: EGP
tags:
  - routing
  - bgp
---

**EGP** (*Exterior Gateway Protocol*) – zewnętrzny protokół bramy (lub protokół routingu zewnętrznego). Jest to grupa protokołów routingu dynamicznego służących do wymiany informacji o trasach **pomiędzy różnymi systemami autonomicznymi (AS)**.

Głównym zadaniem EGP jest umożliwienie komunikacji i trasowania ruchu między niezależnymi sieciami należącymi do różnych organizacji lub dostawców.

### Kluczowe cechy EGP

- Działa **między różnymi AS-ami**.
- Umożliwia wymianę informacji o osiągalnych sieciach (net-reachability) między routerami brzegowymi.
- Zapewnia stabilność połączeń w skali globalnej (Internet).
- Pierwotny protokół EGP (z lat 80.) jest już **przestarzały** i został zastąpiony przez nowocześniejsze rozwiązania.
- Aktualnie dominującym (i praktycznie jedynym używanym) protokołem EGP jest **BGP (Border Gateway Protocol)**.

---
### Historia i powody przejścia na BGP

Oryginalny EGP został opracowany w początkach Internetu (RFC 827 z 1982 r., później RFC 904). Był prosty i spełniał ówczesne potrzeby łączenia niewielkiej liczby AS.

Dlaczego przestał być używany na rzecz BGP?

- **Ograniczenia skalowalności** — nie radził sobie z gwałtownym wzrostem Internetu (liczba AS-ów i prefiksów).
- **Brak zaawansowanej polityki routingu** — nie pozwalał na elastyczne sterowanie ruchem na podstawie umów peeringowych, preferencji biznesowych czy polityk operatorów.
- **Słabe mechanizmy zapobiegania pętlom** — brak efektywnego śledzenia ścieżki przez AS-y.
- **Brak wsparcia dla CIDR** — problemy z agregacją tras i kryzysem tabel routingu.
- **Niska elastyczność** — ograniczone atrybuty tras i brak możliwości precyzyjnego wpływu na wybór ścieżki.