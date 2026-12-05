---
title: Serwer Samba
aliases:
  - samba
tags:
  - linux
  - samb
  - level/intermediate
draft: false
---
Samba to serwer plików zgodny z udostępnianiem folderów w Windowsie (protokół SMB). Pozwala udostępniać katalogi z Linuksa jako udziały sieciowe, które otwiera się w Eksploratorze plików Windows lub menedżerze plików Linuksa. Usługa serwera to `smbd`, a domyślne porty to **445/TCP** (oraz starszy 139/TCP).
 
## Instalacja
---
```bash
sudo apt update
sudo apt install samba
systemctl status smbd
```
 
Usługa uruchamia się sama po instalacji. Konfiguracja znajduje się w `/etc/samba/smb.conf`.
 
## Jak działa dostęp do udziału
---
>[!attention] Dwa poziomy uprawnień
>Aby użytkownik mógł odczytać lub zapisać plik w udziale, zgodzić się muszą **dwa** mechanizmy:
>1. konfiguracja Samby w `smb.conf` - kto może połączyć się z udziałem i czy może zapisywać,
>2. uprawnienia Linuksa do katalogu (`chmod`, `chown`) - Samba wykonuje operacje na plikach jako zalogowany użytkownik Linuksa.
>
>`read only = no` w `smb.conf` nie pozwoli na zapis, jeśli użytkownik nie ma prawa zapisu do katalogu w Linuksie - i odwrotnie.
 
**Użytkownicy Samby** to zwykłe konta Linuksa, którym dodatkowo nadano hasło Samby poleceniem `smbpasswd -a`. Hasło Samby jest niezależne od hasła do logowania w systemie.
 
**Dostęp gościa** (*guest*) to połączenie bez logowania. Samba wykonuje wtedy operacje jako użytkownik `nobody`.
 
## Opcje udziału
---
Każdy udział to sekcja w `smb.conf` zaczynająca się nazwą w nawiasach kwadratowych:
 
```ini
[nazwa_udzialu]
    path = /srv/samba/katalog
    read only = no
```
 
Wymagane są tylko nazwa i `path`. Najważniejsze pozostałe opcje:
 
| Opcja                         | Znaczenie                                                                     |
| ----------------------------- | ----------------------------------------------------------------------------- |
| `path`                        | ścieżka do udostępnianego katalogu                                            |
| `comment`                     | opis widoczny u klienta                                                       |
| `browseable = yes`            | udział widoczny na liście udziałów serwera                                    |
| `read only = no`              | zezwala na zapis (to samo co `writable = yes`)                                |
| `guest ok = yes`              | dostęp bez logowania                                                          |
| `valid users = user1, @grupa` | tylko wymienieni użytkownicy i członkowie grup (grupy poprzedza się `@`)      |
| `invalid users = root`        | użytkownicy, którzy nie mają dostępu                                          |
| `write list = user1`          | użytkownicy z prawem zapisu nawet przy `read only = yes`                      |
| `read list = user3`           | użytkownicy z prawem tylko do odczytu nawet przy `read only = no`             |
| `force user` / `force group`  | wszystkie operacje na plikach są wykonywane jako podany użytkownik / grupa    |
| `create mask = 0660`          | uprawnienia nowych plików                                                     |
| `directory mask = 0770`       | uprawnienia nowych katalogów                                                  |
 
Linie zaczynające się od `#` lub `;` to komentarze.
 
## Przykładowa konfiguracja
---
Założenia:
 
| Udział     | Dostęp                                              |
| ---------- | --------------------------------------------------- |
| `public`   | wszyscy, bez logowania, odczyt i zapis              |
| `private`  | tylko użytkownik `user`                             |
| `students` | członkowie grupy `students` (`student1`, `student2`) |
| `teacher`  | tylko użytkownik `teacher`                          |
 
### 1. Użytkownicy i grupa
 
```bash
sudo adduser student1
sudo adduser student2
sudo adduser teacher
sudo addgroup students
sudo usermod -aG students student1
sudo usermod -aG students student2
```
 
### 2. Katalogi i uprawnienia
 
```bash
sudo mkdir -p /srv/samba/{public,private,students,teacher}
 
sudo chown nobody:nogroup /srv/samba/public
sudo chown user:user /srv/samba/private
sudo chown root:students /srv/samba/students
sudo chown teacher:teacher /srv/samba/teacher
 
sudo chmod 777 /srv/samba/public
sudo chmod 700 /srv/samba/private
sudo chmod 770 /srv/samba/students
sudo chmod 700 /srv/samba/teacher
```
 
Uprawnienia są opisane w [[Uprawnienia plików]].
 
### 3. Hasła Samby
 
```bash
sudo smbpasswd -a user
sudo smbpasswd -a student1
sudo smbpasswd -a student2
sudo smbpasswd -a teacher
sudo pdbedit -L                # lista użytkowników Samby
```
 
### 4. Udziały w `smb.conf`
 
```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo nano /etc/samba/smb.conf
```
 
Na końcu pliku:
 
```ini
[public]
    comment = Udzial publiczny
    path = /srv/samba/public
    browseable = yes
    read only = no
    guest ok = yes
 
[private]
    comment = Udzial prywatny
    path = /srv/samba/private
    browseable = yes
    read only = no
    valid users = user
 
[students]
    comment = Udzial studentow
    path = /srv/samba/students
    browseable = yes
    read only = no
    valid users = @students
    force group = students
    create mask = 0660
    directory mask = 0770
 
[teacher]
    comment = Udzial nauczyciela
    path = /srv/samba/teacher
    browseable = yes
    read only = no
    valid users = teacher
```
 
W udziale `students` opcje `force group` i maski sprawiają, że pliki utworzone przez jednego studenta należą do grupy `students` i drugi student może je edytować. Bez nich plik dostałby grupę prywatną autora (np. `student1`) i był dla innych tylko do odczytu.
 
>[!info] Dostęp gościa
>Udział z `guest ok = yes` działa dzięki opcji `map to guest = bad user` w sekcji `[global]`, która w domyślnym pliku Ubuntu i Debiana jest już ustawiona. Logowanie nieistniejącym użytkownikiem jest wtedy traktowane jak połączenie gościa.
 
### 5. Sprawdzenie i uruchomienie
 
```bash
testparm                          # sprawdza składnię i wyświetla obowiązującą konfigurację
sudo systemctl restart smbd
```
 
## Połączenie klienta
---
### Windows
 
W pasku adresu Eksploratora plików: `\\192.168.100.1\public`. Lista udziałów serwera: `\\192.168.100.1`.
 
Udział można też podłączyć jako dysk sieciowy, podając użytkownika:
 
```cmd
net use Z: \\192.168.100.1\teacher /user:teacher
```
 
>[!warning] Jedno konto na serwer
>Windows pozwala na połączenie z jednym serwerem tylko jako jeden użytkownik. Po zalogowaniu do udziału `teacher` próba otwarcia `students` jako `student1` kończy się błędem. Aby się przelogować, trzeba usunąć dotychczasowe połączenia:
>```cmd
>net use * /delete
>```
>Zapamiętane hasła można też usunąć w *Menedżerze poświadczeń* (*Poświadczenia systemu Windows*).
 
>[!warning] Windows blokuje dostęp gościa
>Windows 10 i 11 domyślnie blokują połączenia bez logowania (komunikat o zasadach zabezpieczeń blokujących nieuwierzytelniony dostęp gościa). Udział publiczny otwiera się wtedy, logując się dowolnym kontem Samby, albo po zmianie zasady *Włącz niezabezpieczone logowania gościa* w Edytorze zasad grupy (`gpedit.msc`). W środowisku produkcyjnym lepiej zrezygnować z dostępu gościa.
 
### Linux
 
W menedżerze plików (np. Pliki w Ubuntu): *Inne położenia* → *Połącz z serwerem* → `smb://192.168.100.1/public`.
 
W terminalu (pakiet `smbclient`):
 
```bash
smbclient -L //192.168.100.1 -U student1       # lista udziałów
smbclient //192.168.100.1/public -N            # połączenie jako gość (-N - bez hasła)
smbclient //192.168.100.1/students -U student1 # połączenie z logowaniem
```
 
`smbclient` działa podobnie do klienta FTP: `ls` wyświetla pliki, `get` pobiera, `put` wysyła, `exit` kończy.
 
## Weryfikacja na serwerze
---
```bash
smbstatus                         # aktywne połączenia i otwarte pliki
journalctl -u smbd                # logi usługi
```
 
## Typowe błędy
---
 
| Komunikat / sytuacja                         | Przyczyna i rozwiązanie                                                      |
| -------------------------------------------- | ---------------------------------------------------------------------------- |
| `NT_STATUS_LOGON_FAILURE`                    | Złe hasło lub użytkownik nie został dodany przez `smbpasswd -a`.              |
| `NT_STATUS_ACCESS_DENIED`                    | Użytkownik nie jest na liście `valid users` albo nie ma uprawnień Linuksa do katalogu. |
| `NT_STATUS_BAD_NETWORK_NAME`                 | Literówka w nazwie udziału albo katalog z `path` nie istnieje.               |
| udział się otwiera, ale nie można zapisać pliku | Brak `read only = no` albo brak prawa zapisu do katalogu w Linuksie (zobacz [[#Jak działa dostęp do udziału]]). |
| Windows: błąd wielokrotnych połączeń z serwerem | Połączenie jako inny użytkownik - `net use * /delete`.                    |
| zmiany w `smb.conf` nie działają             | Usługa nie została zrestartowana lub w pliku jest błąd - uruchom `testparm`. |
 
## Zobacz też
---
- [[Użytkownicy i grupy]] - tworzenie kont i grup
- [[Uprawnienia plików]] - `chmod` i `chown`
- [[Serwer NFS]] - udostępnianie plików między systemami Linux
 
