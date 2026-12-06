---
title: IPv4
aliases:
tags:
  - level/beginner
  - ipv4
draft: false
---
Aby komunikacja w protokole IP była możliwa, każdy host lub interfejs (fizyczny lub logiczny) musi mieć unikalny identyfikator w obrębie danej sieci - **adres IP**. Na jego podstawie pakiety są kierowane przez sieć do właściwego odbiorcy. Adres IP należy do warstwy sieciowej (zobacz [[Modele odniesienia]]), w odróżnieniu od [[adres_MAC|adresu MAC]], który działa tylko w obrębie sieci lokalnej.
 
Adres IPv4 to liczba 32-bitowa, zapisywana jako cztery liczby dziesiętne oddzielone kropkami. Każda z nich odpowiada 8 bitom - **oktetowi** - i może mieć wartość od 0 do 255. Zapis dziesiętny służy ludziom; urządzenia operują na zapisie binarnym.

```
Zapis binarny:     11000000.10101000.01100100.00000001
Zapis dziesiętny:  192     .168     .100     .1
```

## Zamiana dziesiętny ↔ binarny
---
Każdy bit oktetu ma swoją wagę. Wartość dziesiętna to suma wag bitów ustawionych na 1:
 
| Bit   | 1.  | 2. | 3. | 4. | 5. | 6. | 7. | 8. |
| ----- | --- | -- | -- | -- | -- | -- | -- | -- |
| Waga  | 128 | 64 | 32 | 16 | 8  | 4  | 2  | 1  |
 
>[!example] Przykłady
>- `11000000` = 128 + 64 = **192**
>- `01100100` = 64 + 32 + 4 = **100**
>- **77** = 64 + 8 + 4 + 1 = `01001101` - od lewej: czy 128 mieści się w 77? Nie → `0`. Czy 64? Tak → `1`, zostaje 13. Czy 32? Nie → `0`. 16? Nie → `0`. 8? Tak → `1`, zostaje 5. 4? Tak → `1`, zostaje 1. 2? Nie → `0`. 1? Tak → `1`.
 
Osiem jedynek (`11111111`) daje maksymalną wartość oktetu - 255.
 
## Część sieci i część hosta
---
Każdy adres IP składa się z dwóch części: bity liczone od lewej określają **sieć**, a pozostałe - **hosta** w tej sieci. Pakiet musi najpierw trafić do właściwej sieci, a dopiero w niej do konkretnego hosta.
 
Granicę między częściami wyznacza **maska podsieci** - również liczba 32-bitowa, zapisywana tak jak adres. W zapisie binarnym maska to ciąg jedynek (część sieci), po którym następuje ciąg zer (część hosta):
 
```
Maska binarnie:    11111111.11111111.11111111.00000000
Maska dziesiętnie: 255     .255     .255     .0
```
 
Maskę zapisuje się też w formacie **CIDR** (*Classless Inter-Domain Routing*): liczba po ukośniku oznacza liczbę jedynek w masce, czyli długość części sieci (**prefiks**). Dla powyższej maski: `/24`, a pełny zapis adresu z maską: `192.168.100.1/24`.
 
Ponieważ jedynki w masce są zawsze ciągłe, oktet maski może przyjąć tylko jedną z dziewięciu wartości:
 
| Binarnie   | `10000000` | `11000000` | `11100000` | `11110000` | `11111000` | `11111100` | `11111110` | `11111111` | `00000000` |
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
| Dziesiętnie | 128       | 192        | 224        | 240        | 248        | 252        | 254        | 255        | 0          |

### Dlaczego maska musi być ciągła
 
Dla adresu 192.168.1.100 załóżmy maskę nieciągłą `255.255.0.255`. Adres sieci uzyskuje się operacją logiczną AND adresu i maski (bit wyniku jest 1 tylko wtedy, gdy oba bity są 1):
 
```
Adres:  11000000.10101000.00000001.01100100   (192.168.1.100)
Maska:  11111111.11111111.00000000.11111111   (255.255.0.255)
AND:    11000000.10101000.00000000.01100100   (192.168.0.100)
```
 
Wynik nie pozwala jednoznacznie określić, gdzie kończy się część sieci, a zaczyna część hosta. Takiej maski nie da się też zapisać w formacie CIDR. Dlatego maski nieciągłe są niedozwolone.

## Adresy w sieci
---
W każdej sieci dwa adresy mają specjalne znaczenie i nie można ich przypisać hostom:
 
| Adres                    | Bity części hosta | Znaczenie                                                    |
| ------------------------ | ----------------- | ------------------------------------------------------------ |
| **adres sieci**          | same zera         | identyfikuje całą sieć, np. w tablicy routingu               |
| **adres rozgłoszeniowy** (*broadcast*) | same jedynki | pakiet wysłany na ten adres otrzymują wszystkie hosty w sieci |
| **adresy hostów**        | pozostałe         | adresy przypisywane interfejsom urządzeń                     |
 
Liczba adresów dostępnych dla hostów:
 
$$\text{liczba hostów} = 2^{h} - 2$$
 
gdzie $h$ to liczba bitów części hosta (32 minus prefiks). Odejmuje się 2 - adres sieci i adres rozgłoszeniowy.
 
| Prefiks | Maska             | Bity hosta | Adresów | Hostów     |
| ------- | ----------------- | ---------- | ------- | ---------- |
| `/8`    | 255.0.0.0         | 24         | 16 777 216 | 16 777 214 |
| `/16`   | 255.255.0.0       | 16         | 65 536  | 65 534     |
| `/20`   | 255.255.240.0     | 12         | 4096    | 4094       |
| `/24`   | 255.255.255.0     | 8          | 256     | 254        |
| `/25`   | 255.255.255.128   | 7          | 128     | 126        |
| `/26`   | 255.255.255.192   | 6          | 64      | 62         |
| `/27`   | 255.255.255.224   | 5          | 32      | 30         |
| `/28`   | 255.255.255.240   | 4          | 16      | 14         |
| `/29`   | 255.255.255.248   | 3          | 8       | 6          |
| `/30`   | 255.255.255.252   | 2          | 4       | 2          |
 
>[!info] Prefiksy `/31` i `/32`
>- `/32` oznacza pojedynczy adres - używany np. dla interfejsów loopback routerów i w trasach do jednego hosta.
>- `/31` daje dwa adresy bez adresu sieci i rozgłoszeniowego (RFC 3021). Stosowany na łączach punkt-punkt między routerami, gdzie oszczędza adresy w porównaniu z `/30`.
 
Bramie domyślnej sieci zwyczajowo przypisuje się pierwszy (lub ostatni) adres hosta, np. `192.168.1.1` w sieci `192.168.1.0/24`.
 
## Obliczanie adresów sieci
---
Na podstawie adresu hosta i maski wyznacza się adres sieci, adres rozgłoszeniowy i zakres adresów hostów.
 
### Metoda binarna
 
>[!example] 192.168.10.77/26
>1. Maska `/26` = 26 jedynek: `255.255.255.192`. Część hosta to 6 ostatnich bitów - pierwsze trzy oktety należą w całości do sieci, więc obliczenia dotyczą tylko czwartego.
>2. Czwarty oktet adresu i maski binarnie:
>```
>Adres:  77  = 01|001101
>Maska:  192 = 11|000000
>```
>3. **Adres sieci** - AND (bity hosta wyzerowane): `01|000000` = 64 → **192.168.10.64**
>4. **Adres rozgłoszeniowy** - bity hosta ustawione na 1: `01|111111` = 127 → **192.168.10.127**
>5. **Zakres hostów** - od adresu sieci + 1 do adresu rozgłoszeniowego − 1: **192.168.10.65 - 192.168.10.126**
>6. **Liczba hostów**: 2⁶ − 2 = **62**
 
### Metoda szybka - rozmiar bloku
 
Sieci o danej masce zaczynają się co stałą liczbę adresów - **rozmiar bloku** = 256 − wartość oktetu maski, który nie jest równy 255 ani 0 (oktet „interesujący”).
 
>[!example] 172.16.45.200/20
>1. Maska `/20` = `255.255.240.0`. Interesuje nas trzeci oktet (240).
>2. Rozmiar bloku: 256 − 240 = **16**. Sieci w trzecim oktecie zaczynają się od 0, 16, 32, 48, ...
>3. Wartość 45 mieści się w bloku 32-47.
>4. **Adres sieci**: 172.16.**32**.0 - oktety za 240 przyjmują wartość 0.
>5. **Adres rozgłoszeniowy**: 172.16.**47**.255 - ostatnia wartość bloku, a oktety za nim 255.
>6. **Zakres hostów**: 172.16.32.1 - 172.16.47.254
>7. **Liczba hostów**: 32 − 20 = 12 bitów hosta → 2¹² − 2 = **4094**
 
Podział jednej sieci na mniejsze podsieci opisano w [[Podział na podsieci]].
 
## Rodzaje transmisji
---
 
| Rodzaj        | Odbiorca                                  | Przykład adresu                                       |
| ------------- | ----------------------------------------- | ----------------------------------------------------- |
| **unicast**   | jeden host                                | `192.168.1.10`                                        |
| **broadcast** | wszystkie hosty w sieci                   | `192.168.1.255` (adres rozgłoszeniowy sieci `/24`), `255.255.255.255` (wszystkie hosty w sieci lokalnej - używany np. przez [[DHCP]]) |
| **multicast** | hosty, które dołączyły do grupy           | `224.0.0.5` - wszystkie routery [[OSPF]]              |
 
Rozgłoszenia nie są przekazywane przez routery - obejmują tylko sieć lokalną.
 
## Przydział adresów
---
### Adresy publiczne i prywatne
 
**Adresy publiczne** są unikalne w całym Internecie. Przydziela je organizacja IANA regionalnym rejestrom (w Europie RIPE NCC), a te - dostawcom Internetu i organizacjom. Pula wolnych adresów IPv4 praktycznie się wyczerpała, co jest głównym powodem stosowania [[NAT i PAT|NAT]] i wprowadzenia [[IPv6]].
 
**Adresy prywatne** (RFC 1918) można swobodnie stosować w sieciach lokalnych. Nie są przekazywane w Internecie - hosty w sieciach lokalnych mogą mieć dostęp do Internetu poprzez stosowanie NAT.
 
| Zakres                          | Prefiks           |
| ------------------------------- | ----------------- |
| 10.0.0.0 - 10.255.255.255       | `10.0.0.0/8`      |
| 172.16.0.0 - 172.31.255.255     | `172.16.0.0/12`   |
| 192.168.0.0 - 192.168.255.255   | `192.168.0.0/16`  |
 
### Adresy specjalne
 
| Zakres              | Przeznaczenie                                                                                                                                       |
| ------------------- | ---------------------------------------------------------------------------------- |
| `0.0.0.0/8`         | „ta sieć”; `0.0.0.0` oznacza adres nieokreślony (np. host bez adresu wysyłający zapytanie DHCP), a w tablicy routingu `0.0.0.0/0` to trasa domyślna |
| `127.0.0.0/8`       | pętla zwrotna (*loopback*) - komunikacja z samym sobą, zwykle `127.0.0.1`                                                                           |
| `169.254.0.0/16`    | APIPA - adres nadawany automatycznie, gdy host nie otrzyma adresu z serwera DHCP                                                                    |
| `100.64.0.0/10`     | współdzielona przestrzeń dostawców (CGNAT, zobacz [[NAT i PAT]])                                                                                    |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | adresy do dokumentacji i przykładów                                                                                                                 |
| `224.0.0.0/4`       | multicast (dawna klasa D)                                                                                                                           |
| `240.0.0.0/4`       | zarezerwowane (dawna klasa E)                                                                                                                       |
| `255.255.255.255`   | rozgłoszenie w sieci lokalnej                                                                                                                       |
 
>[!tip] APIPA jako wskazówka
>Adres `169.254.x.x` wskazuje zazwyczaj, że host nie uzyskał adresu z DHCP i zastosował automatyczne adresowanie lokalne (APIPA). Może to świadczyć o problemie z serwerem DHCP, łącznością lub konfiguracją sieci.
 
## Klasy adresów
---
Pierwotnie adresy IPv4 dzielono na pięć klas. Klasę i domyślną maskę określały pierwsze bity adresu:
 
| Klasa | Pierwsze bity | Zakres adresów              | Domyślna maska       |
| ----- | ------------- | --------------------------- | -------------------- |
| A     | `0`           | 0.0.0.0 - 127.255.255.255   | 255.0.0.0 (/8)       |
| B     | `10`          | 128.0.0.0 - 191.255.255.255 | 255.255.0.0 (/16)    |
| C     | `110`         | 192.0.0.0 - 223.255.255.255 | 255.255.255.0 (/24)  |
| D     | `1110`        | 224.0.0.0 - 239.255.255.255 | brak (multicast)     |
| E     | `1111`        | 240.0.0.0 - 255.255.255.255 | brak (zarezerwowane) |
 
W klasie A sieci `0.0.0.0/8` i `127.0.0.0/8` są zarezerwowane, dlatego jako jej zakres często podaje się 1.0.0.0 - 126.255.255.255.
 
Podział na sztywne klasy wyszedł z użycia w latach 90-tych wraz z wprowadzeniem CIDR i VLSM (zobacz [[Podział na podsieci]]). Obecnie maskę dobiera się do potrzeb, niezależnie od pierwszego oktetu - np. `10.1.1.0/24` czy `192.168.0.0/22` są poprawnymi sieciami. Nazwy klas przetrwały jednak w potocznym języku („sieć klasy C” = sieć `/24`).
 
## Maska wildcard
---
**Maska wildcard** (odwrotna) to maska podsieci z zamienionymi bitami: zera oznaczają bity, które muszą się zgadzać, a jedynki - bity dowolne. Oblicza się ją, odejmując każdy oktet maski od 255:
 
```
  255.255.255.255
− 255.255.255.192   (maska /26)
= 0.0.0.63          (wildcard)
```
 
Maski wildcard używa się w urządzeniach Cisco - w listach kontroli dostępu (ACL) oraz w poleceniu `network` protokołów [[OSPF]] i [[EIGRP]]:
 
```
network 192.168.10.64 0.0.0.63 area 0
```
 
W ACL maska wildcard nie musi być ciągła - np. `0.0.0.254` dopasowuje adresy o tej samej parzystości ostatniego oktetu.
 
## Częste pomyłki
---
- **Pominięcie odjęcia 2** przy liczeniu hostów - sieć `/24` ma 256 adresów, ale tylko 254 hosty.
- **Przypisanie hostowi adresu sieci lub rozgłoszeniowego**, np. `192.168.10.64/26` - to adres sieci, nie hosta.
- **Nieistniejąca wartość oktetu maski**, np. `255.255.255.100` - oktet maski może mieć tylko wartości z tabeli w sekcji o masce.
- **Myślenie klasami** - adres `10.0.5.1` nie musi mieć maski `/8`, a `192.168.1.1` maski `/24`.
- **Niepełny zakres prywatny 172.16.0.0/12** - obejmuje 172.16.x.x do 172.31.x.x, a nie tylko 172.16.x.x.
- **Rozmiar bloku liczony nie w tym oktecie** - interesujący jest oktet maski różny od 255 i 0.
 
## Zobacz też
---
- [[Podział na podsieci]] - dzielenie sieci, VLSM, sumaryzacja
- [[NAT i PAT]] - dostęp do Internetu z adresów prywatnych
- [[IPv6]] - następca IPv4
- [[DHCP]] - automatyczne przydzielanie adresów
- [[Konfiguracja sieci]] - ustawianie adresu w Linuksie
 

## Źródła
---
https://netbe.pl/adresowanie-ipv4-budowa-adresow-obliczenia-podzial-na-podsieci/
https://pl.wikipedia.org/wiki/Protok%C3%B3%C5%82_internetowy
https://pl.wikipedia.org/wiki/IPv4#Adres_IP
https://www.youtube.com/watch?v=2TZCfTgopeg