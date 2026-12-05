---
title: Serwer NFS
aliases:
  - nfs-kernel-server
tags:
  - linux
  - level/beginner
draft: false
---
NFS (*Network File System*) to protokół udostępniania katalogów przez sieć. Udostępniony katalog montuje się na kliencie jak lokalny dysk i pracuje się na nim zwykłymi poleceniami. NFS jest standardem w systemach Linux i Unix (do udostępniania plików komputerom z Windowsem służy [[Serwer Samba|Samba]]). Serwer w Ubuntu i Debianie to pakiet `nfs-kernel-server`, który nasłuchuje na porcie **2049/TCP**.
 
| Serwer    | Adres IP       | Rola                                      |
| --------- | -------------- | ----------------------------------------- |
| alpha     | 192.168.100.1  | serwer NFS - udostępnia `/srv/nfs/share`  |
| beta      | 192.168.100.10 | klient - montuje udział w `/mnt/nfs`      |
 
## Jak NFS rozpoznaje użytkowników
---
>[!attention] Użytkownicy są rozpoznawani po numerach UID
>NFS nie przesyła nazw użytkowników ani haseł - serwer ufa numerowi UID (i GID), który podaje klient. Użytkownik z UID 1000 na kliencie ma na serwerze uprawnienia użytkownika z UID 1000, nawet jeśli to zupełnie inne konto. Numer UID wyświetla polecenie `id`.
>
>Wyjątkiem jest root: domyślnie (`root_squash`) root z klienta jest na serwerze zamieniany na użytkownika `nobody`, aby nie mógł zarządzać plikami serwera.
 
Dlatego dostęp do udziału ogranicza się do zaufanych adresów IP, a uprawnienia katalogu ustawia z myślą o tym, jako kto klient będzie zapisywał pliki.
 
## Serwer
---
### 1. Instalacja
 
```bash
sudo apt update
sudo apt install nfs-kernel-server
systemctl status nfs-kernel-server
```
 
Stan `active (exited)` jest prawidłowy - serwer NFS działa w jądrze systemu, a usługa systemd tylko go uruchamia i kończy pracę.
 
### 2. Katalog do udostępnienia
 
```bash
sudo mkdir -p /srv/nfs/share
sudo chown nobody:nogroup /srv/nfs/share
sudo chmod 777 /srv/nfs/share
```
 
Właściciel `nobody:nogroup` i uprawnienia `777` pozwalają zapisywać każdemu klientowi, także rootowi zamienionemu na `nobody`. To ustawienie wygodne na lab - w praktyce uprawnienia ustawia się dla konkretnych użytkowników (o tych samych UID na serwerze i kliencie). Katalog `/srv` jest przeznaczony na dane udostępniane przez usługi (zobacz [[System plików]]).
 
### 3. Plik `/etc/exports`
 
Każda linia opisuje jeden udostępniany katalog i klientów, którzy mają do niego dostęp:
 
```
/ścieżka/katalogu   klient(opcje)   [kolejny_klient(opcje)]
```
 
```bash
sudo nano /etc/exports
```
 
```
/srv/nfs/share   192.168.100.0/24(rw,sync,no_subtree_check)
```
 
Klientem może być pojedynczy adres (`192.168.100.10`), sieć (`192.168.100.0/24`) lub nazwa hosta. Między adresem a nawiasem z opcjami **nie może być spacji** - zapis `192.168.100.10 (rw)` oznacza dostęp tylko do odczytu dla tego adresu i dostęp do zapisu dla wszystkich pozostałych.
 
| Opcja              | Znaczenie                                                                     |
| ------------------ | ----------------------------------------------------------------------------- |
| `rw` / `ro`        | odczyt i zapis / tylko odczyt (domyślnie `ro`)                                |
| `sync`             | serwer potwierdza zapis dopiero po zapisaniu danych na dysk (domyślne, bezpieczne) |
| `async`            | serwer potwierdza zapis od razu - szybciej, ale przy awarii serwera dane mogą zostać utracone |
| `no_subtree_check` | wyłącza sprawdzanie, czy plik leży w udostępnianym podkatalogu - zalecane, zapobiega części błędów |
| `root_squash`      | root z klienta jest zamieniany na `nobody` (domyślne)                         |
| `no_root_squash`   | root z klienta ma prawa roota na serwerze - niebezpieczne                     |
| `all_squash`       | wszyscy użytkownicy klienta są zamieniani na `nobody`                         |
 
### 4. Zastosowanie zmian
 
```bash
sudo exportfs -ra       # ponownie wczytuje /etc/exports
sudo exportfs -v        # aktualnie udostępniane katalogi z opcjami
```
 
`exportfs -ra` wykonuje się po każdej zmianie w `/etc/exports` - restart usługi nie jest potrzebny.
 
## Klient
---
### 1. Instalacja
 
```bash
sudo apt update
sudo apt install nfs-common
showmount -e 192.168.100.1      # lista udziałów udostępnianych przez serwer
```
 
### 2. Montowanie ręczne
 
```bash
sudo mkdir -p /mnt/nfs
sudo mount -t nfs 192.168.100.1:/srv/nfs/share /mnt/nfs
```
 
Sprawdzenie:
 
```bash
df -h | grep nfs                 # zamontowany udział i wolne miejsce
touch /mnt/nfs/test.txt          # próba zapisu
```
 
Po stronie serwera plik pojawi się w `/srv/nfs/share`. Odmontowanie: `sudo umount /mnt/nfs` (nie może się udać, gdy bieżący katalog terminala jest wewnątrz udziału - błąd `target is busy`).
 
Montowanie ręczne znika po restarcie klienta.
 
### 3. Montowanie przy starcie - `/etc/fstab`
 
```bash
sudo nano /etc/fstab
```
 
```
192.168.100.1:/srv/nfs/share   /mnt/nfs   nfs   defaults,_netdev,nofail   0   0
```
 
| Pole / opcja      | Znaczenie                                                                  |
| ----------------- | -------------------------------------------------------------------------- |
| pierwsze pole     | serwer i udostępniany katalog                                              |
| drugie pole       | lokalny punkt montowania                                                   |
| `nfs`             | typ systemu plików                                                         |
| `_netdev`         | montowanie dopiero po uruchomieniu sieci                                   |
| `nofail`          | system uruchomi się normalnie, nawet gdy serwer NFS jest niedostępny       |
 
```bash
sudo mount -a       # montuje wszystko z /etc/fstab - test wpisu bez restartu
```
 
>[!warning] Sprawdzaj `fstab` przed restartem
>Błąd w `/etc/fstab` może zatrzymać uruchamianie systemu. Po każdej zmianie wykonaj `sudo mount -a` - jeśli nie wyświetli błędów, wpis jest poprawny. Więcej w [[Montowanie]].
 
>[!info] Opcje `hard` i `soft`
>Domyślnie udział jest montowany jako `hard`: gdy serwer przestanie odpowiadać, operacje na plikach czekają, aż wróci. Opcja `soft` przerywa je po kilku próbach i zwraca błąd - terminal się nie zawiesza, ale przerwany zapis może uszkodzić plik. Przy udziałach z zapisem zalecane jest domyślne `hard`.
 
## Typowe błędy
---
 
| Komunikat / sytuacja                                     | Przyczyna i rozwiązanie                                                     |
| -------------------------------------------------------- | --------------------------------------------------------------------------- |
| `bad option; ... you might need a /sbin/mount.<type> helper program` | Na kliencie brak pakietu `nfs-common`.                          |
| `access denied by server while mounting`                 | Adres klienta nie jest wpisany w `/etc/exports` albo nie wykonano `exportfs -ra`. |
| `Permission denied` przy zapisie                         | Udział jest `ro`, root został zamieniony na `nobody` albo użytkownik o danym UID nie ma prawa zapisu do katalogu na serwerze. |
| `mount` lub `ls` zawiesza się                            | Serwer nieosiągalny (sieć, zapora - port 2049). Przy montowaniu `hard` operacja czeka na serwer. |
| `Stale file handle`                                      | Udostępniany katalog na serwerze został zmieniony lub usunięty po zamontowaniu. Odmontuj i zamontuj ponownie. |
| system nie uruchamia się po zmianie `fstab`              | Błędny wpis lub niedostępny serwer bez opcji `nofail`. Popraw `/etc/fstab` w trybie awaryjnym. |
 
## Zobacz też
---
- [[Montowanie]] - `mount`, `umount` i `/etc/fstab`
- [[Użytkownicy i grupy]] - numery UID i GID
- [[Serwer Samba]] - udostępnianie plików dla Windows
