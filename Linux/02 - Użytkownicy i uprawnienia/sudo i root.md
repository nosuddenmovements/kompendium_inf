---
title: sudo i root
tags:
  - linux
  - level/beginner
draft: false
---
**root** to konto administratora (UID 0) - ma dostęp do wszystkich plików i może zmienić wszystko w systemie, także przez pomyłkę. Dlatego na co dzień pracuje się na zwykłym koncie, a uprawnienia administratora uzyskuje tylko na czas wykonania konkretnego polecenia, poprzedzając je `sudo`.
 
## sudo
---
```bash
sudo apt update                  # polecenie wykonane jako root
sudo -u student1 whoami          # polecenie wykonane jako inny użytkownik
```
 
`sudo` pyta o hasło **bieżącego użytkownika** (nie roota) i zapamiętuje je na 15 minut - kolejne polecenia w tym czasie nie wymagają hasła. Z `sudo` mogą korzystać tylko użytkownicy, którym na to pozwolono (zobacz [[#Nadawanie uprawnień sudo]]).
 
| Polecenie                      | Działanie                                                           |
| ------------------------------ | ------------------------------------------------------------------- |
| `sudo polecenie`               | wykonanie polecenia jako root                                       |
| `sudo -u użytkownik polecenie` | wykonanie polecenia jako inny użytkownik                            |
| `sudo -i`                      | otwarcie powłoki roota (wyjście: `exit`)                            |
| `sudo -l`                      | lista poleceń, które bieżący użytkownik może wykonywać przez `sudo` |
| `sudo -k`                      | zapomnienie hasła - kolejne `sudo` znowu o nie zapyta               |
| `sudo !!`                      | powtórzenie poprzedniego polecenia z `sudo`                         |
 
Każde użycie `sudo` jest zapisywane w logach: w Ubuntu w `/var/log/auth.log`, w Debianie w dzienniku systemowym (`journalctl _COMM=sudo`).
 
>[!info] `sudo` i przekierowania
>`sudo echo "tekst" > /etc/plik` kończy się błędem `Permission denied`, bo przekierowanie `>` wykonuje powłoka zwykłego użytkownika. Do zapisu w plikach systemowych służy `| sudo tee` (zobacz [[Wyszukiwanie i potoki]]).
 
## su
---
`su` (*switch user*) przełącza na inne konto na stałe - do wpisania `exit`.
 
```bash
su -              # przełączenie na roota - wymaga hasła roota
su - student1     # przełączenie na konto student1 - wymaga hasła student1
exit              # powrót do poprzedniego konta
```
 
Myślnik wczytuje pełne środowisko docelowego konta. Bez niego na Debianie po przełączeniu na roota polecenia z `/usr/sbin` (np. `adduser`) kończą się błędem `command not found`.
 
| `sudo`                                         | `su -`                                       |
| ---------------------------------------------- | -------------------------------------------- |
| hasło bieżącego użytkownika                    | hasło konta docelowego (np. roota)           |
| zwykle jedno polecenie                         | praca na innym koncie do wpisania `exit`     |
| dostęp określony w `/etc/sudoers`              | wystarczy znać hasło                         |
| każde polecenie zapisane w logach              | w logach tylko samo przełączenie             |
 
Po przełączeniu na roota znak zachęty kończy się `#` zamiast `$` (zobacz [[Terminal i powłoka]]).
 
## Ubuntu a Debian
---
 
| Ubuntu Server                                                  | Debian                                                                  |
| -------------------------------------------------------------- | ----------------------------------------------------------------------- |
| konto root jest zablokowane - nie ma hasła, `su -` nie działa | jeśli przy instalacji podano hasło roota, `su -` działa, a pierwszy użytkownik **nie** ma `sudo` (pakiet może nawet nie być zainstalowany) |
| pierwszy użytkownik należy do grupy `sudo`                     | jeśli hasło roota pozostawiono puste - działa tak jak Ubuntu             |
| powłoka roota: `sudo -i`                                       | powłoka roota: `su -`                                                   |
 
## Nadawanie uprawnień sudo
---
Najprościej dodać użytkownika do grupy `sudo` - jej członkowie mogą wykonywać przez `sudo` dowolne polecenia:
 
```bash
sudo usermod -aG sudo student1
```
 
Na Debianie bez skonfigurowanego `sudo` robi się to z konta roota:
 
```bash
su -                              # przełączenie na roota
apt install sudo                  # jeśli sudo nie jest zainstalowane
usermod -aG sudo student1
exit
```
 
Uprawnienia zaczną działać po **ponownym zalogowaniu** użytkownika (zobacz [[Użytkownicy i grupy#Członkostwo w grupach]]).
 
## Plik `/etc/sudoers`
---
Szczegółowe uprawnienia - np. tylko do wybranych poleceń - ustawia się w `/etc/sudoers` lub w osobnych plikach w `/etc/sudoers.d/`. Pliki te edytuje się **wyłącznie** poleceniem `visudo`, które przed zapisem sprawdza składnię:
 
```bash
sudo visudo                              # edycja /etc/sudoers
sudo visudo -f /etc/sudoers.d/students   # edycja osobnego pliku (zalecane)
```
 
>[!warning] Błąd w `sudoers` blokuje `sudo`
>Plik z błędem składni sprawia, że `sudo` przestaje działać dla wszystkich - także dla administratora, który chciałby go naprawić. `visudo` nie zapisze błędnego pliku: zapyta `What now?` - `e` wraca do edycji, `x` wychodzi bez zapisywania zmian.
 
`visudo` może otworzyć edytor `vim` zamiast `nano` - wyjście bez zapisu: `Esc`, `:q!`, `Enter` (zobacz [[Praca z tekstem#Edytor vim]]).
 
Składnia reguły:
 
```
kto   host=(jako_kto)   polecenia
```
 
```
student1   ALL=(ALL:ALL) ALL                               # wszystkie polecenia, jak grupa sudo
%students  ALL=(root) /usr/bin/systemctl restart apache2   # grupa: tylko restart Apache
teacher    ALL=(root) NOPASSWD: /usr/bin/apt update        # bez pytania o hasło
```
 
| Element        | Znaczenie                                                                 |
| -------------- | ------------------------------------------------------------------------- |
| `student1`, `%students` | użytkownik lub grupa (grupę poprzedza się `%`)                   |
| `ALL=`         | na każdym hoście - w praktyce zawsze `ALL`                                |
| `(ALL:ALL)`    | jako dowolny użytkownik i grupa; `(root)` - tylko jako root               |
| ostatnie pole  | dozwolone polecenia - `ALL` lub pełne ścieżki (`which systemctl` pokaże ścieżkę) |
| `NOPASSWD:`    | bez pytania o hasło - używać ostrożnie                                    |
 
## Typowe błędy
---
 
| Komunikat / sytuacja                                    | Przyczyna i rozwiązanie                                                    |
| ------------------------------------------------------- | -------------------------------------------------------------------------- |
| `user is not in the sudoers file. This incident will be reported.` | Użytkownik nie ma uprawnień `sudo`. Dodaj go do grupy `sudo` z konta roota (`su -`). |
| `sudo: command not found`                               | Debian bez pakietu `sudo`. Zainstaluj go z konta roota.                    |
| dodany do grupy `sudo`, a nadal `not in the sudoers file` | Użytkownik nie zalogował się ponownie.                                   |
| `su: Authentication failure` na Ubuntu                  | Konto root nie ma hasła. Użyj `sudo -i`.                                   |
| `sudo: unable to resolve host nazwa`                    | Nazwa hosta (np. po zmianie przez `hostnamectl`) nie ma wpisu w `/etc/hosts`. Dopisz linię `127.0.1.1 nazwa`. |
| `>>> /etc/sudoers: syntax error near line X <<<`        | Błąd w regule. Wybierz `e`, aby poprawić, lub `x`, aby wyjść bez zapisu.   |
 
---
← [[Uprawnienia plików]] | [[Uprawnienia specjalne]] →
 
