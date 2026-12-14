---
title: Okablowanie strukturalne
aliases:
  - Okablowanie strukturalne budynku
tags:
  - level/beginner
draft: false
---
Okablowanie strukturalne to uporządkowany, znormalizowany system okablowania budynku lub zespołu budynków, zaprojektowany niezależnie od tego, jakie urządzenia będą z niego korzystać. Te same kable i gniazda obsługują komputery, telefony, punkty dostępowe Wi-Fi, kamery czy systemy kontroli dostępu. Zmiana przeznaczenia gniazda to zmiana połączenia w szafie i konfiguracji interfejsu w przełączniku, a nie układanie nowego kabla.

Okablowanie projektuje się na 15-25 lat - znacznie dłużej niż żywotność urządzeń aktywnych (przełączników, punktów dostępowych), które wymienia się co kilka lat. Dlatego okablowanie wykonuje się z zapasem: więcej gniazd niż potrzeba dziś i w kategorii pozwalającej na szybsze sieci w przyszłości.

Ta notatka opisuje okablowanie jako system - budowę, zasady projektowania i instalacji oraz normy. Same kable i złącza opisano w [[Kable miedziane]] i [[Kable światłowodowe]].

## Budowa systemu
---
Okablowanie strukturalne ma **topologię gwiazdy hierarchicznej**: z jednego punktu centralnego kable rozchodzą się do punktów pośrednich, a z nich - do gniazd użytkowników.
 
```mermaid
graph TD
    CD[Punkt dystrybucyjny kampusu - CD] -->|okablowanie kampusowe| BD1[Punkt dystrybucyjny budynku - BD]
    CD -->|okablowanie kampusowe| BD2[Punkt dystrybucyjny budynku - BD]
    BD1 -->|okablowanie pionowe| FD1[Punkt dystrybucyjny piętra - FD]
    BD1 -->|okablowanie pionowe| FD2[Punkt dystrybucyjny piętra - FD]
    FD1 -->|okablowanie poziome| TO1[Gniazdo - TO]
    FD1 -->|okablowanie poziome| TO2[Gniazdo - TO]
    FD2 -->|okablowanie poziome| TO3[Gniazdo - TO]
```

### Punkty dystrybucyjne i gniazda
 
| Element (oznaczenie w normach)       | Polska nazwa                                      | Rola                                                                                                     |
| ------------------------------------ | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **CD** - *Campus Distributor*        | punkt dystrybucyjny kampusu                       | łączy budynki w zespole; zwykle też miejsce przyłącza operatora                                          |
| **BD** - *Building Distributor*      | **GPD** - główny punkt dystrybucyjny              | centralny punkt budynku, z którego wychodzą połączenia na piętra                                         |
| **FD** - *Floor Distributor*         | **PPD** - pośredni (piętrowy) punkt dystrybucyjny | obsługuje gniazda na piętrze; tu zwykle stoją przełączniki dostępowe                                     |
| **CP** - *Consolidation Point*       | punkt konsolidacyjny                              | opcjonalny punkt pośredni okablowania poziomego, np. w open space, gdzie często zmienia się układ biurek |
| **TO** - *Telecommunications Outlet* | gniazdo abonenckie                                | gniazdo, do którego użytkownik podłącza urządzenie                                                       |
 
W małym budynku GPD i PPD mogą znajdować się w jednej szafie.

**PEL** (punkt elektryczno-logiczny) - stanowisko pracy z gniazdami logicznymi (zwykle 2) i elektrycznymi. Gniazda elektryczne dla komputerów często zasila się z osobnego, dedykowanego obwodu - oznacza się je zwykle kolorem lub kluczem, aby nie podłączać do nich np. czajników.

### Podsystemy okablowania
 
| Podsystem                                  | Łączy                    | Typowe medium                          | Długość                     |
| ------------------------------------------ | ------------------------ | -------------------------------------- | --------------------------- |
| **kampusowy** (szkieletowy kampusu)        | CD ↔ BD                  | światłowód                             | do kilku km - zależnie od światłowodu i zastosowania |
| **pionowy** (szkieletowy budynku)          | BD ↔ FD                  | światłowód, czasem skrętka             | do kilkuset metrów; skrętka - do 90 m |
| **poziomy**                                | FD ↔ TO                  | skrętka                                | łącze stałe do **90 m**      |
 
Nazwa „pionowy” bierze się stąd, że w budynku wielopiętrowym te kable biegną zwykle między piętrami, pionowymi szachtami.

## Długość okablowania poziomego
---
Najważniejsza zasada okablowania poziomego:
 
```
 [przełącznik]--kabel krosowy--[panel krosowy]=========łącze stałe=========[gniazdo]--kabel krosowy--[komputer]
               |                                                                                        |
               |<--------------------------------- kanał: max 100 m ----------------------------------->|
                                             |<------- max 90 m ------->|
```
 
| Pojęcie                         | Obejmuje                                                              | Długość        |
| ------------------------------- | --------------------------------------------------------------------- | -------------- |
| **łącze stałe** (*permanent link*) | kabel instalacyjny ułożony w budynku - od panelu krosowego do gniazda | max **90 m**  |
| **kable krosowe** (*patchcordy*) | krótkie kable w szafie i przy stanowisku                             | łącznie max **10 m** |
| **kanał** (*channel*)            | całe połączenie: urządzenie - urządzenie                              | max **100 m** |
 
Limit 100 m wynika z parametrów skrętki i standardu Ethernet - na dłuższym odcinku sygnał jest zbyt słaby. Kable krosowe mają gorsze parametry niż kabel instalacyjny (są z linki, a nie drutu), dlatego ich łączna długość jest ograniczona.
 
Z tego limitu wynika rozmieszczenie szaf: PPD umieszcza się tak, aby najdalsze gniazdo na piętrze było w odległości do 90 m **po trasie kabla** (a nie w linii prostej). W dużym budynku potrzebnych jest kilka PPD na jednym piętrze.

## Kategorie i klasy
---
Parametry okablowania określa się dwoma pojęciami:
 
- **kategoria** (*category*, Cat) - dotyczy **komponentów**: kabla, gniazda, wtyku, panelu krosowego,
- **klasa** (*class*) - dotyczy całego **kanału** lub łącza stałego, czyli zestawionych razem komponentów.
 
| Kategoria komponentów | Klasa kanału | Pasmo    | Typowe zastosowanie                                      |
| --------------------- | ------------ | -------- | -------------------------------------------------------- |
| Cat 5e                | D            | 100 MHz  | Ethernet do 1 Gb/s                                       |
| Cat 6                 | E            | 250 MHz  | 1 Gb/s; 10 Gb/s na krótszych odcinkach                   |
| Cat 6A                | EA           | 500 MHz  | 10 Gb/s na 100 m - obecny standard w nowych instalacjach |
| Cat 7                 | F            | 600 MHz  | 10 Gb/s, kable ekranowane                                |
| Cat 7A                | FA           | 1000 MHz | 10 Gb/s, kable ekranowane                                |
| Cat 8                 | I, II        | 2000 MHz | 25/40 Gb/s do 30 m - centra danych                       |

>[!attention] Kanał jest tak dobry, jak jego najsłabszy element
>Klasę kanału wyznacza najgorszy komponent. Kabel Cat 6A połączony gniazdami Cat 5e daje kanał najwyżej klasy D. Dlatego cały system wykonuje się z komponentów jednej kategorii, najlepiej jednego producenta.

Szczegóły kategorii kabli, ekranowania i złączy opisano w [[Kable miedziane]].

## Wyposażenie punktów dystrybucyjnych
---
Punkty dystrybucyjne to zwykle **szafy rack 19"** - znormalizowane szafy, w których mocuje się panele i urządzenia o szerokości 19 cali (482,6 mm).
 
| Element                     | Rola                                                                       |
| --------------------------- | -------------------------------------------------------------------------- |
| **panel krosowy** (*patch panel*) | zakończenie kabli instalacyjnych - każdy port panelu odpowiada jednemu gniazdu w budynku |
| **przełącznik**             | urządzenie aktywne, z którym panel łączy się kablami krosowymi             |
| **organizer kabli**         | prowadzi kable krosowe, utrzymuje porządek w szafie                        |
| **listwa zasilająca** (PDU) | zasilanie urządzeń w szafie                                                |
| **półki, wentylacja, termostat** | montaż urządzeń bez uszu rack, odprowadzanie ciepła                   |
| **panel światłowodowy** (przełącznica) | zakończenie kabli światłowodowych okablowania pionowego         |
 
**Jednostka U** (*rack unit*) - wysokość elementów w szafie: 1U = 1,75 cala (44,45 mm). Panel krosowy 24-portowy ma zwykle 1U, a szafę opisuje się liczbą jednostek, np. 42U (stojąca) lub 12U (wisząca). Szafę dobiera się z zapasem miejsca na przyszłe urządzenia.
 
**Krosowanie** - łączenie kablami krosowymi portów panelu z portami przełącznika. Dzięki temu przypisanie gniazda w biurze do portu przełącznika (a więc np. do VLAN-u) zmienia się, przekładając kabel krosowy w szafie.

## Zasady instalacji
---
Kable instalacyjne układa się tak, aby nie pogorszyć ich parametrów - błędy instalacji, jak zagięcie czy zgniecenie kabla, mogą sprawić, że kanał nie spełni wymagań klasy, mimo dobrych komponentów.
 
- **Promień gięcia** - nie zaginać kabla ostrzej, niż dopuszcza producent (zwykle kilka średnic kabla). Ostre zagięcie zmienia geometrię par i pogarsza parametry.
- **Siła naciągu** - przy wciąganiu nie przekraczać dopuszczalnej siły (dla 4-parowej skrętki zwykle ok. 110 N). Zbyt mocno naciągnięty kabel rozciąga się i pogarszają się jego parametry.
- **Bez zgniatania** - nie ściskać wiązek mocno zaciśniętymi opaskami, nie przygniatać kabli meblami ani nie przybijać zszywkami. Do wiązania stosuje się opaski rzepowe lub luźno zaciśnięte opaski.
- **Odstęp od kabli zasilających** - kable teleinformatyczne prowadzi się w osobnych korytkach lub przegrodach, z zachowaniem odstępu od przewodów zasilających i źródeł zakłóceń (silniki, świetlówki). Wymagany odstęp zależy od rodzaju kabli i przegród - podaje go PN-EN 50174-2. Kable zasilające i teleinformatyczne krzyżuje się pod kątem prostym.
- **Zapas kabla** - przy gniazdach i w szafie zostawia się zapas umożliwiający ponowne zakończenie kabla lub przesunięcie gniazda.
- **Nieprzepełnianie tras** - korytka i rury z zapasem miejsca na kolejne kable i bez nadmiernego ściskania wiązek.
- **Ciągłość kabla** - łącze stałe to jeden odcinek kabla, bez łączenia i skręcania kabli po drodze.
- **Uziemienie** - szafy, a w systemach ekranowanych także ekrany kabli, łączy się z instalacją wyrównawczą budynku (PN-EN 50310).
 
>[!info]- Reakcja kabli na ogień (CPR)
>Kable układane na stałe w budynkach w UE muszą mieć określoną klasę reakcji na ogień według rozporządzenia CPR (*Construction Products Regulation*). Klasy od najlepszej: Aca, B1ca, B2ca, Cca, Dca, Eca, Fca, z dodatkowymi oznaczeniami: **s** - wydzielanie dymu, **d** - płonące krople, **a** - kwasowość gazów. Wymaganą klasę określa projekt, zależnie od rodzaju budynku i drogi ewakuacyjnej. Z tym wiąże się materiał powłoki: **PVC** wydziela przy spalaniu gęsty, toksyczny dym, a powłoki **LSZH** (*Low Smoke Zero Halogen*) - mało dymu i brak związków halogenowych.

## Oznaczanie i dokumentacja
---
Każdy element systemu ma **jednoznaczne oznaczenie**, takie samo na obu końcach połączenia: gniazdo, port panelu krosowego i kabel (przy obu zakończeniach). Bez oznaczeń znalezienie, do którego portu w szafie prowadzi gniazdo w biurze, wymaga testowania każdego kabla.
 
>[!example] Przykładowy schemat oznaczeń
>`1.12.03` - piętro 1, pomieszczenie 12, gniazdo 3. To samo oznaczenie ma gniazdo w pokoju, port panelu krosowego w PPD i oba końce kabla. Zasady oznaczania opisuje m.in. norma TIA-606.
 
**Dokumentacja powykonawcza** obejmuje zwykle:
- plany budynku z rozmieszczeniem gniazd, szaf i tras kablowych,
- schemat logiczny połączeń (GPD - PPD - gniazda),
- tabelę połączeń: port panelu ↔ gniazdo,
- raporty z pomiarów każdego łącza (zobacz [[Kable miedziane#Testowanie]]),
- przy instalacjach z gwarancją systemową - certyfikat producenta.
 
>[!info] Gwarancja systemowa
>Producenci systemów okablowania udzielają gwarancji na cały system, często na 25 lat. Warunkiem jest zwykle wykonanie instalacji przez certyfikowanego instalatora, wyłącznie z komponentów tego producenta, i pomiary wszystkich łączy miernikiem certyfikującym.
 
## Normy
---
 
| Norma             | Zakres                                                                                                                     |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **PN-EN 50173**   | systemy okablowania strukturalnego: struktura, klasy, wymagania (seria części dla biur, przemysłu, domów, centrów danych)  |
| **PN-EN 50174**   | planowanie i wykonanie instalacji: specyfikacja, instalacja wewnątrz i na zewnątrz budynków, odstępy od kabli zasilających |
| **PN-EN 50346**   | testowanie zainstalowanego okablowania                                                                                     |
| **PN-EN 50310**   | uziemienie i połączenia wyrównawcze                                                                                        |
| **ISO/IEC 11801** | międzynarodowy odpowiednik PN-EN 50173                                                                                     |
| **TIA-568**       | norma amerykańska: okablowanie i komponenty, w tym sekwencje T568A i T568B                                                 |
| **TIA-606**       | oznaczanie i administrowanie okablowaniem                                                                                  |
 
W Polsce stosuje się normy europejskie (PN-EN) i międzynarodowe (ISO/IEC), ale w dokumentacji producentów i materiałach szkoleniowych często spotyka się też normy amerykańskie TIA.

## Częste pomyłki
---
- **100 m dla kabla instalacyjnego** - 100 m to cały kanał; łącze stałe może mieć najwyżej 90 m.
- **Kategoria a klasa** - kategoria dotyczy kabla i złączy (Cat 6A), klasa - całego połączenia (EA).
- **Mieszanie kategorii** - komponenty niższej kategorii obniżają klasę całego kanału.
- **Odległość w linii prostej** - 90 m liczy się po rzeczywistej trasie kabla, z uwzględnieniem pionów, obejść i zapasów.
- **Brak oznaczeń** - instalacja bez oznaczeń i dokumentacji jest trudna w utrzymaniu, nawet jeśli działa.
## Zobacz też
---
- [[Kable miedziane]] - skrętka, kategorie, ekranowanie, złącza, sekwencje T568A/B
- [[Kable światłowodowe]] - okablowanie pionowe i kampusowe
- [[Ethernet]] - standardy sieci przewodowych korzystające z okablowania
- [[Pojęcia bazowe]] - topologia gwiazdy i podstawowe pojęcia

## Źródła
---
- Permanent Link vs Channel - opracowanie do egzaminu BICSI: https://open-exam-prep.com/study-guides/bicsi-technician/chapter-2/copper-certification-standards
- ProAkademia - Okablowanie strukturalne: normy i specyfikacje (zestawienie norm, PDF): https://www.proakademia.eu/gfx/baza_wiedzy/334/okablowanie_strukturalne_-_normy_i_specyfikacje.pdf
- M. Kalewski, Politechnika Poznańska - Okablowanie strukturalne (wprowadzenie, PDF): https://www.cs.put.poznan.pl/mkalewski/files/okablowanie.pdf
- Inżynier Budownictwa - Kable i przewody – klasy reakcji na ogień: https://inzynierbudownictwa.pl/kable-i-przewody-klasy-reakcji-na-ogien/
- Inżynier Budownictwa - Dobór kabli i przewodów ze względu na reakcję na ogień: https://inzynierbudownictwa.pl/dobor-kabli-i-przewodow-ze-wzgledu-na-reakcje-na-ogien-na-podstawie-przepisow-warunkow-technicznych/
- Normy: PN-EN 50173-1, PN-EN 50174-1/-2, PN-EN 50346, PN-EN 50310, ISO/IEC 11801, ANSI/TIA-568, ANSI/TIA-606
- https://zawodowe.edu.pl/wiki/inf-02/punkty-dystrybucyjne-w-sieci-strukturalnej/
