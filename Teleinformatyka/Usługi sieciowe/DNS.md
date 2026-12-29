---
title: DNS
aliases:
  - Domain Name System
  - System Nazw Domenowych
  - FQDN
  - Rekordy DNS
  - DNSSEC
tags:
  - dns
  - level/beginner
draft: false
---
**DNS** (*Domain Name System*) to usługa, która zamienia nazwy domenowe, np. `www.example.com`, na adresy IP. Ludziom łatwiej zapamiętać nazwę, a urządzenia do komunikacji potrzebują adresu. Dzięki DNS można też przenieść usługę na inny serwer bez zmiany nazwy, którą znają użytkownicy.

## Budowa nazwy
---
Nazwy tworzą hierarchię w kształcie drzewa. Czyta się ją **od prawej do lewej** - od części najbardziej ogólnej do konkretnego hosta:

```mermaid
graph TD
    root["korzeń (.)"] --> com
    root --> pl
    root --> org
    com --> example
    pl --> edu
    example --> www
    example --> mail
```

| Część nazwy `www.example.com.` | Nazwa poziomu                        | Uwagi                                                          |
| ------------------------------ | ------------------------------------ | -------------------------------------------------------------- |
| `.`                            | korzeń (*root*)                      | Początek całego drzewa. W codziennym użyciu kropkę się pomija. |
| `com`                          | domena najwyższego poziomu (**TLD**) | Ogólna (`com`, `org`, `net`) lub krajowa (`pl`, `de`).         |
| `example`                      | domena drugiego poziomu              | Tę część rejestruje firma lub osoba.                           |
| `www`                          | host lub subdomena                   | Nazwę dowolnie ustala właściciel domeny.                       |

**FQDN** (*Fully Qualified Domain Name*) to pełna nazwa hosta, od niego samego aż do korzenia, np. `www.example.com.`. Sama nazwa `www` nie jest pełna - bez domeny nie wiadomo, o który host chodzi.

>[!info]- Domena a strefa
>**Domena** to cała gałąź drzewa, np. `example.com` ze wszystkimi subdomenami. **Strefa** (*zone*) to ta część domeny, za którą odpowiada jeden zestaw serwerów. Właściciel może przekazać subdomenę, np. `sklep.example.com`, innym serwerom. To **delegacja**: w strefie nadrzędnej zapisuje się wtedy rekordy `NS` wskazujące te serwery. W ten sam sposób korzeń deleguje `com`, a `com` - `example.com`.

## Serwery DNS
---
Żaden serwer nie zna wszystkich nazw. Każdy odpowiada za swój fragment drzewa albo pyta innych:

| Serwer                      | Zadanie                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **rekurencyjny** (resolver) | Przyjmuje pytanie od klienta, sam znajduje odpowiedź i ją zapamiętuje. Prowadzi go operator, firma lub usługa publiczna, np. `8.8.8.8` (Google) i `1.1.1.1` (Cloudflare). |
| **główny** (*root*)         | Zna adresy serwerów TLD. Jest 13 nazw takich serwerów (od `a` do `m.root-servers.net`), ale stoją za nimi setki maszyn na całym świecie. |
| **TLD**                     | Zna serwery domen w swojej końcówce, np. wszystkich domen `.com`.                                                  |
| **autorytatywny**           | Przechowuje rekordy konkretnej strefy i udziela ostatecznej odpowiedzi.                                            |
| **przekazujący** (*forwarder*) | Nie szuka odpowiedzi sam, tylko przekazuje pytanie innemu serwerowi. Tak działa zwykle router domowy.           |

Strefę powinny obsługiwać co najmniej dwa serwery autorytatywne: **primary**, na którym wprowadza się zmiany, i **secondary**, który kopiuje od niego dane (**transfer strefy**). Konfigurację obu opisano w [[Serwer DNS]].

## Rozwiązywanie nazwy
---
Zanim komputer zapyta serwer, sprawdza własną pamięć podręczną DNS i plik `hosts` (`/etc/hosts` w Linuksie, `C:\Windows\System32\drivers\etc\hosts` w Windows). Dopiero gdy tam nie ma odpowiedzi, wysyła zapytanie do serwera rekurencyjnego:

```mermaid
sequenceDiagram
    participant K as Komputer
    participant R as Serwer rekurencyjny
    participant G as Serwer główny
    participant T as Serwer TLD (com)
    participant A as Serwer autorytatywny (example.com)
    K->>R: Jaki adres ma www.example.com?
    R->>G: www.example.com?
    G-->>R: Nie wiem, zapytaj serwery com
    R->>T: www.example.com?
    T-->>R: Nie wiem, zapytaj serwery example.com
    R->>A: www.example.com?
    A-->>R: 192.0.2.20
    R-->>K: 192.0.2.20
```

Występują tu dwa rodzaje zapytań:

| Zapytanie         | Kto pyta kogo                          | Oczekiwana odpowiedź                                                      |
| ----------------- | -------------------------------------- | ------------------------------------------------------------------------- |
| **rekurencyjne**  | komputer → serwer rekurencyjny         | Gotowy wynik lub błąd - resztę pracy wykonuje serwer.                     |
| **iteracyjne**    | serwer rekurencyjny → kolejne serwery  | Najlepsza znana informacja: wynik albo wskazanie, kogo zapytać dalej.     |

### Pamięć podręczna i TTL

Pełna droga jest potrzebna rzadko, bo odpowiedzi zapamiętują zarówno serwery rekurencyjne, jak i komputery. Każdy rekord ma **TTL** (*Time To Live*) - czas w sekundach, przez który wolno go przechowywać. Po jego upływie trzeba zapytać ponownie.

Dlatego **zmiana rekordu nie jest widoczna od razu** - klienci mogą używać starego adresu, dopóki nie minie TTL. Zapamiętywana jest też informacja, że nazwa nie istnieje.

>[!tip] Przenoszenie usługi na inny serwer
>Przed zmianą adresu zmniejsz TTL rekordu, np. z 86400 (doba) do 300 sekund, i odczekaj, aż minie stary TTL. Klienci przejdą wtedy na nowy adres w kilka minut. Po zmianie przywróć poprzednią wartość.

## Rekordy
---
Dane strefy są zapisane w rekordach. Typ rekordu określa, co on przechowuje:

| Typ       | Co przechowuje                                                                  | Przykład dla `example.com`                   |
| --------- | ------------------------------------------------------------------------------- | -------------------------------------------- |
| **A**     | nazwa → adres [[IPv4]]                                                          | `www` → `192.0.2.20`                         |
| **AAAA**  | nazwa → adres [[IPv6]]                                                          | `www` → `2001:db8::20`                       |
| **CNAME** | alias - nazwa wskazująca inną nazwę                                             | `ftp` → `www.example.com`                    |
| **MX**    | serwer poczty domeny z priorytetem (**mniejsza liczba = ważniejszy**)           | `10 mail.example.com`                        |
| **NS**    | serwer autorytatywny strefy                                                     | `ns1.example.com`                            |
| **PTR**   | adres IP → nazwa (odwrotność A i AAAA)                                          | `192.0.2.20` → `www.example.com`             |
| **SOA**   | podstawowe dane strefy: serwer primary, kontakt do administratora, numer seryjny, czasy | jeden w każdej strefie               |
| **TXT**   | dowolny tekst, np. lista serwerów uprawnionych do wysyłania poczty (SPF)        | `v=spf1 mx -all`                             |
| **SRV**   | nazwa serwera i port usługi                                                     | używany przez Active Directory i [[VoIP]]    |

>[!warning] Zasady dla CNAME i MX
>- `CNAME` wskazuje **nazwę**, nigdy adres IP. Nazwa z rekordem `CNAME` nie może mieć innych rekordów, dlatego nie ustawia się go dla samej domeny `example.com`, która ma już `SOA` i `NS`.
>- `MX` też wskazuje **nazwę** serwera poczty. Musi ona mieć własny rekord `A` lub `AAAA`.


### Strefa prosta i odwrotna

- **Strefa wyszukiwania do przodu** (prosta) zamienia nazwy na adresy (`A`, `AAAA`).
- **Strefa wyszukiwania wstecznego** (odwrotna) zamienia adresy na nazwy (`PTR`). Jej nazwa to adres sieci zapisany od tyłu z końcówką `in-addr.arpa`, np. `2.0.192.in-addr.arpa` dla sieci `192.0.2.0/24`. Dla IPv6 stosuje się `ip6.arpa`.

Adres odwraca się, bo nazwy domenowe idą od szczegółu do ogółu, a adresy IP odwrotnie. Strefa odwrotna przydaje się w diagnostyce i logach. Sprawdzają ją też serwery poczty - wiadomość z adresu bez rekordu `PTR` może zostać uznana za spam.

## Komunikaty
---
DNS działa na porcie **53**. Zwykłe zapytania przesyła się przez **UDP**, bo są krótkie i nie opłaca się dla nich nawiązywać połączenia. **TCP** jest potrzebny, gdy odpowiedź nie mieści się w datagramie UDP, oraz przy transferze strefy. Zapora powinna więc przepuszczać oba protokoły (zobacz [[Porty TCP i UDP]]).

Zapytanie i odpowiedź mają ten sam format: nagłówek i cztery sekcje.

| Sekcja                   | Zawartość                                                             |
| ------------------------ | --------------------------------------------------------------------- |
| pytanie (*Question*)     | szukana nazwa i typ rekordu                                           |
| odpowiedź (*Answer*)     | znalezione rekordy                                                    |
| autorytet (*Authority*)  | serwery odpowiedzialne za strefę                                      |
| dodatkowe (*Additional*) | pomocnicze dane, np. adresy IP serwerów wymienionych wyżej            |

%% Grafika: komunikat DNS - wiersz 1: identyfikator (16 bitów), flagi i kod odpowiedzi (16); dwa wiersze: liczniki rekordów w sekcjach (4 × 16); niżej cztery sekcje zmiennej długości - dns_message.svg %%

W nagłówku jest m.in. kod odpowiedzi, który pomaga znaleźć przyczynę problemu:

| Kod        | Znaczenie                          | Typowa przyczyna                                                               |
| ---------- | ---------------------------------- | ------------------------------------------------------------------------------ |
| `NOERROR`  | zapytanie wykonane                 | Jeśli sekcja odpowiedzi jest pusta, nazwa istnieje, ale nie ma rekordu tego typu. |
| `NXDOMAIN` | nazwa nie istnieje                 | Literówka lub brak rekordu w strefie.                                          |
| `SERVFAIL` | serwer nie zdołał znaleźć odpowiedzi | Błąd w strefie, niedostępny serwer autorytatywny lub błędny podpis DNSSEC.   |
| `REFUSED`  | serwer odmówił                     | Klient nie ma prawa pytać tego serwera.                                        |

>[!info]- Flagi w nagłówku
>- `AA` - odpowiedź pochodzi od serwera autorytatywnego, a nie z pamięci podręcznej,
>- `TC` - odpowiedź została ucięta, trzeba zapytać ponownie przez TCP,
>- `RD` - klient prosi o rekurencję,
>- `RA` - serwer obsługuje rekurencję

## DNS w sieci lokalnej
---
Komputer otrzymuje adresy serwerów DNS zwykle z [[DHCP#Opcje DHCP|DHCP]]. W sieci domowej jest to najczęściej router, który przekazuje zapytania do operatora. W firmie stawia się własny serwer, bo tylko on zna nazwy wewnętrzne, np. `drukarka.firma.internal`. Bez DNS nie działa też Active Directory - komputery znajdują przez niego kontroler domeny.

>[!warning] Alternatywny serwer DNS to nie serwer „dodatkowy”
>Drugi serwer jest używany, gdy pierwszy **nie odpowiada**, a nie wtedy, gdy nie zna nazwy. Jeśli obok serwera firmowego wpisze się publiczny (np. `8.8.8.8`), komputer może się na niego przełączyć i przestać znajdować nazwy wewnętrzne. Oba serwery powinny znać te same strefy.

## Sprawdzanie
---

| Zadanie                             | Windows                              | Linux                              |
| ----------------------------------- | ------------------------------------ | ---------------------------------- |
| adres dla nazwy                     | `nslookup www.example.com`           | `dig www.example.com`              |
| rekord wybranego typu               | `nslookup -type=MX example.com`      | `dig example.com MX`               |
| pytanie do wskazanego serwera       | `nslookup www.example.com 1.1.1.1`   | `dig @1.1.1.1 www.example.com`     |
| nazwa dla adresu                    | `nslookup 192.0.2.20`                | `dig -x 192.0.2.20`                |
| używane serwery DNS                 | `ipconfig /all`                      | `resolvectl status`                |
| zawartość pamięci podręcznej        | `ipconfig /displaydns`               | -                                  |
| wyczyszczenie pamięci podręcznej    | `ipconfig /flushdns`                 | `resolvectl flush-caches`          |

`nslookup` często wyświetla „Nieautorytatywna odpowiedź”. To nie błąd - odpowiedź pochodzi z serwera rekurencyjnego, a nie bezpośrednio od autorytatywnego.

%% Zrzut ekranu: wynik dig www.example.com z zaznaczonymi: status, sekcja ANSWER, TTL rekordu, użyty serwer %%

>[!tip] Czy to na pewno DNS?
>1. `ping` po adresie IP działa, a po nazwie nie - problem dotyczy DNS.
>2. Zadaj to samo pytanie innemu serwerowi, np. `1.1.1.1`. Jeśli odpowie poprawnie, zawodzi serwer ustawiony na komputerze. Nie dotyczy to nazw wewnętrznych, których serwer publiczny nie zna.
>3. Jeśli serwer odpowiada poprawnie, a komputer nadal łączy się ze starym adresem, wyczyść pamięć podręczną i sprawdź plik `hosts`.

## Bezpieczeństwo
---
Klasyczny DNS powstał bez zabezpieczeń: zapytania są jawne, a klient nie może sprawdzić, czy odpowiedź jest prawdziwa.

| Zagrożenie                                   | Na czym polega                                                                            | Ochrona                                             |
| -------------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------- |
| **zatrucie pamięci podręcznej** (*cache poisoning*) | Serwer zapamiętuje fałszywą odpowiedź i kieruje użytkowników na podstawioną stronę. | DNSSEC                                              |
| **podsłuch zapytań**                         | Operator lub atakujący w sieci widzi, jakich nazw szuka użytkownik.                       | DoT, DoH                                            |
| **podmiana serwera DNS**                     | Fałszywy serwer [[DHCP]] lub przejęty router podaje klientom adres serwera atakującego.   | DHCP snooping, silne hasło do routera               |
| **nieograniczony transfer strefy**           | Obcy pobiera całą strefę i poznaje nazwy wszystkich serwerów firmy.                       | transfer tylko dla serwerów secondary               |
| **wzmocnienie ataku DDoS** (*amplification*) | Otwarty serwer rekurencyjny wysyła duże odpowiedzi na sfałszowany adres ofiary (zobacz [[Zagrożenia sieciowe]]). | rekurencja tylko dla własnych klientów |

Trzy rozszerzenia rozwiązują dwa różne problemy - prawdziwość odpowiedzi i jawność zapytań:

| Rozwiązanie                | Co daje                                                  | Czego nie daje                                      | Port      |
| -------------------------- | -------------------------------------------------------- | --------------------------------------------------- | --------- |
| **DNSSEC**                 | podpis cyfrowy rekordów - dowód, że nikt ich nie zmienił | Nie szyfruje, zapytania nadal widać.                | 53        |
| **DoT** (*DNS over TLS*)   | szyfrowanie zapytań między klientem a serwerem           | Nie potwierdza prawdziwości samych rekordów.        | 853 (TCP) |
| **DoH** (*DNS over HTTPS*) | jak DoT, ale zapytania wyglądają jak zwykły ruch HTTPS   | Jak DoT; utrudnia też administratorowi filtrowanie. | 443       |

>[!info]- Jak działa DNSSEC
>Właściciel strefy podpisuje rekordy kluczem prywatnym (podpisy są w rekordach `RRSIG`), a klucz publiczny publikuje w rekordzie `DNSKEY`. Skrót tego klucza trafia do strefy nadrzędnej jako rekord `DS`. Powstaje **łańcuch zaufania**: korzeń potwierdza klucz `com`, a `com` klucz `example.com`. Serwer rekurencyjny musi więc znać tylko klucz korzenia, żeby sprawdzić każdą podpisaną strefę.


## Częste pomyłki
---
- **„DNS działa tylko na UDP”** - korzysta też z TCP przy dużych odpowiedziach i transferze strefy.
- **TTL w DNS i TTL w pakiecie IP** - w DNS to czas przechowywania rekordu w sekundach, a w pakiecie [[Routing#Pojęcia|licznik routerów]].
- **`NXDOMAIN` a brak odpowiedzi** - `NXDOMAIN` oznacza, że serwer działa i nazwa nie istnieje. Przekroczony czas oznacza, że serwer jest nieosiągalny.
- **Odwrotny priorytet MX** - poczta trafia najpierw do serwera z **mniejszą** liczbą.
- **„DNSSEC szyfruje zapytania”** - tylko potwierdza autentyczność rekordów. Szyfrują DoT i DoH.

## Zobacz też
---
- [[Serwer DNS]] - konfiguracja BIND9: strefy, rekordy, primary i secondary
- [[DHCP]] - przekazywanie klientom adresu serwera DNS
- [[Porty TCP i UDP]] - port 53 na tle innych usług
- [[Poczta elektroniczna]] - wykorzystanie rekordów MX i TXT
- [[HTTP i HTTPS]] - co dzieje się po ustaleniu adresu serwera WWW
- [[Konfiguracja sieci#Diagnostyka sieci]] - kolejność sprawdzania połączenia

## Źródła
---
- RFC Editor - RFC 1034, Domain Names: Concepts and Facilities (drzewo nazw, strefy, delegacja, zapytania, CNAME): https://www.rfc-editor.org/rfc/rfc1034
- RFC Editor - RFC 1035, Domain Names: Implementation and Specification (komunikaty, kody, rekordy, in-addr.arpa): https://www.rfc-editor.org/rfc/rfc1035
- RFC Editor - RFC 9499, DNS Terminology (FQDN, rodzaje serwerów, DoT, DoH, NXDOMAIN): https://www.rfc-editor.org/rfc/rfc9499
- RFC Editor - RFC 4033, DNS Security Introduction and Requirements (DNSSEC): https://www.rfc-editor.org/rfc/rfc4033
- IANA - Root Servers (serwery główne): https://www.iana.org/domains/root/servers
- Microsoft Learn - nslookup (składnia polecenia): https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup
