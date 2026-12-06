---
title: VLAN
tags:
  - level/intermediate
draft: true
---
VLAN (*Virtual Local Area Network*) to wirtualna sieć lokalna - logicznie wydzielona część sieci, działająca tak, jakby była osobną siecią fizyczną. Jeden zarządzalny [[switch|przełącznik]] z VLAN-ami zachowuje się jak kilka niezależnych przełączników: urządzenia z różnych VLAN-ów nie widzą się nawzajem, choć są podłączone do tego samego urządzenia. VLAN-y działają w [[Modele odniesienia|warstwie 2]].

## Po co są VLAN-y
---
Wszystkie urządzenia podłączone do zwykłego przełącznika tworzą jedną **domenę rozgłoszeniową** - rozgłoszenie (np. zapytanie [[ARP]] lub [[DHCP]]) wysłane przez dowolny komputer trafia do wszystkich pozostałych. VLAN-y dzielą sieć na mniejsze domeny rozgłoszeniowe, co daje:

- **bezpieczeństwo** - dział księgowości i sieć dla gości są od siebie odizolowane, nawet przy wspólnym okablowaniu,
- **mniej zbędnego ruchu** - rozgłoszenia nie docierają do całej sieci,
- **organizację niezależną od położenia** - komputer księgowości jest w VLAN-ie księgowości niezależnie od tego, na którym piętrze i do którego przełącznika jest podłączony,
- **łatwiejsze zmiany** - przeniesienie urządzenia do innej sieci to zmiana konfiguracji portu, a nie przekładanie kabli.

```mermaid
graph LR
    subgraph SW1 [Przełącznik 1]
    PC1[PC1 - VLAN 10]
    PC2[PC2 - VLAN 20]
    end
    subgraph SW2 [Przełącznik 2]
    PC3[PC3 - VLAN 10]
    PC4[PC4 - VLAN 20]
    end
    SW1 ===|trunk: VLAN 10, 20| SW2
    SW2 ---|trunk| R[Router]
```

PC1 komunikuje się bezpośrednio z PC3 (ten sam VLAN 10, choć inne przełączniki), ale nie z PC2. Ruch między VLAN-ami 10 i 20 musi przejść przez router.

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

## Tag IEEE 802.1Q
---
Standard IEEE 802.1Q określa sposób tagowania ramek. Tag ma 4 bajty (32 bity) i jest wstawiany do ramki Ethernet między źródłowy [[adres_MAC|adres MAC]] a pole typu:

```
Ramka bez tagu:  [ MAC docelowy | MAC źródłowy |              | Typ | Dane | FCS ]
Ramka z tagiem:  [ MAC docelowy | MAC źródłowy | Tag 802.1Q   | Typ | Dane | FCS ]
                                               |<- 4 bajty -->|
```

| Pole    | Rozmiar | Znaczenie                                                                       |
| ------- | ------- | ------------------------------------------------------------------------------- |
| **TPID** (*Tag Protocol Identifier*) | 16 bitów | wartość `0x8100` - informuje odbiorcę, że ramka ma tag 802.1Q |
| **PCP** (*Priority Code Point*) | 3 bity | priorytet ramki od 0 do 7, wykorzystywany przez mechanizmy QoS (np. pierwszeństwo dla rozmów głosowych) |
| **DEI** (*Drop Eligible Indicator*) | 1 bit | ramka może zostać odrzucona jako pierwsza, gdy łącze jest przeciążone (dawniej pole CFI) |
| **VID** (*VLAN Identifier*) | 12 bitów | numer VLAN-u |

Ostatnie trzy pola razem (16 bitów) nazywa się **TCI** (*Tag Control Information*). Po dodaniu tagu przełącznik ponownie oblicza sumę kontrolną FCS, bo zawartość ramki się zmieniła.

### Numery VLAN-ów

12-bitowe pole VID przyjmuje 4096 wartości (0-4095, szesnastkowo `0x000`-`0xFFF`). Wartości 0 i 4095 są zarezerwowane, więc dostępne są **4094 VLAN-y** (1-4094).

| VID       | Przeznaczenie                                                                |
| --------- | ---------------------------------------------------------------------------- |
| 0         | zarezerwowany - ramka z samym priorytetem, bez przypisanego VLAN-u           |
| 1         | VLAN domyślny - na nowym przełączniku należą do niego wszystkie porty        |
| 2-1001    | zakres normalny                                                              |
| 1002-1005 | w przełącznikach Cisco zarezerwowane dla dawnych technologii (FDDI, Token Ring) |
| 1006-4094 | zakres rozszerzony                                                           |
| 4095      | zarezerwowany                                                                |

>[!tip] Nie używaj VLAN-u 1
>VLAN 1 jest domyślnie przypisany do wszystkich portów i jest natywnym VLAN-em trunków - nowe lub zapomniane porty trafiają do niego automatycznie. Dobra praktyka: urządzenia użytkowników umieszczać w innych VLAN-ach, zarządzanie przełącznikami w osobnym VLAN-ie (np. 99), a nieużywane porty wyłączyć i przypisać do pustego VLAN-u.

## Routing między VLAN-ami
---
Ponieważ każdy VLAN jest osobną siecią, ruch między nimi wymaga [[Routing|routingu]]:

| Sposób                                | Działanie                                                                |
| ------------------------------------- | ------------------------------------------------------------------------ |
| **router-on-a-stick**                 | jeden port routera połączony łączem trunk z przełącznikiem; na porcie tworzy się **podinterfejsy** - po jednym na VLAN, każdy z adresem bramy tego VLAN-u |
| **przełącznik warstwy 3**             | przełącznik sam trasuje ruch między VLAN-ami przez interfejsy wirtualne (**SVI**) - po jednym na VLAN; szybsze, stosowane w większych sieciach |

Adresy dla hostów w wielu VLAN-ach może wydawać jeden serwer DHCP - router przekazuje do niego zapytania przez [[DHCP#DHCP Relay|DHCP relay]].

## Konfiguracja (Cisco)
---
```
vlan 10
 name KSIEGOWOSC
vlan 20
 name IT
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10           ! port dostępowy w VLAN 10
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20 ! przez trunk przechodzą tylko VLAN-y 10 i 20
 switchport trunk native vlan 99
```

Router-on-a-stick - podinterfejsy routera:

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10              ! podinterfejs obsługuje ramki z tagiem VLAN 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

| Polecenie                  | Co pokazuje                                         |
| -------------------------- | --------------------------------------------------- |
| `show vlan brief`          | VLAN-y i przypisane do nich porty dostępowe          |
| `show interfaces trunk`    | łącza trunk, natywny VLAN i przepuszczane VLAN-y     |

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

## Częste pomyłki
---
- **Oczekiwanie komunikacji między VLAN-ami bez routera** - VLAN-y są odizolowane z założenia; do komunikacji potrzebny jest router lub przełącznik warstwy 3.
- **Ten sam adres podsieci w dwóch VLAN-ach** - każdy VLAN to osobna sieć IP.
- **Różny natywny VLAN na końcach trunku** - ruch bez tagu trafia do różnych VLAN-ów po obu stronach (Cisco zgłasza `native VLAN mismatch`).
- **VLAN nieprzepuszczany przez trunk** - przy ograniczonej liście `allowed vlan` nowy VLAN trzeba do niej dopisać.
- **Liczba VLAN-ów** - 4094, nie 4096: wartości 0 i 4095 są zarezerwowane.

## Zobacz też
---
- [[switch]] - przełączniki
- [[STP_RSTP]] - zapobieganie pętlom w sieciach z wieloma przełącznikami
- [[Routing]] - trasowanie między sieciami
- [[DHCP]] - przydzielanie adresów w wielu VLAN-ach

## Źródła
---
- https://en.wikipedia.org/wiki/VLAN
- https://pl.wikipedia.org/wiki/Wirtualna_sie%C4%87_lokalna
- https://www.youtube.com/watch?v=i2EDnuoNC1I
- https://www.youtube.com/watch?v=cjFzOnm6u1g&t=278s