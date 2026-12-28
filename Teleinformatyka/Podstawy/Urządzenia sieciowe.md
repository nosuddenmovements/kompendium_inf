---
title: Urządzenia sieciowe
aliases:
  - Switch
  - Przełącznik
  - Router
  - Ruter
  - Koncentrator
  - Hub
  - Punkt dostępowy
  - Access point
  - Modem
  - Domena kolizyjna
  - Domena rozgłoszeniowa
tags:
  - todo
  - level/beginner
draft: false
---
Urządzenia sieciowe przesyłają dane między urządzeniami końcowymi (komputerami, telefonami, serwerami). Różnią się przede wszystkim **warstwą modelu OSI**, w której działają, a więc tym, na podstawie czego decydują, gdzie wysłać dane: urządzenia warstwy 1 tylko powtarzają sygnał, urządzenia warstwy 2 kierują ramki według [[adres MAC|adresów MAC]], a urządzenia warstwy 3 - pakiety według adresów IP ([[Modele odniesienia]]).
 
## Zestawienie
---
 
| Urządzenie                                                        | Warstwa OSI | Na podstawie czego przekazuje dane                             | Domeny kolizyjne                    | Domeny rozgłoszeniowe               |
| ----------------------------------------------------------------- | ----------- | -------------------------------------------------------------- | ----------------------------------- | ----------------------------------- |
| **wzmacniak** (*repeater*)<br>![repeater\|100](repeater.svg)      | 1           | sygnał - regeneruje go i przesyła dalej                        | nie dzieli                          | nie dzieli                          |
| **koncentrator** (*hub*)<br>![hub\|100](hub.svg)                  | 1           | sygnał - powtarza go na wszystkie porty                        | nie dzieli - jedna wspólna          | nie dzieli                          |
| **konwerter mediów**                                              | 1           | sygnał - zmienia rodzaj medium                                 | nie dzieli                          | nie dzieli                          |
| **most** (*bridge*)<br>![bridge\|100](bridge.svg)                 | 2           | adres MAC                                                      | **dzieli** - każdy port osobno      | nie dzieli                          |
| **przełącznik** (*switch*)<br>![switch\|100](switch.svg)          | 2           | adres MAC (tablica adresów MAC)                                | **dzieli** - każdy port osobno      | nie dzieli (chyba że [[VLAN]])      |
| **punkt dostępowy** (AP)<br>![access point\|100](accessPoint.svg) | 2           | adres MAC - łączy Wi-Fi z siecią przewodową                    | -                                   | nie dzieli                          |
| **przełącznik warstwy 3**<br>![switchL3\|100](switchL3.svg)       | 2 i 3       | adres MAC, a między VLAN-ami - adres IP                        | **dzieli** - każdy port osobno      | **dzieli** - każdy VLAN osobno      |
| **router**<br>![router\|100](router.svg)                          | 3           | adres IP (tablica routingu)                                    | **dzieli** - każdy interfejs osobno | **dzieli** - każdy interfejs osobno |
| **zapora sieciowa**<br>![firewall\|50](firewall.svg)              | 3-7         | reguły: adresy, porty, stan połączenia, aplikacja              | dzieli                              | zwykle dzieli (jak router)          |
| **modem**, **ONT**<br>![modem\|100](modem.svg)                    | 1-2         | zamienia sygnał na postać właściwą dla łącza dostępowego       | -                                   | -                                   |
| **karta sieciowa**                                                | 1-2         | - (nadaje i odbiera ramki, przyjmuje te z własnym adresem MAC) | -                                   | -                                   |

## Domeny kolizyjne i rozgłoszeniowe
---
- **Domena kolizyjna** - fragment sieci, w którym dwa urządzenia nadające jednocześnie powodują **kolizję**. Dotyczy trybu half duplex ([[Ethernet#CSMA/CD]]). Wspólną domenę tworzą np. wszystkie urządzenia podłączone do koncentratora. Przełącznik i router tworzą osobną domenę na każdym porcie, a w trybie full duplex kolizje w ogóle nie występują.
- **Domena rozgłoszeniowa** - fragment sieci, do którego dociera **ramka rozgłoszeniowa** (adres `FF:FF:FF:FF:FF:FF`). Granicę domeny wyznacza **router** (lub przełącznik warstwy 3) - nie przekazuje rozgłoszeń do innych sieci. Przełącznik przekazuje rozgłoszenia na wszystkie porty, chyba że sieć podzielono na [[VLAN|VLAN-y]] - każdy VLAN to osobna domena rozgłoszeniowa.
 
Zbyt duża domena rozgłoszeniowa obciąża wszystkie urządzenia ramkami, które każde z nich musi odebrać i przeanalizować ([[ARP]], [[DHCP]] i inne protokoły korzystające z rozgłoszeń). Dlatego duże sieci dzieli się routerami lub VLAN-ami.
 
>[!example] Zadanie - policz domeny
>```mermaid
>flowchart LR
>    R[Router] --- S1[Przełącznik 1]
>    R --- S2[Przełącznik 2]
>    S1 --- PC1[PC1]
>    S1 --- PC2[PC2]
>    S2 --- H[Koncentrator]
>    H --- PC3[PC3]
>    H --- PC4[PC4]
>```
>Ile jest domen kolizyjnych, a ile rozgłoszeniowych?
 
>[!success]- Odpowiedź
>- **Domeny rozgłoszeniowe: 2** - po jednej na każdy interfejs routera (lewa i prawa strona).
>- **Domeny kolizyjne: 5** - każde połączenie z portem przełącznika lub routera to osobna domena: R-S1, R-S2, S1-PC1, S1-PC2 oraz S2-koncentrator. Koncentrator nie dzieli domen, więc S2, PC3 i PC4 są w jednej wspólnej domenie.

## Karta sieciowa
---
**Karta sieciowa** (NIC - *Network Interface Card*) łączy urządzenie z medium transmisyjnym. Zamienia dane z komputera na sygnał (elektryczny, świetlny lub radiowy) i odwrotnie, oblicza i sprawdza sumę kontrolną ramek, a z odbieranych ramek przyjmuje tylko te zaadresowane do jej [[adres MAC|adresu MAC]], rozgłoszeniowe i grupowe, do których należy.
 
| Rodzaj                     | Przykłady                                                     |
| -------------------------- | ------------------------------------------------------------- |
| według medium              | przewodowa (gniazdo 8P8C), światłowodowa (gniazdo [[Moduły SFP\|SFP]]), bezprzewodowa (Wi-Fi) |
| według montażu             | zintegrowana z płytą główną, karta PCIe, adapter USB          |
 
>[!info]- Tryb nasłuchu i Wake-on-LAN
>- W **trybie nasłuchu** (*promiscuous mode*) karta przyjmuje wszystkie ramki, także zaadresowane do innych urządzeń - korzystają z tego analizatory ruchu, np. [[Wireshark]].
>- **Wake-on-LAN** - karta w wyłączonym komputerze nasłuchuje specjalnej ramki (*magic packet*) i po jej odebraniu włącza komputer ([[Wake-on-LAN]]).

## Wzmacniak, koncentrator i konwerter mediów
---
**Wzmacniak** (*repeater*) odbiera sygnał, regeneruje go (odtwarza poprawny kształt) i wysyła dalej. Pozwala wydłużyć połączenie ponad zasięg medium, ale nie analizuje ramek - przekazuje też zakłócenia i kolizje.
 
**Koncentrator** (*hub*) to wieloportowy wzmacniak: sygnał odebrany na jednym porcie wysyła na **wszystkie pozostałe porty**. Wszystkie podłączone urządzenia:
- dzielą przepustowość - nadawać może tylko jedno naraz,
- są w jednej domenie kolizyjnej i działają w trybie half duplex,
- odbierają cały ruch, także zaadresowany do innych.
 
Koncentratory zostały wyparte przez przełączniki i dziś spotyka się je tylko w starych instalacjach.
 
**Konwerter mediów** łączy dwa różne media transmisyjne, najczęściej **skrętkę ze światłowodem**. Pozwala np. podłączyć urządzenie z portem RJ45 do łącza światłowodowego, gdy odległość przekracza 100 m. Konwertery stosuje się parami - po jednym na każdym końcu światłowodu. Rolę konwertera pełni też moduł [[Moduły SFP|SFP]] włożony do przełącznika.
 
>[!info]- Konwertery jednowłóknowe (WDM)
>Konwertery na **jedno włókno** nadają i odbierają na różnych długościach fali (np. 1310 nm i 1550 nm). Dlatego kupuje się je w parach **A i B** - nadajnik jednego musi pasować do odbiornika drugiego. Dwa konwertery typu A nie nawiążą połączenia.
 
![tp-link media converter](MC220L_Media_Converter.jpg)

*MC220L Gigabit Ethernet Media Converter - https://www.tp-link.com/pl/business-networking/accessory/mc220l/v1/*

## Most
---
**Most** (*bridge*) łączy dwa segmenty sieci w warstwie 2. Uczy się, w którym segmencie znajdują się adresy MAC, i przekazuje ramkę na drugą stronę tylko wtedy, gdy odbiorca jest po drugiej stronie - w ten sposób **dzieli domenę kolizyjną**, ale nie rozgłoszeniową.
 
Przełącznik to w praktyce **wieloportowy most** realizowany sprzętowo, dlatego osobne mosty wyszły z użycia. Pojęcie przetrwało jako funkcja:
- **most bezprzewodowy** - para urządzeń radiowych łącząca dwie sieci przewodowe, np. między budynkami,
- **most programowy** - system operacyjny łączy kilka interfejsów w jeden segment (np. w routerze domowym albo przy maszynach wirtualnych).

## Przełącznik
---
**Przełącznik** (*switch*) łączy urządzenia w sieci lokalnej i przekazuje ramki **tylko na port, za którym jest odbiorca**. Decyzję podejmuje na podstawie **tablicy adresów MAC** (*MAC address table*, w urządzeniach Cisco - tablica CAM), w której zapisuje, pod którym portem jest który adres.

### Tablica adresów MAC

Przełącznik buduje tablicę sam, obserwując ruch:

| Czynność                         | Kiedy                                                             | Co robi przełącznik                                                  |
| -------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------- |
| **uczenie** (*learning*)         | przy każdej odebranej ramce                                       | zapisuje **adres źródłowy** ramki i port, na którym ją odebrał.      |
| **przekazywanie** (*forwarding*) | adres docelowy jest w tablicy                                     | wysyła ramkę tylko na port przypisany do tego adresu.                |
| **filtrowanie** (*filtering*)    | adres docelowy jest na tym samym porcie, z którego przyszła ramka | odrzuca ramkę - odbiorca już ją dostał.                              |
| **zalewanie** (*flooding*)       | adres docelowy jest **nieznany**, rozgłoszeniowy lub grupowy      | wysyła ramkę na **wszystkie porty** oprócz tego, z którego przyszła. |
| **starzenie** (*aging*)          | wpis nie był używany przez określony czas (zwykle 300 s)          | usuwa wpis z tablicy.                                                |

#### Jak przełącznik tworzy tablicę MAC
```mermaid
flowchart LR
	PC1 --> Switch
	Switch -.->|flooding| PC2
	Switch -.->|flooding| PC3
subgraph HR [nieznane adresy MAC]
	PC2
	PC3
end
```

```mermaid
flowchart LR
PC2 --> Switch
Switch --> PC1
Switch --- PC3
```
Przykład - przełącznik z pustą tablicą, komputery A (port 1), B (port 2) i C (port 3):
 
| Ramka         | Uczenie    | Decyzja                                               |
| ------------- | ---------- | ----------------------------------------------------- |
| A → B         | A = port 1 | B nieznany → zalewanie na porty 2, 3 i pozostałe.     |
| B → A         | B = port 2 | A znany → przekazanie tylko na port 1.                |
| C → broadcast | C = port 3 | rozgłoszenie → zalewanie na wszystkie porty oprócz 3. |
 
Tablica jest prowadzona osobno dla każdego VLAN-u ([[VLAN]]), a kilka portów połączonych w jedno łącze ([[LACP]]) występuje w niej jako jeden port logiczny. Połączenie przełączników w pętlę powoduje krążenie ramek rozgłoszeniowych bez końca - zapobiega temu [[STP]].

 
>[!info] Metody przełączania
>- **Store-and-forward** - przełącznik odbiera całą ramkę, sprawdza sumę kontrolną FCS i dopiero wtedy ją przekazuje. Uszkodzone ramki są odrzucane. Najczęściej stosowana metoda.
>- **Cut-through** - przełącznik zaczyna przekazywać ramkę zaraz po odczytaniu adresu docelowego (pierwsze 6 bajtów). Mniejsze opóźnienie, ale uszkodzone ramki też są przekazywane.
>- **Fragment-free** - kompromis: przełącznik czeka na pierwsze 64 bajty, bo w nich ujawniają się kolizje.

### Przełącznik zarządzalny i niezarządzalny
 
|                        | Niezarządzalny                         | Zarządzalny                                                     |
| ---------------------- | -------------------------------------- | --------------------------------------------------------------- |
| Konfiguracja           | brak - działa od razu po podłączeniu   | przez przeglądarkę, konsolę (CLI) lub system zarządzania        |
| Funkcje                | przełączanie ramek                     | [[VLAN]], [[STP]], [[LACP]], kopiowanie ruchu z portu (*port mirroring*), QoS, zabezpieczenia portów, zarządzanie PoE, monitorowanie (SNMP) |
| Zastosowanie           | dom, mała sieć bez podziału            | firmy, sieci z VLAN-ami, sieci wymagające nadzoru               |
 
Pomiędzy nimi są przełączniki **„smart”** (*web-managed*) - z podstawowymi funkcjami (VLAN, QoS) konfigurowanymi przez przeglądarkę.

### Przełącznik warstwy 3
 
**Przełącznik warstwy 3** (*L3 switch*, *multilayer switch*) łączy funkcje przełącznika i routera: w obrębie VLAN-u przełącza ramki według adresów MAC, a **między VLAN-ami routuje pakiety** według adresów IP - sprzętowo, z pełną prędkością portów. Stosuje się go w sieciach firmowych do routingu między VLAN-ami ([[Routing]]).
 
Nie zastępuje routera na styku z Internetem - zwykle nie ma funkcji takich jak [[NAT i PAT|NAT]], VPN czy rozbudowana zapora i nie obsługuje łączy operatorskich innych niż Ethernet.
 
![mikrotik CRS354-48P-4S+2Q+RM](mikrotik_CRS354-48P-4S+2Q+RM.png)
*Mikrotik CRS354-48P-4S+2Q+RM - https://mikrotik.com/product/crs354_48p_4s_2q_rm*

## Router
---
**Router** łączy **różne sieci** i przekazuje między nimi pakiety na podstawie **adresu IP odbiorcy** i **tablicy routingu** ([[Routing]]). Każdy interfejs routera należy do innej sieci i jest osobną domeną rozgłoszeniową - router nie przekazuje rozgłoszeń.
 
Przekazując pakiet, router:
1. odbiera ramkę i sprawdza adres IP odbiorcy,
2. wybiera w tablicy routingu najlepszą trasę (interfejs wyjściowy i następny router),
3. zmniejsza wartość **TTL** pakietu o 1 (pakiet z TTL równym 0 jest odrzucany - to chroni przed pętlami),
4. buduje **nową ramkę** z własnym adresem MAC jako źródłowym ([[adres MAC#Adres MAC a adres IP]]).
 
Routery pełnią zwykle także inne funkcje: [[NAT i PAT|NAT]], serwer [[DHCP]], zapora sieciowa, VPN. Trasy mogą być wpisane ręcznie (statyczne) lub poznawane od innych routerów protokołami routingu, np. [[OSPF]].

![unifi udm-pro-max](udm-pro-max.png)
*UniFi Dream Machine Pro Max - https://techspecs.ui.com/unifi/cloud-gateways/udm-pro-max?subcategory=all-cloud-gateways#marketing-images* 

## Punkt dostępowy
---
**Punkt dostępowy** (AP - *Access Point*) łączy urządzenia bezprzewodowe z siecią przewodową. Działa w warstwie 2 jak **most** między siecią Wi-Fi (IEEE 802.11) a Ethernetem (IEEE 802.3): ramki od klientów bezprzewodowych przekazuje do sieci przewodowej i odwrotnie. Klienci Wi-Fi trafiają do tej samej sieci IP co urządzenia przewodowe - punkt dostępowy **nie routuje** i zwykle nie przydziela adresów IP (robi to serwer [[DHCP]] w sieci).
 
Zadania punktu dostępowego:
- rozgłasza nazwę sieci (**SSID**) - jeden punkt może obsługiwać kilka sieci naraz, np. firmową i dla gości, a każdą z nich można przypisać do osobnego [[VLAN|VLAN-u]],
- uwierzytelnia klientów i szyfruje transmisję radiową,
- zarządza dostępem do kanału radiowego - wszyscy klienci jednego punktu dzielą jego przepustowość, więc im więcej aktywnych klientów, tym mniej przypada na każdego.
 
Standardy, pasma, kanały, zabezpieczenia i sposób dostępu do medium (CSMA/CA) opisano w [[WLAN]].
 
### Sposoby pracy
 
| Rodzaj                                          | Opis                                                                                                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **samodzielny** (*standalone*)                  | każdy punkt konfiguruje się osobno. Wystarcza w domu i małej firmie.                                                                       |
| **zarządzany centralnie**                       | konfiguracją wielu punktów zarządza **kontroler WLAN** (urządzenie, program na serwerze lub usługa w chmurze). Wszystkie punkty mają te same ustawienia, a klienci mogą przechodzić między nimi bez zrywania połączenia (*roaming*). |
| **mesh**                                        | punkty łączą się ze sobą bezprzewodowo, a kabel do sieci ma tylko część z nich. Łatwiejszy montaż kosztem przepustowości punktów bez kabla. |
| **most bezprzewodowy**                          | dwa punkty łączą radiowo dwie sieci przewodowe, np. w sąsiednich budynkach ([[#Most]]).                                                    |
| **wzmacniacz sygnału** (*repeater*, *range extender*) | odbiera sieć Wi-Fi i nadaje ją dalej. Nie wymaga kabla, ale znacząco obniża przepustowość, bo ten sam sygnał jest przesyłany radiowo dwa razy. |
 
>[!tip] Zasilanie i rozmieszczenie
>Punkty dostępowe w firmach montuje się zwykle wysoko - na suficie lub ścianie - i zasila przez [[Ethernet#PoE|PoE]], dzięki czemu do każdego punktu wystarczy jeden kabel. Liczbę punktów dobiera się nie tylko do powierzchni, ale też do liczby jednocześnie podłączonych klientów, bo przepustowość punktu jest dzielona między nich.

![U7-Pro-5|400](u7-pro-5.png) ![U7-Pro-6|400](u7-pro-6.png)
*UniFi U7 Pro - https://techspecs.ui.com/unifi/wifi/u7-pro#marketing-images*
## Domowy „router Wi-Fi”
---
Urządzenie nazywane potocznie „routerem” w domu to w rzeczywistości **kilka urządzeń w jednej obudowie**:
 
```mermaid
flowchart LR
    ISP[Internet / modem] --> WAN[Port WAN]
    subgraph HR [Domowy router Wi-Fi]
        WAN --> R[Router<br>NAT, zapora]
        R --> LAN[Most LAN]
        LAN --> SW[Przełącznik<br>porty LAN 1-4]
        LAN --> AP[Punkt dostępowy<br>Wi-Fi]
        DHCP[Serwer DHCP] -.- R
        DNS[Przekazywanie DNS] -.- R
    end
    SW --> PC[Komputer]
    AP --> TEL[Telefon]
```
 
| Część                | Rola                                                                         |
| -------------------- | ---------------------------------------------------------------------------- |
| **router**           | łączy sieć domową (port LAN) z siecią operatora (port WAN).                  |
| **NAT i zapora**     | wiele urządzeń korzysta z jednego adresu publicznego; ruch przychodzący jest blokowany ([[NAT i PAT]]). |
| **przełącznik**      | porty LAN - zwykle 4 porty jednego przełącznika.                             |
| **punkt dostępowy**  | sieć Wi-Fi połączona mostem z portami LAN - wszystkie urządzenia są w jednej sieci. |
| **serwer DHCP**      | przydziela urządzeniom adresy IP ([[DHCP]]).                                 |
| **przekazywanie DNS** | przyjmuje zapytania DNS od urządzeń i przekazuje je do serwerów operatora ([[DNS]]). |
| często **modem** lub ONT | urządzenia „modem-router” mają wbudowany modem DSL, kablowy, LTE lub ONT. |
 
>[!tip] Drugi router w domu - tryb punktu dostępowego
>Gdy drugi router Wi-Fi ma tylko rozszerzyć zasięg, przełącza się go w **tryb punktu dostępowego** (*AP mode*) i podłącza portem LAN. Wyłącza to w nim router, NAT i serwer DHCP - zostają przełącznik i punkt dostępowy, a wszystkie urządzenia pozostają w jednej sieci. Podłączenie go portem WAN w trybie routera tworzy drugą sieć z podwójnym NAT-em, co utrudnia np. dostęp między urządzeniami.

## Modem i ONT
---
**Modem** (*modulator-demodulator*) zamienia sygnał cyfrowy na postać, którą można przesłać łączem dostępowym operatora, i z powrotem. Rodzaj modemu zależy od medium:
 
| Urządzenie                           | Medium                                 | Technika                                                                    |
| ------------------------------------ | -------------------------------------- | --------------------------------------------------------------------------- |
| **modem DSL**                        | miedziana para telefoniczna            | [[xDSL]] - ADSL, VDSL                                                       |
| **modem kablowy**                    | kabel koncentryczny telewizji kablowej | [[DOCSIS]]                                                                  |
| **ONT** (*Optical Network Terminal*) | światłowód                             | [[PON]] - GPON, XGS-PON; zamienia sygnał optyczny na elektryczny (Ethernet) |
| **modem komórkowy**                  | fale radiowe                           | LTE, 5G                                                                     |
 
Modem może być zintegrowany z routerem w niektórych konfiguracjach. Modem lub ONT od operatora można też przełączyć w **tryb mostu** (*bridge*) - przekazuje wtedy połączenie (i adres publiczny) do własnego routera klienta, nie pełniąc sam funkcji routera.

## Zapora sieciowa
---
**Zapora sieciowa** (*firewall*) przepuszcza lub blokuje ruch zgodnie z **regułami** - np. na podstawie adresów IP, portów ([[Porty TCP i UDP]]), stanu połączenia czy rozpoznanej aplikacji. Zwykle stoi na styku sieci lokalnej z Internetem, a w większych sieciach także między strefami (np. **DMZ** - strefa z serwerami dostępnymi z zewnątrz).
 
| Rodzaj                                    | Co analizuje                                                                  |
| ----------------------------------------- | ----------------------------------------------------------------------------- |
| **filtr pakietów** (bezstanowy)           | każdy pakiet osobno: adresy, protokół, porty (warstwy 3-4).                   |
| **zapora stanowa** (*stateful*)           | śledzi połączenia - przepuszcza odpowiedzi na ruch wychodzący, blokuje niezamówiony ruch przychodzący. |
| **zapora nowej generacji** (NGFW, UTM)    | dodatkowo rozpoznaje aplikacje (warstwa 7), wykrywa ataki (IPS), filtruje strony WWW. |
 
Zapora może być **sprzętowa** (osobne urządzenie, funkcja routera) lub **programowa** - na komputerze lub serwerze, np. Zapora Windows Defender czy [[Firewall UFW|ufw]] w Linuxie. Szerzej: [[Firewall]].

## Częste pomyłki
---
- **Koncentrator i przełącznik działają tak samo** - koncentrator powtarza sygnał na wszystkie porty, przełącznik wysyła ramkę tylko do odbiorcy.
- **Przełącznik dzieli domenę rozgłoszeniową** - nie; rozgłoszenia trafiają na wszystkie porty, chyba że sieć podzielono na VLAN-y.
- **Zalewanie to rozgłoszenie** - przy zalewaniu ramka z nieznanym odbiorcą nadal jest ramką unicast; tylko przełącznik wysyła ją na wszystkie porty.
- **Punkt dostępowy to router** - punkt dostępowy łączy Wi-Fi z siecią przewodową w warstwie 2 i nie routuje.
- **Domowy router to tylko router** - to router, przełącznik, punkt dostępowy i serwer DHCP w jednym.
- **Modem to router** - modem tylko zamienia sygnał dla łącza operatora; routerem jest dopiero urządzenie, które łączy sieci.
- **Przełącznik warstwy 3 zastępuje każdy router** - routuje między VLAN-ami, ale zwykle nie ma NAT-u ani łączy operatorskich.

## Zobacz też
---
- [[Ethernet]] - standardy, ramka, CSMA/CD, PoE
- [[adres MAC]] - adresowanie w warstwie 2
- [[VLAN]] - podział sieci na domeny rozgłoszeniowe
- [[STP]] - zapobieganie pętlom między przełącznikami
- [[Routing]] - tablica routingu, trasy statyczne i dynamiczne
- [[WLAN]] - sieci bezprzewodowe
- [[PON]] - sieci światłowodowe operatorów

## Źródła
---
- Wikipedia - Przełącznik sieciowy: https://pl.wikipedia.org/wiki/Prze%C5%82%C4%85cznik_sieciowy
- Ilustracje - TP-Link, MikroTik, Ubiquiti; odnośniki do strony producentów znajdują się pod każdą ilustracją.