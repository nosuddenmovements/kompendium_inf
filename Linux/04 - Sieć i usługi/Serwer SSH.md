---
title: Serwer SSH
aliases:
  - openssh-server
tags:
  - linux
  - ssh
  - level/beginner
draft: false
---
SSH (*Secure Shell*) to protokół do zdalnej pracy w terminalu innego komputera przez szyfrowane połączenie. Zastąpił nieszyfrowane protokoły, takie jak Telnet. Serwer SSH w Linuksie to pakiet openssh-server, który domyślnie nasłuchuje na porcie 22/TCP.

| Program       | Zadanie                                    |
| ------------- | ------------------------------------------ |
| `sshd`        | serwer - przyjmuje połączenia przychodzące |
| `ssh`         | klient - łączy się z serwerem              |
| `scp`, `sftp` | przesyłanie plików przez połączenie SSH    |
| `ssh-keygen`  | generowanie kluczy i zarządzanie nimi      |
| `ssh-copy-id` | kopiowanie klucza publicznego na serwer    |

## Instalacja
---
```bash
sudo apt update
sudo apt install openssh-server
systemctl status ssh
```
 
Usługa uruchamia się sama po instalacji - w wyniku powinno być `active (running)`. Klient `ssh` jest zainstalowany domyślnie w Ubuntu, Debianie, a także w Windows 10 i 11.
 
## Połączenie hasłem
---
Od razu po instalacji można połączyć się z innego komputera kontem użytkownika serwera:
 
```bash
ssh user@192.168.100.1        # user - konto na serwerze, adres - adres serwera
exit                          # zakończenie połączenia (lub Ctrl + D)
```
 
Przy pierwszym połączeniu klient pokazuje odcisk klucza serwera i pyta, czy mu ufać. Po wpisaniu `yes` klucz zostaje zapisany w `~/.ssh/known_hosts`, a przy kolejnych połączeniach klient sprawdza, czy łączy się z tym samym serwerem.
 
>[!warning] `REMOTE HOST IDENTIFICATION HAS CHANGED!`
>Serwer pod tym adresem przedstawia się innym kluczem niż zapisany. Na labach zwykle oznacza to przeinstalowaną maszynę z tym samym adresem IP - wtedy wystarczy usunąć stary wpis: `ssh-keygen -R 192.168.100.1`. W innych sytuacjach może to oznaczać podszywanie się pod serwer.
 
## Logowanie kluczem
---
Zamiast hasła można logować się parą kluczy:
- **klucz prywatny** - zostaje na komputerze klienta i nie może nikomu wyciec;
- **klucz publiczny** - trafia na serwer, do pliku `~/.ssh/authorized_keys` użytkownika, na którego konto się logujemy.
 
Serwer wpuszcza klienta, który udowodni, że ma klucz prywatny pasujący do jednego z zapisanych kluczy publicznych.
 
### Klient Linux
 
```bash
ssh-keygen -t ed25519 -C "user@debian"       # generowanie pary kluczy
ssh-copy-id user@192.168.100.1               # kopiowanie klucza publicznego na serwer
ssh user@192.168.100.1                       # logowanie - bez hasła użytkownika
```
 
| Opcja `ssh-keygen` | Znaczenie                                                                         |
| ------------------ | --------------------------------------------------------------------------------- |
| `-t ed25519`       | algorytm klucza; zalecany Ed25519, starsza alternatywa: `-t rsa -b 4096`          |
| `-C "komentarz"`   | opis dopisany na końcu klucza publicznego, ułatwia rozpoznanie                    |
| `-f ~/.ssh/nazwa`  | własna nazwa pliku (domyślnie `~/.ssh/id_ed25519`)                                |
 
`ssh-keygen` pyta o hasło do klucza (*passphrase*). Chroni ono klucz prywatny, gdyby plik dostał się w niepowołane ręce. Puste hasło oznacza logowanie bez wpisywania czegokolwiek.
 
Klucz o domyślnej nazwie jest używany automatycznie. Klucz o własnej nazwie trzeba wskazać przy kopiowaniu i łączeniu (`ssh-copy-id -i ~/.ssh/nazwa.pub ...`, `ssh -i ~/.ssh/nazwa ...`) albo zapisać w pliku `~/.ssh/config`:
 
```
Host alpha
    HostName 192.168.100.1
    User servuser
    IdentityFile ~/.ssh/debky
```
 
Po zapisaniu wystarczy polecenie `ssh alpha`.
 
### Klient Windows - PuTTY
 
1. **Połączenie hasłem.** W PuTTY w zakładce *Session* wpisz adres serwera w *Host Name*, sprawdź port `22` i typ `SSH`, kliknij *Open*. Przy pierwszym połączeniu zaakceptuj klucz serwera (*Accept*), potem wpisz nazwę użytkownika (`login as:`) i hasło.
2. **Generowanie klucza.** W PuTTYgen wybierz typ klucza (*EdDSA* / Ed25519 albo *RSA* 4096), kliknij *Generate* i poruszaj myszą. Zapisz klucz prywatny przyciskiem *Save private key* (plik `.ppk`). Nie zamykaj okna.
3. **Kopiowanie klucza publicznego.** Skopiuj tekst z pola *Public key for pasting into OpenSSH authorized_keys file* (zaczyna się od `ssh-ed25519` lub `ssh-rsa`). Na serwerze:
   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   nano ~/.ssh/authorized_keys        # wklej klucz prawym przyciskiem myszy jako jedną linię
   chmod 600 ~/.ssh/authorized_keys
   ```
4. **Logowanie kluczem.** W PuTTY w *Connection → SSH → Auth → Credentials* wskaż plik `.ppk` w polu *Private key file for authentication*. Aby nie powtarzać ustawień, wróć do zakładki *Session*, wpisz nazwę w *Saved Sessions* i kliknij *Save*.
 
>[!tip] Klient wbudowany w Windows
>W Windows 10 i 11 można zamiast PuTTY użyć `ssh` w PowerShellu - działa tak samo jak w Linuksie (`ssh user@192.168.100.1`, `ssh-keygen -t ed25519`). Windows nie ma `ssh-copy-id`, więc klucz publiczny kopiuje się tak:
>```powershell
>type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh user@192.168.100.1 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
>```
 
## Konfiguracja serwera
---
Ustawienia serwera są w `/etc/ssh/sshd_config`. Własne zmiany lepiej zapisać w osobnym pliku w `/etc/ssh/sshd_config.d/`, np. `/etc/ssh/sshd_config.d/lab.conf`.
 
| Opcja                         | Znaczenie                                                                   |
| ----------------------------- | --------------------------------------------------------------------------- |
| `Port 2222`                   | zmiana portu (domyślnie 22)                                                 |
| `PermitRootLogin no`          | zakaz logowania na konto root (domyślnie `prohibit-password` - root tylko kluczem) |
| `PasswordAuthentication no`   | logowanie wyłącznie kluczem                                                 |
| `AllowUsers user1 user2`      | tylko wymienieni użytkownicy mogą się logować                               |
| `MaxAuthTries 3`              | liczba prób uwierzytelnienia w jednym połączeniu                            |
 
```bash
sudo sshd -t                     # test składni - brak komunikatu oznacza poprawną konfigurację
sudo systemctl restart ssh
```
 
>[!warning] Nie zamykaj bieżącej sesji
>Zmiany w konfiguracji SSH testuj w **nowym** oknie terminala, nie zamykając dotychczasowego połączenia. Jeśli nowa konfiguracja blokuje logowanie (np. `PasswordAuthentication no` przed skopiowaniem klucza), otwarta sesja pozwoli to naprawić.
 
>[!attention] Kolejność plików konfiguracyjnych
>Pliki z `sshd_config.d/` są wczytywane przed resztą `sshd_config`, a dla każdej opcji obowiązuje **pierwsza** znaleziona wartość. Na Ubuntu plik `50-cloud-init.conf` w tym katalogu może zawierać `PasswordAuthentication yes` - wtedy zmiana tej opcji w `sshd_config` nie działa. Aktualnie obowiązujące wartości pokazuje `sudo sshd -T | grep -i passwordauth`.
 
>[!info] Zmiana portu w Ubuntu 24.04
>W nowszym Ubuntu SSH jest uruchamiane przez gniazdo systemd (`ssh.socket`). Po zmianie portu trzeba wykonać:
>```bash
>sudo systemctl daemon-reload
>sudo systemctl restart ssh.socket
>```
>Przy włączonej zaporze trzeba też otworzyć nowy port (zobacz [[Sieci_teleinf/Bezpieczeństwo/Firewall]]). Z klientem łączy się wtedy z opcją `-p`: `ssh -p 2222 user@192.168.100.1`.
 
## Przesyłanie plików - `scp`
---
```bash
scp plik.txt user@192.168.100.1:/home/user/       # z klienta na serwer
scp user@192.168.100.1:/etc/hosts .               # z serwera do bieżącego katalogu
scp -r katalog user@192.168.100.1:~/              # cały katalog
```
 
Ścieżka po `:` dotyczy serwera. Do interaktywnego przeglądania i przesyłania plików służy `sftp user@192.168.100.1` lub - w Windows - programy WinSCP i FileZilla.
 
## Typowe błędy
---
 
| Komunikat / sytuacja                     | Przyczyna i rozwiązanie                                                     |
| ---------------------------------------- | --------------------------------------------------------------------------- |
| `Connection refused`                     | Serwer SSH nie działa, nie jest zainstalowany albo nasłuchuje na innym porcie. Sprawdź `systemctl status ssh`. |
| `Connection timed out`                   | Serwer nieosiągalny: zły adres, brak łączności lub zablokowany port. Sprawdź `ping` i zaporę. |
| `Permission denied (publickey)`          | Logowanie hasłem jest wyłączone, a klucz nie pasuje: brak klucza w `authorized_keys`, zły użytkownik lub złe uprawnienia (`~/.ssh` - 700, `authorized_keys` - 600). |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Zmienił się klucz serwera - zobacz [[#Połączenie hasłem]].                   |
| PuTTY: `Server refused our key`          | Klucz w `authorized_keys` jest podzielony na kilka linii, wklejono zawartość pliku `.ppk` zamiast klucza w formacie OpenSSH albo uprawnienia są złe. |
 
## Zobacz też
---
- [[Konfiguracja sieci]] - adresacja serwera i klienta
- [[sudo i root]] - dlaczego nie logować się zdalnie na konto root
- [[Sieci_teleinf/Bezpieczeństwo/Firewall]] - otwieranie portu SSH w zaporze
