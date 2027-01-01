---
title: Modele odniesienia
aliases:
  - OSI/ISO
  - ISO
  - TCP IP
tags:
  - level/beginner
draft: false
---
Przesłanie danych przez sieć to wiele zadań naraz: zamiana bitów na sygnał w kablu, dostarczenie danych do właściwego komputera w sieci lokalnej, znalezienie drogi przez Internet, sprawdzenie, czy nic nie zginęło, i przekazanie danych właściwemu programowi. **Model odniesienia** dzieli te zadania na **warstwy** - każda warstwa odpowiada za jedną część pracy i korzysta z usług warstwy znajdującej się pod nią.
 
## Po co są modele odniesienia
---
- **Zgodność urządzeń** - producent karty sieciowej, przełącznika i przeglądarki internetowej nie muszą ze sobą współpracować. Wystarczy, że każdy poprawnie wykona zadanie swojej warstwy.
- **Niezależność warstw** - zmiana w jednej warstwie nie wymaga zmian w pozostałych. Ta sama przeglądarka działa przez kabel Ethernet, Wi-Fi i światłowód, bo warstwy wyższe nie zależą od rodzaju łącza.
- **Wspólny język** - określenia „przełącznik warstwy 2”, „problem w warstwie fizycznej” czy „zapora warstwy 7” od razu mówią, czym zajmuje się urządzenie lub gdzie leży problem.
- **Diagnozowanie** - awarię szuka się warstwa po warstwie, zamiast zgadywać.
 
>[!example] Analogia - wysyłanie listu
>1. Piszesz list - **treść** to dane aplikacji.
>2. Wkładasz go do koperty z adresem odbiorcy - to **adres** potrzebny do dostarczenia.
>3. Poczta sortuje przesyłki i wybiera trasę przez kolejne sortownie - to **trasowanie**.
>4. Samochód, pociąg lub samolot fizycznie przewozi przesyłkę - to **medium transmisyjne**.
>
>Piszący list nie musi wiedzieć, jaką drogą pojedzie przesyłka, a kierowca nie czyta listów. Każdy wykonuje swoje zadanie - tak samo działają warstwy modelu.
 
## Dlaczego są dwa modele
---

| Cecha         | Model OSI                                                            | Model TCP/IP                                                        |
| ------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------- |
| autor         | ISO (*International Organization for Standardization*)               | Departament Obrony USA - sieć ARPANET, poprzednik Internetu         |
| powstanie     | 1984 - opracowany jako norma, zanim powstały protokoły               | lata 70. - najpierw powstały protokoły, model opisuje ich działanie |
| liczba warstw | 7                                                                    | 4                                                                   |
| zastosowanie  | **model teoretyczny** - słownictwo, nauka, opis urządzeń i problemów | **model praktyczny** - tak działa Internet i sieci lokalne          |
 
Model OSI miał być podstawą nowego zestawu protokołów, ale w praktyce wygrały protokoły TCP/IP, które już działały i były powszechnie dostępne. Protokoły OSI wyszły z użycia, a sam model pozostał jako punkt odniesienia - jego numeracja warstw jest powszechnie używana także przy opisie sieci TCP/IP.
 
>[!info] Model pięciowarstwowy
>W części podręczników model TCP/IP ma 5 warstw - warstwa dostępu do sieci jest podzielona na fizyczną i łącza danych. To ten sam model, inaczej opisany. Różne źródła używają też różnych nazw warstw TCP/IP (np. „warstwa internetu” lub „warstwa sieciowa”).
 
## Model OSI
---

| Nr  | Warstwa                      | Zadanie                                                                   | Jednostka danych               |
| --- | ---------------------------- | ------------------------------------------------------------------------- | ------------------------------ |
| 7   | aplikacji (*application*)    | usługi dla programów użytkownika                                          | dane                           |
| 6   | prezentacji (*presentation*) | format danych: kodowanie znaków, kompresja, szyfrowanie                   | dane                           |
| 5   | sesji (*session*)            | nawiązywanie, utrzymywanie i kończenie sesji między aplikacjami           | dane                           |
| 4   | transportowa (*transport*)   | dostarczenie danych do właściwej aplikacji, niezawodność                  | segment (TCP) / datagram (UDP) |
| 3   | sieciowa (*network*)         | adresacja logiczna (IP) i wybór trasy między sieciami                     | pakiet                         |
| 2   | łącza danych (*data link*)   | przesłanie danych między urządzeniami w jednej sieci lokalnej (adres MAC) | ramka                          |
| 1   | fizyczna (*physical*)        | przesłanie bitów jako sygnałów: elektrycznych, świetlnych, radiowych      | bit                            |

### Warstwa 1 - fizyczna

Zajmuje się samym przesyłaniem bitów: jakim kablem, jakim złączem, jakim napięciem lub długością fali światła zapisać `0` i `1`. Nie rozumie, co przesyła.

- **Przykłady:** skrętka i złącze RJ-45, światłowód, fale radiowe Wi-Fi, standardy takie jak 1000BASE-T (Gigabit Ethernet po skrętce).
- **Urządzenia:** koncentrator (*hub*), regenerator/wzmacniacz (*repeater*), konwerter mediów (np. światłowód ↔ skrętka), okablowanie i gniazda.
### Warstwa 2 - łącza danych

Dostarcza dane do konkretnego urządzenia w **tej samej sieci lokalnej** na podstawie [[adres MAC|adresu MAC]]. Grupuje bity w **ramki** i sprawdza, czy ramka nie została uszkodzona po drodze.

- **Przykłady:** Ethernet, Wi-Fi (IEEE 802.11), [[VLAN]] (IEEE 802.1Q), STP, PPP.
- **Urządzenia:** przełącznik (*switch*), most (*bridge*), punkt dostępowy Wi-Fi, karta sieciowa.
### Warstwa 3 - sieciowa

Dostarcza dane **między różnymi sieciami** na podstawie adresu logicznego - [[IPv4|adresu IP]]. Wybiera trasę przez kolejne routery ([[Routing|trasowanie]]).

- **Przykłady:** IPv4, [[IPv6]], ICMP (`ping`), protokoły routingu ([[OSPF]], [[RIP]]).
- **Urządzenia:** router, przełącznik warstwy 3.
### Warstwa 4 - transportowa

Dostarcza dane do właściwego **programu** na komputerze, rozpoznając go po numerze **portu**. W zależności od protokołu dba o niezawodność: kolejność danych i ponowne wysłanie zagubionych.

- **Przykłady:** 
	  TCP - niezawodny, z potwierdzeniami (strony WWW, poczta, SSH); 
	  UDP - szybki, bez potwierdzeń (DNS, transmisje na żywo, rozmowy głosowe). *Zobacz [[TCP i UDP]].*
- **Urządzenia:** zapora sieciowa filtrująca ruch według portów.

%%Do dodania informacja, że UDP jest datagram, a w TCP segment. Krótko o do czego są potrzebne porty np.: Odbiorca może mieć wiele aplikacji otwartych na raz poczta, przeglądarka itd. aby host mógł z nich korzystać jednocześnie w nagłówku musi się znajdować port wskazujący aplikację której dotyczą dane w pakiecie%%
### Warstwa 5 - sesji

Nawiązuje, utrzymuje i kończy sesje komunikacji między aplikacjami - np. pilnuje, by długa wymiana danych mogła być kontynuowana po krótkiej przerwie.

- **Przykłady:** NetBIOS, RPC (zdalne wywołanie procedur).

### Warstwa 6 - prezentacji

Dba o to, by dane były zrozumiałe dla odbiorcy: kodowanie znaków, formaty plików, kompresja i szyfrowanie.

- **Przykłady:** kodowanie znaków UTF-8, formaty JPEG i MP3, szyfrowanie TLS (zaliczane też do innych warstw).

### Warstwa 7 - aplikacji

Udostępnia usługi sieciowe programom - przeglądarce, klientowi poczty, klientowi SSH. To nie sam program, lecz protokół, którym program się komunikuje.

- **Przykłady:** HTTP/HTTPS, [[DNS]], [[DHCP]], [[FTP i SFTP]], [[SMTP]], [[SSH]], [[SNMP]].
- **Urządzenia:** serwery i komputery użytkowników, zapory analizujące treść ruchu (np. blokujące konkretne strony).
- **Typowy problem:** błąd w konfiguracji serwera WWW - sieć działa, ale strona zwraca błąd.

>[!info] W których warstwach działa urządzenie
>O urządzeniu mówi się, że działa w warstwie, której informacje analizuje: przełącznik czyta adresy MAC (warstwa 2), router - adresy IP (warstwa 3). Urządzenie działa przy tym także we wszystkich warstwach poniżej - router również odbiera sygnał z kabla i ramki. Komputery i serwery korzystają ze wszystkich warstw.

## Model TCP/IP
---

| Warstwa TCP/IP       | Warstwy OSI | Zadanie                                           | Przykłady                      |
| -------------------- | ----------- | ------------------------------------------------- | ------------------------------ |
| aplikacji            | 7, 6, 5     | protokoły programów, format danych, sesje         | HTTP, DNS, DHCP, FTP, SSH, TLS |
| transportowa         | 4           | dostarczenie do aplikacji (porty)                 | TCP, UDP                       |
| internetu (sieciowa) | 3           | adresacja IP i trasowanie                         | IPv4, IPv6, ICMP               |
| dostępu do sieci     | 2, 1        | przesłanie w sieci lokalnej i medium transmisyjne | Ethernet, Wi-Fi, ARP           |

W modelu TCP/IP zadania warstw 5-7 OSI wykonuje sama aplikacja, dlatego są połączone w jedną warstwę. Podobnie warstwy 1 i 2 są połączone, bo zależą od konkretnej technologii sieci (np. Ethernet określa jednocześnie kabel i format ramki).

## Enkapsulacja
---
Przy wysyłaniu dane przechodzą przez warstwy od góry do dołu, a każda warstwa dodaje do nich własny **nagłówek** z informacjami potrzebnymi do wykonania jej zadania. Ten proces to **enkapsulacja** (kapsułkowanie). Odbiorca wykonuje kroki w odwrotnej kolejności - **dekapsulację** - każda warstwa odczytuje i usuwa swój nagłówek.

```
Aplikacji      [                    dane                    ]
Transportowa   [ TCP: porty ][              dane            ]          → segment
Sieciowa       [ IP: adresy IP ][ TCP ][        dane        ]          → pakiet
Łącza danych   [ Ethernet: adresy MAC ][ IP ][ TCP ][ dane ][ FCS ]    → ramka
Fizyczna       0101100011010111000101011100...                         → bity
```

FCS (*Frame Check Sequence*) na końcu ramki to suma kontrolna, dzięki której odbiorca wykrywa uszkodzenie ramki.

>[!example] Otwarcie strony www.example.com
>1. **Aplikacji** - przeglądarka przygotowuje żądanie HTTP „pokaż stronę główną”. Wcześniej, przez DNS, ustala adres IP serwera.
>2. **Transportowa** - TCP dodaje nagłówek z portem docelowym serwera WWW (80 dla HTTP lub 443 dla HTTPS) i losowym portem źródłowym przeglądarki - po nim odpowiedź wróci do właściwej karty przeglądarki.
>3. **Sieciowa** - IP dodaje adres IP komputera (nadawca) i adres IP serwera (odbiorca). Adresy źródłowy i docelowy IP zazwyczaj pozostają niezmienione podczas routingu. Routery zmniejszają jednak wartość TTL i przeliczają sumę kontrolną nagłówka. W przypadku [[NAT i PAT|NAT]] mogą zostać zmienione również adresy IP.
>4. **Łącza danych** - Ethernet dodaje [[adres MAC|adres MAC]] komputera i adres MAC **bramy domyślnej** - ramka trafia tylko do najbliższego routera, który na każdym etapie drogi tworzy nową ramkę z nowymi adresami MAC.
>5. **Fizyczna** - karta sieciowa zamienia ramkę na sygnał w kablu.
>
>Serwer odbiera sygnał i dekapsuluje dane w odwrotnej kolejności, aż żądanie trafi do programu serwera WWW nasłuchującego na porcie 80.


## Diagnozowanie warstwami
---
Problemy z siecią najłatwiej szukać **od dołu**:

| Warstwa          | Co sprawdzić                                               | Przykładowe narzędzia               |
| ---------------- | ---------------------------------------------------------- | ----------------------------------- |
| 1 - fizyczna     | czy kabel jest podłączony, czy świeci dioda łącza          | tester okablowania                  |
| 2 - łącza danych | czy karta jest włączona, czy port jest w dobrym VLAN-ie    | `ip link`, tablica MAC przełącznika |
| 3 - sieciowa     | czy adres IP, maska i brama są poprawne, czy działa `ping` | `ip a`, `ping`, `traceroute`        |
| 4 - transportowa | czy port usługi jest otwarty i nie blokuje go zapora       | `ss -tlnp`, `nc -zv`                |
| 7 - aplikacji    | czy usługa działa i jest poprawnie skonfigurowana          | `systemctl status`, logi usługi     |

Jeśli działa `ping` po adresie IP, warstwy 1-3 są w porządku i problemu trzeba szukać wyżej. Kolejność sprawdzania w Linuksie opisano w [[Konfiguracja sieci#Diagnostyka sieci]].

## Częste pomyłki
---
- **Przełącznik w warstwie 3** - zwykły przełącznik działa w warstwie 2. Warstwy 3 dotyczy tylko przełącznik warstwy 3 (z funkcjami routera).
- **Adres MAC w warstwie fizycznej** - adres MAC należy do warstwy łącza danych, mimo że jest zapisany w karcie sieciowej.
- **DNS i DHCP w warstwie sieciowej** - choć dotyczą adresów, to protokoły warstwy aplikacji (działają na UDP i portach).
- **„TCP/IP” jako jeden protokół** - to nazwa modelu i całego zestawu protokołów, którego głównymi elementami są TCP i IP.
- **Szukanie jednej poprawnej warstwy dla każdego protokołu** - część protokołów leży na granicy warstw i różne źródła przypisują je inaczej, np. ARP (warstwa 2 lub 3) czy TLS (warstwa 4, 6 lub 7).

## Zobacz też
---
- [[Pojęcia bazowe]] - podstawowe pojęcia sieciowe
- [[adres MAC]] - adresacja w warstwie 2
- [[IPv4]] - adresacja w warstwie 3
- [[TCP i UDP]], [[Porty TCP i UDP]] - warstwa transportowa
- [[Routing]] - trasowanie w warstwie 3

## Źródła
---
- https://pl.wikipedia.org/wiki/Model_OSI
- https://pl.wikipedia.org/wiki/Model_TCP/IP
- RFC 1122 - Requirements for Internet Hosts: https://www.rfc-editor.org/rfc/rfc1122