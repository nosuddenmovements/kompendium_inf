---
title: System plików
tags:
  - linux
draft: true
---
W Linuksie wszystkie pliki i katalogi tworzą jedno drzewo, zaczynające się od katalogu głównego `/`. Nie ma liter dysków jak w Windowsie (`C:`, `D:`) - kolejne dyski i partycje są dołączane jako katalogi w tym drzewie (zobacz [[Montowanie]]). Urządzenia, procesy i ustawienia jądra również są widoczne jako pliki.

## Struktura katalogów
---
Układ katalogów jest ustandaryzowany (FHS - _Filesystem Hierarchy Standard_), dlatego na Ubuntu i Debianie wygląda tak samo.


| Katalog          | Zawartość                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------- |
| `/`              | katalog główny, początek całego drzewa                                                                    |
| `/etc`           | pliki konfiguracyjne systemu i usług                                                                      |
| `/home`          | katalogi domowe użytkowników (`/home/user`)                                                               |
| `/root`          | katalog domowy administratora (root)                                                                      |
| `/var`           | dane zmieniające się w trakcie pracy: logi (`/var/log`), strony WWW (`/var/www`), dane usług (`/var/lib`) |
| `/usr`           | zainstalowane programy i biblioteki (`/usr/bin`, `/usr/sbin`, `/usr/lib`)                                 |
| `/bin`, `/sbin`  | podstawowe polecenia; w nowych systemach to dowiązania do `/usr/bin` i `/usr/sbin`                        |
| `/boot`          | jądro systemu i pliki programu rozruchowego (GRUB)                                                        |
| `/dev`           | pliki urządzeń, np. dyski `/dev/sda`, partycje `/dev/sda1`                                                |
| `/mnt`, `/media` | punkty montowania: `/mnt` do ręcznego, `/media` do automatycznego (np. pendrive)                          |
| `/srv`           | dane udostępniane przez usługi serwera (np. udziały Samby, FTP)                                           |
| `/opt`           | dodatkowe oprogramowanie instalowane spoza repozytorium                                                   |
| `/tmp`           | pliki tymczasowe, zwykle czyszczone przy restarcie                                                        |
| `/proc`, `/sys`  | wirtualne pliki z informacjami o procesach, sprzęcie i jądrze (nie zajmują miejsca na dysku)              |
| `/run`           | dane tymczasowe działających usług (np. pliki PID), czyszczone przy restarcie                             |
|                  |                                                                                                           |

>[!tip] `/sbin` i zwykły użytkownik 
>W katalogach `sbin` znajdują się polecenia administracyjne (np. `adduser`, `fdisk`). Zwykły użytkownik może ich nie mieć w ścieżce wyszukiwania i dostanie komunikat `command not found`, mimo że program jest zainstalowany. Takie polecenia uruchamia się przez `sudo`.


## Pliki konfiguracyjne
---
Konfiguracja systemu i usług to zwykłe pliki tekstowe w `/etc`. Usługa zwykle ma własny katalog o nazwie zbliżonej do nazwy pakietu (np. `/etc/ssh`, `/etc/samba`). Ustawienia konkretnego użytkownika leżą w jego katalogu domowym jako pliki ukryte (np. `~/.bashrc`, `~/.ssh/`).

### System

| Zawartość               | Plik                                                                 |
| ----------------------- | -------------------------------------------------------------------- |
| nazwa hosta             | `/etc/hostname`                                                      |
| lokalne nazwy hostów    | `/etc/hosts`                                                         |
| serwery DNS (resolver)  | `/etc/resolv.conf`                                                   |
| konfiguracja sieci      | Ubuntu: `/etc/netplan/*.yaml`, <br>Debian: `/etc/network/interfaces` |
| użytkownicy i hasła     | `/etc/passwd`, `/etc/shadow`                                         |
| grupy                   | `/etc/group`                                                         |
| uprawnienia sudo        | `/etc/sudoers`, `/etc/sudoers.d/`                                    |
| montowanie przy starcie | `/etc/fstab`                                                         |
| repozytoria pakietów    | `/etc/apt/sources.list`, `/etc/apt/sources.list.d/`                  |
| zadania cykliczne       | `/etc/crontab`, `/etc/cron.d/`                                       |

### Usługi

| Usługa                 | Plik/katalog                                                | Notatka |
| ---------------------- | ----------------------------------------------------------- | ------- |
| SSH (serwer)           | `/etc/ssh/sshd_config`                                      |         |
| DHCP (isc-dhcp-server) | `/etc/dhcp/dhcpd.conf`,  <br>`/etc/default/isc-dhcp-server` |         |
| DNS (bind9)            | `/etc/bind/`                                                |         |
| Samba                  | `/etc/samba/smb.conf`                                       |         |
| NFS                    | `/etc/exports`                                              |         |
| Apache                 | `/etc/apache2/` <br>(strony: `/var/www/`)                   |         |

### Konwencje
- Linia zaczynająca się od `#` to komentarz. Pliki domyślne zawierają zakomentowane przykłady - wystarczy usunąć `#` i dostosować wartość.
- Katalog z końcówką `.d` (np. `/etc/sudoers.d/`, `/etc/apt/sources.list.d/`) zawiera dodatkowe pliki dołączane do głównej konfiguracji. Własne zmiany lepiej umieszczać w osobnym pliku w takim katalogu niż edytować plik główny - aktualizacja pakietu go nie nadpisze.
- Opis składni pliku konfiguracyjnego jest w sekcji 5 podręcznika, np. `man 5 sshd_config`.
- Przed edycją warto zrobić kopię pliku (zobacz [[Operacje na plikach]]).

### Szukanie pliku konfiguracyjnego

```bash
dpkg -L openssh-server | grep /etc     # pliki w /etc zainstalowane przez pakiet
ls /etc | grep ssh                     # pliki i katalogi w /etc z „ssh” w nazwie
systemctl status ssh                   # pokazuje m.in. plik jednostki usługi
```

## Logi
---
Logi systemu i usług trafiają do dziennika **systemd** (`journalctl`), a na części systemów również do plików w `/var/log`.

| Zawartość        | Ubuntu Server                                   | Debian (12 i nowsze)                            |
| ---------------- | ----------------------------------------------- | ----------------------------------------------- |
| logi systemowe   | `/var/log/syslog`                               | brak pliku - tylko `journalctl`                 |
| logowania i sudo | `/var/log/auth.log`                             | `journalctl` (np. `journalctl -u ssh`)          |
| logi usługi      | `journalctl -u usługa` lub `/var/log/<usługa>/` | `journalctl -u usługa` lub `/var/log/<usługa>/` |

Debian od wersji 12 domyślnie nie instaluje `rsyslog`, który zapisuje logi do plików tekstowych. Polecenie `journalctl` działa na obu systemach, dlatego warto się nim posługiwać.

## Ubuntu Server a Debian
---
Ubuntu jest oparte na Debianie, więc oba systemy używają tych samych poleceń, menedżera pakietów `apt`, tego samego układu katalogów i przeważnie tych samych nazw pakietów i usług. Różnice dotyczą głównie domyślnej konfiguracji po instalacji:

| Obszar                | Ubuntu Server                                                             | Debian                                                                                                                                                                |
| --------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| konfiguracja sieci    | **netplan** - pliki YAML w `/etc/netplan/`, zastosowanie: `netplan apply` | **ifupdown** - plik `/etc/network/interfaces`, zastosowanie: `systemctl restart networking`                                                                           |
| konto administratora  | konto root zablokowane; pierwszy użytkownik należy do grupy `sudo`        | jeśli przy instalacji podano hasło roota - `sudo` nie jest skonfigurowane i polecenia administracyjne wykonuje się jako root (`su -`); bez hasła roota - jak w Ubuntu |
| logi w plikach        | `/var/log/syslog`, `/var/log/auth.log`                                    | od wersji 12 tylko `journalctl`                                                                                                                                       |
| zapora                | `ufw` zainstalowany (domyślnie wyłączony)                                 | brak `ufw` - trzeba go doinstalować                                                                                                                                   |
| pakiety po instalacji | więcej narzędzi, dodatkowo `snap` i `cloud-init`                          | instalacja minimalna - część narzędzi trzeba doinstalować                                                                                                             |

>[!warning] `su` a `su -` na Debianie 
>Po przełączeniu na roota poleceniem `su` (bez myślnika) zostaje ścieżka wyszukiwania zwykłego użytkownika, bez katalogów `sbin`. Polecenia takie jak `adduser` czy `usermod` kończą się wtedy błędem `command not found`. Należy używać `su -`, które wczytuje pełne środowisko roota.

>[!warning] cloud-init na Ubuntu 
>Na Ubuntu Server plik `/etc/netplan/50-cloud-init.yaml` jest generowany przez `cloud-init`, który może nadpisać ręczne zmiany konfiguracji sieci (a także nazwy hosta) po restarcie. Bezpieczniej utworzyć własny plik, np. `/etc/netplan/01-siec.yaml`, albo wyłączyć zarządzanie siecią przez `cloud-init`, zgodnie z komentarzem na początku tego pliku.

>[!example] Ta sama adresacja statyczna w obu systemach
>Ubuntu - `/etc/netplan/01-siec.yaml` (wcięcia tylko spacjami):
>```yaml
>network:
>  version: 2
>  ethernets:
>    enp0s8:
>      addresses:
>        - 192.168.100.10/24
>      routes:
>        - to: default
>          via: 192.168.100.1
>      nameservers:
>        addresses: [8.8.8.8, 8.8.4.4]
>```
>Debian - `/etc/network/interfaces`:
>```
>auto enp0s8
>iface enp0s8 inet static
>    address 192.168.100.10/24
>    gateway 192.168.100.1
>    dns-nameservers 8.8.8.8 8.8.4.4
>```
>Opcja `dns-nameservers` działa tylko z zainstalowanym pakietem `resolvconf`. Bez niego serwery DNS wpisuje się do `/etc/resolv.conf` jako linie `nameserver 8.8.8.8`.

---
← [[Terminal i powłoka]] | [[Operacje na plikach]] →
