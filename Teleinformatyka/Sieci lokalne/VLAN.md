---
title: VLAN
tags:
  - level/intermediate
draft: false
---
%%PVID do dodania%%
VLAN (*Virtual Local Area Network*) to wirtualna sieć lokalna - logicznie odseparowana część sieci, działająca tak, jakby była osobną siecią fizyczną, opisana w standardzie 802.1Q. Jeden zarządzalny [[Urządzenia sieciowe#Przełącznik warstwy 3|przełącznik]] z VLAN-ami zachowuje się jak kilka niezależnych przełączników: urządzenia z różnych VLAN-ów nie widzą się nawzajem, choć są podłączone do tego samego urządzenia. VLAN-y działają w [[Modele odniesienia|warstwie 2]].

## Po co są VLAN-y
---
Wszystkie urządzenia podłączone do zwykłego przełącznika tworzą jedną **domenę rozgłoszeniową** - rozgłoszenie (np. zapytanie [[ARP]] lub [[DHCP]]) wysłane przez dowolny komputer trafia do wszystkich pozostałych. VLAN-y dzielą sieć na mniejsze domeny rozgłoszeniowe, co daje:

- **bezpieczeństwo** - użytkownicy o różnych uprawnieniach mogą być odseparowani od siebie;
- **ograniczony ruch rozgłoszeniowy** - każda sieć VLAN tworzy oddzielną domenę rozgłoszeniową;
- **organizację niezależną od położenia** - komputer księgowości jest w VLAN-ie księgowości niezależnie od tego, na którym piętrze i do którego przełącznika jest podłączony;
- **logiczny podział sieci** - komputery, które powinny znajdować się w logicznych sieciach mogą być podłączone do różnych przełączników

![[vlan_example.png]]

Host z VLAN-u 20 nie może się komunikować z hostem w VLAN-ie 10, ale z hostem w tym samym VLAN-ie już tak.

>[!info] Jeden VLAN = jedna podsieć IP
>Każdy VLAN to osobna sieć - hosty w nim mają adresy z jednej [[IPv4|podsieci]], np. VLAN 10: `192.168.10.0/24`, VLAN 20: `192.168.20.0/24`. Komunikacja między VLAN-ami wymaga urządzenia warstwy 3 (zobacz [[#Routing między VLAN-ami]]).

## Rodzaje portów
---

| Port                     | Liczba VLAN-ów | Ramki           | Zastosowanie                                                                     |
| ------------------------ | -------------- | --------------- | -------------------------------------------------------------------------------- |
| **dostępowy** (*access*) | jeden          | bez tagu        | urządzenia końcowe: komputery, drukarki, kamery                                  |
| **trunk**                | wiele          | z tagiem 802.1Q | połączenia między przełącznikami, do routera, do serwera z maszynami wirtualnymi |

Urządzenie końcowe nie wie, że jest w VLAN-ie - wysyła zwykłe ramki, a przełącznik przypisuje je do VLAN-u portu dostępowego. Gdy ramka ma przejść łączem trunk do innego przełącznika, przełącznik dodaje do niej **tag** z numerem VLAN-u, a przełącznik po drugiej stronie na tej podstawie wie, do którego VLAN-u ją skierować. Przed wysłaniem ramki do urządzenia końcowego tag jest usuwany.

**Natywny VLAN** (*native VLAN*) - VLAN, którego ramki przechodzą przez trunk **bez tagu**. Domyślnie jest to VLAN 1. Natywny VLAN musi być taki sam na obu końcach łącza trunk.

>[!attention] Host nie podłączony do portu *access*
>Standardowy host wysyła ramki Ethernet bez tagu 802.1Q. Przełącznik odbierający taką ramkę na porcie trunk przypisuje ją do natywnego VLAN-u (domyślnie VLAN 1). W rezultacie host może uzyskać dostęp do sieci, ale będzie funkcjonował w niewłaściwym VLAN-ie. Z tego powodu porty przeznaczone dla urządzeń końcowych konfiguruje się zazwyczaj jako `access`.

## Tag IEEE 802.1Q
---
Standard IEEE 802.1Q określa sposób tagowania ramek. Tag ma 4 bajty (32 bity) i jest wstawiany do ramki Ethernet między źródłowy [[adres MAC|adres MAC]] a pole typu:

```
Ramka bez tagu:  [ MAC docelowy | MAC źródłowy |              | Typ | Dane | FCS ]
Ramka z tagiem:  [ MAC docelowy | MAC źródłowy | Tag 802.1Q   | Typ | Dane | FCS ]
                                               |<- 4 bajty -->|
```

| Pole                                 | Rozmiar  | Znaczenie                                                                                               |
| ------------------------------------ | -------- | ------------------------------------------------------------------------------------------------------- |
| **TPID** (*Tag Protocol Identifier*) | 16 bitów | wartość `0x8100` - informuje odbiorcę, że ramka ma tag 802.1Q                                           |
| **PCP** (*Priority Code Point*)      | 3 bity   | priorytet ramki od 0 do 7, wykorzystywany przez mechanizmy QoS (np. pierwszeństwo dla rozmów głosowych) |
| **DEI** (*Drop Eligible Indicator*)  | 1 bit    | ramka może zostać odrzucona jako pierwsza, gdy łącze jest przeciążone (dawniej pole CFI)                |
| **VID** (*VLAN Identifier*)          | 12 bitów | numer VLAN-u                                                                                            |

Ostatnie trzy pola razem (16 bitów) nazywa się **TCI** (*Tag Control Information*). Po dodaniu tagu przełącznik ponownie oblicza sumę kontrolną FCS, bo zawartość ramki się zmieniła.

### Numery VLAN-ów

12-bitowe pole VID przyjmuje 4096 wartości (0-4095, szesnastkowo `0x000`-`0xFFF`). Wartości 0 i 4095 są zarezerwowane, więc dostępne są **4094 VLAN-y** (1-4094).

| VID       | Przeznaczenie                                                                   |
| --------- | ------------------------------------------------------------------------------- |
| 0         | zarezerwowany - ramka z samym priorytetem, bez przypisanego VLAN-u              |
| 1         | VLAN domyślny - na nowym przełączniku należą do niego wszystkie porty           |
| 2-1001    | zakres normalny                                                                 |
| 1002-1005 | w przełącznikach Cisco zarezerwowane dla dawnych technologii (FDDI, Token Ring) |
| 1006-4094 | zakres rozszerzony                                                              |
| 4095      | zarezerwowany                                                                   |

## Routing między VLAN-ami
---
Ponieważ każdy VLAN jest osobną siecią, ruch między nimi wymaga [[Routing|routingu]]:

| Sposób                                | Działanie                                                                |
| ------------------------------------- | ------------------------------------------------------------------------ |
| **router-on-a-stick**                 | jeden port routera połączony łączem trunk z przełącznikiem; na porcie tworzy się **podinterfejsy** - po jednym na VLAN, każdy z adresem bramy tego VLAN-u |
| **przełącznik warstwy 3**             | przełącznik sam trasuje ruch między VLAN-ami przez interfejsy wirtualne (**SVI**) - po jednym na VLAN; szybsze, stosowane w większych sieciach |

Adresy dla hostów w wielu VLAN-ach może wydawać jeden serwer DHCP - router przekazuje do niego zapytania przez [[DHCP#DHCP Relay|DHCP relay]].

## VTP - VLAN Trunking Protocol
---
VTP to protokół firmy Cisco, który rozsyła listę VLAN-ów między przełącznikami w jednej **domenie VTP** - VLAN utworzony na jednym przełączniku pojawia się na pozostałych. Przypisania portów do VLAN-ów VTP nie przenosi.

| Tryb             | Działanie                                                                    |
| ---------------- | ---------------------------------------------------------------------------- |
| **server**       | tworzenie, zmiana i usuwanie VLAN-ów; rozsyła zmiany (domyślny)              |
| **client**       | odbiera listę VLAN-ów od serwera, nie można na nim zmieniać VLAN-ów          |
| **transparent**  | nie uczestniczy w VTP - ma własną listę VLAN-ów, ale przekazuje dalej komunikaty VTP |

>[!warning] Numer rewizji VTP
>Każda zmiana zwiększa numer rewizji bazy VLAN-ów, a przełączniki przyjmują bazę o najwyższym numerze. Podłączenie do sieci przełącznika z innej sieci, z wyższym numerem rewizji i tą samą nazwą domeny, może **nadpisać listę VLAN-ów w całej sieci**. Dlatego wielu administratorów ustawia tryb transparent lub zeruje numer rewizji (zmianą nazwy domeny) przed podłączeniem przełącznika.
## Zagrożenia
---
**VLAN hopping** to ataki, w których host uzyskuje dostęp do VLAN-u, do którego nie powinien mieć dostępu:

- **podszycie się pod przełącznik** - urządzenie atakującego negocjuje z portem przełącznika łącze trunk (protokół DTP w Cisco) i otrzymuje ruch wszystkich VLAN-ów,
- **podwójne tagowanie** - ramka z dwoma tagami wysłana w natywnym VLAN-ie: pierwszy przełącznik usuwa zewnętrzny tag, a drugi kieruje ramkę według wewnętrznego do innego VLAN-u.

Ochrona: porty dostępowe ustawione na stałe jako `access` z wyłączoną negocjacją (`switchport nonegotiate`), natywny VLAN zmieniony na nieużywany i nieprzypisany do żadnego portu dostępowego, nieużywane porty wyłączone.

### Black hole VLAN
To technika dodawania nieużywanych i nieaktywnych portów do fałszywych VLAN-ów, na których nie pracują żadne maszyny. Dzięki temu nawet jakby ktoś się włamał, nie będzie mógł wiele zmienić
## Częste pomyłki
---
- **Oczekiwanie komunikacji między VLAN-ami bez routera** - VLAN-y są odizolowane z założenia; do komunikacji potrzebny jest router lub przełącznik warstwy 3.
- **Ten sam adres podsieci w dwóch VLAN-ach** - każdy VLAN to osobna sieć IP.
- **Różny natywny VLAN na końcach trunku** - ruch bez tagu trafia do różnych VLAN-ów po obu stronach.
- **Port hosta nie ustawiony jako access** - host trafia do natywnego VLAN-u zamiast do właściwego.
## Zobacz też
---
- [[Urządzenia sieciowe#Przełącznik]] - przełączniki
- [[STP]] - zapobieganie pętlom w sieciach z wieloma przełącznikami
- [[Routing]] - trasowanie między sieciami
- [[DHCP]] - przydzielanie adresów w wielu VLAN-ach

## Źródła
---
- https://en.wikipedia.org/wiki/VLAN
- https://pl.wikipedia.org/wiki/Wirtualna_sie%C4%87_lokalna
- https://pasja-informatyki.pl/sieci-komputerowe/vlan-wprowadzenie/
- https://www.youtube.com/watch?v=i2EDnuoNC1I
- https://www.youtube.com/watch?v=cjFzOnm6u1g&t=278s
- https://learn.pivitglobal.com/vlan-recommendations