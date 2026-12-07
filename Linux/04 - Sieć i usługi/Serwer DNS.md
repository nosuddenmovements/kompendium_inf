---
title: Serwer DNS
aliases:
  - bind9
tags:
  - dns
  - linux
  - level/intermediate
draft: false
---
BIND9 to najpopularniejszy serwer [[DNS]] w systemach Linux. Notatka opisuje konfigurację dwóch serwerów dla domeny `example.com`: serwera głównego (**primary**, dawniej _master_), na którym tworzy się rekordy, oraz serwera zapasowego (**secondary**, dawniej _slave_), który automatycznie kopiuje od niego dane.

| Serwer    | System | Nazwa hosta | Adres IP        | Rola      |
| --------- | ------ | ----------- | --------------- | --------- |
| alpha-dns | Ubuntu | `alpha-dns` | 192.168.100.1   | primary   |
| beta-dns  | Debian | `beta-dns`  | 192.168.100.10  | secondary |

## Instalacja
---
Na obu serwerach:
 
```bash
sudo apt update
sudo apt install bind9 bind9-utils bind9-dnsutils
```
 
`bind9-utils` zawiera narzędzia do sprawdzania konfiguracji (`named-checkconf`, `named-checkzone`), a `bind9-dnsutils` - polecenia do testowania DNS (`dig`, `nslookup`). Usługa działa pod nazwą `named` (`bind9` to jej alias):
 
```bash
systemctl status named
```

### Pliki konfiguracyjne
 
| Plik / katalog                   | Zawartość                                                       |
| -------------------------------- | --------------------------------------------------------------- |
| `/etc/bind/named.conf`           | plik główny - tylko dołącza trzy poniższe                       |
| `/etc/bind/named.conf.options`   | ustawienia globalne serwera (przekazywanie zapytań, dostęp)     |
| `/etc/bind/named.conf.local`     | **deklaracje własnych stref** - tu dodaje się swoje domeny      |
| `/etc/bind/named.conf.default-zones` | strefy domyślne (localhost, root) - nie należy go edytować  |
| `/etc/bind/db.*`                 | pliki stref z rekordami (serwer primary)                        |
| `/var/cache/bind/`               | katalog roboczy - tu serwer secondary zapisuje kopie stref      |
## Przygotowanie serwerów
---
Nazwy hostów ustawia się poleceniem (lub edycją `/etc/hostname`):
 
```bash
sudo hostnamectl set-hostname alpha-dns     # na Ubuntu
sudo hostnamectl set-hostname beta-dns      # na Debianie
```
 
W `/etc/hosts` każdego serwera dodaje się wpis wiążący jego adres z pełną nazwą domenową (FQDN - *Fully Qualified Domain Name*) i nazwą hosta:
 
```
192.168.100.1   alpha-dns.example.com   alpha-dns      # na Ubuntu
192.168.100.10  beta-dns.example.com    beta-dns       # na Debianie
```
 
Oba serwery muszą mieć statyczne adresy IP (zobacz [[Konfiguracja sieci]]).

## Serwer primary (Ubuntu)
---
### 1. Ustawienia globalne
 
W `/etc/bind/named.conf.options` określa się, kto może wysyłać zapytania i dokąd przekazywać zapytania o domeny, których serwer nie obsługuje (np. `google.com`):
 
```
options {
    directory "/var/cache/bind";
    recursion yes;
    allow-query { localhost; 192.168.100.0/24; };
    forwarders { 8.8.8.8; 8.8.4.4; };
    dnssec-validation auto;
    listen-on-v6 { any; };
};
```
 
| Opcja                | Znaczenie                                                                  |
| -------------------- | -------------------------------------------------------------------------- |
| `recursion yes`      | serwer odpowiada także na zapytania o obce domeny, pytając inne serwery    |
| `allow-query`        | adresy i sieci, które mogą wysyłać zapytania                               |
| `forwarders`         | serwery DNS, do których przekazywane są zapytania o obce domeny            |
 
### 2. Deklaracja stref
 
W `/etc/bind/named.conf.local` deklaruje się dwie strefy: **prostą** (nazwa → adres IP) i **odwrotną** (adres IP → nazwa).
 
```
zone "example.com" {
    type primary;
    file "/etc/bind/db.example.com";
    allow-transfer { 192.168.100.10; };
    also-notify { 192.168.100.10; };
};
 
zone "100.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/db.192.168.100";
    allow-transfer { 192.168.100.10; };
    also-notify { 192.168.100.10; };
};
```
 
| Opcja            | Znaczenie                                                                         |
| ---------------- | --------------------------------------------------------------------------------- |
| `zone "..."`     | nazwa strefy - serwer odpowiada na zapytania o nazwy kończące się na tę domenę    |
| `type primary`   | serwer główny strefy (starszy zapis: `type master`)                               |
| `file`           | plik z rekordami strefy                                                           |
| `allow-transfer` | adresy, które mogą pobrać kopię strefy - tu serwer secondary                      |
| `also-notify`    | adresy powiadamiane o zmianie strefy, aby od razu pobrały nową wersję             |
 
Nazwa strefy odwrotnej to oktety sieci zapisane **od tyłu** z dopiskiem `.in-addr.arpa` - dla sieci 192.168.100.0/24 jest to `100.168.192.in-addr.arpa`.
 
### 3. Plik strefy prostej

>[!attention] Na Ubuntu 26.04 pakiet bind9 już nie zawiera przykładowych plików `db.*`
>Według dokumentacji Ubuntu do wersji 25.04 włącznie plik strefy można było skopiować z szablonu, np. /etc/bind/db.local. Wcześniej w /etc/bind były m.in. db.0, db.127, db.255, db.empty, db.local, named.conf.default-zones i zones.rfc1918. Te pliki usunięto, więc plik strefy trzeba teraz napisać samemu.
>```bash
sudo cp /etc/bind/db.local /etc/bind/db.example.com
sudo nano /etc/bind/db.example.com
>```
> ```bash
sudo cp /etc/bind/db.127 /etc/bind/db.192.168.100
sudo nano /etc/bind/db.192.168.100
>```


```
$TTL    86400
@       IN      SOA     alpha-dns.example.com. admin.example.com. (
                        2026120501      ; Serial
                        3600            ; Refresh
                        1800            ; Retry
                        604800          ; Expire
                        86400 )         ; Negative Cache TTL
 
@       IN      NS      alpha-dns.example.com.
@       IN      NS      beta-dns.example.com.
 
alpha-dns   IN  A       192.168.100.1
beta-dns    IN  A       192.168.100.10
www         IN  A       192.168.100.20
ftp         IN  CNAME   www
@           IN  MX  10  mail.example.com.
mail        IN  A       192.168.100.30
```
 
| Rekord | Znaczenie                                                                        |
| ------ | -------------------------------------------------------------------------------- |
| `SOA`  | początek strefy: główny serwer, adres e-mail administratora (`admin.example.com.` = `admin@example.com`) i parametry strefy |
| `NS`   | serwery DNS obsługujące strefę                                                   |
| `A`    | nazwa → adres IPv4 (`AAAA` - adres IPv6)                                         |
| `CNAME`| alias - nazwa wskazująca na inną nazwę                                           |
| `MX`   | serwer poczty dla domeny; liczba to priorytet (niższa = ważniejszy)              |
| `PTR`  | adres IP → nazwa (tylko w strefie odwrotnej)                                     |
 
`@` oznacza samą domenę strefy (`example.com`), a `;` rozpoczyna komentarz.
 
>[!warning] Kropka na końcu nazwy
>Nazwa zakończona kropką jest pełna: `alpha-dns.example.com.`. Nazwa bez kropki jest uzupełniana o domenę strefy - wpis `alpha-dns.example.com` (bez kropki) zostanie odczytany jako `alpha-dns.example.com.example.com`. W rekordach `SOA`, `NS`, `MX` i `PTR` pełne nazwy zawsze kończy się kropką.
 
>[!attention] Numer seryjny
>Po **każdej** zmianie pliku strefy trzeba zwiększyć `Serial`. Serwer secondary pobiera nową wersję strefy tylko wtedy, gdy numer jest wyższy niż w jego kopii. Popularny format to data i numer zmiany: `RRRRMMDDNN`, np. `2026120502`.
 
### 4. Plik strefy odwrotnej

```
$TTL    86400
@       IN      SOA     alpha-dns.example.com. admin.example.com. (
                        2026120501      ; Serial
                        3600            ; Refresh
                        1800            ; Retry
                        604800          ; Expire
                        86400 )         ; Negative Cache TTL
 
@       IN      NS      alpha-dns.example.com.
@       IN      NS      beta-dns.example.com.
 
1       IN      PTR     alpha-dns.example.com.
10      IN      PTR     beta-dns.example.com.
20      IN      PTR     www.example.com.
```
 
Liczba na początku rekordu `PTR` to ostatni oktet adresu - `1` oznacza 192.168.100.1.
 
### 5. Sprawdzenie i uruchomienie
 
```bash
sudo named-checkconf                                              # składnia plików named.conf*
sudo named-checkzone example.com /etc/bind/db.example.com         # plik strefy prostej
sudo named-checkzone 100.168.192.in-addr.arpa /etc/bind/db.192.168.100
sudo systemctl restart named
```
 
`named-checkconf` nie wyświetla nic, jeśli konfiguracja jest poprawna. `named-checkzone` kończy się komunikatem `OK`.
 
## Serwer secondary (Debian)
---
Na serwerze secondary nie tworzy się plików stref - deklaruje się tylko, od kogo je pobierać. W `/etc/bind/named.conf.local`:
 
```
zone "example.com" {
    type secondary;
    primaries { 192.168.100.1; };
    file "/var/cache/bind/db.example.com";
};
 
zone "100.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.100.1; };
    file "/var/cache/bind/db.192.168.100";
};
```
 
Starszy zapis tych opcji to `type slave;` i `masters { ... };`. Ustawienia globalne w `named.conf.options` mogą być takie same jak na serwerze primary.
 
>[!attention] Katalog `/var/cache/bind`
>Serwer secondary sam zapisuje pobrane strefy, a usługa działa jako użytkownik `bind`, który nie ma prawa zapisu w `/etc/bind`. Plik strefy na serwerze secondary musi więc wskazywać katalog `/var/cache/bind`.
 
```bash
sudo named-checkconf
sudo systemctl restart named
ls /var/cache/bind/                      # po chwili powinny pojawić się pliki db.*
journalctl -u named | grep transfer      # informacja o transferze strefy
```
 
## Konfiguracja klienta
---
Klient musi używać serwerów DNS z sieci 192.168.100.0/24:
 
| System  | Konfiguracja                                                                       |
| ------- | ---------------------------------------------------------------------------------- |
| Ubuntu  | netplan: `nameservers: addresses: [192.168.100.1, 192.168.100.10]` oraz `search: [example.com]`, potem `sudo netplan apply` |
| Debian  | `/etc/resolv.conf`: linie `nameserver 192.168.100.1`, `nameserver 192.168.100.10`, `search example.com` |
| Windows | właściwości karty → IPv4 → preferowany i alternatywny serwer DNS                    |
 
Opcja `search` pozwala wpisywać krótkie nazwy - `ping www` zostanie uzupełnione do `www.example.com`. Jeśli adresy przydziela serwer DHCP, serwery DNS można rozesłać opcją `option domain-name-servers` (zobacz [[Serwer DHCP]]).
 
## Testowanie
---
```bash
dig @192.168.100.1 www.example.com          # zapytanie do konkretnego serwera
dig @192.168.100.10 www.example.com         # ta sama odpowiedź z serwera secondary
dig -x 192.168.100.20                       # zapytanie odwrotne (adres → nazwa)
dig example.com MX                          # rekord konkretnego typu
nslookup ftp.example.com                    # prostsza alternatywa dla dig
```
 
W wyniku `dig` najważniejsze są: `status: NOERROR` (odpowiedź poprawna; `NXDOMAIN` - nazwa nie istnieje) oraz sekcja `ANSWER SECTION` z rekordem.
 
## Typowe błędy
---
 
| Komunikat / sytuacja                                          | Przyczyna i rozwiązanie                                                    |
| ------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `zone example.com/IN: loading from master file ... failed: file not found` | Zła ścieżka w opcji `file` lub literówka w nazwie pliku strefy.  |
| `zone ... not loaded due to errors`                           | Błąd w pliku strefy. Uruchom `named-checkzone`, który wskaże linię.        |
| odpowiedź zawiera np. `alpha-dns.example.com.example.com`     | Brak kropki na końcu pełnej nazwy w pliku strefy.                          |
| secondary nie pobiera zmian                                   | Nie zwiększono numeru `Serial` albo brak adresu secondary w `allow-transfer`. |
| `permission denied` przy zapisie strefy na secondary          | Plik strefy wskazuje `/etc/bind` zamiast `/var/cache/bind`.                |
| `status: REFUSED`                                             | Adres klienta nie jest objęty `allow-query`.                               |
| `connection timed out; no servers could be reached`           | Usługa nie działa (`systemctl status named`) albo serwer jest nieosiągalny w sieci. |
 
## Źródła
---
- https://www.baeldung.com/linux/bind9-dns-server-configuration
- https://bind9.readthedocs.io/
- https://zse.rzeszow.pl/ubuntu/24-04/lekcja-11-serwer-dns
