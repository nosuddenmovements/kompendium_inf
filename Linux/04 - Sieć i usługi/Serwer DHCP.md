---
title: Serwer DHCP
aliases:
  - isc-dhcp-server
tags:
  - linux
  - dhcp
  - level/beginner
draft: false
---

`isc-dhcp-server` to serwer [[DHCP]], który automatycznie przydziela hostom w sieci adresy IP, maskę, bramę domyślną i adresy serwerów DNS. Notatka opisuje instalację, konfigurację podsieci i rezerwacji adresów oraz sprawdzenie działania serwera.

>[!info] Status projektu 
>ISC zakończyło rozwój tego serwera, a jego następcą jest **Kea** (pakiet `kea-dhcp4-server`). `isc-dhcp-server` jest wciąż dostępny w Ubuntu i w Debianie 13, ale w kolejnych wersjach Debiana może go zabraknąć.

## Instalacja
---
```bash
sudo apt update
sudo apt install isc-dhcp-server
```

Zaraz po instalacji usługa zgłasza błąd (`failed`) - to normalne, bo nie ma jeszcze konfiguracji. Zacznie działać po wykonaniu kroków poniżej.
## Konfiguracja
---
### 1. Adres statyczny serwera

Serwer DHCP musi mieć **statyczny adres IP** w podsieci, którą obsługuje, np. `192.168.100.1/24` na interfejsie `enp0s8` (zobacz [[Konfiguracja sieci]]). Bez tego usługa nie wystartuje.

### 2. Wybór interfejsu

W pliku `/etc/default/isc-dhcp-server` wskazuje się interfejs, na którym serwer ma odpowiadać na zapytania. Nazwę interfejsu sprawdza się poleceniem `ip a`.

```bash
sudo nano /etc/default/isc-dhcp-server
```

```
INTERFACESv4="enp0s8"
INTERFACESv6=""
```

Kilka interfejsów wpisuje się w cudzysłowie, oddzielając je spacją, np. `"enp0s8 enp0s9"`.

### 3. Konfiguracja podsieci

Główny plik konfiguracyjny to `/etc/dhcp/dhcpd.conf`. Domyślny plik zawiera "zakomentowane" przykłady i opis opcji. Pomoc do składni: `man 5 dhcpd.conf`.

Przykładowe założenia:

| Parametr          | Wartość                          |
| ----------------- | -------------------------------- |
| sieć              | 192.168.100.0/24                 |
| pula adresów      | 192.168.100.100 - 192.168.100.200 |
| brama domyślna    | 192.168.100.1                    |
| serwery DNS       | 8.8.8.8, 8.8.4.4                 |

```bash
sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak    # kopia oryginału
sudo nano /etc/dhcp/dhcpd.conf
```

```
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 192.168.100.0 netmask 255.255.255.0 {
    range 192.168.100.100 192.168.100.200;
    option routers 192.168.100.1;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
}
```

| Opcja                        | Znaczenie                                                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `default-lease-time`         | domyślny czas dzierżawy adresu w sekundach                                                                         |
| `max-lease-time`             | maksymalny czas dzierżawy, o jaki może poprosić klient                                                             |
| `authoritative`              | serwer jest głównym serwerem DHCP w tej sieci - odrzuca (DHCPNAK) prośby klientów o adresy spoza jego konfiguracji |
| `subnet ... netmask ... { }` | deklaracja obsługiwanej podsieci                                                                                   |
| `range`                      | pula adresów przydzielanych klientom                                                                               |
| `option routers`             | brama domyślna                                                                                                     |
| `option domain-name-servers` | serwery DNS (oddzielone przecinkami)                                                                               |
| `option domain-name`         | nazwa domeny przekazywana klientom, np. `"lab.local"`                                                              |

Opcje wpisane poza blokiem `subnet` obowiązują dla wszystkich podsieci, a te wewnątrz bloku - tylko dla niej.

>[!attention] Składnia `dhcpd.conf` 
>Każda opcja kończy się średnikiem `;`, a każdy blok `{` musi zostać zamknięty `}`. Wcięcia i liczba spacji nie mają znaczenia - służą tylko czytelności. W domyślnym pliku na górze są aktywne opcje `option domain-name "example.org"` i `option domain-name-servers ns1.example.org ...` - trzeba je zmienić lub zakomentować.

### 4. Rezerwacja adresu
Aby urządzenie zawsze otrzymywało ten sam adres, przypisuje się adres IP do jego [[adres_MAC|adresu MAC]]:
```
host debian {
    hardware ethernet 08:00:27:af:57:f7;
    fixed-address 192.168.100.10;
}
```
Adres zarezerwowany powinien leżeć **poza** pulą `range`, żeby serwer nie przydzielił go innemu hostowi. Adres MAC klienta sprawdza się na nim poleceniem `ip a` (pole `link/ether`).

### 5. Sprawdzenie i uruchomienie
```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf     # test składni, bez uruchamiania serwera
sudo systemctl restart isc-dhcp-server
systemctl status isc-dhcp-server
```

Po każdej zmianie w `dhcpd.conf` lub `/etc/default/isc-dhcp-server` usługę trzeba zrestartować.

## Konfiguracja klienta
---
Klient musi mieć ustawione pobieranie adresu przez DHCP:

| System  | Konfiguracja                                                              | Odnowienie adresu                       |
| ------- | ------------------------------------------------------------------------- | --------------------------------------- |
| Ubuntu  | netplan: `dhcp4: true` dla interfejsu                                     | `sudo netplan apply`                    |
| Debian  | `/etc/network/interfaces`: `iface enp0s3 inet dhcp`                       | `sudo ifdown enp0s3 && sudo ifup enp0s3` |
| Windows | właściwości karty: *Uzyskaj adres IP automatycznie*                       | `ipconfig /release`, `ipconfig /renew`  |

Otrzymany adres sprawdza się poleceniem `ip a` (Linux) lub `ipconfig` (Windows).

## Weryfikacja na serwerze
---
```bash
cat /var/lib/dhcp/dhcpd.leases                 # przydzielone dzierżawy: adres, MAC, czas
journalctl -u isc-dhcp-server | tail -20       # ostatnie zdarzenia serwera
```

W logach widać kolejne etapy przydzielania adresu: `DHCPDISCOVER`, `DHCPOFFER`, `DHCPREQUEST`, `DHCPACK` (zobacz [[DHCP#Proces komunikacji z DHCP|proces komunikacji DHCP]]).

## Typowe błędy
---

| Komunikat / sytuacja                                         | Przyczyna i rozwiązanie                                                    |
| ------------------------------------------------------------ | -------------------------------------------------------------------------- |
| `No subnet declaration for enp0s8 (no IPv4 addresses)`       | Interfejs serwera nie ma adresu IP z podsieci zadeklarowanej w `dhcpd.conf`. Ustaw adres statyczny (krok 1). |
| `Not configured to listen on any interfaces!`                | Pusta lub błędna nazwa interfejsu w `/etc/default/isc-dhcp-server` (krok 2). |
| `dhcpd.conf line X: semicolon expected` lub podobny          | Błąd składni we wskazanej linii - zwykle brak `;` lub `}`. Sprawdź plik przez `cat -n`. |
| klient nie dostaje adresu lub dostaje adres z innej sieci    | Klient i serwer nie są w tej samej sieci albo w sieci działa inny serwer DHCP. W VirtualBox obie maszyny muszą mieć kartę w tej samej *sieci wewnętrznej*; karta NAT ma własny serwer DHCP VirtualBoxa. |

## Zobacz też
---
- [[DHCP]] - działanie protokołu, komunikaty i zagrożenia
- [[Konfiguracja sieci]] - adres statyczny serwera i DHCP na kliencie
- [[Usługi i systemd]] - zarządzanie usługą (`systemctl`, `journalctl`)