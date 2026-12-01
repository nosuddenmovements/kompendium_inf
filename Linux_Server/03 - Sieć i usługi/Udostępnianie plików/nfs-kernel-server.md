# Wstęp
---
**Network File System (NFS)** to protokół pozwalający udostępniać katalogi i pliki przez sieć tak, jakby były lokalne. Działa tylko na systemach uniksowych (linuxy).
# Instalacja 
---
Ubuntu oraz Debian korzystają z pakietu `nfs-kernel-server` dla serwera NFS.
```bash
sudo apt update
sudo apt install nfs-kernel-server -y
```
Po instalacji uruchom i włącz usługę serwera NFS, aby działała podczas uruchamiania systemu:
```bash
sudo systemctl start nfs-kernel-server
sudo systemctl enable nfs-kernel-server
```
Sprawdź czy usługa działa poprawnie:
```bash
sudo systemctl status nfs-kernel-server
```
Powinno się wyświetlić `active (exited)` lub `active (running)` jako stan usługi.
# Kluczowe pliki konfiguracyjne
---

| Plik                             | Przeznaczenie                              |
| -------------------------------- | ------------------------------------------ |
| `/etc/exports`                   | Udostępniane katalogi i klienci            |
| `/etc/nfs.conf`                  | Ustawienia globalne (porty, wersje, wątki) |
| `/etc/nfs.conf.d/*.conf`         | Lokalne nadpisania                         |
| `/etc/idmapd.conf`               | Mapowanie nazw                             |
| `/etc/default/nfs-kernel-server` | Starsze ustawienia (legacy)                |
# Konfiguracja serwera
---
## Utworzenie katalogu
Najpierw stwórz katalog na serwerze, który chcesz udostępnić innym klientom:
```bash
sudo mkdir -p /mnt/nfs_share
```
Ustaw uprawnienia (w zależności od potrzeb) tak aby użytkownik klientami miał prawa do odczytu i zapisu (`read/write`):
```bash
sudo chown -R nobody:nogroup /mnt/nfs_share
	# To polecenie gwarantuje, że klienci będą mogli zapisywać katalog współdzielony NFS.
sudo chmod 777 /mnt/nfs_share
	# Read/write/execute for all 
```
W pliku `/etc/exports` są przechowywane informacje o udostępnianych katalogach przez serwer NFS.

Składnia:
```bash
/eksportowany/katalog  [ipv4]/[maska jeśli sieć]([opcje])
```
## Ustawienia udostępniania
### Główne opcje
- `fsid=[numer]`: definiuje unikalny identyfikator systemu plików (filesystem ID) dla eksportu NFS.
- `rw`: dostęp do odczytu/zapisu (domyślnie tylko do odczytu).
- `ro`: dostęp tylko do odczytu .
- `no_root_squash`: zezwól użytkownikowi root na kliencie na działanie jako root na serwerze (niezabezpieczone).
- `no_subtree_check`: wyłącz sprawdzanie poddrzew (przyspiesza dostęp; używaj, jeśli udostępniasz cały system plików).
- `root_squash`: przypisz katalog główny na kliencie do `nobody`/`nogroup` na serwerze (ustawienie domyślne, bezpieczne).
- `async`: potwierdź zapis przed synchronizacją z dyskiem (szybsze, ale istnieje ryzyko utraty danych w przypadku awarii).
- `sync`: zapisz zmiany na dysku przed potwierdzeniem (wolniejsze, ale bezpieczniejsze).

>[!example]- Przykład
>```bash
>/mnt/nfs_share  192.168.1.20(rw,sync,no_subtree_check,fsid=0)
>```
>	Wyjdź i zapisz (Ctrl+O, Enter, Ctrl+X w nano)

## Eksportowanie udostępnianego katalogu

Zastosuj zmiany w `/etc/exports` przy użyciu `exportfs`:

```bash
sudo exportfs -a
	# Eksportuje wszystkie katalogi w /etc/exports
```

Zweryfikuj eksportowanie:

```bash
sudo exportfs -v # Wyświetla szczegółowe dane wyjściowe
```

Wyświetl listę współdzielonych katalogów na serwerze Ubuntu.

```bash
sudo showmount -e localhost
```

# Konfiguracja klienta
---
## Instalacja

Na komputerze klienta zainstaluj pakiety umożliwiające montowanie udziałów NFS:
```bash
sudo apt update
sudo apt install nfs-common -y
```

## Podłączanie udziałów NFS

Stwórz lokalnie katalog który będzie miejscem do którego zostaną zamontowane udostępnione zasoby.
```bash
sudo mkdir -p /mnt/nfs_client
```
Zamontuj udział z prawem do odczytu i zapisu `rw` z opcją montowania `soft`:
```bash
sudo mount -o rw,soft 192.168.1.10:/mnt/nfs_share /mnt/nfs_client
```
>[!info] 
>`soft` - montowanie standardowe, gdy montowanie kończy się gdy serwer nie odpowiada
>`hard` - montowanie "na siłę", proces wykonywany do skutku nawet jeśli system nie odpowiada

Sprawdź, czy udział jest zamontowany:
```bash
mount | grep nfs
	# Powinien wyświetlać montowanie NFS
df -h
	# Sprawdź wykorzystanie dysku (w tym udział NFS)
```
Utworzyć plik w udostępnianych zasobach z perspektywy klienta, aby sprawdzić czy masz dostęp:
```bash
sudo touch /mnt/nfs_client/test_file.txt
```
Z perspektywy serwera sprawdź czy plik został utworzony:
```bash
ls /mnt/nfs_share
	# Powinno pokazać test_file.txt
```
## Utrwalenie podłączonych udziałów 

Ręcznie podłączone udziały są chwilowe (mogą zostać utracone po ponownym uruchomieniu). Aby to utrwalić edytuj plik `/etc/fstab` na kliencie.
```bash
sudo nano /etc/fstab
```
Dodaj linie dla montowania NFS.

Składnia:
```bash
[ip_serwera]:/[eksportowany_katalog] [lokalny_punkt_montarzu] nfs  defaults  0  0
```

>[! example] Przykład 
>```bash
>192.168.1.100:/mnt/nfs_share  /mnt/nfs_client  nfs  defaults  0  0
>```

Sprawdź utworzony wpis w Fstab. Zastosuj zmiany bez ponownego uruchomienia:
```bash
sudo mount -a
```
Jeśli nie pojawią się żadne błędy, montowanie będzie trwało po ponownym uruchomieniu komputera.