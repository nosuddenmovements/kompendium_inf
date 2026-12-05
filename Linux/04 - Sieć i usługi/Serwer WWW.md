---
title: Serwer WWW
aliases:
  - apache2
  - apache
tags:
  - linux
  - level/intermediate
  - www
draft: false
---
Serwer WWW udostępnia strony internetowe przez protokół HTTP. W Ubuntu i Debianie najczęściej używanym serwerem jest **Apache** (pakiet `apache2`), który domyślnie nasłuchuje na porcie **80/TCP** (HTTP) i 443/TCP (HTTPS). Procesy Apache działają jako użytkownik `www-data`.
 
Notatka opisuje konfigurację kilku stron na jednym serwerze: zmianę katalogu strony domyślnej, strony rozpoznawane po nazwie domeny, stronę na innym porcie i stronę chronioną hasłem.
 
## Instalacja
---
```bash
sudo apt update
sudo apt install apache2
systemctl status apache2
```
 
Usługa uruchamia się sama po instalacji. Działanie sprawdza się, wpisując adres serwera w przeglądarce (np. `http://192.168.100.1`) - powinna pojawić się domyślna strona *Apache2 Default Page* z katalogu `/var/www/html`. W terminalu:
 
```bash
curl http://192.168.100.1
```
 
## Pliki i katalogi
---
 
| Plik / katalog                     | Zawartość                                                       |
| ---------------------------------- | --------------------------------------------------------------- |
| `/etc/apache2/apache2.conf`        | konfiguracja główna, m.in. dostęp do katalogów (`<Directory>`)  |
| `/etc/apache2/ports.conf`          | porty, na których nasłuchuje serwer (`Listen`)                  |
| `/etc/apache2/sites-available/`    | konfiguracje stron (*virtual hosts*) - wszystkie                |
| `/etc/apache2/sites-enabled/`      | dowiązania do stron włączonych                                  |
| `/etc/apache2/mods-available/`, `mods-enabled/` | moduły dostępne i włączone                         |
| `/var/www/html/`                   | katalog domyślnej strony                                        |
| `/var/log/apache2/`                | logi: `access.log` (żądania) i `error.log` (błędy)              |
 
Strony i moduły włącza się poleceniami, które tworzą lub usuwają dowiązania w katalogach `*-enabled`:
 
| Polecenie             | Działanie                     |
| --------------------- | ----------------------------- |
| `a2ensite nazwa`      | włącza stronę `nazwa.conf`    |
| `a2dissite nazwa`     | wyłącza stronę                |
| `a2enmod nazwa`       | włącza moduł                  |
| `a2dismod nazwa`      | wyłącza moduł                 |
 
## Konfiguracja
---
Założenia:
 
| Strona | Katalog   | Adres                          | Cecha                         |
| ------ | --------- | ------------------------------ | ----------------------------- |
| A      | `/www/a`  | `http://a.example.com`         | strona domyślna serwera       |
| B      | `/www/b`  | `http://b.example.com`         | rozpoznawana po nazwie        |
| C      | `/www/c`  | `http://c.example.com:8080`    | na porcie 8080                |
| D      | `/www/d`  | `http://d.example.com`         | dostęp po podaniu hasła       |
 
### 1. Katalogi i strony
 
```bash
sudo mkdir -p /www/{a,b,c,d}
echo "<h1>Strona A</h1>" | sudo tee /www/a/index.html
echo "<h1>Strona B</h1>" | sudo tee /www/b/index.html
echo "<h1>Strona C</h1>" | sudo tee /www/c/index.html
echo "<h1>Strona D</h1>" | sudo tee /www/d/index.html
```
 
Każda strona powinna mieć inną treść - przy jednakowych plikach nie da się sprawdzić, który katalog wyświetla serwer. Polecenie `tee` opisano w [[Wyszukiwanie i potoki]].
 
### 2. Dostęp do katalogu `/www`
 
Apache domyślnie blokuje dostęp do wszystkich katalogów poza `/var/www` i `/usr/share`. Nowy katalog trzeba dopuścić w `/etc/apache2/apache2.conf`, obok istniejących bloków `<Directory>`:
 
```apache
<Directory /www/>
    Options FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```
 
| Dyrektywa              | Znaczenie                                                                      |
| ---------------------- | ------------------------------------------------------------------------------ |
| `Require all granted`  | dostęp dla wszystkich (`Require all denied` - zablokowany)                     |
| `Options Indexes`      | gdy w katalogu brak `index.html`, serwer wyświetla listę plików - lepiej tej opcji nie włączać |
| `Options FollowSymLinks` | serwer może podążać za dowiązaniami symbolicznymi                            |
| `AllowOverride None`   | ignoruje pliki `.htaccess` w katalogach strony                                 |
 
### 3. Strona domyślna (A)
 
Stronę domyślną opisuje plik `/etc/apache2/sites-available/000-default.conf`. Zmienia się w nim katalog i dopisuje nazwę:
 
```apache
<VirtualHost *:80>
    ServerName a.example.com
    ServerAdmin webmaster@localhost
    DocumentRoot /www/a
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
 
| Dyrektywa         | Znaczenie                                                        |
| ----------------- | ---------------------------------------------------------------- |
| `<VirtualHost *:80>` | strona obsługiwana na porcie 80, na każdym adresie IP serwera |
| `ServerName`      | nazwa domeny, po której serwer rozpoznaje stronę                 |
| `DocumentRoot`    | katalog z plikami strony                                         |
 
### 4. Strona rozpoznawana po nazwie (B)
 
Jeden serwer z jednym adresem IP może obsługiwać wiele stron (*name-based virtual hosts*). Przeglądarka wysyła w żądaniu nazwę, którą wpisano w pasku adresu, a Apache wybiera stronę o pasującym `ServerName`.
 
Każdą stronę najlepiej opisać w osobnym pliku - `/etc/apache2/sites-available/b.conf`:
 
```apache
<VirtualHost *:80>
    ServerName b.example.com
    DocumentRoot /www/b
</VirtualHost>
```
 
```bash
sudo a2ensite b
```
 
>[!info] Strona domyślna
>Jeśli nazwa z żądania nie pasuje do żadnego `ServerName` (np. przy wejściu na sam adres IP), Apache wyświetla **pierwszą** stronę dla danego portu - w kolejności alfabetycznej plików, czyli `000-default.conf`. Stąd jej nazwa.
 
### 5. Strona na innym porcie (C)
 
Nowy port trzeba najpierw dodać w `/etc/apache2/ports.conf`, pod istniejącą linią `Listen 80`:
 
```apache
Listen 8080
```
 
Plik `/etc/apache2/sites-available/c.conf`:
 
```apache
<VirtualHost *:8080>
    ServerName c.example.com
    DocumentRoot /www/c
</VirtualHost>
```
 
```bash
sudo a2ensite c
```
 
W przeglądarce port podaje się po dwukropku: `http://c.example.com:8080`.
 
### 6. Strona chroniona hasłem (D)
 
Plik z użytkownikami i hasłami tworzy się poleceniem `htpasswd` (pakiet `apache2-utils`, instalowany razem z Apache):
 
```bash
sudo htpasswd -c /etc/apache2/.htpasswd student    # -c tworzy nowy plik
sudo htpasswd /etc/apache2/.htpasswd student2      # kolejni użytkownicy - bez -c
```
 
>[!warning] Opcja `-c`
>`-c` tworzy plik od nowa i **usuwa** zapisanych wcześniej użytkowników. Używa się jej tylko przy pierwszym użytkowniku.
 
Plik `/etc/apache2/sites-available/d.conf`:
 
```apache
<VirtualHost *:80>
    ServerName d.example.com
    DocumentRoot /www/d
    <Directory /www/d>
        AuthType Basic
        AuthName "Strona chroniona"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>
</VirtualHost>
```
 
| Dyrektywa             | Znaczenie                                                        |
| --------------------- | ---------------------------------------------------------------- |
| `AuthType Basic`      | proste uwierzytelnianie loginem i hasłem                         |
| `AuthName`            | tekst wyświetlany w okienku logowania                            |
| `AuthUserFile`        | plik z użytkownikami utworzony przez `htpasswd`                  |
| `Require valid-user`  | dostęp dla każdego użytkownika z pliku (`Require user student` - tylko wymienionych) |
 
```bash
sudo a2ensite d
```
 
Uwierzytelnianie `Basic` przesyła hasło bez szyfrowania - poza labem używa się go tylko razem z HTTPS.
 
### 7. Sprawdzenie i zastosowanie zmian
 
```bash
sudo apache2ctl configtest      # test składni - poprawny wynik: Syntax OK
sudo apache2ctl -S              # lista stron: nazwy, porty i pliki konfiguracyjne
sudo systemctl reload apache2   # wczytanie zmian bez przerywania połączeń
```
 
Po zmianie w `ports.conf` (nowy port) potrzebny jest pełny restart: `sudo systemctl restart apache2`.
 
## Konfiguracja klienta
---
Strony rozpoznawane po nazwie działają tylko wtedy, gdy klient zamienia nazwy `a.example.com`, `b.example.com` itd. na adres serwera. Są dwa sposoby:
 
- **Serwer DNS** - rekordy `A` dla każdej nazwy w strefie `example.com` (zobacz [[Serwer DNS]]).
- **Plik hosts na kliencie** - szybkie rozwiązanie na lab:
 
| System  | Plik                                      |
| ------- | ----------------------------------------- |
| Linux   | `/etc/hosts`                              |
| Windows | `C:\Windows\System32\drivers\etc\hosts` (edycja w Notatniku uruchomionym jako administrator) |
 
```
192.168.100.1   a.example.com b.example.com c.example.com d.example.com
```
 
Test z terminala:
 
```bash
curl http://b.example.com
curl http://c.example.com:8080
curl -u student http://d.example.com           # pyta o hasło użytkownika student
```
 
## Typowe błędy
---
 
| Komunikat / sytuacja                                     | Przyczyna i rozwiązanie                                                    |
| -------------------------------------------------------- | -------------------------------------------------------------------------- |
| `403 Forbidden`                                          | Brak bloku `<Directory>` z `Require all granted` dla katalogu strony albo brak `index.html` w katalogu. |
| wyświetla się strona A zamiast B                         | Nazwa nie pasuje do `ServerName`, strona B nie jest włączona (`a2ensite`) albo przeglądarka pokazuje stronę z pamięci podręcznej - odśwież przez `Ctrl + F5`. |
| strona na porcie 8080 się nie otwiera                    | Brak `Listen 8080` w `ports.conf` lub brak pełnego restartu. Sprawdź `ss -tlpn \| grep apache`. |
| okno logowania wraca mimo poprawnego hasła               | Zła ścieżka w `AuthUserFile` albo plik nadpisany opcją `-c`.               |
| `AH00558: Could not reliably determine the server's fully qualified domain name` | Tylko ostrzeżenie. Usuwa je linia `ServerName localhost` w `apache2.conf`. |
| `Job for apache2.service failed` przy restarcie          | Błąd w konfiguracji. Uruchom `apache2ctl configtest`, który wskaże plik i linię. |
 
Szczegóły błędów są w `/var/log/apache2/error.log` (`sudo tail /var/log/apache2/error.log`).
 
## Zobacz też
---
- [[Serwer DNS]] - nazwy domen dla stron
- [[Uprawnienia plików]] - Apache musi mieć prawo odczytu plików strony
- [[Sieci_teleinf/Bezpieczeństwo/Firewall]] - otwarcie portów 80 i 8080
