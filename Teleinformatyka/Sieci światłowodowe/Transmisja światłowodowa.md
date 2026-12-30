---
title: Transmisja światłowodowa
aliases:
  - światłowód
  - włókno światłowodowe
  - światłowód jednomodowy
  - światłowód wielomodowy
  - aperatura numeryczna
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

**Światłowód** przesyła dane impulsami światła w cienkim włóknie szklanym. W porównaniu z miedzią ma wielokrotnie mniejsze straty, a szkło nie przewodzi prądu, więc jest odporne na [[Zakłócenia elektromagnetyczne|zakłócenia elektromagnetyczne]]. Ta notatka wyjaśnia, jak światło biegnie we włóknie i co ogranicza zasięg oraz prędkość; budowę kabli i złącza opisano w [[Kable światłowodowe]].

## Budowa włókna
---
Włókno ma trzy warstwy:

| Warstwa                    | Typowa średnica                                            | Zadanie                                                                                       |
| -------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **rdzeń** (*core*)         | 8-10 µm (jednomodowe), 50 lub 62,5 µm (wielomodowe)        | Prowadzi światło.                                                                             |
| **płaszcz** (*cladding*)   | 125 µm                                                     | Ma mniejszy współczynnik załamania niż rdzeń, dzięki czemu zatrzymuje w nim światło.          |
| **pokrycie** (*coating*)   | ok. 250 µm                                                 | Warstwa tworzywa, która chroni szkło przed wilgocią i zarysowaniem. Nie bierze udziału w transmisji. |

Rdzeń i płaszcz to jeden kawałek szkła krzemionkowego (SiO₂). Różnią się tylko niewielką ilością **domieszek**, które zmieniają **współczynnik załamania**:

- **zwiększają go** - m.in. dwutlenek germanu (GeO₂), tlenek fosforu (P₂O₅) i tlenek glinu (Al₂O₃); najczęściej domieszkuje się germanem rdzeń,
- **zmniejszają go** - fluor (F) i tlenek boru (B₂O₃); stosuje się je w płaszczu.

%% Grafika - budowa włókna: rdzeń, płaszcz, pokrycie, z wymiarami. Gotowa na Commons: https://commons.wikimedia.org/wiki/File:Singlemode_fibre_structure.svg (Bob Mellish, wersja SVG: Benchill; CC BY-SA 3.0). Numery na rysunku trzeba podpisać: 1 - rdzeń 8-10 µm, 2 - płaszcz 125 µm, 3 - pokrycie 250 µm, 4 - powłoka ochronna 400 µm. Lepsza byłaby własna: przekroje włókna jednomodowego i wielomodowego obok siebie w tej samej skali - widać wtedy, że różni się tylko rdzeń. %%

## Jak światło zostaje w rdzeniu
---
### Załamanie i całkowite wewnętrzne odbicie

**Współczynnik załamania** *n* mówi, ile razy wolniej światło biegnie w danym materiale niż w próżni. W szkle *n* wynosi ok. 1,47, więc światło pokonuje w nim ok. 200 000 km w ciągu sekundy, czyli 1 km w ok. 5 µs.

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

%% Grafika do narysowania - granica rdzeń/płaszcz i trzy promienie: załamany (kąt mniejszy od granicznego), ślizgający się po granicy (równy), odbity w całości (większy). Zaznaczyć prostą prostopadłą i kąty liczone od niej oraz n₁ > n₂. %%

### Apertura numeryczna
 
Warunek odbicia ogranicza też kąt, pod jakim światło może wejść do włókna z zewnątrz. Określa go **apertura numeryczna** (NA - *Numerical Aperture*):

$$NA = \sin\theta = \sqrt{n_1^2 - n_2^2}$$

Kąt *θ* to największe odchylenie od osi, przy którym promień będzie jeszcze prowadzony. Wszystkie takie promienie tworzą **stożek akceptacji**. Dla tych samych współczynników NA wynosi 0,24, a kąt *θ* - ok. 14°.

| Włókno                  | Typowa NA     | Kąt *θ*  |
| ----------------------- | ------------- | -------- |
| wielomodowe skokowe     | ok. 0,24      | ok. 14°  |
| wielomodowe gradientowe | ok. 0,2       | ok. 12°  |
| jednomodowe             | ok. 0,11-0,14 | ok. 6-8° |

Większa apertura ułatwia wprowadzenie światła (wystarczy tańsze, mniej skupione źródło), ale wpuszcza promienie biegnące pod bardziej różnymi kątami, a to zwiększa [[#Dyspersja|dyspersję]].

%% Grafika - stożek akceptacji. Gotowa na Commons: https://commons.wikimedia.org/wiki/File:Optical-fibre.svg (Gringer; domena publiczna). Rysunek ma czarne linie bez tła, więc w ciemnym motywie będzie nieczytelny - lepiej przerysować z polskimi podpisami i zaznaczonym kątem θ. %%

## Mody i rodzaje włókien
---
**Mod** to jeden z możliwych sposobów rozchodzenia się światła w rdzeniu. W uproszczeniu można go sobie wyobrazić jako jedną drogę promienia: na wprost, odbijającą się rzadko albo często. Dozwolone są tylko niektóre drogi, a ich liczba rośnie ze średnicą rdzenia i aperturą, a maleje z długością fali.

### Jednomodowe i wielomodowe

| Cecha               | Jednomodowe (SM - *single-mode*)         | Wielomodowe (MM - *multi-mode*)     |
| ------------------- | ---------------------------------------- | ----------------------------------- |
| średnica rdzenia    | 8-10 µm                                  | 50 lub 62,5 µm                      |
| średnica płaszcza   | 125 µm                                   | 125 µm                              |
| liczba modów        | 1                                        | kilkaset                            |
| długości fal        | 1310 i 1550 nm                           | 850 i 1300 nm                       |
| źródło światła      | laser                                    | LED lub laser VCSEL                 |
| główne ograniczenie | tłumienie, dyspersja chromatyczna        | dyspersja modowa                    |
| zasięg              | kilometry i dziesiątki kilometrów        | setki metrów, przy 100 Mb/s do 2 km |
| zastosowanie        | sieci operatorów, łącza między budynkami | sieci w budynku, centra danych      |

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
- **Gradientowy** (*graded-index*) - współczynnik jest **największy w osi** i maleje stopniowo ku płaszczowi. Promienie nie odbijają się gwałtownie, tylko łagodnie zawracają do osi. Te, które oddalają się od niej bardziej, mają dłuższą drogę, ale biegną przez szkło o mniejszym *n*, czyli **szybciej**. Dzięki temu wszystkie docierają prawie jednocześnie.

Pierwsze włókna wielomodowe były skokowe. Dziś w sieciach stosuje się gradientowe, a profil skokowy spotyka się m.in. w światłowodach plastikowych (POF). Włókna jednomodowe mają zwykle profil skokowy, ale przy jednym modzie nie powoduje to opóźnień.

### Rozpoznawanie na rysunku

Typowe zadanie egzaminacyjne pokazuje przekrój, wykres współczynnika załamania i drogę promieni:

| Rodzaj włókna               | Rdzeń na przekroju | Wykres współczynnika załamania   | Droga promieni                                       | Impuls na wyjściu          |
| --------------------------- | ------------------ | -------------------------------- | ---------------------------------------------------- | -------------------------- |
| **wielomodowe skokowe**     | duży               | szeroki prostokątny „schodek”    | **zygzak** - linie łamane odbijające się od płaszcza | niski i mocno rozciągnięty |
| **wielomodowe gradientowe** | duży               | łagodny **łuk** z maksimum w osi | **fale** - łuki spotykające się w osi                | trochę rozciągnięty        |
| **jednomodowe**             | bardzo mały        | wąski prostokątny „schodek”      | **jedna linia** wzdłuż osi                           | prawie taki jak na wejściu |
 
>[!tip] Kolejność rozpoznawania
>1. Jedna prosta linia w wąskim rdzeniu to włókno jednomodowe.
>2. Wiele linii łamanych to włókno skokowe.
>3. Wiele linii zakrzywionych to włókno gradientowe.
>
>Na koniec warto sprawdzić numerację rysunków w pytaniu, bo ich kolejność bywa odwrócona.
 
%% Grafika - NAJWAŻNIEJSZA w notatce: trzy włókna jedno pod drugim z przekrojem, profilem, drogą promieni oraz impulsem na wejściu i wyjściu. Gotowa na Commons: https://commons.wikimedia.org/wiki/File:Optical_fiber_types.svg (Mrzeon; CC BY-SA 3.0), podpisy po angielsku. Osobne rysunki dróg promieni z polskim opisem (Stanisław Skowron, Cypeks; CC BY-SA 3.0): skokowy https://commons.wikimedia.org/wiki/File:Multimode_stepindex_optical_fiber.svg, gradientowy https://commons.wikimedia.org/wiki/File:Multimode_gradedindex_optical_fiber.svg, jednomodowy https://commons.wikimedia.org/wiki/File:Singlemode_optical_fiber.svg %%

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

%% Grafika - wykres tłumienności (dB/km) od długości fali (800-1700 nm) z zaznaczonymi oknami 850, 1310 i 1550 nm, pikiem wodnym (linia przerywana dla starszych włókien, ciągła dla G.652.D) oraz podpisami: rozpraszanie Rayleigha po lewej, absorpcja w podczerwieni po prawej. Na Commons jest https://commons.wikimedia.org/wiki/File:Optical_fiber_transmission_windows.svg (Sassospicco, Alexwind; CC BY-SA 3.0), ale ma przesadzony pik wodny (ok. 50 dB/km), I okno poniżej 1 dB/km i literówkę „Wavelenght” - lepiej narysować własny. %%

## Tłumienie
---
**Tłumienie** to osłabienie światła na drodze przez włókno. Jego przyczyny:

- **rozpraszanie Rayleigha** - światło rozprasza się na mikroskopijnych nierównomiernościach szkła. To główna przyczyna strat i nie da się jej usunąć. Szybko słabnie ze wzrostem długości fali: przy 1550 nm jest ok. 11 razy mniejsze niż przy 850 nm.
- **absorpcja** - szkło i zanieczyszczenia (np. jony OH⁻) pochłaniają światło i zamieniają je w ciepło.
- **makrozgięcia** - przy zbyt ciasnym zgięciu kabla promienie padają na płaszcz pod kątem mniejszym od granicznego i uciekają z rdzenia. Fala 1550 nm jest na to wrażliwsza niż 1310 nm.
- **mikrozgięcia** - drobne odkształcenia rdzenia, np. od ściśnięcia kabla opaską.

W całym łączu dochodzą straty na spawach i złączach ([[Łączenie światłowodów]]). Ich sumowanie, czyli bilans mocy, opisano w [[Pomiary światłowodów]].

### Obliczenia

Dwa podobne pojęcia oznaczają co innego:

- **tłumienie** *A* \[dB] - strata na całym odcinku,
- **tłumienność jednostkowa** *α* \[dB/km] - strata na jednym kilometrze. Pozwala porównywać odcinki o różnej długości.
 
$$A = 10 \cdot \log_{10}\frac{P_{we}}{P_{wy}} \qquad\qquad \alpha = \frac{A}{L}$$

- $P_{we}$, $P_{wy}$ - moc na wejściu i wyjściu, obie w tych samych jednostkach (np. mW),
- $L$ - długość odcinka w kilometrach.

Gdy moce podano w dBm, logarytm nie jest potrzebny - wystarczy odejmowanie: $A = P_{we} - P_{wy}$. Obie jednostki opisano w [[Decybel]].

| Tłumienie          | 3 dB  | 6 dB  | 10 dB | 20 dB | 30 dB  |
| ------------------ | ----- | ----- | ----- | ----- | ------ |
| **zostaje mocy**   | 50%   | 25%   | 10%   | 1%    | 0,1%   |

>[!example] Moce w dBm
>Nadajnik wysyła -3 dBm, na końcu odcinka 40 km zmierzono -17 dBm.
>- *A* = -3 - (-17) = **14 dB**
>- *α* = 14 / 40 = **0,35 dB/km**, czyli wartość typowa dla włókna jednomodowego przy 1310 nm.

>[!example] Moce w mikrowatach
>Na wejściu odcinka 2 km jest 200 µW, na wyjściu 50 µW.
>- *A* = 10 · log(200 / 50) = 10 · log 4 ≈ **6 dB**
>- *α* = 6 / 2 = **3 dB/km**, czyli wartość typowa dla włókna wielomodowego przy 850 nm.

>[!example] Straty na odcinku o znanej długości
>Odcinek ma 25 km włókna jednomodowego. Straty to *A* = *α* · *L*:
>- 1310 nm: 0,35 · 25 = **8,75 dB** - zostaje ok. 13% mocy.
>- 1550 nm: 0,2 · 25 = **5 dB** - zostaje ok. 32% mocy.

>[!example] Który odcinek ma najmniejszą tłumienność
>- 2 km i 0,7 dB: 0,7 / 2 = 0,35 dB/km
>- 5 km i 1,1 dB: 1,1 / 5 = **0,22 dB/km** - najmniejsza
>- 10 km i 2,4 dB: 2,4 / 10 = 0,24 dB/km
>
>Pierwszy odcinek ma najmniejsze **tłumienie**, ale największą **tłumienność**.

>[!warning] Znak wyniku
>Tłumienie podaje się jako liczbę dodatnią. Gdy odejmie się moce w odwrotnej kolejności (wyjście - wejście), wychodzi zmiana poziomu, np. -14 dB. Oznacza to samo: sygnał osłabł o 14 dB. Przy ujemnych wartościach dBm potrzebny jest nawias.


## Dyspersja
---
**Dyspersja** to rozciąganie się impulsu światła w czasie. Krótki błysk na wejściu dociera do końca włókna jako dłuższy i niższy. Gdy sąsiednie impulsy zaczną się nakładać, odbiornik nie odróżni jedynek od zer. Im większa prędkość transmisji, tym bliżej siebie są impulsy, dlatego **tłumienie ogranicza zasięg, a dyspersja - prędkość na danym odcinku**.

| Rodzaj                          | Przyczyna                                                                      | Gdzie występuje                                         | Jak się ją ogranicza                                        |
| ------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------- | ----------------------------------------------------------- |
| **modowa** (międzymodowa)       | Mody mają drogi o różnej długości i docierają w różnym czasie.                 | tylko włókna wielomodowe - jest tam najważniejsza       | profil gradientowy albo włókno jednomodowe                  |
| **chromatyczna**                | Nadajnik wysyła kilka blisko położonych długości fali, a każda biegnie z trochę inną prędkością. | wszystkie włókna, w jednomodowych jest najważniejsza | laser o wąskim widmie, praca przy 1310 nm, moduły kompensujące |
| **polaryzacyjna** (PMD)         | Rdzeń nie jest idealnie okrągły, więc dwie polaryzacje światła biegną z różną prędkością. | włókna jednomodowe; ma znaczenie na długich i bardzo szybkich łączach | włókna o dokładniejszej geometrii, korekcja w odbiorniku |

Dyspersja chromatyczna ma dwie składowe: **materiałową** (współczynnik załamania szkła zależy od długości fali) i **falowodową** (wynika z wymiarów rdzenia i płaszcza).

>[!tip] 1310 czy 1550 nm
>W standardowym włóknie jednomodowym (G.652) fala **1310 nm** ma prawie zerową dyspersję chromatyczną, a **1550 nm** najmniejsze tłumienie.
 
%% Grafika do narysowania - dwa impulsy (bity 1, 1) na wejściu, w połowie i na końcu włókna: coraz szersze i niższe, na końcu zlewają się w jeden. Obok to samo z samym tłumieniem - impulsy maleją, ale się nie rozszerzają. %%
 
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


## Zobacz też
---
- [[Kable światłowodowe]] - klasy włókien, budowa kabli, oznaczenia i złącza
- [[Łączenie światłowodów]] - spawanie, złącza i ich straty
- [[Pomiary światłowodów]] - miernik mocy, bilans mocy, reflektometr
- [[PON]] - sieci światłowodowe do abonenta
- [[Ethernet#Światłowód]] - standardy i zasięgi
- [[Decybel]] - dB, dBm i przeliczanie mocy