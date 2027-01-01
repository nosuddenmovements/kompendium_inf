---
title: Transmisja światłowodowa
aliases:
  - światłowód
  - włókno światłowodowe
  - światłowód jednomodowy
  - światłowód wielomodowy
  - aparatura numeryczna
  - okna transmisyjne
  - dyspersja
tags:
  - todo
  - level/beginner
  - level/intermediate
draft: true
---
%% STARE!!!
długości fal, okna światłowodowe i z czego wynikają, rozproszenie releigha, odbicie fresnela, tłumienie i tłumienność, straty falowodowe, mikrozgjęcia, makrozgjęcia, mikropęknięcia, dyspersja, dyspersja modowa, chromatyczna, falowodowa, opisy zjawisk, linki to kabli światłowodowych i użądzeń pasywnych, aktywnych, mody w światłowodach%%

%%NOWE
budowa włókna, załamanie i całkowite wewnętrzne odbicie, apertura, mody, jednomodowe a wielomodowe, profil skokowy i gradientowy, okna transmisyjne, tłumienie z obliczeniami, dyspersja, źródła światła i detektory%%

W **transmisji światłowodowej** używane są bardzo cienkie włókna szklane. Do transmisji wykorzystywane są modulowane fale (jedna lub więcej: [[#Mody i rodzaje włókien]]) świetlne w paśmie niewidzialnym dla ludzkiego oka, której źródłem może być laser półprzewodnikowy lub dioda elektroluminescencyjna (LED). Fakt użycia światła jako nośnika danych umożliwia przesyłanie na duże odległości i o dużych przepustowościach. W dodatku na wiązkę światła nie oddziałują [[Zakłócenia elektromagnetyczne|zakłócenia elektromagnetyczne]].

Ta notatka wyjaśnia, jak światło biegnie we włóknie i co ogranicza zasięg oraz prędkość; budowę kabli i złącza opisano w [[Kable światłowodowe]].
## Budowa włókna
---
Włókno światłowodowe składa się z trzech warstw:

| Warstwa                            | Średnica                                            | Opis                                                                                                                                                                                             |
| ---------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **rdzeń** (*core*)                 | 8-10 µm (jednomodowe), 50 lub 62,5 µm (wielomodowe) | Główny nośnik, w którym rozchodzi się fala światła.                                                                                                                                              |
| **płaszcz** (*cladding*)           | 125 µm                                              | Ma mniejszy współczynnik załamania niż rdzeń, wykorzystuje zjawisko [[#Załamanie i całkowite wewnętrzne odbicie\|całkowitego wewnętrznego odbicia]] do utrzymania fali światła wewnątrz rdzenia. |
| **pokrycie pierwotne** (*coating*) | ok. 250 µm                                          | Warstwa tworzywa, która chroni szkło przed wilgocią i zarysowaniem. Nie bierze udziału w transmisji.                                                                                             |

![[budowa_włókna_światłowodowego_jednomodowego.svg]]

Rdzeń i płaszcz to jeden kawałek szkła krzemionkowego (SiO₂). Różnią się tylko niewielką ilością **domieszek**, które zmieniają **współczynnik załamania**:

- **zwiększają go** - m.in. dwutlenek germanu (GeO₂), tlenek fosforu (P₂O₅) i tlenek glinu (Al₂O₃); najczęściej domieszkuje się germanem rdzeń,
- **zmniejszają go** - fluor (F) i tlenek boru (B₂O₃); stosuje się je w płaszczu.

## Zasada działania
---
### Załamanie i całkowite wewnętrzne odbicie

**Współczynnik załamania** $n$ to miara zmiany prędkości rozchodzenia się fali w danym ośrodku w stosunku do jej prędkości w ośrodku odniesienia, czyli w stosunku do prędkości światła w próżni.

>[!cite]
>*Ile razy wolniej światło przemieszcza się w danym ośrodku w stosunku do prędkości światła w próżni*

W szkle *n* wynosi ok. 1,47, więc światło pokonuje w nim ok. 200 000 km w ciągu sekundy, czyli 1 km w ok. 5 µs.

Na granicy dwóch materiałów światło zmienia kierunek (**załamuje się**), a część się odbija. Gdy przechodzi z materiału o większym *n* do materiału o mniejszym *n* (z rdzenia do płaszcza), możliwe są trzy przypadki:

1. **Kąt padania mniejszy od granicznego** - światło załamuje się i ucieka do płaszcza.
2. **Kąt równy granicznemu** - światło ślizga się wzdłuż granicy.
3. **Kąt większy od granicznego** - światło w całości odbija się z powrotem do rdzenia. To **całkowite wewnętrzne odbicie**.

Kąt padania mierzy się od prostej **prostopadłej** do granicy, więc duży kąt oznacza promień biegnący prawie równolegle do osi włókna. Kąt graniczny wynika ze współczynników rdzenia ($n_1$) i płaszcza ($n_2$):

$$\sin\alpha_{gr} = \frac{n_2}{n_1}$$

Dla $n_1$ = 1,48 i $n_2$ = 1,46 kąt graniczny to ok. 80,6°. We włóknie zostają więc tylko promienie odchylone od osi o mniej niż ok. 9,4°.

>[!tip] Dwa warunki całkowitego wewnętrznego odbicia
>- Rdzeń ma **większy** współczynnik załamania niż płaszcz.
>- Kąt padania jest **większy** od granicznego.

%% Grafika do dodania - granica rdzeń/płaszcz i trzy promienie: załamany (kąt mniejszy od granicznego), ślizgający się po granicy (równy), odbity w całości (większy). Zaznaczyć prostą prostopadłą i kąty liczone od niej oraz n₁ > n₂. %%

### Apertura numeryczna

Warunek odbicia ogranicza też kąt, pod jakim światło może wejść do włókna z zewnątrz. Określa go **apertura numeryczna** (NA - *Numerical Aperture*):

$$NA = \sin\theta = \sqrt{n_1^2 - n_2^2}$$

Kąt $θ$ to największe odchylenie od osi, przy którym promień będzie jeszcze prowadzony. Wszystkie takie promienie tworzą **stożek akceptacji**. Dla tych samych współczynników $NA$ wynosi 0,24, a kąt $θ$ - ok. $14°$.

| Włókno                  | Typowa $NA$   | Kąt $θ$  |
| ----------------------- | ------------- | -------- |
| wielomodowe skokowe     | ok. 0,24      | ok. 14°  |
| wielomodowe gradientowe | ok. 0,2       | ok. 12°  |
| jednomodowe             | ok. 0,11-0,14 | ok. 6-8° |

Większa apertura ułatwia wprowadzenie światła (wystarczy tańsze, mniej skupione źródło), ale wpuszcza promienie biegnące pod bardziej różnymi kątami, a to zwiększa [[#Dyspersja|dyspersję]].

%% Grafika - stożek akceptacji. https://commons.wikimedia.org/wiki/File:Optical-fibre.svg %%

## Mody światłowodowe i rodzaje włókien
---
**Mod** to jeden z możliwych sposobów rozchodzenia się światła w rdzeniu. Dozwolone są tylko niektóre drogi, a ich liczba rośnie ze średnicą rdzenia i aperturą, a maleje z długością fali.

### Jednomodowe i wielomodowe

| Cecha               | Jednomodowe (SM - *single-mode*)  | Wielomodowe (MM - *multi-mode*)     |
| ------------------- | --------------------------------- | ----------------------------------- |
| średnica rdzenia    | 8-10 µm                           | 50 lub 62,5 µm                      |
| średnica płaszcza   | 125 µm                            | 125 µm                              |
| liczba modów        | 1                                 | kilkaset                            |
| długości fal        | 1310 i 1550 nm (II i III okno)    | 850 i 1300 nm                       |
| źródło światła      | laser                             | LED lub laser VCSEL                 |
| główne ograniczenie | tłumienie, dyspersja chromatyczna | dyspersja modowa                    |
| zasięg              | kilometry i dziesiątki kilometrów | setki metrów, przy 100 Mb/s do 2 km |
| zastosowanie        | sieci szkieletowe                 | sieci w budynku, centra danych      |

Zasięgi konkretnych standardów podano w [[Ethernet#Światłowód]], a klasy włókien (OM i OS) w [[Kable światłowodowe]].

Zapis **9/125** lub **50/125** na kablu oznacza średnicę rdzenia i płaszcza w mikrometrach.

>[!warning] Obu rodzajów nie łączy się ze sobą
>Z rdzenia 50 µm do rdzenia 9 µm trafia tylko niewielka część światła, więc na takim połączeniu powstają bardzo duże straty.

>[!info]- Od czego zależy liczba modów
>Określa ją **częstotliwość znormalizowana** *V*, gdzie *a* to promień rdzenia, a *λ* - długość fali:
>
>$$V = \frac{2\pi a}{\lambda} \cdot NA$$
>
>- Dla *V* mniejszego od ok. **2,4** włókno prowadzi tylko jeden mod.
>- We włóknie gradientowym liczba modów to w przybliżeniu V²/4. Dla rdzenia 50 µm, NA 0,2 i fali 850 nm *V* wynosi ok. 37, co daje ok. 340 modów.
>
>Im krótsza fala, tym większe *V*. Dlatego włókno „jednomodowe” jest takie dopiero powyżej **długości fali odcięcia** - standardowe najpóźniej od 1260 nm. Przy 850 nm prowadzi już kilka modów.

### Profil skokowy i gradientowy

**Profil** pokazuje, jak zmienia się współczynnik załamania od osi włókna do jego brzegu.

- **Skokowy** (*step-index*) - rdzeń ma wszędzie taki sam współczynnik, który na granicy z płaszczem nagle spada. Promienie biegną po liniach prostych i odbijają się od granicy, więc te strome mają dłuższą drogę i docierają później.
- **Gradientowy** (*graded-index*) - współczynnik jest **największy w osi** i maleje stopniowo ku płaszczowi. Promienie nie odbijają się gwałtownie, tylko łagodnie zawracają się do osi. Te, które oddalają się od niej bardziej, mają dłuższą drogę, ale biegną przez szkło o mniejszym *n*, czyli **szybciej**. Dzięki temu wszystkie docierają prawie jednocześnie.

Pierwsze włókna wielomodowe były skokowe. Dziś w sieciach stosuje się gradientowe, a profil skokowy spotyka się m.in. w światłowodach plastikowych (POF). Włókna jednomodowe mają zwykle profil skokowy, ale przy jednym modzie nie powoduje to opóźnień.

![[optical_fiber_types.svg]]

## Okna transmisyjne
---
**Okno transmisyjne** to zakres długości fali, w którym włókno ma małe straty i dla którego istnieją odpowiednie nadajniki i odbiorniki. Wszystkie okna leżą w **podczerwieni**, niewidocznej dla oka ([[Fale elektromagnetyczne]]).
 
| Okno    | Długość fali                         | Włókno                     | Typowa tłumienność                                     | Zastosowanie                                      |
| ------- | ------------------------------------ | -------------------------- | ------------------------------------------------------ | ------------------------------------------------- |
| **I**   | **850 nm**                           | wielomodowe                | ok. 3 dB/km                                            | krótkie łącza w budynkach i centrach danych       |
| **II**  | **1310 nm** (w wielomodowych 1300 nm) | jednomodowe i wielomodowe | ok. 0,35 dB/km (jednomodowe), ok. 1 dB/km (wielomodowe) | łącza do kilkunastu kilometrów, sieci dostępowe  |
| **III** | **1550 nm**                          | jednomodowe                | ok. **0,2 dB/km** - najmniejsza                        | łącza dalekiego zasięgu, [[WDM]]                  |
 
Położenie okien wynika z dwóch zjawisk, które ograniczają pasmo z obu stron. Dla krótkich fal rośnie rozpraszanie światła, a powyżej ok. 1600 nm szkło zaczyna je pochłaniać. Najmniej strat jest pośrodku, przy 1550 nm. Okno 850 nm nie jest minimum tłumienia: wybrano je, bo dla tej długości fali najwcześniej powstały tanie nadajniki i odbiorniki.
 
>[!info]- Pik wodny i pasma O, E, S, C, L, U
>Między oknami II i III, przy ok. 1383 nm, starsze włókna mają wyraźny wzrost tłumienia - **pik wodny**. Powodują go jony OH⁻ pozostałe w szkle po produkcji. W nowszych włóknach (G.652.D) prawie go nie ma, więc można wykorzystać także fale z tego obszaru. Cały używany zakres podzielono na pasma:
>
>| Pasmo | Zakres (nm) | Uwagi                                                             |
>| ----- | ----------- | ----------------------------------------------------------------- |
>| O     | 1260-1360   | okno II                                                           |
>| E     | 1360-1460   | obszar piku wodnego                                               |
>| S     | 1460-1530   | m.in. pobieranie danych w sieciach [[PON]] (1490 nm)              |
>| C     | 1530-1565   | okno III, najmniejsze tłumienie, wzmacniacze optyczne             |
>| L     | 1565-1625   | rozszerzenie pasma C                                              |
>| U     | 1625-1675   | pomiary czynnych łączy                                            |

![[wykres_tłumienności_włókna.svg]]
%% do dodania na diagramie legenda z oznaczeniami oraz diagram dla low OH włókien i pasma O, E, S, C, L, U%%
## Tłumienie
---
**Tłumienie** to zmniejszenie się amplitudy impulsu, w tym przypadku sygnału optycznego. Spowodowane jest przez straty mocy optycznej wynikające z niedoskonałości falowodu.

### Straty materiałowe, rozproszenie Rayleigha i absorpcja
Światło ulega rozproszeniu z powodu zmian gęstości materiału rdzenia, a to spowodowane jest 
niedoskonałością struktury szkła. Absorpcja w zakresie pasm użytecznych (0,8–1,5 μm) jest niewielka, wzrasta natomiast przy niewielkiej nawet koncentracji zanieczyszczeń metali Fe, Cu, Cr, a zwłaszcza jonów OH⁻, zanieczyszczenia te pochłaniają światło powodując straty.
### Straty falowodowe
Straty falowodowe wynikają z niejednorodności światłowodu powodowanymi fluktuacjami średnicy rdzenia, zgięciami włókna, nierównomiernością rozkładu współczynnika załamania w rdzeniu i w płaszczu oraz wszelkimi innymi odstępstwami od geometrii idealnego światłowodu cylindrycznego. Deformacje włókna mające duży wpływ na tłumienie światłowodu to mikrozgięcia i makrozgięcia.
### Mikrozgięcia
Mikrozgięcia powstają w procesie wytwarzania włókien. Są to nieregularności kształtu rdzenia i płaszcza rozłożone wzdłuż włókna losowo lub okresowo. Wywołują w światłowodzie wielomodowym mieszanie się modów i ich konwersję w mody wyciekające do płaszcza. W światłowodzie jednomodowym mikrozgięcia powodują natomiast rozmycie modu.
### Makrozgięcia
Tłumienie wywołane makrozgięciami, czyli wywołane fizycznym zakrzywieniem włókna światłowodowego, jest pomijalnie małe dla promieni zakrzywień większych od kilku centymetrów (jest to zależne od [[Kable światłowodowe|rodzaju włókna]]). Mniejsze powodują zmianę współczynnika załamania w obszarze zgięcia, co także prowadzi do tworzenia się modów wyciekających i uwidacznia się efektem świecenia włókna na powierzchni. Straty mocy sygnału powodowane są również przez przesunięcia, rozsunięcia oraz wzajemny obrót światłowodów.

%%odbicie fresnela%%

W całym łączu dochodzą straty na spawach i złączach ([[Łączenie światłowodów]]). Ich sumowanie, czyli bilans mocy, opisano w [[Pomiary światłowodów]].

### Obliczanie tłumienia i tłumienności
%%do poprawki%%
Dwa podobne pojęcia oznaczają co innego:

- **tłumienie** *A* \[dB] - strata na całym odcinku,
- **tłumienność jednostkowa** *α* \[dB/km] - strata na jednym kilometrze. Pozwala porównywać odcinki o różnej długości.
 
$$A = 10 \cdot \log_{10}\frac{P_{we}}{P_{wy}} \qquad\qquad \alpha = \frac{A}{L}$$

- $P_{we}$, $P_{wy}$ - moc na wejściu i wyjściu, obie w tych samych jednostkach (np. mW),
- $L$ - długość odcinka w kilometrach.

Gdy moce podano w dBm, logarytm nie jest potrzebny - wystarczy odejmowanie: $A = P_{we} - P_{wy}$. Obie jednostki opisano w [[Decybel]].

| Tłumienie       | 3 dB | 6 dB | 10 dB | 20 dB | 30 dB |
| --------------- | ---- | ---- | ----- | ----- | ----- |
| **Spadek mocy** | 50%  | 25%  | 10%   | 1%    | 0,1%  |

>[!warning] Znak wyniku
>Tłumienie podaje się jako liczbę dodatnią. Gdy odejmie się moce w odwrotnej kolejności (wyjście - wejście), wychodzi zmiana poziomu, np. -14 dB. Oznacza to samo: sygnał osłabł o 14 dB. Przy ujemnych wartościach dBm potrzebny jest nawias.

## Dyspersja
---
**Dyspersja** to rozciąganie się impulsu światła w czasie. W wyniku różnic w prędkości poruszania się fal o różnych długościach fale wysłane jednocześnie nie docierają do odbiornika w tym samym czasie. W rezultacie na wyjściu pojawia się szerszy impuls, którego długość rośnie wraz ze wzrostem długości światłowodu. Przepływność transmisyjna włókna jest więc określona przez to, jak blisko siebie można transmitować kolejne impulsy bez ich wzajemnego nakładania się na siebie (przy zbyt bliskich impulsach zleją się one w światłowodzie w jedną ciągłą falę). Dyspersja ogranicza długość światłowodu, przez który może być transmitowany sygnał. 

### Dyspersja modowa (międzymodowa)
**Dyspersja modowa** występuje w światłowodach wielomodowych. Impuls światła wiedziony przez światłowód, z których prawie każdy, na skutek różnych kątów odbicia od granicy rdzenia, ma do przebycia inną długość drogi między odbiornikiem a nadajnikiem. Ograniczenie dyspersji modowej i zwiększenie pasma światłowodów wielomodowych uzyskano, wprowadzając włókna gradientowe

### Dyspersja chromatyczna
Impuls optyczny wysyłany przez nadajnik **nie składa się wyłącznie z jednej wiązki światła** o dokładnej długości fali np. dla okna transmisyjnego. Składają się na nią zjawiska dyspersji materiałowej i falowodowej.

### Dyspersja materiałowa
Dyspersja materiałowa powodowana jest zmianą współczynnika załamania rdzenia w funkcji długości fali. Ponieważ nie istnieje źródło światła ściśle monochromatyczne, gdyż każdy impuls światła składa się z grupy rozproszonych częstotliwości optycznych rozchodzących się z różną prędkością, docierający po przebyciu fragmentu włókna mod charakteryzuje się rozmyciem w czasie.
### Dyspersja falowodowa
Dyspersja falowodowa jest to zależność efektywnego współczynnika załamania od częstotliwości. Dyspersja falowodowa częściowo powodowana jest wędrowaniem wiązki przez płaszcz światłowodu. Szybkość rozchodzenia się zależy od właściwości materiałowych płaszcza.

### Dyspersja polaryzacyjna
%%do uzupełnienia%%

>[!tip] 1310 czy 1550 nm
>W standardowym włóknie jednomodowym (G.652) fala **1310 nm** ma prawie zerową dyspersję chromatyczną, a **1550 nm** najmniejsze tłumienie.
 
%% Grafika do dodania - dwa impulsy (bity 1, 1) na wejściu, w połowie i na końcu włókna: coraz szersze i niższe, na końcu zlewają się w jeden. Obok to samo z samym tłumieniem - impulsy maleją, ale się nie rozszerzają. %%
 
>[!example]- Dyspersja modowa w liczbach
>Włókno skokowe o długości 1 km, *n* rdzenia 1,48 i płaszcza 1,46:
>- promień biegnący wzdłuż osi dociera po ok. 4,94 µs,
>- najbardziej stromy ma drogę dłuższą 1,48 / 1,46 raza i dociera ok. **68 ns** później.
>
>Przy 100 Mb/s jeden bit trwa 10 ns, więc impuls zachodziłby na ok. 7 następnych bitów. Dlatego włókien skokowych nie używa się w szybkich sieciach.
 
>[!info]- Dyspersja chromatyczna w liczbach
>Podaje się ją w **ps/(nm·km)**: o ile pikosekund rozciągnie się impuls na 1 km włókna, jeśli widmo nadajnika ma szerokość 1 nm. We włóknie G.652 wynosi ona zero przy ok. 1310 nm (materiałowa i falowodowa mają przeciwne znaki i się znoszą), a przy 1550 nm - do 18 ps/(nm·km).
>
>Rozciągnięcie impulsu po 1 km przy 1550 nm:
>- dioda LED o widmie 50 nm: 18 · 50 = 900 ps,
>- laser o widmie 0,5 nm: 18 · 0,5 = 9 ps.
>
>Laser daje więc 100 razy mniejsze zniekształcenie i dlatego stosuje się go w łączach jednomodowych.
>

## Zobacz też
---
- [[Kable światłowodowe]] - klasy włókien, budowa kabli, oznaczenia i złącza
- [[Łączenie światłowodów]] - spawanie, złącza i ich straty
- [[Pomiary światłowodów]] - miernik mocy, bilans mocy, reflektometr
- [[PON]] - sieci światłowodowe do abonenta
- [[Ethernet#Światłowód]] - standardy i zasięgi
- [[Decybel]] - dB, dBm i przeliczanie mocy

## Źródła
---
- Wikipedia - Światłowód: https://pl.wikipedia.org/wiki/%C5%9Awiat%C5%82ow%C3%B3d
- TIM - Budowa i zastosowanie włókien światłowodowych: https://www.tim.pl/strefa-porad/budowa-i-zastosowanie-wlokien-swiatlowodowych
- Zintegrowana Platforma Edukacyjna - Światłowody (współczynniki załamania, liczba modów, przyczyny tłumienia, dyspersja): https://zpe.gov.pl/a/swiatlowody/DvyEtfDl1
- Zintegrowana Platforma Edukacyjna - Technika światłowodowa: https://zpe.gov.pl/a/technika-swiatlowodowa/Dy4PKUPJA
- Uniwersytet Warmińsko-Mazurski - Optoelektronika, wykład W01 (apertury i kąty akceptacji): https://uwm.edu.pl/keie/optoelektr/W01.pdf
- Przegląd Elektrotechniczny 2/2015 - Torbus, Dutkiewicz, Projektowanie jednomodowych światłowodów telekomunikacyjnych (wpływ domieszek na współczynnik załamania): https://michal037.github.io/tofma/src/pdf/Torbus_Dutkiewicz_PJSTDCWMZF.pdf
- Corning - SMF-28e+ LL Product Information (włókno G.652.D: wymiary, NA, tłumienność, dyspersja, fala odcięcia): https://www.corning.com/media/worldwide/coc/documents/Fiber/SMF-28e%2BLL.pdf
- ITU-T - Recommendation G.652 (zerowa dyspersja ok. 1310 nm): https://www.itu.int/dms_pubrec/itu-t/rec/g/T-REC-G.652-202408-I!!SUM-HTM-E.htm
- Fiber Optic Association - Multimode Cable Plants (tłumienność włókien wielomodowych): https://thefoa.org/tech/OM.html
- Fiber Optic Association - Optical Fiber Testing (przyczyny tłumienia, skąd wzięły się okna): https://www.foa.org/tech/ref/testing/test/loss.html
- Fiber Optic Association - OSP Fiber Optic Transmission Systems (źródła, detektory, pasma O-U): https://thefoa.org/tech/ref/OSP/OSPdatalink.html
- Universidad Politécnica de Madrid - Open Course, Subject 8: LEDs and Lasers (szerokość widma LED i lasera): https://moodle.upm.es/en-abierto/pluginfile.php/48417/mod_label/intro/subject-8.pdf
