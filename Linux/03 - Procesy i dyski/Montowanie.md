---
title: Montowanie
tags:
  - linux
  - level/intermediate
draft: false
---
W Linuksie nie ma liter dysków - każdą partycję, pendrive czy udział sieciowy dołącza się do drzewa katalogów w wybranym miejscu. Tę operację nazywa się **montowaniem**, a katalog, w którym pojawia się zawartość - **punktem montowania**. Przygotowanie partycji opisano w [[Dyski i partycje]].

## Pojęcia
---
**Punkt montowania** - zwykły, najlepiej pusty katalog. Po zamontowaniu zawiera pliki z zamontowanego systemu plików. Typowe miejsca: `/mnt` (montowanie ręczne, tymczasowe), `/media` (nośniki wymienne), `/srv` (dane udostępniane przez usługi).

>[!info] Zawartość punktu montowania
>Pliki, które przed montowaniem były w katalogu, zostają **przykryte** zawartością zamontowanego systemu plików - nie są usunięte i pojawią się ponownie po odmontowaniu.

## Montowanie ręczne
---

| Polecenie                                  | Działanie                                                 |
| ------------------------------------------ | --------------------------------------------------------- |
| `findmnt`                                  | drzewo zamontowanych systemów plików                      |
| `df -h`                                    | zamontowane systemy plików i ich zajętość                 |
| `sudo mount /dev/sdb1 /srv/dane`           | montuje partycję w katalogu                               |
| `sudo mount -t vfat /dev/sdc1 /mnt/usb`    | montuje z podaniem typu systemu plików (zwykle rozpoznawany automatycznie) |
| `sudo mount -o ro /dev/sdb1 /srv/dane`     | montuje z opcjami - tu tylko do odczytu                   |
| `sudo mount -o remount,rw /`               | zmienia opcje już zamontowanego systemu plików            |
| `sudo umount /srv/dane`                    | odmontowuje (można podać katalog lub urządzenie)          |

Zamontowanie poleceniem `mount` działa do odmontowania lub restartu systemu. Montowanie przy starcie konfiguruje się w `/etc/fstab`.

### Opcje montowania

| Opcja       | Działanie                                                                     |
| ----------- | ----------------------------------------------------------------------------- |
| `defaults`  | zestaw domyślny: m.in. odczyt i zapis, montowanie przy starcie                |
| `ro` / `rw` | tylko odczyt / odczyt i zapis                                                 |
| `noexec`    | blokuje uruchamianie programów z tego systemu plików                          |
| `nosuid`    | ignoruje bity SUID i SGID (zobacz [[Uprawnienia specjalne]])                  |
| `noatime`   | nie zapisuje czasu ostatniego odczytu plików - mniej zapisów na dysk          |
| `nofail`    | brak urządzenia przy starcie nie zatrzymuje uruchamiania systemu              |
| `_netdev`   | montowanie dopiero po uruchomieniu sieci - dla udziałów sieciowych            |
| `uid=1000,gid=1000` | właściciel plików na systemach bez uprawnień Linuksa (FAT, NTFS)      |

Kilka opcji podaje się po przecinku, bez spacji: `-o ro,noexec,nosuid`.

## Montowanie przy starcie - `/etc/fstab`
---
Każda linia `/etc/fstab` opisuje jeden system plików montowany przy starcie systemu:

```
UUID=3f2a1c9e-8b4d-4e2a-9f1b-6c7d8e9f0a1b   /srv/dane   ext4   defaults,nofail   0   2
```

| Pole | Przykład                 | Znaczenie                                                                    |
| ---- | ------------------------ | ---------------------------------------------------------------------------- |
| 1    | `UUID=3f2a...`           | co montować - UUID, etykieta (`LABEL=dane`), urządzenie lub udział sieciowy  |
| 2    | `/srv/dane`              | punkt montowania                                                             |
| 3    | `ext4`                   | typ systemu plików                                                           |
| 4    | `defaults,nofail`        | opcje montowania                                                             |
| 5    | `0`                      | kopia przez program `dump` - przestarzałe, zawsze `0`                        |
| 6    | `2`                      | kolejność sprawdzania przy starcie: `1` - system główny `/`, `2` - pozostałe, `0` - bez sprawdzania |

UUID partycji wyświetla `lsblk -f` lub `sudo blkid`. Lepiej używać UUID niż nazwy `/dev/sdb1`, która może się zmienić po podłączeniu innego dysku.

```bash
sudo findmnt --verify          # sprawdza poprawność /etc/fstab
sudo systemctl daemon-reload   # systemd wczytuje zmieniony plik
sudo mount -a                  # montuje wszystko z /etc/fstab, co nie jest jeszcze zamontowane
```

>[!warning] Błąd w `/etc/fstab` może zablokować start systemu
>Jeśli przy starcie nie uda się zamontować systemu plików z `/etc/fstab` (literówka, nieistniejący UUID, odłączony dysk), system uruchomi się w **trybie awaryjnym** (*emergency mode*). Zapobiegają temu:
>- test `sudo mount -a` po każdej zmianie - brak komunikatów oznacza poprawny wpis,
>- opcja `nofail` dla dysków dodatkowych i udziałów sieciowych.

>[!example]- Naprawa w trybie awaryjnym
>Po podaniu hasła roota (na Ubuntu zablokowanego konta root - przez uruchomienie z opcją *recovery mode* w menu GRUB):
>```bash
>mount -o remount,rw /     # system główny może być zamontowany tylko do odczytu
>nano /etc/fstab           # poprawienie lub zakomentowanie (#) błędnej linii
>reboot
>```

## Udziały sieciowe
---

| Rodzaj                     | Pakiet na kliencie | Montowanie ręczne                                                     |
| -------------------------- | ------------------ | --------------------------------------------------------------------- |
| NFS ([[Serwer NFS]])       | `nfs-common`       | `sudo mount -t nfs 192.168.100.1:/srv/nfs/share /mnt/nfs`             |
| Samba ([[Serwer Samba]])   | `cifs-utils`       | `sudo mount -t cifs //192.168.100.1/public /mnt/samba -o username=student1` |

Wpisy w `/etc/fstab`:

```
192.168.100.1:/srv/nfs/share   /mnt/nfs     nfs    defaults,_netdev,nofail                                0  0
//192.168.100.1/students       /mnt/samba   cifs   credentials=/root/.smbcred,uid=1000,_netdev,nofail     0  0
```

Dla Samby login i hasło zapisuje się w osobnym pliku, aby nie trzymać hasła w `/etc/fstab`, który może czytać każdy:

```bash
sudo nano /root/.smbcred
```
```
username=student1
password=haslo
```
```bash
sudo chmod 600 /root/.smbcred
```

## Inne przypadki
---
```bash
lsblk                                        # pendrive pojawia się np. jako sdc z partycją sdc1
sudo mount /dev/sdc1 /mnt/usb                # montowanie pendrive'a
sudo mount -o loop obraz.iso /mnt/iso        # montowanie obrazu płyty ISO (tylko do odczytu)
```

Na serwerze bez środowiska graficznego pendrive'y nie są montowane automatycznie.

## Przykład krok po kroku
---
Zamontowanie partycji `/dev/sdb1` z systemem plików ext4 (przygotowanej w [[Dyski i partycje]]) w katalogu `/srv/dane` na stałe:

```bash
sudo mkdir -p /srv/dane                       # 1. punkt montowania
sudo mount /dev/sdb1 /srv/dane                # 2. montowanie ręczne - test
df -h /srv/dane                               # 3. sprawdzenie rozmiaru
sudo blkid /dev/sdb1                          # 4. odczytanie UUID
sudo nano /etc/fstab                          # 5. dopisanie linii: UUID=...  /srv/dane  ext4  defaults,nofail  0  2
sudo umount /srv/dane                         # 6. odmontowanie
sudo systemctl daemon-reload
sudo mount -a                                 # 7. montowanie z /etc/fstab - brak błędów = poprawny wpis
findmnt /srv/dane                             # 8. sprawdzenie
sudo chown student1:students /srv/dane        # 9. właściciel - nowy system plików należy do roota
```

## Typowe błędy
---

| Komunikat / sytuacja                                      | Przyczyna i rozwiązanie                                                    |
| --------------------------------------------------------- | -------------------------------------------------------------------------- |
| `mount point /srv/dane does not exist`                    | Brak katalogu. Utwórz go: `sudo mkdir -p /srv/dane`.                       |
| `wrong fs type, bad option, bad superblock on /dev/sdb1`  | Na partycji nie ma systemu plików (brak `mkfs`), podano zły typ albo brakuje pakietu (`nfs-common`, `cifs-utils`). |
| `umount: /srv/dane: target is busy`                       | Ktoś używa systemu plików, np. terminal jest w tym katalogu. Wyjdź z niego (`cd ~`); procesy używające katalogu pokaże `sudo fuser -vm /srv/dane`. |
| `mount: (hint) your fstab has been modified, but systemd still uses the old version` | Wykonaj `sudo systemctl daemon-reload`.                       |
| system uruchamia się w trybie awaryjnym                   | Błędny wpis w `/etc/fstab` - zobacz naprawę w trybie awaryjnym wyżej.      |
| `Permission denied` przy zapisie na nowo zamontowanej partycji | Główny katalog nowego systemu plików należy do roota. Zmień właściciela przez `chown`. |
| pliki z katalogu zniknęły po zamontowaniu                 | Są przykryte zamontowanym systemem plików - wrócą po `umount`.             |

---
← [[Dyski i partycje]] | [[Logi i harmonogram]] →