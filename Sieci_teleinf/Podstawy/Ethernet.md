---
title: Ethernet
aliases:
  - IEEE 802.3
  - PoE
  - Autonegocjacja
  - Ramka Ethernet
tags:
  - todo
draft: true
---
**Ethernet** to rodzina standardów przewodowych sieci lokalnych opisana w normie **IEEE 802.3**. Obejmuje [[Modele odniesienia|warstwę fizyczną i łącza danych]]: określa media transmisyjne (skrętka, światłowód), sposób przesyłania sygnału, budowę ramki i adresowanie urządzeń adresami [[adres MAC|MAC]]. Warstwę łącza danych dzieli się na dwie podwarstwy - [[LLC]] i MAC - a Ethernet definiuje podwarstwę MAC.

%%
Wewnętrzne podwarstwy warstwy fizycznej (PCS, PMA, PMD, MII/GMII/XGMII)
%%

Pierwsze sieci Ethernet (lata 80.) używały wspólnego kabla koncentrycznego, do którego były podłączone wszystkie komputery. Później zastąpiły go skrętka i koncentratory (huby), a następnie przełączniki. Dzisiejszy Ethernet to niemal wyłącznie połączenia punkt-punkt między urządzeniem a przełącznikiem, w trybie full duplex.

## Nazewnictwo standardów
---
Nazwy standardów mają postać **`prędkość` BASE - `medium`**, np. **1000BASE-T**:
 
| Część      | Znaczenie                                                                                                  | Przykład       |
| ---------- | ---------------------------------------------------------------------------------------------------------- | -------------- |
| liczba     | prędkość w Mb/s (lub w Gb/s z literą G)                                                                    | 100, 1000, 10G |
| **BASE**   | transmisja w paśmie podstawowym ([[Transmisja w paśmie podstawowym]]) - medium przenosi tylko jeden sygnał | BASE           |
| przyrostek | rodzaj medium i odmiana                                                                                    | T, TX, SX, LR  |

Najważniejsze przyrostki:
 
| Przyrostek | Medium                                                        |
| ---------- | ------------------------------------------------------------- |
| **T**, **TX** | skrętka (TX - odmiana 100 Mb/s korzystająca z dwóch par).  |
| **FX**     | światłowód (100 Mb/s).                                        |
| **S**      | *short* - krótka fala, 850 nm, światłowód wielomodowy.       |
| **L**      | *long* - długa fala, 1310 nm, zwykle światłowód jednomodowy. |
| **E**      | *extended* - 1550 nm, światłowód jednomodowy, duże odległości. |
 
>[!info]- Pozostałe litery w nazwach
>- **X** i **R** w nazwach światłowodowych (1000BASE-**X**, 10GBASE-S**R**) oznaczają sposób kodowania: X - 8b/10b, R - 64b/66b ([[Kodowanie liniowe]]).
>- W najstarszych standardach na kablu koncentrycznym liczba na końcu oznaczała przybliżoną długość segmentu w setkach metrów: **10BASE5** - 500 m, **10BASE2** - ok. 185 m.

## Standardy
---
### Po skrętce
 
| Standard       | Norma IEEE | Przepustowość | Minimalna kategoria                      | Maks. długość kabla | Pary         |
| -------------- | ---------- | ------------- | ---------------------------------------- | ------------------- | ------------ |
| 10BASE-T       | 802.3i     | 10 Mb/s       | Cat 3                                    | 100 m               | 2 (1-2, 3-6) |
| **100BASE-TX** | 802.3u     | 100 Mb/s      | Cat 5                                    | 100 m               | 2 (1-2, 3-6) |
| **1000BASE-T** | 802.3ab    | 1 Gb/s        | Cat 5e                                   | 100 m               | 4            |
| 2.5GBASE-T     | 802.3bz    | 2,5 Gb/s      | Cat 5e                                   | 100 m               | 4            |
| 5GBASE-T       | 802.3bz    | 5 Gb/s        | Cat 6 (Cat 5e w sprzyjających warunkach) | 100 m               | 4            |
| **10GBASE-T**  | 802.3an    | 10 Gb/s       | Cat 6A (Cat 6 do ok. 55 m)               | 100 m               | 4            |
| 25G/40GBASE-T  | 802.3bq    | 25/40 Gb/s    | Cat 8                                    | 30 m                | 4            |
 
Szczegóły kabli i kategorii opisano w [[Kable miedziane]], a ograniczenie 100 m (90 m okablowania stałego + 10 m kabli krosowych) w [[Okablowanie strukturalne#Długość okablowania poziomego]].

>[!info] 2.5GBASE-T i 5GBASE-T
>Standardy z 2016 r. (znane też jako *NBASE-T* lub *multi-gigabit*) powstały, bo punkty dostępowe Wi-Fi 5/6/7 potrzebują więcej niż 1 Gb/s, a wymiana istniejącego okablowania Cat 5e/Cat 6 na Cat 6A jest kosztowna. Pozwalają uzyskać 2,5 lub 5 Gb/s na już ułożonych kablach, na pełnej długości 100 m. Porty multi-gigabit zwykle obsługują też 100 Mb/s i 1 Gb/s.
 
Większe przepustowości po skrętce wymagają wszystkich czterech par: w 1000BASE-T i szybszych każda para przesyła dane **jednocześnie w obu kierunkach** - urządzenie odejmuje od odbieranego sygnału echo własnego nadawania ([[Kasowanie echa]]).
 
>[!info]- Kodowanie sygnału
>Każdy standard inaczej zamienia bity na sygnał elektryczny ([[Kodowanie liniowe]]):
>- 10BASE-T - kodowanie Manchester,
>- 100BASE-TX - 4B5B + MLT-3 (trzy poziomy napięcia),
>- 1000BASE-T - PAM-5 (pięć poziomów),
>- 2.5G/5G/10GBASE-T - PAM-16 z kodowaniem 64b/66b.
>
>Więcej poziomów napięcia pozwala przesłać więcej bitów w jednym symbolu bez zwiększania częstotliwości - kosztem większej wrażliwości na zakłócenia, stąd wyższe wymagania wobec kabla.

%%
szybsze standardy: 25 Gb/s, 40 Gb/s, 100 Gb/s, 200/400 Gb/s — np. SFP28, QSFP+, QSFP28, DAC/AOC
standardy data center (25GBASE-SR/LR, 40GBASE-SR4/LR4, 100GBASE-SR4/LR4) i kable bezpośrednie DAC/AOC
%%
### Po światłowodzie
 
| Standard        | Przepustowość | Włókno                    | Długość fali | Zasięg                                 |
| --------------- | ------------- | ------------------------- | ------------ | -------------------------------------- |
| 100BASE-FX      | 100 Mb/s      | wielomodowe               | 1300 nm      | 2 km                                   |
| **1000BASE-SX** | 1 Gb/s        | wielomodowe               | 850 nm       | 220-550 m (zależnie od rodzaju włókna) |
| **1000BASE-LX** | 1 Gb/s        | jednomodowe / wielomodowe | 1310 nm      | 5 km (w praktyce często 10 km) / 550 m |
| **10GBASE-SR**  | 10 Gb/s       | wielomodowe               | 850 nm       | 300 m (OM3), 400 m (OM4)               |
| **10GBASE-LR**  | 10 Gb/s       | jednomodowe               | 1310 nm      | 10 km                                  |
| 10GBASE-ER      | 10 Gb/s       | jednomodowe               | 1550 nm      | 40 km                                  |
 
Światłowody stosuje się tam, gdzie skrętka nie wystarcza: na odległości powyżej 100 m (okablowanie pionowe, połączenia między budynkami), przy dużych prędkościach i w miejscach z silnymi zakłóceniami. Porty światłowodowe w przełącznikach to zwykle gniazda na wymienne moduły ([[Moduły SFP]]) - ten sam port może obsłużyć różne standardy zależnie od włożonego modułu. Rodzaje włókien i długości fal opisano w [[Transmisja światłowodowa]] i [[Kable światłowodowe]].
 
%% Zdjęcie do dodania: moduły SFP/SFP+ (światłowodowy i miedziany RJ45) obok portów przełącznika. %%

>[!tip] Jak czytać zasięgi światłowodowe
>Zasięg zależy od włókna: standardy **S** (850 nm) pracują na włóknach wielomodowych na odległość setek metrów, standardy **L/E** (1310/1550 nm) jednomodowe - na kilometry i dziesiątki kilometrów. Oba końce łącza muszą używać tego samego standardu.

## Budowa ramki
---
Dane w Ethernecie przesyła się w **ramkach**. Najczęściej używany format to **Ethernet II** (DIX):
 
| Pole                             | Rozmiar   | Opis                                                                                 |
| -------------------------------- | --------- | ------------------------------------------------------------------------------------ |
| preambuła                        | 7 B       | naprzemienne bity 1010... - synchronizacja odbiornika. Należy do warstwy fizycznej.  |
| SFD (*Start Frame Delimiter*)    | 1 B       | znacznik początku ramki (10101011).                                                  |
| **adres docelowy**               | 6 B       | [[adres MAC]] odbiorcy - może być adresem rozgłoszeniowym FF:FF:FF:FF:FF:FF.         |
| **adres źródłowy**               | 6 B       | adres MAC nadawcy.                                                                   |
| **EtherType**                    | 2 B       | protokół przenoszony w polu danych (np. IPv4, IPv6, ARP).                            |
| **dane** (*payload*)             | 46-1500 B | pakiet warstwy wyższej; krótsze dane uzupełnia się wypełnieniem (*padding*) do 46 B. |
| **FCS** (*Frame Check Sequence*) | 4 B       | suma kontrolna [[CRC]] - odbiorca odrzuca ramkę, jeśli suma się nie zgadza.          |
%% Rysunek do dodania: schemat ramki jako poziomy pasek z polami i rozmiarami; osobno zaznaczona część warstwy fizycznej (preambuła + SFD) i miejsce znacznika 802.1Q. %%

Rozmiar ramki liczy się **od adresu docelowego do FCS** (bez preambuły i SFD):
- **minimum 64 B** (14 B nagłówka + 46 B danych + 4 B FCS),
- **maksimum 1518 B** (14 + 1500 + 4),
- **1522 B** z 4-bajtowym znacznikiem **802.1Q**, wstawianym między adres źródłowy a EtherType ([[VLAN]]).
 
Maksymalny rozmiar pola danych - **1500 B** - to **MTU** Ethernetu, czyli największy pakiet [[IPv4]] lub [[IPv6]], jaki mieści się w jednej ramce.

| EtherType  | Protokół                 |
| ---------- | ------------------------ |
| 0x0800     | [[IPv4]]                 |
| 0x86DD     | [[IPv6]]                 |
| 0x0806     | [[ARP]]                  |
| 0x8100     | znacznik [[VLAN]] 802.1Q |
>[!info] Dlaczego adres docelowy jest na początku
>Przełącznik może zacząć decydować, na który port wysłać ramkę, zanim odbierze ją w całości - zaraz po odczytaniu pierwszych 6 bajtów. Z tej możliwości korzysta przełączanie metodą *cut-through* ([[Urządzenia sieciowe#Switch]]).

>[!info]- Ethernet II a IEEE 802.3, ramki jumbo
>- W oryginalnej ramce **IEEE 802.3** w miejscu EtherType znajduje się **długość** pola danych, a rodzaj protokołu określa dodatkowy nagłówek [[LLC]]. Oba formaty rozróżnia się po wartości tego pola: **≤ 1500** oznacza długość (802.3), **≥ 1536** (0x0600) - EtherType (Ethernet II). Protokoły IP używają Ethernet II; ramki 802.3 z LLC spotyka się np. w [[STP]].
>- **Ramki jumbo** (*jumbo frames*) - ramki z polem danych większym niż 1500 B, zwykle do ok. 9000 B. Nie są częścią standardu; stosuje się je np. w sieciach pamięci masowych. Wszystkie urządzenia na drodze ramki muszą mieć je włączone.
 
>[!info]- Ile danych naprawdę przesyła łącze
>Między kolejnymi ramkami musi wystąpić **przerwa międzyramkowa** (*Inter-Frame Gap*) - 12 B. Każda ramka zajmuje więc na łączu dodatkowo 7 + 1 (preambuła, SFD) + 14 (nagłówek) + 4 (FCS) + 12 (przerwa) = **38 B** ponad dane. Przy pełnych ramkach (1500 B danych) na samą zawartość przypada 1500 / 1538 ≈ **97,5%** prędkości łącza - łącze 1 Gb/s przenosi ok. 975 Mb/s danych warstwy wyższej.

%%
Ramki QinQ (802.1ad) / Baby Giants
%%
## Half duplex i full duplex
---

| Tryb            | Działanie                                                                                                         | Występowanie                                                           |
| --------------- | ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **half duplex** | urządzenie w danej chwili **albo nadaje, albo odbiera**; gdy nadają dwa urządzenia naraz, dochodzi do **kolizji** | wspólny kabel koncentryczny, koncentratory (huby)                      |
| **full duplex** | urządzenie **nadaje i odbiera jednocześnie**; kolizje nie występują                                               | połączenie z przełącznikiem lub bezpośrednio między dwoma urządzeniami |
 
W trybie full duplex łącze 100 Mb/s przesyła 100 Mb/s **w każdą stronę** jednocześnie. W 10BASE-T i 100BASE-TX kierunki są rozdzielone na osobne pary (1-2 nadawanie, 3-6 odbiór), a w 1000BASE-T i szybszych obie strony nadają tymi samymi parami dzięki kasowaniu echa.
 
Half duplex ma dziś znaczenie głównie historyczne. Standardy od 10 Gb/s wzwyż działają wyłącznie w trybie full duplex.

### CSMA/CD
 
W trybie half duplex wiele urządzeń dzieli jedno medium, więc potrzebna jest metoda dostępu do niego. Ethernet używa **CSMA/CD** (*Carrier Sense Multiple Access with Collision Detection* - wielodostęp z badaniem stanu nośnej i wykrywaniem kolizji):
1. **Nasłuch** (*carrier sense*) - urządzenie sprawdza, czy medium jest wolne. Jeśli ktoś nadaje, czeka.
2. **Nadawanie** - gdy medium jest wolne, urządzenie zaczyna nadawać i jednocześnie nasłuchuje.
3. **Wykrycie kolizji** - jeśli w tym samym czasie zaczęło nadawać inne urządzenie, sygnały się nakładają. Urządzenie przerywa nadawanie i wysyła krótki **sygnał zagłuszający** (*jam signal*), aby wszyscy wiedzieli o kolizji.
4. **Losowe odczekanie** (*backoff*) - każde z urządzeń czeka losowy czas i próbuje ponownie. Po kolejnych kolizjach zakres losowania rośnie dwukrotnie, a po **16** nieudanych próbach ramka jest odrzucana.
 
```mermaid
flowchart TD
    A[Ramka do wysłania] --> B{Medium wolne?}
    B -- nie --> B
    B -- tak --> C[Nadawanie i nasłuch]
    C --> D{Kolizja?}
    D -- nie --> E[Ramka wysłana]
    D -- tak --> F[Sygnał zagłuszający]
    F --> G{Mniej niż 16 prób?}
    G -- tak --> H[Losowe odczekanie] --> B
    G -- nie --> I[Ramka odrzucona]
```

Obszar sieci, w którym ramki mogą ze sobą kolidować, to **domena kolizyjna** - tworzą ją np. wszystkie urządzenia podłączone do jednego koncentratora. Przełącznik dzieli sieć tak, że każdy jego port to osobna domena kolizyjna, a w trybie full duplex kolizje w ogóle nie występują - CSMA/CD jest wtedy wyłączone.
%% Link do notatki z domenami rozgłoszeniowymi %%
 
>[!info]- Skąd minimalny rozmiar ramki
>Nadawca musi wykryć kolizję, **zanim skończy nadawać** ramkę - inaczej uzna ją za wysłaną poprawnie. Sygnał potrzebuje czasu, aby dotrzeć na drugi koniec sieci i wrócić, dlatego ramka musi trwać co najmniej tyle, ile ten czas. Dla 10 i 100 Mb/s ustalono go na **512 bitów** (*slot time*), czyli **64 B** - stąd minimalny rozmiar ramki. Ten sam czas jest jednostką losowego odczekania. Kolizja wykryta po przesłaniu pierwszych 64 B to **kolizja późna** (*late collision*) - w poprawnej sieci nie występuje, a jej typową przyczyną jest niedopasowanie trybu duplex.
 
>[!note] CSMA/CA
>Sieci bezprzewodowe używają odmiany **CSMA/CA** (*Collision Avoidance* - unikanie kolizji): karta radiowa nie może nasłuchiwać podczas własnego nadawania, więc nie wykryje kolizji - zamiast tego stara się jej uniknąć, a odbiór ramki potwierdza odbiorca. Opisano ją w [[WLAN]].

%%
LLDP i CDP
%%
## Autonegocjacja
---
**Autonegocjacja** (*auto-negotiation*) pozwala dwóm połączonym urządzeniom samodzielnie uzgodnić parametry łącza. Po podłączeniu kabla urządzenia wymieniają serię impulsów (*Fast Link Pulses*) z listą obsługiwanych trybów i wybierają **najlepszy wspólny** - najpierw najwyższą prędkość, a przy tej samej prędkości full duplex przed half duplex.
 
Uzgadniane są:
- **prędkość** (10 Mb/s ... 10 Gb/s),
- **tryb duplex**,
- **sterowanie przepływem** (*flow control*, 802.3x) - możliwość wysyłania ramek *pause*, które każą drugiej stronie chwilowo wstrzymać nadawanie,
- w 1000BASE-T i szybszych - **rola master/slave** (które urządzenie wyznacza zegar transmisji),
- obsługa trybu oszczędzania energii [[Energy Efficient Ethernet]] (802.3az).
 
Dla 1000BASE-T i szybszych standardów po skrętce autonegocjacja jest **obowiązkowa**. Funkcja **Auto MDI-X** (rozpoznawanie kabla prostego i skrosowanego) jest osobnym mechanizmem - opisano ją w [[Kable miedziane#Rodzaje kabli]].
 
>[!warning] Niedopasowanie trybu duplex
>Jeśli na jednym urządzeniu prędkość i duplex ustawiono **ręcznie**, a drugie działa w trybie automatycznym, druga strona nie dostaje informacji o trybie. Prędkość potrafi rozpoznać z samego sygnału, ale duplexu nie - przyjmuje wtedy **half duplex**. Powstaje **niedopasowanie trybu duplex** (*duplex mismatch*), np. 100 Mb/s full po jednej stronie i 100 Mb/s half po drugiej.
>
>Łącze działa, ale wolno i niestabilnie: strona half duplex widzi kolizje (w tym późne), a strona full duplex - uszkodzone ramki (błędy FCS). Zasada: **obie strony w trybie automatycznym albo obie ustawione ręcznie na te same wartości**.
 
>[!tip] Łącze 100 Mb/s zamiast 1 Gb/s
>Jeśli urządzenia 1 Gb/s łączą się tylko z prędkością 100 Mb/s, najczęstszą przyczyną jest kabel: 1000BASE-T wymaga wszystkich czterech par, a 100BASE-TX - tylko dwóch. Przy uszkodzonej lub niepodłączonej parze (np. 4-5 lub 7-8) wiele urządzeń automatycznie obniża prędkość (*downshift*). Warto wtedy sprawdzić kabel testerem ([[Kable miedziane#Testowanie]]).

%%
Kontrola przepływu i PFC / Pause frames (802.3x / 802.1Qbb)
%%
## PoE
---
**PoE** (*Power over Ethernet*) to przesyłanie **zasilania prądem stałym** tą samą skrętką, którą płyną dane. Urządzenie nie potrzebuje wtedy osobnego zasilacza ani gniazdka - wystarczy jeden kabel. Z PoE korzystają m.in. punkty dostępowe Wi-Fi, telefony IP i kamery.
 
Pojęcia:
- **PSE** (*Power Sourcing Equipment*) - źródło zasilania:
	- **endspan** - przełącznik z portami PoE,
	- **midspan** - **iniektor** (wstrzykiwacz) PoE wpinany między zwykły przełącznik a urządzenie.
- **PD** (*Powered Device*) - urządzenie zasilane.
 
| Standard        | Typ     | Nazwa handlowa | Moc na wyjściu PSE | Moc dostępna dla PD | Pary  |
| --------------- | ------- | -------------- | ------------------ | ------------------- | ----- |
| **802.3af** (2003) | Typ 1 | PoE          | 15,4 W             | 12,95 W             | 2     |
| **802.3at** (2009) | Typ 2 | PoE+         | 30 W               | 25,5 W              | 2     |
| **802.3bt** (2018) | Typ 3 | PoE++, 4PPoE | 60 W               | 51 W                | 2 lub 4 |
| **802.3bt** (2018) | Typ 4 | PoE++        | 90 W               | 71,3 W              | 4     |
 
Napięcie wynosi ok. **44-57 V** (wyższe standardy - od ok. 50 V). Różnica między mocą PSE a mocą dostępną dla PD to straty w kablu o długości do 100 m - przewody mają rezystancję, więc część mocy zamienia się w ciepło, a napięcie na końcu kabla jest niższe ([[Spadek napięcia]]). Nowsze standardy są zgodne wstecz: przełącznik PoE+ zasili urządzenie PoE.
 
>[!info] Jak PSE rozpoznaje urządzenie
>Port PoE nie podaje napięcia od razu. Najpierw **wykrywa** (*detection*), czy po drugiej stronie jest urządzenie PoE - podaje niskie napięcie i sprawdza charakterystyczną rezystancję (ok. 25 kΩ), którą ma tylko PD. Następnie **klasyfikuje** urządzenie, czyli ustala, ile mocy potrzebuje (**klasy** 0-3 dla 802.3af, 4 dla 802.3at, 5-8 dla 802.3bt), i dopiero wtedy włącza zasilanie. Dzięki temu do portu PoE można bezpiecznie podłączyć komputer czy drukarkę bez PoE - nie dostaną napięcia.
 
>[!warning] Pasywne PoE
>Niektóre urządzenia i zasilacze używają **pasywnego PoE** - stałego napięcia (np. 24 V lub 48 V) podawanego bez wykrywania i klasyfikacji. Takie zasilanie może **uszkodzić** urządzenie, które nie jest do niego przystosowane. Pasywne PoE nie jest zgodne ze standardem 802.3af/at/bt - przed podłączeniem trzeba sprawdzić, jakiego zasilania oczekuje urządzenie.
 
Sposoby podawania zasilania:
 
| Tryb                   | Pary z zasilaniem       | Opis                                                                    |
| ---------------------- | ----------------------- | ----------------------------------------------------------------------- |
| **Alternatywa A**      | 1-2 i 3-6               | zasilanie na parach przesyłających dane (tzw. [[Zasilanie fantomowe]]). |
| **Alternatywa B**      | 4-5 i 7-8               | zasilanie na parach wolnych w 10/100 Mb/s.                              |
| **4 pary** (802.3bt)   | wszystkie               | obie alternatywy jednocześnie - większa moc przy mniejszym prądzie w każdej parze. |
 
W 1000BASE-T wszystkie pary przenoszą dane, więc zasilanie zawsze płynie razem z danymi. Urządzenia PD zgodne ze standardem przyjmują zasilanie w obu alternatywach.
 
%% Rysunek do dodania: PSE - kabel - PD z zaznaczonymi parami dla alternatywy A, B i 4 par. Zdjęcie: iniektor PoE oraz etykieta przełącznika z budżetem mocy. %%

%%
klasy mocy i LLDP negocjacja mocy (wzmianka)
%%
 
>[!tip] Budżet mocy
>Przełącznik PoE ma **budżet mocy** - łączną moc, jaką może oddać na wszystkie porty. Zwykle jest mniejszy niż liczba portów × maksymalna moc portu, np. przełącznik z 24 portami PoE+ może mieć budżet 370 W zamiast 24 × 30 W = 720 W. Przy doborze przełącznika sumuje się zapotrzebowanie wszystkich zasilanych urządzeń.
 
>[!info]- PoE a okablowanie
>Prąd płynący w wiązce kabli nagrzewa je, a wyższa temperatura zwiększa tłumienie. Przy 802.3bt (do 90 W) ma to znaczenie w dużych wiązkach - lepiej sprawdzają się kable o grubszych żyłach (np. 23 AWG, Cat 6A). Złe połączenia (słabo zaciśnięty wtyk) mają większą rezystancję i grzeją się bardziej niż przy samej transmisji danych.
 
## Częste pomyłki
---
- **Preambuła wliczana do rozmiaru ramki** - minimalne 64 B i maksymalne 1518 B liczy się od adresu docelowego do FCS.
- **MTU jako rozmiar całej ramki** - MTU 1500 B to maksymalny rozmiar **pola danych**, ramka jest większa.
- **„Full duplex 100 Mb/s to 200 Mb/s”** - to 100 Mb/s w każdą stronę, a nie jedno połączenie 200 Mb/s.
- **Ręczne ustawienie prędkości i duplexu tylko po jednej stronie** - prowadzi do niedopasowania trybu duplex.
- **CSMA/CD w sieciach z przełącznikami** - w trybie full duplex kolizje nie występują, a CSMA/CD nie jest używane.
- **10GBASE-T na kablu Cat 6 na 100 m** - Cat 6 obsługuje 10 Gb/s tylko do ok. 55 m; na pełną długość potrzebny jest Cat 6A.
- **Każde zasilanie przez skrętkę to PoE** - pasywne PoE nie wykrywa urządzenia i może je uszkodzić.
- **Moc PSE jako moc urządzenia** - przełącznik PoE+ oddaje 30 W, ale urządzenie dostaje najwyżej 25,5 W.
 
## Zobacz też
---
- [[Kable miedziane]] - skrętka, złącza, sekwencje T568A/B
- [[Okablowanie strukturalne]] - długości łączy, kategorie i klasy
- [[Optyka]], [[Kable światłowodowe]] - transmisja światłowodowa
- [[adres MAC]] - adresowanie urządzeń w Ethernecie
- [[Urządzenia sieciowe#Switch]] - przełączanie ramek, tablica adresów MAC
- [[VLAN]] - znacznik 802.1Q
- [[LACP]] - łączenie kilku portów Ethernet w jedno łącze
- [[STP]] - zapobieganie pętlom w sieci przełączanej
- [[WLAN]] - sieci bezprzewodowe, CSMA/CA
 
## Źródła
---
- Wikipedia - Power over Ethernet (moce i typy 802.3af/at/bt): https://en.wikipedia.org/wiki/Power_over_Ethernet
- Ethernet Alliance - Overview of 802.3bt (klasy PoE, moc PSE i PD, liczba par): https://ethernetalliance.org/wp-content/uploads/2019/12/WP_EA_Overview8023bt_V2p1_FINAL.pdf
- Microchip - PoE standards (typy i klasy PoE): https://developerhelp.microchip.com/xwiki/bin/view/applications/ethernet/poe/standards/
- Wikipedia - 2.5GBASE-T and 5GBASE-T (802.3bz, wymagania kablowe): https://en.wikipedia.org/wiki/2.5GBASE-T_and_5GBASE-T
- AnandTech - IEEE 802.3bz approval (2,5 Gb/s na Cat 5e, 5 Gb/s na Cat 6, 100 m): https://www.anandtech.com/show/10720
- University of Wisconsin KB - Ethernet Media Standards and Distances (zasięgi standardów światłowodowych): https://kb.wisc.edu/7829
- Intel - Ethernet SFP+ SR/LR Optics Cable Lengths (zasięgi 1000BASE-SX, 10GBASE-SR/LR): https://www.intel.com/content/www/us/en/support/articles/000006946/ethernet-products.html
