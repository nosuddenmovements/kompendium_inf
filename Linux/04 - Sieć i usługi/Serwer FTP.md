---
title: Serwer FTP
aliases:
  - vsftpd
  - filezilla
tags:
  - linux
  - ftp
  - level/beginner
draft: false
---
FTP (*File Transfer Protocol*) to protokół przesyłania plików między klientem a serwerem. Serwer FTP w Ubuntu i Debianie to najczęściej `vsftpd`, który domyślnie nasłuchuje na porcie **21/TCP** (połączenie sterujące - polecenia i logowanie). Pliki i listy katalogów są przesyłane osobnymi połączeniami danych.
 
>[!warning] FTP nie szyfruje danych
>Login, hasło i przesyłane pliki są wysyłane otwartym tekstem i można je podsłuchać w sieci. Poza labem do przesyłania plików używa się **SFTP** - działa przez [[Serwer SSH|SSH]] i nie wymaga instalowania serwera FTP.
 
## Instalacja
---
```bash
sudo apt update
sudo apt install vsftpd
systemctl status vsftpd
```
 
Konfiguracja znajduje się w pliku `/etc/vsftpd.conf`.
 
## Rodzaje dostępu
---

| Dostęp                           | Logowanie                                       | Katalog po zalogowaniu     |
| -------------------------------- | ----------------------------------------------- | -------------------------- |
| **anonimowy**                    | użytkownik `anonymous`, dowolne lub puste hasło | `/srv/ftp`                 |
| **lokalny** (użytkownik systemu) | konto i hasło użytkownika Linuksa               | katalog domowy użytkownika |
 
Po instalacji w Ubuntu i Debianie dostęp anonimowy jest wyłączony, a logowanie użytkowników lokalnych włączone - bez możliwości zapisu.
 
## Konfiguracja
---
```bash
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
sudo nano /etc/vsftpd.conf
```
 
Część opcji jest już w pliku - wystarczy zmienić wartość albo usunąć `#` na początku linii. Brakujące dopisuje się na końcu.
 
>[!attention] Składnia `vsftpd.conf`
>Opcje zapisuje się jako `opcja=WARTOŚĆ`, **bez spacji** wokół `=`. Wartości logiczne to `YES` i `NO`. Nieznana lub błędnie zapisana opcja powoduje, że usługa nie wystartuje.
 
### Opcje
 
| Opcja                      | Znaczenie                                                                      |
| -------------------------- | ------------------------------------------------------------------------------ |
| `listen_port=2121`         | port serwera (domyślnie 21)                                                    |
| `anonymous_enable=YES`     | zezwala na logowanie anonimowe                                                 |
| `local_enable=YES`         | zezwala na logowanie użytkownikom systemu                                      |
| `write_enable=YES`         | zezwala na jakikolwiek zapis (wysyłanie, usuwanie, tworzenie katalogów)        |
| `max_clients=5`            | maksymalna liczba jednocześnie połączonych klientów                            |
| `max_per_ip=3`             | maksymalna liczba połączeń z jednego adresu IP                                 |
| `ftpd_banner=Witaj na serwerze FTP` | komunikat wyświetlany klientowi po połączeniu                         |
 
Dodatkowe opcje, potrzebne w zależności od scenariusza:
 
| Opcja                          | Znaczenie                                                                  |
| ------------------------------ | -------------------------------------------------------------------------- |
| `anon_upload_enable=YES`       | użytkownik anonimowy może wysyłać pliki (wymaga też `write_enable=YES`)    |
| `anon_mkdir_write_enable=YES`  | użytkownik anonimowy może tworzyć katalogi                                 |
| `chroot_local_user=YES`        | użytkownik lokalny widzi tylko swój katalog domowy i nie może wyjść wyżej  |
| `allow_writeable_chroot=YES`   | pozwala na `chroot` do katalogu, do którego użytkownik ma prawo zapisu     |
 
Przykładowe ustawienia - dostęp anonimowy z możliwością wysyłania plików i ograniczenia połączeń:
 
```ini
listen_port=2121
anonymous_enable=YES
local_enable=YES
write_enable=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
max_clients=5
max_per_ip=3
ftpd_banner=Witaj na serwerze FTP
```
 
### Katalog dla użytkownika anonimowego
 
Użytkownik anonimowy działa na serwerze jako konto systemowe `ftp`. Ze względów bezpieczeństwa `vsftpd` nie pozwala, aby mógł on zapisywać w głównym katalogu `/srv/ftp` - pliki wysyła się do podkatalogu:
 
```bash
sudo mkdir /srv/ftp/upload
sudo chown ftp:ftp /srv/ftp/upload
```
 
### Uruchomienie
 
```bash
sudo systemctl restart vsftpd
systemctl status vsftpd
ss -tlnp | grep vsftpd          # czy serwer nasłuchuje na ustawionym porcie
```
 
## Klient - FileZilla
---
FileZilla to graficzny **klient** FTP dla Linuksa i Windowsa (nie jest serwerem - serwerem jest `vsftpd`). W Debianie i Ubuntu z interfejsem graficznym:
 
```bash
sudo apt install filezilla
```
 
W Windowsie instaluje się go ze strony producenta.
 
Połączenie - pasek *Szybkie łączenie* u góry okna:
 
| Pole       | Wartość                                     |
| ---------- | ------------------------------------------- |
| Serwer     | adres serwera, np. `192.168.100.1`          |
| Użytkownik | `anonymous` lub nazwa użytkownika Linuksa   |
| Hasło      | puste (anonimowo) lub hasło użytkownika     |
| Port       | `2121` (lub puste przy domyślnym porcie 21) |
 
Po połączeniu lewa część okna pokazuje pliki komputera klienta, a prawa - pliki na serwerze. Pliki przesyła się, przeciągając je między panelami. Po stronie serwera przesłane pliki widać poleceniem `ls` w katalogu docelowym (np. `/srv/ftp/upload` lub katalogu domowym użytkownika).
 
>[!example] Sprawdzenie ograniczeń połączeń
>Przy `max_per_ip=3` czwarte połączenie z tego samego komputera zostaje odrzucone komunikatem `421 There are too many connections from your internet address.` Przy przekroczeniu `max_clients` pojawia się `421 There are too many connected users`. Kolejne połączenia otwiera się np. w nowych kartach FileZilli (*Plik → Nowa karta*).
 
## Typowe błędy
---
 
| Komunikat / sytuacja                                      | Przyczyna i rozwiązanie                                                    |
| --------------------------------------------------------- | -------------------------------------------------------------------------- |
| usługa nie startuje po zmianie konfiguracji               | Spacje wokół `=` lub błędna nazwa opcji. `systemctl status vsftpd` pokaże `unrecognised variable in config file`. |
| `Connection refused`                                      | Serwer nie działa lub klient łączy się na zły port - przy `listen_port` trzeba podać port w kliencie. |
| `530 Login incorrect`                                     | Złe hasło, wyłączone logowanie anonimowe (`anonymous_enable`) lub lokalne (`local_enable`). |
| `500 OOPS: vsftpd: refusing to run with writable root inside chroot()` | Użytkownik ma prawo zapisu do katalogu, w którym jest zamknięty przez `chroot`. Dodaj `allow_writeable_chroot=YES`. |
| `550 Permission denied` przy wysyłaniu pliku              | Brak `write_enable=YES` (dla anonimowego także `anon_upload_enable=YES`) lub brak prawa zapisu do katalogu w Linuksie. |
| logowanie działa, ale nie wyświetla się lista plików      | Połączenia danych blokuje zapora. W FileZilli można przełączyć tryb transferu na aktywny lub pasywny (*Edycja → Ustawienia → FTP*). |
 
## Zobacz też
---
- [[Serwer SSH]] - bezpieczne przesyłanie plików przez `scp` i `sftp`
- [[Uprawnienia plików]] - prawa zapisu do katalogów FTP
- [[Sieci_teleinf/Bezpieczeństwo/Firewall]] - otwieranie portów serwera
