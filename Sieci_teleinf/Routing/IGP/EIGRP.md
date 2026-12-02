---
title: EIGRP
tags:
  - "#todo"
  - igp
  - routing
---
Komunikat *Hello*:
wysyłany co 5 sekund dla dużych przepustowości połączeń lub 60 sekund dla małych przepustowości
dead - gdy nie otrzymano komunikatu 3 razy (15 sek)
multicast 224.0.0.10

nie korzysta z tcp ani udp tylko RTP
korzysta z algorytmu DUAL do obliczania najkrótszej trasy, tak aby niebyło pętli

route recomputation

stan aktywny i pasywny

komunikaty dual: update, query, reply/ack dodatkowe sia-query, sia-reply

metryka jak jest liczony koszt trasy

Reported Distance (RD, czasem nazywany advertised distance)i Feasible Distance (FD)

jak wybierana jest naljepsza ścieżka do dodania do tablicy routingu
(succesor route, feasible succesor route) 

Cechy: szybka konwergencja, skalowalność, bezklasowy (wspiera VLSM), multicast(224.0.0.10 lub FF02:\:A)

tablice: sąsiadów, topologii, interfejsów

## Wstęp do EIGRP
---
**EIGRP (*Enhanced Interior Gateway Routing Protocol*)** to zaawansowany protokół routingu typu wektor odległości, który w celu optymalizacji procesów decyzyjnych implementuje wybrane cechy protokołów stanu łącza. Pierwotnie opracowany przez firmę Cisco jako rozwiązanie własnościowe, protokół ten został częściowo upubliczniony w 2016 roku na łamach dokumentu RFC 7868. 

EIGRP opiera swoje działanie na zaawansowanym algorytmie DUAL 
(*Diffusing Update Algorithm*). Algorytm ten zapewnia matematyczną gwarancję bezpętlowej topologii na każdym etapie obliczania tras, eliminując potrzebę okresowego przesyłania pełnych tablic routingu. Zamiast tego EIGRP stosuje aktualizacje wyzwalane (*triggered updates*) oraz częściowe (*partial updates*), wysyłając informacje o zmianach wyłącznie do ruterów, na które dana modyfikacja bezpośrednio wpływa.

Dzięki modułowej architekturze opartej na modułach zależnych od protokołu sieciowego (PDM – Protocol-Dependent Modules), EIGRP charakteryzuje się pełną niezależnością od warstwy sieciowej, co pozwala na jednoczesne i odseparowane trasowanie ruchu dla protokołów IPv4 oraz IPv6, a także historycznych standardów IPX i AppleTalk.

Główne cechy:
- **Szybka konwergencja**
- **Równoważenie obciążenia**
- **Skalowalność**
- **Bezklasowość (wspiera VLSM)**
- **(PDM – Protocol-Dependent Modules)** - pełna niezależność od warstwy sieciowej, co pozwala na jednoczesne i odseparowane trasowanie ruchu dla protokołów IPv4 oraz IPv6, a także historycznych standardów IPX i AppleTalk.
- Kompatybilność z IGRP

Ruter z EIGRP utrzymuje trzy niezależne bazy danych, których funkcje i struktury przedstawiono poniżej:

| Nazwa                                       | Rola                                                                                                  | Zawartość i struktura danych                                                                                                                                                                    |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tabela sąsiadów** <br>(*Neighbor Table*)  | Monitorowanie bezpośrednich <br>relacji sąsiedzkich w <br>obrębie wspólnego segmentu sieciowego.      | Adresy IP sąsiadów, <br>interfejsy fizyczne, <br>czasy podtrzymania (Hold Time), <br>wskaźniki SRTT (Smooth Round-Trip Time) <br>oraz parametry retransmisji RTP (Reliable Transport Protocol). |
| **Tabela topologii** <br>(*Topology Table*) | Agregacja wszystkich informacji<br>routingowych otrzymanych od<br>bezpośrednich sąsiadów.             | Wszystkie prefiksy sieciowe, <br>metryki wektorowe zgłaszane przez sąsiadów, status trasy (pasywny/aktywny) <br>oraz statusy sukcesora i <br>potencjalnego sukcesora.                           |
| **Tabela routingu** <br>(*Routing Table*)   | Przechowywanie optymalnych<br>ścieżek przekazywania pakietów<br>instalowanych w systemowej bazie RIB. | Wyłącznie trasy wyznaczone jako <br>sukcesory o najniższym koszcie całkowitym dla każdego aktywnego celu.                                                                                       |
## Metryka
---
Tradycyjna metryka EIGRP jest wartością 32-bitową, obliczaną na podstawie parametrów wejściowych łącza. Bazuje ona na algorytmie skalowania zapożyczonym z protokołu IGRP, gdzie wynik końcowy mnożony jest przez stałą 256 w celu przejścia z formatu 24-bitowego na 32-bitowy. Formuła matematyczna uwzględnia wektorowe właściwości fizyczne ścieżki oraz powiązane z nimi stałe wagowe $K$ ($K_1$ do $K_5$):

$$
\text{Metryka} = \left[ \left( K_1 \cdot {\text{BW}_{\min}} + \frac{K_2 \cdot {\text{BW}_{\min}}}{256 - \text{Load}} + K_3 \cdot \text{Delay} \right) \cdot \frac{K_5}{K_4 + \text{Reliability}}\right] \cdot 256
$$
$$
{\text{BW}_{\min}} = \frac{10^7}{\text{Minimalna przepustowosc na calej sciezce w kbps}}
$$

| Zmienna metryki                  | Opis                                                                                                                                                                                                          |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bandwidth (${\text{BW}_{\min}}$) | Minimalna przepustowość trasy wyrażona w kilobitach na sekunde (kbps).<br>Przepustowość jest skalowana  i odwórona przy pomocy następującego wzoru:<br>${\text{Scaled BW} = \frac{10^7}{{\text{BW}_{\min}}}}$ |
| Delay                            | Suma opóźnień wyrażona w dziesiątkach mikrosekund (10 μs)<br>${\text{Scaled Delay} = \frac{Delay}{10}}$                                                                                                       |
| Load                             | Obciążenie trasy wyrażony jako liczba od 0 do 255 (255 to 100% obciążenia)                                                                                                                                    |
| MTU                              | Minimalny maksymalny rozmiar jednostki transmisyjnej (MTU) trasy, w bajtach. Może to być 0 lub dowolna dodatnia liczba całkowita.                                                                             |
| Reliability                      | Prawdopodobieństwo udanej transmisji pakietów wyrażone jako liczba od 0 do 255, gdzie 255 oznacza 100-procentową niezawodność, a 0 oznacza brak niezawodności.                                                |
Standardowo współczynniki $K$ przyjmują następujące wartości:
- $K_1$=$K_3$ = 1
- $K_2$=$K_4$=$K_5$ = 0

Ważnym wyjątkiem jest fakt, że gdy $K_5$ i $K_4$ = 0 to $\frac{K_5}{K_4 + \text{Reliability}}$ przyjmuje wartość 1

Po uproszczeniu z powyżej przyjętymi wartościami parametrów K powstaje wzór:
$$
\text{Metryka} = \left( K_1 \cdot {\text{BW}_{\min}} + K_3 \cdot Delay\right)\cdot 256
$$

Maksymalna wartość opóźnienia w protokole IGRP wynosiła $167,8$ sekundy (reprezentowana przez wartość szesnastkową 0xFFFFFF), co w EIGRP służy jako wskaźnik trasy nieosiągalnej. Chociaż wartość MTU jest przesyłana w aktualizacjach, nie uczestniczy bezpośrednio w obliczeniach metryki.

## Wide Metrics i skalowanie RIB
---
Podstawowym ograniczeniem metryki klasycznej jest brak precyzji w obliczeniach dla nowoczesnych interfejsów o wysokiej przepustowości. Zastosowanie stałej $10^7$ w liczniku wzoru na przepustowość powoduje, że dla każdego interfejsu o prędkości równej lub wyższej niż 10 Gbps (10 000 000 kbps) wartość $K_1 \cdot BW_{\min}$ wynosi dokładnie 1 (wartości ułamkowe są zaokrąglane w dół do zera). 

W konsekwencji EIGRP Classic nie potrafi odróżnić łącza 10 Gbps od interfejsów 40 Gbps czy 100 Gbps, co prowadzi do nieptymalnego wyboru ścieżek i błędnego rozkładu ruchu.

Aby rozwiązać ten problem, w trybie Named Mode wprowadzono algorytm EIGRP Wide Metrics, oparty na strukturach 64-bitowych. Wprowadzono nową stałą wagową $K_6$, przeznaczoną do obsługi parametrów dynamicznych, takich jak jitter, zużycie energii czy faza uśpienia energii (quiescent energy). Jednostka pomiaru opóźnienia została zmieniona z mikrosekund na pikosekundy ($10^{-12}\text{ s}$), co pozwala na dokładne różnicowanie mediów transmisyjnych o przepustowościach dochodzących do 4,2 Tbps (lub teoretycznie nawet 655 Tbps).

Kompletny wzór na obliczenie szerokiej metryki przedstawia się następująco:

$$ \text{Wide Metric} = \left[ \left( K_1 \cdot \text{Throughput}_{\min} + \frac{K_2 \cdot \text{Throughput}_{\min}}{256 - \text{Load}} + K_3 \cdot \text{Latency}_{\text{Total}} + K_6 \cdot \text{Extended} \right) \times \frac{K_5}{K_4 + \text{Reliability}} \right]$$

Uproszczony wzór dla K: ${K_1=K_2=1}$ i $K_2=K_4=K_5=K_6=0$ :

$$
\text{Wide Metric} = ( \text{Throughput}_\min + \text{Latency}_{\text{Total}} ) \times 65536
$$

Kluczowe wektory wejściowe są obliczane:
$$
\text{Throughput}_\min = \frac{10^7 \cdot 65536}{{\text{BW}_{\min}}}
$$

Dla interfejsów o przepustowości **poniżej 1 Gbps**, opóźnienie jest liczone przy pomocy:
$$
\text{Latency} = \frac{\text{Delay}*65536}{10}
$$

Dla interfejsów o przepustowości **równej lub większej niż 1 Gbps**:
$$
\text{Latency} = \frac{\text{Delay}*65536}{10 \cdot \text{BW}_\min}
$$

EIGRP Wide Metrics zachowuje pełną kompatybilność wsteczną. Jeśli ruter działający w trybie Wide Metrics nawiąże sąsiedztwo z urządzeniem klasycznym, system automatycznie konwertuje metrykę z 64-bitowej do postaci 32-bitowej, pod warunkiem zachowania spójności wag parametrów $K$ oraz zerowej wartości $K_6$.

Pojawia się tu jednak problem związany z rozmiarem danych: 64-bitowa metryka EIGRP może przybrać wartość znacznie przekraczającą 32-bitowy limit pola metryki w systemowej tablicy routingu (RIB) ruterów Cisco
($4\,294\,967\,295$). Może się tak zdarzyć przy redystrybucji tras z celowo zaniżonymi parametrami przepustowości lub w przypadku obecności bardzo wolnych segmentów, gdzie wartość Throughput osiągnie poziom rzędu $655\,360\,000\,000$.

Aby zapobiec przepełnieniu bufora RIB, wprowadzono mechanizm metric rib-scale. Przed próbą zapisania trasy w systemowej tablicy routingu, 64-bitowa metryka EIGRP jest dzielona przez zdefiniowaną wartość skalującą (domyślny dzielnik wynosi 128):

$$
\text{Koszt}_\text{RIB} = \frac{\text{Wide Metric}}{\text{metric rib-scale}}
$$

Współczynnik ten można modyfikować w zakresie od 1 do 255 za pomocą polecenia 
`metric rib-scale` w CLI. Zmiana tej wartości powoduje natychmiastowe usunięcie i ponowne zainstalowanie wszystkich tras EIGRP w tablicy routingu urządzenia.
## Algorytm DUAL kryterium bezpętlowości i asymetryczne równoważenie obciążenia
---
Algorytm DUAL na bieżąco analizuje wektory odległości przesyłane przez sąsiednie rutery. Spośród nich najlepsza trasa (*succesor*) zostaje wybrana na podstawie najmniejszego kosztu obliczonego i zgłoszonego przez routery, które mają informacje o sieci docelowej (*Reported Distance*). Istotny jest koszt trasy z routerami bezpośrednio połączonymi, których koszt jest sumowany z **RD**, wynikiem jest *Feasible Distance*, czyli koszt całkowity do sieci docelowej. 

- **Reported Distance (RD) / Advertised Distance (AD):** Całkowita metryka do sieci docelowej ogłoszona przez bezpośrednio połączonego sąsiada (koszt ścieżki z perspektywy tego sąsiada).

- **Feasible Distance (FD):** Najniższa metryka obliczona i zaakceptowana dla danej trasy docelowej od momentu przejścia tej trasy w stan pasywny (_Passive_). Jest to historyczny, optymalny koszt dotarcia do celu.

DUAL realizuje kryterium bezpętlowości poprzez bezwzględne egzekwowanie **Warunku Wykonalności (Feasibility Condition - FC)**. Warunek ten jest spełniony, gdy:

$$\large \text{RD} < \text{FD}_\text{następca} $$
Odległość zgłoszona przez sąsiada (RD) musi być mniejsza niż bieżąca odległość do celu (FD), wtedy ta trasa jest wolna od pętli. Jeżeli taki warunek zostaje spełniony to router ten zostaje oznaczony jako Potencjalny Sukcesor (Feasible Succesor, FS), stając się ścieżką zapasową w razie awarii głównego sukcesora.

W przypadku awarii głównego sukcesora, DUAL automatycznie, w czasie poniżej 50 ms, promuje FS do Sukcesora i ... #todo
## Proces nawiązywania sąsiedztwa i utrzymanie
---
# Sources EIGRP
---
https://www.youtube.com/watch?v=QyymlFWDEgM
https://pl.wikipedia.org/wiki/Enhanced_Interior_Gateway_Routing_Protocol
https://en.wikipedia.org/wiki/Enhanced_Interior_Gateway_Routing_Protocol
https://contenthub.netacad.com/legacy/RSE/5.02/pl/course/module7/7.2.2.2/7.2.2.2.html
https://www.youtube.com/watch?v=e5qYqNX6f0k
https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/ip-routing/b-ip-routing/m_ire-wid-met.html
https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/ip-routing/b-ip-routing/m_ire-enhanced-igrp.html