---
title: bind9
tags:
  - dns
  - linux
  - todo
draft:
---

# Wprowadzenie
---

# Instalacja
---
```bash
apt install bind9
```
Sprawdź status usługi.
```bash
systemctl status bind9
```
W wyniku polecenia powinien się wyświetlić komunikat `active (running)`.

# Konfiguracja serwera
---
*usługa bind9 jest konfigurowana na dwóch maszynach: Ubuntu i Debian*
## Przygotowanie serwerów
Dla łatwiejszej identyfikacji Ubuntu i Debiana zmienimy nazwy hostów (nazwę systemów). Aby to zrobić należy zmienić wpis w pliku `/etc/hostname`, ścieżka do pliku jest taka sama w obu dystrybucjach. W moim przykładzie Ubuntu będzie **Alpha**, a Debian **Beta**.

Po nazwaniu serwerów należy zaktualizować wpisy w `/etc/hosts`. Będzie on wiązał adres ipv4 z pełną nazwą domenową (FQDN) oraz nazwą hosta. Dodaj poniższe wpisy dla poszczególnych serwerów:

Dla Ubuntu:
```nano
192.168.100.1 alpha-dns.example.com alpha-dns
```

Dla Debiana:
```nano
192.168.100.10 beta-dns.example.com beta-dns
```
Te wpisy informują, że nazwa hosta np. `alpha-dns` odnosi się do niego samego i że jego nazwa FQDN (*Fully Qualified Domain Name*), to pełna nazwa hosta wraz z domeną `alpha-dns.example.com`.

## Konfiguracja stref w *named.conf.default-zones*
Plik `/etc/bind/named.conf.local` służy do definiowania lokalnych stref DNS, które mają być obsługiwane przez serwer BIND9. W tym miejscu wskazujemy między innymi nazwę domeny oraz plik, w którym znajduje się właściwa konfiguracja danej strefy.

Dodajemy wpisy do `/etc/bind/named.conf.default-zones`
```
zone "example.com" {
	type master;
	file "/etc/bind/db.example.com";
	allow-transfer {192.168.100.10;};
	also-notify {192.168.100.10;};
};
```
>[!info]
>`zone "example.com" {}` - definiuje nazwę strefy (czyli Twoją domenę). Serwer DNS rozpoznaje, że ma obsługiwać wszystkie zapytania kończące się na `example.com`. 
>
>`type master;` - Określa, że ten serwer jest głównym (master) dla strefy `example.com`. To tutaj tworzysz i edytujesz pliki DNS –inne serwery (slave) tylko kopiują dane. 
>
>`file "/etc/bind/db.ring";` - ścieżka do pliku, w którym znajdują się rekordy DNS dla tej strefy (np. rekordy A, NS, MX itp.).
>
>`allow-transfer { 192.168.100.132;};` - zezwala na transfer strefy (czyli kopiowanie rekordów DNS) tylko z podanego IP. Zazwyczaj to adres serwera zapasowego (slave), który pobiera dane od mastera.
>
>`also-notify { 192.168.100.132;};` - informuje aby serwer DNS powiadomił ten serwer (192.168.100.132), gdy strefa ring.hf się zmieni. Dzięki temu serwer *slave* wie, że ma zaktualizować swoje dane.
 
>[!attention] Pamiętaj o znakach ;

Bez tego bloku zone serwer DNS nie wiedziałby, że ma obsługiwać domenę `example.com`. To właśnie te wpisy będą łączyć nazwę domeny z plikiem danych db.example.com i ustalają kto jest serwerem *master* oraz kto może replikować dane.

Po wprowadzeniu zmian można sprawdzić poprawność konfiguracji.
```bash
named check
```

# Sources
---
https://www.baeldung.com/linux/bind9-dns-server-configuration