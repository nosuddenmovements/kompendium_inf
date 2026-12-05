---
title: Zarządzanie pakietami
tags:
  - linux
  - level/beginner
draft: false
---
Oprogramowanie w Ubuntu i Debianie instaluje się z **repozytoriów** za pomocą menedżera pakietów `apt`. Sam pobiera on programy, instaluje je i aktualizuje, a także dba o to, by zainstalowane zostały wszystkie potrzebne do ich działania składniki.

## Pojęcia
---
**Pakiet** - archiwum `.deb` zawierające program, jego pliki konfiguracyjne i informacje o tym, czego potrzebuje do działania.

**Repozytorium** - serwer z pakietami, utrzymywany przez twórców dystrybucji. Lista repozytoriów, z których korzysta system, jest zapisana w `/etc/apt/`.

**Zależności** - inne pakiety wymagane przez instalowany program. `apt` instaluje je automatycznie.

**`apt` i `dpkg`** - `dpkg` instaluje pojedyncze pliki `.deb` i prowadzi spis zainstalowanych pakietów. `apt` działa na nim: pobiera pakiety z repozytoriów i rozwiązuje zależności. Na co dzień używa się `apt`.

## Polecenia `apt`
---
Polecenia zmieniające system wymagają `sudo`.

| Polecenie                      | Co robi                                                                   |
| ------------------------------ | ------------------------------------------------------------------------- |
| `apt update`                   | pobiera aktualną listę pakietów z repozytoriów (niczego nie instaluje)    |
| `apt upgrade`                  | aktualizuje zainstalowane pakiety do nowszych wersji                      |
| `apt full-upgrade`             | jak `upgrade`, ale może też usuwać lub dodawać pakiety, jeśli wymaga tego aktualizacja |
| `apt install pakiet`           | instaluje pakiet wraz z zależnościami                                     |
| `apt remove pakiet`            | usuwa pakiet, ale zostawia jego pliki konfiguracyjne                      |
| `apt purge pakiet`             | usuwa pakiet razem z plikami konfiguracyjnymi                             |
| `apt autoremove`               | usuwa zależności, które nie są już potrzebne                              |
| `apt search słowo`             | szuka pakietów po nazwie i opisie                                         |
| `apt show pakiet`              | wyświetla opis pakietu, wersję i zależności                               |
| `apt list --installed`         | lista zainstalowanych pakietów                                            |

```bash
sudo apt update && sudo apt upgrade -y    # aktualizacja systemu
sudo apt install isc-dhcp-server          # instalacja serwera DHCP
sudo apt install samba smbclient          # kilka pakietów naraz
sudo apt purge apache2                    # całkowite usunięcie, z konfiguracją
```

Opcja `-y` automatycznie potwierdza pytanie `Do you want to continue? [Y/n]`. Operator `&&` uruchamia drugie polecenie tylko wtedy, gdy pierwsze zakończyło się sukcesem.

>[!attention] `update` przed `install` 
>`apt update` nie aktualizuje programów - odświeża jedynie listę dostępnych pakietów. Bez niej `apt` może nie znaleźć pakietu lub próbować pobrać nieaktualną wersję. Na świeżo zainstalowanym systemie zawsze zaczyna się od `sudo apt update`.

>[!tip] `remove` czy `purge` 
>Jeśli usługa przestała działać przez błędy w konfiguracji, `purge` i ponowna instalacja przywracają domyślne pliki konfiguracyjne. Samo `remove` zostawia w `/etc` zmienione pliki, które po ponownej instalacji zostaną użyte.

## Informacje o zainstalowanych pakietach
---

| Polecenie                | Co robi                                                       |
| ------------------------ | ------------------------------------------------------------- |
| `dpkg -l \| grep nazwa`  | sprawdza, czy pakiet jest zainstalowany (status `ii`)         |
| `dpkg -L pakiet`         | lista plików zainstalowanych przez pakiet                     |
| `dpkg -S /ścieżka/plik`  | pokazuje, z którego pakietu pochodzi plik                     |
| `apt policy pakiet`      | wersja zainstalowana i dostępna w repozytorium                |

```bash
dpkg -L isc-dhcp-server | grep /etc    # gdzie są pliki konfiguracyjne usługi
dpkg -S /usr/sbin/sshd                 # z jakiego pakietu jest sshd (openssh-server)
```

## Usługi po instalacji
---
W Ubuntu i Debianie usługa serwerowa (np. `ssh`, `apache2`, `samba`) zwykle **uruchamia się sama** zaraz po instalacji i włącza się przy starcie systemu. Stan sprawdza się poleceniem `systemctl status usługa` (zobacz [[Usługi i systemd]]).

>[!info] isc-dhcp-server po instalacji 
>Serwer DHCP od razu po instalacji zgłasza błąd (`failed`). To normalne - nie ma jeszcze wskazanego interfejsu ani skonfigurowanej podsieci. Usługa zacznie działać po konfiguracji (zobacz [[isc-dhcp-server]]).

## Repozyteria
---

| System        | Plik z listą repozytoriów                                                  |
| ------------- | -------------------------------------------------------------------------- |
| Ubuntu (24.04 i nowsze) | `/etc/apt/sources.list.d/ubuntu.sources`                         |
| Debian        | `/etc/apt/sources.list` (w nowszych wersjach także pliki `.sources` w `/etc/apt/sources.list.d/`) |
Repozytoria dzielą się na komponenty. Część pakietów jest dostępna dopiero po ich włączeniu:

| Ubuntu       | Debian              | Zawartość                                         |
| ------------ | ------------------- | ------------------------------------------------- |
| `main`       | `main`              | oprogramowanie wolne, oficjalnie wspierane        |
| `universe`   | `contrib`           | oprogramowanie utrzymywane przez społeczność (Ubuntu) / wolne, ale zależne od niewolnego (Debian) |
| `restricted`, `multiverse` | `non-free`, `non-free-firmware` | sterowniki i oprogramowanie niewolne |
Po każdej zmianie listy repozytoriów trzeba wykonać `sudo apt update`.

>[!warning] Debian zainstalowany z płyty lub obrazu ISO 
>Po instalacji z nośnika w pliku `/etc/apt/sources.list` może zostać linia zaczynająca się od `deb cdrom:`. `apt` prosi wtedy o włożenie płyty (`Media change: please insert the disc`). Należy zakomentować tę linię znakiem `#` i wykonać `sudo apt update`.

## Typowe błędy
---

| Komunikat / sytuacja                                          | Przyczyna i rozwiązanie                                                     |
| ------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `E: Unable to locate package`                                 | Literówka w nazwie, brak `apt update` albo pakiet jest w niewłączonym komponencie repozytorium. Sprawdź nazwę przez `apt search`. |
| `E: Could not open lock file ... Are you root?`               | Polecenie uruchomione bez `sudo`.                                           |
| `E: Could not get lock /var/lib/dpkg/lock-frontend`           | Działa inny proces `apt` - na Ubuntu często automatyczne aktualizacje zaraz po starcie systemu. Poczekaj kilka minut. Nie usuwaj plików blokady ręcznie. |
| `E: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a'` | Przerwana wcześniejsza instalacja. Wykonaj podane polecenie, a potem ponów instalację. |
| `Media change: please insert the disc`                        | Linia `deb cdrom:` w liście repozytoriów (zobacz wyżej).                    |
| `Temporary failure resolving ...`                             | Brak dostępu do Internetu lub DNS. Sprawdź konfigurację sieci (`ping 8.8.8.8`, `ping debian.org`). |
 
---
← [[Wyszukiwanie i potoki]] | [[Użytkownicy i grupy]] →
