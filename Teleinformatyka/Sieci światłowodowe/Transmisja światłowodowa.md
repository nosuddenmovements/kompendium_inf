---
title: Transmisja światłowodowa
aliases:
  - światłowód
  - włókno światłowodowe
  - światłowód jednomodowy
  - światłowód wielomodowy
  - apertura numeryczna
  - okna transmisyjne
  - dyspersja
tags:
  - level/intermediate
  - todo
draft: false
---
%% Do uzupełnienia: mikropęknięcia (wytrzymałość mechaniczna włókna w "Łączenie światłowodów"), grafiki; %%

**Transmisja światłowodowa** polega na przesyłaniu informacji za pomocą modulowanej fali świetlnej prowadzonej we włóknie szklanym. Źródłem fali jest laser półprzewodnikowy lub dioda elektroluminescencyjna (LED), a wykorzystywane długości fali leżą w podczerwieni, niewidzialnej dla ludzkiego oka. W jednym włóknie można jednocześnie przesyłać wiele fal o różnych długościach ([[WDM]]). Mała tłumienność włókna i bardzo duża częstotliwość fali nośnej (ok. 193 THz dla fali 1550 nm) umożliwiają transmisję o dużej przepływności na duże odległości. Włókno jest dielektrykiem, dlatego na sygnał nie oddziałują [[Zakłócenia elektromagnetyczne|zakłócenia elektromagnetyczne]].

Notatka opisuje zasadę prowadzenia światła we włóknie oraz zjawiska, które ograniczają zasięg i przepływność łącza. Budowę kabli i złącza opisano w [[Kable światłowodowe]], a konstrukcję i parametry źródeł światła i detektorów w [[Nadajniki i odbiorniki optyczne]].
## Budowa włókna
---
Włókno światłowodowe składa się z trzech warstw:
 
| Warstwa                            | Średnica                                            | Opis                                                                                                                                                                                       |
| ---------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **rdzeń** (*core*)                 | 8-10 µm (jednomodowe), 50 lub 62,5 µm (wielomodowe) | Ma największy współczynnik załamania. Rozchodzi się w nim większość mocy fali świetlnej.                                                                                                   |
| **płaszcz** (*cladding*)           | 125 µm                                              | Ma mniejszy współczynnik załamania niż rdzeń, co umożliwia [[#Załamanie i całkowite wewnętrzne odbicie\|całkowite wewnętrzne odbicie]] na granicy obu warstw i prowadzenie fali w rdzeniu. |
| **pokrycie pierwotne** (*coating*) | ok. 250 µm                                          | Warstwa tworzywa, która chroni szkło przed wilgocią i zarysowaniem. Nie bierze udziału w transmisji.                                                                                       |

![[budowa_włókna_światłowodowego_jednomodowego.svg]]
*Rysunek uproszczony - przedstawione powyżej przekroje nie zachowują rzeczywistej skali*

Rdzeń i płaszcz są wykonane ze szkła krzemionkowego (SiO₂) i trwale ze sobą połączone. Różnią się zawartością **domieszek**, które zmieniają **współczynnik załamania**:
 
- **zwiększają go** - m.in. dwutlenek germanu (GeO₂), tlenek fosforu(V) (P₂O₅) i tlenek glinu (Al₂O₃); rdzeń najczęściej domieszkuje się GeO₂,
- **zmniejszają go** - fluor (F) i tlenek boru (B₂O₃); stosuje się je w płaszczu.

## Zasada działania
---
### Załamanie i całkowite wewnętrzne odbicie

**Współczynnik załamania** $n$ ośrodka to stosunek prędkości światła w próżni $c$ do prędkości fazowej fali $v$ w tym ośrodku:

$$n = \frac{c}{v}$$

Szkło światłowodowe ma $n$ w zakresie ok. 1,44-1,48, zależnie od domieszek i długości fali. Sygnał rozchodzi się z prędkością grupową, którą opisuje **grupowy współczynnik załamania**. We włóknie jednomodowym wynosi on ok. 1,468, co odpowiada prędkości ok. 204 000 km/s i opóźnieniu ok. 4,9 µs na kilometr włókna.

Na granicy dwóch ośrodków część mocy fali odbija się, a część przechodzi do drugiego ośrodka i zmienia kierunek (**załamuje się**) zgodnie z prawem Snelliusa:

$$n_1 \sin\alpha = n_2 \sin\beta$$

- $n_1$, $n_2$ - współczynniki załamania rdzenia i płaszcza,
- $\alpha$, $\beta$ - kąt padania i kąt załamania, mierzone od normalnej, czyli prostej **prostopadłej** do granicy ośrodków.

Kąt padania, dla którego kąt załamania wynosi 90°, nazywa się kątem granicznym: 

$$\sin\alpha_{gr} = \frac{n_2}{n_1}$$

Możliwe są trzy przypadki:

1. **Kąt padania mniejszy od granicznego** - fala częściowo przechodzi do płaszcza, a częściowo się odbija. Przy każdym kolejnym odbiciu traci część mocy, więc nie jest prowadzona w rdzeniu.
2. **Kąt padania równy granicznemu** - promień załamany biegnie wzdłuż granicy ośrodków.
3. **Kąt padania większy od granicznego** - cała moc odbija się do rdzenia. Jest to **całkowite wewnętrzne odbicie**.

Dla przykładowych wartości $n_1$ = 1,48 i $n_2$ = 1,46 kąt graniczny wynosi ok. 80,6°. Prowadzone są więc tylko promienie nachylone do osi włókna pod kątem mniejszym niż ok. 9,4°.

>[!tip] Warunki całkowitego wewnętrznego odbicia
>- Fala biegnie z ośrodka o **większym** współczynniku załamania do ośrodka o mniejszym ($n_1 > n_2$).
>- Kąt padania jest **większy** od granicznego.

![[odbicie_wewnętrzne.svg]]

### Apertura numeryczna

Warunek całkowitego wewnętrznego odbicia ogranicza kąt, pod jakim światło może zostać wprowadzone do włókna. Określa go **apertura numeryczna** (NA - *Numerical Aperture*):

$$NA = n_0 \sin\theta = \sqrt{n_1^2 - n_2^2}$$

- $n_0$ - współczynnik załamania ośrodka, z którego wprowadza się światło (dla powietrza $n_0 \approx 1$),
- $\theta$ - **kąt akceptacji**, czyli największy kąt względem osi włókna, przy którym promień jest jeszcze prowadzony.

Promienie spełniające ten warunek tworzą **stożek akceptacji**. Dla $n_1$ = 1,48 i $n_2$ = 1,46 apertura wynosi 0,24, a kąt akceptacji w powietrzu ok. 14°. We włóknie gradientowym podana wartość dotyczy osi rdzenia, ponieważ współczynnik załamania maleje ku płaszczowi.

| Włókno                  | Typowa $NA$   | Kąt $\theta$ |
| ----------------------- | ------------- | ------------ |
| wielomodowe skokowe     | ok. 0,24      | ok. 14°      |
| wielomodowe gradientowe | ok. 0,2       | ok. 12°      |
| jednomodowe             | ok. 0,11-0,14 | ok. 6-8°     |

Większa apertura ułatwia sprzężenie źródła światła z włóknem, ale zwiększa liczbę prowadzonych modów, a tym samym [[#Dyspersja modowa|dyspersję modową]].

![[stożek_akceptacji.svg]]
## Mody światłowodowe i rodzaje włókien
---
**Mod** to rozkład pola elektromagnetycznego, który może rozchodzić się wzdłuż włókna bez zmiany kształtu, z określoną prędkością. W modelu promieniowym modowi odpowiada promień nachylony do osi pod określonym kątem. Prowadzone są tylko te kąty, dla których fale po kolejnych odbiciach interferują konstruktywnie, dlatego liczba modów jest skończona. Rośnie ona ze średnicą rdzenia i aperturą numeryczną, a maleje ze wzrostem długości fali.

Mody nie są osobnymi falami ani kanałami transmisyjnymi: moc jednego impulsu o jednej długości fali rozkłada się na wszystkie wzbudzone mody.

### Jednomodowe i wielomodowe

| Cecha               | Jednomodowe (SM - *single-mode*)                                | Wielomodowe (MM - *multi-mode*)     |
| ------------------- | --------------------------------------------------------------- | ----------------------------------- |
| średnica rdzenia    | 8-10 µm                                                         | 50 lub 62,5 µm                      |
| średnica płaszcza   | 125 µm                                                          | 125 µm                              |
| liczba modów        | 1                                                               | kilkaset                            |
| długości fal        | 1310 i 1550 nm                                                  | 850 i 1300 nm                       |
| źródło światła      | laser                                                           | LED lub laser VCSEL                 |
| główne ograniczenie | tłumienie, dyspersja chromatyczna                               | dyspersja modowa                    |
| zasięg              | kilometry i dziesiątki kilometrów                               | setki metrów, przy 100 Mb/s do 2 km |
| zastosowanie        | sieci szkieletowe i dostępowe ([[PON]]), łącza między budynkami | sieci w budynku, centra danych      |

Zasięgi konkretnych standardów podano w [[Ethernet#Światłowód]], a klasy włókien (OM i OS) w [[Kable światłowodowe]].

Zapis **9/125** lub **50/125** na kablu oznacza średnicę rdzenia i płaszcza w mikrometrach.

>[!warning] Włókien jednomodowych i wielomodowych nie łączy się ze sobą
>Przy przejściu z rdzenia 50 µm do rdzenia 9 µm tylko niewielka część mocy zostaje sprzężona z modem podstawowym, dlatego straty na takim połączeniu są bardzo duże.


>[!info]- Od czego zależy liczba modów
>Określa ją **częstotliwość znormalizowana** $V$, gdzie $a$ to promień rdzenia, a $\lambda$ - długość fali:
>
>$$V = \frac{2\pi a}{\lambda} \cdot NA$$
>
>- Włókno skokowe prowadzi tylko jeden mod, gdy $V < 2{,}405$.
>- We włóknie gradientowym o profilu parabolicznym liczba modów wynosi w przybliżeniu $V^2/4$, a w skokowym $V^2/2$ (dla dużych $V$). Dla włókna gradientowego o rdzeniu 50 µm i NA 0,2 przy fali 850 nm $V \approx 37$, co daje ok. 340 modów.
>
>Wartość $V$ rośnie, gdy długość fali maleje. Włókno jest więc jednomodowe tylko dla fal dłuższych od **długości fali odcięcia**, która w standardowym włóknie ułożonym w kablu wynosi najwyżej 1260 nm. Przy 850 nm to samo włókno prowadzi kilka modów.


### Profil skokowy i gradientowy

**Profil** pokazuje, jak zmienia się współczynnik załamania od osi włókna do jego brzegu.

- **Skokowy** (*step-index*) - współczynnik załamania jest stały w całym rdzeniu i zmienia się skokowo na granicy z płaszczem. Promienie biegną po odcinkach prostych między kolejnymi odbiciami. Promień nachylony do osi pod większym kątem ma do przebycia dłuższą drogę, więc dociera do końca włókna później.
- **Gradientowy** (*graded-index*) - współczynnik załamania jest **największy w osi** rdzenia i maleje ku płaszczowi, zwykle w przybliżeniu parabolicznie. Promienie są stopniowo załamywane w kierunku osi i biegną po torach zbliżonych do sinusoidy. Promień oddalający się bardziej od osi ma dłuższą drogę, ale jej część przebywa w obszarze o mniejszym $n$, czyli z **większą prędkością**. Różnice czasu propagacji modów są dzięki temu wielokrotnie mniejsze niż we włóknie skokowym.

Pierwsze włókna wielomodowe były skokowe. Dziś w sieciach stosuje się gradientowe, a profil skokowy spotyka się m.in. w światłowodach plastikowych (POF). Standardowe włókna jednomodowe również mają profil skokowy, ale przy jednym prowadzonym modzie nie powoduje to dyspersji modowej.

![[optical_fiber_types.svg]]
*Rysunek uproszczony - przedstawione powyżej przekroje światłowodów nie zachowują rzeczywistej skali*
## Okna transmisyjne
---
**Okno transmisyjne** to zakres długości fali, w którym włókno ma małe straty i dla którego istnieją odpowiednie nadajniki i odbiorniki. Wszystkie okna leżą w **podczerwieni**, niewidocznej dla oka ([[Fale elektromagnetyczne]]).
 
| Okno    | Pasmo | Zakres (nm)                | Włókno                                   | Typowa tłumienność                                                | Zastosowanie                                                    |
| ------- | ----- | -------------------------- | ---------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------- |
| **I**   | -     | ok. 800-900 (**850**)      | wielomodowe                              | ok. 3 dB/km                                                       | krótkie łącza w budynkach i centrach danych                     |
| **II**  | **O** | 1260-1360 (**1310**)       | jednomodowe; wielomodowe (fala 1300 nm)  | ok. 0,35 dB/km (jednomodowe), ok. 1 dB/km (wielomodowe)           | łącza do kilkunastu kilometrów, wysyłanie danych w sieciach [[PON]] |
| **V**   | **E** | 1360-1460                  | jednomodowe o obniżonej zawartości OH⁻   | ok. 0,3 dB/km przy 1383 nm (G.652.D)                              | dodatkowe kanały [[WDM]]                                        |
| -       | **S** | 1460-1530                  | jednomodowe                              | ok. 0,2 dB/km przy 1490 nm                                        | pobieranie danych w sieciach PON (1490 nm)                      |
| **III** | **C** | 1530-1565 (**1550**)       | jednomodowe                              | ok. **0,2 dB/km** - najmniejsza                                   | łącza dalekiego zasięgu, WDM, wzmacniacze optyczne              |
| **IV**  | **L** | 1565-1625                  | jednomodowe                              | ok. 0,2 dB/km                                                     | dodatkowe kanały WDM w łączach dalekiego zasięgu                |
| -       | **U** | 1625-1675                  | jednomodowe                              | rośnie wraz z długością fali                                      | pomiary reflektometryczne czynnych łączy                        |

W nawiasach podano długości fali, którymi zwykle oznacza się okna. **Numeracja okien jest zwyczajowa** i odzwierciedla kolejność ich wykorzystania, a nie kolejność długości fali. W starszych publikacjach oknem IV nazywa się także zakres w pobliżu 1625 nm. Jednoznacznym oznaczeniem są pasma O-U, których granice określa ITU-T; pasma S i U nie mają powszechnie przyjętego numeru okna.

Położenie okien wynika z zależności strat od długości fali. Straty spowodowane [[#Straty materiałowe|rozpraszaniem Rayleigha]] maleją ze wzrostem długości fali, a powyżej ok. 1600 nm szybko rośnie absorpcja w podczerwieni. Suma obu składników osiąga minimum w pobliżu 1550 nm. Okno 850 nm nie odpowiada minimum tłumienności - wykorzystano je jako pierwsze, ponieważ dla tej długości fali najwcześniej były dostępne źródła i detektory półprzewodnikowe.
 
>[!info]- Pik wodny
>Przy ok. 1383 nm, czyli w paśmie E, starsze włókna mają wyraźny wzrost tłumienności - **pik wodny**. Powoduje go absorpcja przez jony OH⁻ pozostałe w szkle po produkcji. Włókna o obniżonej zawartości tych jonów (*low water peak*, m.in. G.652.D) mają przy 1383 nm tłumienność nie większą niż przy 1310 nm, dlatego dopiero one umożliwiły wykorzystanie okna V i ciągłego zakresu 1260-1625 nm.



![[wykres_tłumienności_włókna.svg]]

## Nadajniki i odbiorniki
---
Urządzenia sieciowe przetwarzają sygnały elektryczne, dlatego na początku włókna **nadajnik** zamienia sygnał elektryczny na optyczny, a na końcu **odbiornik** wykonuje konwersję odwrotną. Źródło światła decyduje o długości fali, mocy wprowadzonej do włókna i szerokości widma $\Delta\lambda$, od której zależy [[#Dyspersja chromatyczna|dyspersja chromatyczna]].

| Źródło                                              | Długość fali (nm)  | Szerokość widma   | Włókno                    | Zastosowanie                                             |
| --------------------------------------------------- | ------------------ | ----------------- | ------------------------- | -------------------------------------------------------- |
| **LED**                                             | 850, 1300          | 50-100 nm         | wielomodowe               | łącza o przepływności do ok. 200 Mb/s, np. 100BASE-FX    |
| **VCSEL** (laser o emisji powierzchniowej)          | 850                | do ok. 1 nm       | wielomodowe               | krótkie łącza od 1 Gb/s, np. 1000BASE-SX i 10GBASE-SR    |
| **FP** (laser z rezonatorem Fabry'ego-Pérota)       | 1310, 1550         | kilka nm          | jednomodowe, wielomodowe  | łącza o średnim zasięgu                                  |
| **DFB** (laser z rozłożonym sprzężeniem zwrotnym)   | 1310, 1550         | poniżej 1 nm      | jednomodowe               | łącza o dużym zasięgu i przepływności, WDM               |

Lasery emitują wiązkę o mniejszej rozbieżności niż diody LED, dzięki czemu można ją skutecznie sprząc z rdzeniem jednomodowym. Mają też węższe widmo i mogą być szybciej modulowane.

%% Do sprawdzenia: szerokości widma VCSEL, FP i DFB to wartości typowe; źródło (UPM) podaje jeden zakres dla laserów: 0,5-5 nm. %%

Detektorem w odbiorniku jest **fotodioda**, w której padające światło wywołuje prąd proporcjonalny do mocy optycznej. Materiał dobiera się do długości fali: krzem (Si) pracuje w zakresie ok. 400-1100 nm, czyli w I oknie, a arsenek indowo-galowy (InGaAs) w zakresie ok. 900-1700 nm, czyli w pozostałych oknach. Stosuje się fotodiody **PIN** oraz lawinowe **APD**, które mają wewnętrzne wzmocnienie i większą czułość, ale wymagają wyższego napięcia polaryzacji.

Zasadę działania, modulację oraz czułość i przesterowanie odbiornika opisano w [[Nadajniki i odbiorniki optyczne]].

## Tłumienie
---
**Tłumienie** to zmniejszanie się mocy sygnału optycznego podczas propagacji we włóknie. Część strat jest właściwością samego szkła i wystąpiłaby także we włóknie idealnym (rozpraszanie Rayleigha, absorpcja własna). Pozostałe wynikają z zanieczyszczeń szkła, odstępstw od idealnej geometrii, zgięć i połączeń włókien.

### Straty materiałowe

- **Rozpraszanie Rayleigha** - fala rozprasza się na fluktuacjach gęstości i składu szkła o rozmiarach znacznie mniejszych od długości fali. Część mocy opuszcza rdzeń, a część wraca w kierunku źródła, co wykorzystuje się w reflektometrii ([[Pomiary światłowodów]]). Jest to główny składnik tłumienności w oknach transmisyjnych i nie można go wyeliminować. Straty są proporcjonalne do $1/\lambda^4$. Dla czystej krzemionki wynoszą ok. 1,53 dB/km przy 850 nm, 0,28 dB/km przy 1300 nm i 0,14 dB/km przy 1550 nm.
- **Absorpcja** - energia fali jest pochłaniana i zamieniana na ciepło:
	- **własna** - wynika z właściwości krzemionki, która silnie pochłania nadfiolet oraz podczerwień powyżej ok. 1600 nm; w zakresie 0,8-1,6 µm jest mała,
	- **zanieczyszczeń** - powodują ją jony metali (Fe, Cu, Cr), a zwłaszcza jony OH⁻; tłumienność rośnie już przy niewielkim ich stężeniu.

### Straty falowodowe

Straty falowodowe wynikają z odstępstw od geometrii idealnego światłowodu cylindrycznego: fluktuacji średnicy rdzenia, nierównomiernego rozkładu współczynnika załamania oraz zgięć włókna. Największy wpływ na tłumienie mają mikrozgięcia i makrozgięcia.
#### Mikrozgięcia

**Mikrozgięcia** to losowe lub okresowe odchylenia osi włókna o bardzo małej amplitudzie, powtarzające się na odcinkach rzędu 1 mm i krótszych. Powstają podczas wytwarzania włókna oraz wskutek nacisku bocznego - w trakcie produkcji kabla, jego instalacji i przy zmianach temperatury. We włóknie wielomodowym powodują wymianę mocy między modami i jej przenikanie do modów płaszczowych. We włóknie jednomodowym moc modu podstawowego jest sprzęgana z modami wyższych rzędów, które nie są prowadzone i ulegają wypromieniowaniu.

#### Makrozgięcia

**Makrozgięcia** to zakrzywienia włókna o promieniu wielokrotnie większym od jego średnicy. W modelu promieniowym kąt padania na zewnętrznej stronie łuku staje się mniejszy od granicznego, więc część mocy przechodzi do płaszcza. W opisie falowym zgięcie działa jak nachylenie profilu współczynnika załamania, przez co mod prowadzony staje się modem wyciekającym.

- Straty są pomijalnie małe dla promieni większych od kilku centymetrów, a poniżej pewnej wartości rosną bardzo szybko. Dopuszczalny promień zależy od [[Kable światłowodowe|rodzaju włókna]].
- Straty są większe dla dłuższych fal: pole modu przy 1550 nm jest szersze niż przy 1310 nm i słabiej związane z rdzeniem. Wzrost tłumienia widoczny głównie przy 1550 nm wskazuje więc na makrozgięcie.
- Po wprowadzeniu do włókna światła widzialnego (np. 650 nm z lokalizatora uszkodzeń) miejsce zgięcia świeci. Podczas normalnej pracy łącza efekt ten nie jest widoczny, ponieważ transmisja odbywa się w podczerwieni.

### Straty na połączeniach

Na spawach i złączach ([[Łączenie światłowodów]]) straty powodują:
 
- **niedopasowanie położenia włókien** - przesunięcie poprzeczne osi, odstęp między czołami i odchylenie kątowe osi,
- **różnice parametrów włókien** - średnicy rdzenia (w jednomodowych średnicy pola modu) i apertury numerycznej,
- **odbicie Fresnela** na granicy ośrodków o różnych współczynnikach załamania.
 
Sumowanie strat całego łącza, czyli bilans mocy, opisano w [[Pomiary światłowodów]].

#### Odbicie Fresnela

**Odbicie Fresnela** to odbicie części mocy na granicy dwóch ośrodków o różnych współczynnikach załamania, np. na czole włókna graniczącym z powietrzem. Dla padania prostopadłego współczynnik odbicia mocy wynosi:

$$R = \left(\frac{n_1 - n_0}{n_1 + n_0}\right)^2$$

Dla szkła ($n_1$ = 1,47) i powietrza ($n_0$ = 1) odbija się ok. 3,6% mocy, co odpowiada stracie ok. 0,16 dB. Szczelina powietrzna w złączu tworzy dwie takie granice, więc strata wynosi ok. 0,3 dB, a fala odbita wraca do nadajnika i może zakłócać pracę lasera. Odbicie ogranicza się przez fizyczny styk czół włókien (szlify PC i UPC) oraz szlif kątowy APC, który kieruje falę odbitą do płaszcza ([[Kable światłowodowe]]).

### Obliczanie tłumienia i tłumienności

**Tłumienie** $A$ to wyrażony w decybelach stosunek mocy na początku odcinka do mocy na jego końcu:

$$A = 10 \cdot \log_{10}\frac{P_{we}}{P_{wy}} \quad [\text{dB}]$$

- $P_{we}$, $P_{wy}$ - moc na wejściu i na wyjściu odcinka, w tych samych jednostkach liniowych (np. mW).

Moc podaje się często jako **poziom mocy** $p$ w dBm, czyli odniesiony do 1 mW: $p = 10 \cdot \log_{10}(P / 1\ \text{mW})$. Tłumienie jest wtedy różnicą poziomów:

$$A = p_{we} - p_{wy} \quad [\text{dB}]$$

Różnica dwóch poziomów w dBm jest wyrażona w dB, ponieważ opisuje stosunek mocy, a nie moc. Obie jednostki opisano w [[Decybel]].

**Tłumienność jednostkowa** $\alpha$ (współczynnik tłumienia) to tłumienie przypadające na jednostkę długości włókna:

$$\alpha = \frac{A}{L} \quad [\text{dB/km}]$$

- $L$ - długość odcinka w kilometrach.

Tłumienie opisuje konkretny odcinek, a tłumienność jednostkowa - samo włókno przy określonej długości fali. Dlatego odcinki o różnej długości porównuje się na podstawie $\alpha$. Jeżeli odcinek zawiera spawy lub złącza, iloraz $A/L$ jest wartością średnią, powiększoną o ich straty.

Znając $\alpha$, tłumienie włókna oblicza się jako $A = \alpha \cdot L$. Tłumienie w dB rośnie więc liniowo z długością, natomiast moc maleje wykładniczo:

| Tłumienie $A$                                 | 1 dB | 3 dB | 6 dB | 10 dB | 20 dB | 30 dB |
| --------------------------------------------- | ---- | ---- | ---- | ----- | ----- | ----- |
| **moc na wyjściu** (względem mocy wejściowej) | 79%  | 50%  | 25%  | 10%   | 1%    | 0,1%  |
| **utracona część mocy**                       | 21%  | 50%  | 75%  | 90%   | 99%   | 99,9% |

>[!warning] Znak wyniku
>Tłumienie elementu pasywnego jest liczbą dodatnią, ponieważ $P_{wy} < P_{we}$. Różnica obliczona w odwrotnej kolejności, $p_{wy} - p_{we}$, to zmiana poziomu i ma przeciwny znak: tłumieniu 14 dB odpowiada zmiana poziomu o -14 dB.

## Dyspersja
---
**Dyspersja** to poszerzanie się impulsu światła w czasie podczas propagacji we włóknie. Impuls składa się z wielu składowych: modów, długości fal i stanów polaryzacji. Ich prędkości grupowe się różnią, więc składowe wysłane jednocześnie docierają do odbiornika w różnym czasie. Impuls na wyjściu trwa dłużej, a jego poszerzenie rośnie z długością włókna.

Gdy poszerzone impulsy zaczynają się nakładać (**interferencja międzysymbolowa**), rośnie bitowa stopa błędów ([[BER]]). Im większa przepływność, tym krótszy odstęp między impulsami, dlatego dyspersja ogranicza **iloczyn przepływności i długości łącza**.

%% Grafika do dodania - dwa impulsy (bity 1, 1) na wejściu, w połowie i na końcu włókna: coraz szersze i niższe, na końcu zlewają się w jeden. Obok to samo z samym tłumieniem - impulsy maleją, ale się nie rozszerzają. Osie: czas i moc. %%

### Dyspersja modowa

**Dyspersja modowa** (międzymodowa) występuje tylko w światłowodach wielomodowych i jest w nich dominującym rodzajem dyspersji. Impuls wprowadzony do włókna jest superpozycją wielu modów, a każdy z nich ma inny czas propagacji. We włóknie skokowym wynika to z różnych kątów nachylenia modów do osi, czyli z różnej długości drogi. Maksymalna różnica czasu propagacji na odcinku $L$ wynosi:

$$\Delta t = \frac{L \cdot n_1}{c} \cdot \frac{n_1 - n_2}{n_2}$$
 
Dyspersję modową ogranicza się, stosując włókna gradientowe. We włóknach jednomodowych nie występuje. Parametrem włókna wielomodowego jest **pasmo** podawane w MHz·km, np. 200 MHz·km dla OM1 i 2000 MHz·km dla OM3 przy 850 nm. Klasy włókien opisano w [[Kable światłowodowe]].

%% Grafika do dodania - dyspersja modowa: odcinek włókna skokowego z dwoma modami (wzdłuż osi i pod największym kątem; kąt odbicia równy kątowi padania). Po prawej oś czasu z dwoma impulsami przesuniętymi o Δt i ich suma jako jeden szerszy impuls. Opcjonalnie pod spodem włókno gradientowe z dużo mniejszym Δt. %%

>[!example]- Dyspersja modowa w liczbach
>Włókno skokowe, $L$ = 1 km, $n_1$ = 1,48, $n_2$ = 1,46:
>- czas propagacji wzdłuż osi: $L \cdot n_1 / c \approx$ 4,94 µs,
>- maksymalna różnica czasu propagacji: $\Delta t \approx$ **68 ns**.
>
>Przy przepływności 100 Mb/s bit trwa 10 ns, więc poszerzenie impulsu jest prawie 7 razy dłuższe od czasu trwania bitu. Z tego powodu włókien skokowych nie stosuje się w szybkich sieciach.

### Dyspersja chromatyczna

**Dyspersja chromatyczna** (CD - *Chromatic Dispersion*) wynika z zależności prędkości grupowej od długości fali. Żadne rzeczywiste źródło światła nie jest monochromatyczne: emituje widmo o skończonej szerokości $\Delta\lambda$, dodatkowo poszerzane przez modulację. Składowe widma rozchodzą się z różnymi prędkościami, co powoduje poszerzenie impulsu. Zjawisko występuje we wszystkich włóknach, a w jednomodowych jest dominującym rodzajem dyspersji.

Opisuje je **współczynnik dyspersji chromatycznej** $D$ w ps/(nm·km), czyli poszerzenie impulsu w pikosekundach na 1 km włókna i 1 nm szerokości widma źródła:

$$\Delta t = |D| \cdot \Delta\lambda \cdot L$$

Współczynnik $D$ jest sumą dwóch składowych, materiałowej i falowodowej:

$$D = D_M + D_W$$

%% Grafika do dodania - dyspersja chromatyczna: wykres D_M, D_W i ich sumy D w funkcji długości fali (1200-1625 nm), oś pionowa w ps/(nm·km), linia zera, zaznaczone λ₀ = 1310 nm i D przy 1550 nm. Punkty obliczone dla włókna G.652 (D ze wzoru z nachyleniem S₀ = 0,092 ps/(nm²·km), D_M dla czystej krzemionki z równania Sellmeiera, D_W jako różnica - wartości przybliżone):
1200 nm: D_M = -7,9; D_W = -3,7; D = -11,6
1250 nm: D_M = -2,3; D_W = -3,6; D = -5,9
1310 nm: D_M = 3,6; D_W = -3,6; D = 0,0
1350 nm: D_M = 7,1; D_W = -3,6; D = 3,5
1400 nm: D_M = 11,3; D_W = -3,7; D = 7,5
1450 nm: D_M = 15,0; D_W = -3,9; D = 11,1
1500 nm: D_M = 18,6; D_W = -4,2; D = 14,4
1550 nm: D_M = 21,9; D_W = -4,5; D = 17,5
1600 nm: D_M = 25,1; D_W = -4,8; D = 20,3
1625 nm: D_M = 26,6; D_W = -5,0; D = 21,6
Można dodać drugi rysunek: impuls z trzema składowymi widma, które przy 1550 nm docierają w kolejności od najkrótszej fali do najdłuższej. %%

#### Dyspersja materiałowa

Składowa $D_M$ wynika z zależności współczynnika załamania szkła od długości fali. Dla czystej krzemionki jest równa zeru przy ok. 1270 nm. Dla krótszych fal jest ujemna (fale dłuższe rozchodzą się szybciej niż krótsze), a dla dłuższych dodatnia (szybciej rozchodzą się fale krótsze). Domieszki zmieniają ją tylko nieznacznie.
#### Dyspersja falowodowa

Składowa $D_W$ wynika z budowy światłowodu. Pole modu nie mieści się w całości w rdzeniu - część mocy rozchodzi się w płaszczu, który ma mniejszy współczynnik załamania. Udział ten rośnie z długością fali, więc zmienia się **efektywny współczynnik załamania** modu, a wraz z nim jego prędkość. Zależność ta wystąpiłaby nawet wtedy, gdyby współczynnik załamania samego szkła był stały.

W II i III oknie składowa falowodowa jest ujemna i częściowo kompensuje materiałową. Jej wartość zależy od profilu współczynnika załamania, dzięki czemu można kształtować dyspersję włókna na etapie projektowania.

%% Grafika do dodania - dyspersja falowodowa: przekrój rdzenia (ok. 8 µm) i płaszcza z rozkładem natężenia pola modu (krzywe dzwonowe) dla 1310 i 1550 nm. Średnica pola modu: 9,2 µm przy 1310 nm i 10,4 µm przy 1550 nm; zaznaczyć, że dla dłuższej fali większa część mocy jest w płaszczu. %%

#### Długość fali zerowej dyspersji

W standardowym włóknie jednomodowym (G.652) obie składowe znoszą się przy **ok. 1310 nm**. Przy 1550 nm współczynnik $D$ osiąga wartość do 18 ps/(nm·km). Włókna o zmodyfikowanym profilu mają długość fali zerowej dyspersji przesuniętą w pobliże III okna (G.653, G.655).

>[!tip] Dobór długości fali we włóknie G.652
>Przy **1310 nm** dyspersja chromatyczna jest bliska zeru, a przy **1550 nm** tłumienność jest najmniejsza. Łącza 1550 nm o dużym zasięgu i dużej przepływności wymagają lasera o wąskim widmie oraz kompensacji dyspersji: odcinkiem włókna o ujemnym współczynniku $D$ (DCF) lub elektronicznej w odbiorniku.

>[!example]- Dyspersja chromatyczna w liczbach
>Poszerzenie impulsu po 1 km włókna G.652 przy 1550 nm, $D$ = 18 ps/(nm·km):
>- źródło o szerokości widma 50 nm (typowa dioda LED): 18 · 50 · 1 = 900 ps,
>- źródło o szerokości widma 0,5 nm (laser): 18 · 0,5 · 1 = 9 ps.
>
>Poszerzenie jest proporcjonalne do szerokości widma, dlatego w łączach jednomodowych stosuje się lasery.

### Dyspersja polaryzacyjna

**Dyspersja polaryzacyjna** (PMD - *Polarization Mode Dispersion*) wynika z różnicy prędkości grupowych dwóch ortogonalnych składowych polaryzacji modu podstawowego. W idealnie symetrycznym włóknie obie rozchodzą się z tą samą prędkością. Rzeczywiste włókno wykazuje **dwójłomność**, czyli jego współczynnik załamania zależy od kierunku polaryzacji. Powodują ją:

- eliptyczność rdzenia i naprężenia wewnętrzne powstałe podczas produkcji,
- nacisk boczny, zgięcia i skręcenie włókna w kablu,
- zmiany temperatury.

%% Grafika do dodania - dyspersja polaryzacyjna: włókno z eliptycznym rdzeniem i osiami x, y. Na wejściu dwie prostopadłe składowe impulsu w tej samej chwili, na wyjściu przesunięte względem siebie o DGD (Δτ). %%

Różnicę czasu propagacji obu składowych nazywa się **różnicowym opóźnieniem grupowym** (DGD - *Differential Group Delay*). Dwójłomność zmienia się losowo wzdłuż włókna i w czasie, więc DGD jest wielkością losową, a jako PMD łącza podaje się jej wartość średnią. Losowe sprzęganie obu składowych częściowo wyrównuje ich opóźnienia, dlatego na długich odcinkach PMD rośnie proporcjonalnie do **pierwiastka** z długości, a nie do długości:

$$\Delta\tau = D_{PMD} \cdot \sqrt{L}$$

- $\Delta\tau$ - średnie DGD w ps,
- $D_{PMD}$ - współczynnik PMD w ps/√km; dla włókien G.652.D najwyżej 0,20 ps/√km, a we współczesnych włóknach ok. 0,04 ps/√km lub mniej.

PMD ma znaczenie w długich łączach o przepływności co najmniej 10 Gb/s. Przyjmuje się, że średnie DGD nie powinno przekraczać **10% czasu trwania bitu**. Ze względu na losową zmienność nie można jej skompensować elementem o stałych parametrach, tak jak dyspersji chromatycznej. W nowoczesnych systemach robi to adaptacyjnie procesor sygnałowy (DSP) w odbiorniku koherentnym.

>[!example]- Dyspersja polaryzacyjna w liczbach
>Łącze o długości 400 km i współczynniku 0,20 ps/√km: $\Delta\tau$ = 0,20 · √400 = **4 ps**.
>- 10 Gb/s: bit trwa 100 ps, dopuszczalne średnie DGD wynosi 10 ps - warunek jest spełniony.
>- 40 Gb/s: bit trwa 25 ps, dopuszczalne średnie DGD wynosi 2,5 ps - warunek nie jest spełniony.

## Częste pomyłki
---
- **Numer okna jako kolejność długości fali** - numeracja jest zwyczajowa: okno V (1360-1460 nm) leży między oknami II i III.
- **„Skokowe i gradientowe to to samo co jedno- i wielomodowe”** - to dwa osobne podziały. Pierwszy dotyczy profilu współczynnika załamania, drugi liczby modów.
- **Największy współczynnik załamania przy brzegu rdzenia gradientowego** - odwrotnie: największy jest w osi i maleje ku płaszczowi.
- **„Włókno jednomodowe jest cieńsze”** - cieńszy jest tylko rdzeń. Płaszcz ma w obu 125 µm, więc gołym okiem ich się nie odróżni.
- **„Domieszki zmniejszają tłumienie”** - służą do zmiany współczynnika załamania.
- **Dyspersja modowa we włóknie jednomodowym** - nie występuje, bo jest tylko jeden mod. Zostają chromatyczna i polaryzacyjna.
- **Dyspersja a tłumienie** - dyspersja poszerza impuls w czasie, tłumienie zmniejsza jego moc. Absorpcja i rozpraszanie to przyczyny tłumienia, a nie dyspersji.
- **dB a dBm** - dB wyraża stosunek dwóch mocy (tłumienie lub wzmocnienie), a dBm to moc względem 1 mW.
- **nm a µm** - długość fali podaje się w nanometrach (1550 nm = 1,55 µm), a średnicę rdzenia w mikrometrach.

## Zobacz też
---
- [[Kable światłowodowe]] - klasy włókien, budowa kabli, oznaczenia i złącza
- [[Nadajniki i odbiorniki optyczne]] - lasery, diody LED, fotodiody, modulacja i czułość
- [[Łączenie światłowodów]] - spawanie, złącza i ich straty
- [[Pomiary światłowodów]] - miernik mocy, bilans mocy, reflektometr
- [[PON]] - sieci światłowodowe do abonenta
- [[Ethernet#Światłowód]] - standardy i zasięgi
- [[Decybel]] - dB, dBm i przeliczanie mocy

## Źródła
---
- Wikipedia - Światłowód (rodzaje strat, straty rozpraszania Rayleigha, rodzaje dyspersji): https://pl.wikipedia.org/wiki/%C5%9Awiat%C5%82ow%C3%B3d
- TIM - Budowa i zastosowanie włókien światłowodowych: https://www.tim.pl/strefa-porad/budowa-i-zastosowanie-wlokien-swiatlowodowych
- Zintegrowana Platforma Edukacyjna - Światłowody (współczynniki załamania, liczba modów, przyczyny tłumienia, dyspersja): https://zpe.gov.pl/a/swiatlowody/DvyEtfDl1
- Zintegrowana Platforma Edukacyjna - Technika światłowodowa: https://zpe.gov.pl/a/technika-swiatlowodowa/Dy4PKUPJA
- Uniwersytet Warmińsko-Mazurski - Optoelektronika, wykład W01 (apertury i kąty akceptacji): https://uwm.edu.pl/keie/optoelektr/W01.pdf
- Przegląd Elektrotechniczny 2/2015 - Torbus, Dutkiewicz, Projektowanie jednomodowych światłowodów telekomunikacyjnych (wpływ domieszek na współczynnik załamania): https://michal037.github.io/tofma/src/pdf/Torbus_Dutkiewicz_PJSTDCWMZF.pdf
- Corning - SMF-28e+ LL Product Information (włókno G.652.D: wymiary, NA, grupowy współczynnik załamania, tłumienność, dyspersja, PMD, średnica pola modu, fala odcięcia): https://www.corning.com/media/worldwide/coc/documents/Fiber/SMF-28e%2BLL.pdf
- ITU-T - Recommendation G.652 (zerowa dyspersja ok. 1310 nm): https://www.itu.int/dms_pubrec/itu-t/rec/g/T-REC-G.652-202408-I!!SUM-HTM-E.htm
- Fiber Optic Association - Multimode Cable Plants (tłumienność i pasmo włókien wielomodowych): https://thefoa.org/tech/OM.html
- Fiber Optic Association - Optical Fiber Testing (przyczyny tłumienia, skąd wzięły się okna): https://www.foa.org/tech/ref/testing/test/loss.html
- Fiber Optic Association - OSP Fiber Optic Transmission Systems (źródła światła, detektory, pasma O-U): https://thefoa.org/tech/ref/OSP/OSPdatalink.html
- Universidad Politécnica de Madrid - Open Course, Subject 8: LEDs and Lasers (szerokość widma LED i lasera): https://moodle.upm.es/en-abierto/pluginfile.php/48417/mod_label/intro/subject-8.pdf
- Corning - An Overview of Macrobending and Microbending of Optical Fibers, WP1212 (mechanizm i przyczyny mikrozgięć i makrozgięć): https://www.corning.com/media/worldwide/coc/documents/Fiber/white-paper/WP1212.pdf
- VIAVI - Macrobend Detection Using an OTDR (wrażliwość na zgięcia przy 1310 i 1550 nm): https://www.viavisolutions.com/en-us/literature/macrobend-detection-using-otdr-white-paper-en.pdf
- Fiber Optic Association - Connector and Splice Loss Testing (odbicie Fresnela, strata na szczelinie powietrznej): https://www.foa.org/tech/ref/testing/test/conntest.html
- Corning - Chromatic Dispersion, AEN 19 (dyspersja materiałowa i falowodowa, wzór na poszerzenie impulsu): https://www.corning.com/catalog/coc/documents/application-engineering-notes/AEN019.pdf
- USPTO - Patent US 4733940 (długość fali zerowej dyspersji materiałowej krzemionki): https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4733940
- IEEE TechNav - Polarization mode dispersion (przyczyny PMD, DGD, kompensacja): https://technav.ieee.org/topic/polarization-mode-dispersion/
- VIAVI - Testing Polarization Mode Dispersion in the Field (wzór na PMD, limit 10% czasu trwania bitu): https://www.viavisolutions.com/en-us/literature/testing-polarization-mode-dispersion-field-white-paper-en.pdf
- Lightwave - PMD is challenged by 40 Gbits/sec (limit 0,20 ps/√km): https://lightwaveonline.com/home/article/16647788/pmd-is-challenged-by-40-gbits-sec
- FS - The Bandwidth and Window of Fiber Optic Cable (numery okien I-V i odpowiadające im pasma): https://community.fs.com/blog/the-bandwidth-and-window-of-fiber-optic-cable.html
- Lightwave - A fourth fiber window (okno IV przy 1600-1650 nm, pomiary czynnych łączy): https://lightwaveonline.com/optical-tech/article/16661733/a-fourth-fiber-window
- Intel - Differences between LED, VCSEL and DFB Optical Transmission (zastosowania źródeł i ich przepływności): https://www.intel.com/content/www/us/en/support/articles/000058729/ethernet-products/ethernet-connections-up-to-100gbe.html
- GlobalSpec - Fiber Optic Receivers Information (zakresy długości fali detektorów Si i InGaAs): https://www.globalspec.com/learnmore/optics_optical_components/fiber_optics/fiber_optic_receivers
- Laser Focus World - How to select avalanche photodiodes (porównanie PIN i APD): https://www.laserfocusworld.com/detectors-imaging/article/16553624/how-to-select-avalanche-photodiodes
