---
title: Kable miedziane
aliases:
  - Skrętka
  - Okablowanie miedziane
  - 8P8C
  - RJ45
  - T568A
  - T568B
tags:
  - level/beginner
draft: false
---
Kable miedziane przesyłają dane jako sygnał elektryczny. W sieciach lokalnych podstawowym kablem miedzianym jest **skrętka** - kabel z czterema parami skręconych przewodów, używany w okablowaniu poziomym, kablach krosowych i połączeniach urządzeń. Ta notatka opisuje budowę skrętki, jej kategorie i ekranowanie, złącza, sekwencje T568A/B, montaż i testowanie. Zasady projektowania całego systemu okablowania opisano w [[Okablowanie strukturalne]].
## Budowa skrętki
---
Skrętka składa się z **8 przewodów** (żył) w izolacji, skręconych parami w **4 pary**. Każda para ma swój kolor - jeden przewód jest jednolity, drugi biały z paskiem w kolorze pary:
 
| Para | Przewody                         |
| ---- | -------------------------------- |
| 1    | niebieski, biało-niebieski       |
| 2    | pomarańczowy, biało-pomarańczowy |
| 3    | zielony, biało-zielony           |
| 4    | brązowy, biało-brązowy           |

Pary znajdują się we wspólnej **powłoce** zewnętrznej. W kablach wyższych kategorii (np. Cat 6) pary rozdziela często plastikowy **separator** w kształcie krzyża, który utrzymuje stałe odległości między nimi.

>[!todo] Zdjęcie do dodania: skrętka z odsłoniętymi parami
>Kabel U/UTP ze zdjętą powłoką na kilka centymetrów - widoczne cztery skręcone pary o różnym skoku skrętu i (jeśli jest) separator. Najlepiej własne zdjęcie z pracowni, obok drugie: Cat 6 z separatorem. #todo 

### Dlaczego przewody są skręcone
 
Każda para przesyła sygnał **różnicowo** ([[Transmisja różnicowa]]): oba przewody niosą ten sam sygnał w przeciwnych fazach, a odbiornik odczytuje różnicę między nimi. Zakłócenie z zewnątrz działa na oba przewody pary prawie tak samo, więc przy odejmowaniu się znosi. Skręcenie sprawia, że oba przewody są na zmianę bliżej i dalej od źródła zakłóceń - zakłócenia rozkładają się na nie równo.
 
Skręt ogranicza też **przesłuch** - przenikanie sygnału z jednej pary do drugiej. Każda para ma inny skok skrętu (liczbę skrętów na metr), aby pary nie układały się względem siebie zawsze tak samo.

>[!attention] Nie rozplataj par więcej, niż trzeba
>Skręcenie par jest źródłem parametrów skrętki - odcinek bez skrętu działa jak antena. Przy zakańczaniu kabla Cat 5e i Cat 6 pary rozplata się najwyżej na **13 mm**, a przy Cat 6A zwykle jeszcze mniej (ok. 6 mm). Powłokę zdejmuje się tylko na takiej długości, jaka jest potrzebna do zakończenia kabla.


### Drut i linka
 
| Rodzaj żyły   | Budowa                      | Zastosowanie                                           |
| ------------- | --------------------------- | ------------------------------------------------------ |
| **drut**      | jeden lity przewodnik       | kabel instalacyjny układany na stałe (okablowanie poziome) - lepsze parametry, ale sztywny i nie znosi wielokrotnego zginania. |
| **linka**     | wiele cienkich drucików     | kable krosowe - elastyczna, odporna na zginanie, ale z większym tłumieniem. |
 
Grubość żył podaje się w skali **AWG** (*American Wire Gauge*) - im większy numer, tym cieńszy przewód. Kable instalacyjne mają zwykle żyły 22-24 AWG, kable krosowe - 24-28 AWG.

## Kategorie
---
**Kategoria** określa parametry kabla i złączy - przede wszystkim **pasmo**, czyli najwyższą częstotliwość sygnału, przy której spełniają wymagania. Wyższe pasmo pozwala na wyższe prędkości transmisji.
 
| Kategoria | Pasmo         | Typowe zastosowanie                      | Uwagi                                                         |
| --------- | ------------- | ---------------------------------------- | ------------------------------------------------------------- |
| Cat 5e    | 100 MHz       | Ethernet do 1 Gb/s                       | najniższa kategoria dopuszczana przez normy; w nowych instalacjach wypierana przez Cat 6 i 6A. |
| Cat 6     | 250 MHz       | 1 Gb/s; 10 Gb/s na odcinkach do ok. 55 m | często z separatorem par.                                     |
| Cat 6A    | 500 MHz       | 10 Gb/s na 100 m                         | coraz częściej wybierana w nowych instalacjach; grubszy kabel. |
| Cat 7, 7A | 600, 1000 MHz | 10 Gb/s                                  | tylko kable ekranowane; norma ISO/IEC, nie TIA.               |
| Cat 8     | 2000 MHz      | 25/40 Gb/s do 30 m                       | krótkie połączenia w centrach danych.                         |
 
Kategoria dotyczy **komponentów** (kabla, wtyku, gniazda), a parametry całego połączenia określa **klasa** - zobacz [[Okablowanie strukturalne#Kategorie i klasy]]. Starsze kategorie (Cat 3, Cat 5) spotyka się tylko w starych instalacjach.

## Ekranowanie
---
Kable mogą mieć **ekran** chroniący przed [[Zakłócenia elektromagnetyczne|zakłóceniami elektromagnetycznymi]] i przesłuchem między parami lub kablami. Rodzaj ekranowania opisuje oznaczenie **`X/Y`TP** z normy ISO/IEC 11801:
- **X** - ekran **całego kabla** (pod powłoką),
- **Y** - ekran **każdej pary** osobno,
- **TP** - *twisted pair*, skrętka.
 
| Litera | Znaczenie                                   |
| ------ | ------------------------------------------- |
| **U**  | brak ekranu (*unshielded*)                  |
| **F**  | ekran z folii (*foil*)                      |
| **S**  | ekran z oplotu (siatki) (*braid*)           |
| **SF** | oplot i folia razem                         |
 
| Oznaczenie | Ekran całego kabla | Ekran par | Zastosowanie                                                          | Obraz                                                                                                                                                           |
| ---------- | ------------------ | --------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **U/UTP**  | brak               | brak      | najczęstszy kabel w biurach i domach - tani, cienki, łatwy w montażu. | ![U/UTP\|200](https://commons.wikimedia.org/wiki/Special:FilePath/U-UTP_twisted_pair_cable_shielding.svg?width=400)                                             |
| **F/UTP**  | folia              | brak      | ochrona przed zakłóceniami zewnętrznymi.                              | ![F/UTP\|200](https://commons.wikimedia.org/wiki/Special:FilePath/F-UTP_twisted_pair_cable_shielding.svg?width=400)                                             |
| **U/FTP**  | brak               | folia     | ochrona przed przesłuchem między parami; częsty w Cat 6A.             | ![U/FTP\|200](https://thumb.wikimedia.org/wikipedia/commons/thumb/7/72/U-FTP_twisted_pair_cable_shielding.svg/960px-U-FTP_twisted_pair_cable_shielding.svg.png) |
| **S/FTP**  | oplot              | folia     | najlepsza ochrona; kable Cat 7/7A, środowiska przemysłowe.            | ![S/FTP\|200](https://upload.wikimedia.org/wikipedia/commons/9/94/S-FTP_twisted_pair_cable_shielding.svg)                                                       |
| **SF/UTP** | oplot i folia      | brak      | ochrona przed zakłóceniami o niskiej i wysokiej częstotliwości.       | ![SF/UTP\|200](https://upload.wikimedia.org/wikipedia/commons/2/2f/SF-UTP_twisted_pair_cable_shielding.svg)                                                     |
Starsze nazwy - STP, FTP, ScTP - były używane niekonsekwentnie (np. „FTP” oznaczało różne konstrukcje).
 
>[!warning] Ekran musi być uziemiony i ciągły
>Ekran działa tylko wtedy, gdy jest **ciągły na całej długości połączenia** - kabel ekranowany wymaga ekranowanych gniazd, wtyków i paneli krosowych - i **uziemiony** w szafie ([[Uziemienie i połączenia wyrównawcze]]). Nieuziemiony ekran może zbierać zakłócenia jak antena i pogorszyć transmisję zamiast ją poprawić. Kabli ekranowanych używa się tam, gdzie są silne źródła zakłóceń (hale przemysłowe, okolice silników, rozdzielni) lub gdy wymaga tego projekt.
## Złącza
---
### Wtyk 8P8C („RJ45”)
 
Skrętkę w sieciach Ethernet zakańcza się wtykiem **8P8C** (*8 Position 8 Contact* - 8 pozycji, 8 styków). Potocznie nazywa się go **RJ45**, choć ściśle ta nazwa oznacza dawny standard telefoniczny z gniazdem o podobnym kształcie, ale z dodatkowym wycięciem (kluczem). W praktyce oba określenia oznaczają to samo złącze.
 
![Wtyk 8P8C|300](https://commons.wikimedia.org/wiki/Special:FilePath/Rj45plug-8p8c.png?width=600)
 wtyk 8P8C [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Rj45plug-8p8c.png)

Styki wtyku numeruje się od **1 do 8**. Trzymając wtyk **stykami do siebie**, końcówką do góry (kabel skierowany w dół) - **styk 1 jest po lewej**.

>[!todo] Rysunek do dodania: numeracja styków
>Wtyk widziany od strony styków (kabel w dół) z ponumerowanymi stykami 1-8. Najprościej narysować samemu w draw.io i połączyć z kolorami sekwencji T568B - jeden rysunek posłuży też w sekcji [[#Sekwencje T568A i T568B]]. #todo

### Rodzaje wtyków:

| Rodzaj                          | Zastosowanie                                                                  |
| ------------------------------- | ----------------------------------------------------------------------------- |
| **do drutu / do linki**         | styki są różnie zbudowane dla żyły litej i linki - wtyk niedopasowany do kabla nie zapewni pewnego kontaktu. |
| **ekranowany**                  | metalowa obudowa łącząca ekran kabla z ekranem gniazda.                       |
| **przelotowy** (*pass-through*) | żyły przechodzą przez wtyk na wylot - łatwiej sprawdzić kolejność; nadmiar ucina zaciskarka. |
| **z prowadnicą** (*load bar*)   | wkładka porządkująca żyły przed włożeniem do wtyku.                           |
| **wtyk polowy** (*field plug*)  | montowany bez zaciskarki, często bezpośrednio na kablu instalacyjnym - np. dla kamer i punktów dostępowych. |

![Styki do drutu i do linki|400](https://commons.wikimedia.org/wiki/Special:FilePath/Rj-45_male_compare.jpg?width=800)

*Wtyki 8P8C ze stykami do drutu (z lewej) i do linki (z prawej). Źródło: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Rj-45_male_compare.jpg).*
### Gniazda i panele
 
Kabel instalacyjny zakańcza się nie wtykiem, lecz **gniazdem** (w puszce lub w panelu krosowym). Żyły wciska się w złącza **IDC** (*Insulation Displacement Connector*), które same przecinają izolację i tworzą kontakt:
- złącza typu **LSA** i **110** - żyły wciska się narzędziem uderzeniowym,
- **gniazda beznarzędziowe** - żyły dociska się klapką lub zatrzaskiem.
 
**Keystone** to znormalizowany kształt modułu gniazda - moduły keystone montuje się zamiennie w puszkach, ramkach i panelach różnych producentów.

![Wnętrze gniazda|400](https://commons.wikimedia.org/wiki/Special:FilePath/Commercial_RJ45_wall_socket_internals.jpg?width=800)

*Wnętrze gniazda naściennego - kolorowe oznaczenia przy złączach IDC dla sekwencji A i B. Źródło: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Commercial_RJ45_wall_socket_internals.jpg).*
### Narzędzia
 
| Narzędzie                                | Zastosowanie                                       |
| ---------------------------------------- | -------------------------------------------------- |
| **ściągacz izolacji** (*cable stripper*) | zdejmowanie powłoki bez uszkodzenia żył            |
| **zaciskarka**                           | zaciskanie wtyków 8P8C                             |
| **narzędzie uderzeniowe** (*punch down*) | wciskanie żył w złącza LSA/110 i ucinanie nadmiaru |
| **tester okablowania**                   | sprawdzanie poprawności połączeń                   |
 
>[!todo] Zdjęcie do dodania: narzędzia
>Zestaw z pracowni: ściągacz, zaciskarka, narzędzie uderzeniowe LSA, tester - na jednym zdjęciu, z podpisami. #todo 

 
## Sekwencje T568A i T568B
---
Kolejność przewodów w złączu określają sekwencje z normy TIA-568: **T568A** i **T568B**.
 
| Styk | T568A               | T568B               |
| ---- | ------------------- | ------------------- |
| 1    | biało-zielony       | biało-pomarańczowy  |
| 2    | zielony             | pomarańczowy        |
| 3    | biało-pomarańczowy  | biało-zielony       |
| 4    | niebieski           | niebieski           |
| 5    | biało-niebieski     | biało-niebieski     |
| 6    | pomarańczowy        | zielony             |
| 7    | biało-brązowy       | biało-brązowy       |
| 8    | brązowy             | brązowy             |
 
Sekwencje różnią się tylko **zamianą pary zielonej z pomarańczową**. Para niebieska jest zawsze na stykach 4-5, a brązowa na 7-8. Para na stykach 3 i 6 jest rozdzielona - otacza parę niebieską.

>[!tip] Jak zapamiętać
>- Brązowa para zawsze na końcu, niebieska zawsze w środku (4 niebieski, 5 biało-niebieski).
>- Wystarczy zapamiętać jedną sekwencję - druga powstaje przez zamianę kolorów zielonego i pomarańczowego.


>[!tip] Którą sekwencję wybrać
>Obie sekwencje mają identyczne parametry. Ważne jest, aby **w całej instalacji stosować tę samą** - zwykle określa ją projekt. Gniazda i panele mają zwykle na złączach oznaczenia kolorów dla obu sekwencji (A i B).

 
Wykorzystanie par:
 
| Standard             | Używane styki                   | Uwagi                                                                                               |
| -------------------- | ------------------------------- | --------------------------------------------------------------------------------------------------- |
| 10BASE-T, 100BASE-TX | 1, 2 (nadawanie), 3, 6 (odbiór) | dwie pary - pozostałe nieużywane.                                                                   |
| 1000BASE-T i szybsze | wszystkie 8                     | każda para przesyła dane w obu kierunkach jednocześnie ([[Kodowanie liniowe]], [[Kasowanie echa]]). |
 
Pary skrętki mogą też przesyłać zasilanie dla urządzeń, takich jak telefony IP, kamery czy punkty dostępowe - [[Ethernet#PoE|PoE]].

### Rodzaje kabli
 
| Kabel                            | Budowa                                      | Zastosowanie                                                       |
| -------------------------------- | ------------------------------------------- | ------------------------------------------------------------------ |
| **prosty** (*straight-through*)  | ta sama sekwencja na obu końcach (np. B-B)  | standardowy kabel - łączy urządzenia różnego typu: komputer z przełącznikiem, router z przełącznikiem. |
| **skrosowany** (*crossover*)     | T568A na jednym końcu, T568B na drugim      | dawniej do łączenia urządzeń tego samego typu: dwóch komputerów, dwóch przełączników. |
| **konsolowy** (*rollover*)       | odwrócona kolejność: styk 1 ↔ 8, 2 ↔ 7 itd. | połączenie komputera z portem konsoli urządzenia sieciowego (np. Cisco) - nie służy do przesyłania danych w sieci. |
 
Kabel skrosowany zamienia pary nadawcze z odbiorczymi - nadajnik jednego urządzenia łączy się z odbiornikiem drugiego. Dla 1000BASE-T pełny kabel skrosowany zamienia także pary niebieską i brązową.
 
>[!info] Auto MDI-X
>Współczesne karty sieciowe i przełączniki mają funkcję **Auto MDI-X** - same rozpoznają rodzaj kabla i zamieniają nadawanie z odbiorem. W urządzeniach 1 Gb/s i szybszych jest praktycznie powszechna. W praktyce do wszystkich połączeń używa się dziś kabla prostego, a kabel skrosowany ma znaczenie głównie historyczne (i egzaminacyjne).


## Montaż
---
### Wtyk 8P8C
 
1. Zdejmij powłokę na długości ok. 2-3 cm (wtyki przelotowe - nieco więcej), uważając, by nie naciąć izolacji żył.
2. Rozpleć pary i ułóż przewody w kolejności wybranej sekwencji, płasko obok siebie.
3. Wyprostuj żyły i utnij je równo - tak, by po włożeniu do wtyku powłoka kabla znalazła się wewnątrz wtyku (zwykle zostaje ok. 12-13 mm przewodów).
4. Wsuń przewody do wtyku do samego końca - końcówki żył muszą być widoczne przy czole wtyku, a powłoka musi wejść pod element dociskowy.
5. Sprawdź kolejność kolorów i zaciśnij wtyk zaciskarką.
6. Przetestuj kabel testerem.

 ![Zaciśnięty wtyk 8P8C|400](https://commons.wikimedia.org/wiki/Special:FilePath/Ethernet_RJ45_connector_p1160054.jpg?width=800)

*Wtyk 8P8C na kablu kategorii 5. Fot. David Monniaux, CC BY-SA 2.0 FR, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Ethernet_RJ45_connector_p1160054.jpg).*

>[!todo] Zdjęcia do dodania: poprawnie i błędnie zarobiony wtyk
>Dwa własne zdjęcia obok siebie, wtyk widziany z góry (od strony zatrzasku przezroczystej obudowy):
>- **poprawnie** - powłoka pod elementem dociskowym, żyły dosunięte do czoła wtyku, kolory zgodne z T568B,
>- **błędnie** - powłoka poza wtykiem i długie, rozplecione żyły.
>
>Strzałkami zaznacz: element dociskowy, koniec powłoki, czoło wtyku. #todo 

### Gniazdo
 
1. Zdejmij powłokę na możliwie krótkim odcinku.
2. Ułóż pary zgodnie z oznaczeniem kolorów wybranej sekwencji na gnieździe, rozplatając je dopiero tuż przed złączem.
3. Wciśnij żyły w złącza IDC narzędziem uderzeniowym (lub zamknij klapkę gniazda beznarzędziowego) i utnij nadmiar.
4. Załóż osłonę, zamocuj gniazdo, przetestuj połączenie.
 
>[!todo] Zdjęcie do dodania: zakończone gniazdo keystone
>Gniazdo z wciśniętymi żyłami przed założeniem osłony - widać, że pary są rozplecione tylko przy samych złączach.
 
>[!warning] Typowe błędy montażu
>- **Za długi odcinek rozplecionych par** - kabel działa, ale nie spełnia parametrów (przesłuchy).
>- **Powłoka poza wtykiem** - element dociskowy ściska żyły zamiast powłoki; kabel szybko się uszkadza przy zginaniu.
>- **Żyły niedosunięte do końca wtyku** - styki nie przebijają wszystkich żył, połączenie jest niepewne lub go brak.
>- **Pomylone kolory w obrębie pary** - np. zamiana zielonego z biało-zielonym daje parę odwróconą.
>- **Wtyk do drutu na lince (lub odwrotnie)** - niepewny kontakt.

## Zjawiska w kablach miedzianych
---
Parametry, które decydują o jakości połączenia i ograniczają jego długość:
 
| Zjawisko                                  | Opis |
| ----------------------------------------- | ---- |
| **tłumienie** (*insertion loss*)          | osłabienie sygnału na drodze przez kabel, wyrażane w [[Decybel\|decybelach]]; rośnie z długością kabla i częstotliwością ([[Efekt naskórkowy]]) - dlatego szybsze sieci wymagają lepszych kabli. |
| **przesłuch NEXT** (*Near-End Crosstalk*) | przenikanie sygnału z jednej pary do drugiej, mierzone na tym samym końcu, z którego nadawano - najsilniejszy przy złączach. |
| **przesłuch FEXT** (*Far-End Crosstalk*)  | jak NEXT, ale mierzony na przeciwnym końcu kabla. |
| **przesłuch obcy** (*alien crosstalk*)    | przenikanie sygnału między **sąsiednimi kablami** w wiązce - istotne przy 10 Gb/s. |
| **impedancja**                            | skrętka ma [[Impedancja falowa\|impedancję falową]] 100 Ω; w miejscach, gdzie się zmienia (zagięcie, zgniecenie, złe złącze), część sygnału odbija się z powrotem - [[Niedopasowanie impedancji]]. |
| **tłumienność odbiciowa** (*return loss*) | miara sygnału odbitego z powodu niejednorodności impedancji. |
| **zakłócenia elektromagnetyczne** (EMI)   | zakłócenia z zewnętrznych źródeł: kabli zasilających, silników, świetlówek - [[Zakłócenia elektromagnetyczne]]. |
 
>[!info] Dlaczego instalacja wpływa na parametry
>Zbyt mocne zagięcie, naciągnięcie przy wciąganiu czy ściśnięcie opaską zmienia geometrię par - odległości między przewodami i skok skrętu. To zmienia impedancję i zwiększa przesłuchy, nawet jeśli kabel nie jest widocznie uszkodzony. Dlatego obowiązują limity: promień gięcia kabla U/UTP w spoczynku co najmniej **4 średnice** kabla (podczas wciągania - 8), siła naciągu 4-parowego kabla najwyżej **110 N**. Szczegóły w [[Okablowanie strukturalne#Zasady instalacji]].


## Testowanie
---
### Mapa połączeń
 
Najprostszy test to **mapa połączeń** (*wire map*) - tester sprawdza, czy każdy styk na jednym końcu jest połączony z właściwym stykiem na drugim. Możliwe błędy:
 
| Błąd                                   | Opis                                                                     | Przyczyna                                    |
| -------------------------------------- | ------------------------------------------------------------------------ | -------------------------------------------- |
| **rozwarcie** (*open*)                 | przewód nie jest połączony                                               | żyła niedosunięta, przerwana, nieprzebita    |
| **zwarcie** (*short*)                  | dwa przewody są połączone ze sobą                                        | uszkodzona izolacja, źle wciśnięte żyły      |
| **para odwrócona** (*reversed pair*)   | zamienione przewody w obrębie pary, np. styk 1 ↔ 2                      | pomylone kolory w parze                      |
| **pary skrzyżowane** (*crossed pairs*) | para podłączona do styków innej pary, np. 1-2 ↔ 3-6                     | różne sekwencje na końcach (kabel skrosowany zamiast prostego) |
| **para rozdzielona** (*split pair*)    | ciągłość styk-styk jest poprawna, ale przewody z różnych par tworzą „parę” na stykach | błędna kolejność kolorów, ta sama na obu końcach |
 
>[!warning] Para rozdzielona
>Przy parze rozdzielonej każdy styk jest połączony z właściwym stykiem po drugiej stronie, więc prosty tester ciągłości pokaże poprawny kabel. Jednak sygnał jednej pary płynie dwoma przewodami z różnych par, które nie są ze sobą skręcone - powstają silne przesłuchy i połączenie działa źle lub wcale. Wykrywa go tylko tester mierzący przesłuch, a uniknąć można go, stosując dokładnie sekwencję T568A lub T568B.


### Rodzaje testerów
 
| Tester                         | Co sprawdza                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------- |
| **tester ciągłości**           | mapę połączeń (rozwarcia, zwarcia, zamiany) - podstawowe narzędzie przy montażu. |
| **tester kwalifikacyjny**      | czy połączenie obsłuży określony standard (np. 1 Gb/s, 10 Gb/s).                |
| **miernik certyfikujący**      | wszystkie parametry wymagane przez normy dla danej klasy - wynik PASS/FAIL i raport do dokumentacji. |
 
Testery mierzą też **długość** kabla i odległość do miejsca uszkodzenia - wysyłają impuls i mierzą czas powrotu sygnału odbitego od końca kabla lub od uszkodzenia. Tę metodę nazywa się reflektometrią - [[Miernik TDR]].
 
>[!todo] Zdjęcie do dodania: tester ciągłości
>Tester z pracowni (jednostka główna i zdalna) z podłączonym kablem - podpisz diody 1-8 i opisz, jak wygląda wynik dla kabla prostego, a jak dla skrosowanego. #todo 

 
>[!info]- Certyfikacja okablowania
>Miernik certyfikujący mierzy łącze stałe lub kanał (zobacz [[Okablowanie strukturalne#Długość okablowania poziomego]]) i porównuje wyniki z limitami dla wybranej klasy, m.in.: mapę połączeń, długość, tłumienie, NEXT i PS NEXT (suma przesłuchów z wszystkich par), ACR-F (przesłuch na dalekim końcu względem tłumienia), tłumienność odbiciową, opóźnienie propagacji i różnicę opóźnień między parami (*delay skew*). Wynik ma postać raportu dla każdego łącza, dołączanego do dokumentacji powykonawczej. Certyfikacja jest zwykle warunkiem gwarancji systemowej producenta. Szerzej: [[Certyfikacja okablowania]].


## Inne kable miedziane
---
 
| Kabel                                 | Budowa i zastosowanie                                                        |
| ------------------------------------- | ---------------------------------------------------------------------------- |
| **kabel współosiowy** (koncentryczny) | przewód środkowy, izolacja (dielektryk), ekran i powłoka; impedancja 75 Ω (np. RG-6) - telewizja kablowa i satelitarna, Internet przez sieci kablowe ([[DOCSIS]]). Dawne sieci Ethernet 10BASE2/10BASE5 używały kabli 50 Ω. |
| **kable telefoniczne**                | wieloparowe kable do sieci telefonicznych (np. YTKSY) zakańczane na łączówkach LSA; używane też w technikach [[xDSL]]. |
 
![Budowa kabla współosiowego|350](https://commons.wikimedia.org/wiki/Special:FilePath/Coaxial_cable_cutaway.svg?width=700)
 
*Budowa kabla współosiowego: A - powłoka, B - ekran z oplotu, C - dielektryk, D - przewód środkowy. CC BY 3.0, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Coaxial_cable_cutaway.svg).*

 
## Częste pomyłki
---
- **„RJ45” jako nazwa standardu** - złącze w sieciach Ethernet to 8P8C; RJ45 to nazwa potoczna.
- **Para rozdzielona niewykryta testerem ciągłości** - poprawna ciągłość nie oznacza poprawnego kabla.
- **Kabel ekranowany z nieekranowanymi złączami** lub bez uziemienia - ekran nie działa, a może pogorszyć transmisję.
- **Kabel instalacyjny (drut) jako kabel krosowy** - przy wielokrotnym zginaniu drut ulega zmęczeniu materiału i pęka, przez co pogarszają się parametry połączenia, a w końcu może ono zaniknąć.
- **Numeracja styków od złej strony** - styk 1 jest po lewej, gdy patrzy się na styki wtyku, a kabel jest skierowany w dół; patrząc od czoła wtyku, łatwo odwrócić kolejność.

 
## Zobacz też
---
- [[Okablowanie strukturalne]] - system okablowania, zasady projektowania i instalacji, normy
- [[Ethernet]] - standardy transmisji po skrętce, PoE
- [[Kable światłowodowe]] - drugie podstawowe medium transmisyjne
 
## Źródła
---
- Black Box - Copper Cable Installation Guidelines (rozplecenie par, promień gięcia, naciąg): https://blackbox.com/en-au/insights/black-box-explains/copper-cable/copper-cable-installation-guidelines
- Copper Installation Practices - opracowanie do egzaminu BICSI (limity instalacyjne dla Cat 5e/6/6A): https://open-exam-prep.com/study-guides/bicsi-technician/chapter-2/copper-installation-practices
- Cabling Installation & Maintenance - Cable pulling tension (pochodzenie limitu 110 N): https://www.cablinginstall.com/design-install/cabling-installation/article/16465349/cable-pulling-tension
- Fluke Networks - Acronyms for balanced cables (oznaczenia ekranowania wg ISO/IEC 11801): https://fr.flukenetworks.com/knowledge-base/applicationstandards-articles-copper/acronyms-balanced-cables
- Wikipedia - Twisted pair (budowa skrętki, oznaczenia ekranowania): https://en.wikipedia.org/wiki/Twisted_pair
- Wikipedia - ISO/IEC 11801 (kategorie, klasy, Cat 8): https://en.wikipedia.org/wiki/ISO/IEC_11801
- Wikipedia - Modular connector (8P8C a RJ45, styki do drutu i linki): https://en.wikipedia.org/wiki/Modular_connector
- Ilustracje - Wikimedia Commons; autorzy i licencje na stronach plików podlinkowanych pod każdą ilustracją.

