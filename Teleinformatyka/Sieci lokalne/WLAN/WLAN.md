---
title: WLAN
aliases:
  - Wi-Fi
  - Wireless LAN
  - IEEE 802.11
  - Sieci bezprzewodowe
  - SSID
  - WPA
tags:
  - level/beginner
  - todo
draft: false
---
**WLAN** (*Wireless LAN*) to sieć lokalna, w której dane przesyła się falami radiowymi zamiast kablem. Prawie wszystkie takie sieci działają według standardów **IEEE 802.11**, znanych pod nazwą handlową **Wi-Fi**. Różnice względem [[Ethernet|Ethernetu]] wynikają głównie z medium: powietrze jest wspólne dla wszystkich urządzeń, podatne na zakłócenia i dostępne także dla osób postronnych.

## Budowa sieci
---
Sieć tworzą klienci (laptopy, telefony) i [[Urządzenia sieciowe#Punkt dostępowy|punkt dostępowy]] (AP), który łączy ich z siecią przewodową. Opisują ją dwa identyfikatory:

- **SSID** - nazwa sieci widoczna dla użytkownika, do 32 bajtów. Może ją rozgłaszać wiele punktów dostępowych.
- **BSSID** - identyfikator jednego nadajnika w formacie [[adres MAC|adresu MAC]]. Po nim klient odróżnia punkty dostępowe o tej samej nazwie sieci.

Sposób połączenia urządzeń określa rodzaj sieci (*service set*):

| Skrót    | Nazwa                      | Budowa                                                                                                                |
| -------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **BSS**  | *Basic Service Set*        | Jeden punkt dostępowy i jego klienci. Typowa sieć domowa.                                                             |
| **ESS**  | *Extended Service Set*     | Wiele punktów dostępowych z tym samym SSID, połączonych siecią przewodową. Klient może się między nimi przemieszczać. |
| **IBSS** | *Independent BSS* (ad hoc) | Urządzenia łączą się bezpośrednio ze sobą, bez punktu dostępowego.                                                    |
| **MBSS** | *Mesh BSS*                 | Punkty łączą się ze sobą radiowo i przekazują sobie ruch.                                                             |

Sieć z punktem dostępowym (BSS i ESS) działa w **trybie infrastruktury**: nawet dwa laptopy leżące obok siebie wymieniają dane przez AP.

%% Grafika - przełącznik, dwa AP (ikona accessPoint.svg) podłączone kablem, wokół każdego okrąg zasięgu (BSS), okręgi częściowo się nakładają; oba z tym samym SSID, ale różnym BSSID i kanałem (1 i 6); laptop w części wspólnej. wlan_ess.svg %%

>[!info]- Sieci z wieloma punktami dostępowymi
>Przy kilkudziesięciu AP osobna konfiguracja każdego z nich jest niepraktyczna. Zarządza nimi **kontroler WLAN** (WLC): rozsyła ustawienia, dobiera kanały i moc oraz przyspiesza roaming. Szczegóły opisano w [[WLAN Enterprise]].
## Standardy
---
Kolejne wersje standardu oznacza się literami. Od 802.11n używa się też prostszych nazw z numerem:

| Standard     | Nazwa        | Rok  | Pasmo (GHz)       | Maks. szerokość kanału | Maks. prędkość |
| ------------ | ------------ | ---- | ----------------- | ---------------------- | -------------- |
| **802.11b**  | -            | 1999 | 2,4               | 22 MHz                 | 11 Mb/s        |
| **802.11a**  | -            | 1999 | 5                 | 20 MHz                 | 54 Mb/s        |
| **802.11g**  | -            | 2003 | 2,4               | 20 MHz                 | 54 Mb/s        |
| **802.11n**  | Wi-Fi 4      | 2009 | 2,4 i 5           | 40 MHz                 | 600 Mb/s       |
| **802.11ac** | Wi-Fi 5      | 2013 | 5                 | 160 MHz                | 6,9 Gb/s       |
| **802.11ax** | Wi-Fi 6 / 6E | 2021 | 2,4 i 5 / także 6 | 160 MHz                | 9,6 Gb/s       |
| **802.11be** | Wi-Fi 7      | 2024 | 2,4, 5 i 6        | 320 MHz                | 23 Gb/s        |

Standardy są zgodne wstecz w obrębie tego samego pasma: starszy laptop 802.11g połączy się z nowym punktem dostępowym na 2,4 GHz, ale z własną, niższą prędkością. Nie zobaczy natomiast sieci nadawanej tylko na 5 GHz.

>[!warning] Prędkość maksymalna jest teoretyczna
>Wartości w tabeli to teoretyczne maksimum dla najszerszego kanału i 8 anten od 802.11ac, 4 w 802.11n, 1 w starszych. Do tego wszyscy klienci dzielą jeden kanał, transmisja jest half duplex, a część czasu zajmują potwierdzenia i przerwy. W praktyce uzyskuje się mniej więcej połowę prędkości, którą pokazuje system.

>[!info]- Skąd bierze się wzrost prędkości
>- **Szerszy kanał** - więcej danych w tym samym czasie.
>- **Gęstsza [[Modulacje|modulacja]]** - więcej bitów w jednym symbolu: 64-QAM w 802.11n, 1024-QAM w Wi-Fi 6, 4096-QAM w Wi-Fi 7. Wymaga coraz lepszego sygnału, więc działa tylko blisko AP.
>- **MIMO** - kilka anten wysyła jednocześnie różne strumienie danych.
>- **MU-MIMO** (od Wi-Fi 5) - strumienie mogą trafiać w tym samym czasie do różnych klientów.
>- **OFDMA** (od Wi-Fi 6) - kanał dzieli się na mniejsze części dla kilku klientów naraz. Pomaga tam, gdzie wiele urządzeń przesyła małe porcje danych.
>- **MLO** (od Wi-Fi 7) - urządzenie korzysta z kilku pasm jednocześnie.


## Pasma i kanały
---
Wi-Fi korzysta z pasm, w których nie potrzeba pozwolenia radiowego. Każde dzieli się na **kanały** - sąsiednie sieci powinny pracować na różnych.

| Cecha                        | 2,4 GHz                                                | 5 GHz                     | 6 GHz             |
| ---------------------------- | ------------------------------------------------------ | ------------------------- | ----------------- |
| zakres w Europie             | 2400-2483,5 MHz                                        | 5150-5350 i 5470-5725 MHz | 5945-6425 MHz     |
| kanały 20 MHz bez nakładania | **3** (1, 6, 11)                                       | 19                        | 24                |
| zasięg                       | największy, najlepiej przechodzi przez ściany          | mniejszy                  | najmniejszy       |
| zakłócenia                   | duże: sąsiednie sieci, Bluetooth, kuchenki mikrofalowe | mniejsze                  | najmniejsze       |
| obsługiwane przez            | prawie wszystkie urządzenia                            | większość urządzeń        | Wi-Fi 6E i nowsze |

**Im wyższa częstotliwość, tym mniejszy zasięg, ale więcej miejsca i większa prędkość.** Dlatego komputery i telefony warto łączyć przez 5 lub 6 GHz, a 2,4 GHz zostawić prostym urządzeniom, np. czujnikom, i miejscom daleko od AP.
### Kanały w paśmie 2,4 GHz

W Europie dostępne są kanały 1-13. Ich środki są oddalone tylko o **5 MHz**, a sam kanał zajmuje 20-22 MHz, więc sąsiednie numery **nakładają się** na siebie. Bez wzajemnych zakłóceń mogą obok siebie działać trzy: **1, 6 i 11**.

![[2-4GHz_channels.svg]]

Jeśli dwie sieci muszą dzielić pasmo, lepiej ustawić je na **tym samym** kanale niż na częściowo nakładających się (np. 1 i 3). Na wspólnym kanale urządzenia słyszą się nawzajem i nadają na zmianę, a na sąsiednich traktują obcą sieć jak szum, który uszkadza ramki.
%%Kanał 14 nie używany, jest nielegalny w Polsce/EU%%
### Kanały w pasmach 5 i 6 GHz

Kanały 20 MHz mają numery co 4 (36, 40, 44, 48...) i nie nakładają się. Część pasma 5 GHz (kanały 52-64 i 100-140) wykorzystują też radary, np. meteorologiczne. Punkt dostępowy musi tam stosować **DFS** (*Dynamic Frequency Selection*): najpierw nasłuchuje, a po wykryciu radaru zmienia kanał. Sieć na takim kanale może więc pojawić się dopiero po minucie od włączenia AP albo na chwilę zniknąć.

### Szerokość kanału

Kanały można łączyć w szersze: 40, 80, 160 i 320 MHz. Dwukrotnie szerszy kanał daje mniej więcej dwukrotnie większą prędkość, ale zmniejsza liczbę wolnych kanałów i zbiera więcej szumu.

- **2,4 GHz** - 20 MHz. Kanał 40 MHz zająłby większość pasma.
- **5 GHz** - 80 MHz w domu, 20 lub 40 MHz w budynku z wieloma AP.
- **6 GHz** - 80 lub 160 MHz.

### Dozwolona moc

Przepisy ograniczają moc **EIRP**, czyli moc nadajnika razem z zyskiem anteny. Wymiana anteny na silniejszą może więc spowodować przekroczenie limitu.

| Pasmo                          | Maks. EIRP            | Gdzie                                   |
| ------------------------------ | --------------------- | --------------------------------------- |
| 2400-2483,5 MHz                | 100 mW (20 dBm)       | wewnątrz i na zewnątrz                  |
| 5150-5350 MHz (kanały 36-64)   | 200 mW (23 dBm)       | w budynkach                             |
| 5470-5725 MHz (kanały 100-140) | 1 W (30 dBm)          | wewnątrz i na zewnątrz                  |
| 5945-6425 MHz                  | 200 mW (23 dBm)       | w budynkach                             |
| 5945-6425 MHz, urządzenia przenośne bardzo małej mocy | 25 mW (14 dBm) | wewnątrz i na zewnątrz |

Jednostkę dBm i przeliczanie na mW opisano w [[Decybel]].

## Zasięg i siła sygnału
---
Sygnał słabnie z odległością i na przeszkodach. Najwięcej pochłaniają żelbet, metal i woda (także ludzie i akwaria), a najmniej drewno, zwykłe szkło i płyta gipsowo-kartonowa. Fale odbijają się też od metalowych powierzchni, uginają na krawędziach i rozpraszają. Zjawiska te opisano w [[Anteny i propagacja]].

Siłę odbieranego sygnału (**RSSI**) podaje się w dBm. Wartości są ujemne - **im bliżej zera, tym lepiej**:

| Sygnał              | Ocena                                                        |
| ------------------- | ------------------------------------------------------------ |
| do -50 dBm          | bardzo dobry                                                 |
| od -50 do -67 dBm   | dobry, wystarcza do rozmów i wideo                           |
| od -67 do -75 dBm   | słaby, przeglądanie stron działa, rozmowy mogą się rwać      |
| poniżej -75 dBm     | połączenie niestabilne lub zrywane                           |

Są to wartości orientacyjne. Liczy się też odstęp sygnału od szumu (**SNR**): przy silnym sygnale i dużych zakłóceniach sieć nadal działa źle. Dla rozmów głosowych zaleca się co najmniej **-67 dBm** i **25 dB** SNR.

## Łączenie z siecią
---
1. **Wyszukiwanie** - AP kilka razy na sekundę rozgłasza ramkę **beacon** z SSID, obsługiwanymi prędkościami i zabezpieczeniami. Klient może też sam zapytać o dostępne sieci (*probe request*).
2. **Uwierzytelnienie i asocjacja** - klient wybiera AP, a ten rejestruje go jako podłączonego.
3. **Ustalenie kluczy** (*4-way handshake*) - obie strony udowadniają, że znają hasło, i tworzą klucze szyfrujące. **Samo hasło nie jest przesyłane.**
4. **Adres IP** - klient otrzymuje konfigurację z [[DHCP]], tak jak w sieci przewodowej.

```mermaid
sequenceDiagram
    participant K as Klient
    participant A as Punkt dostępowy
    A->>K: Beacon (SSID, zabezpieczenia)
    K->>A: Uwierzytelnienie
    A->>K: Potwierdzenie
    K->>A: Asocjacja
    A->>K: Potwierdzenie
    Note over K,A: 4-way handshake - ustalenie kluczy
    K->>A: DHCP i dalszy ruch (zaszyfrowany)
```

Etap, na którym łączenie się zatrzymuje, wskazuje przyczynę: brak sieci na liście to problem z zasięgiem, pasmem lub kanałem, błąd przy handshake - złe hasło, a połączenie „bez Internetu” - DHCP lub routing.

>[!info]- Rodzaje ramek 802.11
>- **Zarządzające** - nawiązywanie i kończenie połączenia: beacon, probe, asocjacja, deautentykacja.
>- **Kontrolne** - sterowanie dostępem do kanału: ACK, RTS, CTS.
>- **Danych** - właściwa treść, np. pakiety IP. Ramka ma miejsce na cztery adresy MAC (w Ethernecie są dwa), bo oprócz nadawcy i odbiorcy trzeba wskazać punkty dostępowe pośredniczące w transmisji.

**Roaming** to przejście klienta do innego AP w tej samej sieci ESS bez utraty połączenia. Decyduje o nim **klient**, a nie sieć, dlatego niektóre urządzenia długo trzymają się odległego punktu mimo bliższego obok.

## Dostęp do kanału - CSMA/CA
---
W jednym kanale może nadawać tylko jedno urządzenie naraz. Wi-Fi nie może wykrywać kolizji jak [[Ethernet#CSMA/CD|CSMA/CD]], bo własny sygnał nadajnika zagłusza wszystko, co odbiera. Stara się więc kolizji **unikać** (**CSMA/CA** - *Collision Avoidance*):

1. Urządzenie nasłuchuje, czy kanał jest wolny.
2. Gdy jest zajęty, czeka na jego zwolnienie i jeszcze przez losowy czas, żeby czekające urządzenia nie zaczęły nadawać jednocześnie.
3. Wysyła całą ramkę.
4. Odbiorca potwierdza ją ramką **ACK**. Brak potwierdzenia oznacza kolizję lub zakłócenie, więc nadawca ponawia próbę po dłuższym czasie.

Skutek: Wi-Fi działa w trybie **half duplex**, a przepustowość maleje z każdym aktywnym klientem. Najbardziej spowalniają sieć klienci daleko od AP, bo wolno nadają i dłużej zajmują kanał.

>[!info]- Problem ukrytego węzła
>Dwa laptopy po przeciwnych stronach AP mogą się nie słyszeć. Każdy uznaje kanał za wolny i oba nadają jednocześnie, a ich sygnały zderzają się przy punkcie dostępowym. Pomaga mechanizm **RTS/CTS**: klient najpierw prosi o zgodę (*Request to Send*), a AP odpowiada *Clear to Send*. Tę odpowiedź słyszą wszyscy i wstrzymują nadawanie.

## Zabezpieczenia
---
Sygnał wychodzi poza ściany budynku, więc bez szyfrowania każdy w zasięgu może podsłuchać transmisję.

| Zabezpieczenie | Rok  | Szyfrowanie                | Ocena                                                                                   |
| -------------- | ---- | -------------------------- | --------------------------------------------------------------------------------------- |
| brak (sieć otwarta) | - | -                        | Dane można podsłuchać. Chroni tylko szyfrowanie aplikacji, np. HTTPS, lub [[VPN]].      |
| **WEP**        | 1997 | RC4 ze stałym kluczem      | **Najsłabsze.** Klucz można złamać w kilka minut, niezależnie od jego długości.         |
| **WPA**        | 2003 | TKIP (RC4)                 | Rozwiązanie przejściowe dla starego sprzętu, dziś przestarzałe.                         |
| **WPA2**       | 2004 | CCMP (**AES**)             | Bezpieczne przy długim haśle. Nadal najczęściej spotykane.                              |
| **WPA3**       | 2018 | AES                        | Najlepsze. Obowiązkowe w paśmie 6 GHz.                                                  |

Słabością WPA2 jest hasło: atakujący może nagrać handshake i zgadywać hasło na własnym komputerze, bez kontaktu z siecią. **WPA3** zastępuje tę wymianę mechanizmem **SAE**, który wymaga kontaktu z siecią przy każdej próbie. Chroni też ramki zarządzające (**PMF**), dzięki czemu nie da się łatwo rozłączać klientów fałszywymi ramkami.

### Personal i Enterprise

WPA2 i WPA3 mają dwie odmiany, które różnią się sposobem logowania:

|                         | Personal (PSK, w WPA3 SAE)                            | Enterprise (802.1X)                                           |
| ----------------------- | ----------------------------------------------------- | ------------------------------------------------------------- |
| logowanie               | jedno wspólne hasło (8-63 znaki)                      | własny login lub certyfikat każdego użytkownika               |
| co jest potrzebne       | tylko AP                                              | serwer uwierzytelniający (RADIUS), zobacz [[802.1X]]          |
| gdy ktoś odchodzi z firmy | Trzeba zmienić hasło na wszystkich urządzeniach.    | Wystarczy zablokować jedno konto.                             |
| gdzie                   | dom, małe biuro                                       | firmy, uczelnie                                               |

### Zalecenia
 
- **WPA3** lub **WPA2 z AES**, a dla starszych urządzeń tryb mieszany WPA2/WPA3; WEP i TKIP wyłączone.
- Długie hasło, które nie występuje w słownikach.
- Zmienione domyślne hasło administratora i regularne aktualizacje oprogramowania urządzenia.
- Wyłączony **WPS** (łączenie kodem PIN lub przyciskiem) - PIN można odgadnąć w kilka godzin i poznać hasło do sieci.
- Osobny SSID dla gości w oddzielnym [[VLAN|VLAN-ie]].

>[!warning] To nie są zabezpieczenia
>- **Ukrycie SSID** - nazwę i tak przesyłają klienci podczas łączenia, więc łatwo ją odczytać. Utrudnia to tylko życie użytkownikom.
>- **[[adres MAC|Filtrowanie adresów MAC]]** - dozwolony adres można podsłuchać i ustawić we własnej karcie.
>
>Żadna z tych metod nie szyfruje danych.

Częstym atakiem jest **fałszywy punkt dostępowy** (*evil twin*) o tej samej nazwie co prawdziwa sieć. W sieci z hasłem fałszywy punkt, który go nie zna, nie dokończy łączenia, a w Enterprise chroni sprawdzanie certyfikatu serwera. W sieciach otwartych użytkownik nie odróżni prawdziwej sieci od fałszywej (zobacz [[Zagrożenia sieciowe]]).

Sposoby pracy AP (samodzielny, mesh, most, wzmacniacz) opisano w [[Urządzenia sieciowe#Sposoby pracy]].

## Diagnostyka
---

| Zadanie                              | Windows                                              | Linux                         |
| ------------------------------------ | ---------------------------------------------------- | ----------------------------- |
| bieżące połączenie, sygnał, kanał    | `netsh wlan show interfaces`                         | `iw dev wlan0 link`           |
| sieci w zasięgu z BSSID i kanałami   | `netsh wlan show networks mode=bssid`                | `nmcli device wifi list`      |
| zapisane sieci                       | `netsh wlan show profiles`                           | `nmcli connection show`       |

Windows podaje siłę sygnału w procentach, a Linux także w dBm (`iw`).

| Objaw                                       | Prawdopodobna przyczyna                                                             |
| ------------------------------------------- | ----------------------------------------------------------------------------------- |
| sieci nie ma na liście                      | Karta nie obsługuje pasma AP, sieć pracuje na kanale DFS lub jest poza zasięgiem.   |
| silny sygnał, ale wolna sieć                | Zatłoczony kanał, zakłócenia albo wielu aktywnych klientów.                         |
| połączenie jest, ale adres `169.254.x.x`    | Klient nie dostał adresu z DHCP (zobacz [[DHCP#APIPA]]).                            |
| starsze urządzenie nie może się połączyć    | AP wymaga WPA3 lub nadaje tylko na 5 GHz.                                           |

%% Zrzut ekranu: wynik netsh wlan show networks mode=bssid albo analizator Wi-Fi z wykresem zajętości kanałów 2,4 GHz %%

## Częste pomyłki
---
- **WLAN a Wi-Fi** - WLAN to każda bezprzewodowa sieć lokalna, Wi-Fi to nazwa sieci zgodnych ze standardem 802.11.
- **„5 GHz to 5G”** - pasmo Wi-Fi nie ma związku z piątą generacją [[Sieci komórkowe|sieci komórkowych]].
- **SSID a BSSID** - SSID to nazwa całej sieci, a BSSID identyfikuje jeden nadajnik.
- **-80 dBm jako lepszy sygnał niż -50 dBm** - wartości są ujemne, więc -50 dBm to sygnał silniejszy, i to 1000 razy.
- **WPA2-Enterprise jako „lepsze szyfrowanie”** - szyfrowanie jest podobne, inny jest sposób logowania.
- **„Więcej kresek to szybszy Internet”** - siła sygnału dotyczy tylko odcinka do punktu dostępowego.

## Zobacz też
---
- [[Urządzenia sieciowe#Punkt dostępowy]] - zadania i sposoby pracy AP
- [[Ethernet#PoE]] - zasilanie punktów dostępowych
- [[802.1X]] - logowanie w trybie Enterprise
- [[Szyfrowanie]] - AES i RC4
- [[Anteny i propagacja]] - zysk anteny i rozchodzenie się fal
- [[WLAN Enterprise]] - kontrolery i duże sieci
 
%% Hasła z poprzedniego szkicu do przeniesienia do notatki "WLAN Enterprise": deployment methods, WLC, architektura split-MAC, CAPWAP (control tunnel, data tunnel), DTLS, tryby pracy AP, FlexConnect, szybki roaming. Do rozważenia: BSA i DS (distribution system), szczegółowy format ramki 802.11, workgroup bridge i outdoor bridge. %%

## Źródła
---
- Wikipedia - IEEE 802.11 (standardy, pasma, prędkości, rodzaje ramek): https://en.wikipedia.org/wiki/IEEE_802.11
- Wikipedia - Wi-Fi 7 (802.11be): https://en.wikipedia.org/wiki/Wi-Fi_7
- Wikipedia - List of WLAN channels (kanały i DFS): https://en.wikipedia.org/wiki/List_of_WLAN_channels
- Wikipedia - Service set (BSS, ESS, IBSS, SSID, BSSID): https://en.wikipedia.org/wiki/Service_set_(802.11_network)
- Wikipedia - CSMA/CA (dostęp do kanału, ukryty węzeł): https://en.wikipedia.org/wiki/Carrier-sense_multiple_access_with_collision_avoidance
- Wikipedia - Wi-Fi Protected Access (WPA, WPA2, WPA3, WPS): https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access
- Wi-Fi Alliance - Security (WPA3, SAE, PMF): https://www.wi-fi.org/node/7323
- CEPT - ECC/DEC/(04)08 (warunki i moc w paśmie 5 GHz): https://docdb.cept.org/download/4053
- Komisja Europejska - Decyzja wykonawcza (UE) 2025/913 (warunki i moc w paśmie 6 GHz): https://eur-lex.europa.eu/eli/dec_impl/2025/913/oj
- UKE - Używanie urządzeń Wi-Fi bez pozwolenia radiowego (pasma w Polsce): https://archiwum.uke.gov.pl/aktualnosci/biezace-informacje/komunikaty/uzywanie-urzadzen-wi-fi-bez-pozwolenia-radiowego,5512.html
- Fonzer - WLAN Requirements for VoWiFi (zalecany sygnał i SNR): https://fonzer.zohodesk.eu/portal/en/kb/articles/wlan-requirements-for-vowifi