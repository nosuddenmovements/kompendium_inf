---
title: Dyski i partycje
tags:
  - linux
  - level/intermediate
draft: false
---
Zanim dysk będzie można wykorzystać do przechowywania plików, trzeba go podzielić na partycje, utworzyć na nich system plików i zamontować je w drzewie katalogów. Ta notatka opisuje dwa pierwsze kroki oraz sprawdzanie zajętości dysków. Montowanie opisano w [[Montowanie]].

## Pojęcia
---
**Dysk** - urządzenie widoczne w katalogu `/dev`. Nazwa zależy od rodzaju:

| Nazwa           | Rodzaj dysku                                              |
| --------------- | --------------------------------------------------------- |
| `/dev/sda`, `/dev/sdb` | dyski SATA, SAS, USB oraz dyski w VirtualBox        |
| `/dev/nvme0n1`  | dyski NVMe                                                |
| `/dev/vda`      | dyski wirtualne w KVM/Proxmox                             |

**Partycja** - wydzielona część dysku: `/dev/sda1`, `/dev/sda2` (dla NVMe: `/dev/nvme0n1p1`).

**Tablica partycji** - opis podziału dysku zapisany na jego początku:

| Cecha                    | MBR (msdos)                                     | GPT                                  |
| ------------------------ | ----------------------------------------------- | ------------------------------------ |
| maksymalny rozmiar dysku | 2 TB                                            | praktycznie bez ograniczeń           |
| liczba partycji          | 4 podstawowe (lub 3 i rozszerzona z logicznymi) | do 128                               |
| uruchamianie systemu     | BIOS                                            | UEFI                                 |

Dla nowych dysków stosuje się GPT.

**System plików** - sposób zapisu plików na partycji:

| System plików | Zastosowanie                                                  |
| ------------- | ------------------------------------------------------------- |
| `ext4`        | domyślny w Ubuntu i Debianie                                  |
| `xfs`         | duże pliki i duże partycje                                    |
| `vfat` (FAT32) | pendrive'y, partycja rozruchowa UEFI, zgodność z Windowsem   |
| `ntfs`        | dyski z Windowsa                                              |
| `swap`        | przestrzeń wymiany - przedłużenie pamięci RAM na dysku        |

**UUID** - unikalny identyfikator systemu plików. W przeciwieństwie do nazwy `/dev/sdb1` nie zmienia się po przełożeniu dysku do innego gniazda, dlatego używa się go w `/etc/fstab`.

## Sprawdzanie dysków
---

| Polecenie          | Co pokazuje                                                       |
| ------------------ | ----------------------------------------------------------------- |
| `lsblk`            | drzewo dysków i partycji z rozmiarami i punktami montowania       |
| `lsblk -f`         | dodatkowo system plików, etykietę i UUID                          |
| `sudo fdisk -l`    | tablice partycji wszystkich dysków                                |
| `sudo blkid`       | UUID i system plików partycji                                     |
| `df -h`            | zajętość zamontowanych systemów plików                            |
| `du -sh katalog`   | rozmiar katalogu z całą zawartością                               |

```
$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   25G  0 disk
├─sda1   8:1    0    1M  0 part
└─sda2   8:2    0   25G  0 part /
sdb      8:16   0   10G  0 disk
```

Dysk `sdb` nie ma partycji - to nowy, pusty dysk.

```bash
du -sh /var/* 2>/dev/null | sort -h    # które katalogi w /var zajmują najwięcej miejsca
```

## Przygotowanie nowego dysku
---
Kolejne kroki:

1. Rozpoznanie dysku - `lsblk` (nowy dysk nie ma partycji ani punktu montowania).
2. Utworzenie tablicy partycji i partycji - `fdisk`, `cfdisk` lub GParted.
3. Utworzenie systemu plików - `mkfs`.
4. Zamontowanie - `mount` i wpis w `/etc/fstab` (zobacz [[Montowanie]]).

>[!warning] Sprawdź nazwę dysku dwa razy
>Utworzenie tablicy partycji lub systemu plików **usuwa wszystkie dane** na wskazanym dysku lub partycji. Przed każdą operacją upewnij się w `lsblk`, że pracujesz na właściwym urządzeniu - np. `/dev/sdb`, a nie `/dev/sda` z systemem.

>[!tip] Nowy dysk w VirtualBox
>Przy wyłączonej maszynie: *Ustawienia → Pamięć → kontroler SATA → Dodaje dysk twardy → Utwórz*. Po uruchomieniu systemu dysk pojawi się jako `/dev/sdb`.

### fdisk - tryb tekstowy

`fdisk` działa interaktywnie: przyjmuje jednoliterowe polecenia, a zmiany zapisuje na dysk dopiero poleceniem `w`.

```bash
sudo fdisk /dev/sdb
```

| Polecenie | Działanie                                                    |
| --------- | ------------------------------------------------------------ |
| `m`       | pomoc - lista poleceń                                        |
| `p`       | wyświetla bieżącą tablicę partycji                           |
| `g`       | tworzy nową, pustą tablicę GPT                               |
| `o`       | tworzy nową, pustą tablicę MBR                               |
| `n`       | tworzy nową partycję                                         |
| `d`       | usuwa partycję                                               |
| `t`       | zmienia typ partycji (np. na swap)                           |
| `w`       | zapisuje zmiany i kończy                                     |
| `q`       | kończy **bez** zapisywania zmian                             |

>[!example] Jedna partycja na całym dysku
>```
>Command (m for help): g                          ← nowa tablica GPT
>Command (m for help): n                          ← nowa partycja
>Partition number (1-128, default 1): Enter
>First sector (...): Enter                        ← od początku wolnego miejsca
>Last sector, +/-sectors or +/-size{K,M,G,T,P} (...): Enter    ← do końca dysku
>Command (m for help): p                          ← sprawdzenie
>Command (m for help): w                          ← zapis
>```
>Partycję o określonym rozmiarze tworzy się, wpisując przy `Last sector` np. `+5G`.

### cfdisk - menu w terminalu

`cfdisk` robi to samo co `fdisk`, ale przez menu obsługiwane strzałkami - wygodniejsze na początku.

```bash
sudo cfdisk /dev/sdb
```

Dla pustego dysku program pyta o rodzaj tablicy (`gpt`). Następnie: zaznacz *Free space* → *New* → rozmiar → *Write* (potwierdź, wpisując `yes`) → *Quit*.

### GParted - narzędzie graficzne

GParted działa w środowisku graficznym - na systemie z pulpitem lub po uruchomieniu komputera z płyty lub pendrive'a *live*.

```bash
sudo apt install gparted
```

1. W prawym górnym rogu wybierz dysk, np. `/dev/sdb`.
2. Dla pustego dysku: *Urządzenie → Utwórz tablicę partycji* → `gpt`.
3. Kliknij nieprzydzielone miejsce prawym przyciskiem → *Nowa* → podaj rozmiar i system plików (np. `ext4`).
4. Zatwierdź wszystkie operacje zielonym przyciskiem *Zastosuj*.

GParted od razu tworzy system plików, więc krok z `mkfs` nie jest potrzebny. Partycji zamontowanych (w tym systemowej) nie można zmieniać - opcje są wtedy wyszarzone, a partycję trzeba odmontować lub uruchomić GParted z nośnika *live*.

### Utworzenie systemu plików

```bash
sudo mkfs.ext4 /dev/sdb1                 # ext4
sudo mkfs.ext4 -L dane /dev/sdb1         # ext4 z etykietą „dane”
sudo mkfs.xfs /dev/sdb1                  # xfs
sudo mkfs.vfat -F 32 /dev/sdb1           # FAT32
```

`mkfs` tworzy system plików na **partycji** (`/dev/sdb1`), a nie na całym dysku (`/dev/sdb`). Wynik sprawdza się poleceniem `lsblk -f`.

### Przestrzeń wymiany (swap)

```bash
sudo mkswap /dev/sdb2         # przygotowanie partycji jako swap
sudo swapon /dev/sdb2         # włączenie
swapon --show                 # aktywne przestrzenie wymiany
free -h                       # pamięć RAM i swap
```

## LVM w Ubuntu Server
---
Instalator Ubuntu Server domyślnie umieszcza system w **LVM** (*Logical Volume Manager*) - warstwie, która pozwala łączyć dyski i zmieniać rozmiar woluminów bez ponownego partycjonowania. W `lsblk` widać to jako `ubuntu--vg-ubuntu--lv`.

>[!info] Ubuntu używa tylko części dysku
>Instalator może przydzielić woluminowi systemowemu tylko część miejsca w grupie LVM - `df -h` pokazuje wtedy mniej, niż ma dysk. Ilość nieprzydzielonego miejsca pokazuje `sudo vgs` (kolumna `VFree`). Wolne miejsce przydziela się poleceniem:
>```bash
>sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
>```
>`-l +100%FREE` dodaje całe wolne miejsce, a `-r` od razu powiększa system plików.

## Typowe błędy
---

| Komunikat / sytuacja                                           | Przyczyna i rozwiązanie                                                                                   |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| nowa partycja nie pojawia się w `lsblk`                        | System nie wczytał nowej tablicy partycji. Wykonaj `sudo partprobe /dev/sdb` lub uruchom system ponownie. |
| `/dev/sdb1 contains a ext4 file system` przy `mkfs`            | Na partycji jest już system plików. `mkfs` pyta, czy go nadpisać - sprawdź, czy to właściwa partycja.     |
| `/dev/sdb1 is mounted; will not make a filesystem here!`       | Partycja jest zamontowana. Odmontuj ją (`umount`) przed `mkfs`.                                           |
| `No space left on device`, choć `df -h` pokazuje wolne miejsce | Skończyły się i-węzły (miejsca na pliki) - sprawdź `df -i`. Zwykle oznacza bardzo wiele małych plików.    |
| `df -h` w Ubuntu pokazuje tylko część dysku                    | Nieprzydzielone miejsce w LVM (zobacz wyżej).                                                             |
| opcje w GParted są wyszarzone                                  | Partycja jest zamontowana lub używana jako swap.                                                          |

---
← [[Usługi i systemd]] | [[Montowanie]] →